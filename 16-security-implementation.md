# Security Implementation - Secrets, API Security, and Validation

Complete security implementation with HashiCorp Vault, Kong API security, and centralized validation.

## 1. HashiCorp Vault Secret Management

### Vault Architecture

```mermaid
graph TB
    subgraph "Kubernetes Cluster"
        SERVICES[Microservices] --> ESO[External Secrets Operator]
        ESO --> K8S_SECRET[Kubernetes Secrets]
        K8S_SECRET --> POD_ENV[Pod Environment Variables]
    end
    
    subgraph "HashiCorp Vault"
        ESO -.->|Sync| VAULT[Vault Server]
        VAULT --> KV_ENGINE[KV Secrets Engine]
        VAULT --> DB_ENGINE[Database Credentials]
        VAULT --> PKI_ENGINE[PKI/TLS Certificates]
        VAULT --> TRANSIT_ENGINE[Encryption as a Service]
    end
    
    subgraph "Authentication"
        VAULT --> K8S_AUTH[Kubernetes Auth Method]
        VAULT --> TOKEN_AUTH[Token Auth]
    end
```

### Vault Installation & Configuration

```bash
# Install Vault via Helm
helm repo add hashicorp https://helm.releases.hashicorp.com
helm repo update

helm install vault hashicorp/vault \
  --namespace vault \
  --create-namespace \
  --set "server.ha.enabled=true" \
  --set "server.ha.replicas=3" \
  --set "server.ha.raft.enabled=true" \
  --set "ui.enabled=true" \
  --set "ui.serviceType=LoadBalancer"
```

```yaml
# vault-config.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: vault-config
  namespace: vault
data:
  vault.hcl: |
    ui = true
    
    listener "tcp" {
      address = "0.0.0.0:8200"
      tls_disable = 0
      tls_cert_file = "/vault/tls/tls.crt"
      tls_key_file = "/vault/tls/tls.key"
    }
    
    storage "raft" {
      path = "/vault/data"
      
      retry_join {
        leader_api_addr = "https://vault-0.vault-internal:8200"
      }
      retry_join {
        leader_api_addr = "https://vault-1.vault-internal:8200"
      }
      retry_join {
        leader_api_addr = "https://vault-2.vault-internal:8200"
      }
    }
    
    service_registration "kubernetes" {}
    
    seal "awskms" {
      region     = "us-east-1"
      kms_key_id = "alias/vault-unseal-key"
    }
```

### Vault Secret Organization

```bash
# Initialize and unseal Vault
kubectl exec -n vault vault-0 -- vault operator init
kubectl exec -n vault vault-0 -- vault operator unseal

# Enable secrets engines
vault secrets enable -path=ecommerce/kv kv-v2
vault secrets enable -path=ecommerce/database database
vault secrets enable -path=ecommerce/pki pki

# Create policies
vault policy write ecommerce-services - <<EOF
path "ecommerce/kv/data/user-service/*" {
  capabilities = ["read"]
}
path "ecommerce/kv/data/order-service/*" {
  capabilities = ["read"]
}
path "ecommerce/kv/data/payment-service/*" {
  capabilities = ["read"]
}
path "ecommerce/database/creds/mysql-user-service" {
  capabilities = ["read"]
}
EOF

# Store secrets
vault kv put ecommerce/kv/user-service/config \
  db_password="strong-password" \
  jwt_secret="jwt-secret-key" \
  oauth_google_client_id="google-client-id" \
  oauth_google_client_secret="google-secret"

vault kv put ecommerce/kv/payment-service/config \
  stripe_api_key="sk_live_..." \
  stripe_webhook_secret="whsec_..." \
  paypal_client_id="..." \
  paypal_secret="..."
```

### External Secrets Operator Integration

```yaml
# Install External Secrets Operator
apiVersion: v1
kind: Namespace
metadata:
  name: external-secrets
---
apiVersion: source.toolkit.fluxcd.io/v1beta2
kind: HelmRepository
metadata:
  name: external-secrets
  namespace: external-secrets
spec:
  interval: 1h
  url: https://charts.external-secrets.io
---
apiVersion: helm.toolkit.fluxcd.io/v2beta1
kind: HelmRelease
metadata:
  name: external-secrets
  namespace: external-secrets
spec:
  interval: 1h
  chart:
    spec:
      chart: external-secrets
      version: '>=0.9.0'
      sourceRef:
        kind: HelmRepository
        name: external-secrets
```

```yaml
# SecretStore configuration
apiVersion: external-secrets.io/v1beta1
kind: SecretStore
metadata:
  name: vault-backend
  namespace: services
spec:
  provider:
    vault:
      server: "https://vault.vault:8200"
      path: "ecommerce/kv"
      version: "v2"
      auth:
        kubernetes:
          mountPath: "kubernetes"
          role: "ecommerce-services"
          serviceAccountRef:
            name: "external-secrets-sa"
```

