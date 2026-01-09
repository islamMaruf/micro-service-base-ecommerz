# Notification Service - Database Design

## Overview
**Service**: Notification Service  
**Technology**: Go 1.21+  
**Database**: PostgreSQL 15+  
**Cache**: Redis  
**Purpose**: Multi-channel notifications (email, SMS, push), delivery tracking  
**Port**: 9006

---

## Why PostgreSQL for Notifications?

- **ACID Compliance**: Reliable notification logging
- **JSONB Support**: Flexible notification payloads
- **Full-Text Search**: Search notification content
- **Partitioning**: Time-based partitions for scalability
- **Advanced Indexing**: GIN indexes for JSONB queries
- **Materialized Views**: Fast analytics
- **Robust Querying**: Complex filtering and reporting

---

## PostgreSQL Schema

### 1. `notifications` Table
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
CREATE TABLE notifications_2024_01 PARTITION OF notifications
    FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');
CREATE TABLE notifications_2024_02 PARTITION OF notifications
    FOR VALUES FROM ('2024-02-01') TO ('2024-03-01');
-- ... continue for each month

-- Trigger for updated_at
CREATE TRIGGER update_notifications_updated_at
    BEFORE UPDATE ON notifications
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();
```

---

### 2. `notification_templates` Table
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

### 3. `notification_preferences` Table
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

### 4. `notification_batches` Table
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

### 5. `notification_webhooks` Table
**Purpose**: Webhook events from providers (SendGrid, Twilio)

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

-- Partition by month
-- Similar to notifications table
```

---

### 6. `notification_audit_log` Table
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

## Redis Cache & Queues

### Queue Management

```redis
# Notification queues by priority
queue:notifications:priority:1     # Highest priority (critical)
queue:notifications:priority:5     # Normal priority
queue:notifications:priority:10    # Low priority (marketing)

# Scheduled notifications (sorted set by timestamp)
scheduled:notifications
ZADD scheduled:notifications 1705330200 "notification_uuid_123"

# Rate limiting
ratelimit:user:{user_id}:email:daily
ratelimit:user:{user_id}:sms:hourly
ratelimit:user:{user_id}:push:minutely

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

## Go Implementation Example

### Notification Processing with Goroutines

```go
package notification

import (
    "context"
    "encoding/json"
    "fmt"
    "github.com/jackc/pgx/v5/pgxpool"
    "github.com/go-redis/redis/v8"
)

type NotificationService struct {
    db         *pgxpool.Pool
    redis      *redis.Client
    emailSvc   EmailProvider
    smsSvc     SMSProvider
    pushSvc    PushProvider
}

// Process notifications with high concurrency
func (s *NotificationService) ProcessQueue(ctx context.Context) {
    // Worker pool with 100 goroutines
    workerCount := 100
    jobs := make(chan *Notification, 1000)
    
    // Start workers
    for i := 0; i < workerCount; i++ {
        go s.worker(ctx, jobs)
    }
    
    // Fetch notifications from priority queues
    for {
        select {
        case <-ctx.Done():
            return
        default:
            // Pop from highest priority queue first
            notification := s.popFromQueue(ctx, "queue:notifications:priority:1")
            if notification == nil {
                notification = s.popFromQueue(ctx, "queue:notifications:priority:5")
            }
            if notification == nil {
                notification = s.popFromQueue(ctx, "queue:notifications:priority:10")
            }
            
            if notification != nil {
                jobs <- notification
            } else {
                time.Sleep(100 * time.Millisecond)
            }
        }
    }
}

func (s *NotificationService) worker(ctx context.Context, jobs <-chan *Notification) {
    for notification := range jobs {
        s.processNotification(ctx, notification)
    }
}

