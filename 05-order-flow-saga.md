# Order Flow & Saga Pattern

This diagram illustrates the distributed transaction flow for order placement using the Saga pattern with compensation logic.

```mermaid
sequenceDiagram
    participant Client
    participant Kong as API Gateway
    participant Keycloak as Keycloak
    participant Order as Order Service
    participant Inventory as Inventory Service
    participant Payment as Payment Service
    participant Kafka
    participant Notification as Notification Service
    participant User as User Service

    Note over Client,User: Happy Path - Successful Order

    Client->>Kong: POST /api/v1/orders
    Kong->>Kong: Extract JWT Token
    Kong->>Keycloak: Verify OIDC Token
    Keycloak-->>Kong: Token Valid
    Kong->>Order: Create Order Request + User Context
    
    Order->>Order: Validate Request
    Order->>Order: BEGIN TRANSACTION
    Order->>Order: Create Order (PENDING)
    Order->>Order: INSERT INTO outbox_events (order.initiated)
    Order->>Order: COMMIT TRANSACTION
    Note right of Order: Outbox Pattern: Atomic write
    
    Order->>User: GET /users/{id}
    User-->>Order: User Details (addresses, preferences)
    
    Order->>Inventory: POST /inventory/reserve
    Note right of Inventory: Reserve Stock
    Inventory->>Inventory: Check Stock
    Inventory->>Inventory: BEGIN TRANSACTION
    Inventory->>Inventory: Create Reservation
    Inventory->>Inventory: Update Available Quantity
    Inventory->>Inventory: INSERT INTO outbox_events (stock.reserved)
    Inventory->>Inventory: COMMIT TRANSACTION
    Inventory-->>Order: Reservation Success
    Note right of Inventory: Outbox Poller publishes to Kafka
    Inventory->>Kafka: Publish stock.reserved
    
    Order->>Order: BEGIN TRANSACTION
    Order->>Order: Update Order (RESERVED)
    Order->>Order: INSERT INTO outbox_events (order.reserved)
    Order->>Order: COMMIT TRANSACTION
    
    Order->>Payment: POST /payments/charge
    Note right of Payment: Process Payment
    Payment->>Payment: Validate Payment Info
    Payment->>Payment: Call Stripe/PayPal API
    Payment->>Payment: BEGIN TRANSACTION
    Payment->>Payment: Create Payment Record
    Payment->>Payment: INSERT INTO outbox_events (payment.completed)
    Payment->>Payment: COMMIT TRANSACTION
    Payment-->>Order: Payment Success
    Note right of Payment: Outbox Poller publishes to Kafka
    Payment->>Kafka: Publish payment.completed
    
    Order->>Order: BEGIN TRANSACTION
    Order->>Order: Update Order (CONFIRMED)
    Order->>Order: INSERT INTO outbox_events (order.created)
    Order->>Order: COMMIT TRANSACTION
    Note right of Order: Guaranteed event delivery
    Order->>Kafka: Publish order.created
    
    Order-->>Kong: Order Response
    Kong-->>Client: 201 Created {order_id}
    
    Kafka-->>Notification: Consume order.created
    Notification->>Notification: Send Confirmation Email
    
    Kafka-->>Notification: Consume payment.completed
    Notification->>Notification: Send Payment Receipt

    Note over Client,User: Failure Scenario - Payment Fails

    Client->>Kong: POST /api/v1/orders
    Kong->>Keycloak: Verify OIDC Token
    Keycloak-->>Kong: Token Valid
    Kong->>Order: Create Order Request
    Order->>Order: BEGIN TRANSACTION
    Order->>Order: Create Order (PENDING)
    Order->>Order: INSERT INTO outbox_events
    Order->>Order: COMMIT TRANSACTION
    
    Order->>Inventory: POST /inventory/reserve
    Inventory->>Inventory: BEGIN TRANSACTION
    Inventory->>Inventory: Reserve Stock
    Inventory->>Inventory: INSERT INTO outbox_events (stock.reserved)
    Inventory->>Inventory: COMMIT TRANSACTION
    Inventory-->>Order: Reservation Success
    Inventory->>Kafka: Publish stock.reserved
    Order->>Order: BEGIN TRANSACTION
    Order->>Order: Update Order (RESERVED)
    Order->>Order: INSERT INTO outbox_events
    Order->>Order: COMMIT TRANSACTION
    
    Order->>Payment: POST /payments/charge
    Payment->>Payment: Call Payment Gateway
    Payment->>Payment: Payment Failed
    Payment-->>Order: Payment Failed
    Payment->>Payment: BEGIN TRANSACTION
    Payment->>Payment: Record Failed Transaction
    Payment->>Payment: INSERT INTO outbox_events (payment.failed)
    Payment->>Payment: COMMIT TRANSACTION
    Payment->>Kafka: Publish payment.failed
    
    Note over Order: Saga Compensation Start
    Order->>Order: BEGIN TRANSACTION
    Order->>Order: Update Order (PAYMENT_FAILED)
    Order->>Order: INSERT INTO outbox_events (compensation.initiated)
    Order->>Order: COMMIT TRANSACTION
    
    Order->>Inventory: POST /inventory/release
    Note right of Inventory: Compensate Transaction
    Inventory->>Inventory: BEGIN TRANSACTION
    Inventory->>Inventory: Release Reserved Stock
    Inventory->>Inventory: INSERT INTO outbox_events (stock.released)
    Inventory->>Inventory: COMMIT TRANSACTION
    Inventory-->>Order: Release Success
    Inventory->>Kafka: Publish stock.released
    
    Order->>Order: BEGIN TRANSACTION
    Order->>Order: Update Order (CANCELLED)
    Order->>Order: INSERT INTO outbox_events (order.cancelled)
    Order->>Order: COMMIT TRANSACTION
    Order->>Kafka: Publish order.cancelled
    
    Order-->>Kong: Payment Failed Error
    Kong-->>Client: 400 Bad Request
    
    Kafka-->>Notification: Consume order.cancelled
    Notification->>Notification: Send Cancellation Email

    Note over Client,User: Failure Scenario - Insufficient Stock

    Client->>Kong: POST /api/v1/orders
    Kong->>Keycloak: Verify OIDC Token
    Keycloak-->>Kong: Token Valid
    Kong->>Order: Create Order Request
    Order->>Order: BEGIN TRANSACTION
    Order->>Order: Create Order (PENDING)
    Order->>Order: INSERT INTO outbox_events
    Order->>Order: COMMIT TRANSACTION
    
    Order->>Inventory: POST /inventory/reserve
    Inventory->>Inventory: Check Stock
    Inventory->>Inventory: Insufficient Stock
    Inventory-->>Order: Reservation Failed
    
    Order->>Order: BEGIN TRANSACTION
    Order->>Order: Update Order (CANCELLED)
    Order->>Order: INSERT INTO outbox_events (order.cancelled)
    Order->>Order: COMMIT TRANSACTION
    Order->>Kafka: Publish order.cancelled
    
    Order-->>Kong: Out of Stock Error
    Kong-->>Client: 400 Bad Request
    
    Kafka-->>Notification: Consume order.cancelled
    Notification->>Notification: Send Out of Stock Notification
```