```yaml
# ExternalSecret for User Service
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: user-service-secrets
  namespace: services
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: vault-backend
    kind: SecretStore
  
  target:
    name: user-service-secrets
    creationPolicy: Owner
    template:
      engineVersion: v2
      data:
        DB_PASSWORD: "{{ .db_password }}"
        JWT_SECRET: "{{ .jwt_secret }}"
        OAUTH_GOOGLE_CLIENT_ID: "{{ .oauth_google_client_id }}"
        OAUTH_GOOGLE_CLIENT_SECRET: "{{ .oauth_google_client_secret }}"
  
  dataFrom:
    - extract:
        key: user-service/config
```

```yaml
# ExternalSecret for Payment Service
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: payment-service-secrets
  namespace: services
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: vault-backend
    kind: SecretStore
  
  target:
    name: payment-service-secrets
    creationPolicy: Owner
  
  dataFrom:
    - extract:
        key: payment-service/config
```

### Service Deployment with Secrets

```yaml
# user-service-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: user-service
  namespace: services
spec:
  template:
    spec:
      serviceAccountName: user-service
      containers:
      - name: user-service
        image: user-service:latest
        envFrom:
        - secretRef:
            name: user-service-secrets
        env:
        - name: DB_HOST
          value: "mysql-user-service"
        - name: REDIS_HOST
          value: "redis-cluster"
```

### Secret Rotation

```yaml
# Secret rotation configuration
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: user-service-db-creds
  namespace: services
spec:
  refreshInterval: 15m  # Refresh every 15 minutes
  secretStoreRef:
    name: vault-backend
    kind: SecretStore
  
  target:
    name: user-service-db-creds
    creationPolicy: Owner
    deletionPolicy: Retain
  
  data:
  - secretKey: username
    remoteRef:
      key: database/creds/mysql-user-service
      property: username
  - secretKey: password
    remoteRef:
      key: database/creds/mysql-user-service
      property: password
```

## 2. Kong API Security Configuration

### Kong Security Plugins

```yaml
# kong-security-config.yaml
apiVersion: configuration.konghq.com/v1
kind: KongPlugin
metadata:
  name: jwt-auth
  namespace: gateway
plugin: jwt
config:
  secret_is_base64: false
  key_claim_name: iss
  maximum_expiration: 3600
---
apiVersion: configuration.konghq.com/v1
kind: KongPlugin
metadata:
  name: key-auth
  namespace: gateway
plugin: key-auth
config:
  key_names:
    - apikey
    - X-API-Key
  key_in_body: false
  hide_credentials: true
---
apiVersion: configuration.konghq.com/v1
kind: KongPlugin
metadata:
  name: oauth2
  namespace: gateway
plugin: oauth2
config:
  scopes:
    - read:products
    - write:products
    - read:orders
    - write:orders
    - admin:all
  mandatory_scope: true
  enable_authorization_code: true
  enable_client_credentials: true
  enable_implicit_grant: false
  token_expiration: 3600
  refresh_token_ttl: 1209600  # 14 days
---
apiVersion: configuration.konghq.com/v1
kind: KongPlugin
metadata:
  name: rate-limiting
  namespace: gateway
plugin: rate-limiting
config:
  minute: 100
  hour: 10000
  policy: redis
  redis_host: redis-cluster
  redis_port: 6379
  redis_database: 1
  fault_tolerant: true
---
apiVersion: configuration.konghq.com/v1
kind: KongPlugin
metadata:
  name: request-size-limiting
  namespace: gateway
plugin: request-size-limiting
config:
  allowed_payload_size: 10  # MB
  size_unit: megabytes
---
apiVersion: configuration.konghq.com/v1
kind: KongPlugin
metadata:
  name: cors
  namespace: gateway
plugin: cors
config:
  origins:
    - https://ecommerce.example.com
    - https://admin.ecommerce.example.com
  methods:
    - GET
    - POST
    - PUT
    - PATCH
    - DELETE
    - OPTIONS
  headers:
    - Accept
    - Authorization
    - Content-Type
    - X-Request-ID
    - X-Correlation-ID
  exposed_headers:
    - X-Auth-Token
    - X-Request-ID
  credentials: true
  max_age: 3600
---
apiVersion: configuration.konghq.com/v1
kind: KongPlugin
metadata:
  name: ip-restriction-admin
  namespace: gateway
plugin: ip-restriction
config:
  allow:
    - 10.0.0.0/8      # Internal network
    - 172.16.0.0/12   # VPN network
    - 192.168.0.0/16  # Office network
  deny: []
---
apiVersion: configuration.konghq.com/v1
kind: KongPlugin
metadata:
  name: request-transformer
  namespace: gateway
plugin: request-transformer
config:
  add:
    headers:
      - X-Gateway:Kong
      - X-Request-ID:$(uuid)
  remove:
    headers:
      - X-Powered-By
---
apiVersion: configuration.konghq.com/v1
kind: KongPlugin
metadata:
  name: response-transformer
  namespace: gateway
plugin: response-transformer
config:
  add:
    headers:
      - X-Frame-Options:DENY
      - X-Content-Type-Options:nosniff
      - X-XSS-Protection:1; mode=block
      - Strict-Transport-Security:max-age=31536000; includeSubDomains
  remove:
    headers:
      - Server
      - X-Powered-By
```

