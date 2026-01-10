# User Service - Complete Documentation

## Table of Contents
1. [Service Overview](#service-overview)
2. [Database Design](#database-design)
3. [Database ER DIAGRAM](#database-er-diagram)
4. [API Endpoints](#api-endpoints)
5. [System Flows](#system-flows)
6. [Inter-Service Communication](#inter-service-communication)
7. [Error Handling](#error-handling)
8. [Performance Considerations](#performance-considerations)

---

## Service Overview

**Service Name**: User Service  
**Technology**: Laravel (PHP 8.2+)  
**Primary Database**: MySQL 8.0+  
**Cache**: Redis  
**Purpose**: User profile management, addresses, wishlist, loyalty points  
**Port**: 8000  
**Repository**: `user-service/`

### Key Features
- ✅ User profile management
- ✅ Address management (shipping & billing)
- ✅ Wishlist with price tracking
- ✅ Loyalty points & tier system
- ✅ Payment token management (PCI DSS compliant)
- ✅ Activity logging & audit trail
- ✅ Keycloak integration for authentication
- ✅ GDPR compliance (soft delete, data anonymization)

### Architecture Strategy

#### Keycloak Integration
- **Authentication**: Handled by Keycloak (not in this service)
- **User Sync**: User profiles created on first login via Keycloak JWT
- **User Identification**: `keycloak_user_id` links to Keycloak identity
- **Token Validation**: JWT tokens validated via Keycloak public keys

#### Lightweight Design
This service focuses solely on application-specific user data:
- Profile information (name, phone, preferences)
- Addresses (shipping/billing)
- Wishlist
- Loyalty points
- Payment tokens (tokenized, PCI DSS compliant)

Authentication, authorization, and user credentials are managed by Keycloak.

---

## Database Design

### MySQL Schema

#### 1. `users` Table
**Purpose**: Core user profile data linked to Keycloak identity

```sql
CREATE TABLE users (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    keycloak_user_id VARCHAR(36) NOT NULL UNIQUE COMMENT 'UUID from Keycloak',
    email VARCHAR(255) NOT NULL UNIQUE,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    phone VARCHAR(20) NULL,
    date_of_birth DATE NULL,
    gender ENUM('male', 'female', 'other', 'prefer_not_to_say') NULL,
    
    -- Loyalty & gamification
    loyalty_points INT UNSIGNED DEFAULT 0,
    loyalty_tier ENUM('bronze', 'silver', 'gold', 'platinum') DEFAULT 'bronze',
    total_spent DECIMAL(12, 2) DEFAULT 0.00,
    order_count INT UNSIGNED DEFAULT 0,
    
    -- User preferences (JSON for flexibility)
    preferences JSON NULL COMMENT 'User preferences: language, currency, notification settings',
    
    -- Marketing & communication
    newsletter_subscribed BOOLEAN DEFAULT FALSE,
    sms_notifications BOOLEAN DEFAULT TRUE,
    email_notifications BOOLEAN DEFAULT TRUE,
    
    -- Account status
    status ENUM('active', 'inactive', 'suspended', 'deleted') DEFAULT 'active',
    email_verified_at TIMESTAMP NULL,
    last_login_at TIMESTAMP NULL,
    last_login_ip VARCHAR(45) NULL,
    
    -- Audit fields
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP NULL COMMENT 'Soft delete',
    
    -- Indexes
    INDEX idx_email (email),
    INDEX idx_keycloak_user_id (keycloak_user_id),
    INDEX idx_status (status),
    INDEX idx_loyalty_tier (loyalty_tier),
    INDEX idx_created_at (created_at),
    INDEX idx_deleted_at (deleted_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- Full-text search index for user search
ALTER TABLE users ADD FULLTEXT INDEX idx_fulltext_name (first_name, last_name);
```

**Indexes Rationale**:
- `keycloak_user_id`: UNIQUE for fast lookup from JWT claims
- `email`: UNIQUE for user lookup and validation
- `status`: Filter active/inactive users
- `loyalty_tier`: Query users by tier for targeted marketing
- `deleted_at`: Soft delete pattern for GDPR compliance

**JSON Preferences Schema**:
```json
{
  "language": "en",
  "currency": "USD",
  "timezone": "America/New_York",
  "notifications": {
    "order_updates": true,
    "promotions": false,
    "review_reminders": true
  },
  "display": {
    "items_per_page": 20,
    "theme": "light"
  }
}
```

---

#### 2. `addresses` Table
**Purpose**: Shipping and billing addresses for users

```sql
CREATE TABLE addresses (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    user_id BIGINT UNSIGNED NOT NULL,
    
    -- Address type
    type ENUM('shipping', 'billing', 'both') DEFAULT 'shipping',
    is_default BOOLEAN DEFAULT FALSE,
    
    -- Address details
    label VARCHAR(50) NULL COMMENT 'Home, Office, etc',
    recipient_name VARCHAR(200) NOT NULL,
    recipient_phone VARCHAR(20) NOT NULL,
    
    address_line1 VARCHAR(255) NOT NULL,
    address_line2 VARCHAR(255) NULL,
    city VARCHAR(100) NOT NULL,
    state VARCHAR(100) NOT NULL,
    postal_code VARCHAR(20) NOT NULL,
    country VARCHAR(2) NOT NULL COMMENT 'ISO 3166-1 alpha-2',
    
    -- Geolocation (for shipping calculations)
    latitude DECIMAL(10, 8) NULL,
    longitude DECIMAL(11, 8) NULL,
    
    -- Delivery instructions
    delivery_instructions TEXT NULL,
    
    -- Audit fields
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP NULL,
    
    -- Foreign key
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    
    -- Indexes
    INDEX idx_user_id (user_id),
    INDEX idx_type (type),
    INDEX idx_is_default (is_default),
    INDEX idx_country (country),
    INDEX idx_postal_code (postal_code),
    INDEX idx_deleted_at (deleted_at),
    
    -- Composite index for finding default address
    INDEX idx_user_default (user_id, is_default, type)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

**Business Rules**:
- User can have multiple addresses
- Only one default address per type (shipping/billing)
- Soft delete for order history preservation
- Geolocation for distance-based shipping rates

---

#### 3. `wishlist` Table
**Purpose**: User's saved products for later purchase

```sql
CREATE TABLE wishlist (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    user_id BIGINT UNSIGNED NOT NULL,
    product_id VARCHAR(24) NOT NULL COMMENT 'MongoDB ObjectId from Product Service',
    
    -- Wishlist metadata
    added_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    notes TEXT NULL COMMENT 'Personal notes about the product',
    priority TINYINT UNSIGNED DEFAULT 1 COMMENT '1=low, 5=high',
    
    -- Price tracking
    price_when_added DECIMAL(10, 2) NOT NULL,
    notify_on_sale BOOLEAN DEFAULT TRUE,
    target_price DECIMAL(10, 2) NULL COMMENT 'Notify when price drops below this',
    
    -- Audit fields
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    -- Foreign key
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    
    -- Indexes
    INDEX idx_user_id (user_id),
    INDEX idx_product_id (product_id),
    INDEX idx_added_at (added_at),
    INDEX idx_notify_on_sale (notify_on_sale),
    
    -- Unique constraint: one product per user
    UNIQUE KEY idx_unique_user_product (user_id, product_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

**Features**:
- Price tracking for sales notifications
- Priority system for user organization
- Notes for personal reminders
- Target price alerts

---

#### 4. `payment_tokens` Table
**Purpose**: Store tokenized payment methods (PCI DSS compliant)

```sql
CREATE TABLE payment_tokens (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    user_id BIGINT UNSIGNED NOT NULL,
    
    -- Payment provider
    provider ENUM('stripe', 'paypal', 'square') NOT NULL,
    provider_customer_id VARCHAR(255) NOT NULL COMMENT 'Stripe customer ID, PayPal billing agreement',
    provider_payment_method_id VARCHAR(255) NOT NULL COMMENT 'Stripe payment method ID',
    
    -- Payment method details (non-sensitive)
    type ENUM('credit_card', 'debit_card', 'paypal', 'bank_account') NOT NULL,
    card_brand VARCHAR(50) NULL COMMENT 'Visa, Mastercard, Amex',
    card_last4 VARCHAR(4) NULL,
    card_exp_month TINYINT UNSIGNED NULL,
    card_exp_year SMALLINT UNSIGNED NULL,
    billing_email VARCHAR(255) NULL,
    
    -- Status
    is_default BOOLEAN DEFAULT FALSE,
    status ENUM('active', 'expired', 'invalid', 'deleted') DEFAULT 'active',
    
    -- Audit fields
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP NULL,
    
    -- Foreign key
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    
    -- Indexes
    INDEX idx_user_id (user_id),
    INDEX idx_provider (provider),
    INDEX idx_status (status),
    INDEX idx_is_default (is_default),
    INDEX idx_card_exp (card_exp_year, card_exp_month),
    
    -- Composite index for default payment method
    INDEX idx_user_default (user_id, is_default),
    
    -- Unique provider customer
    UNIQUE KEY idx_unique_provider_customer (provider, provider_customer_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

**Security Notes**:
- **NO CREDIT CARD NUMBERS STORED** - only tokens from payment gateways
- Provider IDs are encrypted at application level
- Compliant with PCI DSS SAQ-A
- Expiration tracking for proactive updates

---

#### 5. `user_activity_log` Table
**Purpose**: Track user actions for analytics and audit

```sql
CREATE TABLE user_activity_log (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    user_id BIGINT UNSIGNED NOT NULL,
    
    -- Activity details
    activity_type VARCHAR(50) NOT NULL COMMENT 'login, profile_update, address_add, etc',
    resource_type VARCHAR(50) NULL COMMENT 'address, wishlist, payment_method',
    resource_id BIGINT UNSIGNED NULL,
    
    -- Request metadata
    ip_address VARCHAR(45) NOT NULL,
    user_agent TEXT NOT NULL,
    request_method VARCHAR(10) NULL,
    request_path VARCHAR(255) NULL,
    
    -- Additional data
    metadata JSON NULL COMMENT 'Activity-specific data',
    
    -- Timestamp
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    -- Foreign key
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    
    -- Indexes
    INDEX idx_user_id (user_id),
    INDEX idx_activity_type (activity_type),
    INDEX idx_created_at (created_at),
    INDEX idx_ip_address (ip_address),
    
    -- Composite index for user activity timeline
    INDEX idx_user_activity_timeline (user_id, created_at DESC)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci
PARTITION BY RANGE (YEAR(created_at)) (
    PARTITION p2024 VALUES LESS THAN (2025),
    PARTITION p2025 VALUES LESS THAN (2026),
    PARTITION p2026 VALUES LESS THAN (2027),
    PARTITION pmax VALUES LESS THAN MAXVALUE
);
```

**Partitioning Strategy**:
- Yearly partitions for performance
- Easy archival of old data
- Query performance on recent activities

---

#### 6. `outbox_events` Table
**Purpose**: Transactional outbox pattern for reliable event publishing

```sql
CREATE TABLE outbox_events (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    
    -- Event identification
    aggregate_type VARCHAR(50) NOT NULL COMMENT 'user, address, wishlist',
    aggregate_id BIGINT UNSIGNED NOT NULL,
    event_type VARCHAR(100) NOT NULL COMMENT 'user.profile_updated, user.address_added',
    
    -- Event payload
    payload JSON NOT NULL COMMENT 'Full event data',
    
    -- Publishing metadata
    status ENUM('pending', 'processing', 'published', 'failed') DEFAULT 'pending',
    published_at TIMESTAMP NULL,
    retry_count TINYINT UNSIGNED DEFAULT 0,
    error_message TEXT NULL,
    
    -- Idempotency
    idempotency_key VARCHAR(100) NULL,
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    -- Indexes
    INDEX idx_status (status),
    INDEX idx_created_at (created_at),
    INDEX idx_aggregate (aggregate_type, aggregate_id),
    INDEX idx_event_type (event_type),
    INDEX idx_idempotency_key (idempotency_key),
    
    -- Composite index for polling unpublished events
    INDEX idx_pending_events (status, created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

**Outbox Pattern Benefits**:
- Ensures event publishing within same transaction
- No lost events due to message broker failures
- Retry mechanism for failed publishes
- Ordered event processing

---

#### 7. `loyalty_transactions` Table
**Purpose**: Track all loyalty point changes for transparency

```sql
CREATE TABLE loyalty_transactions (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    user_id BIGINT UNSIGNED NOT NULL,
    
    -- Transaction details
    type ENUM('earned', 'redeemed', 'expired', 'adjusted', 'refunded') NOT NULL,
    points INT NOT NULL COMMENT 'Positive for earned, negative for redeemed',
    balance_after INT UNSIGNED NOT NULL,
    
    -- Source of transaction
    source_type VARCHAR(50) NOT NULL COMMENT 'order, review, referral, admin',
    source_id VARCHAR(100) NULL COMMENT 'Order ID, Review ID, etc',
    
    -- Description
    description VARCHAR(255) NOT NULL,
    
    -- Expiration (for earned points)
    expires_at TIMESTAMP NULL,
    
    -- Timestamp
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    -- Foreign key
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    
    -- Indexes
    INDEX idx_user_id (user_id),
    INDEX idx_type (type),
    INDEX idx_source (source_type, source_id),
    INDEX idx_created_at (created_at),
    INDEX idx_expires_at (expires_at),
    
    -- Composite index for user transaction history
    INDEX idx_user_transactions (user_id, created_at DESC)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

**Business Rules**:
- Immutable transaction log
- Points expire after 1 year
- FIFO redemption (oldest points first)
- Balance calculated from sum of transactions

---

## Database ER Diagram

```mermaid
erDiagram
    users ||--o{ addresses : has
    users ||--o{ wishlist_items : has
    users ||--o{ user_sessions : has
    users {
        bigint id PK
        string keycloak_id UK "UUID from Keycloak"
        string username UK
        string email UK
        string first_name
        string last_name
        string phone
        boolean phone_verified
        string avatar_url
        enum customer_type "regular, premium, vip"
        enum loyalty_tier "bronze, silver, gold, platinum"
        boolean marketing_consent
        enum account_status "active, suspended, deleted"
        timestamp email_verified_at
        timestamp last_login_at
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }
    
    addresses {
        bigint id PK
        bigint user_id FK
        enum address_type "shipping, billing, both"
        string label "home, office, etc"
        string recipient_name
        string phone
        string address_line1
        string address_line2
        string city
        string state
        string postal_code
        string country
        boolean is_default
        decimal latitude
        decimal longitude
        timestamp created_at
        timestamp updated_at
    }
    
    wishlist_items {
        bigint id PK
        bigint user_id FK
        bigint product_id "reference to Product Service"
        string product_name "denormalized"
        decimal price "denormalized"
        string image_url "denormalized"
        boolean in_stock "denormalized"
        text notes
        timestamp added_at
    }
    
    user_sessions {
        bigint id PK
        bigint user_id FK
        string session_id UK
        string refresh_token
        string device_info
        string ip_address
        string user_agent
        timestamp expires_at
        timestamp created_at
    }
```

---

## API Endpoints

### Authentication APIs

#### Base Path: `/api/v1/auth`

#### 1.1 Register New User

```http
POST /api/v1/auth/register
Content-Type: application/json

{
  "email": "john.doe@example.com",
  "password": "SecurePass123!",
  "first_name": "John",
  "last_name": "Doe",
  "phone": "+1234567890"
}
```

**Response**: `201 Created`
```json
{
  "success": true,
  "data": {
    "user_id": 12345,
    "email": "john.doe@example.com",
    "keycloak_id": "uuid-from-keycloak",
    "email_verified": false
  }
}
```

**Process**:
1. Validate input data
2. Create user in Keycloak
3. Create user profile in User Service database
4. Send verification email
5. Publish `user.registered` event

---

#### 1.2 Login (Username/Password)

```http
POST /api/v1/auth/login
Content-Type: application/json

{
  "email": "john.doe@example.com",
  "password": "SecurePass123!"
}
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "access_token": "eyJhbGciOiJSUzI1NiIs...",
    "refresh_token": "eyJhbGciOiJSUzI1NiIs...",
    "expires_in": 900,
    "token_type": "Bearer",
    "user": {
      "id": 12345,
      "email": "john.doe@example.com",
      "first_name": "John",
      "last_name": "Doe",
      "roles": ["customer"]
    }
  }
}
```

---

#### 1.3 OAuth2 Login

```http
GET /api/v1/auth/oauth/{provider}
```

**Providers**: `google`, `facebook`, `github`

**Flow**:
1. Redirects to provider (e.g., Google)
2. User authorizes
3. Callback to: `/api/v1/auth/oauth/{provider}/callback?code=xxx`
4. Returns JWT tokens

---

#### 1.4 Refresh Token

```http
POST /api/v1/auth/refresh
Content-Type: application/json

{
  "refresh_token": "eyJhbGciOiJSUzI1NiIs..."
}
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "access_token": "new_access_token...",
    "expires_in": 900
  }
}
```

---

#### 1.5 Logout

```http
POST /api/v1/auth/logout
Authorization: Bearer <token>

{
  "refresh_token": "eyJhbGciOiJSUzI1NiIs..."
}
```

**Response**: `204 No Content`

---

#### 1.6 Verify Email

```http
GET /api/v1/auth/verify-email?token={email_verification_token}
```

**Response**: `200 OK`
```json
{
  "success": true,
  "message": "Email verified successfully"
}
```

---

#### 1.7 Forgot Password

```http
POST /api/v1/auth/forgot-password
Content-Type: application/json

{
  "email": "john.doe@example.com"
}
```

**Response**: `200 OK`
```json
{
  "success": true,
  "message": "Password reset email sent"
}
```

---

#### 1.8 Reset Password

```http
POST /api/v1/auth/reset-password
Content-Type: application/json

{
  "token": "reset_token_from_email",
  "new_password": "NewSecurePass123!"
}
```

**Response**: `200 OK`

---

### User Profile APIs

#### Base Path: `/api/v1/users`

#### 2.1 Get User Profile

```http
GET /api/v1/users/me
Authorization: Bearer <token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "id": 12345,
    "email": "john.doe@example.com",
    "first_name": "John",
    "last_name": "Doe",
    "phone": "+1234567890",
    "date_of_birth": "1990-01-15",
    "gender": "male",
    "loyalty_points": 1250,
    "loyalty_tier": "gold",
    "total_spent": 4567.89,
    "order_count": 23,
    "preferences": {
      "language": "en",
      "currency": "USD",
      "notifications": {
        "order_updates": true,
        "promotions": false
      }
    },
    "newsletter_subscribed": true,
    "created_at": "2025-06-15T10:00:00Z",
    "last_login_at": "2026-01-10T08:30:00Z"
  }
}
```

---

#### 2.2 Update User Profile

```http
PATCH /api/v1/users/me
Authorization: Bearer <token>
Content-Type: application/json

{
  "first_name": "John",
  "last_name": "Smith",
  "phone": "+1234567890",
  "date_of_birth": "1990-01-15",
  "gender": "male",
  "preferences": {
    "language": "en",
    "currency": "USD"
  }
}
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "id": 12345,
    "first_name": "John",
    "last_name": "Smith",
    "updated_at": "2026-01-10T10:30:00Z"
  },
  "message": "Profile updated successfully"
}
```

---

### Address Management APIs

#### 2.3 Get User Addresses

```http
GET /api/v1/users/me/addresses
Authorization: Bearer <token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "type": "shipping",
      "is_default": true,
      "label": "Home",
      "recipient_name": "John Doe",
      "recipient_phone": "+1234567890",
      "address_line1": "123 Main St",
      "address_line2": "Apt 4B",
      "city": "New York",
      "state": "NY",
      "postal_code": "10001",
      "country": "US",
      "delivery_instructions": "Leave at door",
      "created_at": "2025-08-10T10:00:00Z"
    },
    {
      "id": 2,
      "type": "billing",
      "is_default": true,
      "label": "Office",
      "recipient_name": "John Doe",
      "recipient_phone": "+1234567890",
      "address_line1": "456 Business Ave",
      "address_line2": "Suite 200",
      "city": "New York",
      "state": "NY",
      "postal_code": "10002",
      "country": "US",
      "delivery_instructions": null,
      "created_at": "2025-09-01T14:00:00Z"
    }
  ]
}
```

---

#### 2.4 Add Address

```http
POST /api/v1/users/me/addresses
Authorization: Bearer <token>
Content-Type: application/json

{
  "type": "shipping",
  "is_default": false,
  "label": "Home",
  "recipient_name": "John Doe",
  "recipient_phone": "+1234567890",
  "address_line1": "456 Oak Ave",
  "address_line2": null,
  "city": "Los Angeles",
  "state": "CA",
  "postal_code": "90001",
  "country": "US",
  "delivery_instructions": "Ring doorbell twice"
}
```

**Response**: `201 Created`
```json
{
  "success": true,
  "data": {
    "id": 3,
    "type": "shipping",
    "is_default": false,
    "label": "Home",
    "recipient_name": "John Doe",
    "created_at": "2026-01-10T10:30:00Z"
  },
  "message": "Address added successfully"
}
```

---

#### 2.5 Update Address

```http
PATCH /api/v1/users/me/addresses/{address_id}
Authorization: Bearer <token>
Content-Type: application/json

{
  "address_line1": "789 Pine St",
  "is_default": true
}
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "id": 3,
    "address_line1": "789 Pine St",
    "is_default": true,
    "updated_at": "2026-01-10T10:35:00Z"
  },
  "message": "Address updated successfully"
}
```

---

#### 2.6 Delete Address

```http
DELETE /api/v1/users/me/addresses/{address_id}
Authorization: Bearer <token>
```

**Response**: `204 No Content`

---

### Wishlist APIs

#### 2.7 Get Wishlist

```http
GET /api/v1/users/me/wishlist
Authorization: Bearer <token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "product_id": "507f1f77bcf86cd799439011",
      "product_name": "Dell XPS 15 Laptop",
      "product_sku": "LAPTOP-DELL-XPS15",
      "price_when_added": 1699.99,
      "current_price": 1599.99,
      "price_dropped": true,
      "discount_percentage": 5.88,
      "image": "https://cdn.example.com/products/dell-xps.jpg",
      "in_stock": true,
      "notes": "Wait for Black Friday sale",
      "priority": 5,
      "notify_on_sale": true,
      "target_price": 1500.00,
      "added_at": "2025-12-10T10:00:00Z"
    }
  ]
}
```

---

#### 2.8 Add to Wishlist

```http
POST /api/v1/users/me/wishlist
Authorization: Bearer <token>
Content-Type: application/json

