# Payment Service - Complete Documentation

## Table of Contents
1. [Service Overview](#service-overview)
2. [Database Design](#database-design)
3. [API Endpoints](#api-endpoints)
4. [System Flows](#system-flows)
5. [Inter-Service Communication](#inter-service-communication)
6. [Payment Gateway Integration](#payment-gateway-integration)
7. [Error Handling](#error-handling)
8. [Performance Considerations](#performance-considerations)
9. [Security Considerations](#security-considerations)
10. [PCI DSS Compliance](#pci-dss-compliance)
11. [Deployment](#deployment)
12. [Future Enhancements](#future-enhancements)

---

## Service Overview

**Service Name**: Payment Service  
**Technology**: Go 1.21+  
**Primary Database**: MySQL 8.0+  
**Cache**: Redis  
**Message Broker**: Apache Kafka  
**Purpose**: Payment processing, gateway integration, PCI DSS compliance  
**Port**: 9003  
**Security Level**: **PCI DSS Level 1**  
**Repository**: `payment-service/`

### Key Features
- ✅ Multi-gateway support (Stripe, PayPal, Square)
- ✅ PCI DSS Level 1 compliant
- ✅ Tokenized payment methods (no card storage)
- ✅ 3D Secure / SCA support
- ✅ Refund processing
- ✅ Dispute/chargeback management
- ✅ Comprehensive fraud detection
- ✅ Webhook handling with signature verification
- ✅ Idempotency for safe retries
- ✅ Real-time payment status updates

### Architecture Strategy

#### Security-First Design
- **NO CREDIT CARD NUMBERS STORED** - Only tokenized references
- **NO CVV/CVC STORED** - Never persist security codes
- **Encryption at Rest**: AES-256 for sensitive data
- **Encryption in Transit**: TLS 1.3 only
- **Tokenization**: All payment methods tokenized via gateways
- **Data Masking**: Card numbers masked in logs (****1234)

#### Gateway Abstraction Layer
Payment Service provides a unified interface across multiple payment gateways:

```go
type PaymentGateway interface {
    CreatePayment(ctx context.Context, req *PaymentRequest) (*Payment, error)
    CapturePayment(ctx context.Context, paymentID string) (*Payment, error)
    RefundPayment(ctx context.Context, paymentID string, amount float64) (*Refund, error)
    SavePaymentMethod(ctx context.Context, userID int64, token string) (*PaymentMethod, error)
    VerifyWebhook(signature string, payload []byte) error
}
```

Supported Gateways:
- **Stripe** (Primary)
- **PayPal** (Alternative)
- **Square** (Point of Sale)
- **Authorize.Net** (Enterprise)

---

## Database Design

### Why MySQL?
- **ACID Compliance**: Critical for financial transactions
- **Strong Consistency**: Payments require immediate consistency
- **Referential Integrity**: Foreign keys for data integrity
- **Audit Trail**: Immutable payment history
- **Transaction Support**: Multi-table atomic updates
- **Regulatory Compliance**: Required for PCI DSS

---

### Database Schema

#### 1. `payments` Table
**Purpose**: Core payment transaction records

```sql
CREATE TABLE payments (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    payment_number VARCHAR(50) NOT NULL UNIQUE COMMENT 'PAY-20240115-123456',
    
    -- Transaction reference
    order_id BIGINT UNSIGNED NOT NULL COMMENT 'Reference to Order Service',
    user_id BIGINT UNSIGNED NOT NULL,
    
    -- Payment gateway
    gateway ENUM('stripe', 'paypal', 'square', 'authorize_net') NOT NULL,
    gateway_transaction_id VARCHAR(255) NULL COMMENT 'Stripe charge ID, PayPal transaction ID',
    gateway_customer_id VARCHAR(255) NULL COMMENT 'Stripe customer ID',
    
    -- Payment method (tokenized)
    payment_method_type ENUM('credit_card', 'debit_card', 'paypal', 'bank_account', 'apple_pay', 'google_pay') NOT NULL,
    payment_method_token VARCHAR(255) NULL COMMENT 'Payment method token from gateway',
    
    -- Card details (masked - NO FULL CARD NUMBERS)
    card_brand VARCHAR(50) NULL COMMENT 'Visa, Mastercard, Amex',
    card_last4 VARCHAR(4) NULL COMMENT 'Last 4 digits only',
    card_exp_month TINYINT UNSIGNED NULL,
    card_exp_year SMALLINT UNSIGNED NULL,
    card_fingerprint VARCHAR(64) NULL COMMENT 'Unique card identifier (hashed)',
    
    -- Transaction amounts
    amount DECIMAL(12, 2) NOT NULL COMMENT 'Total amount charged',
    currency VARCHAR(3) DEFAULT 'USD',
    
    -- Fees & net amount
    gateway_fee DECIMAL(10, 2) DEFAULT 0.00 COMMENT 'Payment processor fee',
    platform_fee DECIMAL(10, 2) DEFAULT 0.00 COMMENT 'Our platform fee',
    net_amount DECIMAL(12, 2) GENERATED ALWAYS AS (amount - gateway_fee - platform_fee) STORED,
    
    -- Payment status
    status ENUM(
        'initiated',        -- Payment started
        'pending',          -- Awaiting confirmation
        'processing',       -- Being processed by gateway
        'requires_action',  -- 3D Secure or additional verification needed
        'succeeded',        -- Payment successful
        'failed',           -- Payment failed
        'cancelled',        -- Cancelled by user
        'refunded',         -- Full refund issued
        'partially_refunded', -- Partial refund issued
        'disputed',         -- Chargeback/dispute initiated
        'expired'           -- Payment session expired
    ) DEFAULT 'initiated',
    
    -- Failure details
    failure_code VARCHAR(50) NULL,
    failure_message TEXT NULL,
    decline_code VARCHAR(50) NULL COMMENT 'card_declined, insufficient_funds, etc',
    
    -- 3D Secure / SCA
    requires_3d_secure BOOLEAN DEFAULT FALSE,
    three_d_secure_status ENUM('not_required', 'pending', 'authenticated', 'failed') DEFAULT 'not_required',
    three_d_secure_redirect_url VARCHAR(512) NULL,
    
    -- Risk & fraud
    fraud_score DECIMAL(5, 2) DEFAULT 0.00 COMMENT '0-100',
    is_flagged BOOLEAN DEFAULT FALSE,
    flagged_reason VARCHAR(255) NULL,
    risk_level ENUM('low', 'medium', 'high', 'blocked') DEFAULT 'low',
    
    -- Billing details
    billing_name VARCHAR(200) NULL,
    billing_email VARCHAR(255) NULL,
    billing_address_line1 VARCHAR(255) NULL,
    billing_city VARCHAR(100) NULL,
    billing_state VARCHAR(100) NULL,
    billing_postal_code VARCHAR(20) NULL,
    billing_country VARCHAR(2) NULL,
    
    -- IP & device fingerprinting
    ip_address VARCHAR(45) NULL,
    user_agent TEXT NULL,
    device_fingerprint VARCHAR(64) NULL,
    
    -- Metadata
    description TEXT NULL,
    metadata JSON NULL COMMENT 'Additional payment metadata',
    
    -- Reconciliation
    reconciled BOOLEAN DEFAULT FALSE,
    reconciled_at TIMESTAMP NULL,
    settlement_date DATE NULL,
    payout_id VARCHAR(255) NULL COMMENT 'Stripe payout ID',
    
    -- Idempotency
    idempotency_key VARCHAR(100) NOT NULL UNIQUE COMMENT 'Prevent duplicate charges',
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    authorized_at TIMESTAMP NULL,
    captured_at TIMESTAMP NULL,
    failed_at TIMESTAMP NULL,
    cancelled_at TIMESTAMP NULL,
    refunded_at TIMESTAMP NULL,
    expires_at TIMESTAMP NULL COMMENT 'Payment session expiry',
    
    -- Indexes
    INDEX idx_payment_number (payment_number),
    INDEX idx_order_id (order_id),
    INDEX idx_user_id (user_id),
    INDEX idx_status (status),
    INDEX idx_gateway (gateway),
    INDEX idx_gateway_transaction_id (gateway_transaction_id),
    INDEX idx_created_at (created_at),
    INDEX idx_settlement_date (settlement_date),
    INDEX idx_idempotency_key (idempotency_key),
    INDEX idx_is_flagged (is_flagged),
    
    -- Composite indexes
    INDEX idx_user_status (user_id, status),
    INDEX idx_status_created (status, created_at),
    INDEX idx_gateway_status (gateway, status),
    INDEX idx_reconciled (reconciled, settlement_date)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- Partition by year for performance
ALTER TABLE payments PARTITION BY RANGE (YEAR(created_at)) (
    PARTITION p2024 VALUES LESS THAN (2025),
    PARTITION p2025 VALUES LESS THAN (2026),
    PARTITION p2026 VALUES LESS THAN (2027),
    PARTITION pmax VALUES LESS THAN MAXVALUE
);
```

**Payment Number Format**: `PAY-{YYYYMMDD}-{HHMMSS}-{RANDOM4}`  
Example: `PAY-20260110-143022-K9L3`

---

#### 2. `refunds` Table
**Purpose**: Refund transactions

```sql
CREATE TABLE refunds (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    refund_number VARCHAR(50) NOT NULL UNIQUE COMMENT 'REF-20240115-123456',
    
    -- Reference to original payment
    payment_id BIGINT UNSIGNED NOT NULL,
    order_id BIGINT UNSIGNED NOT NULL,
    
    -- Gateway refund reference
    gateway ENUM('stripe', 'paypal', 'square', 'authorize_net') NOT NULL,
    gateway_refund_id VARCHAR(255) NULL COMMENT 'Stripe refund ID',
    gateway_transaction_id VARCHAR(255) NULL COMMENT 'Original transaction ID',
    
    -- Refund details
    refund_type ENUM('full', 'partial') NOT NULL,
    amount DECIMAL(12, 2) NOT NULL COMMENT 'Refund amount',
    currency VARCHAR(3) DEFAULT 'USD',
    
    -- Refund reason
    reason ENUM(
        'duplicate',
        'fraudulent',
        'requested_by_customer',
        'product_not_received',
        'product_defective',
        'wrong_item',
        'order_cancelled',
        'other'
    ) NOT NULL,
    reason_notes TEXT NULL,
    
    -- Status
    status ENUM('pending', 'processing', 'succeeded', 'failed', 'cancelled') DEFAULT 'pending',
    
    -- Failure details
    failure_code VARCHAR(50) NULL,
    failure_message TEXT NULL,
    
    -- Approval workflow
    requested_by VARCHAR(100) NULL COMMENT 'User ID or system',
    approved_by VARCHAR(100) NULL COMMENT 'Admin user ID',
    approved_at TIMESTAMP NULL,
    rejected_by VARCHAR(100) NULL,
    rejected_at TIMESTAMP NULL,
    
    -- Processing details
    gateway_fee_refunded DECIMAL(10, 2) DEFAULT 0.00,
    net_refund DECIMAL(12, 2) GENERATED ALWAYS AS (amount - gateway_fee_refunded) STORED,
    
    -- Metadata
    metadata JSON NULL,
    
    -- Idempotency
    idempotency_key VARCHAR(100) NOT NULL UNIQUE,
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    processed_at TIMESTAMP NULL,
    
    -- Foreign key
    FOREIGN KEY (payment_id) REFERENCES payments(id) ON DELETE RESTRICT,
    
    -- Indexes
    INDEX idx_refund_number (refund_number),
    INDEX idx_payment_id (payment_id),
    INDEX idx_order_id (order_id),
    INDEX idx_status (status),
    INDEX idx_gateway_refund_id (gateway_refund_id),
    INDEX idx_created_at (created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

---

#### 3. `payment_methods` Table
**Purpose**: Saved payment methods for users (tokenized)

```sql
CREATE TABLE payment_methods (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    user_id BIGINT UNSIGNED NOT NULL,
    
    -- Gateway information
    gateway ENUM('stripe', 'paypal', 'square', 'authorize_net') NOT NULL,
    gateway_customer_id VARCHAR(255) NOT NULL COMMENT 'Stripe customer ID',
    gateway_payment_method_id VARCHAR(255) NOT NULL COMMENT 'Stripe payment method ID',
    
    -- Payment method type
    type ENUM('credit_card', 'debit_card', 'paypal', 'bank_account') NOT NULL,
    
    -- Card details (masked - NO FULL CARD NUMBERS)
    card_brand VARCHAR(50) NULL COMMENT 'Visa, Mastercard, Amex',
    card_last4 VARCHAR(4) NULL,
    card_exp_month TINYINT UNSIGNED NULL,
    card_exp_year SMALLINT UNSIGNED NULL,
    card_fingerprint VARCHAR(64) NULL COMMENT 'Unique card identifier',
    card_funding ENUM('credit', 'debit', 'prepaid', 'unknown') NULL,
    
    -- Bank account details (if applicable)
    bank_name VARCHAR(100) NULL,
    bank_account_last4 VARCHAR(4) NULL,
    bank_routing_number_last4 VARCHAR(4) NULL,
    
    -- PayPal details
    paypal_email VARCHAR(255) NULL,
    
    -- Billing details
    billing_name VARCHAR(200) NULL,
    billing_email VARCHAR(255) NULL,
    billing_phone VARCHAR(20) NULL,
    billing_address JSON NULL COMMENT 'Full billing address',
    
    -- Status
    is_default BOOLEAN DEFAULT FALSE,
    is_verified BOOLEAN DEFAULT FALSE,
    status ENUM('active', 'expired', 'failed_verification', 'revoked', 'deleted') DEFAULT 'active',
    
    -- Verification
    verified_at TIMESTAMP NULL,
    verification_method VARCHAR(50) NULL COMMENT 'micro_deposits, instant, manual',
    
    -- Usage tracking
    last_used_at TIMESTAMP NULL,
    usage_count INT UNSIGNED DEFAULT 0,
    
    -- Security
    requires_cvv BOOLEAN DEFAULT TRUE,
    three_d_secure_usage ENUM('required', 'recommended', 'optional') DEFAULT 'recommended',
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP NULL COMMENT 'Soft delete',
    
    -- Indexes
    INDEX idx_user_id (user_id),
    INDEX idx_gateway (gateway),
    INDEX idx_status (status),
    INDEX idx_is_default (is_default),
    INDEX idx_card_fingerprint (card_fingerprint),
    INDEX idx_deleted_at (deleted_at),
    
    -- Composite index for user's default payment method
    INDEX idx_user_default (user_id, is_default, status),
    
    -- Unique constraint: one gateway payment method per user
    UNIQUE KEY idx_unique_gateway_pm (user_id, gateway, gateway_payment_method_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

---

#### 4. `payment_events` Table
**Purpose**: Event log for payment lifecycle tracking

```sql
CREATE TABLE payment_events (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    payment_id BIGINT UNSIGNED NOT NULL,
    
    -- Event details
    event_type VARCHAR(100) NOT NULL COMMENT 'payment.initiated, payment.succeeded, payment.failed',
    event_source VARCHAR(50) DEFAULT 'internal' COMMENT 'internal, webhook, api',
    
    -- Gateway webhook data
    gateway_event_id VARCHAR(255) NULL COMMENT 'Stripe event ID',
    gateway_event_type VARCHAR(100) NULL,
    
    -- Event payload
    event_data JSON NOT NULL,
    
    -- Event metadata
    event_version VARCHAR(10) DEFAULT '1.0',
    
    -- IP & User Agent
    ip_address VARCHAR(45) NULL,
    user_agent TEXT NULL,
    
    -- Processing
    processed BOOLEAN DEFAULT FALSE,
    processed_at TIMESTAMP NULL,
    
    -- Timestamp (immutable)
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    -- Foreign key
    FOREIGN KEY (payment_id) REFERENCES payments(id) ON DELETE CASCADE,
    
    -- Indexes
    INDEX idx_payment_id (payment_id),
    INDEX idx_event_type (event_type),
    INDEX idx_gateway_event_id (gateway_event_id),
    INDEX idx_created_at (created_at),
    INDEX idx_processed (processed)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

**Event Types**:
- `payment.initiated`
- `payment.processing`
- `payment.requires_action`
- `payment.succeeded`
- `payment.failed`
- `payment.cancelled`
- `refund.created`
- `refund.succeeded`
- `refund.failed`
- `dispute.created`
- `dispute.updated`

---

#### 5. `webhook_logs` Table
**Purpose**: Track webhook deliveries from payment gateways

```sql
CREATE TABLE webhook_logs (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    
    -- Gateway information
    gateway ENUM('stripe', 'paypal', 'square', 'authorize_net') NOT NULL,
    gateway_event_id VARCHAR(255) NOT NULL COMMENT 'Unique event ID from gateway',
    gateway_event_type VARCHAR(100) NOT NULL,
    
    -- Webhook payload
    payload JSON NOT NULL COMMENT 'Full webhook payload',
    
    -- Request headers
    headers JSON NULL COMMENT 'HTTP headers',
    
    -- Signature verification
    signature VARCHAR(512) NULL,
    signature_verified BOOLEAN DEFAULT FALSE,
    verification_error TEXT NULL,
    
    -- Processing status
    status ENUM('received', 'processing', 'processed', 'failed', 'ignored') DEFAULT 'received',
    processed_at TIMESTAMP NULL,
    
    -- Error handling
    error_message TEXT NULL,
    retry_count INT UNSIGNED DEFAULT 0,
    
    -- Related entities
    payment_id BIGINT UNSIGNED NULL,
    refund_id BIGINT UNSIGNED NULL,
    
    -- Request metadata
    ip_address VARCHAR(45) NULL,
    user_agent TEXT NULL,
    
    -- Timestamp
    received_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    -- Indexes
    INDEX idx_gateway (gateway),
    INDEX idx_gateway_event_id (gateway_event_id),
    INDEX idx_gateway_event_type (gateway_event_type),
    INDEX idx_status (status),
    INDEX idx_payment_id (payment_id),
    INDEX idx_received_at (received_at),
    
    -- Unique constraint to prevent duplicate webhook processing
    UNIQUE KEY idx_unique_gateway_event (gateway, gateway_event_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

---

#### 6. `disputes` Table
**Purpose**: Chargeback and dispute management

```sql
CREATE TABLE disputes (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    dispute_number VARCHAR(50) NOT NULL UNIQUE COMMENT 'DIS-20240115-123456',
    
    -- Reference to payment
    payment_id BIGINT UNSIGNED NOT NULL,
    order_id BIGINT UNSIGNED NULL,
    
    -- Gateway dispute reference
    gateway ENUM('stripe', 'paypal', 'square', 'authorize_net') NOT NULL,
    gateway_dispute_id VARCHAR(255) NOT NULL UNIQUE,
    
    -- Dispute details
    amount DECIMAL(12, 2) NOT NULL,
    currency VARCHAR(3) DEFAULT 'USD',
    
    -- Dispute reason
    reason ENUM(
        'fraudulent',
        'duplicate',
        'product_not_received',
        'product_unacceptable',
        'subscription_cancelled',
        'unrecognized',
        'credit_not_processed',
        'general',
        'other'
    ) NOT NULL,
    
    -- Status
    status ENUM(
        'warning_needs_response',
        'warning_under_review',
        'warning_closed',
        'needs_response',
        'under_review',
        'charge_refunded',
        'won',
        'lost'
    ) NOT NULL,
    
    -- Evidence submission
    evidence_submitted BOOLEAN DEFAULT FALSE,
    evidence_details JSON NULL COMMENT 'Evidence documents and details',
    evidence_due_by TIMESTAMP NULL,
    evidence_submitted_at TIMESTAMP NULL,
    
    -- Response
    customer_response TEXT NULL,
    merchant_response TEXT NULL,
    
    -- Outcome
    network_reason_code VARCHAR(50) NULL,
    decision VARCHAR(50) NULL COMMENT 'won, lost',
    decided_at TIMESTAMP NULL,
    
    -- Financial impact
    dispute_fee DECIMAL(10, 2) DEFAULT 15.00 COMMENT 'Chargeback fee',
    is_chargeback BOOLEAN DEFAULT FALSE,
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    -- Foreign key
    FOREIGN KEY (payment_id) REFERENCES payments(id) ON DELETE RESTRICT,
    
    -- Indexes
    INDEX idx_dispute_number (dispute_number),
    INDEX idx_payment_id (payment_id),
    INDEX idx_gateway_dispute_id (gateway_dispute_id),
    INDEX idx_status (status),
    INDEX idx_created_at (created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

---

#### 7. `payment_audit_log` Table
**Purpose**: Comprehensive audit trail for compliance

```sql
CREATE TABLE payment_audit_log (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    
    -- Entity reference
    entity_type VARCHAR(50) NOT NULL COMMENT 'payment, refund, payment_method',
    entity_id BIGINT UNSIGNED NOT NULL,
    
    -- Action details
    action VARCHAR(50) NOT NULL COMMENT 'create, update, delete, charge, refund',
    actor_id VARCHAR(100) NOT NULL COMMENT 'User ID, admin ID, or "system"',
    actor_type ENUM('user', 'admin', 'system', 'api') NOT NULL,
    
    -- Changes (before/after)
    changes JSON NULL COMMENT 'Field changes',
    
    -- Request metadata
    ip_address VARCHAR(45) NOT NULL,
    user_agent TEXT NULL,
    
    -- API tracking
    api_key_id VARCHAR(100) NULL,
    request_id VARCHAR(100) NULL,
    
    -- Timestamp (immutable)
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    -- Indexes
    INDEX idx_entity (entity_type, entity_id),
    INDEX idx_action (action),
    INDEX idx_actor_id (actor_id),
    INDEX idx_created_at (created_at),
    
    -- Composite index for entity audit trail
    INDEX idx_entity_audit (entity_type, entity_id, created_at DESC)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

---

#### 8. `outbox_events` Table
**Purpose**: Transactional outbox pattern for event publishing

```sql
CREATE TABLE outbox_events (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    
    -- Event identification
    aggregate_type VARCHAR(50) NOT NULL DEFAULT 'payment',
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
    
    -- Priority (critical events processed first)
    priority TINYINT UNSIGNED DEFAULT 5 COMMENT '1=highest, 10=lowest',
    
    -- Idempotency
    idempotency_key VARCHAR(100) NOT NULL UNIQUE,
    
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
# Payment status cache
payment:{payment_id}:status
TTL: 5 minutes
Value: String (status)

# User payment methods cache
user:{user_id}:payment_methods
TTL: 1 hour
Value: JSON array

# Idempotency key check
idempotency:{key}
TTL: 24 hours
Value: payment_id

# Payment processing lock
lock:payment:{payment_id}
TTL: 30 seconds
Value: node_id

# Webhook deduplication
webhook:{gateway}:{event_id}
TTL: 24 hours
Value: processed timestamp

# Rate limiting
ratelimit:payment:user:{user_id}
TTL: 1 hour
Value: Counter
```

---
## ER diagram
```mermaid
erDiagram
    payments ||--o{ payment_transactions : has
    payment_methods ||--o{ payments : used_in
    
    payments {
        bigint id PK
        string payment_id UK "PAY-YYYYMMDD-XXXXX"
        bigint user_id FK
        string order_id "reference to Order Service"
        enum payment_method "credit_card, debit_card, paypal, stripe, wallet"
        bigint payment_method_id FK
        decimal amount
        string currency
        enum status "pending, authorized, captured, failed, cancelled, refunded"
        string gateway "stripe, paypal"
        string gateway_payment_id
        string gateway_payment_intent
        json gateway_response
        string failure_reason
        text customer_notes
        timestamp authorized_at
        timestamp captured_at
        timestamp failed_at
        timestamp refunded_at
        timestamp created_at
        timestamp updated_at
    }
    
    payment_transactions {
        bigint id PK
        bigint payment_id FK
        string transaction_id UK
        enum transaction_type "authorize, capture, refund, void"
        decimal amount
        string currency
        enum status "success, failed, pending"
        json gateway_response
        string failure_reason
        timestamp processed_at
        timestamp created_at
    }
    
    payment_methods {
        bigint id PK
        bigint user_id FK
        enum method_type "credit_card, debit_card, paypal, wallet"
        string provider "stripe, paypal"
        string provider_customer_id
        string provider_payment_method_id
        json card_details
        boolean is_default
        timestamp expires_at
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }
```

---

## API Endpoints

### Base Path: `/api/v1/payments`

#### 1. Create Payment Intent

```http
POST /api/v1/payments/intent
Authorization: Bearer <token>
Content-Type: application/json

{
  "order_id": 50001,
  "amount": 1269.96,
  "currency": "USD",
  "payment_method": "credit_card"
}
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "payment_intent_id": "pi_abc123",
    "client_secret": "pi_abc123_secret_xyz",
    "amount": 1269.96,
    "currency": "USD",
    "status": "requires_payment_method"
  }
}
```

---

#### 2. Confirm Payment

```http
POST /api/v1/payments/{payment_intent_id}/confirm
Authorization: Bearer <token>
Content-Type: application/json

{
  "payment_method_id": "pm_card_visa_4242"
}
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "payment_id": 1001,
    "status": "succeeded",
    "amount": 1269.96,
    "transaction_id": "txn_abc123",
    "receipt_url": "https://api.ecommerz.com/receipts/txn_abc123"
  },
  "message": "Payment successful"
}
```

**Error Cases**:
- `402` - Payment failed
- `422` - Invalid payment method
- `422` - Insufficient funds

---

#### 3. Get Payment Methods

```http
GET /api/v1/payments/methods
Authorization: Bearer <token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": [
    {
      "id": "pm_1",
      "type": "credit_card",
      "brand": "Visa",
      "last4": "4242",
      "exp_month": 12,
      "exp_year": 2028,
      "is_default": true,
      "created_at": "2025-06-01T00:00:00Z"
    },
    {
      "id": "pm_2",
      "type": "credit_card",
      "brand": "Mastercard",
      "last4": "5555",
      "exp_month": 6,
      "exp_year": 2027,
      "is_default": false,
      "created_at": "2025-08-15T00:00:00Z"
    }
  ]
}
```

---

#### 4. Add Payment Method

```http
POST /api/v1/payments/methods
Authorization: Bearer <token>
Content-Type: application/json

{
  "payment_method_id": "pm_card_mastercard_5555",
  "is_default": false
}
```

**Response**: `201 Created`
```json
{
  "success": true,
  "data": {
    "id": "pm_2",
    "type": "credit_card",
    "brand": "Mastercard",
    "last4": "5555",
    "is_default": false
  }
}
```

---

#### 5. Delete Payment Method

```http
DELETE /api/v1/payments/methods/{payment_method_id}
Authorization: Bearer <token>
```

**Response**: `204 No Content`

---

#### 6. Set Default Payment Method

```http
PATCH /api/v1/payments/methods/{payment_method_id}/default
Authorization: Bearer <token>
```

**Response**: `200 OK`

---

#### 7. Process Refund

```http
POST /api/v1/payments/{payment_id}/refund
Authorization: Bearer <admin_token>
Content-Type: application/json

{
  "amount": 399.99,
  "reason": "Product defect"
}
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "refund_id": 1001,
    "payment_id": 1001,
    "amount": 399.99,
    "status": "succeeded",
    "transaction_id": "refund_abc123"
  }
}
```

---

#### 8. Get Payment History

```http
GET /api/v1/payments/history?page=1&limit=10
Authorization: Bearer <token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": [
    {
      "payment_id": 1001,
      "order_id": 50001,
      "amount": 1269.96,
      "status": "succeeded",
      "method": "credit_card",
      "last4": "4242",
      "created_at": "2026-01-10T10:31:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 25,
    "pages": 3
  }
}
```

---

#### 9. Webhook Handler (Internal)

```http
POST /api/v1/payments/webhooks/{gateway}
Content-Type: application/json
X-Stripe-Signature: <signature>

{
  "id": "evt_abc123",
  "type": "payment_intent.succeeded",
  "data": {
    "object": {
      "id": "pi_abc123",
      "amount": 126996,
      "status": "succeeded"
    }
  }
}
```

**Response**: `200 OK`

---

## System Flows

### 1. Payment Processing Flow

```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant Gateway
    participant PaymentSvc as Payment Service
    participant Stripe
    participant OrderSvc as Order Service
    participant Kafka
    participant NotifSvc as Notification Service

    User->>Frontend: Checkout with card
    Frontend->>Gateway: POST /api/v1/payments/intent
    Gateway->>PaymentSvc: Create payment intent
    
    PaymentSvc->>PaymentSvc: Generate idempotency key
    PaymentSvc->>Stripe: Create PaymentIntent
    Stripe-->>PaymentSvc: PaymentIntent created {client_secret}
    
    PaymentSvc->>PaymentSvc: BEGIN TRANSACTION
    PaymentSvc->>PaymentSvc: INSERT INTO payments (initiated)
    PaymentSvc->>PaymentSvc: INSERT INTO outbox_events
    PaymentSvc->>PaymentSvc: COMMIT TRANSACTION
    
    PaymentSvc-->>Gateway: {client_secret}
    Gateway-->>Frontend: Payment intent ready
    
    Frontend->>Stripe: Confirm payment with card
    Note over Stripe: 3D Secure if required
    Stripe->>Stripe: Process payment
    Stripe-->>Frontend: Payment succeeded
    
    Stripe->>PaymentSvc: Webhook: payment_intent.succeeded
    PaymentSvc->>PaymentSvc: Verify webhook signature
    
    PaymentSvc->>PaymentSvc: BEGIN TRANSACTION
    PaymentSvc->>PaymentSvc: UPDATE payments (succeeded)
    PaymentSvc->>PaymentSvc: INSERT INTO payment_events
    PaymentSvc->>PaymentSvc: INSERT INTO outbox_events (payment.completed)
    PaymentSvc->>PaymentSvc: COMMIT TRANSACTION
    
    PaymentSvc-->>Stripe: 200 OK
    
    Kafka-->>OrderSvc: payment.completed event
    OrderSvc->>OrderSvc: Update order status
    
    Kafka-->>NotifSvc: payment.completed event
    NotifSvc->>User: Email: Payment Receipt
```

---

### 2. Refund Processing Flow

```mermaid
sequenceDiagram
    actor Admin
    participant Dashboard
    participant Gateway
    participant PaymentSvc as Payment Service
    participant Stripe
    participant OrderSvc as Order Service
    participant Kafka
    participant NotifSvc as Notification Service

    Admin->>Dashboard: Approve refund request
    Dashboard->>Gateway: POST /api/v1/payments/{id}/refund
    Gateway->>PaymentSvc: Process refund
    
    PaymentSvc->>PaymentSvc: Validate refund eligibility
    PaymentSvc->>PaymentSvc: Check idempotency
    
    PaymentSvc->>Stripe: Create Refund
    Stripe->>Stripe: Process refund
    Stripe-->>PaymentSvc: Refund created
    
    PaymentSvc->>PaymentSvc: BEGIN TRANSACTION
    PaymentSvc->>PaymentSvc: INSERT INTO refunds (succeeded)
    PaymentSvc->>PaymentSvc: UPDATE payments (refunded)
    PaymentSvc->>PaymentSvc: INSERT INTO outbox_events (refund.completed)
    PaymentSvc->>PaymentSvc: COMMIT TRANSACTION
    
    PaymentSvc-->>Gateway: Refund successful
    Gateway-->>Dashboard: Success
    
    Kafka-->>OrderSvc: refund.completed event
    OrderSvc->>OrderSvc: Update order status to refunded
    
    Kafka-->>NotifSvc: refund.completed event
    NotifSvc->>NotifSvc: Send refund notification
```

---

### 3. 3D Secure Authentication Flow

```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant PaymentSvc as Payment Service
    participant Stripe
    participant Bank as User's Bank

    User->>Frontend: Submit payment
    Frontend->>PaymentSvc: Confirm payment
    PaymentSvc->>Stripe: Confirm PaymentIntent
    
    Stripe->>Stripe: Check if 3DS required
    Note over Stripe: EU card → SCA required
    
    Stripe-->>PaymentSvc: requires_action
    PaymentSvc->>PaymentSvc: UPDATE payment (requires_action)
    PaymentSvc-->>Frontend: {redirect_url}
    
    Frontend->>User: Redirect to bank authentication
    User->>Bank: Enter OTP/biometric
    Bank->>Bank: Verify identity
    Bank-->>Stripe: Authentication successful
    
    Stripe->>Stripe: Complete payment
    Stripe->>PaymentSvc: Webhook: payment.succeeded
    PaymentSvc->>PaymentSvc: UPDATE payment (succeeded)
    
    Frontend->>PaymentSvc: Poll payment status
    PaymentSvc-->>Frontend: Payment succeeded
    Frontend->>User: Show success
```

---

### 4. Webhook Processing Flow

```mermaid
sequenceDiagram
    participant Stripe
    participant Webhook as Webhook Handler
    participant PaymentSvc as Payment Service
    participant Redis
    participant MySQL

    Stripe->>Webhook: POST /webhooks/stripe
    Note over Webhook: X-Stripe-Signature header
    
    Webhook->>PaymentSvc: Process webhook
    PaymentSvc->>PaymentSvc: Verify signature
    
    PaymentSvc->>Redis: Check webhook:{event_id}
    alt Already processed
        Redis-->>PaymentSvc: Event exists
        PaymentSvc-->>Webhook: 200 OK (idempotent)
    else New event
        Redis-->>PaymentSvc: Not found
        
        PaymentSvc->>MySQL: BEGIN TRANSACTION
        PaymentSvc->>MySQL: INSERT INTO webhook_logs
        PaymentSvc->>MySQL: UPDATE payments based on event
        PaymentSvc->>MySQL: INSERT INTO payment_events
        PaymentSvc->>MySQL: INSERT INTO outbox_events
        PaymentSvc->>MySQL: COMMIT TRANSACTION
        
        PaymentSvc->>Redis: SET webhook:{event_id} (24h TTL)
        PaymentSvc-->>Webhook: 200 OK
    end
```

---

## Inter-Service Communication

### Services Called by Payment Service

1. **Order Service**
   - **Purpose**: Update order payment status
   - **Endpoint**: `PATCH /api/v1/orders/{id}/payment-status`
   - **Protocol**: REST (sync) or Event (async)

2. **User Service**
   - **Purpose**: Fetch user details for payment processing
   - **Endpoint**: `GET /api/v1/users/{id}`
   - **Protocol**: REST (sync)

3. **Fraud Detection Service** (if exists)
   - **Purpose**: Real-time fraud scoring
   - **Endpoint**: `POST /api/v1/fraud/score`
   - **Protocol**: REST (sync)

### Services That Call Payment Service

1. **Order Service**
   - Payment processing during order creation
   - Refund processing for cancelled orders

2. **Subscription Service** (future)
   - Recurring payments

3. **Admin Dashboard**
   - Refund management
   - Payment method management

### Event Publishing

Payment Service publishes these events to Kafka:

- `payment.initiated`
- `payment.processing`
- `payment.completed`
- `payment.failed`
- `payment.requires_action`
- `payment.refunded`
- `payment.disputed`
- `dispute.created`
- `dispute.won`
- `dispute.lost`

**Example Event**:
```json
{
  "event_type": "payment.completed",
  "event_id": "evt_abc123",
  "timestamp": "2026-01-10T10:31:00Z",
  "correlation_id": "req_xyz789",
  "data": {
    "payment_id": 1001,
    "payment_number": "PAY-2026-1001",
    "order_id": 50001,
    "user_id": 12345,
    "amount": 1269.96,
    "currency": "USD",
    "gateway": "stripe",
    "status": "succeeded",
    "gateway_transaction_id": "ch_abc123"
  }
}
```

---

## Payment Gateway Integration

### Stripe Integration (Go)

```go
package gateway

import (
    "github.com/stripe/stripe-go/v76"
    "github.com/stripe/stripe-go/v76/charge"
    "github.com/stripe/stripe-go/v76/customer"
    "github.com/stripe/stripe-go/v76/paymentintent"
)

type StripeGateway struct {
    apiKey string
}

func NewStripeGateway(apiKey string) *StripeGateway {
    stripe.Key = apiKey
    return &StripeGateway{apiKey: apiKey}
}

func (g *StripeGateway) CreatePaymentIntent(ctx context.Context, req *PaymentRequest) (*PaymentIntent, error) {
    params := &stripe.PaymentIntentParams{
        Amount:   stripe.Int64(int64(req.Amount * 100)), // Convert to cents
        Currency: stripe.String(string(req.Currency)),
        Customer: stripe.String(req.CustomerID),
    }
    
    // Add metadata
    params.AddMetadata("order_id", req.OrderID)
    params.AddMetadata("user_id", req.UserID)
    
    // Set idempotency key
    params.IdempotencyKey = stripe.String(req.IdempotencyKey)
    
    // Enable automatic payment methods
    params.AutomaticPaymentMethods = &stripe.PaymentIntentAutomaticPaymentMethodsParams{
        Enabled: stripe.Bool(true),
    }
    
    pi, err := paymentintent.New(params)
    if err != nil {
        return nil, err
    }
    
    return &PaymentIntent{
        ID:           pi.ID,
        ClientSecret: pi.ClientSecret,
        Amount:       float64(pi.Amount) / 100,
        Currency:     string(pi.Currency),
        Status:       string(pi.Status),
    }, nil
}

func (g *StripeGateway) CreateRefund(ctx context.Context, paymentID string, amount float64) (*Refund, error) {
    params := &stripe.RefundParams{
        Charge: stripe.String(paymentID),
        Amount: stripe.Int64(int64(amount * 100)),
    }
    
    refund, err := refund.New(params)
    if err != nil {
        return nil, err
    }
    
    return &Refund{
        ID:     refund.ID,
        Amount: float64(refund.Amount) / 100,
        Status: string(refund.Status),
    }, nil
}

func (g *StripeGateway) VerifyWebhook(payload []byte, signature string, secret string) (*stripe.Event, error) {
    event, err := webhook.ConstructEvent(payload, signature, secret)
    if err != nil {
        return nil, fmt.Errorf("webhook signature verification failed: %w", err)
    }
    return &event, nil
}
```

---

## Error Handling

### Error Response Format

```json
{
  "success": false,
  "error": {
    "code": "PAYMENT_FAILED",
    "message": "Your card was declined",
    "details": {
      "decline_code": "insufficient_funds",
      "gateway": "stripe"
    }
  },
  "timestamp": "2026-01-10T10:30:00Z",
  "request_id": "req_abc123"
}
```

### Common Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `PAYMENT_FAILED` | 402 | Payment processing failed |
| `CARD_DECLINED` | 402 | Card declined by issuer |
| `INSUFFICIENT_FUNDS` | 402 | Insufficient funds |
| `INVALID_CARD` | 422 | Invalid card details |
| `EXPIRED_CARD` | 422 | Card expired |
| `PAYMENT_METHOD_NOT_FOUND` | 404 | Payment method doesn't exist |
| `REFUND_NOT_ALLOWED` | 422 | Refund not permitted |
| `DUPLICATE_PAYMENT` | 409 | Idempotency conflict |
| `GATEWAY_ERROR` | 502 | Payment gateway error |
| `3DS_REQUIRED` | 428 | 3D Secure authentication required |

---

## Performance Considerations

### Caching Strategy

1. **Payment Methods**: Redis cache (1 hour TTL)
2. **Payment Status**: Redis cache (5 min TTL)
3. **Idempotency Keys**: Redis (24 hours TTL)
4. **Webhook Deduplication**: Redis (24 hours TTL)

### Optimization Techniques

1. **Connection Pooling**
   - MySQL connection pool: 50-100 connections
   - HTTP client pool for gateway calls

2. **Async Operations**
   - Event publishing via outbox (async)
   - Webhook processing (async)
   - Receipt generation (async)

3. **Rate Limiting**
   - User payment attempts: 5/minute
   - Admin refund operations: 20/minute
   - Webhook processing: 1000/minute

### Monitoring Metrics

- **Payment success rate**: % successful payments
- **Payment processing time**: P95 < 2s, P99 < 5s
- **Gateway response time**: P95 < 1s
- **Webhook processing time**: P95 < 500ms
- **Refund success rate**: % successful refunds
- **Fraud detection rate**: % payments flagged

---

## Security Considerations

### PCI DSS Compliance

**Level 1 Requirements**:
- Annual audit by Qualified Security Assessor (QSA)
- Quarterly network scans by Approved Scanning Vendor (ASV)
- Maintain secure network and systems
- Protect cardholder data
- Maintain vulnerability management program
- Implement strong access control measures
- Regularly monitor and test networks
- Maintain information security policy

### Data Security

**Encryption**:
- AES-256 encryption at rest for sensitive data
- TLS 1.3 for all data in transit
- Key rotation every 90 days
- Hardware Security Module (HSM) for key storage

**Tokenization**:
- Never store full card numbers
- Use gateway tokens exclusively
- Mask card numbers in logs (****1234)
- Hash card fingerprints

### Access Control

- Multi-factor authentication (MFA) required
- Role-based access control (RBAC)
- Principle of least privilege
- API key rotation every 90 days

### Audit Logging

All payment operations logged:
- Payment creation/updates
- Refund operations
- Payment method changes
- Admin actions
- API access

---

## PCI DSS Compliance

### Compliance Requirements

**12 PCI DSS Requirements**:

1. **Install and maintain firewall**: Network segmentation
2. **No default passwords**: Strong password policy
3. **Protect cardholder data**: Encryption + tokenization
4. **Encrypt transmission**: TLS 1.3 only
5. **Use antivirus**: Regular malware scans
6. **Develop secure systems**: SDLC security
7. **Restrict access**: Need-to-know basis
8. **Unique IDs**: Audit trails
9. **Restrict physical access**: Data center security
10. **Track access**: Comprehensive logging
11. **Test security**: Penetration testing
12. **Maintain policy**: Security policy document

### Compliance Checklist

✅ No card numbers stored  
✅ No CVV/CVC stored  
✅ PAN tokenized via gateway  
✅ TLS 1.3 for all connections  
✅ AES-256 encryption at rest  
✅ Comprehensive audit logging  
✅ MFA for admin access  
✅ Regular security scans  
✅ Annual PCI audit  
✅ Incident response plan  

---

## Deployment

### Environment Variables

```bash
# Database
MYSQL_HOST=mysql:3306
MYSQL_DATABASE=payment_db
MYSQL_USER=payment_user
MYSQL_PASSWORD=secret
MYSQL_MAX_CONNECTIONS=100

# Redis
REDIS_HOST=redis-cluster:6379
REDIS_PASSWORD=secret
REDIS_DB=2

# Kafka
KAFKA_BROKERS=kafka-1:9092,kafka-2:9092
KAFKA_TOPIC_PREFIX=ecommerce
KAFKA_GROUP_ID=payment-service

# Stripe
STRIPE_API_KEY=sk_live_xxxxx
STRIPE_WEBHOOK_SECRET=whsec_xxxxx
STRIPE_CONNECT_CLIENT_ID=ca_xxxxx

# PayPal
PAYPAL_CLIENT_ID=xxxxx
PAYPAL_CLIENT_SECRET=xxxxx
PAYPAL_MODE=live

# Security
ENCRYPTION_KEY=base64_encoded_key
JWT_SECRET=secret
API_KEY_SALT=salt

# Config
PORT=9003
LOG_LEVEL=info
ENVIRONMENT=production
PCI_COMPLIANCE_MODE=true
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
    "stripe": "ok",
    "paypal": "ok"
  },
  "pci_compliance": "active",
  "uptime": 86400
}
```

---

## Future Enhancements

1. **Additional Gateways**: Add more payment providers
2. **Buy Now Pay Later**: Klarna, Affirm integration
3. **Cryptocurrency**: Bitcoin, USDC support
4. **Installment Plans**: Split payments
5. **Subscription Billing**: Recurring payments
6. **Dynamic Routing**: Smart gateway selection
7. **Currency Conversion**: Multi-currency support
8. **Payment Links**: One-time payment links
9. **Fraud ML Model**: Advanced fraud detection
10. **Real-time Analytics**: Payment dashboards

---

**Summary**:

Database: MySQL 8.0+  
Tables: 8 core tables + outbox  
Security: PCI DSS Level 1  
Encryption: AES-256 at rest, TLS 1.3 in transit  
Gateways: Stripe, PayPal, Square  
Availability: 99.99%  
Query Performance: <100ms  

**Best Practices Implemented**:
✅ PCI DSS compliance  
✅ Tokenization (no card storage)  
✅ Comprehensive audit logging  
✅ Idempotency for safe retries  
✅ Webhook verification  
✅ Fraud detection tracking  
✅ Dispute management  
✅ Multi-gateway support  
✅ Encryption at rest and in transit  
✅ Event-driven architecture