### Kong Route Configuration with Security

```yaml
# User Service routes (JWT auth)
apiVersion: configuration.konghq.com/v1
kind: KongIngress
metadata:
  name: user-service-security
  namespace: services
upstream:
  hash_on: ip
  hash_fallback: none
route:
  strip_path: false
  preserve_host: true
  protocols:
    - https
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: user-service
  namespace: services
  annotations:
    konghq.com/plugins: jwt-auth,rate-limiting,cors,request-transformer,response-transformer
    konghq.com/strip-path: "false"
spec:
  ingressClassName: kong
  rules:
  - host: api.ecommerce.example.com
    http:
      paths:
      - path: /api/v1/users
        pathType: Prefix
        backend:
          service:
            name: user-service
            port:
              number: 8001
---
# Admin Service routes (JWT + IP restriction)
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: admin-service
  namespace: services
  annotations:
    konghq.com/plugins: jwt-auth,ip-restriction-admin,rate-limiting,cors
spec:
  ingressClassName: kong
  rules:
  - host: admin-api.ecommerce.example.com
    http:
      paths:
      - path: /api/v1/admin
        pathType: Prefix
        backend:
          service:
            name: admin-service
            port:
              number: 8008
---
# Public Product Service (API Key for external consumers)
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: product-service-public
  namespace: services
  annotations:
    konghq.com/plugins: key-auth,rate-limiting,cors,request-size-limiting
spec:
  ingressClassName: kong
  rules:
  - host: api.ecommerce.example.com
    http:
      paths:
      - path: /api/v1/products
        pathType: Prefix
        backend:
          service:
            name: product-service
            port:
              number: 3001
```

### OAuth2 Token Introspection

```yaml
# Kong OAuth2 introspection endpoint
apiVersion: configuration.konghq.com/v1
kind: KongPlugin
metadata:
  name: oauth2-introspection
  namespace: gateway
plugin: oauth2-introspection
config:
  introspection_endpoint: http://user-service:8001/oauth/introspect
  authorization_value: Bearer {access_token}
  token_type_hint: access_token
  timeout: 10000
  keepalive: 60000
```

## 3. Centralized Input Validation Library

### Shared Validation Library (Go)

```go
// pkg/validation/validator.go
package validation

import (
    "fmt"
    "net/mail"
    "regexp"
    "strings"
    
    "github.com/go-playground/validator/v10"
    "github.com/microcosm-cc/bluemonday"
)

var (
    validate *validator.Validate
    sanitizer *bluemonday.Policy
)

func init() {
    validate = validator.New()
    sanitizer = bluemonday.StrictPolicy()
    
    // Register custom validations
    validate.RegisterValidation("no_sql_injection", validateNoSQLInjection)
    validate.RegisterValidation("safe_filename", validateSafeFilename)
}

// SQL Injection Prevention
func validateNoSQLInjection(fl validator.FieldLevel) bool {
    str := fl.Field().String()
    
    // Check for common SQL injection patterns
    sqlPatterns := []string{
        `(?i)(union.*select)`,
        `(?i)(insert.*into)`,
        `(?i)(delete.*from)`,
        `(?i)(drop.*table)`,
        `(?i)(update.*set)`,
        `(?i)(or.*1.*=.*1)`,
        `(?i)(and.*1.*=.*1)`,
        `--`,
        `;`,
        `'.*or.*'.*=.*'`,
    }
    
    for _, pattern := range sqlPatterns {
        matched, _ := regexp.MatchString(pattern, str)
        if matched {
            return false
        }
    }
    
    return true
}

// XSS Prevention
func SanitizeHTML(input string) string {
    return sanitizer.Sanitize(input)
}