## Saga Orchestration Pattern

### Authentication Flow

**Keycloak Integration**: All requests are authenticated through Keycloak SSO. Kong API Gateway validates OIDC tokens with Keycloak before forwarding requests to services. User Service only handles application data (addresses, wishlist, preferences), not authentication.

### Transactional Event Publishing

**Outbox Pattern**: All services use the Transactional Outbox pattern to guarantee event delivery:
- Order Service: Stores events in `orders.outbox_events` table
- Payment Service: Stores events in `payments.outbox_events` table  
- Inventory Service: Stores events in `inventory.outbox_events` table
- User Service: Stores events in `users.outbox_events` table

Each service runs an Outbox Poller (100-200ms interval) that:
1. Reads PENDING events from outbox table
2. Publishes to Kafka
3. Marks events as SENT
4. Retries FAILED events with exponential backoff

**Benefits**:
- Database writes and event publishing are atomic
- Events never lost due to Kafka downtime
- Exactly-once semantics with idempotent consumers
- Full audit trail of all events

### Order Service as Saga Orchestrator

```mermaid
stateDiagram-v2
    [*] --> OrderCreated: Create Order
    
    OrderCreated --> ReservingInventory: Start Saga
    
    ReservingInventory --> InventoryReserved: Success
    ReservingInventory --> CompensateOrder: Inventory Failed
    
    InventoryReserved --> ProcessingPayment: Continue Saga
    
    ProcessingPayment --> PaymentCompleted: Success
    ProcessingPayment --> CompensateInventory: Payment Failed
    
    PaymentCompleted --> OrderConfirmed: Complete Saga
    
    CompensateInventory --> OrderCancelled: Release Stock
    CompensateOrder --> OrderCancelled: Cancel Order
    
    OrderConfirmed --> [*]: Success
    OrderCancelled --> [*]: Failure

    note right of ReservingInventory
        Step 1: Reserve inventory
        Timeout: 30s
        Retry: 3 attempts
    end note

    note right of ProcessingPayment
        Step 2: Process payment
        Timeout: 60s
        Retry: 2 attempts
    end note

    note right of CompensateInventory
        Compensation: Release stock
        Timeout: 30s
        Retry: 5 attempts
    end note
```

