# User Service Architecture Decision

## Decision: Keep Lightweight User Service

### Responsibilities Split

#### Keycloak (Identity Provider)
- ✅ User authentication (login, logout)
- ✅ User registration
- ✅ Password management (reset, change)
- ✅ Email verification
- ✅ OAuth2/Social login (Google, Facebook, GitHub)
- ✅ Session management
- ✅ MFA/2FA
- ✅ User roles and permissions
- ✅ Basic profile (email, name, username)

#### User Service (Application Data)
- ✅ Shipping addresses (multiple addresses per user)
- ✅ Billing addresses
- ✅ Wishlist management
- ✅ User preferences (language, currency, notifications)
- ✅ Loyalty points / User tier
- ✅ Order history reference
- ✅ Payment method storage (tokenized)
- ✅ Profile extensions (bio, avatar URL in MinIO)
- ✅ Application-specific metadata

### Architecture Flow

```mermaid
graph TB
    subgraph "Authentication Flow"
        USER[User] -->|1. Login| KC[Keycloak]
        KC -->|2. Access Token| USER
        USER -->|3. API Call + Token| KONG[Kong Gateway]
        KONG -->|4. Verify Token| KC
        KONG -->|5. Forward with user_id| US[User Service]
    end
    
    subgraph "Data Layer"
        KC -->|Identity Data| KC_DB[(Keycloak DB<br/>PostgreSQL)]
        US -->|Application Data| US_DB[(User Service DB<br/>MySQL)]
    end
    
    subgraph "User Service Domain"
        US --> ADDR[Address Management]
        US --> WISH[Wishlist]
        US --> PREF[Preferences]
        US --> PROFILE[Profile Extension]
    end
```

### Database Comparison

#### Keycloak Database (PostgreSQL)
```sql
-- Managed by Keycloak
users
  - id (UUID)
  - username
  - email
  - email_verified
  - enabled
  - created_timestamp
  
credentials
  - user_id
  - type (password, otp)
  - value (hashed)
  
user_role_mapping
  - role_id
  - user_id
  
identity_provider_links
  - user_id
  - identity_provider (google, facebook)
  - provider_user_id
```

#### User Service Database (MySQL)
```sql
-- Managed by User Service
CREATE TABLE user_profiles (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    keycloak_user_id VARCHAR(36) NOT NULL UNIQUE,
    avatar_url VARCHAR(255),
    bio TEXT,
    phone VARCHAR(20),
    date_of_birth DATE,
    loyalty_points INT DEFAULT 0,
    user_tier ENUM('bronze', 'silver', 'gold', 'platinum') DEFAULT 'bronze',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_keycloak_id (keycloak_user_id)
);

CREATE TABLE shipping_addresses (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    keycloak_user_id VARCHAR(36) NOT NULL,
    address_type ENUM('home', 'work', 'other') DEFAULT 'home',
    is_default BOOLEAN DEFAULT FALSE,
    recipient_name VARCHAR(100) NOT NULL,
    phone VARCHAR(20),
    address_line1 VARCHAR(255) NOT NULL,
    address_line2 VARCHAR(255),
    city VARCHAR(100) NOT NULL,
    state VARCHAR(100),
    postal_code VARCHAR(20) NOT NULL,
    country VARCHAR(2) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_user_id (keycloak_user_id)
);

CREATE TABLE wishlist (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    keycloak_user_id VARCHAR(36) NOT NULL,
    product_id BIGINT NOT NULL,
    added_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE KEY unique_wishlist (keycloak_user_id, product_id),
    INDEX idx_user_id (keycloak_user_id)
);

CREATE TABLE user_preferences (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    keycloak_user_id VARCHAR(36) NOT NULL UNIQUE,
    language VARCHAR(5) DEFAULT 'en',
    currency VARCHAR(3) DEFAULT 'USD',
    timezone VARCHAR(50) DEFAULT 'UTC',
    email_notifications BOOLEAN DEFAULT TRUE,
    sms_notifications BOOLEAN DEFAULT FALSE,
    marketing_emails BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_user_id (keycloak_user_id)
);

CREATE TABLE payment_methods (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    keycloak_user_id VARCHAR(36) NOT NULL,
    provider ENUM('stripe', 'paypal') NOT NULL,
    token VARCHAR(255) NOT NULL, -- Tokenized, never store raw card data
    card_last4 VARCHAR(4),
    card_brand VARCHAR(20),
    is_default BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_user_id (keycloak_user_id)
);
```

### Updated API Endpoints

#### ❌ Removed (Handled by Keycloak)
- ~~POST /api/v1/auth/register~~ → Use Keycloak registration
- ~~POST /api/v1/auth/login~~ → Use Keycloak login
- ~~POST /api/v1/auth/logout~~ → Use Keycloak logout
- ~~POST /api/v1/auth/refresh~~ → Keycloak refresh token
- ~~POST /api/v1/auth/forgot-password~~ → Keycloak password reset
- ~~POST /api/v1/auth/reset-password~~ → Keycloak password reset
- ~~GET /api/v1/auth/oauth/{provider}~~ → Keycloak social login
- ~~GET /api/v1/auth/oauth/{provider}/callback~~ → Keycloak callback

