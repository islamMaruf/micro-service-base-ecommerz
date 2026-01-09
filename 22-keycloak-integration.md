# Keycloak SSO & Authentication Integration

Complete implementation of Keycloak for centralized authentication, authorization, and identity federation.

## Architecture Overview

```mermaid
graph TB
    subgraph "Client Applications"
        WEB[Next.js Web App]
        MOBILE[Mobile App]
        ADMIN[Admin Portal]
    end
    
    subgraph "Keycloak Realm"
        KC[Keycloak Server]
        
        subgraph "Realms"
            E_COMM[E-Commerce Realm]
            ADMIN_REALM[Admin Realm]
        end
        
        subgraph "Identity Providers"
            GOOGLE[Google OAuth]
            FACEBOOK[Facebook]
            GITHUB[GitHub]
        end
        
        KC --> E_COMM
        KC --> ADMIN_REALM
        E_COMM --> GOOGLE
        E_COMM --> FACEBOOK
        E_COMM --> GITHUB
    end
    
    subgraph "API Gateway"
        KONG[Kong Gateway<br/>OIDC Plugin]
    end
    
    subgraph "Microservices"
        USER[User Service]
        ORDER[Order Service]
        PAYMENT[Payment Service]
        ADMIN_SVC[Admin Service]
    end
    
    WEB --> KC
    MOBILE --> KC
    ADMIN --> KC
    
    WEB --> KONG
    MOBILE --> KONG
    ADMIN --> KONG
    
    KONG --> USER
    KONG --> ORDER
    KONG --> PAYMENT
    KONG --> ADMIN_SVC
    
    KONG -.verify token.-> KC
```

## Why Keycloak?

| Feature | Keycloak | Custom JWT Implementation |
|---------|----------|---------------------------|
| SSO | ✅ Built-in | ❌ Manual implementation |
| OAuth2/OIDC | ✅ Fully compliant | ⚠️ Partial implementation |
| Social Login | ✅ Pre-configured | ❌ Multiple SDK integrations |
| User Federation | ✅ LDAP, Active Directory | ❌ Not supported |
| MFA/2FA | ✅ Built-in (OTP, WebAuthn) | ❌ Manual implementation |
| User Management UI | ✅ Admin console | ❌ Custom UI needed |
| Token Management | ✅ Automatic refresh | ⚠️ Manual logic |
| Session Management | ✅ Distributed sessions | ⚠️ Redis-based workaround |
| Password Policies | ✅ Configurable | ❌ Manual validation |
| Audit Logs | ✅ Built-in | ❌ Custom logging |
| Standards Compliance | ✅ SAML, OIDC, OAuth2 | ⚠️ Limited |

## Deployment Architecture

### Docker Compose (Local Development)

```yaml
# docker-compose.yml
services:
  keycloak:
    image: quay.io/keycloak/keycloak:23.0
    container_name: keycloak
    environment:
      KEYCLOAK_ADMIN: admin
      KEYCLOAK_ADMIN_PASSWORD: admin123
      KC_DB: postgres
      KC_DB_URL: jdbc:postgresql://postgres:5432/keycloak
      KC_DB_USERNAME: keycloak
      KC_DB_PASSWORD: keycloak123
      KC_HOSTNAME: localhost
      KC_HTTP_ENABLED: true
      KC_HEALTH_ENABLED: true
      KC_METRICS_ENABLED: true
    ports:
      - "8080:8080"
      - "8443:8443"
    command: start-dev
    depends_on:
      - postgres
    networks:
      - ecommerce-network
  
  postgres:
    image: postgres:15
    container_name: keycloak-postgres
    environment:
      POSTGRES_DB: keycloak
      POSTGRES_USER: keycloak
      POSTGRES_PASSWORD: keycloak123
    volumes:
      - keycloak-db:/var/lib/postgresql/data
    networks:
      - ecommerce-network

volumes:
  keycloak-db:

networks:
  ecommerce-network:
    driver: bridge
```

### Kubernetes Deployment (Production)

