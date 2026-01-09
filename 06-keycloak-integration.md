# Keycloak Authentication & Authorization Integration

## Overview

**Keycloak Version**: 23.x  
**Port**: 8080  
**Protocol**: OAuth2/OIDC  
**Realm**: ecommerce  
**Token Type**: JWT  
**Session Management**: Server-side sessions + Redis cache

---

## Architecture

```mermaid
graph TB
    User[User/Browser]
    Frontend[Frontend Service :3000]
    Kong[Kong API Gateway :8000]
    Keycloak[Keycloak :8080]
    
    subgraph "Backend Services"
        UserSvc[User Service :9001]
        ProductSvc[Product Service :9002]
        CartSvc[Cart Service :9004]
        OrderSvc[Order Service :9005]
        AdminSvc[Admin Service :9013]
    end
    
    Redis[(Redis Cache)]
    DB[(PostgreSQL)]
    
    User --> Frontend
    Frontend --> Kong
    Frontend --> Keycloak
    Kong --> Keycloak
    
    Kong --> UserSvc
    Kong --> ProductSvc
    Kong --> CartSvc
    Kong --> OrderSvc
    Kong --> AdminSvc
    
    Keycloak --> Redis
    Keycloak --> DB
    
    UserSvc --> Keycloak
    AdminSvc --> Keycloak
```

---

## Keycloak Realm Configuration

### Realm: ecommerce

```json
{
  "realm": "ecommerce",
  "enabled": true,
  "displayName": "E-Commerce Platform",
  "displayNameHtml": "<strong>E-Commerce</strong> Platform",
  "accessTokenLifespan": 900,
  "accessTokenLifespanForImplicitFlow": 900,
  "ssoSessionIdleTimeout": 1800,
  "ssoSessionMaxLifespan": 36000,
  "offlineSessionIdleTimeout": 2592000,
  "refreshTokenMaxReuse": 0,
  "accessCodeLifespan": 60,
  "accessCodeLifespanUserAction": 300,
  "accessCodeLifespanLogin": 1800,
  "notBefore": 0,
  "revokeRefreshToken": false,
  "refreshTokenMaxReuse": 0,
  "sslRequired": "external",
  "registrationAllowed": true,
  "registrationEmailAsUsername": false,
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
  "failureFactor": 5
}
```

---

## Client Configurations

### 1. Frontend Client (Public)

**Client ID**: `frontend-client`  
**Type**: Public (No client secret)  
**Protocol**: openid-connect  
**Access Type**: Public

```json
{
  "clientId": "frontend-client",
  "name": "Frontend Application",
  "enabled": true,
  "protocol": "openid-connect",
  "publicClient": true,
  "standardFlowEnabled": true,
  "implicitFlowEnabled": false,
  "directAccessGrantsEnabled": true,
  "serviceAccountsEnabled": false,
  "authorizationServicesEnabled": false,
  "redirectUris": [
    "http://localhost:3000/*",
    "https://ecommerz.com/*",
    "https://app.ecommerz.com/*"
  ],
  "webOrigins": [
    "http://localhost:3000",
    "https://ecommerz.com",
    "https://app.ecommerz.com"
  ],
  "attributes": {
    "pkce.code.challenge.method": "S256",
    "post.logout.redirect.uris": "http://localhost:3000/+##https://ecommerz.com/+"
  },
  "defaultClientScopes": [
    "web-origins",
    "profile",
    "roles",
    "email"
  ],
  "optionalClientScopes": [
    "address",
    "phone",
    "offline_access"
  ]
}
```

### 2. API Gateway Client (Confidential)

**Client ID**: `api-gateway`  
**Type**: Confidential (Has client secret)  
**Protocol**: openid-connect  
**Access Type**: Confidential

```json
{
  "clientId": "api-gateway",
  "name": "Kong API Gateway",
  "enabled": true,
  "protocol": "openid-connect",
  "publicClient": false,
  "standardFlowEnabled": false,
  "implicitFlowEnabled": false,
  "directAccessGrantsEnabled": false,
  "serviceAccountsEnabled": true,
  "authorizationServicesEnabled": true,
  "secret": "your-gateway-secret-here",
  "attributes": {
    "oauth2.device.authorization.grant.enabled": false,
    "oidc.ciba.grant.enabled": false
  }
}
```