## Saga State Machine

```yaml
saga_definition:
  name: CreateOrderSaga
  
  event_publishing:
    pattern: transactional_outbox
    polling_interval: 100ms
    retry_policy:
      max_attempts: 5
      backoff: exponential
    
  authentication:
    provider: keycloak
    token_validation: kong_oidc_plugin
    user_context: jwt_claims
  
  steps:
    - step: 1
      name: CreateOrder
      service: order-service
      action: create_order
      compensation: cancel_order
      timeout: 5s
      outbox_event: order.initiated
      
    - step: 2
      name: ReserveInventory
      service: inventory-service
      action: reserve_stock
      compensation: release_stock
      timeout: 30s
      retry:
        max_attempts: 3
        backoff: exponential
      outbox_event: stock.reserved
        
    - step: 3
      name: ProcessPayment
      service: payment-service
      action: charge_payment
      compensation: refund_payment
      timeout: 60s
      retry:
        max_attempts: 2
        backoff: exponential
      outbox_event: payment.completed
        
    - step: 4
      name: ConfirmOrder
      service: order-service
      action: confirm_order
      timeout: 5s
      outbox_event: order.created
      
  compensation_order: [3, 2, 1]  # Reverse order
  
  error_handling:
    on_timeout: compensate
    on_failure: compensate
    max_compensation_retries: 5
```

## Distributed Transaction Flow

### Data Flow Diagram

```mermaid
flowchart TD
    START[Client Request] --> VALIDATE{Validate Request}
    VALIDATE -->|Invalid| ERROR_RESPONSE[Return 400 Error]
    VALIDATE -->|Valid| CREATE_ORDER[Create Order - PENDING]
    
    CREATE_ORDER --> CHECK_USER{User Valid?}
    CHECK_USER -->|No| ERROR_RESPONSE
    CHECK_USER -->|Yes| RESERVE_INV[Reserve Inventory]
    
    RESERVE_INV --> INV_CHECK{Stock Available?}
    INV_CHECK -->|No| CANCEL_ORDER[Cancel Order]
    INV_CHECK -->|Yes| INV_RESERVED[Stock Reserved]
    
    INV_RESERVED --> UPDATE_ORDER1[Update Order - RESERVED]
    UPDATE_ORDER1 --> PROCESS_PAY[Process Payment]
    
    PROCESS_PAY --> PAY_CHECK{Payment Success?}
    PAY_CHECK -->|No| RELEASE_INV[Release Inventory]
    PAY_CHECK -->|Yes| PAY_SUCCESS[Payment Completed]
    
    RELEASE_INV --> CANCEL_ORDER
    CANCEL_ORDER --> PUBLISH_CANCEL[Publish order.cancelled]
    PUBLISH_CANCEL --> ERROR_RESPONSE
    
    PAY_SUCCESS --> UPDATE_ORDER2[Update Order - CONFIRMED]
    UPDATE_ORDER2 --> PUBLISH_SUCCESS[Publish order.created]
    PUBLISH_SUCCESS --> NOTIFY_CUSTOMER[Queue Notification]
    NOTIFY_CUSTOMER --> SUCCESS_RESPONSE[Return 201 Created]
    
    SUCCESS_RESPONSE --> END[End]
    ERROR_RESPONSE --> END

    style CREATE_ORDER fill:#9cf
    style INV_RESERVED fill:#9f9
    style PAY_SUCCESS fill:#9f9
    style UPDATE_ORDER2 fill:#9f9
    style RELEASE_INV fill:#f99
    style CANCEL_ORDER fill:#f99
```

## Event-Driven Order Processing

### Event Flow