```yaml
# keycloak-deployment.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: auth
  labels:
    istio-injection: enabled
---
apiVersion: v1
kind: Secret
metadata:
  name: keycloak-db-secret
  namespace: auth
type: Opaque
stringData:
  username: keycloak
  password: "${KEYCLOAK_DB_PASSWORD}"
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: keycloak
  namespace: auth
spec:
  serviceName: keycloak-headless
  replicas: 3
  selector:
    matchLabels:
      app: keycloak
  template:
    metadata:
      labels:
        app: keycloak
    spec:
      containers:
      - name: keycloak
        image: quay.io/keycloak/keycloak:23.0
        args:
          - start
          - --cache-stack=kubernetes
          - --auto-build
        env:
        - name: KEYCLOAK_ADMIN
          value: admin
        - name: KEYCLOAK_ADMIN_PASSWORD
          valueFrom:
            secretKeyRef:
              name: keycloak-admin-secret
              key: password
        - name: KC_DB
          value: postgres
        - name: KC_DB_URL
          value: jdbc:postgresql://postgres:5432/keycloak
        - name: KC_DB_USERNAME
          valueFrom:
            secretKeyRef:
              name: keycloak-db-secret
              key: username
        - name: KC_DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: keycloak-db-secret
              key: password
        - name: KC_HOSTNAME
          value: auth.ecommerce.com
        - name: KC_PROXY
          value: edge
        - name: KC_HEALTH_ENABLED
          value: "true"
        - name: KC_METRICS_ENABLED
          value: "true"
        - name: JAVA_OPTS_APPEND
          value: "-Djgroups.dns.query=keycloak-headless"
        ports:
        - name: http
          containerPort: 8080
        - name: https
          containerPort: 8443
        - name: jgroups
          containerPort: 7600
        readinessProbe:
          httpGet:
            path: /health/ready
            port: 8080
          initialDelaySeconds: 60
          periodSeconds: 10
        livenessProbe:
          httpGet:
            path: /health/live
            port: 8080
          initialDelaySeconds: 120
          periodSeconds: 30
        resources:
          requests:
            cpu: 500m
            memory: 1Gi
          limits:
            cpu: 2000m
            memory: 2Gi
---
apiVersion: v1
kind: Service
metadata:
  name: keycloak
  namespace: auth
spec:
  type: ClusterIP
  selector:
    app: keycloak
  ports:
  - name: http
    port: 8080
    targetPort: 8080
  - name: https
    port: 8443
    targetPort: 8443
---
apiVersion: v1
kind: Service
metadata:
  name: keycloak-headless
  namespace: auth
spec:
  clusterIP: None
  selector:
    app: keycloak
  ports:
  - name: http
    port: 8080
  - name: jgroups
    port: 7600
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: keycloak-ingress
  namespace: auth
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
    nginx.ingress.kubernetes.io/proxy-buffer-size: "128k"
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - auth.ecommerce.com
    secretName: keycloak-tls
  rules:
  - host: auth.ecommerce.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: keycloak
            port:
              number: 8080
```

## Realm Configuration

### E-Commerce Realm Setup

```json
{
  "realm": "ecommerce",
  "enabled": true,
  "sslRequired": "external",
  "registrationAllowed": true,
  "registrationEmailAsUsername": true,
  "rememberMe": true,
  "verifyEmail": true,
  "loginWithEmailAllowed": true,
  "duplicateEmailsAllowed": false,
  "resetPasswordAllowed": true,
  "editUsernameAllowed": false,
  "bruteForceProtected": true,
  "permanentLockout": false,
  "maxFailureWaitSeconds": 900,
  "minimumQuickLoginWaitSeconds": 60,
  "waitIncrementSeconds": 60,
  "quickLoginCheckMilliSeconds": 1000,
  "maxDeltaTimeSeconds": 43200,
  "failureFactor": 5,
  "accessTokenLifespan": 300,
  "accessTokenLifespanForImplicitFlow": 900,
  "ssoSessionIdleTimeout": 1800,
  "ssoSessionMaxLifespan": 36000,
  "offlineSessionIdleTimeout": 2592000,
  "accessCodeLifespan": 60,
  "accessCodeLifespanUserAction": 300,
  "accessCodeLifespanLogin": 1800,
  "actionTokenGeneratedByAdminLifespan": 43200,
  "actionTokenGeneratedByUserLifespan": 300,
  "enabled2FA": true
}
```