### 3. Backend Service Clients (Confidential)

Each backend service has its own client for service-to-service authentication:

```json
{
  "clientId": "user-service",
  "name": "User Service",
  "enabled": true,
  "protocol": "openid-connect",
  "publicClient": false,
  "serviceAccountsEnabled": true,
  "authorizationServicesEnabled": false,
  "secret": "user-service-secret"
}
```

Similarly for:
- `product-service`
- `cart-service`
- `order-service`
- `payment-service`
- `inventory-service`
- `notification-service`
- `analytics-service`
- `admin-service`

### 4. Mobile App Client (Public with PKCE)

**Client ID**: `mobile-app`  
**Type**: Public (PKCE enabled)  

```json
{
  "clientId": "mobile-app",
  "name": "Mobile Application",
  "enabled": true,
  "protocol": "openid-connect",
  "publicClient": true,
  "standardFlowEnabled": true,
  "directAccessGrantsEnabled": false,
  "attributes": {
    "pkce.code.challenge.method": "S256"
  },
  "redirectUris": [
    "ecommerz://oauth/callback",
    "com.ecommerz.app://oauth/callback"
  ]
}
```

---

## Roles Configuration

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
          "realm": ["customer"]
        }
      },
      {
        "name": "vendor",
        "description": "Product vendor role",
        "composite": false
      },
      {
        "name": "support",
        "description": "Customer support role",
        "composite": false
      },
      {
        "name": "moderator",
        "description": "Content moderator role",
        "composite": false
      }
    ]
  }
}
```

### Client Roles (for admin-service)

```json
{
  "clientId": "admin-service",
  "roles": [
    {
      "name": "manage-products",
      "description": "Can manage product catalog"
    },
    {
      "name": "manage-orders",
      "description": "Can manage orders"
    },
    {
      "name": "manage-users",
      "description": "Can manage users"
    },
    {
      "name": "view-analytics",
      "description": "Can view analytics dashboard"
    },
    {
      "name": "manage-reviews",
      "description": "Can moderate reviews"
    }
  ]
}
```

---

## User Attributes & Claims

### Custom User Attributes

```json
{
  "attributes": {
    "phone": [""],
    "phone_verified": ["false"],
    "customer_type": ["regular"],
    "loyalty_tier": ["bronze"],
    "marketing_consent": ["false"],
    "account_status": ["active"]
  }
}
```

### Protocol Mappers (JWT Claims)

```json
{
  "protocolMappers": [
    {
      "name": "user-id",
      "protocol": "openid-connect",
      "protocolMapper": "oidc-usermodel-attribute-mapper",
      "config": {
        "user.attribute": "id",
        "claim.name": "user_id",
        "jsonType.label": "String",
        "id.token.claim": "true",
        "access.token.claim": "true"
      }
    },
    {
      "name": "customer-type",
      "protocol": "openid-connect",
      "protocolMapper": "oidc-usermodel-attribute-mapper",
      "config": {
        "user.attribute": "customer_type",
        "claim.name": "customer_type",
        "jsonType.label": "String",
        "id.token.claim": "true",
        "access.token.claim": "true"
      }
    },
    {
      "name": "loyalty-tier",
      "protocol": "openid-connect",
      "protocolMapper": "oidc-usermodel-attribute-mapper",
      "config": {
        "user.attribute": "loyalty_tier",
        "claim.name": "loyalty_tier",
        "jsonType.label": "String",
        "access.token.claim": "true"
      }
    },
    {
      "name": "roles",
      "protocol": "openid-connect",
      "protocolMapper": "oidc-usermodel-realm-role-mapper",
      "config": {
        "claim.name": "roles",
        "jsonType.label": "String",
        "multivalued": "true",
        "access.token.claim": "true"
      }
    }
  ]
}
```

---

## Authentication Flows

### 1. User Registration Flow

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant Keycloak
    participant UserService
    participant EmailService
    
    User->>Frontend: Fill registration form
    Frontend->>Keycloak: POST /realms/ecommerce/register
    Note over Keycloak: Create user account<br/>Status: UNVERIFIED
    Keycloak->>UserService: Webhook: user.created
    UserService->>UserService: Create user profile
    Keycloak->>EmailService: Send verification email
    EmailService-->>User: Email with verification link
    User->>Keycloak: Click verification link
    Keycloak->>Keycloak: Mark email as verified
    Keycloak->>UserService: Webhook: email.verified
    UserService->>UserService: Update user status
    Keycloak-->>Frontend: Redirect to login
```

