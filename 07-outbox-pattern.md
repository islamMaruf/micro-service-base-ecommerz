# Outbox Pattern Implementation

The Transactional Outbox pattern ensures reliable event publishing in distributed systems by guaranteeing that database transactions and event publishing are atomic.

## Outbox Pattern Overview

```mermaid
sequenceDiagram
    participant API as API Request
    participant Service as Service Layer
    participant DB as Database
    participant Outbox as Outbox Table
    participant Poller as Outbox Poller
    participant Kafka as Kafka Broker
    participant Consumer as Event Consumer

    Note over API,Consumer: Transactional Outbox Pattern Flow

    API->>Service: Create Order Request
    
    Service->>DB: BEGIN TRANSACTION
    
    Service->>DB: INSERT INTO orders
    Note right of DB: Order created with status PENDING
    
    Service->>Outbox: INSERT INTO outbox
    Note right of Outbox: Event: order.created<br/>Payload: {order_id, user_id, total}<br/>Status: PENDING
    
    Service->>DB: COMMIT TRANSACTION
    Note right of DB: Both order and event saved atomically
    
    Service-->>API: Return Success (201)
    
    Note over Poller: Polling every 100ms
    
    loop Every 100ms
        Poller->>Outbox: SELECT * FROM outbox<br/>WHERE status = 'PENDING'<br/>LIMIT 100 FOR UPDATE SKIP LOCKED
        
        alt Events Found
            Outbox-->>Poller: Return pending events
            
            loop For each event
                Poller->>Kafka: Publish event
                
                alt Publish Success
                    Kafka-->>Poller: ACK
                    Poller->>Outbox: UPDATE status = 'SENT'<br/>sent_at = NOW()
                else Publish Failed
                    Kafka-->>Poller: NACK
                    Poller->>Outbox: UPDATE retry_count = retry_count + 1<br/>next_retry = NOW() + backoff
                    
                    alt Max Retries Reached
                        Poller->>Outbox: UPDATE status = 'FAILED'
                    end
                end
            end
        end
    end
    
    Kafka->>Consumer: Deliver event
    Consumer->>Consumer: Process event
    Consumer->>Kafka: Commit offset
```

## Database Schema

### Outbox Table Structure

```sql
CREATE TABLE outbox_events (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    
    -- Event identification
    aggregate_type VARCHAR(100) NOT NULL COMMENT 'e.g., order, payment, user',
    aggregate_id VARCHAR(255) NOT NULL COMMENT 'e.g., order-123',
    event_type VARCHAR(100) NOT NULL COMMENT 'e.g., order.created, payment.completed',
    
    -- Event payload
    payload JSON NOT NULL COMMENT 'Event data in JSON format',
    
    -- Metadata
    correlation_id VARCHAR(255) DEFAULT NULL COMMENT 'For request tracing',
    causation_id VARCHAR(255) DEFAULT NULL COMMENT 'Event that caused this event',
    
    -- Status tracking
    status ENUM('PENDING', 'SENT', 'FAILED') DEFAULT 'PENDING',
    retry_count INT DEFAULT 0,
    max_retries INT DEFAULT 5,
    next_retry_at TIMESTAMP NULL DEFAULT NULL,
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    sent_at TIMESTAMP NULL DEFAULT NULL,
    
    -- Partitioning and ordering
    partition_key VARCHAR(255) DEFAULT NULL COMMENT 'For Kafka partitioning',
    
    -- Indexes
    INDEX idx_status_created (status, created_at),
    INDEX idx_status_retry (status, next_retry_at),
    INDEX idx_aggregate (aggregate_type, aggregate_id),
    INDEX idx_event_type (event_type, created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci
PARTITION BY RANGE (TO_DAYS(created_at)) (
    PARTITION p_history VALUES LESS THAN (TO_DAYS('2025-01-01')),
    PARTITION p_2025_q1 VALUES LESS THAN (TO_DAYS('2025-04-01')),
    PARTITION p_2025_q2 VALUES LESS THAN (TO_DAYS('2025-07-01')),
    PARTITION p_2025_q3 VALUES LESS THAN (TO_DAYS('2025-10-01')),
    PARTITION p_2025_q4 VALUES LESS THAN (TO_DAYS('2026-01-01')),
    PARTITION p_2026_q1 VALUES LESS THAN (TO_DAYS('2026-04-01')),
    PARTITION p_future VALUES LESS THAN MAXVALUE
);
```