### Client Configuration (Next.js App)

```json
{
  "clientId": "ecommerce-web",
  "name": "E-Commerce Web Application",
  "description": "Next.js frontend application",
  "rootUrl": "https://ecommerce.com",
  "adminUrl": "https://ecommerce.com",
  "baseUrl": "/",
  "surrogateAuthRequired": false,
  "enabled": true,
  "alwaysDisplayInConsole": false,
  "clientAuthenticatorType": "client-secret",
  "secret": "**********",
  "redirectUris": [
    "https://ecommerce.com/*",
    "http://localhost:3000/*"
  ],
  "webOrigins": [
    "https://ecommerce.com",
    "http://localhost:3000"
  ],
  "protocol": "openid-connect",
  "attributes": {
    "saml.assertion.signature": "false",
    "saml.multivalued.roles": "false",
    "saml.force.post.binding": "false",
    "saml.encrypt": "false",
    "saml.server.signature": "false",
    "saml.server.signature.keyinfo.ext": "false",
    "exclude.session.state.from.auth.response": "false",
    "saml_force_name_id_format": "false",
    "saml.client.signature": "false",
    "tls.client.certificate.bound.access.tokens": "false",
    "saml.authnstatement": "false",
    "display.on.consent.screen": "false",
    "saml.onetimeuse.condition": "false",
    "pkce.code.challenge.method": "S256"
  },
  "authenticationFlowBindingOverrides": {},
  "fullScopeAllowed": true,
  "nodeReRegistrationTimeout": -1,
  "defaultClientScopes": [
    "web-origins",
    "profile",
    "roles",
    "email"
  ],
  "optionalClientScopes": [
    "address",
    "phone",
    "offline_access",
    "microprofile-jwt"
  ]
}
```

## Kong OIDC Plugin Integration

### Plugin Configuration

```yaml
# kong-oidc-plugin.yaml
apiVersion: configuration.konghq.com/v1
kind: KongPlugin
metadata:
  name: oidc-keycloak
  namespace: gateway
plugin: openid-connect
config:
  issuer: https://auth.ecommerce.com/realms/ecommerce
  client_id: kong-gateway
  client_secret:
    secret: kong-oidc-secret
    key: client-secret
  ssl_verify: true
  scopes:
    - openid
    - profile
    - email
  bearer_only: true
  introspection_endpoint: https://auth.ecommerce.com/realms/ecommerce/protocol/openid-connect/token/introspect
  discovery: https://auth.ecommerce.com/realms/ecommerce/.well-known/openid-configuration
  token_cache_time: 300
  anonymous: ""
  run_on_preflight: false
  consumer_claim: ["preferred_username"]
  leeway: 0
---
apiVersion: v1
kind: Secret
metadata:
  name: kong-oidc-secret
  namespace: gateway
type: Opaque
stringData:
  client-secret: "${KONG_OIDC_CLIENT_SECRET}"
---
apiVersion: configuration.konghq.com/v1
kind: KongIngress
metadata:
  name: api-ingress
  namespace: gateway
upstream:
  algorithm: round-robin
proxy:
  path: /
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: api-gateway
  namespace: gateway
  annotations:
    konghq.com/plugins: oidc-keycloak,rate-limiting-global
    konghq.com/strip-path: "true"
spec:
  ingressClassName: kong
  rules:
  - host: api.ecommerce.com
    http:
      paths:
      - path: /api/users
        pathType: Prefix
        backend:
          service:
            name: user-service
            port:
              number: 8001
      - path: /api/orders
        pathType: Prefix
        backend:
          service:
            name: order-service
            port:
              number: 9002
```

## Service Integration

### Go Service (Order Service)

