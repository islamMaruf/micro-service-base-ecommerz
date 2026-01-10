# Order Service - Complete Documentation

## Table of Contents
1. [Service Overview](#service-overview)
2. [Database Design](#database-design)
3. [Database Er Diagram]
4. [API Endpoints](#api-endpoints)
5. [System Flows](#system-flows)
6. [Inter-Service Communication](#inter-service-communication)
7. [Saga Orchestration](#saga-orchestration)
8. [Error Handling](#error-handling)
9. [Performance Considerations](#performance-considerations)
10. [Security Considerations](#security-considerations)
11. [Deployment](#deployment)
12. [Future Enhancements](#future-enhancements)

---

## Service Overview

**Service Name**: Order Service  
**Technology**: Go 1.21+  
**Primary Database**: MySQL 8.0+  
**Cache**: Redis  
**Message Broker**: Apache Kafka  
**Purpose**: Order management, saga orchestration, order lifecycle tracking  
**Port**: 9002  
**Repository**: `order-service/`

### Key Features
- ✅ Complete order lifecycle management
- ✅ Distributed transaction orchestration (Saga pattern)
- ✅ Real-time order status tracking
- ✅ Transactional outbox pattern for event publishing
- ✅ Order refunds and cancellations
- ✅ Shipment tracking integration
- ✅ Comprehensive audit trail
- ✅ Fraud detection scoring
- ✅ Multi-warehouse fulfillment

### Architecture Strategy

#### Saga Orchestration
Order Service acts as the **Saga Orchestrator** for the distributed order creation transaction:

1. **Create Order** (Local transaction)
2. **Reserve Inventory** (Remote service call with compensation)
3. **Process Payment** (Remote service call with compensation)
4. **Confirm Order** (Local transaction)

If any step fails, the saga triggers compensation steps in reverse order to maintain data consistency across services.

#### Transactional Outbox Pattern
- All events are written to `outbox_events` table in the same transaction as business data
- Outbox poller (100-200ms interval) publishes events to Kafka
- Guarantees at-least-once delivery semantics
- Prevents event loss during Kafka downtime

---

## Database Design

### Why MySQL?
- **ACID Compliance**: Critical for financial transactions
- **Strong Consistency**: Orders require immediate consistency
- **Complex Transactions**: Multi-table updates in single transaction
- **Referential Integrity**: Foreign keys for data integrity
- **Audit Trail**: Immutable order history
- **Saga Pattern**: Transaction-based compensation
- **Reporting**: Complex SQL queries for analytics

---

### Database Schema

#### 1. `orders` Table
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
    
    -- Shipping information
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
Example: `ORD-20260110-143022-A7B9`

---

#### 2. `order_items` Table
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

#### 3. `order_status_history` Table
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
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

---

#### 4. `shipping_info` Table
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

#### 5. `billing_info` Table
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

#### 6. `order_saga_state` Table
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

#### 7. `order_events` Table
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
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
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

#### 8. `order_refunds` Table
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

#### 9. `outbox_events` Table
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

### Redis Cache Schema

#### Cache Keys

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

## Er Diagram
```mermaid
erDiagram
    orders ||--o{ order_items : contains
    orders ||--|| shipping_addresses : has
    orders ||--o{ order_status_history : tracks
    orders ||--o{ order_events : logs
    
    orders {
        bigint id PK
        string order_number UK "ORD-YYYYMMDD-XXXXX"
        bigint user_id FK
        string cart_id "reference to Cart Service"
        enum status "pending, confirmed, processing, shipped, delivered, cancelled, refunded"
        decimal subtotal
        decimal tax
        decimal shipping_cost
        decimal discount
        decimal total
        string currency
        enum payment_status "pending, authorized, captured, failed, refunded"
        string payment_id "reference to Payment Service"
        enum fulfillment_status "unfulfilled, partial, fulfilled"
        string tracking_number
        string carrier
        text customer_notes
        text internal_notes
        timestamp confirmed_at
        timestamp shipped_at
        timestamp delivered_at
        timestamp cancelled_at
        string cancelled_reason
        timestamp created_at
        timestamp updated_at
    }
    
    order_items {
        bigint id PK
        bigint order_id FK
        bigint product_id
        bigint variant_id
        string sku
        string product_name
        string variant_name
        decimal unit_price
        integer quantity
        decimal subtotal
        decimal tax
        decimal discount
        decimal total
        json attributes
        enum fulfillment_status "pending, fulfilled, cancelled"
        timestamp created_at
    }
    
    shipping_addresses {
        bigint id PK
        bigint order_id FK
        string recipient_name
        string phone
        string email
        string address_line1
        string address_line2
        string city
        string state
        string postal_code
        string country
        decimal latitude
        decimal longitude
        timestamp created_at
    }
    
    order_status_history {
        bigint id PK
        bigint order_id FK
        enum old_status
        enum new_status
        string changed_by
        text notes
        timestamp changed_at
    }
    
    order_events {
        bigint id PK
        bigint order_id FK
        string event_type
        json event_data
        string source
        timestamp occurred_at
    }
```


## API Endpoints

### Base Path: `/api/v1/orders`

#### 1. Create Order

```http
POST /api/v1/orders
Authorization: Bearer <token>
Content-Type: application/json

{
  "cart_id": "cart_12345",
  "shipping_address_id": 1,
  "billing_address_id": 1,
  "shipping_method": "standard",
  "payment_method": "credit_card",
  "notes": "Please leave at door"
}
```

**Response**: `201 Created`
```json
{
  "success": true,
  "data": {
    "order_id": 50001,
    "order_number": "ORD-2026-50001",
    "status": "pending",
    "items": [
      {
        "product_id": 101,
        "name": "Sony WH-1000XM5",
        "quantity": 2,
        "price": 399.99,
        "subtotal": 799.98
      }
    ],
    "summary": {
      "subtotal": 1199.97,
      "tax": 119.99,
      "shipping": 0.00,
      "discount": 50.00,
      "total": 1269.96
    },
    "shipping_address": {
      "full_name": "John Doe",
      "street_address": "123 Main St",
      "city": "New York",
      "state": "NY",
      "postal_code": "10001",
      "country": "US"
    },
    "created_at": "2026-01-10T10:30:00Z"
  },
  "message": "Order placed successfully"
}
```

**Error Cases**:
- `400` - Cart is empty
- `409` - Items out of stock
- `422` - Invalid address
- `402` - Payment failed

---

#### 2. Get Orders List

```http
GET /api/v1/orders?page=1&limit=10&status=completed
Authorization: Bearer <token>
```

**Query Parameters**:
- `page` (int, default: 1)
- `limit` (int, default: 10)
- `status` (string) - `pending`, `confirmed`, `processing`, `shipped`, `delivered`, `cancelled`
- `date_from` (date)
- `date_to` (date)

**Response**: `200 OK`
```json
{
  "success": true,
  "data": [
    {
      "order_id": 50001,
      "order_number": "ORD-2026-50001",
      "status": "shipped",
      "items_count": 3,
      "total": 1269.96,
      "created_at": "2026-01-10T10:30:00Z",
      "tracking_number": "1Z999AA10123456784"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 45,
    "pages": 5
  }
}
```

---

#### 3. Get Order Details

```http
GET /api/v1/orders/{order_id}
Authorization: Bearer <token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "order_id": 50001,
    "order_number": "ORD-2026-50001",
    "status": "shipped",
    "items": [
      {
        "product_id": 101,
        "name": "Sony WH-1000XM5",
        "variant": "Black",
        "sku": "SONY-WH1000XM5-BLK",
        "quantity": 2,
        "price": 399.99,
        "subtotal": 799.98,
        "image": "...",
        "refundable": true
      }
    ],
    "summary": {
      "subtotal": 1199.97,
      "tax": 119.99,
      "shipping": 0.00,
      "discount": 50.00,
      "total": 1269.96,
      "paid": 1269.96,
      "refunded": 0.00
    },
    "shipping_address": {
      "full_name": "John Doe",
      "street_address": "123 Main St",
      "apartment": "Apt 4B",
      "city": "New York",
      "state": "NY",
      "postal_code": "10001",
      "country": "US",
      "phone": "+1234567890"
    },
    "billing_address": { },
    "shipping": {
      "method": "standard",
      "carrier": "UPS",
      "tracking_number": "1Z999AA10123456784",
      "tracking_url": "https://ups.com/track/1Z999AA10123456784",
      "estimated_delivery": "2026-01-15T00:00:00Z",
      "shipped_at": "2026-01-10T14:00:00Z"
    },
    "payment": {
      "method": "credit_card",
      "last4": "4242",
      "brand": "Visa",
      "status": "paid",
      "transaction_id": "txn_abc123",
      "paid_at": "2026-01-10T10:31:00Z"
    },
    "timeline": [
      {
        "status": "pending",
        "timestamp": "2026-01-10T10:30:00Z",
        "message": "Order placed"
      },
      {
        "status": "confirmed",
        "timestamp": "2026-01-10T10:31:00Z",
        "message": "Payment confirmed"
      },
      {
        "status": "processing",
        "timestamp": "2026-01-10T15:00:00Z",
        "message": "Order is being prepared"
      },
      {
        "status": "shipped",
        "timestamp": "2026-01-10T14:00:00Z",
        "message": "Order shipped"
      }
    ],
    "notes": "Please leave at door",
    "created_at": "2026-01-10T10:30:00Z",
    "updated_at": "2026-01-10T14:00:00Z"
  }
}
```

---

#### 4. Cancel Order

```http
POST /api/v1/orders/{order_id}/cancel
Authorization: Bearer <token>
Content-Type: application/json

{
  "reason": "Changed my mind"
}
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "order_id": 50001,
    "status": "cancelled",
    "refund_status": "pending",
    "refund_amount": 1269.96
  },
  "message": "Order cancelled successfully. Refund will be processed in 3-5 business days."
}
```

**Error Cases**:
- `422` - Order cannot be cancelled (already shipped)

---

#### 5. Request Refund

```http
POST /api/v1/orders/{order_id}/refund
Authorization: Bearer <token>
Content-Type: application/json

{
  "items": [
    {
      "order_item_id": 1,
      "quantity": 1,
      "reason": "Defective product"
    }
  ],
  "refund_type": "full"
}
```

**Response**: `201 Created`
```json
{
  "success": true,
  "data": {
    "refund_id": 1001,
    "order_id": 50001,
    "amount": 399.99,
    "status": "pending",
    "created_at": "2026-01-15T10:00:00Z"
  },
  "message": "Refund request submitted"
}
```

---

#### 6. Track Order

```http
GET /api/v1/orders/{order_id}/tracking
Authorization: Bearer <token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "order_id": 50001,
    "tracking_number": "1Z999AA10123456784",
    "carrier": "UPS",
    "status": "in_transit",
    "estimated_delivery": "2026-01-15T00:00:00Z",
    "events": [
      {
        "status": "picked_up",
        "location": "New York, NY",
        "timestamp": "2026-01-10T14:00:00Z",
        "description": "Package picked up"
      },
      {
        "status": "in_transit",
        "location": "Philadelphia, PA",
        "timestamp": "2026-01-11T08:00:00Z",
        "description": "Package in transit"
      }
    ]
  }
}
```

---

#### 7. Get Order Invoice

```http
GET /api/v1/orders/{order_id}/invoice
Authorization: Bearer <token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "order_id": 50001,
    "invoice_number": "INV-2026-50001",
    "invoice_url": "https://storage.ecommerz.com/invoices/INV-2026-50001.pdf",
    "generated_at": "2026-01-10T10:35:00Z"
  }
}
```

---

#### 8. Update Order Status (Admin)

```http
PATCH /api/v1/orders/{order_id}/status
Authorization: Bearer <admin_token>
Content-Type: application/json

{
  "status": "shipped",
  "tracking_number": "1Z999AA10123456784",
  "carrier": "UPS",
  "notes": "Package shipped via UPS Ground"
}
```

**Response**: `200 OK`

---

## System Flows

### 1. Order Creation Flow (Happy Path)

```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant Gateway
    participant OrderSvc as Order Service
    participant CartSvc as Cart Service
    participant InventorySvc as Inventory Service
    participant PaymentSvc as Payment Service
    participant Kafka
    participant NotifSvc as Notification Service

    User->>Frontend: Click "Place Order"
    Frontend->>Gateway: POST /api/v1/orders
    Gateway->>Gateway: Validate JWT token
    Gateway->>OrderSvc: Forward request
    
    OrderSvc->>CartSvc: GET /api/v1/cart/{cart_id}
    CartSvc-->>OrderSvc: Cart with items
    
    OrderSvc->>OrderSvc: BEGIN TRANSACTION
    OrderSvc->>OrderSvc: Create Order (PENDING)
    OrderSvc->>OrderSvc: INSERT INTO outbox_events (order.initiated)
    OrderSvc->>OrderSvc: COMMIT TRANSACTION
    
    OrderSvc->>InventorySvc: POST /inventory/reserve
    InventorySvc->>InventorySvc: Check & Reserve Stock
    InventorySvc-->>OrderSvc: Reservation Success
    
    OrderSvc->>OrderSvc: Update Order (RESERVED)
    OrderSvc->>OrderSvc: INSERT INTO outbox_events
    
    OrderSvc->>PaymentSvc: POST /payments/charge
    PaymentSvc->>PaymentSvc: Process Payment
    PaymentSvc-->>OrderSvc: Payment Success
    
    OrderSvc->>OrderSvc: BEGIN TRANSACTION
    OrderSvc->>OrderSvc: Update Order (CONFIRMED)
    OrderSvc->>OrderSvc: INSERT INTO outbox_events (order.created)
    OrderSvc->>OrderSvc: COMMIT TRANSACTION
    
    OrderSvc-->>Gateway: 201 Created
    Gateway-->>Frontend: Order confirmed
    Frontend->>User: Show order confirmation
    
    Note over Kafka: Outbox Poller publishes events
    Kafka-->>NotifSvc: order.created event
    NotifSvc->>User: Email: Order Confirmation
```

---

### 2. Order Cancellation with Compensation

```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant Gateway
    participant OrderSvc as Order Service
    participant InventorySvc as Inventory Service
    participant PaymentSvc as Payment Service
    participant Kafka

    User->>Frontend: Cancel Order
    Frontend->>Gateway: POST /api/v1/orders/{id}/cancel
    Gateway->>OrderSvc: Cancel request
    
    OrderSvc->>OrderSvc: Check if cancellable
    OrderSvc->>OrderSvc: BEGIN SAGA COMPENSATION
    
    OrderSvc->>PaymentSvc: POST /payments/{id}/refund
    PaymentSvc->>PaymentSvc: Process Refund
    PaymentSvc-->>OrderSvc: Refund initiated
    
    OrderSvc->>InventorySvc: POST /inventory/release
    InventorySvc->>InventorySvc: Release Reserved Stock
    InventorySvc-->>OrderSvc: Stock released
    
    OrderSvc->>OrderSvc: BEGIN TRANSACTION
    OrderSvc->>OrderSvc: Update Order (CANCELLED)
    OrderSvc->>OrderSvc: INSERT INTO outbox_events (order.cancelled)
    OrderSvc->>OrderSvc: COMMIT TRANSACTION
    
    OrderSvc-->>Gateway: 200 OK
    Gateway-->>Frontend: Cancellation confirmed
    
    Kafka-->>User: Email: Order Cancelled & Refund Notice
```

---

### 3. Order Tracking Update Flow

```mermaid
sequenceDiagram
    participant Carrier as Shipping Carrier
    participant Webhook
    participant OrderSvc as Order Service
    participant Kafka
    participant NotifSvc as Notification Service
    participant User

    Carrier->>Webhook: POST /webhooks/shipping/update
    Webhook->>OrderSvc: Forward tracking update
    
    OrderSvc->>OrderSvc: Verify webhook signature
    OrderSvc->>OrderSvc: BEGIN TRANSACTION
    OrderSvc->>OrderSvc: Update shipping_info table
    OrderSvc->>OrderSvc: Update order status
    OrderSvc->>OrderSvc: INSERT INTO order_status_history
    OrderSvc->>OrderSvc: INSERT INTO outbox_events (order.shipped)
    OrderSvc->>OrderSvc: COMMIT TRANSACTION
    
    OrderSvc-->>Webhook: 200 OK
    
    Kafka-->>NotifSvc: order.shipped event
    NotifSvc->>User: Email/SMS: Order Shipped
```

---

## Inter-Service Communication

### Services Called by Order Service

1. **Cart Service**
   - **Purpose**: Retrieve cart items for order creation
   - **Endpoint**: `GET /api/v1/cart/{cart_id}`
   - **Protocol**: REST (sync)

2. **Inventory Service**
   - **Purpose**: Reserve/release inventory
   - **Endpoints**: 
     - `POST /api/v1/inventory/reserve`
     - `DELETE /api/v1/inventory/reserve/{id}`
   - **Protocol**: REST (sync) + Compensation

3. **Payment Service**
   - **Purpose**: Process payments and refunds
   - **Endpoints**:
     - `POST /api/v1/payments/charge`
     - `POST /api/v1/payments/{id}/refund`
   - **Protocol**: REST (sync) + Compensation

4. **User Service**
   - **Purpose**: Fetch user details and addresses
   - **Endpoint**: `GET /api/v1/users/{id}`
   - **Protocol**: REST (sync)

5. **Product Service**
   - **Purpose**: Fetch product details for order items
   - **Endpoint**: `GET /api/v1/products/{id}`
   - **Protocol**: REST (sync)

### Services That Call Order Service

1. **Frontend Service**
   - All order operations via API Gateway

2. **Admin Dashboard**
   - Order management operations

3. **Analytics Service**
   - Order data for reporting (async via Kafka events)

### Event Publishing

Order Service publishes these events to Kafka:

- `order.initiated`
- `order.created`
- `order.confirmed`
- `order.processing`
- `order.shipped`
- `order.out_for_delivery`
- `order.delivered`
- `order.cancelled`
- `order.refunded`

**Example Event**:
```json
{
  "event_type": "order.created",
  "event_id": "evt_abc123",
  "timestamp": "2026-01-10T10:30:00Z",
  "correlation_id": "req_xyz789",
  "data": {
    "order_id": 50001,
    "order_number": "ORD-2026-50001",
    "user_id": 12345,
    "total": 1269.96,
    "currency": "USD",
    "items_count": 3,
    "status": "confirmed"
  }
}
```

---

## Saga Orchestration

### Saga Pattern Implementation

Order Service implements the **Orchestration-based Saga** pattern where it acts as the central coordinator for distributed transactions.

#### Saga Steps

**Step 1: Create Order**
- Action: Create order record in pending state
- Compensation: Cancel order and mark as failed

**Step 2: Reserve Inventory**
- Action: Call Inventory Service to reserve stock
- Timeout: 30s
- Retries: 3 attempts with exponential backoff
- Compensation: Release reserved stock

**Step 3: Process Payment**
- Action: Call Payment Service to charge customer
- Timeout: 60s
- Retries: 2 attempts with exponential backoff
- Compensation: Refund payment

**Step 4: Confirm Order**
- Action: Update order to confirmed status
- No compensation needed (final step)

#### Saga State Tracking

```go
type OrderSaga struct {
    SagaID           string
    OrderID          int64
    CurrentStep      int
    Status           SagaStatus
    StepsCompleted   []string
    CompensationDone bool
    RetryCount       int
}

type SagaStatus string

const (
    SagaStarted            SagaStatus = "started"
    SagaInventoryReserved  SagaStatus = "inventory_reserved"
    SagaPaymentProcessing  SagaStatus = "payment_processing"
    SagaPaymentCompleted   SagaStatus = "payment_completed"
    SagaOrderConfirmed     SagaStatus = "order_confirmed"
    SagaCompensating       SagaStatus = "compensating"
    SagaCompleted          SagaStatus = "completed"
    SagaFailed             SagaStatus = "failed"
)
```

#### Compensation Logic

When any step fails, compensation steps execute in reverse order:

```go
func (s *OrderSagaOrchestrator) Compensate(ctx context.Context, saga *OrderSaga) error {
    log.Info("Starting saga compensation", "saga_id", saga.SagaID)
    
    // Update saga status
    saga.Status = SagaCompensating
    s.repo.UpdateSagaState(ctx, saga)
    
    // Reverse order compensation
    if saga.CurrentStep >= 3 {
        // Refund payment
        err := s.paymentClient.RefundPayment(ctx, saga.OrderID)
        if err != nil {
            log.Error("Payment refund failed", "error", err)
            // Retry with exponential backoff
        }
    }
    
    if saga.CurrentStep >= 2 {
        // Release inventory
        err := s.inventoryClient.ReleaseStock(ctx, saga.OrderID)
        if err != nil {
            log.Error("Inventory release failed", "error", err)
            // Retry with exponential backoff
        }
    }
    
    // Cancel order
    s.repo.UpdateOrderStatus(ctx, saga.OrderID, "cancelled")
    saga.Status = SagaFailed
    saga.CompensationDone = true
    s.repo.UpdateSagaState(ctx, saga)
    
    // Publish compensation event
    s.publishEvent(ctx, "order.cancelled", saga.OrderID)
    
    return nil
}
```

---

## Error Handling

### Error Response Format

```json
{
  "success": false,
  "error": {
    "code": "INSUFFICIENT_STOCK",
    "message": "One or more items are out of stock",
    "details": {
      "product_id": 101,
      "requested_quantity": 5,
      "available_quantity": 2
    }
  },
  "timestamp": "2026-01-10T10:30:00Z",
  "request_id": "req_abc123"
}
```

### Common Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `ORDER_NOT_FOUND` | 404 | Order does not exist |
| `CART_EMPTY` | 400 | Cannot create order from empty cart |
| `INSUFFICIENT_STOCK` | 409 | Product unavailable |
| `PAYMENT_FAILED` | 402 | Payment processing failed |
| `INVALID_ADDRESS` | 422 | Shipping/billing address invalid |
| `ORDER_NOT_CANCELLABLE` | 422 | Order already shipped |
| `REFUND_NOT_ALLOWED` | 422 | Refund window expired |
| `SAGA_TIMEOUT` | 504 | Distributed transaction timeout |
| `COMPENSATION_FAILED` | 500 | Saga compensation failed |

### Saga Error Handling

- **Timeouts**: Each saga step has a timeout (30-60s)
- **Retries**: Automatic retries with exponential backoff
- **Circuit Breaker**: Prevents cascade failures
- **Dead Letter Queue**: Failed events for manual review
- **Alerting**: PagerDuty alerts for critical failures

---

## Performance Considerations

### Caching Strategy

1. **Order Details**: Redis cache (1 hour TTL)
2. **Order Status**: Redis cache (5 min TTL)
3. **User Orders List**: Redis cache (15 min TTL)
4. **Tracking Info**: Redis cache (30 min TTL)

### Optimization Techniques

1. **Database Indexing**
   - Composite indexes on `(user_id, created_at)`
   - Index on `order_number` for fast lookups
   - Full-text search on notes

2. **Database Partitioning**
   - Range partitioning by year on `orders` table
   - Improves query performance for recent orders

3. **Async Operations**
   - Event publishing via outbox pattern (async)
   - Invoice generation (async background job)
   - Email notifications (async via Kafka)

4. **Connection Pooling**
   - MySQL connection pool: 50-100 connections
   - HTTP client pool for service calls

### Monitoring Metrics

- **Order creation rate**: Orders/sec
- **Saga completion rate**: % successful sagas
- **Saga compensation rate**: % failed sagas
- **Response time**: P95 < 500ms, P99 < 1000ms
- **Database query time**: P95 < 100ms
- **Event publishing lag**: < 1 second

### Scaling Strategy

1. **Horizontal Scaling**: Deploy multiple Order Service instances
2. **Database Read Replicas**: Separate read/write operations
3. **Saga Timeout Handling**: Dedicated saga manager service
4. **Event Streaming**: Kafka partitioning for parallelism

---

## Security Considerations

### Authentication & Authorization

- All endpoints require valid JWT token
- Users can only access their own orders
- Admin endpoints require admin role
- Service-to-service auth via mTLS

### Data Protection

- PII data encrypted at rest
- Payment data never stored (references only)
- Audit logging for all operations
- GDPR compliance for data deletion

### Input Validation

- Address validation with geocoding
- Order amount validation
- Idempotency keys for duplicate prevention

### Fraud Detection

- Fraud scoring on order creation
- Velocity checks (orders/time)
- IP address tracking
- Device fingerprinting

---

## Deployment

### Environment Variables

```bash
# Database
MYSQL_HOST=mysql:3306
MYSQL_DATABASE=order_db
MYSQL_USER=order_user
MYSQL_PASSWORD=secret
MYSQL_MAX_CONNECTIONS=100

# Redis
REDIS_HOST=redis-cluster:6379
REDIS_PASSWORD=secret
REDIS_DB=1

# Kafka
KAFKA_BROKERS=kafka-1:9092,kafka-2:9092
KAFKA_TOPIC_PREFIX=ecommerce
KAFKA_GROUP_ID=order-service

# Service URLs
CART_SERVICE_URL=http://cart-service:9001
INVENTORY_SERVICE_URL=http://inventory-service:9004
PAYMENT_SERVICE_URL=http://payment-service:9003
USER_SERVICE_URL=http://user-service:8080
PRODUCT_SERVICE_URL=http://product-service:8000

# Saga Configuration
SAGA_TIMEOUT=300s
SAGA_MAX_RETRIES=3
SAGA_COMPENSATION_TIMEOUT=180s

# Outbox Configuration
OUTBOX_POLL_INTERVAL=100ms
OUTBOX_BATCH_SIZE=50

# Config
PORT=9002
LOG_LEVEL=info
ENVIRONMENT=production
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
    "kafka": "ok",
    "cart_service": "ok",
    "inventory_service": "ok",
    "payment_service": "ok"
  },
  "uptime": 86400,
  "saga": {
    "active_sagas": 5,
    "pending_compensations": 0
  }
}
```

---

## Future Enhancements

1. **Split Shipments**: Support partial order fulfillment
2. **Gift Orders**: Gift wrapping and messages
3. **Subscriptions**: Recurring orders
4. **Order Scheduling**: Schedule delivery dates
5. **Pre-orders**: Support for upcoming products
6. **Multi-currency**: Support international orders
7. **Tax Calculation**: Real-time tax integration
8. **Advanced Fraud Detection**: ML-based fraud scoring
9. **Warehouse Optimization**: Smart warehouse selection
10. **Real-time Inventory**: WebSocket updates for stock changes

---

**Summary**:

Database: MySQL 8.0+  
Tables: 9 core tables + outbox  
Saga Pattern: Orchestration-based  
Event Publishing: Transactional outbox  
Availability: 99.99%  
Query Performance: <100ms  

**Best Practices Implemented**:
✅ ACID transactions  
✅ Saga pattern with compensation  
✅ Transactional outbox pattern  
✅ Event sourcing for audit trail  
✅ Comprehensive status tracking  
✅ Idempotency for safe retries  
✅ Database partitioning  
✅ Soft deletes for compliance  
✅ Detailed logging and auditing  
✅ Circuit breakers and retries