### 2. Username/Password Login Flow

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant Keycloak
    participant Redis
    participant UserService
    
    User->>Frontend: Enter credentials
    Frontend->>Keycloak: POST /realms/ecommerce/protocol/openid-connect/token<br/>(grant_type=password)
    Keycloak->>Keycloak: Validate credentials
    Keycloak->>Keycloak: Check MFA if enabled
    Keycloak->>Redis: Cache session
    Keycloak-->>Frontend: JWT tokens (access + refresh)
    Frontend->>Frontend: Store tokens securely
    Frontend->>UserService: GET /users/me<br/>(Authorization: Bearer token)
    UserService->>Keycloak: Validate token (introspection)
    Keycloak-->>UserService: Token valid + user info
    UserService-->>Frontend: User profile data
    Frontend-->>User: Dashboard
```

### 3. OAuth2 Social Login (Google) Flow

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant Keycloak
    participant Google
    participant UserService
    
    User->>Frontend: Click "Login with Google"
    Frontend->>Keycloak: GET /realms/ecommerce/protocol/openid-connect/auth?<br/>client_id=frontend-client&<br/>response_type=code&<br/>redirect_uri=http://localhost:3000/callback&<br/>kc_idp_hint=google
    Keycloak-->>User: Redirect to Google login
    User->>Google: Authenticate with Google
    Google-->>Keycloak: Authorization code
    Keycloak->>Google: Exchange code for Google token
    Google-->>Keycloak: Google access token
    Keycloak->>Google: GET user info
    Google-->>Keycloak: User profile (email, name, picture)
    Keycloak->>Keycloak: Link or create user account
    Keycloak->>UserService: Webhook: user.created/linked
    UserService->>UserService: Sync user profile
    Keycloak-->>Frontend: Redirect with auth code
    Frontend->>Keycloak: POST /token (exchange code)
    Keycloak-->>Frontend: JWT tokens
```

### 4. Token Refresh Flow

```mermaid
sequenceDiagram
    participant Frontend
    participant Keycloak
    participant Redis
    
    Frontend->>Frontend: Access token expired
    Frontend->>Keycloak: POST /realms/ecommerce/protocol/openid-connect/token<br/>(grant_type=refresh_token)
    Keycloak->>Redis: Check refresh token validity
    Redis-->>Keycloak: Token valid
    Keycloak->>Keycloak: Generate new access token
    Keycloak->>Redis: Update session
    Keycloak-->>Frontend: New access token + refresh token
    Frontend->>Frontend: Update stored tokens
```

### 5. Logout Flow

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant Keycloak
    participant Redis
    participant Kong
    
    User->>Frontend: Click logout
    Frontend->>Kong: GET /auth/logout<br/>(Authorization: Bearer token)
    Kong->>Keycloak: POST /realms/ecommerce/protocol/openid-connect/logout
    Keycloak->>Redis: Invalidate session
    Keycloak-->>Kong: 204 No Content
    Kong-->>Frontend: Logout successful
    Frontend->>Frontend: Clear local storage
    Frontend-->>User: Redirect to login page
```

### 6. Service-to-Service Authentication

```mermaid
sequenceDiagram
    participant OrderService
    participant Keycloak
    participant InventoryService
    
    OrderService->>Keycloak: POST /token<br/>(grant_type=client_credentials)<br/>client_id=order-service<br/>client_secret=xxx
    Keycloak-->>OrderService: Service access token
    OrderService->>InventoryService: POST /inventory/reserve<br/>(Authorization: Bearer service-token)
    InventoryService->>Keycloak: Introspect token
    Keycloak-->>InventoryService: Token valid + client info
    InventoryService->>InventoryService: Process request
    InventoryService-->>OrderService: Reservation confirmed