```go
// internal/middleware/auth.go
package middleware

import (
    "context"
    "crypto/rsa"
    "encoding/base64"
    "encoding/json"
    "fmt"
    "math/big"
    "net/http"
    "strings"
    "time"
    
    "github.com/golang-jwt/jwt/v5"
)

type KeycloakClaims struct {
    jwt.RegisteredClaims
    Email             string                 `json:"email"`
    EmailVerified     bool                   `json:"email_verified"`
    PreferredUsername string                 `json:"preferred_username"`
    Name              string                 `json:"name"`
    GivenName         string                 `json:"given_name"`
    FamilyName        string                 `json:"family_name"`
    RealmAccess       map[string]interface{} `json:"realm_access"`
    ResourceAccess    map[string]interface{} `json:"resource_access"`
}

type JWK struct {
    Kid string   `json:"kid"`
    Kty string   `json:"kty"`
    Alg string   `json:"alg"`
    Use string   `json:"use"`
    N   string   `json:"n"`
    E   string   `json:"e"`
}

type JWKS struct {
    Keys []JWK `json:"keys"`
}

var (
    jwksCache     *JWKS
    jwksCacheTime time.Time
    jwksCacheTTL  = 1 * time.Hour
)

func KeycloakAuthMiddleware(keycloakURL, realm string) func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            authHeader := r.Header.Get("Authorization")
            if authHeader == "" {
                http.Error(w, "Missing authorization header", http.StatusUnauthorized)
                return
            }
            
            tokenString := strings.TrimPrefix(authHeader, "Bearer ")
            if tokenString == authHeader {
                http.Error(w, "Invalid authorization format", http.StatusUnauthorized)
                return
            }
            
            // Parse and validate token
            claims, err := validateToken(tokenString, keycloakURL, realm)
            if err != nil {
                http.Error(w, fmt.Sprintf("Invalid token: %v", err), http.StatusUnauthorized)
                return
            }
            
            // Add claims to context
            ctx := context.WithValue(r.Context(), "user_id", claims.Subject)
            ctx = context.WithValue(ctx, "email", claims.Email)
            ctx = context.WithValue(ctx, "username", claims.PreferredUsername)
            ctx = context.WithValue(ctx, "claims", claims)
            
            next.ServeHTTP(w, r.WithContext(ctx))
        })
    }
}

func validateToken(tokenString, keycloakURL, realm string) (*KeycloakClaims, error) {
    // Parse token without validation first to get kid
    token, _, err := new(jwt.Parser).ParseUnverified(tokenString, &KeycloakClaims{})
    if err != nil {
        return nil, fmt.Errorf("failed to parse token: %w", err)
    }
    
    kid, ok := token.Header["kid"].(string)
    if !ok {
        return nil, fmt.Errorf("missing kid in token header")
    }
    
    // Get public key
    publicKey, err := getPublicKey(kid, keycloakURL, realm)
    if err != nil {
        return nil, fmt.Errorf("failed to get public key: %w", err)
    }
    
    // Validate token
    claims := &KeycloakClaims{}
    parsedToken, err := jwt.ParseWithClaims(tokenString, claims, func(token *jwt.Token) (interface{}, error) {
        if _, ok := token.Method.(*jwt.SigningMethodRSA); !ok {
            return nil, fmt.Errorf("unexpected signing method: %v", token.Header["alg"])
        }
        return publicKey, nil
    })
    
    if err != nil || !parsedToken.Valid {
        return nil, fmt.Errorf("invalid token: %w", err)
    }
    
    return claims, nil
}

func getPublicKey(kid, keycloakURL, realm string) (*rsa.PublicKey, error) {
    // Check cache
    if jwksCache != nil && time.Since(jwksCacheTime) < jwksCacheTTL {
        for _, key := range jwksCache.Keys {
            if key.Kid == kid {
                return convertJWKToPublicKey(key)
            }
        }
    }
    
    // Fetch JWKS
    jwksURL := fmt.Sprintf("%s/realms/%s/protocol/openid-connect/certs", keycloakURL, realm)
    resp, err := http.Get(jwksURL)
    if err != nil {
        return nil, err
    }
    defer resp.Body.Close()
    
    var jwks JWKS
    if err := json.NewDecoder(resp.Body).Decode(&jwks); err != nil {
        return nil, err
    }
    
    // Update cache
    jwksCache = &jwks
    jwksCacheTime = time.Now()
    
    // Find matching key
    for _, key := range jwks.Keys {
        if key.Kid == kid {
            return convertJWKToPublicKey(key)
        }
    }
    
    return nil, fmt.Errorf("key not found: %s", kid)
}

func convertJWKToPublicKey(jwk JWK) (*rsa.PublicKey, error) {
    nBytes, err := base64.RawURLEncoding.DecodeString(jwk.N)
    if err != nil {
        return nil, err
    }
    
    eBytes, err := base64.RawURLEncoding.DecodeString(jwk.E)
    if err != nil {
        return nil, err
    }
    
    n := new(big.Int).SetBytes(nBytes)
    e := new(big.Int).SetBytes(eBytes).Int64()
    
    return &rsa.PublicKey{
        N: n,
        E: int(e),
    }, nil
}

// Role-based authorization
func RequireRole(role string) func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            claims, ok := r.Context().Value("claims").(*KeycloakClaims)
            if !ok {
                http.Error(w, "Unauthorized", http.StatusUnauthorized)
                return
            }
            
            realmAccess, ok := claims.RealmAccess["roles"].([]interface{})
            if !ok {
                http.Error(w, "Forbidden", http.StatusForbidden)
                return
            }
            
            hasRole := false
            for _, r := range realmAccess {
                if roleStr, ok := r.(string); ok && roleStr == role {
                    hasRole = true
                    break
                }
            }
            
            if !hasRole {
                http.Error(w, "Forbidden: insufficient permissions", http.StatusForbidden)
                return
            }
            
            next.ServeHTTP(w, r)
        })
    }
}
```