{
  "product_id": "507f1f77bcf86cd799439011",
  "notes": "Birthday gift for myself",
  "priority": 5,
  "notify_on_sale": true,
  "target_price": 1500.00
}
```

**Response**: `201 Created`
```json
{
  "success": true,
  "data": {
    "id": 1,
    "product_id": "507f1f77bcf86cd799439011",
    "price_when_added": 1699.99,
    "added_at": "2026-01-10T10:30:00Z"
  },
  "message": "Product added to wishlist"
}
```

---

#### 2.9 Update Wishlist Item

```http
PATCH /api/v1/users/me/wishlist/{product_id}
Authorization: Bearer <token>
Content-Type: application/json

{
  "notes": "Wait for summer sale",
  "priority": 3,
  "target_price": 1400.00
}
```

**Response**: `200 OK`

---

#### 2.10 Remove from Wishlist

```http
DELETE /api/v1/users/me/wishlist/{product_id}
Authorization: Bearer <token>
```

**Response**: `204 No Content`

---

### Loyalty Points APIs

#### 2.11 Get Loyalty Points Balance

```http
GET /api/v1/users/me/loyalty
Authorization: Bearer <token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "balance": 1250,
    "tier": "gold",
    "tier_benefits": [
      "5% discount on all orders",
      "Free shipping",
      "Priority customer support"
    ],
    "next_tier": "platinum",
    "points_to_next_tier": 2750,
    "expiring_soon": [
      {
        "points": 100,
        "expires_at": "2026-02-15T00:00:00Z"
      }
    ]
  }
}
```

---

#### 2.12 Get Loyalty Transaction History

```http
GET /api/v1/users/me/loyalty/transactions?page=1&limit=20
Authorization: Bearer <token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": [
    {
      "id": 1234,
      "type": "earned",
      "points": 50,
      "balance_after": 1250,
      "source_type": "order",
      "source_id": "ORD-12345",
      "description": "Purchase reward",
      "expires_at": "2027-01-10T00:00:00Z",
      "created_at": "2026-01-10T10:00:00Z"
    },
    {
      "id": 1233,
      "type": "redeemed",
      "points": -100,
      "balance_after": 1200,
      "source_type": "order",
      "source_id": "ORD-12344",
      "description": "Redeemed for discount",
      "created_at": "2026-01-08T14:00:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 45,
    "pages": 3
  }
}
```

---

## System Flows

### 1. User Registration Flow

```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant Gateway
    participant UserSvc as User Service
    participant Keycloak
    participant Kafka
    participant NotificationSvc as Notification Service

    User->>Frontend: Fill registration form
    Frontend->>Gateway: POST /api/v1/auth/register
    Gateway->>UserSvc: Forward registration request
    
    UserSvc->>UserSvc: Validate input data
    UserSvc->>Keycloak: Create user in Keycloak
    Keycloak-->>UserSvc: User created, return keycloak_user_id
    
    UserSvc->>UserSvc: Create user profile in MySQL
    UserSvc->>UserSvc: Insert into outbox_events table
    UserSvc->>UserSvc: Commit transaction
    
    UserSvc-->>Gateway: 201 Created {user_id, email}
    Gateway-->>Frontend: Success response
    
    UserSvc->>Kafka: Publish user.registered event
    Kafka->>NotificationSvc: Consume user.registered
    NotificationSvc->>User: Send verification email
    
    Frontend->>User: Show "Check your email" message