## Implementation Examples

### Go Order Service with Outbox Pattern

```go
package outbox

import (
    "context"
    "database/sql"
    "encoding/json"
    "time"
)

// OutboxEvent represents an event to be published
type OutboxEvent struct {
    ID            int64
    AggregateType string
    AggregateID   string
    EventType     string
    Payload       json.RawMessage
    CorrelationID string
    CausationID   string
    Status        string
    RetryCount    int
    MaxRetries    int
    NextRetryAt   *time.Time
    CreatedAt     time.Time
    SentAt        *time.Time
    PartitionKey  string
}

// OutboxRepository handles outbox operations
type OutboxRepository struct {
    db *sql.DB
}

// CreateOrderWithOutbox creates order and publishes event atomically
func (s *OrderService) CreateOrderWithOutbox(ctx context.Context, orderReq CreateOrderRequest) (*Order, error) {
    // Start transaction
    tx, err := s.db.BeginTx(ctx, &sql.TxOptions{
        Isolation: sql.LevelReadCommitted,
    })
    if err != nil {
        return nil, err
    }
    defer tx.Rollback()

    // 1. Create the order
    order := &Order{
        UserID:    orderReq.UserID,
        Total:     orderReq.Total,
        Currency:  "USD",
        Status:    "PENDING",
        CreatedAt: time.Now(),
    }

    result, err := tx.ExecContext(ctx, `
        INSERT INTO orders (user_id, total, currency, status, created_at)
        VALUES (?, ?, ?, ?, ?)
    `, order.UserID, order.Total, order.Currency, order.Status, order.CreatedAt)
    
    if err != nil {
        return nil, err
    }

    orderID, _ := result.LastInsertId()
    order.ID = orderID

    // 2. Create event payload
    eventPayload := map[string]interface{}{
        "order_id":   order.ID,
        "user_id":    order.UserID,
        "total":      order.Total,
        "currency":   order.Currency,
        "status":     order.Status,
        "created_at": order.CreatedAt,
    }

    payloadJSON, err := json.Marshal(eventPayload)
    if err != nil {
        return nil, err
    }

    // 3. Insert into outbox table (same transaction)
    _, err = tx.ExecContext(ctx, `
        INSERT INTO outbox_events (
            aggregate_type, aggregate_id, event_type, payload,
            correlation_id, partition_key, status, created_at
        )
        VALUES (?, ?, ?, ?, ?, ?, 'PENDING', NOW())
    `, "order", fmt.Sprintf("order-%d", order.ID), "order.created", 
       payloadJSON, ctx.Value("correlation_id"), fmt.Sprintf("user-%d", order.UserID))

    if err != nil {
        return nil, err
    }

    // 4. Commit transaction (atomic operation)
    if err := tx.Commit(); err != nil {
        return nil, err
    }

    return order, nil
}

// OutboxPoller polls and publishes events
type OutboxPoller struct {
    db            *sql.DB
    kafkaProducer *kafka.Producer
    pollInterval  time.Duration
    batchSize     int
}

func NewOutboxPoller(db *sql.DB, producer *kafka.Producer) *OutboxPoller {
    return &OutboxPoller{
        db:            db,
        kafkaProducer: producer,
        pollInterval:  100 * time.Millisecond,
        batchSize:     100,
    }
}

// Start begins polling for outbox events
func (p *OutboxPoller) Start(ctx context.Context) error {
    ticker := time.NewTicker(p.pollInterval)
    defer ticker.Stop()

    for {
        select {
        case <-ctx.Done():
            return ctx.Err()
        case <-ticker.C:
            if err := p.processOutboxEvents(ctx); err != nil {
                log.Error("Failed to process outbox events", "error", err)
            }
        }
    }
}

// processOutboxEvents fetches and publishes pending events
func (p *OutboxPoller) processOutboxEvents(ctx context.Context) error {
    // Use FOR UPDATE SKIP LOCKED for lock-free polling with multiple pollers
    rows, err := p.db.QueryContext(ctx, `
        SELECT id, aggregate_type, aggregate_id, event_type, payload,
               correlation_id, partition_key, retry_count, max_retries
        FROM outbox_events
        WHERE status = 'PENDING'
          AND (next_retry_at IS NULL OR next_retry_at <= NOW())
        ORDER BY created_at ASC
        LIMIT ?
        FOR UPDATE SKIP LOCKED
    `, p.batchSize)

    if err != nil {
        return err
    }
    defer rows.Close()

    events := []OutboxEvent{}
    for rows.Next() {
        var event OutboxEvent
        err := rows.Scan(
            &event.ID, &event.AggregateType, &event.AggregateID,
            &event.EventType, &event.Payload, &event.CorrelationID,
            &event.PartitionKey, &event.RetryCount, &event.MaxRetries,
        )
        if err != nil {
            continue
        }
        events = append(events, event)
    }

    // Process each event
    for _, event := range events {
        if err := p.publishEvent(ctx, &event); err != nil {
            log.Error("Failed to publish event", 
                "event_id", event.ID, 
                "event_type", event.EventType,
                "error", err)
            
            // Handle retry logic
            p.handleFailedEvent(ctx, &event)
        } else {
            // Mark as sent
            p.markEventAsSent(ctx, event.ID)
        }
    }

    return nil
}

// publishEvent publishes event to Kafka
func (p *OutboxPoller) publishEvent(ctx context.Context, event *OutboxEvent) error {
    message := &kafka.Message{
        Topic: p.getTopicForEventType(event.EventType),
        Key:   []byte(event.PartitionKey),
        Value: event.Payload,
        Headers: []kafka.Header{
            {Key: "event_type", Value: []byte(event.EventType)},
            {Key: "aggregate_type", Value: []byte(event.AggregateType)},
            {Key: "aggregate_id", Value: []byte(event.AggregateID)},
            {Key: "correlation_id", Value: []byte(event.CorrelationID)},
            {Key: "event_id", Value: []byte(fmt.Sprintf("%d", event.ID))},
        },
    }

    return p.kafkaProducer.Produce(message, nil)
}

// markEventAsSent updates event status to SENT
func (p *OutboxPoller) markEventAsSent(ctx context.Context, eventID int64) error {
    _, err := p.db.ExecContext(ctx, `
        UPDATE outbox_events
        SET status = 'SENT', sent_at = NOW()
        WHERE id = ?
    `, eventID)
    return err
}

// handleFailedEvent implements retry logic with exponential backoff
func (p *OutboxPoller) handleFailedEvent(ctx context.Context, event *OutboxEvent) error {
    retryCount := event.RetryCount + 1
    
    if retryCount >= event.MaxRetries {
        // Mark as failed after max retries
        _, err := p.db.ExecContext(ctx, `
            UPDATE outbox_events
            SET status = 'FAILED', retry_count = ?
            WHERE id = ?
        `, retryCount, event.ID)
        return err
    }

    // Calculate exponential backoff: 2^retry_count seconds
    backoffSeconds := int(math.Pow(2, float64(retryCount)))
    nextRetry := time.Now().Add(time.Duration(backoffSeconds) * time.Second)

    _, err := p.db.ExecContext(ctx, `
        UPDATE outbox_events
        SET retry_count = ?, next_retry_at = ?
        WHERE id = ?
    `, retryCount, nextRetry, event.ID)
    
    return err
}

func (p *OutboxPoller) getTopicForEventType(eventType string) string {
    topicMap := map[string]string{
        "order.created":    "order-events",
        "order.updated":    "order-events",
        "order.cancelled":  "order-events",
        "payment.completed": "payment-events",
        "payment.failed":   "payment-events",
    }
    
    if topic, ok := topicMap[eventType]; ok {
        return topic
    }
    return "default-events"
}
```

