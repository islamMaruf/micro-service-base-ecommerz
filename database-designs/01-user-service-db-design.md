# User Service - Database Design

## Overview
**Service**: User Service (Lightweight)  
**Technology**: Laravel (PHP 8.2+)  
**Database**: MySQL 8.0+  
**Purpose**: User profile management, addresses, wishlist, loyalty points  
**Note**: Authentication handled by Keycloak - this service only manages application-specific user data

---

## Database Schema

### 1. `users` Table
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

### 2. `addresses` Table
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

-- Ensure only one default address per type per user
CREATE UNIQUE INDEX idx_unique_default 
ON addresses(user_id, type, is_default) 
WHERE is_default = TRUE AND deleted_at IS NULL;
```

**Business Rules**:
- User can have multiple addresses
- Only one default address per type (shipping/billing)
- Soft delete for order history preservation
- Geolocation for distance-based shipping rates

---

### 3. `wishlist` Table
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

### 4. `payment_tokens` Table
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

### 5. `user_activity_log` Table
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

### 6. `outbox_events` Table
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

### 7. `loyalty_transactions` Table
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

## Database Configuration

### Connection Pool Settings
```ini
; Laravel database config (config/database.php)
[mysql]
host = user-service-db
port = 3306
database = user_service
username = user_service_user
password = ${DB_PASSWORD}
charset = utf8mb4
collation = utf8mb4_unicode_ci
timezone = UTC

; Connection pooling
pool_min = 10
pool_max = 50
max_idle_time = 300
max_lifetime = 3600
```

### Performance Optimization
```sql
-- MySQL Configuration (my.cnf)
[mysqld]
innodb_buffer_pool_size = 4G
innodb_log_file_size = 512M
innodb_flush_log_at_trx_commit = 2
innodb_flush_method = O_DIRECT
max_connections = 500
query_cache_type = 0
slow_query_log = 1
slow_query_log_file = /var/log/mysql/slow.log
long_query_time = 0.5
```

### Backup Strategy
```bash
# Daily full backup with retention
mysqldump --single-transaction --routines --triggers \
  --databases user_service > backup_$(date +%Y%m%d).sql

# Continuous binary log backup for point-in-time recovery
mysqlbinlog --read-from-remote-server --raw \
  --stop-never mysql-bin.000001
```

---

## Scaling Strategy

### Horizontal Scaling
1. **Read Replicas**: 2-3 read replicas for read-heavy operations (profile views, wishlist)
2. **Master-Slave Replication**: Async replication with <1s lag
3. **Load Balancer**: ProxySQL for read/write splitting

### Vertical Scaling
- 8 vCPU, 16GB RAM for production
- SSD storage with 10k IOPS

### Sharding Strategy (Future)
If user base exceeds 10M users:
- **Shard Key**: `user_id % 4` (4 shards)
- **Lookup Service**: Centralized user_id to shard mapping
- **Consistent Hashing**: For dynamic shard addition

---

## Data Retention & GDPR

### Soft Delete Implementation
```sql
-- Soft delete trigger
DELIMITER $$
CREATE TRIGGER before_user_delete 
BEFORE UPDATE ON users
FOR EACH ROW
BEGIN
    IF NEW.deleted_at IS NOT NULL AND OLD.deleted_at IS NULL THEN
        SET NEW.status = 'deleted';
        SET NEW.email = CONCAT('deleted_', OLD.id, '@deleted.local');
    END IF;
END$$
DELIMITER ;
```

### Data Anonymization
```sql
-- GDPR right to be forgotten
UPDATE users SET
    first_name = 'Deleted',
    last_name = 'User',
    email = CONCAT('deleted_', id, '@gdpr.local'),
    phone = NULL,
    preferences = NULL,
    deleted_at = NOW()
WHERE id = ?;

-- Cascade to related tables
DELETE FROM addresses WHERE user_id = ?;
DELETE FROM wishlist WHERE user_id = ?;
DELETE FROM payment_tokens WHERE user_id = ?;
```

### Retention Policy
- Active users: Retained indefinitely
- Inactive users (no login 2 years): Flagged for review
- Deleted users: Anonymized after 30 days
- Activity logs: Archived after 1 year, deleted after 3 years

---

## Monitoring & Alerts

### Key Metrics
```sql
-- Active users (last 30 days)
SELECT COUNT(*) FROM users 
WHERE last_login_at > DATE_SUB(NOW(), INTERVAL 30 DAY);

-- Loyalty tier distribution
SELECT loyalty_tier, COUNT(*) 
FROM users WHERE status = 'active' 
GROUP BY loyalty_tier;

-- Wishlist conversion rate
SELECT 
    (SELECT COUNT(DISTINCT user_id) FROM orders) /
    (SELECT COUNT(DISTINCT user_id) FROM wishlist) * 100 
AS wishlist_conversion_rate;
```

### Performance Queries
```sql
-- Slow query detection
SELECT query_time, sql_text 
FROM mysql.slow_log 
WHERE query_time > 1.0 
ORDER BY query_time DESC LIMIT 10;

-- Index usage
SELECT 
    table_name, 
    index_name, 
    cardinality,
    (SELECT COUNT(*) FROM information_schema.tables 
     WHERE table_schema = 'user_service') AS table_count
FROM information_schema.statistics 
WHERE table_schema = 'user_service';
```

---

## Migration Scripts

### Laravel Migration Example
```php
<?php
// database/migrations/2024_01_01_000001_create_users_table.php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('users', function (Blueprint $table) {
            $table->id();
            $table->uuid('keycloak_user_id')->unique();
            $table->string('email')->unique();
            $table->string('first_name', 100);
            $table->string('last_name', 100);
            $table->string('phone', 20)->nullable();
            $table->date('date_of_birth')->nullable();
            $table->enum('gender', ['male', 'female', 'other', 'prefer_not_to_say'])->nullable();
            
            $table->unsignedInteger('loyalty_points')->default(0);
            $table->enum('loyalty_tier', ['bronze', 'silver', 'gold', 'platinum'])->default('bronze');
            $table->decimal('total_spent', 12, 2)->default(0);
            $table->unsignedInteger('order_count')->default(0);
            
            $table->json('preferences')->nullable();
            
            $table->boolean('newsletter_subscribed')->default(false);
            $table->boolean('sms_notifications')->default(true);
            $table->boolean('email_notifications')->default(true);
            
            $table->enum('status', ['active', 'inactive', 'suspended', 'deleted'])->default('active');
            $table->timestamp('email_verified_at')->nullable();
            $table->timestamp('last_login_at')->nullable();
            $table->string('last_login_ip', 45)->nullable();
            
            $table->timestamps();
            $table->softDeletes();
            
            $table->index(['email']);
            $table->index(['status']);
            $table->index(['loyalty_tier']);
            $table->fullText(['first_name', 'last_name'], 'idx_fulltext_name');
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('users');
    }
};
```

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