```

---

### 2. User Login Flow

```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant Gateway
    participant UserSvc as User Service
    participant Keycloak
    participant Redis

    User->>Frontend: Enter credentials
    Frontend->>Gateway: POST /api/v1/auth/login
    Gateway->>UserSvc: Forward login request
    
    UserSvc->>Keycloak: Validate credentials
    Keycloak-->>UserSvc: Valid, return tokens
    
    UserSvc->>UserSvc: Update last_login_at, last_login_ip
    UserSvc->>UserSvc: Insert activity log
    
    UserSvc->>Redis: Cache user session
    
    UserSvc-->>Gateway: 200 OK {tokens, user}
    Gateway-->>Frontend: Login successful
    Frontend->>User: Redirect to dashboard
```

---

### 3. Add Address Flow

```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant Gateway
    participant UserSvc as User Service
    participant MySQL
    participant Kafka

    User->>Frontend: Fill address form
    Frontend->>Gateway: POST /api/v1/users/me/addresses
    Gateway->>Gateway: Validate JWT token
    Gateway->>UserSvc: Forward request with user_id
    
    UserSvc->>UserSvc: Validate address data
    UserSvc->>UserSvc: Geocode address (optional)
    
    UserSvc->>MySQL: BEGIN TRANSACTION
    UserSvc->>MySQL: INSERT INTO addresses
    
    alt is_default is true
        UserSvc->>MySQL: UPDATE other addresses SET is_default=false
    end
    
    UserSvc->>MySQL: INSERT INTO outbox_events
    UserSvc->>MySQL: COMMIT TRANSACTION
    
    UserSvc-->>Gateway: 201 Created {address}
    Gateway-->>Frontend: Success
    
    UserSvc->>Kafka: Publish user.address_added event
    Frontend->>User: Show success message
