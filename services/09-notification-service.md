# Notification Service - Complete Documentation

## Table of Contents
1. [Service Overview](#service-overview)
2. [Database Design](#database-design)
3. [API Endpoints](#api-endpoints)
4. [System Flows](#system-flows)
5. [Inter-Service Communication](#inter-service-communication)
6. [Error Handling](#error-handling)
7. [Performance Considerations](#performance-considerations)

---

## Service Overview

**Service Name**: Notification Service  
**Technology**: Go 1.21+  
**Primary Database**: PostgreSQL 15+  
**Cache**: Redis  
**Message Queue**: Redis (priority queues)  
**Purpose**: Multi-channel notifications (email, SMS, push), delivery tracking, templates  
**Port**: 9006  
**Repository**: `notification-service/`

### Key Features
- ✅ Multi-channel support (email, SMS, push, in-app, webhook)
- ✅ Template-based notifications with variables
- ✅ User preference management
- ✅ Priority-based queuing (1-10 scale)
- ✅ Retry logic with exponential backoff
- ✅ Delivery tracking and status updates
- ✅ Webhook event handling (SendGrid, Twilio, FCM)
- ✅ Rate limiting per channel
- ✅ Scheduled notifications
- ✅ Batch/campaign notifications
- ✅ Engagement tracking (opens, clicks)
- ✅ High-concurrency processing with Go routines

### Architecture Strategy

#### Why Go?

1. **High Concurrency**:
   - Goroutines for processing 1000+ notifications/sec
   - Efficient memory usage
   - Built-in concurrency primitives (channels)

2. **Performance**:
   - Fast compilation and execution
   - Low latency for real-time notifications
   - Efficient JSON handling

3. **Reliability**:
   - Strong typing for safety
   - Excellent error handling
   - Production-ready standard library

#### Multi-Channel Architecture

1. **Email**: SendGrid, AWS SES, SMTP
2. **SMS**: Twilio, AWS SNS, Nexmo
3. **Push**: Firebase Cloud Messaging (FCM), APNs
4. **In-App**: WebSocket connections
5. **Webhook**: HTTP POST to external services

---

## Database Design

### PostgreSQL Schema

#### 1. `notifications` Table
**Purpose**: All notification records across channels

```sql
CREATE TABLE notifications (
    id BIGSERIAL PRIMARY KEY,
    notification_uuid UUID NOT NULL UNIQUE DEFAULT gen_random_uuid(),
    
    -- Recipient
    user_id BIGINT NOT NULL,
    recipient_email VARCHAR(255) NULL,
    recipient_phone VARCHAR(20) NULL,
    recipient_device_token TEXT NULL COMMENT 'For push notifications',
    
    -- Channel & type
    channel VARCHAR(20) NOT NULL CHECK (channel IN ('email', 'sms', 'push', 'in_app', 'webhook')),
    notification_type VARCHAR(50) NOT NULL COMMENT 'order_confirmation, shipping_update, etc',
    priority SMALLINT DEFAULT 5 CHECK (priority BETWEEN 1 AND 10) COMMENT '1=highest, 10=lowest',
    
    -- Template
    template_id INT NULL REFERENCES notification_templates(id),
    template_name VARCHAR(100) NULL,
    
    -- Content
    subject VARCHAR(255) NULL,
    body TEXT NOT NULL,
    html_body TEXT NULL,
    variables JSONB NULL COMMENT 'Template variables',
    
    -- Status tracking
    status VARCHAR(20) NOT NULL DEFAULT 'pending' 
        CHECK (status IN ('pending', 'queued', 'sending', 'sent', 'delivered', 'failed', 'bounced', 'cancelled')),
    
    -- Delivery tracking
    queued_at TIMESTAMP NULL,
    sent_at TIMESTAMP NULL,
    delivered_at TIMESTAMP NULL,
    failed_at TIMESTAMP NULL,
    
    -- External provider tracking
    provider VARCHAR(50) NULL COMMENT 'sendgrid, twilio, fcm',
    provider_message_id VARCHAR(255) NULL,
    provider_status VARCHAR(50) NULL,
    provider_response JSONB NULL,
    
    -- Error handling
    error_code VARCHAR(50) NULL,
    error_message TEXT NULL,
    retry_count SMALLINT DEFAULT 0,
    max_retries SMALLINT DEFAULT 3,
    next_retry_at TIMESTAMP NULL,
    
    -- Engagement tracking (email/push)
    opened_at TIMESTAMP NULL,
    clicked_at TIMESTAMP NULL,
    click_count INT DEFAULT 0,
    unsubscribed_at TIMESTAMP NULL,
    
    -- Related entity
    related_entity_type VARCHAR(50) NULL COMMENT 'order, payment, shipment',
    related_entity_id VARCHAR(100) NULL,
    
    -- Metadata
    metadata JSONB NULL COMMENT 'Additional data',
    tags TEXT[] NULL COMMENT 'Categorization tags',
    
    -- Scheduled delivery
    scheduled_for TIMESTAMP NULL,
    is_scheduled BOOLEAN DEFAULT FALSE,
    
    -- Rate limiting
    rate_limit_key VARCHAR(255) NULL COMMENT 'For grouping rate limits',
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMP NULL COMMENT 'Auto-delete old notifications'
);

-- Indexes
CREATE INDEX idx_notifications_user_id ON notifications(user_id, created_at DESC);
CREATE INDEX idx_notifications_status ON notifications(status);
CREATE INDEX idx_notifications_channel ON notifications(channel, status);
CREATE INDEX idx_notifications_type ON notifications(notification_type);
CREATE INDEX idx_notifications_priority ON notifications(priority, status, queued_at);
CREATE INDEX idx_notifications_scheduled ON notifications(is_scheduled, scheduled_for) WHERE is_scheduled = TRUE;
CREATE INDEX idx_notifications_retry ON notifications(status, next_retry_at) WHERE status = 'failed' AND next_retry_at IS NOT NULL;
CREATE INDEX idx_notifications_provider_msg_id ON notifications(provider_message_id);
CREATE INDEX idx_notifications_related_entity ON notifications(related_entity_type, related_entity_id);
CREATE INDEX idx_notifications_expires_at ON notifications(expires_at) WHERE expires_at IS NOT NULL;

-- GIN index for JSONB columns
CREATE INDEX idx_notifications_variables_gin ON notifications USING GIN (variables);
CREATE INDEX idx_notifications_metadata_gin ON notifications USING GIN (metadata);
CREATE INDEX idx_notifications_tags_gin ON notifications USING GIN (tags);

-- Composite index for common queries
CREATE INDEX idx_notifications_user_status_channel ON notifications(user_id, status, channel, created_at DESC);

-- Partition by month for scalability
CREATE TABLE notifications_2026_01 PARTITION OF notifications
    FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');
CREATE TABLE notifications_2026_02 PARTITION OF notifications
    FOR VALUES FROM ('2026-02-01') TO ('2026-03-01');
-- ... continue for each month

-- Trigger for updated_at
CREATE TRIGGER update_notifications_updated_at
    BEFORE UPDATE ON notifications
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();
```

**Status Flow**:
- `pending` → `queued` → `sending` → `sent` → `delivered`
- `pending` → `queued` → `sending` → `failed` (with retry)
- `pending` → `cancelled`

---

#### 2. `notification_templates` Table
**Purpose**: Reusable notification templates

```sql
CREATE TABLE notification_templates (
    id SERIAL PRIMARY KEY,
    
    -- Template identification
    name VARCHAR(100) NOT NULL UNIQUE,
    display_name VARCHAR(200) NOT NULL,
    description TEXT NULL,
    
    -- Channel & type
    channel VARCHAR(20) NOT NULL CHECK (channel IN ('email', 'sms', 'push', 'in_app')),
    notification_type VARCHAR(50) NOT NULL,
    
    -- Template content
    subject VARCHAR(255) NULL COMMENT 'For email',
    body_template TEXT NOT NULL COMMENT 'Template with {{variable}} placeholders',
    html_template TEXT NULL COMMENT 'HTML email template',
    
    -- Variables definition
    variables JSONB NULL COMMENT 'List of available variables with types',
    
    -- Example data (for preview)
    example_data JSONB NULL,
    
    -- Template metadata
    language VARCHAR(5) DEFAULT 'en' COMMENT 'ISO 639-1',
    category VARCHAR(50) NULL COMMENT 'transactional, marketing, alerts',
    
    -- Provider-specific
    provider_template_id VARCHAR(255) NULL COMMENT 'SendGrid/Twilio template ID',
    
    -- Status
    is_active BOOLEAN DEFAULT TRUE,
    version INT DEFAULT 1,
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by VARCHAR(100) NULL,
    updated_by VARCHAR(100) NULL
);

-- Indexes
CREATE INDEX idx_templates_name ON notification_templates(name);
CREATE INDEX idx_templates_channel ON notification_templates(channel, notification_type);
CREATE INDEX idx_templates_active ON notification_templates(is_active);
CREATE INDEX idx_templates_category ON notification_templates(category);

-- Trigger
CREATE TRIGGER update_templates_updated_at
    BEFORE UPDATE ON notification_templates
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();
```

**Example Templates**:
- `order_confirmation_email`
- `order_shipped_email`
- `order_delivered_sms`
- `payment_success_push`
- `password_reset_email`
- `low_stock_alert_email`

**Template Example**:
```text
Subject: Your order {{order_number}} has been shipped!

Hi {{customer_name}},

Great news! Your order {{order_number}} has been shipped and is on its way.

Tracking Number: {{tracking_number}}
Carrier: {{carrier}}
Estimated Delivery: {{estimated_delivery_date}}

Track your order: {{tracking_url}}

Thanks for shopping with us!
```

---

#### 3. `notification_preferences` Table
**Purpose**: User notification preferences and opt-outs

```sql
CREATE TABLE notification_preferences (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT NOT NULL UNIQUE,
    
    -- Channel preferences
    email_enabled BOOLEAN DEFAULT TRUE,
    sms_enabled BOOLEAN DEFAULT TRUE,
    push_enabled BOOLEAN DEFAULT TRUE,
    in_app_enabled BOOLEAN DEFAULT TRUE,
    
    -- Notification type preferences (JSONB for flexibility)
    preferences JSONB DEFAULT '{
        "order_updates": {"email": true, "sms": true, "push": true},
        "marketing": {"email": false, "sms": false, "push": false},
        "account_alerts": {"email": true, "sms": true, "push": true},
        "product_recommendations": {"email": false, "push": false},
        "price_drops": {"email": true, "push": true},
        "review_reminders": {"email": true}
    }'::jsonb,
    
    -- Quiet hours
    quiet_hours_enabled BOOLEAN DEFAULT FALSE,
    quiet_hours_start TIME NULL,
    quiet_hours_end TIME NULL,
    quiet_hours_timezone VARCHAR(50) DEFAULT 'UTC',
    
    -- Frequency limits
    max_emails_per_day INT DEFAULT 10,
    max_sms_per_day INT DEFAULT 3,
    max_push_per_day INT DEFAULT 20,
    
    -- Language preference
    language VARCHAR(5) DEFAULT 'en',
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Indexes
CREATE INDEX idx_preferences_user_id ON notification_preferences(user_id);
CREATE INDEX idx_preferences_email_enabled ON notification_preferences(email_enabled);

-- GIN index for preferences JSONB
CREATE INDEX idx_preferences_jsonb ON notification_preferences USING GIN (preferences);

-- Trigger
CREATE TRIGGER update_preferences_updated_at
    BEFORE UPDATE ON notification_preferences
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();
```

---

#### 4. `notification_batches` Table
**Purpose**: Batch/campaign notifications (bulk sends)

```sql
CREATE TABLE notification_batches (
    id BIGSERIAL PRIMARY KEY,
    batch_uuid UUID NOT NULL UNIQUE DEFAULT gen_random_uuid(),
    
    -- Batch details
    name VARCHAR(200) NOT NULL,
    description TEXT NULL,
    
    -- Type
    batch_type VARCHAR(50) NOT NULL COMMENT 'campaign, scheduled, triggered',
    channel VARCHAR(20) NOT NULL,
    notification_type VARCHAR(50) NOT NULL,
    
    -- Template
    template_id INT NULL REFERENCES notification_templates(id),
    
    -- Target audience
    target_filter JSONB NULL COMMENT 'Audience filter criteria',
    total_recipients INT DEFAULT 0,
    
    -- Status
    status VARCHAR(20) NOT NULL DEFAULT 'draft' 
        CHECK (status IN ('draft', 'scheduled', 'processing', 'completed', 'failed', 'cancelled')),
    
    -- Progress tracking
    sent_count INT DEFAULT 0,
    delivered_count INT DEFAULT 0,
    failed_count INT DEFAULT 0,
    bounced_count INT DEFAULT 0,
    opened_count INT DEFAULT 0,
    clicked_count INT DEFAULT 0,
    
    -- Scheduling
    scheduled_for TIMESTAMP NULL,
    started_at TIMESTAMP NULL,
    completed_at TIMESTAMP NULL,
    
    -- Error tracking
    error_message TEXT NULL,
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by VARCHAR(100) NULL
);

-- Indexes
CREATE INDEX idx_batches_status ON notification_batches(status);
CREATE INDEX idx_batches_scheduled ON notification_batches(scheduled_for) WHERE status = 'scheduled';
CREATE INDEX idx_batches_type ON notification_batches(batch_type, channel);

-- Trigger
CREATE TRIGGER update_batches_updated_at
    BEFORE UPDATE ON notification_batches
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();
```

---

#### 5. `notification_webhooks` Table
**Purpose**: Webhook events from providers (SendGrid, Twilio, FCM)

```sql
CREATE TABLE notification_webhooks (
    id BIGSERIAL PRIMARY KEY,
    webhook_uuid UUID NOT NULL UNIQUE DEFAULT gen_random_uuid(),
    
    -- Provider
    provider VARCHAR(50) NOT NULL COMMENT 'sendgrid, twilio, fcm',
    event_type VARCHAR(50) NOT NULL COMMENT 'delivered, bounced, opened, clicked',
    
    -- Notification reference
    notification_id BIGINT NULL REFERENCES notifications(id),
    provider_message_id VARCHAR(255) NULL,
    
    -- Event data
    event_data JSONB NOT NULL COMMENT 'Full webhook payload',
    
    -- Request metadata
    request_headers JSONB NULL,
    ip_address INET NULL,
    user_agent TEXT NULL,
    
    -- Verification
    signature VARCHAR(512) NULL,
    signature_verified BOOLEAN DEFAULT FALSE,
    
    -- Processing
    processed BOOLEAN DEFAULT FALSE,
    processed_at TIMESTAMP NULL,
    processing_error TEXT NULL,
    
    -- Timestamp
    received_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Indexes
CREATE INDEX idx_webhooks_notification_id ON notification_webhooks(notification_id);
CREATE INDEX idx_webhooks_provider_msg_id ON notification_webhooks(provider_message_id);
CREATE INDEX idx_webhooks_provider_event ON notification_webhooks(provider, event_type);
CREATE INDEX idx_webhooks_processed ON notification_webhooks(processed, received_at);

-- GIN index for event_data
CREATE INDEX idx_webhooks_event_data_gin ON notification_webhooks USING GIN (event_data);

-- Partition by month (similar to notifications table)
```

---

#### 6. `notification_audit_log` Table
**Purpose**: Audit trail for compliance

```sql
CREATE TABLE notification_audit_log (
    id BIGSERIAL PRIMARY KEY,
    
    -- Notification reference
    notification_id BIGINT NULL REFERENCES notifications(id),
    
    -- Action
    action VARCHAR(50) NOT NULL COMMENT 'created, sent, failed, retried, cancelled',
    actor VARCHAR(100) NULL COMMENT 'system, user_id, admin_id',
    
    -- Details
    details JSONB NULL,
    
    -- Timestamp
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Indexes
CREATE INDEX idx_audit_notification_id ON notification_audit_log(notification_id, created_at DESC);
CREATE INDEX idx_audit_action ON notification_audit_log(action, created_at DESC);

-- Partition by quarter
```

---

### Redis Queues & Cache

#### Queue Management

```redis
# Notification queues by priority
queue:notifications:priority:1     # Highest priority (critical)
queue:notifications:priority:5     # Normal priority
queue:notifications:priority:10    # Low priority (marketing)

# Example: Add to priority queue
LPUSH queue:notifications:priority:1 "notification_uuid_123"

# Scheduled notifications (sorted set by timestamp)
scheduled:notifications
ZADD scheduled:notifications 1736507400 "notification_uuid_123"

# Query scheduled notifications due for processing
ZRANGEBYSCORE scheduled:notifications 0 [NOW] WITHSCORES
```

#### Rate Limiting

```redis
# Rate limiting keys
ratelimit:user:{user_id}:email:daily
ratelimit:user:{user_id}:sms:hourly
ratelimit:user:{user_id}:push:minutely

# Example: Check daily email limit
INCR ratelimit:user:12345:email:daily
EXPIRE ratelimit:user:12345:email:daily 86400

# Check if limit exceeded
GET ratelimit:user:12345:email:daily  # Returns count
```

#### Cache Keys

```redis
# Notification status cache
notification:{uuid}:status
TTL: 1 hour

# User preferences cache
user:{user_id}:notification_preferences
TTL: 24 hours

# Template cache
template:{template_id}
TTL: 6 hours

# Delivery tracking
notification:{uuid}:delivery_attempts
TTL: 24 hours
```

---

## Er diagram
```mermaid
erDiagram
    notifications ||--o| notification_preferences : configured_by
    notifications {
        bigint id PK
        bigint user_id FK
        string notification_type
        string title
        text message
        json data
        enum channel "in_app, email, sms, push"
        enum status "pending, sent, delivered, failed, read"
        string external_id
        text error_message
        timestamp read_at
        timestamp sent_at
        timestamp delivered_at
        timestamp created_at
    }
    
    notification_preferences {
        bigint id PK
        bigint user_id FK
        string notification_type
        boolean email_enabled
        boolean sms_enabled
        boolean push_enabled
        boolean in_app_enabled
        time quiet_hours_start
        time quiet_hours_end
        integer max_frequency_per_day
        timestamp created_at
        timestamp updated_at
    }
    
    notification_templates {
        bigint id PK
        string template_key UK
        string name
        text subject
        text body_text
        text body_html
        json variables
        string channel
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }
```

---

## API Endpoints

### Base Path: `/api/v1/notifications`

#### 1. Send Notification

```http
POST /api/v1/notifications/send
Authorization: Bearer <token>
Content-Type: application/json

{
  "user_id": 12345,
  "channel": "email",
  "notification_type": "order_confirmation",
  "template_name": "order_confirmation_email",
  "variables": {
    "customer_name": "John Doe",
    "order_number": "ORD-12345",
    "order_total": "$299.99",
    "order_items": [
      {
        "name": "Product A",
        "quantity": 2,
        "price": "$149.99"
      }
    ]
  },
  "priority": 1,
  "related_entity": {
    "type": "order",
    "id": "ORD-12345"
  }
}
```

**Response**: `201 Created`
```json
{
  "success": true,
  "data": {
    "notification_id": "notif_abc123",
    "notification_uuid": "550e8400-e29b-41d4-a716-446655440000",
    "status": "queued",
    "queued_at": "2026-01-10T10:30:00Z",
    "estimated_delivery": "2026-01-10T10:30:30Z"
  }
}
```

**Error Cases**:
- `404` - Template not found
- `422` - User preferences disabled for channel
- `429` - Rate limit exceeded

---

#### 2. Send Batch Notification

```http
POST /api/v1/notifications/batch
Authorization: Bearer <admin_token>
Content-Type: application/json

{
  "name": "Summer Sale Campaign",
  "batch_type": "campaign",
  "channel": "email",
  "notification_type": "marketing",
  "template_name": "summer_sale_email",
  "target_filter": {
    "user_segment": "active_users",
    "min_orders": 2,
    "last_order_days": 30
  },
  "scheduled_for": "2026-01-15T09:00:00Z"
}
```

**Response**: `201 Created`
```json
{
  "success": true,
  "data": {
    "batch_id": "batch_xyz789",
    "batch_uuid": "650e8400-e29b-41d4-a716-446655440001",
    "status": "scheduled",
    "total_recipients": 15234,
    "scheduled_for": "2026-01-15T09:00:00Z"
  }
}
```

---

#### 3. Get Notification Status

```http
GET /api/v1/notifications/{notification_id}
Authorization: Bearer <token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "notification_id": "notif_abc123",
    "notification_uuid": "550e8400-e29b-41d4-a716-446655440000",
    "user_id": 12345,
    "channel": "email",
    "notification_type": "order_confirmation",
    "status": "delivered",
    "subject": "Your order ORD-12345 has been confirmed",
    "recipient_email": "john@example.com",
    "sent_at": "2026-01-10T10:30:15Z",
    "delivered_at": "2026-01-10T10:30:18Z",
    "opened_at": "2026-01-10T11:45:23Z",
    "provider": "sendgrid",
    "provider_message_id": "sg_msg_12345",
    "retry_count": 0,
    "related_entity": {
      "type": "order",
      "id": "ORD-12345"
    },
    "created_at": "2026-01-10T10:30:00Z"
  }
}
```

---

#### 4. Get User Notifications

```http
GET /api/v1/notifications/user/{user_id}?channel=email&status=delivered&page=1&limit=20
Authorization: Bearer <token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "notifications": [
      {
        "notification_id": "notif_abc123",
        "channel": "email",
        "notification_type": "order_confirmation",
        "subject": "Your order ORD-12345 has been confirmed",
        "status": "delivered",
        "sent_at": "2026-01-10T10:30:15Z",
        "opened_at": "2026-01-10T11:45:23Z"
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 156,
      "total_pages": 8
    }
  }
}
```

---

#### 5. Update User Preferences

```http
PUT /api/v1/notifications/preferences
Authorization: Bearer <token>
Content-Type: application/json

{
  "email_enabled": true,
  "sms_enabled": false,
  "push_enabled": true,
  "preferences": {
    "order_updates": {
      "email": true,
      "sms": true,
      "push": true
    },
    "marketing": {
      "email": false,
      "sms": false,
      "push": false
    }
  },
  "quiet_hours_enabled": true,
  "quiet_hours_start": "22:00:00",
  "quiet_hours_end": "08:00:00",
  "quiet_hours_timezone": "America/New_York"
}
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "user_id": 12345,
    "email_enabled": true,
    "sms_enabled": false,
    "push_enabled": true,
    "preferences": { /* full preferences */ },
    "updated_at": "2026-01-10T10:30:00Z"
  }
}
```

---

#### 6. Get User Preferences

```http
GET /api/v1/notifications/preferences
Authorization: Bearer <token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "user_id": 12345,
    "email_enabled": true,
    "sms_enabled": true,
    "push_enabled": true,
    "preferences": {
      "order_updates": {
        "email": true,
        "sms": true,
        "push": true
      },
      "marketing": {
        "email": false,
        "sms": false,
        "push": false
      }
    },
    "quiet_hours_enabled": false,
    "max_emails_per_day": 10,
    "max_sms_per_day": 3,
    "language": "en"
  }
}
```

---

#### 7. Webhook Endpoint (Provider Callbacks)

```http
POST /api/v1/notifications/webhooks/{provider}
X-Signature: <webhook_signature>
Content-Type: application/json

{
  "event": "delivered",
  "message_id": "sg_msg_12345",
  "timestamp": 1736507415,
  "email": "john@example.com",
  "category": ["order_confirmation"]
}
```

**Response**: `200 OK`
```json
{
  "success": true,
  "message": "Webhook processed"
}
```

---

#### 8. Retry Failed Notification

```http
POST /api/v1/notifications/{notification_id}/retry
Authorization: Bearer <admin_token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "notification_id": "notif_abc123",
    "status": "queued",
    "retry_count": 1,
    "next_retry_at": "2026-01-10T10:35:00Z"
  }
}
```

---

#### 9. Cancel Notification

```http
POST /api/v1/notifications/{notification_id}/cancel
Authorization: Bearer <token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "message": "Notification cancelled",
  "notification_id": "notif_abc123"
}
```

---

#### 10. Get Notification Templates

```http
GET /api/v1/notifications/templates?channel=email&category=transactional
Authorization: Bearer <token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "templates": [
      {
        "template_id": 1,
        "name": "order_confirmation_email",
        "display_name": "Order Confirmation Email",
        "channel": "email",
        "notification_type": "order_confirmation",
        "category": "transactional",
        "variables": ["customer_name", "order_number", "order_total"],
        "is_active": true
      }
    ]
  }
}
```

---

## System Flows

### 1. Send Notification Flow

```mermaid
sequenceDiagram
    actor System
    participant OrderSvc as Order Service
    participant Kafka
    participant NotifSvc as Notification Service
    participant DB as PostgreSQL
    participant Redis
    participant PreferenceSvc as Preferences
    participant Provider as Email Provider

    System->>OrderSvc: Order created
    OrderSvc->>Kafka: Publish: order.created
    Kafka->>NotifSvc: Consume event
    
    NotifSvc->>PreferenceSvc: Check user preferences
    PreferenceSvc-->>NotifSvc: Preferences enabled
    
    NotifSvc->>Redis: Check rate limit
    Redis-->>NotifSvc: Within limit
    
    NotifSvc->>DB: Get template
    DB-->>NotifSvc: Template content
    
    NotifSvc->>NotifSvc: Render template with variables
    
    NotifSvc->>DB: INSERT notification (status: pending)
    NotifSvc->>Redis: Add to priority queue
    NotifSvc->>DB: UPDATE status to 'queued'
    
    Note over NotifSvc: Worker picks from queue
    
    NotifSvc->>DB: UPDATE status to 'sending'
    NotifSvc->>Provider: Send email
    Provider-->>NotifSvc: Message ID
    
    NotifSvc->>DB: UPDATE status to 'sent'
    NotifSvc->>DB: INSERT audit log
```

---

### 2. Webhook Processing Flow

```mermaid
sequenceDiagram
    actor Provider as Email Provider
    participant Webhook as Webhook Endpoint
    participant NotifSvc as Notification Service
    participant DB as PostgreSQL
    participant Kafka

    Provider->>Webhook: POST /webhooks/sendgrid
    Webhook->>Webhook: Verify signature
    
    Webhook->>DB: INSERT webhook event
    Webhook->>NotifSvc: Process webhook async
    
    NotifSvc->>DB: Find notification by provider_message_id
    
    alt Event: delivered
        NotifSvc->>DB: UPDATE status = 'delivered'
        NotifSvc->>DB: SET delivered_at = NOW()
    else Event: opened
        NotifSvc->>DB: UPDATE opened_at = NOW()
    else Event: clicked
        NotifSvc->>DB: UPDATE clicked_at = NOW()
        NotifSvc->>DB: INCREMENT click_count
    else Event: bounced
        NotifSvc->>DB: UPDATE status = 'bounced'
        NotifSvc->>DB: SET failed_at = NOW()
    end
    
    NotifSvc->>Kafka: Publish: notification.status.updated
    NotifSvc->>DB: UPDATE webhook processed = true
    
    Webhook-->>Provider: 200 OK
```

---

### 3. Retry Failed Notification Flow

```mermaid
sequenceDiagram
    participant Scheduler
    participant Redis
    participant NotifSvc as Notification Service
    participant DB as PostgreSQL
    participant Provider

    Scheduler->>DB: Query failed notifications (next_retry_at <= NOW)
    DB-->>Scheduler: Failed notifications
    
    loop For each notification
        Scheduler->>NotifSvc: Retry notification
        NotifSvc->>DB: INCREMENT retry_count
        
        alt retry_count < max_retries
            NotifSvc->>DB: UPDATE status = 'sending'
            NotifSvc->>Provider: Resend notification
            
            alt Success
                Provider-->>NotifSvc: Message ID
                NotifSvc->>DB: UPDATE status = 'sent'
            else Failure
                Provider-->>NotifSvc: Error
                NotifSvc->>NotifSvc: Calculate backoff (1min, 5min, 15min)
                NotifSvc->>DB: UPDATE next_retry_at, status = 'failed'
            end
        else
            NotifSvc->>DB: UPDATE status = 'failed' (permanent)
            NotifSvc->>Kafka: Publish: notification.failed.final
        end
    end
```

---

### 4. Batch Notification Campaign Flow

```mermaid
sequenceDiagram
    actor Admin
    participant API
    participant NotifSvc as Notification Service
    participant DB as PostgreSQL
    participant UserSvc as User Service
    participant Redis

    Admin->>API: POST /notifications/batch
    API->>NotifSvc: Create batch campaign
    
    NotifSvc->>DB: INSERT notification_batch
    NotifSvc->>DB: UPDATE status = 'scheduled'
    NotifSvc->>Redis: Add to scheduled set
    
    Note over NotifSvc: Wait until scheduled_for
    
    NotifSvc->>DB: UPDATE status = 'processing'
    NotifSvc->>UserSvc: Get users matching filter
    UserSvc-->>NotifSvc: User list (15,234 users)
    
    NotifSvc->>DB: UPDATE total_recipients = 15234
    
    loop For each user (batch 1000)
        NotifSvc->>NotifSvc: Create notification record
        NotifSvc->>Redis: Add to priority queue
        NotifSvc->>DB: INCREMENT sent_count
    end
    
    NotifSvc->>DB: UPDATE status = 'completed'
    NotifSvc->>DB: SET completed_at = NOW()
```

---

## Inter-Service Communication

### Services Called by Notification Service

1. **User Service**
   - **Purpose**: Get user contact details, preferences
   - **Endpoint**: `GET /api/v1/users/{id}`
   - **Protocol**: REST (sync)

2. **Order Service**
   - **Purpose**: Get order details for templates
   - **Endpoint**: `GET /api/v1/orders/{id}`
   - **Protocol**: REST (sync)

### Services That Call Notification Service

1. **Order Service**
   - **Purpose**: Send order notifications
   - **Events**: `order.created`, `order.shipped`, `order.delivered`
   - **Protocol**: Kafka (async)

2. **Payment Service**
   - **Purpose**: Send payment notifications
   - **Events**: `payment.success`, `payment.failed`
   - **Protocol**: Kafka (async)

3. **User Service**
   - **Purpose**: Send account notifications
   - **Events**: `user.registered`, `password.reset`
   - **Protocol**: Kafka (async)

### Event Consumption

Notification Service consumes these Kafka events:

- `order.created` → Order confirmation email
- `order.shipped` → Shipping notification
- `order.delivered` → Delivery confirmation
- `payment.success` → Payment receipt
- `payment.failed` → Payment failure alert
- `user.registered` → Welcome email
- `cart.abandoned` → Abandoned cart reminder
- `review.reminder` → Review request email

**Example Event Consumer**:
```go
// consumers/order_events_consumer.go
package consumers

import (
    "context"
    "encoding/json"
    "github.com/segmentio/kafka-go"
)

type OrderEventsConsumer struct {
    reader  *kafka.Reader
    notifSvc *NotificationService
}

func (c *OrderEventsConsumer) Start(ctx context.Context) {
    for {
        msg, err := c.reader.ReadMessage(ctx)
        if err != nil {
            log.Error("Failed to read message", err)
            continue
        }
        
        var event OrderEvent
        if err := json.Unmarshal(msg.Value, &event); err != nil {
            log.Error("Failed to unmarshal event", err)
            continue
        }
        
        c.processEvent(ctx, event)
    }
}

func (c *OrderEventsConsumer) processEvent(ctx context.Context, event OrderEvent) {
    switch event.EventType {
    case "order.created":
        c.sendOrderConfirmation(ctx, event.Payload)
    case "order.shipped":
        c.sendShippingNotification(ctx, event.Payload)
    case "order.delivered":
        c.sendDeliveryConfirmation(ctx, event.Payload)
    }
}

func (c *OrderEventsConsumer) sendOrderConfirmation(ctx context.Context, order Order) {
    notification := &Notification{
        UserID:           order.UserID,
        Channel:          "email",
        NotificationType: "order_confirmation",
        TemplateName:     "order_confirmation_email",
        Priority:         1,
        Variables: map[string]interface{}{
            "customer_name": order.CustomerName,
            "order_number":  order.OrderNumber,
            "order_total":   order.Total,
            "order_items":   order.Items,
        },
        RelatedEntityType: "order",
        RelatedEntityID:   order.OrderID,
    }
    
    c.notifSvc.Send(ctx, notification)
}
```

### Event Publishing

Notification Service publishes these events to Kafka:

- `notification.sent`
- `notification.delivered`
- `notification.failed`
- `notification.opened`
- `notification.clicked`

---

## Error Handling

### Error Response Format

```json
{
  "success": false,
  "error": {
    "code": "NOTIFICATION_SEND_FAILED",
    "message": "Failed to send notification",
    "details": {
      "notification_id": "notif_abc123",
      "provider_error": "Invalid recipient email",
      "retry_count": 2
    }
  },
  "timestamp": "2026-01-10T10:30:00Z",
  "request_id": "req_xyz789"
}
```

### Common Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `TEMPLATE_NOT_FOUND` | 404 | Template does not exist |
| `USER_PREFERENCES_DISABLED` | 422 | User disabled this channel |
| `RATE_LIMIT_EXCEEDED` | 429 | Rate limit exceeded |
| `INVALID_RECIPIENT` | 400 | Invalid email/phone |
| `PROVIDER_ERROR` | 502 | External provider error |
| `NOTIFICATION_SEND_FAILED` | 500 | Failed to send |
| `WEBHOOK_VERIFICATION_FAILED` | 401 | Invalid webhook signature |
| `NOTIFICATION_NOT_FOUND` | 404 | Notification does not exist |

---

## Performance Considerations

### Caching Strategy

1. **User Preferences**: Redis cache (24 hour TTL)
   - Reduces DB queries for preference checks
   - Invalidate on preference update

2. **Templates**: Redis cache (6 hour TTL)
   - Frequently accessed templates
   - Version tracking for cache invalidation

3. **Rate Limiting**: Redis counters
   - Per-user, per-channel limits
   - Automatic expiry based on time window

### Optimization Techniques

1. **Goroutine Worker Pool**
   - 100-500 concurrent workers
   - Channel-based job distribution
   - Graceful shutdown handling

```go
func (s *NotificationService) ProcessQueue(ctx context.Context) {
    workerCount := 100
    jobs := make(chan *Notification, 1000)
    
    // Start workers
    for i := 0; i < workerCount; i++ {
        go s.worker(ctx, jobs)
    }
    
    // Feed jobs from priority queues
    for {
        select {
        case <-ctx.Done():
            return
        default:
            notification := s.popFromQueue(ctx, "queue:notifications:priority:1")
            if notification != nil {
                jobs <- notification
            }
        }
    }
}
```

2. **Batch Database Operations**
   - Bulk inserts for batch campaigns
   - Batch status updates
   - Connection pooling (50-100 connections)

3. **Async Processing**
   - Non-blocking notification sending
   - Background webhook processing
   - Async analytics tracking

4. **Provider Connection Pooling**
   - Reuse HTTP connections to providers
   - Circuit breaker for failing providers
   - Fallback providers

### Monitoring Metrics

- **Delivery Success Rate**: Target >99% for critical notifications
- **Send Latency**: P95 < 500ms, P99 < 1s
- **Queue Processing Rate**: >1000 notifications/sec
- **Retry Rate**: <5% of total sends
- **Provider Latency**: Track per provider
- **Engagement Rate**: Open rate, click rate

### Scaling Strategy

1. **Horizontal Scaling**:
   - Deploy multiple Notification Service instances
   - Shared Redis queues for load distribution
   - Stateless service design

2. **Database Scaling**:
   - PostgreSQL read replicas for queries
   - Partitioning by month for old data
   - Archive old notifications to cold storage

3. **Queue Scaling**:
   - Redis Cluster for distributed queues
   - Separate queues per priority level
   - Queue depth monitoring

4. **Provider Management**:
   - Multiple provider accounts
   - Rate limiting per provider
   - Automatic failover to backup providers

---

## Security Considerations

### Authentication & Authorization

- All endpoints require valid JWT token
- Admin endpoints require admin role
- Webhook endpoints verify provider signatures
- Service-to-service authentication via API keys

### Data Protection

- PII (email, phone) encrypted at rest
- TLS for all external communications
- Webhook signatures verified (HMAC-SHA256)
- Sensitive variables masked in logs

### Input Validation

- Email format validation (RFC 5322)
- Phone number format validation
- Template variable sanitization
- Rate limiting per user and IP

### Compliance

- GDPR compliance for EU users
- CAN-SPAM compliance for marketing emails
- Opt-out tracking and enforcement
- Audit logging for compliance

---

## Testing Strategy

### Unit Tests
- Template rendering logic
- Priority queue management
- Rate limiting calculations
- Retry backoff logic

### Integration Tests
- Provider API integrations
- Webhook processing
- Database operations
- Redis queue operations

### Load Tests
- 10,000 concurrent notifications
- 1 million notifications/hour
- Queue processing under load
- Database performance

### End-to-End Tests
- Complete notification flow
- Webhook callback handling
- Retry mechanism
- Batch campaign processing

---

## Deployment

### Environment Variables

```bash
# PostgreSQL
DATABASE_HOST=postgres:5432
DATABASE_NAME=notification_db
DATABASE_USER=notif_user
DATABASE_PASSWORD=secret
DATABASE_MAX_CONNECTIONS=100

# Redis
REDIS_HOST=redis:6379
REDIS_PASSWORD=secret
REDIS_DB=0

# Kafka
KAFKA_BROKERS=kafka-1:9092,kafka-2:9092
KAFKA_GROUP_ID=notification-service-group

# Email Provider (SendGrid)
SENDGRID_API_KEY=SG.xxxxx
SENDGRID_FROM_EMAIL=noreply@ecommerz.com
SENDGRID_FROM_NAME=E-Commerz

# SMS Provider (Twilio)
TWILIO_ACCOUNT_SID=ACxxxxx
TWILIO_AUTH_TOKEN=xxxxx
TWILIO_FROM_NUMBER=+15551234567

# Push Provider (FCM)
FCM_SERVER_KEY=xxxxx
FCM_PROJECT_ID=ecommerz-app

# Config
PORT=9006
LOG_LEVEL=info
WORKER_COUNT=100
MAX_RETRIES=3
RETRY_BACKOFF_MINUTES=1,5,15

# Rate Limits
MAX_EMAILS_PER_DAY=10
MAX_SMS_PER_DAY=3
MAX_PUSH_PER_DAY=20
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
    "postgres": "ok",
    "redis": "ok",
    "kafka": "ok",
    "sendgrid": "ok",
    "twilio": "ok",
    "fcm": "ok"
  },
  "metrics": {
    "queue_depth": {
      "priority_1": 45,
      "priority_5": 234,
      "priority_10": 567
    },
    "processing_rate": 1245,
    "success_rate": 0.997
  },
  "uptime": 86400
}
```

---

## Future Enhancements

1. **AI-Powered Optimization**: Best time to send based on user behavior
2. **A/B Testing**: Test different templates and subject lines
3. **Rich Push Notifications**: Images, actions, deep links
4. **Multi-Language Templates**: Automatic language detection
5. **SMS Short Links**: URL shortening for SMS
6. **WhatsApp Integration**: Support for WhatsApp Business API
7. **Notification Aggregation**: Bundle similar notifications
8. **Smart Retry**: ML-based retry strategy
9. **Real-Time Analytics Dashboard**: Live metrics and insights
10. **Template Builder UI**: Visual template editor
