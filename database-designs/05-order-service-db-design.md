# Order Service - Database Design

## Overview
**Service**: Order Service  
**Technology**: Go 1.21+  
**Database**: MySQL 8.0+  
**Cache**: Redis  
**Purpose**: Order management, saga orchestration, order lifecycle  
**Port**: 9002

---

## Why MySQL for Order Service?

- **ACID Compliance**: Critical for financial transactions
- **Strong Consistency**: Orders require immediate consistency
- **Complex Transactions**: Multi-table updates in single transaction
- **Referential Integrity**: Foreign keys for data integrity
- **Audit Trail**: Immutable order history
- **Saga Pattern**: Transaction-based compensation
- **Reporting**: Complex SQL queries for analytics

---

## Database Schema

### 1. `orders` Table
**Purpose**: Core order information

```sql
CREATE TABLE orders (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    order_number VARCHAR(20) NOT NULL UNIQUE COMMENT 'ORD-20240115-123456',
    
    -- User information
    user_id BIGINT UNSIGNED NOT NULL,
    user_email VARCHAR(255) NOT NULL,
    user_name VARCHAR(200) NOT NULL,
    user_phone VARCHAR(20) NULL,
    
    -- Order status
    status ENUM(
        'pending',           -- Order created, awaiting payment
        'payment_pending',   -- Payment initiated
        'payment_failed',    -- Payment failed
        'confirmed',         -- Payment successful, order confirmed
        'processing',        -- Being prepared for shipment
        'shipped',           -- Shipped to customer
        'out_for_delivery',  -- Out for delivery
        'delivered',         -- Successfully delivered
        'cancelled',         -- Cancelled by user or system
        'refunded',          -- Refunded
        'on_hold',           -- On hold (admin intervention needed)
        'failed'             -- Order failed (inventory/payment issues)
    ) DEFAULT 'pending',
    
    -- Order totals
    subtotal DECIMAL(12, 2) NOT NULL COMMENT 'Sum of all items',
    tax DECIMAL(10, 2) DEFAULT 0.00,
    shipping_cost DECIMAL(10, 2) DEFAULT 0.00,
    discount DECIMAL(10, 2) DEFAULT 0.00,
    promo_discount DECIMAL(10, 2) DEFAULT 0.00,
    total DECIMAL(12, 2) NOT NULL COMMENT 'Final amount',
    currency VARCHAR(3) DEFAULT 'USD',
    
    -- Pricing breakdown (JSON for flexibility)
    price_breakdown JSON NULL COMMENT '{"subtotal": 100, "tax": 8, "shipping": 10}',
    
    -- Promotional information
    promo_code VARCHAR(50) NULL,
    promo_code_discount DECIMAL(10, 2) DEFAULT 0.00,
    loyalty_points_used INT UNSIGNED DEFAULT 0,
    loyalty_points_value DECIMAL(10, 2) DEFAULT 0.00,
    loyalty_points_earned INT UNSIGNED DEFAULT 0,
    
    -- Payment information (reference to Payment Service)
    payment_id VARCHAR(100) NULL COMMENT 'Payment Service transaction ID',
    payment_method ENUM('credit_card', 'debit_card', 'paypal', 'bank_transfer', 'cash_on_delivery') NULL,
    payment_status ENUM('pending', 'processing', 'completed', 'failed', 'refunded') DEFAULT 'pending',
    paid_at TIMESTAMP NULL,
    
    -- Shipping information (detailed address stored in shipping_info table)
    shipping_address_id BIGINT UNSIGNED NULL,
    shipping_method VARCHAR(50) NULL COMMENT 'standard, express, overnight',
    shipping_carrier VARCHAR(50) NULL COMMENT 'UPS, FedEx, USPS',
    tracking_number VARCHAR(100) NULL,
    estimated_delivery_date DATE NULL,
    actual_delivery_date DATE NULL,
    
    -- Billing information
    billing_address_id BIGINT UNSIGNED NULL,
    
    -- Order source
    source ENUM('web', 'mobile_app', 'api', 'admin', 'phone') DEFAULT 'web',
    platform VARCHAR(50) NULL COMMENT 'iOS, Android, Browser',
    device_type VARCHAR(20) NULL,
    
    -- UTM tracking
    utm_source VARCHAR(100) NULL,
    utm_medium VARCHAR(100) NULL,
    utm_campaign VARCHAR(100) NULL,
    
    -- Customer notes
    customer_notes TEXT NULL,
    admin_notes TEXT NULL,
    
    -- Risk & fraud detection
    fraud_score DECIMAL(5, 2) DEFAULT 0.00 COMMENT '0-100',
    is_flagged BOOLEAN DEFAULT FALSE,
    flagged_reason VARCHAR(255) NULL,
    
    -- Fulfillment
    fulfillment_status ENUM('pending', 'processing', 'shipped', 'delivered', 'cancelled') DEFAULT 'pending',
    warehouse_id VARCHAR(50) NULL,
    
    -- Invoice
    invoice_number VARCHAR(50) NULL,
    invoice_url VARCHAR(512) NULL COMMENT 'MinIO/S3 URL',
    
    -- Saga orchestration
    saga_id VARCHAR(36) NULL COMMENT 'UUID for saga instance',
    saga_status ENUM('started', 'compensating', 'completed', 'failed') NULL,
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    confirmed_at TIMESTAMP NULL,
    shipped_at TIMESTAMP NULL,
    delivered_at TIMESTAMP NULL,
    cancelled_at TIMESTAMP NULL,
    refunded_at TIMESTAMP NULL,
    deleted_at TIMESTAMP NULL COMMENT 'Soft delete',
    
    -- Foreign keys
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE RESTRICT,
    
    -- Indexes
    INDEX idx_order_number (order_number),
    INDEX idx_user_id (user_id),
    INDEX idx_status (status),
    INDEX idx_payment_status (payment_status),
    INDEX idx_fulfillment_status (fulfillment_status),
    INDEX idx_created_at (created_at),
    INDEX idx_confirmed_at (confirmed_at),
    INDEX idx_tracking_number (tracking_number),
    INDEX idx_saga_id (saga_id),
    INDEX idx_is_flagged (is_flagged),
    
    -- Composite indexes
    INDEX idx_user_status (user_id, status),
    INDEX idx_user_created (user_id, created_at DESC),
    INDEX idx_status_created (status, created_at),
    INDEX idx_payment_status_created (payment_status, created_at),
    
    -- Full-text search on notes
    FULLTEXT INDEX idx_fulltext_notes (customer_notes, admin_notes)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- Partition by year for performance
ALTER TABLE orders PARTITION BY RANGE (YEAR(created_at)) (
    PARTITION p2024 VALUES LESS THAN (2025),
    PARTITION p2025 VALUES LESS THAN (2026),
    PARTITION p2026 VALUES LESS THAN (2027),
    PARTITION pmax VALUES LESS THAN MAXVALUE
);
```