```

---

### 4. Wishlist Price Drop Notification Flow

```mermaid
sequenceDiagram
    participant Scheduler
    participant UserSvc as User Service
    participant ProductSvc as Product Service
    participant Kafka
    participant NotificationSvc as Notification Service
    participant User

    Scheduler->>UserSvc: Trigger daily price check job
    
    UserSvc->>UserSvc: Query wishlist items with notify_on_sale=true
    
    loop For each wishlist item
        UserSvc->>ProductSvc: GET /api/v1/products/{id}
        ProductSvc-->>UserSvc: Current price
        
        UserSvc->>UserSvc: Compare with price_when_added
        
        alt Price dropped OR below target_price
            UserSvc->>Kafka: Publish wishlist.price_drop event
        end
    end
    
    Kafka->>NotificationSvc: Consume price drop events
    NotificationSvc->>User: Send email/push notification
```

---

### 5. Loyalty Points Award Flow

```mermaid
sequenceDiagram
    participant OrderSvc as Order Service
    participant Kafka
    participant UserSvc as User Service
    participant MySQL

    OrderSvc->>Kafka: Publish order.completed event
    
    Kafka->>UserSvc: Consume order.completed
    
    UserSvc->>UserSvc: Calculate loyalty points (order_total * 0.01)
    
    UserSvc->>MySQL: BEGIN TRANSACTION
    UserSvc->>MySQL: INSERT INTO loyalty_transactions
    UserSvc->>MySQL: UPDATE users SET loyalty_points += points
    UserSvc->>MySQL: UPDATE users SET order_count += 1
    UserSvc->>MySQL: UPDATE users SET total_spent += order_total
    
    UserSvc->>UserSvc: Check if tier upgrade needed
    
    alt Tier upgraded
        UserSvc->>MySQL: UPDATE users SET loyalty_tier = new_tier
        UserSvc->>MySQL: INSERT INTO outbox_events
    end
    
    UserSvc->>MySQL: COMMIT TRANSACTION
    
    alt Tier upgraded
        UserSvc->>Kafka: Publish user.tier_upgraded event
    end