### Laravel Service (User Service)

```php
<?php
// config/keycloak.php

return [
    'realm_url' => env('KEYCLOAK_REALM_URL', 'https://auth.ecommerce.com/realms/ecommerce'),
    'client_id' => env('KEYCLOAK_CLIENT_ID', 'user-service'),
    'client_secret' => env('KEYCLOAK_CLIENT_SECRET'),
    'cache_ttl' => env('KEYCLOAK_CACHE_TTL', 3600),
];
```

```php
<?php
// app/Http/Middleware/KeycloakAuth.php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Http;
use Firebase\JWT\JWT;
use Firebase\JWT\Key;

class KeycloakAuth
{
    public function handle(Request $request, Closure $next, ...$roles)
    {
        $token = $request->bearerToken();
        
        if (!$token) {
            return response()->json(['error' => 'Unauthorized'], 401);
        }
        
        try {
            $claims = $this->validateToken($token);
            
            // Check roles if specified
            if (!empty($roles) && !$this->hasAnyRole($claims, $roles)) {
                return response()->json(['error' => 'Forbidden'], 403);
            }
            
            // Attach user info to request
            $request->attributes->add([
                'user_id' => $claims->sub,
                'email' => $claims->email,
                'username' => $claims->preferred_username,
                'roles' => $claims->realm_access->roles ?? [],
            ]);
            
            return $next($request);
            
        } catch (\Exception $e) {
            return response()->json(['error' => 'Invalid token: ' . $e->getMessage()], 401);
        }
    }
    
    private function validateToken(string $token): object
    {
        $publicKey = $this->getPublicKey();
        return JWT::decode($token, new Key($publicKey, 'RS256'));
    }
    
    private function getPublicKey(): string
    {
        return Cache::remember('keycloak_public_key', config('keycloak.cache_ttl'), function () {
            $response = Http::get(config('keycloak.realm_url') . '/protocol/openid-connect/certs');
            $jwks = $response->json();
            
            // Get first key (typically the active signing key)
            $jwk = $jwks['keys'][0];
            
            // Convert JWK to PEM format
            return $this->jwkToPem($jwk);
        });
    }
    
    private function jwkToPem(array $jwk): string
    {
        $n = JWT::urlsafeB64Decode($jwk['n']);
        $e = JWT::urlsafeB64Decode($jwk['e']);
        
        // Build RSA public key in PEM format
        // (Simplified - use library like phpseclib for production)
        $rsa = new \phpseclib3\Crypt\RSA();
        $rsa->loadKey([
            'n' => new \phpseclib3\Math\BigInteger($n, 256),
            'e' => new \phpseclib3\Math\BigInteger($e, 256)
        ]);
        
        return $rsa->getPublicKey();
    }
    
    private function hasAnyRole(object $claims, array $roles): bool
    {
        $userRoles = $claims->realm_access->roles ?? [];
        return !empty(array_intersect($roles, $userRoles));
    }
}
```