```mermaid
graph LR
    subgraph "Order Service"
        ORDER_CREATE[Order Created<br/>Status: PENDING]
        ORDER_RESERVED[Order Reserved<br/>Status: RESERVED]
        ORDER_CONFIRM[Order Confirmed<br/>Status: CONFIRMED]
    end

    subgraph "Kafka Topics"
        TOPIC_ORDER[order-events]
        TOPIC_PAYMENT[payment-events]
        TOPIC_INVENTORY[inventory-events]
    end

    subgraph "Inventory Service"
        INV_LISTEN[Listen Events]
        INV_RESERVE[Reserve Stock]
        INV_RELEASE[Release Stock]
    end

    subgraph "Payment Service"
        PAY_PROCESS[Process Payment]
        PAY_RECORD[Record Transaction]
    end

    subgraph "Notification Service"
        NOTIFY_LISTEN[Listen Events]
        NOTIFY_EMAIL[Send Emails]
    end

    subgraph "Analytics Service"
        ANALYTICS_LISTEN[Listen Events]
        ANALYTICS_RECORD[Record Metrics]
    end

    ORDER_CREATE -->|Publish| TOPIC_ORDER
    TOPIC_ORDER -->|order.created| INV_LISTEN
    INV_LISTEN --> INV_RESERVE
    INV_RESERVE -->|Publish| TOPIC_INVENTORY
    TOPIC_INVENTORY -->|stock.reserved| ORDER_RESERVED
    
    ORDER_RESERVED --> PAY_PROCESS
    PAY_PROCESS --> PAY_RECORD
    PAY_RECORD -->|Publish| TOPIC_PAYMENT
    TOPIC_PAYMENT -->|payment.completed| ORDER_CONFIRM
    
    ORDER_CONFIRM -->|Publish| TOPIC_ORDER
    TOPIC_ORDER -->|order.confirmed| NOTIFY_LISTEN
    NOTIFY_LISTEN --> NOTIFY_EMAIL
    
    TOPIC_ORDER -->|All Events| ANALYTICS_LISTEN
    TOPIC_PAYMENT -->|All Events| ANALYTICS_LISTEN
    ANALYTICS_LISTEN --> ANALYTICS_RECORD

    style ORDER_CREATE fill:#9cf
    style ORDER_CONFIRM fill:#9f9
    style TOPIC_ORDER fill:#96f
    style TOPIC_PAYMENT fill:#96f
    style TOPIC_INVENTORY fill:#96f
```

## Compensation Logic

### Compensation Table

| Original Action | Compensation Action | Service | Retry Logic |
|----------------|-------------------|---------|-------------|
| Reserve Inventory | Release Inventory | Inventory Service | 5 retries, exponential backoff |
| Charge Payment | Refund Payment | Payment Service | 3 retries, exponential backoff |
| Create Order | Cancel Order | Order Service | No retry (idempotent) |
| Lock Stock | Unlock Stock | Inventory Service | 5 retries |
| Deduct Balance | Credit Balance | Payment Service | 3 retries |

### Compensation Flow

```mermaid
sequenceDiagram
    participant Order as Order Service
    participant Inventory as Inventory Service
    participant Payment as Payment Service
    participant DB as Order Database
    participant Outbox as Outbox Table
    participant Kafka

    Note over Order,Kafka: Payment Failure Compensation

    Order->>DB: Get Order State
    DB-->>Order: Order State (RESERVED)
    
    Order->>Order: Start Compensation
    Order->>DB: BEGIN TRANSACTION
    Order->>DB: Update Order (COMPENSATING)
    Order->>Outbox: INSERT outbox_event (compensation.initiated)
    Order->>DB: COMMIT TRANSACTION
    
    Order->>Payment: POST /payments/refund
    Payment->>Payment: Check if payment exists
    alt Payment Exists
        Payment->>DB: BEGIN TRANSACTION
        Payment->>Payment: Issue Refund
        Payment->>Outbox: INSERT outbox_event (payment.refunded)
        Payment->>DB: COMMIT TRANSACTION
        Payment-->>Order: Refund Success
        Note right of Payment: Outbox poller publishes event
        Payment->>Kafka: Publish payment.refunded
    else No Payment
        Payment-->>Order: No Action Needed
    end
    
    Order->>Inventory: POST /inventory/release
    Inventory->>Inventory: Find Reservation
    Inventory->>DB: BEGIN TRANSACTION
    Inventory->>Inventory: Release Stock
    Inventory->>Inventory: Update Available Quantity
    Inventory->>Outbox: INSERT outbox_event (stock.released)
    Inventory->>DB: COMMIT TRANSACTION
    Inventory-->>Order: Release Success
    Note right of Inventory: Guaranteed event delivery
    Inventory->>Kafka: Publish stock.released
    
    Order->>DB: BEGIN TRANSACTION
    Order->>DB: Update Order (CANCELLED)
    Order->>Outbox: INSERT outbox_event (order.cancelled)
    Order->>DB: COMMIT TRANSACTION
    Order->>Kafka: Publish order.cancelled
    
    Note over Order,Kafka: Compensation Complete - All events in outbox
```