```

---

## Inter-Service Communication

### Services Called by User Service

1. **Keycloak**
   - **Purpose**: User authentication, token validation
   - **Endpoints**: 
     - `POST /auth/admin/realms/{realm}/users` (create user)
     - `POST /auth/realms/{realm}/protocol/openid-connect/token` (login)
   - **Protocol**: REST (sync)

2. **Product Service**
   - **Purpose**: Fetch product details for wishlist
   - **Endpoint**: `GET /api/v1/products/{id}`
   - **Protocol**: REST (sync)

3. **Notification Service**
   - **Purpose**: Send emails, SMS, push notifications
   - **Protocol**: Kafka events (async)

### Services That Call User Service

1. **Order Service**
   - **Purpose**: Fetch user profile, addresses
   - **Endpoints**: 
     - `GET /api/v1/users/{user_id}`
     - `GET /api/v1/users/{user_id}/addresses`
   - **Protocol**: REST (sync)

2. **Cart Service**
   - **Purpose**: Validate user exists
   - **Endpoint**: `GET /api/v1/users/{user_id}`
   - **Protocol**: REST (sync)

3. **Review Service**
   - **Purpose**: Fetch user profile for reviews
   - **Endpoint**: `GET /api/v1/users/{user_id}`
   - **Protocol**: REST (sync)

### Event Publishing

User Service publishes these events to Kafka:

- `user.registered`
- `user.profile_updated`
- `user.address_added`
- `user.address_updated`
- `user.address_deleted`
- `user.wishlist_added`
- `user.wishlist_removed`
- `user.tier_upgraded`
- `user.deleted`

**Example Event**:
```json
{
  "event_type": "user.profile_updated",
  "timestamp": "2026-01-10T10:30:00Z",
  "data": {
    "user_id": 12345,
    "keycloak_user_id": "uuid-from-keycloak",
    "email": "john.doe@example.com",
    "first_name": "John",
    "last_name": "Smith",
    "updated_fields": ["first_name", "last_name", "phone"]
  }
}
```

### Event Consumption

User Service consumes these events from Kafka:

- `order.completed` → Award loyalty points
- `order.refunded` → Refund loyalty points
- `review.created` → Award loyalty points
- `product.price_changed` → Check wishlist price alerts

---

## Error Handling

### Error Response Format

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid request parameters",
    "details": [
      {
        "field": "email",
        "message": "Email is required"
      }
    ]
  },
  "timestamp": "2026-01-10T10:30:00Z",
  "request_id": "req_abc123"
}
```