### Next.js Frontend

```typescript
// lib/keycloak.ts
import Keycloak from 'keycloak-js';

const keycloakConfig = {
  url: process.env.NEXT_PUBLIC_KEYCLOAK_URL!,
  realm: process.env.NEXT_PUBLIC_KEYCLOAK_REALM!,
  clientId: process.env.NEXT_PUBLIC_KEYCLOAK_CLIENT_ID!,
};

const keycloak = new Keycloak(keycloakConfig);

export default keycloak;
```

```typescript
// app/providers/AuthProvider.tsx
'use client';

import { ReactNode, useEffect, useState } from 'react';
import keycloak from '@/lib/keycloak';
import { AuthContext } from '@/contexts/AuthContext';

export function AuthProvider({ children }: { children: ReactNode }) {
  const [authenticated, setAuthenticated] = useState(false);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    keycloak
      .init({
        onLoad: 'check-sso',
        silentCheckSsoRedirectUri: window.location.origin + '/silent-check-sso.html',
        pkceMethod: 'S256',
      })
      .then((auth) => {
        setAuthenticated(auth);
        setLoading(false);

        if (auth) {
          // Refresh token every 5 minutes
          setInterval(() => {
            keycloak.updateToken(300).catch(() => {
              console.error('Failed to refresh token');
            });
          }, 60000);
        }
      });
  }, []);

  const login = () => keycloak.login();
  const logout = () => keycloak.logout();
  const register = () => keycloak.register();

  return (
    <AuthContext.Provider
      value={{
        authenticated,
        loading,
        user: keycloak.tokenParsed,
        token: keycloak.token,
        login,
        logout,
        register,
      }}
    >
      {children}
    </AuthContext.Provider>
  );
}
```

```typescript
// middleware.ts
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';

export function middleware(request: NextRequest) {
  const token = request.cookies.get('KEYCLOAK_SESSION');

  // Protected routes
  if (request.nextUrl.pathname.startsWith('/dashboard') && !token) {
    return NextResponse.redirect(new URL('/login', request.url));
  }

  // Admin routes
  if (request.nextUrl.pathname.startsWith('/admin') && !hasAdminRole(token)) {
    return NextResponse.redirect(new URL('/forbidden', request.url));
  }

  return NextResponse.next();
}

function hasAdminRole(token: any): boolean {
  // Validate token and check roles
  // Implementation depends on your token validation strategy
  return false;
}
```

## User Roles & Permissions

### Realm Roles

```json
{
  "roles": {
    "realm": [
      {
        "name": "customer",
        "description": "Regular customer role",
        "composite": false
      },
      {
        "name": "admin",
        "description": "Administrator role",
        "composite": true,
        "composites": {
          "realm": ["customer", "order_manager", "product_manager"]
        }
      },
      {
        "name": "order_manager",
        "description": "Can manage orders",
        "composite": false
      },
      {
        "name": "product_manager",
        "description": "Can manage products",
        "composite": false
      },
      {
        "name": "support",
        "description": "Customer support role",
        "composite": false
      }
    ]
  }
}
```

### Role Mapping Strategy