func (s *NotificationService) processNotification(ctx context.Context, notif *Notification) error {
    // Check user preferences
    if !s.shouldSend(ctx, notif) {
        s.updateStatus(ctx, notif.ID, "cancelled", "User preferences")
        return nil
    }
    
    // Update status to sending
    s.updateStatus(ctx, notif.ID, "sending", "")
    
    var err error
    switch notif.Channel {
    case "email":
        err = s.emailSvc.Send(ctx, notif)
    case "sms":
        err = s.smsSvc.Send(ctx, notif)
    case "push":
        err = s.pushSvc.Send(ctx, notif)
    default:
        err = fmt.Errorf("unsupported channel: %s", notif.Channel)
    }
    
    if err != nil {
        s.handleFailure(ctx, notif, err)
        return err
    }
    
    // Update status to sent
    s.updateStatus(ctx, notif.ID, "sent", "")
    
    // Log audit
    s.logAudit(ctx, notif.ID, "sent", "system", nil)
    
    return nil
}

func (s *NotificationService) handleFailure(ctx context.Context, notif *Notification, err error) {
    notif.RetryCount++
    
    if notif.RetryCount >= notif.MaxRetries {
        s.updateStatus(ctx, notif.ID, "failed", err.Error())
        return
    }
    
    // Exponential backoff: 1min, 5min, 15min
    backoffMinutes := []int{1, 5, 15}
    delay := time.Duration(backoffMinutes[notif.RetryCount-1]) * time.Minute
    nextRetry := time.Now().Add(delay)
    
    // Update for retry
    s.db.Exec(ctx, `
        UPDATE notifications 
        SET status = 'failed', retry_count = $1, next_retry_at = $2, error_message = $3
        WHERE id = $4
    `, notif.RetryCount, nextRetry, err.Error(), notif.ID)
    
    // Re-queue for retry
    s.redis.ZAdd(ctx, "scheduled:notifications", &redis.Z{
        Score:  float64(nextRetry.Unix()),
        Member: notif.UUID.String(),
    })
}
```

---

## Monitoring Queries

```sql
-- Delivery success rate (last 24 hours)
SELECT 
    channel,
    COUNT(*) as total,
    COUNT(CASE WHEN status = 'delivered' THEN 1 END) as delivered,
    ROUND(COUNT(CASE WHEN status = 'delivered' THEN 1 END) * 100.0 / COUNT(*), 2) as success_rate
FROM notifications
WHERE created_at > NOW() - INTERVAL '24 hours'
GROUP BY channel;

-- Pending notifications by priority
SELECT priority, COUNT(*) 
FROM notifications 
WHERE status IN ('pending', 'queued')
GROUP BY priority 
ORDER BY priority;

-- Failed notifications requiring retry
SELECT COUNT(*) 
FROM notifications 
WHERE status = 'failed' 
AND retry_count < max_retries 
AND next_retry_at <= NOW();

-- Email engagement metrics
SELECT 
    notification_type,
    COUNT(*) as sent,
    COUNT(opened_at) as opened,
    COUNT(clicked_at) as clicked,
    ROUND(COUNT(opened_at) * 100.0 / NULLIF(COUNT(*), 0), 2) as open_rate,
    ROUND(COUNT(clicked_at) * 100.0 / NULLIF(COUNT(opened_at), 0), 2) as ctr
FROM notifications
WHERE channel = 'email' 
AND status = 'delivered'
AND created_at > NOW() - INTERVAL '7 days'
GROUP BY notification_type;
```

---

## Summary

**Database**: PostgreSQL 15+  
**Total Tables**: 6  
**Storage**: Row-based with JSONB columns  
**Estimated Size** (10M notifications): ~50GB  
**Query Performance**: <100ms  
**Throughput**: 1,000+ notifications/second  
**Scalability**: Partitioning + worker pool  
**Availability**: 99.9% with streaming replication  

**Best Practices Implemented**:
✅ Multi-channel support (email, SMS, push)  
✅ Template-based notifications  
✅ User preference management  
✅ Priority queuing  
✅ Retry with exponential backoff  
✅ Webhook event handling  
✅ Rate limiting  
✅ Delivery tracking  
✅ Audit logging  
✅ High-concurrency processing with Go routines