```

---

## Token Structure

### Access Token (JWT)

```json
{
  "exp": 1704996000,
  "iat": 1704994200,
  "jti": "a5b3c8d2-e1f4-4a7b-9c6d-2e5f8a3b1c4d",
  "iss": "http://localhost:8080/realms/ecommerce",
  "aud": ["frontend-client", "api-gateway"],
  "sub": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
  "typ": "Bearer",
  "azp": "frontend-client",
  "session_state": "8a7b6c5d-4e3f-2a1b-9c8d-7e6f5a4b3c2d",
  "acr": "1",
  "allowed-origins": ["http://localhost:3000"],
  "realm_access": {
    "roles": ["customer"]
  },
  "resource_access": {
    "admin-service": {
      "roles": ["view-analytics"]
    }
  },
  "scope": "openid profile email",
  "sid": "8a7b6c5d-4e3f-2a1b-9c8d-7e6f5a4b3c2d",
  "email_verified": true,
  "name": "John Doe",
  "preferred_username": "johndoe",
  "given_name": "John",
  "family_name": "Doe",
  "email": "john.doe@example.com",
  "user_id": "12345",
  "customer_type": "regular",
  "loyalty_tier": "gold"
}
```

### Refresh Token (Opaque)

```
eyJhbGciOiJIUzI1NiIsInR5cCIgOiAiSldUIiwia2lkIiA6ICJhZDg3YjJjMy0zNDU2LTRhYmMtODkwMS1kZWY5ODc2NTQzMjEifQ...
```

---

## Kong Integration

### JWT Plugin Configuration

```yaml
# Kong JWT plugin for token validation
plugins:
  - name: jwt
    config:
      uri_param_names:
        - jwt
      cookie_names: []
      key_claim_name: kid
      secret_is_base64: false
      claims_to_verify:
        - exp
      run_on_preflight: true
      maximum_expiration: 0
      header_names:
        - authorization
```

### OIDC Plugin Configuration

```yaml
# Kong OpenID Connect plugin
plugins:
  - name: openid-connect
    config:
      issuer: http://keycloak:8080/realms/ecommerce
      client_id: api-gateway
      client_secret: your-gateway-secret
      discovery: http://keycloak:8080/realms/ecommerce/.well-known/openid-configuration
      introspection_endpoint: http://keycloak:8080/realms/ecommerce/protocol/openid-connect/token/introspect
      bearer_only: yes
      ssl_verify: no
      session_secret: random-secret-here
      cache_ttl: 300
      token_endpoint_auth_method: client_secret_post
```

---

## Service-Side Token Validation

### Go Example (Order Service)

```go
// middleware/auth.go
package middleware

import (
    "context"
    "encoding/json"
    "net/http"
    "strings"
    
    "github.com/Nerzal/gocloak/v13"
    "github.com/gin-gonic/gin"
)

type AuthMiddleware struct {
    keycloak      *gocloak.GoCloak
    realm         string
    clientID      string
    clientSecret  string
}

func NewAuthMiddleware() *AuthMiddleware {
    client := gocloak.NewClient("http://keycloak:8080")
    return &AuthMiddleware{
        keycloak:     client,
        realm:        "ecommerce",
        clientID:     "order-service",
        clientSecret: "order-service-secret",
    }
}

func (m *AuthMiddleware) RequireAuth() gin.HandlerFunc {
    return func(c *gin.Context) {
        authHeader := c.GetHeader("Authorization")
        if authHeader == "" {
            c.JSON(http.StatusUnauthorized, gin.H{"error": "Missing authorization header"})
            c.Abort()
            return
        }
        
        token := strings.TrimPrefix(authHeader, "Bearer ")
        
        // Introspect token
        result, err := m.keycloak.RetrospectToken(
            context.Background(),
            token,
            m.clientID,
            m.clientSecret,
            m.realm,
        )
        
        if err != nil || !*result.Active {
            c.JSON(http.StatusUnauthorized, gin.H{"error": "Invalid token"})
            c.Abort()
            return
        }
        
        // Parse claims
        var claims map[string]interface{}
        if err := json.Unmarshal([]byte(*result.Claims), &claims); err == nil {
            c.Set("user_id", claims["user_id"])
            c.Set("email", claims["email"])
            c.Set("roles", claims["roles"])
        }
        
        c.Next()
    }
}