### PHP Laravel Service with Outbox Pattern

```php
<?php

namespace App\Services\Outbox;

use Illuminate\Support\Facades\DB;
use App\Models\OutboxEvent;
use Carbon\Carbon;

class OutboxService
{
    /**
     * Create entity with outbox event in transaction
     */
    public function createWithOutbox(callable $entityCreator, array $eventData): mixed
    {
        return DB::transaction(function () use ($entityCreator, $eventData) {
            // 1. Create the main entity
            $entity = $entityCreator();

            // 2. Create outbox event
            OutboxEvent::create([
                'aggregate_type' => $eventData['aggregate_type'],
                'aggregate_id' => $eventData['aggregate_id'],
                'event_type' => $eventData['event_type'],
                'payload' => json_encode($eventData['payload']),
                'correlation_id' => request()->header('X-Correlation-ID'),
                'partition_key' => $eventData['partition_key'] ?? null,
                'status' => 'PENDING',
                'created_at' => now(),
            ]);

            return $entity;
        });
    }
}

// Example usage in User Service
class UserService
{
    protected OutboxService $outbox;

    public function __construct(OutboxService $outbox)
    {
        $this->outbox = $outbox;
    }

    public function registerUser(array $data): User
    {
        return $this->outbox->createWithOutbox(
            function () use ($data) {
                return User::create([
                    'email' => $data['email'],
                    'name' => $data['name'],
                    'password' => bcrypt($data['password']),
                ]);
            },
            [
                'aggregate_type' => 'user',
                'aggregate_id' => 'user-' . $user->id,
                'event_type' => 'user.registered',
                'payload' => [
                    'user_id' => $user->id,
                    'email' => $user->email,
                    'name' => $user->name,
                    'registered_at' => now()->toISOString(),
                ],
                'partition_key' => 'user-' . $user->id,
            ]
        );
    }
}

// Outbox Poller Command
namespace App\Console\Commands;

use Illuminate\Console\Command;
use App\Models\OutboxEvent;
use Junges\Kafka\Facades\Kafka;
use Carbon\Carbon;

class OutboxPollerCommand extends Command
{
    protected $signature = 'outbox:poll {--interval=100}';
    protected $description = 'Poll and publish outbox events';

    public function handle()
    {
        $interval = $this->option('interval');

        while (true) {
            $this->processOutboxEvents();
            usleep($interval * 1000); // Convert ms to microseconds
        }
    }

    protected function processOutboxEvents()
    {
        // Fetch pending events with lock
        $events = OutboxEvent::where('status', 'PENDING')
            ->where(function ($query) {
                $query->whereNull('next_retry_at')
                      ->orWhere('next_retry_at', '<=', now());
            })
            ->orderBy('created_at')
            ->limit(100)
            ->lockForUpdate()
            ->skipLocked()
            ->get();

        foreach ($events as $event) {
            try {
                $this->publishEvent($event);
                
                // Mark as sent
                $event->update([
                    'status' => 'SENT',
                    'sent_at' => now(),
                ]);

            } catch (\Exception $e) {
                $this->handleFailedEvent($event, $e);
            }
        }
    }

    protected function publishEvent(OutboxEvent $event)
    {
        $message = Kafka::publishOn($this->getTopicForEventType($event->event_type))
            ->withHeaders([
                'event_type' => $event->event_type,
                'aggregate_type' => $event->aggregate_type,
                'aggregate_id' => $event->aggregate_id,
                'correlation_id' => $event->correlation_id,
                'event_id' => (string) $event->id,
            ])
            ->withBodyKey('payload', json_decode($event->payload, true))
            ->send();
    }

    protected function handleFailedEvent(OutboxEvent $event, \Exception $e)
    {
        $retryCount = $event->retry_count + 1;

        if ($retryCount >= $event->max_retries) {
            $event->update(['status' => 'FAILED', 'retry_count' => $retryCount]);
            $this->error("Event {$event->id} failed after max retries");
            return;
        }

        // Exponential backoff
        $backoffSeconds = pow(2, $retryCount);
        $nextRetry = now()->addSeconds($backoffSeconds);

        $event->update([
            'retry_count' => $retryCount,
            'next_retry_at' => $nextRetry,
        ]);
    }

    protected function getTopicForEventType(string $eventType): string
    {
        $topicMap = [
            'user.registered' => 'user-events',
            'user.updated' => 'user-events',
            'order.created' => 'order-events',
            'payment.completed' => 'payment-events',
        ];

        return $topicMap[$eventType] ?? 'default-events';
    }
}
```