## Idempotency Handling

```yaml
idempotency:
  strategy: request_id_based
  
  order_service:
    create_order:
      key: "order:create:{user_id}:{cart_id}"
      ttl: 24h
      behavior: return_existing_order
      
  payment_service:
    charge_payment:
      key: "payment:charge:{order_id}"
      ttl: 72h
      behavior: return_existing_transaction
      
  inventory_service:
    reserve_stock:
      key: "inventory:reserve:{order_id}:{product_id}"
      ttl: 1h
      behavior: return_existing_reservation
      
  implementation:
    - client_sends: "X-Idempotency-Key: {uuid}"
    - server_checks: redis_cache
    - if_exists: return_cached_response
    - if_new: process_and_cache
```

## Timeout & Retry Configuration

```yaml
timeouts:
  order_service:
    create_order: 5s
    confirm_order: 5s
    cancel_order: 10s
    
  inventory_service:
    reserve_stock: 30s
    release_stock: 30s
    check_stock: 5s
    
  payment_service:
    charge_payment: 60s
    refund_payment: 60s
    verify_payment: 10s

retries:
  inventory_service:
    reserve_stock:
      max_attempts: 3
      backoff: exponential
      initial_delay: 1s
      max_delay: 10s
      
  payment_service:
    charge_payment:
      max_attempts: 2
      backoff: exponential
      initial_delay: 2s
      max_delay: 8s
      
  compensation:
    max_attempts: 5
    backoff: exponential
    initial_delay: 1s
    max_delay: 30s
```

## Circuit Breaker Configuration

```yaml
circuit_breaker:
  order_to_payment:
    failure_threshold: 5
    success_threshold: 3
    timeout: 60s
    half_open_requests: 2
    fallback: queue_for_later_processing
    
  order_to_inventory:
    failure_threshold: 5
    success_threshold: 3
    timeout: 30s
    half_open_requests: 3
    fallback: return_estimated_stock
    
  states:
    - closed: normal_operation
    - open: reject_requests
    - half_open: test_recovery
```

## Saga Orchestrator Implementation Pattern

```go
// Pseudo-code for Saga Orchestrator

type SagaOrchestrator struct {
    steps []SagaStep
    compensations []Compensation
}

func (s *SagaOrchestrator) Execute(ctx context.Context, order Order) error {
    executedSteps := []int{}
    
    for i, step := range s.steps {
        err := step.Execute(ctx, order)
        if err != nil {
            // Start compensation in reverse order
            return s.Compensate(ctx, order, executedSteps)
        }
        executedSteps = append(executedSteps, i)
    }
    
    return nil
}

func (s *SagaOrchestrator) Compensate(ctx context.Context, order Order, executedSteps []int) error {
    // Execute compensations in reverse order
    for i := len(executedSteps) - 1; i >= 0; i-- {
        stepIndex := executedSteps[i]
        compensation := s.compensations[stepIndex]
        
        err := compensation.Execute(ctx, order)
        if err != nil {
            // Log error, retry with exponential backoff
            // Eventually move to dead letter queue
        }
    }
    
    return errors.New("saga compensation completed")
}
```

## Monitoring & Alerting

```yaml
saga_monitoring:
  metrics:
    - saga_success_rate
    - saga_duration
    - compensation_rate
    - step_failure_rate
    
  alerts:
    - name: high_compensation_rate
      condition: compensation_rate > 5%
      severity: critical
      
    - name: saga_timeout
      condition: saga_duration > 120s
      severity: warning
      
    - name: inventory_service_down
      condition: inventory_failure_rate > 50%
      severity: critical
```