func (m *AuthMiddleware) RequireRole(role string) gin.HandlerFunc {
    return func(c *gin.Context) {
        roles, exists := c.Get("roles")
        if !exists {
            c.JSON(http.StatusForbidden, gin.H{"error": "No roles found"})
            c.Abort()
            return
        }
        
        roleList, ok := roles.([]interface{})
        if !ok {
            c.JSON(http.StatusForbidden, gin.H{"error": "Invalid roles format"})
            c.Abort()
            return
        }
        
        hasRole := false
        for _, r := range roleList {
            if r.(string) == role {
                hasRole = true
                break
            }
        }
        
        if !hasRole {
            c.JSON(http.StatusForbidden, gin.H{"error": "Insufficient permissions"})
            c.Abort()
            return
        }
        
        c.Next()
    }
}
```

### PHP Laravel Example (User Service)

```php
// app/Http/Middleware/KeycloakAuth.php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Cache;

class KeycloakAuth
{
    private $keycloakUrl;
    private $realm;
    private $clientId;
    private $clientSecret;
    
    public function __construct()
    {
        $this->keycloakUrl = env('KEYCLOAK_URL', 'http://keycloak:8080');
        $this->realm = env('KEYCLOAK_REALM', 'ecommerce');
        $this->clientId = env('KEYCLOAK_CLIENT_ID', 'user-service');
        $this->clientSecret = env('KEYCLOAK_CLIENT_SECRET');
    }
    
    public function handle(Request $request, Closure $next)
    {
        $token = $request->bearerToken();
        
        if (!$token) {
            return response()->json(['error' => 'Unauthorized'], 401);
        }
        
        // Check cache first
        $cacheKey = 'token_validation_' . md5($token);
        $userInfo = Cache::get($cacheKey);
        
        if (!$userInfo) {
            // Introspect token with Keycloak
            $response = Http::asForm()->post(
                "{$this->keycloakUrl}/realms/{$this->realm}/protocol/openid-connect/token/introspect",
                [
                    'token' => $token,
                    'client_id' => $this->clientId,
                    'client_secret' => $this->clientSecret,
                ]
            );
            
            if (!$response->successful() || !$response->json('active')) {
                return response()->json(['error' => 'Invalid token'], 401);
            }
            
            $userInfo = $response->json();
            
            // Cache for 5 minutes
            Cache::put($cacheKey, $userInfo, now()->addMinutes(5));
        }
        
        // Attach user info to request
        $request->merge([
            'user_id' => $userInfo['user_id'] ?? null,
            'email' => $userInfo['email'] ?? null,
            'roles' => $userInfo['realm_access']['roles'] ?? [],
        ]);
        
        return $next($request);
    }
}
```

### Node.js Express Example (Product Service)

```javascript
// middleware/auth.js
const axios = require('axios');
const jwt = require('jsonwebtoken');
const NodeCache = require('node-cache');

const tokenCache = new NodeCache({ stdTTL: 300 }); // 5 minutes

const keycloakConfig = {
  url: process.env.KEYCLOAK_URL || 'http://keycloak:8080',
  realm: process.env.KEYCLOAK_REALM || 'ecommerce',
  clientId: process.env.KEYCLOAK_CLIENT_ID || 'product-service',
  clientSecret: process.env.KEYCLOAK_CLIENT_SECRET,
};

async function validateToken(token) {
  // Check cache
  const cached = tokenCache.get(token);
  if (cached) {
    return cached;
  }
  
  // Introspect with Keycloak
  try {
    const response = await axios.post(
      `${keycloakConfig.url}/realms/${keycloakConfig.realm}/protocol/openid-connect/token/introspect`,
      new URLSearchParams({
        token,
        client_id: keycloakConfig.clientId,
        client_secret: keycloakConfig.clientSecret,
      }),
      {
        headers: {
          'Content-Type': 'application/x-www-form-urlencoded',
        },
      }
    );
    
    if (!response.data.active) {
      return null;
    }
    
    // Cache the result
    tokenCache.set(token, response.data);
    return response.data;
  } catch (error) {
    console.error('Token validation error:', error);
    return null;
  }
}