### Node.js Express Service with Outbox Pattern

```javascript
// outbox.service.js
const { Kafka } = require('kafkajs');

class OutboxService {
    constructor(db, kafkaProducer) {
        this.db = db;
        this.producer = kafkaProducer;
        this.pollInterval = 100; // ms
        this.batchSize = 100;
    }

    /**
     * Create entity with outbox event in transaction
     */
    async createWithOutbox(entityCreator, eventData) {
        const connection = await this.db.getConnection();
        
        try {
            await connection.beginTransaction();

            // Create the main entity
            const entity = await entityCreator(connection);

            // Insert outbox event
            await connection.query(
                `INSERT INTO outbox_events (
                    aggregate_type, aggregate_id, event_type, payload,
                    correlation_id, partition_key, status, created_at
                ) VALUES (?, ?, ?, ?, ?, ?, 'PENDING', NOW())`,
                [
                    eventData.aggregateType,
                    eventData.aggregateId,
                    eventData.eventType,
                    JSON.stringify(eventData.payload),
                    eventData.correlationId,
                    eventData.partitionKey
                ]
            );

            await connection.commit();
            return entity;

        } catch (error) {
            await connection.rollback();
            throw error;
        } finally {
            connection.release();
        }
    }

    /**
     * Start polling for outbox events
     */
    startPolling() {
        setInterval(() => {
            this.processOutboxEvents().catch(err => {
                console.error('Error processing outbox events:', err);
            });
        }, this.pollInterval);
    }

    /**
     * Process pending outbox events
     */
    async processOutboxEvents() {
        const connection = await this.db.getConnection();

        try {
            // Fetch pending events with row lock
            const [events] = await connection.query(
                `SELECT id, aggregate_type, aggregate_id, event_type, payload,
                        correlation_id, partition_key, retry_count, max_retries
                 FROM outbox_events
                 WHERE status = 'PENDING'
                   AND (next_retry_at IS NULL OR next_retry_at <= NOW())
                 ORDER BY created_at ASC
                 LIMIT ?
                 FOR UPDATE SKIP LOCKED`,
                [this.batchSize]
            );

            for (const event of events) {
                try {
                    await this.publishEvent(event);
                    
                    // Mark as sent
                    await connection.query(
                        `UPDATE outbox_events
                         SET status = 'SENT', sent_at = NOW()
                         WHERE id = ?`,
                        [event.id]
                    );

                } catch (error) {
                    await this.handleFailedEvent(connection, event, error);
                }
            }

        } finally {
            connection.release();
        }
    }

    /**
     * Publish event to Kafka
     */
    async publishEvent(event) {
        const topic = this.getTopicForEventType(event.event_type);

        await this.producer.send({
            topic,
            messages: [{
                key: event.partition_key,
                value: event.payload,
                headers: {
                    'event_type': event.event_type,
                    'aggregate_type': event.aggregate_type,
                    'aggregate_id': event.aggregate_id,
                    'correlation_id': event.correlation_id || '',
                    'event_id': event.id.toString()
                }
            }]
        });
    }

    /**
     * Handle failed event with retry logic
     */
    async handleFailedEvent(connection, event, error) {
        const retryCount = event.retry_count + 1;

        if (retryCount >= event.max_retries) {
            await connection.query(
                `UPDATE outbox_events
                 SET status = 'FAILED', retry_count = ?
                 WHERE id = ?`,
                [retryCount, event.id]
            );
            console.error(`Event ${event.id} failed after max retries:`, error);
            return;
        }

        // Exponential backoff
        const backoffSeconds = Math.pow(2, retryCount);
        const nextRetry = new Date(Date.now() + backoffSeconds * 1000);

        await connection.query(
            `UPDATE outbox_events
             SET retry_count = ?, next_retry_at = ?
             WHERE id = ?`,
            [retryCount, nextRetry, event.id]
        );
    }

    getTopicForEventType(eventType) {
        const topicMap = {
            'product.created': 'product-events',
            'product.updated': 'product-events',
            'review.created': 'review-events',
        };
        return topicMap[eventType] || 'default-events';
    }
}

// Usage example in Product Service
const outboxService = new OutboxService(db, kafkaProducer);

// Start polling
outboxService.startPolling();

// Create product with event
async function createProduct(req, res) {
    try {
        const product = await outboxService.createWithOutbox(
            async (connection) => {
                const [result] = await connection.query(
                    `INSERT INTO products (name, price, description)
                     VALUES (?, ?, ?)`,
                    [req.body.name, req.body.price, req.body.description]
                );
                return { id: result.insertId, ...req.body };
            },
            {
                aggregateType: 'product',
                aggregateId: `product-${result.insertId}`,
                eventType: 'product.created',
                payload: {
                    product_id: result.insertId,
                    name: req.body.name,
                    price: req.body.price,
                    created_at: new Date().toISOString()
                },
                partitionKey: `product-${result.insertId}`,
                correlationId: req.headers['x-correlation-id']
            }
        );

        res.status(201).json(product);
    } catch (error) {
        res.status(500).json({ error: error.message });
    }
}
```