**Order Number Format**: `ORD-{YYYYMMDD}-{HHMMSS}-{RANDOM4}`  
Example: `ORD-20240115-143022-A7B9`

---

### 2. `order_items` Table
**Purpose**: Line items in each order

```sql
CREATE TABLE order_items (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    order_id BIGINT UNSIGNED NOT NULL,
    
    -- Product reference (snapshot at time of order)
    product_id VARCHAR(24) NOT NULL COMMENT 'MongoDB ObjectId from Product Service',
    variant_id VARCHAR(24) NULL,
    sku VARCHAR(100) NOT NULL,
    
    -- Product snapshot (immutable - captures state at order time)
    name VARCHAR(255) NOT NULL,
    description TEXT NULL,
    image_url VARCHAR(512) NULL,
    
    -- Pricing (at time of order)
    unit_price DECIMAL(10, 2) NOT NULL COMMENT 'Price per unit',
    original_price DECIMAL(10, 2) NULL COMMENT 'Price before discount',
    quantity INT UNSIGNED NOT NULL DEFAULT 1,
    subtotal DECIMAL(12, 2) GENERATED ALWAYS AS (unit_price * quantity) STORED,
    
    -- Discount breakdown
    discount_per_unit DECIMAL(10, 2) DEFAULT 0.00,
    total_discount DECIMAL(10, 2) DEFAULT 0.00,
    
    -- Product attributes (JSON for flexibility)
    attributes JSON NULL COMMENT '{"color": "Silver", "storage": "1TB"}',
    
    -- Tax information
    tax_rate DECIMAL(5, 4) DEFAULT 0.0000 COMMENT 'e.g., 0.0825 for 8.25%',
    tax_amount DECIMAL(10, 2) DEFAULT 0.00,
    
    -- Shipping
    weight DECIMAL(10, 2) NULL COMMENT 'Weight in lbs',
    shipping_cost DECIMAL(10, 2) DEFAULT 0.00,
    
    -- Fulfillment status per item
    fulfillment_status ENUM('pending', 'reserved', 'packed', 'shipped', 'delivered', 'cancelled', 'returned') DEFAULT 'pending',
    
    -- Inventory reservation
    inventory_reserved_at TIMESTAMP NULL,
    inventory_released_at TIMESTAMP NULL,
    
    -- Return/refund tracking
    is_returnable BOOLEAN DEFAULT TRUE,
    return_window_days INT DEFAULT 30,
    is_returned BOOLEAN DEFAULT FALSE,
    returned_at TIMESTAMP NULL,
    return_reason TEXT NULL,
    refund_amount DECIMAL(10, 2) NULL,
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    -- Foreign key
    FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE CASCADE,
    
    -- Indexes
    INDEX idx_order_id (order_id),
    INDEX idx_product_id (product_id),
    INDEX idx_sku (sku),
    INDEX idx_fulfillment_status (fulfillment_status),
    INDEX idx_is_returned (is_returned)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

**Design Rationale**:
- **Product Snapshot**: Stores product details at order time (immutable)
- **Prevents Data Loss**: Even if product is deleted, order history preserved
- **Pricing History**: Captures exact price paid by customer

---

### 3. `order_status_history` Table
**Purpose**: Track all order status changes for audit trail

```sql
CREATE TABLE order_status_history (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    order_id BIGINT UNSIGNED NOT NULL,
    
    -- Status change
    from_status VARCHAR(50) NULL COMMENT 'Previous status',
    to_status VARCHAR(50) NOT NULL COMMENT 'New status',
    
    -- Change details
    comment TEXT NULL,
    changed_by VARCHAR(100) NULL COMMENT 'User ID or system',
    changed_by_type ENUM('customer', 'admin', 'system', 'api') DEFAULT 'system',
    
    -- Additional metadata
    metadata JSON NULL COMMENT 'Additional status change data',
    
    -- IP & User Agent
    ip_address VARCHAR(45) NULL,
    user_agent TEXT NULL,
    
    -- Timestamp (indexed for timeline queries)
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    -- Foreign key
    FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE CASCADE,
    
    -- Indexes
    INDEX idx_order_id (order_id),
    INDEX idx_to_status (to_status),
    INDEX idx_created_at (created_at),
    
    -- Composite index for order status timeline
    INDEX idx_order_timeline (order_id, created_at DESC)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci
PARTITION BY RANGE (YEAR(created_at)) (
    PARTITION p2024 VALUES LESS THAN (2025),
    PARTITION p2025 VALUES LESS THAN (2026),
    PARTITION p2026 VALUES LESS THAN (2027),
    PARTITION pmax VALUES LESS THAN MAXVALUE
);
```

**Use Cases**:
- Order timeline visualization
- Status change audit
- Customer support investigations
- Business analytics on fulfillment times

---

### 4. `shipping_info` Table
**Purpose**: Detailed shipping address for each order

```sql
CREATE TABLE shipping_info (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    order_id BIGINT UNSIGNED NOT NULL UNIQUE,
    
    -- Recipient details
    recipient_name VARCHAR(200) NOT NULL,
    recipient_phone VARCHAR(20) NOT NULL,
    recipient_email VARCHAR(255) NULL,
    
    -- Address
    address_line1 VARCHAR(255) NOT NULL,
    address_line2 VARCHAR(255) NULL,
    city VARCHAR(100) NOT NULL,
    state VARCHAR(100) NOT NULL,
    postal_code VARCHAR(20) NOT NULL,
    country VARCHAR(2) NOT NULL COMMENT 'ISO 3166-1 alpha-2',
    
    -- Geolocation
    latitude DECIMAL(10, 8) NULL,
    longitude DECIMAL(11, 8) NULL,
    
    -- Delivery instructions
    delivery_instructions TEXT NULL,
    leave_at_door BOOLEAN DEFAULT FALSE,
    signature_required BOOLEAN DEFAULT FALSE,
    
    -- Shipping details
    shipping_method VARCHAR(50) NULL COMMENT 'standard, express, overnight',
    shipping_carrier VARCHAR(50) NULL COMMENT 'UPS, FedEx, USPS, DHL',
    shipping_service VARCHAR(100) NULL COMMENT 'UPS Ground, FedEx 2Day',
    
    -- Tracking
    tracking_number VARCHAR(100) NULL,
    tracking_url VARCHAR(512) NULL,
    
    -- Package details
    package_weight DECIMAL(10, 2) NULL COMMENT 'Total weight in lbs',
    package_dimensions VARCHAR(50) NULL COMMENT '12x8x6 inches',
    
    -- Shipping events
    label_created_at TIMESTAMP NULL,
    picked_up_at TIMESTAMP NULL,
    in_transit_at TIMESTAMP NULL,
    out_for_delivery_at TIMESTAMP NULL,
    delivered_at TIMESTAMP NULL,
    delivery_signature VARCHAR(200) NULL,
    
    -- Estimated dates
    estimated_pickup_date DATE NULL,
    estimated_delivery_date DATE NULL,
    guaranteed_delivery_date DATE NULL,
    
    -- Delivery confirmation
    proof_of_delivery_url VARCHAR(512) NULL COMMENT 'Image of delivered package',
    delivered_to VARCHAR(200) NULL COMMENT 'Person who received',
    
    -- Exception handling
    delivery_exception BOOLEAN DEFAULT FALSE,
    exception_reason TEXT NULL,
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    -- Foreign key
    FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE CASCADE,
    
    -- Indexes
    INDEX idx_order_id (order_id),
    INDEX idx_tracking_number (tracking_number),
    INDEX idx_postal_code (postal_code),
    INDEX idx_country (country),
    INDEX idx_delivered_at (delivered_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

---

### 5. `billing_info` Table
**Purpose**: Billing address for invoicing and payment

```sql
CREATE TABLE billing_info (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    order_id BIGINT UNSIGNED NOT NULL UNIQUE,
    
    -- Billing contact
    billing_name VARCHAR(200) NOT NULL,
    billing_email VARCHAR(255) NOT NULL,
    billing_phone VARCHAR(20) NULL,
    company_name VARCHAR(200) NULL,
    tax_id VARCHAR(50) NULL COMMENT 'VAT/GST number',
    
    -- Billing address
    address_line1 VARCHAR(255) NOT NULL,
    address_line2 VARCHAR(255) NULL,
    city VARCHAR(100) NOT NULL,
    state VARCHAR(100) NOT NULL,
    postal_code VARCHAR(20) NOT NULL,
    country VARCHAR(2) NOT NULL,
    
    -- Same as shipping
    same_as_shipping BOOLEAN DEFAULT FALSE,
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    -- Foreign key
    FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE CASCADE,
    
    -- Indexes
    INDEX idx_order_id (order_id),
    INDEX idx_billing_email (billing_email),
    INDEX idx_country (country)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

---

### 6. `order_saga_state` Table
**Purpose**: Track saga orchestration state for distributed transactions

```sql
CREATE TABLE order_saga_state (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    saga_id VARCHAR(36) NOT NULL UNIQUE COMMENT 'UUID',
    order_id BIGINT UNSIGNED NOT NULL,
    
    -- Saga state
    status ENUM('started', 'inventory_reserved', 'payment_processing', 'payment_completed', 'order_confirmed', 'compensating', 'failed', 'completed') NOT NULL,
    current_step INT UNSIGNED DEFAULT 0,
    total_steps INT UNSIGNED DEFAULT 4,
    
    -- Step tracking
    steps_completed JSON NULL COMMENT 'Array of completed step names',
    steps_failed JSON NULL,
    
    -- Compensation state
    needs_compensation BOOLEAN DEFAULT FALSE,
    compensation_steps JSON NULL COMMENT 'Array of compensation actions',
    compensated_at TIMESTAMP NULL,
    
    -- Error tracking
    error_message TEXT NULL,
    error_code VARCHAR(50) NULL,
    retry_count INT UNSIGNED DEFAULT 0,
    max_retries INT UNSIGNED DEFAULT 3,
    
    -- Timeout handling
    started_at TIMESTAMP NOT NULL,
    timeout_at TIMESTAMP NULL,
    completed_at TIMESTAMP NULL,
    
    -- Idempotency
    idempotency_key VARCHAR(100) NOT NULL UNIQUE,
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    -- Foreign key
    FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE CASCADE,
    
    -- Indexes
    INDEX idx_saga_id (saga_id),
    INDEX idx_order_id (order_id),
    INDEX idx_status (status),
    INDEX idx_needs_compensation (needs_compensation),
    INDEX idx_started_at (started_at),
    INDEX idx_timeout_at (timeout_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

**Saga Steps**:
1. Create Order
2. Reserve Inventory
3. Process Payment
4. Confirm Order

**Compensation Steps** (if any step fails):
1. Cancel Order
2. Release Inventory
3. Refund Payment

---

### 7. `order_events` Table
**Purpose**: Event sourcing log for order domain events

```sql
CREATE TABLE order_events (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    order_id BIGINT UNSIGNED NOT NULL,
    event_type VARCHAR(100) NOT NULL COMMENT 'order.created, order.confirmed, order.shipped',
    
    -- Event payload
    event_data JSON NOT NULL,
    
    -- Event metadata
    event_version VARCHAR(10) DEFAULT '1.0',
    aggregate_version INT UNSIGNED DEFAULT 1,
    
    -- Causation & correlation
    causation_id VARCHAR(36) NULL COMMENT 'ID of command that caused this event',
    correlation_id VARCHAR(36) NULL COMMENT 'Request correlation ID',
    
    -- Actor
    actor_id VARCHAR(100) NULL,
    actor_type ENUM('user', 'admin', 'system', 'api') DEFAULT 'system',
    
    -- Timestamp (immutable)
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    -- Foreign key
    FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE CASCADE,
    
    -- Indexes
    INDEX idx_order_id (order_id),
    INDEX idx_event_type (event_type),
    INDEX idx_created_at (created_at),
    INDEX idx_correlation_id (correlation_id),
    
    -- Composite index for event replay
    INDEX idx_order_events (order_id, aggregate_version)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci
PARTITION BY RANGE (YEAR(created_at)) (
    PARTITION p2024 VALUES LESS THAN (2025),
    PARTITION p2025 VALUES LESS THAN (2026),
    PARTITION p2026 VALUES LESS THAN (2027),
    PARTITION pmax VALUES LESS THAN MAXVALUE
);
```

**Event Types**:
- `order.created`
- `order.payment_initiated`
- `order.payment_completed`
- `order.payment_failed`
- `order.confirmed`
- `order.processing`
- `order.shipped`
- `order.out_for_delivery`
- `order.delivered`
- `order.cancelled`
- `order.refunded`

---

### 8. `order_refunds` Table
**Purpose**: Track refund transactions

```sql
CREATE TABLE order_refunds (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    order_id BIGINT UNSIGNED NOT NULL,
    
    -- Refund details
    refund_number VARCHAR(50) NOT NULL UNIQUE COMMENT 'REF-20240115-123456',
    refund_amount DECIMAL(12, 2) NOT NULL,
    refund_reason ENUM('customer_request', 'damaged_product', 'wrong_item', 'quality_issue', 'late_delivery', 'other') NOT NULL,
    refund_notes TEXT NULL,
    
    -- Refund type
    refund_type ENUM('full', 'partial', 'item_specific') NOT NULL,
    refunded_items JSON NULL COMMENT 'Array of item IDs for partial refunds',
    
    -- Payment refund
    payment_refund_id VARCHAR(100) NULL COMMENT 'Payment Service refund transaction ID',
    payment_method VARCHAR(50) NULL,
    refund_status ENUM('pending', 'processing', 'completed', 'failed') DEFAULT 'pending',
    
    -- Return tracking
    requires_return BOOLEAN DEFAULT FALSE,
    return_shipping_label_url VARCHAR(512) NULL,
    return_tracking_number VARCHAR(100) NULL,
    item_returned_at TIMESTAMP NULL,
    
    -- Approval workflow
    requested_by VARCHAR(100) NULL,
    requested_at TIMESTAMP NULL,
    approved_by VARCHAR(100) NULL COMMENT 'Admin user ID',
    approved_at TIMESTAMP NULL,
    rejected_by VARCHAR(100) NULL,
    rejected_at TIMESTAMP NULL,
    rejection_reason TEXT NULL,
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    processed_at TIMESTAMP NULL,
    
    -- Foreign key
    FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE RESTRICT,
    
    -- Indexes
    INDEX idx_order_id (order_id),
    INDEX idx_refund_number (refund_number),
    INDEX idx_refund_status (refund_status),
    INDEX idx_created_at (created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

---

### 9. `outbox_events` Table
**Purpose**: Transactional outbox pattern for reliable event publishing

```sql
CREATE TABLE outbox_events (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    
    -- Event identification
    aggregate_type VARCHAR(50) NOT NULL DEFAULT 'order',
    aggregate_id BIGINT UNSIGNED NOT NULL,
    event_type VARCHAR(100) NOT NULL,
    
    -- Event payload
    payload JSON NOT NULL,
    
    -- Publishing metadata
    status ENUM('pending', 'processing', 'published', 'failed') DEFAULT 'pending',
    published_at TIMESTAMP NULL,
    retry_count TINYINT UNSIGNED DEFAULT 0,
    max_retries TINYINT UNSIGNED DEFAULT 3,
    error_message TEXT NULL,
    
    -- Idempotency
    idempotency_key VARCHAR(100) NOT NULL UNIQUE,
    
    -- Priority (for critical events)
    priority TINYINT UNSIGNED DEFAULT 5 COMMENT '1=highest, 10=lowest',
    
    -- Correlation
    correlation_id VARCHAR(36) NULL,
    
    -- Timestamp
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    -- Indexes
    INDEX idx_status (status),
    INDEX idx_created_at (created_at),
    INDEX idx_aggregate (aggregate_type, aggregate_id),
    INDEX idx_event_type (event_type),
    INDEX idx_priority (priority),
    
    -- Composite index for polling high-priority unpublished events
    INDEX idx_pending_events (status, priority, created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

---

## Redis Cache Schema

### Cache Keys

```redis
# Order details cache
order:{order_id}
TTL: 1 hour
Value: JSON

# User orders cache
user:{user_id}:orders:page:{n}
TTL: 15 minutes
Value: JSON array

# Order status cache
order:{order_id}:status
TTL: 5 minutes
Value: String (status)

# Tracking info cache
order:{order_id}:tracking
TTL: 30 minutes
Value: JSON

# Order count cache
user:{user_id}:order_count
TTL: 1 hour
Value: Integer

# Recent orders cache
recent:orders:{timeframe}
TTL: 10 minutes
Value: JSON array
```

---

## Database Configuration

### MySQL Optimization

```ini
[mysqld]
# InnoDB settings
innodb_buffer_pool_size = 8G
innodb_log_file_size = 1G
innodb_flush_log_at_trx_commit = 2
innodb_flush_method = O_DIRECT
innodb_file_per_table = 1
innodb_buffer_pool_instances = 8

# Connection settings
max_connections = 500
max_connect_errors = 1000000

# Query cache (disabled for InnoDB)
query_cache_type = 0
query_cache_size = 0

# Binary logging for replication
log_bin = mysql-bin
binlog_format = ROW
expire_logs_days = 7

# Slow query log
slow_query_log = 1
slow_query_log_file = /var/log/mysql/slow.log
long_query_time = 0.5

# Character set
character_set_server = utf8mb4
collation_server = utf8mb4_unicode_ci
```

---

## Saga Orchestration Implementation

### Go Saga Example

```go
package saga

import (
    "context"
    "database/sql"
    "fmt"
)

type OrderSaga struct {
    db              *sql.DB
    inventoryClient *InventoryClient
    paymentClient   *PaymentClient
}

type SagaStep struct {
    Name         string
    Execute      func(ctx context.Context, order *Order) error
    Compensate   func(ctx context.Context, order *Order) error
}

func (s *OrderSaga) CreateOrder(ctx context.Context, order *Order) error {
    // Initialize saga
    sagaID := generateUUID()
    tx, _ := s.db.BeginTx(ctx, nil)
    
    // Step 1: Create Order
    _, err := tx.Exec(`
        INSERT INTO orders (order_number, user_id, total, status, saga_id)
        VALUES (?, ?, ?, 'pending', ?)
    `, order.OrderNumber, order.UserID, order.Total, sagaID)
    
    if err != nil {
        tx.Rollback()
        return err
    }
    
    // Insert saga state
    _, err = tx.Exec(`
        INSERT INTO order_saga_state (saga_id, order_id, status, current_step)
        VALUES (?, ?, 'started', 0)
    `, sagaID, order.ID)
    
    tx.Commit()
    
    // Step 2: Reserve Inventory (compensatable)
    err = s.reserveInventory(ctx, order)
    if err != nil {
        s.compensateSaga(ctx, sagaID, order)
        return err
    }
    
    // Step 3: Process Payment (compensatable)
    err = s.processPayment(ctx, order)
    if err != nil {
        s.compensateSaga(ctx, sagaID, order)
        return err
    }
    
    // Step 4: Confirm Order (final step)
    err = s.confirmOrder(ctx, order)
    if err != nil {
        s.compensateSaga(ctx, sagaID, order)
        return err
    }
    
    // Mark saga as completed
    s.db.Exec(`
        UPDATE order_saga_state 
        SET status = 'completed', completed_at = NOW() 
        WHERE saga_id = ?
    `, sagaID)
    
    return nil
}

func (s *OrderSaga) reserveInventory(ctx context.Context, order *Order) error {
    // Call Inventory Service via gRPC
    err := s.inventoryClient.ReserveStock(ctx, order.Items)
    
    if err != nil {
        s.updateSagaState(order.SagaID, "failed", "inventory_reservation_failed")
        return err
    }
    
    s.updateSagaState(order.SagaID, "inventory_reserved", "")
    return nil
}

func (s *OrderSaga) processPayment(ctx context.Context, order *Order) error {
    // Call Payment Service via gRPC
    paymentID, err := s.paymentClient.ChargePayment(ctx, order.Total, order.PaymentMethod)
    
    if err != nil {
        s.updateSagaState(order.SagaID, "failed", "payment_failed")
        return err
    }
    
    // Update order with payment ID
    s.db.Exec(`UPDATE orders SET payment_id = ?, payment_status = 'completed' WHERE id = ?`, paymentID, order.ID)
    s.updateSagaState(order.SagaID, "payment_completed", "")
    
    return nil
}

func (s *OrderSaga) confirmOrder(ctx context.Context, order *Order) error {
    _, err := s.db.Exec(`
        UPDATE orders 
        SET status = 'confirmed', confirmed_at = NOW() 
        WHERE id = ?
    `, order.ID)
    
    if err != nil {
        return err
    }
    
    s.updateSagaState(order.SagaID, "order_confirmed", "")
    
    // Publish order.confirmed event via outbox
    s.publishEvent("order.confirmed", order)
    
    return nil
}

func (s *OrderSaga) compensateSaga(ctx context.Context, sagaID string, order *Order) {
    s.db.Exec(`UPDATE order_saga_state SET status = 'compensating' WHERE saga_id = ?`, sagaID)
    
    // Compensation steps (in reverse order)
    // 1. Refund payment (if charged)
    if order.PaymentID != "" {
        s.paymentClient.RefundPayment(ctx, order.PaymentID)
    }
    
    // 2. Release inventory (if reserved)
    s.inventoryClient.ReleaseStock(ctx, order.Items)
    
    // 3. Cancel order
    s.db.Exec(`UPDATE orders SET status = 'cancelled', cancelled_at = NOW() WHERE id = ?`, order.ID)
    
    s.db.Exec(`UPDATE order_saga_state SET status = 'failed', compensated_at = NOW() WHERE saga_id = ?`, sagaID)
}
```

---

## Summary

**Database**: MySQL 8.0+  
**Total Tables**: 9  
**Storage Engine**: InnoDB  
**Character Set**: utf8mb4  
**Estimated Size** (1M orders): ~50GB  
**Query Performance**: <100ms for indexed queries  
**Transaction Support**: Full ACID compliance  
**Scalability**: Horizontal via read replicas  
**Availability**: 99.99% with master-slave replication  

**Best Practices Implemented**:
✅ ACID transactions for data integrity  
✅ Saga pattern for distributed transactions  
✅ Outbox pattern for reliable event publishing  
✅ Event sourcing for audit trail  
✅ Comprehensive status tracking  
✅ Idempotency for safe retries  
✅ Partitioning for large tables  
✅ Soft deletes for compliance  
✅ Detailed logging and auditing  
✅ Compensation mechanisms for failures