const authMiddleware = async (req, res, next) => {
  const authHeader = req.headers.authorization;
  
  if (!authHeader || !authHeader.startsWith('Bearer ')) {
    return res.status(401).json({ error: 'Missing authorization header' });
  }
  
  const token = authHeader.substring(7);
  
  const tokenInfo = await validateToken(token);
  
  if (!tokenInfo) {
    return res.status(401).json({ error: 'Invalid token' });
  }
  
  // Attach user info to request
  req.user = {
    id: tokenInfo.user_id,
    email: tokenInfo.email,
    roles: tokenInfo.realm_access?.roles || [],
  };
  
  next();
};

const requireRole = (role) => {
  return (req, res, next) => {
    if (!req.user || !req.user.roles.includes(role)) {
      return res.status(403).json({ error: 'Insufficient permissions' });
    }
    next();
  };
};

module.exports = {
  authMiddleware,
  requireRole,
};
```

---

## Security Best Practices

### 1. Token Storage

**Frontend:**
- Store access tokens in memory (React state)
- Store refresh tokens in httpOnly cookies
- Never store tokens in localStorage (XSS vulnerability)

```typescript
// Secure token storage
const setTokens = (accessToken: string, refreshToken: string) => {
  // Access token in memory
  store.dispatch(setAccessToken(accessToken));
  
  // Refresh token in httpOnly cookie (set by backend)
  document.cookie = `refresh_token=${refreshToken}; HttpOnly; Secure; SameSite=Strict`;
};
```

### 2. PKCE for Public Clients

Enable PKCE (Proof Key for Code Exchange) for frontend and mobile apps:

```typescript
// Generate code verifier and challenge
import { generateCodeVerifier, generateCodeChallenge } from 'oauth-pkce';

const codeVerifier = generateCodeVerifier();
const codeChallenge = await generateCodeChallenge(codeVerifier);

// Store verifier in session
sessionStorage.setItem('code_verifier', codeVerifier);

// Redirect to Keycloak with challenge
const authUrl = `${keycloakUrl}/realms/ecommerce/protocol/openid-connect/auth?` +
  `client_id=frontend-client&` +
  `response_type=code&` +
  `redirect_uri=${redirectUri}&` +
  `code_challenge=${codeChallenge}&` +
  `code_challenge_method=S256`;
  
window.location.href = authUrl;
```

### 3. Token Rotation

Implement automatic token rotation:

```typescript
// Auto-refresh before expiration
setInterval(async () => {
  const token = getAccessToken();
  const decoded = jwt.decode(token);
  
  // Refresh 1 minute before expiry
  if (decoded.exp * 1000 - Date.now() < 60000) {
    await refreshToken();
  }
}, 30000); // Check every 30 seconds
```

### 4. Rate Limiting

Configure Keycloak brute force protection:
- Max login attempts: 5
- Wait time after failure: 15 minutes
- Quick login check: 1 second

### 5. MFA (Multi-Factor Authentication)

Enable OTP for admin accounts:

```json
{
  "requiredActions": ["CONFIGURE_TOTP"],
  "otpPolicies": {
    "type": "totp",
    "algorithm": "HmacSHA1",
    "initialCounter": 0,
    "digits": 6,
    "lookAheadWindow": 1,
    "period": 30
  }
}
```

---

## Monitoring & Logging

### Keycloak Events

Enable event listeners:

```json
{
  "eventsEnabled": true,
  "eventsExpiration": 259200,
  "eventsListeners": ["jboss-logging"],
  "enabledEventTypes": [
    "LOGIN",
    "LOGIN_ERROR",
    "REGISTER",
    "LOGOUT",
    "CODE_TO_TOKEN",
    "REFRESH_TOKEN",
    "INTROSPECT_TOKEN"
  ],
  "adminEventsEnabled": true,
  "adminEventsDetailsEnabled": true
}
```

### Prometheus Metrics

Export Keycloak metrics:

```yaml
# docker-compose.yml
environment:
  - KEYCLOAK_STATISTICS=all
  - KEYCLOAK_METRICS_ENABLED=true
```

Access metrics at: `http://keycloak:8080/metrics`

---

This completes the Keycloak integration guide. Ready to continue with ER diagrams for all database services?