## Kubernetes Deployment

```yaml
# Outbox Poller Deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: outbox-poller
  namespace: services
spec:
  replicas: 3  # Multiple pollers for high availability
  selector:
    matchLabels:
      app: outbox-poller
  template:
    metadata:
      labels:
        app: outbox-poller
    spec:
      containers:
      - name: poller
        image: order-service:latest
        command: ["/app/outbox-poller"]
        env:
        - name: POLL_INTERVAL_MS
          value: "100"
        - name: BATCH_SIZE
          value: "100"
        - name: DB_HOST
          value: mysql.data:3306
        - name: KAFKA_BROKERS
          value: kafka.messaging:9092
        resources:
          requests:
            cpu: 200m
            memory: 256Mi
          limits:
            cpu: 500m
            memory: 512Mi
```

## Monitoring & Alerting

```yaml
# Prometheus metrics for outbox pattern
outbox_events_pending_total{service="order-service"} 45
outbox_events_sent_total{service="order-service"} 10250
outbox_events_failed_total{service="order-service"} 3
outbox_polling_duration_seconds{service="order-service"} 0.023
outbox_publish_duration_seconds{service="order-service",topic="order-events"} 0.015

# Grafana alerts
- alert: OutboxEventBacklog
  expr: outbox_events_pending_total > 1000
  for: 5m
  annotations:
    summary: "High number of pending outbox events"

- alert: OutboxPublishingFailed
  expr: rate(outbox_events_failed_total[5m]) > 0.01
  for: 2m
  annotations:
    summary: "Outbox events failing to publish"
```

## Benefits of Outbox Pattern

1. **Guaranteed Delivery** - Events are never lost due to failures
2. **Exactly-Once Semantics** - Events published once even with retries
3. **Transaction Atomicity** - DB write and event creation are atomic
4. **Decoupling** - Service doesn't wait for Kafka acknowledgment
5. **Resilience** - Service continues even if Kafka is down
6. **Ordering** - Events maintain order per partition key
7. **Scalability** - Multiple pollers can process events concurrently
8. **Observability** - Full audit trail of all events

## Best Practices

1. **Partition Strategy** - Use meaningful partition keys (user_id, order_id)
2. **Cleanup Policy** - Archive old SENT events periodically
3. **Monitoring** - Track pending event count and publish latency
4. **Idempotency** - Ensure consumers handle duplicate events
5. **Dead Letter Queue** - Move FAILED events after max retries
6. **Backpressure** - Throttle polling if Kafka is slow
7. **Table Partitioning** - Partition outbox table by date for performance