func ValidateAndSanitize(input string) (string, error) {
    // Remove script tags
    scriptRegex := regexp.MustCompile(`<script[^>]*>.*?</script>`)
    cleaned := scriptRegex.ReplaceAllString(input, "")
    
    // Remove event handlers
    eventRegex := regexp.MustCompile(`on\w+\s*=`)
    cleaned = eventRegex.ReplaceAllString(cleaned, "")
    
    // Sanitize with bluemonday
    cleaned = sanitizer.Sanitize(cleaned)
    
    return cleaned, nil
}

// Email Validation
func ValidateEmail(email string) error {
    _, err := mail.ParseAddress(email)
    return err
}

// File Upload Validation
func validateSafeFilename(fl validator.FieldLevel) bool {
    filename := fl.Field().String()
    
    // Check for path traversal
    if strings.Contains(filename, "..") {
        return false
    }
    
    // Check for null bytes
    if strings.Contains(filename, "\x00") {
        return false
    }
    
    // Must have extension
    if !strings.Contains(filename, ".") {
        return false
    }
    
    return true
}

func ValidateFileUpload(filename string, maxSize int64, allowedTypes []string) error {
    // Validate filename
    if err := validate.Var(filename, "required,safe_filename"); err != nil {
        return fmt.Errorf("invalid filename: %w", err)
    }
    
    // Check file extension
    ext := strings.ToLower(filename[strings.LastIndex(filename, "."):])
    allowed := false
    for _, allowedExt := range allowedTypes {
        if ext == allowedExt {
            allowed = true
            break
        }
    }
    
    if !allowed {
        return fmt.Errorf("file type %s not allowed", ext)
    }
    
    return nil
}

// Request Size Validation
func ValidateRequestSize(size int64, maxSize int64) error {
    if size > maxSize {
        return fmt.Errorf("request size %d exceeds maximum %d", size, maxSize)
    }
    return nil
}

// CSRF Token Validation
type CSRFValidator struct {
    tokenStore map[string]bool
}

func NewCSRFValidator() *CSRFValidator {
    return &CSRFValidator{
        tokenStore: make(map[string]bool),
    }
}

func (v *CSRFValidator) GenerateToken() string {
    token := generateRandomString(32)
    v.tokenStore[token] = true
    return token
}

func (v *CSRFValidator) ValidateToken(token string) bool {
    if _, exists := v.tokenStore[token]; exists {
        delete(v.tokenStore, token)  // One-time use
        return true
    }
    return false
}
```

### Validation Middleware (Go)

```go
// pkg/middleware/validation.go
package middleware

import (
    "context"
    "net/http"
    "strings"
    
    "ecommerce/pkg/validation"
)

func ValidationMiddleware() func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            // Request size validation
            if r.ContentLength > 10*1024*1024 { // 10MB
                http.Error(w, "Request too large", http.StatusRequestEntityTooLarge)
                return
            }
            
            // Sanitize query parameters
            query := r.URL.Query()
            for key, values := range query {
                for i, value := range values {
                    sanitized, _ := validation.ValidateAndSanitize(value)
                    query[key][i] = sanitized
                }
            }
            r.URL.RawQuery = query.Encode()
            
            // Add correlation ID
            correlationID := r.Header.Get("X-Correlation-ID")
            if correlationID == "" {
                correlationID = generateUUID()
                r.Header.Set("X-Correlation-ID", correlationID)
            }
            
            ctx := context.WithValue(r.Context(), "correlation_id", correlationID)
            next.ServeHTTP(w, r.WithContext(ctx))
        })
    }
}
```

### Validation Usage Example

```go
// User registration with validation
type RegisterRequest struct {
    Email    string `json:"email" validate:"required,email,no_sql_injection"`
    Password string `json:"password" validate:"required,min=8,max=72"`
    Name     string `json:"name" validate:"required,min=2,max=100,no_sql_injection"`
}

func (h *UserHandler) Register(w http.ResponseWriter, r *http.Request) {
    var req RegisterRequest
    if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
        http.Error(w, "Invalid request", http.StatusBadRequest)
        return
    }
    
    // Validate struct
    if err := validate.Struct(req); err != nil {
        http.Error(w, fmt.Sprintf("Validation error: %v", err), http.StatusBadRequest)
        return
    }
    
    // Sanitize name (in case of XSS attempt)
    req.Name, _ = validation.ValidateAndSanitize(req.Name)
    
    // Process registration...
}
```

This security implementation provides:
- ✅ HashiCorp Vault for secret management
- ✅ Automated secret rotation
- ✅ Kong security plugins (JWT, OAuth2, API Key, Rate Limiting)
- ✅ CORS and IP restriction
- ✅ Centralized input validation
- ✅ SQL injection prevention
- ✅ XSS prevention
- ✅ CSRF protection
- ✅ File upload validation
- ✅ Request size limits