### Common Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `USER_NOT_FOUND` | 404 | User does not exist |
| `USER_ALREADY_EXISTS` | 409 | Email already registered |
| `INVALID_CREDENTIALS` | 401 | Invalid email/password |
| `EMAIL_NOT_VERIFIED` | 403 | Email not verified |
| `ADDRESS_NOT_FOUND` | 404 | Address does not exist |
| `ADDRESS_LIMIT_EXCEEDED` | 422 | Too many addresses |
| `PRODUCT_ALREADY_IN_WISHLIST` | 409 | Product already in wishlist |
| `INSUFFICIENT_LOYALTY_POINTS` | 422 | Not enough points |
| `INVALID_TOKEN` | 401 | JWT token invalid/expired |
| `FORBIDDEN` | 403 | Insufficient permissions |

---

## Performance Considerations

### Caching Strategy

1. **User Profile**: Redis cache (1 hour TTL)
   - Key: `user:profile:{user_id}`
   - Invalidate on profile update

2. **User Addresses**: Redis cache (30 min TTL)
   - Key: `user:addresses:{user_id}`
   - Invalidate on address CRUD

3. **Wishlist**: Redis cache (15 min TTL)
   - Key: `user:wishlist:{user_id}`
   - Invalidate on wishlist changes

4. **Loyalty Points**: Redis cache (5 min TTL)
   - Key: `user:loyalty:{user_id}`
   - Invalidate on point changes

