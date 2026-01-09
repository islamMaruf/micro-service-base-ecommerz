# Payment Service - Database Design

## Overview
**Service**: Payment Service  
**Technology**: Go 1.21+  
**Database**: MySQL 8.0+  
**Cache**: Redis  
**Purpose**: Payment processing, gateway integration, PCI DSS compliance  
**Port**: 9003  
**Security Level**: PCI DSS Level 1

---

## Critical Security Requirements

### PCI DSS Compliance
- **NO CREDIT CARD NUMBERS STORED** - Only tokens from payment gateways
- **NO CVV/CVC STORED** - Never store security codes
- **Encryption at Rest**: All sensitive data encrypted (AES-256)
- **Encryption in Transit**: TLS 1.3 only
- **Audit Logging**: All payment operations logged
- **Access Control**: Strict RBAC for payment data
- **Data Masking**: Card numbers masked in logs (****1234)
- **Tokenization**: Use Stripe/PayPal tokens exclusively

---

## Database Schema

### 1. `payments` Table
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
Example: `PAY-20240115-143022-K9L3`

---

### 2. `refunds` Table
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

### 3. `payment_methods` Table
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

### 4. `payment_events` Table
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
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci
PARTITION BY RANGE (YEAR(created_at)) (
    PARTITION p2024 VALUES LESS THAN (2025),
    PARTITION p2025 VALUES LESS THAN (2026),
    PARTITION p2026 VALUES LESS THAN (2027),
    PARTITION pmax VALUES LESS THAN MAXVALUE
);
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

### 5. `webhook_logs` Table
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

### 6. `disputes` Table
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

### 7. `payment_audit_log` Table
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
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci
PARTITION BY RANGE (YEAR(created_at)) (
    PARTITION p2024 VALUES LESS THAN (2025),
    PARTITION p2025 VALUES LESS THAN (2026),
    PARTITION p2026 VALUES LESS THAN (2027),
    PARTITION pmax VALUES LESS THAN MAXVALUE
);
```

---

### 8. `outbox_events` Table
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

## Redis Cache Schema

### Cache Keys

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

## Payment Gateway Integration Examples

### Stripe Integration (Go)

```go
package payment

import (
    "github.com/stripe/stripe-go/v76"
    "github.com/stripe/stripe-go/v76/charge"
    "github.com/stripe/stripe-go/v76/customer"
)

type StripePaymentProcessor struct {
    apiKey string
}

func (p *StripePaymentProcessor) ChargePayment(ctx context.Context, paymentReq *PaymentRequest) (*Payment, error) {
    stripe.Key = p.apiKey
    
    // Create or retrieve customer
    customerParams := &stripe.CustomerParams{
        Email: stripe.String(paymentReq.Email),
    }
    cust, err := customer.New(customerParams)
    if err != nil {
        return nil, err
    }
    
    // Create charge
    chargeParams := &stripe.ChargeParams{
        Amount:      stripe.Int64(int64(paymentReq.Amount * 100)), // Convert to cents
        Currency:    stripe.String(string(paymentReq.Currency)),
        Customer:    stripe.String(cust.ID),
        Source:      &stripe.SourceParams{Token: stripe.String(paymentReq.Token)},
        Description: stripe.String(paymentReq.Description),
    }
    
    // Add metadata
    chargeParams.AddMetadata("order_id", paymentReq.OrderID)
    chargeParams.AddMetadata("user_id", paymentReq.UserID)
    
    // Set idempotency key
    chargeParams.IdempotencyKey = stripe.String(paymentReq.IdempotencyKey)
    
    ch, err := charge.New(chargeParams)
    if err != nil {
        return nil, err
    }
    
    // Save to database
    payment := &Payment{
        Gateway:              "stripe",
        GatewayTransactionID: ch.ID,
        GatewayCustomerID:    cust.ID,
        Amount:               paymentReq.Amount,
        Status:               "succeeded",
        CardLast4:            ch.Source.Card.Last4,
        CardBrand:            string(ch.Source.Card.Brand),
    }
    
    return p.repo.SavePayment(ctx, payment)
}
```

---

## Security Best Practices

### Encryption at Rest

```go
package security

import (
    "crypto/aes"
    "crypto/cipher"
    "crypto/rand"
    "encoding/base64"
)

// Encrypt sensitive data before storing
func EncryptSensitiveData(plaintext string, key []byte) (string, error) {
    block, err := aes.NewCipher(key)
    if err != nil {
        return "", err
    }
    
    gcm, err := cipher.NewGCM(block)
    if err != nil {
        return "", err
    }
    
    nonce := make([]byte, gcm.NonceSize())
    rand.Read(nonce)
    
    ciphertext := gcm.Seal(nonce, nonce, []byte(plaintext), nil)
    return base64.StdEncoding.EncodeToString(ciphertext), nil
}

// Never log full card numbers
func MaskCardNumber(cardNumber string) string {
    if len(cardNumber) < 4 {
        return "****"
    }
    return "****" + cardNumber[len(cardNumber)-4:]
}
```

---

## Monitoring & Alerts

### Key Metrics

```sql
-- Payment success rate
SELECT 
    COUNT(CASE WHEN status = 'succeeded' THEN 1 END) * 100.0 / COUNT(*) AS success_rate
FROM payments 
WHERE created_at > DATE_SUB(NOW(), INTERVAL 24 HOUR);

-- Failed payments by reason
SELECT decline_code, COUNT(*) as count 
FROM payments 
WHERE status = 'failed' 
AND created_at > DATE_SUB(NOW(), INTERVAL 7 DAY)
GROUP BY decline_code 
ORDER BY count DESC;

-- Gateway performance comparison
SELECT 
    gateway,
    AVG(TIMESTAMPDIFF(SECOND, created_at, captured_at)) as avg_process_time,
    COUNT(*) as total_payments,
    SUM(CASE WHEN status = 'succeeded' THEN 1 ELSE 0 END) as successful
FROM payments 
WHERE created_at > DATE_SUB(NOW(), INTERVAL 30 DAY)
GROUP BY gateway;

-- Fraud flagged transactions
SELECT COUNT(*), AVG(fraud_score) 
FROM payments 
WHERE is_flagged = TRUE 
AND created_at > DATE_SUB(NOW(), INTERVAL 7 DAY);
```

---

## Summary

**Database**: MySQL 8.0+  
**Total Tables**: 8  
**Security Level**: PCI DSS Level 1  
**Encryption**: AES-256 at rest, TLS 1.3 in transit  
**Compliance**: PCI DSS, PSD2, SCA  
**Query Performance**: <100ms  
**Availability**: 99.99%  

**Best Practices Implemented**:
✅ PCI DSS compliance (no card numbers stored)  
✅ Tokenization with payment gateways  
✅ Comprehensive audit logging  
✅ Idempotency for safe retries  
✅ Webhook verification  
✅ Fraud detection tracking  
✅ Dispute management  
✅ Multi-gateway support  
✅ Encryption at rest and in transit  
✅ Comprehensive event logging