#### ✅ Kept (Application-Specific)
- GET /api/v1/users/profile → Extended profile data
- PUT /api/v1/users/profile → Update profile extensions
- GET /api/v1/users/addresses → List shipping addresses
- POST /api/v1/users/addresses → Add shipping address
- PUT /api/v1/users/addresses/{id} → Update address
- DELETE /api/v1/users/addresses/{id} → Delete address
- GET /api/v1/users/wishlist → Get wishlist
- POST /api/v1/users/wishlist/{product_id} → Add to wishlist
- DELETE /api/v1/users/wishlist/{product_id} → Remove from wishlist
- GET /api/v1/users/preferences → Get user preferences
- PUT /api/v1/users/preferences → Update preferences
- GET /api/v1/users/payment-methods → List payment methods
- POST /api/v1/users/payment-methods → Add payment method
- DELETE /api/v1/users/payment-methods/{id} → Remove payment method
- GET /api/v1/users/loyalty → Get loyalty points and tier

### Service Implementation (Simplified)

```php
<?php
// app/Http/Controllers/UserProfileController.php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Services\UserProfileService;

class UserProfileController extends Controller
{
    public function __construct(
        private UserProfileService $profileService
    ) {}
    
    /**
     * Get user profile (Keycloak + Application data)
     */
    public function show(Request $request)
    {
        $keycloakUserId = $request->attributes->get('user_id'); // From Keycloak token
        $email = $request->attributes->get('email');
        $username = $request->attributes->get('username');
        
        // Get application-specific data
        $profile = $this->profileService->getProfile($keycloakUserId);
        
        return response()->json([
            // From Keycloak token
            'keycloak_id' => $keycloakUserId,
            'email' => $email,
            'username' => $username,
            
            // From User Service database
            'avatar_url' => $profile->avatar_url,
            'bio' => $profile->bio,
            'phone' => $profile->phone,
            'loyalty_points' => $profile->loyalty_points,
            'user_tier' => $profile->user_tier,
        ]);
    }
    
    /**
     * Update profile (Application data only)
     */
    public function update(Request $request)
    {
        $keycloakUserId = $request->attributes->get('user_id');
        
        $validated = $request->validate([
            'avatar_url' => 'nullable|url',
            'bio' => 'nullable|string|max:500',
            'phone' => 'nullable|string|max:20',
        ]);
        
        $profile = $this->profileService->updateProfile($keycloakUserId, $validated);
        
        return response()->json($profile);
    }
}
```

### Benefits of This Approach

| Aspect | With Lightweight User Service | Without User Service |
|--------|------------------------------|----------------------|
| Separation of Concerns | ✅ Identity separate from app data | ❌ Mixed concerns |
| Keycloak Migration | ✅ Easy to migrate auth provider | ❌ Locked into Keycloak |
| Data Model Flexibility | ✅ Full control over app schema | ❌ Limited to Keycloak attributes |
| Performance | ✅ Optimized queries for app data | ⚠️ Custom attributes slower |
| Compliance | ✅ Easy to separate PII from app data | ⚠️ All data in Keycloak |
| Development Speed | ✅ Laravel ORM for app data | ❌ Keycloak Admin API |

### Deployment Changes

**Before**: 4 Laravel services (User, Review, Notification, Admin)  
**After**: 3 Laravel services (User [lightweight], Review, Admin)

**User Service Resources** (Reduced):
- Memory: 512Mi → 256Mi (lighter without auth logic)
- CPU: 500m → 250m
- Replicas: 3 (still needed for address/wishlist queries)

### Migration Strategy

1. **Week 1**: Deploy Keycloak, migrate authentication endpoints
2. **Week 2**: Update User Service - remove auth logic, keep application data
3. **Week 3**: Sync existing users to Keycloak (export from MySQL → import to Keycloak)
4. **Week 4**: Update frontend to use Keycloak SDK instead of User Service auth endpoints
5. **Week 5**: Remove old auth tables from User Service database

### Decision: Keep User Service ✅

**Rationale**:
- E-commerce needs complex address management (multiple shipping/billing addresses)
- Wishlist requires fast queries and relationship with products
- Payment method tokenization better in dedicated service
- Loyalty programs and user tiers are application-specific
- Easier to scale address/wishlist queries independently
- Better separation of identity (Keycloak) vs application data (User Service)

---

**Complexity Reduction**: ~40% fewer endpoints, simpler codebase, no OAuth integration code needed.  
**Performance**: Keycloak handles 10k+ auth requests/sec, User Service focuses on application data only.