### Database Optimization

1. **Read Replicas**: 2-3 read replicas for read-heavy operations
2. **Connection Pooling**: 10-50 connections per instance
3. **Query Optimization**: All queries use proper indexes
4. **Partitioning**: Activity log partitioned by year

### Monitoring Metrics

- **User registrations/day**: Track growth
- **Active users**: Daily/monthly active users
- **API response time**: P95 < 100ms, P99 < 200ms
- **Database query time**: <10ms for indexed queries
- **Cache hit rate**: >90%
- **Wishlist size**: Average items per user
- **Loyalty points earned/redeemed**: Track engagement

### Scaling Strategy

1. **Horizontal Scaling**: Deploy 3-5 service instances
2. **Database Scaling**: Master-slave replication with read replicas
3. **Sharding** (future): Shard by user_id % N for >10M users
4. **CDN**: Cache user avatars

---

## Security Considerations

### Authentication & Authorization

- All endpoints require valid JWT token (except registration/login)
- JWT tokens issued by Keycloak, validated by User Service
- Role-based access control (RBAC) for admin endpoints
- Users can only access their own data

### Data Protection

- **PII Encryption**: Sensitive data encrypted at rest
- **TLS/SSL**: All API calls over HTTPS
- **Password Security**: Handled by Keycloak (bcrypt hashing)
- **Payment Tokens**: Only tokenized data stored (PCI DSS compliant)
- **GDPR Compliance**: Soft delete, data anonymization, right to be forgotten