| Service Endpoint | Required Role | Description |
|-----------------|---------------|-------------|
| `GET /api/products` | None (public) | Browse products |
| `POST /api/cart` | customer | Add to cart |
| `POST /api/orders` | customer | Place order |
| `GET /api/orders/my` | customer | View own orders |
| `GET /api/admin/orders` | order_manager | View all orders |
| `POST /api/admin/products` | product_manager | Create product |
| `DELETE /api/admin/users` | admin | Delete users |

## Monitoring & Metrics

### Keycloak Metrics (Prometheus)

```yaml
# ServiceMonitor for Keycloak
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: keycloak-metrics
  namespace: auth
spec:
  selector:
    matchLabels:
      app: keycloak
  endpoints:
  - port: http
    path: /metrics
    interval: 30s
```

### Key Metrics to Monitor

- `keycloak_logins_total`: Total login attempts
- `keycloak_failed_login_attempts_total`: Failed logins
- `keycloak_registered_users_total`: User registrations
- `keycloak_sessions_active`: Active sessions
- `keycloak_code_to_token_total`: Token exchanges
- `keycloak_client_logins_total{client="ecommerce-web"}`: Client-specific logins

### Grafana Dashboard

```json
{
  "dashboard": {
    "title": "Keycloak Authentication",
    "panels": [
      {
        "title": "Active Sessions",
        "targets": [{
          "expr": "keycloak_sessions_active"
        }]
      },
      {
        "title": "Login Rate",
        "targets": [{
          "expr": "rate(keycloak_logins_total[5m])"
        }]
      },
      {
        "title": "Failed Login Rate",
        "targets": [{
          "expr": "rate(keycloak_failed_login_attempts_total[5m])"
        }]
      }
    ]
  }
}
```

## Security Best Practices

### 1. Token Configuration
- ✅ Access token: 5 minutes
- ✅ Refresh token: 30 minutes
- ✅ SSO session: 30 minutes idle, 10 hours max
- ✅ Offline token: 30 days

### 2. Brute Force Protection
- ✅ Enable brute force detection
- ✅ Max failures: 5 attempts
- ✅ Wait time: 15 minutes
- ✅ Permanent lockout: After 10 failures

### 3. Password Policies
- ✅ Minimum length: 12 characters
- ✅ Require uppercase, lowercase, digits, special chars
- ✅ Password history: 5 previous passwords
- ✅ Expire password: 90 days

### 4. MFA/2FA
- ✅ OTP (Google Authenticator, Authy)
- ✅ WebAuthn (hardware keys, biometrics)
- ✅ SMS (Twilio integration)
- ✅ Conditional MFA based on risk

### 5. Session Management
- ✅ Revoke refresh token on logout
- ✅ Clear SSO cookies
- ✅ Backchannel logout support
- ✅ Session monitoring and forced logout

## Migration from Custom JWT

### Phase 1: Parallel Running (Week 1-2)
1. Deploy Keycloak alongside existing JWT system
2. Configure realms and clients
3. Test authentication flows in staging

### Phase 2: Gradual Migration (Week 3-4)
1. Update Kong to support both JWT and OIDC
2. Migrate user accounts (export/import)
3. Update frontend to use Keycloak SDK
4. Route 10% → 50% → 100% traffic to Keycloak

### Phase 3: Cleanup (Week 5)
1. Remove custom JWT logic from services
2. Deprecate old auth endpoints
3. Update documentation
4. Monitor for issues

## Benefits Summary

✅ **Reduced Development Time**: 3-6 months saved vs custom implementation  
✅ **Enterprise-Grade Security**: OIDC/OAuth2 compliance, MFA, brute force protection  
✅ **Scalability**: Handles 10k+ concurrent sessions, horizontal scaling  
✅ **User Experience**: SSO, social login, remember me, password reset  
✅ **Compliance**: GDPR-ready user management, audit logs  
✅ **Flexibility**: LDAP/AD integration, custom themes, extensions  
✅ **Monitoring**: Built-in metrics, session tracking, audit events  
✅ **Cost-Effective**: Open-source, no licensing fees

---

**Next Steps**: Deploy Keycloak in staging, configure realm, test authentication flows with frontend and services.