### Input Validation

- Email: Valid email format, max 255 chars
- Password: Min 8 chars, complexity requirements (handled by Keycloak)
- Phone: E.164 format validation
- Addresses: Postal code validation per country

### Rate Limiting

- **Registration**: 5 attempts per hour per IP
- **Login**: 5 attempts per 15 minutes per email
- **Profile updates**: 10 requests per minute per user
- **API calls**: 1000 requests per hour per user

---

## Testing Strategy

### Unit Tests
- User profile validation
- Address validation & geocoding
- Loyalty points calculation
- Wishlist price comparison logic

### Integration Tests
- Keycloak integration (create user, login)
- Product Service integration (wishlist)
- Kafka event publishing/consuming
- Database transactions

### Load Tests
- 1,000 concurrent user logins
- 10,000 profile reads/sec
- 1,000 address CRUD operations/sec

---

## Deployment

### Environment Variables

```bash
# Application
APP_NAME=user-service
APP_ENV=production
APP_DEBUG=false
APP_PORT=8000

# Database (MySQL)
DB_CONNECTION=mysql
DB_HOST=user-service-db
DB_PORT=3306
DB_DATABASE=user_service
DB_USERNAME=user_service_user
DB_PASSWORD=${DB_PASSWORD}

# Redis Cache
REDIS_HOST=redis-cluster
REDIS_PORT=6379
REDIS_PASSWORD=${REDIS_PASSWORD}
REDIS_DB=0

# Keycloak
KEYCLOAK_URL=https://keycloak.ecommerz.com
KEYCLOAK_REALM=ecommerce
KEYCLOAK_CLIENT_ID=user-service
KEYCLOAK_CLIENT_SECRET=${KEYCLOAK_CLIENT_SECRET}

# Kafka
KAFKA_BROKERS=kafka-1:9092,kafka-2:9092
KAFKA_TOPIC_PREFIX=ecommerce
KAFKA_CONSUMER_GROUP=user-service

# Service URLs
PRODUCT_SERVICE_URL=http://product-service:3001
NOTIFICATION_SERVICE_URL=http://notification-service:9006

# Feature Flags
ENABLE_WISHLIST_PRICE_ALERTS=true
ENABLE_LOYALTY_POINTS=true
```

### Health Checks

```http
GET /health
```

**Response**:
```json
{
  "status": "healthy",
  "version": "1.0.0",
  "dependencies": {
    "mysql": "ok",
    "redis": "ok",
    "keycloak": "ok",
    "kafka": "ok"
  },
  "uptime": 86400,
  "timestamp": "2026-01-10T10:30:00Z"
}
```

---

## GDPR Compliance

### Right to Access
```http
GET /api/v1/users/me/gdpr/data-export
Authorization: Bearer <token>
```

Returns complete user data in JSON format.

### Right to Be Forgotten
```http
DELETE /api/v1/users/me
Authorization: Bearer <token>
```

**Process**:
1. Soft delete user record
2. Anonymize PII data
3. Delete from Keycloak
4. Publish `user.deleted` event
5. Cascade delete to related services

### Data Retention
- Active users: Retained indefinitely
- Deleted users: Anonymized after 30 days
- Activity logs: Archived after 1 year, deleted after 3 years

---

## Future Enhancements

1. **Social Features**: User profiles, followers, activity feed
2. **Gift Registry**: Wedding/birthday gift lists
3. **Product Recommendations**: AI-based recommendations
4. **Referral Program**: Invite friends, earn points
5. **Multi-Language Support**: I18n for global markets
6. **Two-Factor Authentication**: Enhanced security
7. **Biometric Login**: Face ID, Touch ID support
8. **User Preferences ML**: Learn user behavior patterns

---

## Summary

**Total Tables**: 7  
**Storage Engine**: InnoDB (ACID compliance)  
**Character Set**: utf8mb4 (full Unicode support)  
**Estimated Size** (1M users): ~5GB  
**Query Performance**: <10ms for indexed queries  
**Scalability**: Horizontal via read replicas + sharding  
**Compliance**: GDPR, PCI DSS SAQ-A  
**Availability**: 99.9% with replication  

**Best Practices Implemented**:
✅ Database-per-service pattern  
✅ Soft deletes for audit trail  
✅ Audit fields (created_at, updated_at, deleted_at)  
✅ Proper indexing strategy  
✅ Foreign key constraints  
✅ JSON for flexible data  
✅ Outbox pattern for events  
✅ Partitioning for large tables  
✅ GDPR compliance  
✅ PCI DSS compliance for payment tokens  
✅ Keycloak integration for authentication  
✅ Loyalty points & gamification
