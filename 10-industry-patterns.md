# Industry-Standard Patterns & Best Practices

Enterprise-grade patterns and practices for building production-ready microservices e-commerce platform.

## Core Architectural Patterns

### 1. Microservices Patterns

```mermaid
graph TB
    subgraph "Decomposition Patterns"
        DDD[Domain-Driven Design<br/>Bounded Contexts]
        SRP[Single Responsibility<br/>Per Service]
        SIZE[Service Size<br/>Two Pizza Rule]
    end

    subgraph "Integration Patterns"
        API_GATEWAY[API Gateway Pattern]
        BFF[Backend for Frontend]
        SERVICE_MESH[Service Mesh Pattern]
        SIDECAR[Sidecar Pattern]
    end

    subgraph "Data Patterns"
        DB_PER_SERVICE[Database per Service]
        SAGA[Saga Pattern]
        CQRS[CQRS Pattern]
        EVENT_SOURCING[Event Sourcing]
        OUTBOX[Transactional Outbox]
    end

    subgraph "Observability Patterns"
        DISTRIBUTED_TRACE[Distributed Tracing]
        LOG_AGGREGATION[Log Aggregation]
        HEALTH_CHECK[Health Check API]
        METRICS[Application Metrics]
    end

    subgraph "Deployment Patterns"
        BLUE_GREEN[Blue-Green Deployment]
        CANARY[Canary Release]
        FEATURE_FLAGS[Feature Flags]
        MULTI_TENANCY[Multi-tenancy]
    end

    subgraph "Reliability Patterns"
        CIRCUIT_BREAKER[Circuit Breaker]
        RETRY[Retry Pattern]
        TIMEOUT[Timeout Pattern]
        BULKHEAD[Bulkhead Pattern]
        RATE_LIMIT[Rate Limiting]
    end
```

## Pattern Implementation Details

### 1. Domain-Driven Design (DDD)

```yaml
pattern: Domain-Driven Design
category: Decomposition
usage: All services

bounded_contexts:
  - user_management:
      aggregates:
        - User
        - Address
        - Wishlist
      entities:
        - User
        - Address
      value_objects:
        - Email
        - Password
      repositories:
        - UserRepository
      
  - product_catalog:
      aggregates:
        - Product
        - Category
      entities:
        - Product
        - Category
        - ProductVariant
      value_objects:
        - SKU
        - Price
        - Money
      
  - order_management:
      aggregates:
        - Order
        - OrderItem
      entities:
        - Order
        - OrderItem
        - ShippingInfo
      value_objects:
        - OrderStatus
        - ShippingAddress
      
  - payment_processing:
      aggregates:
        - Payment
        - Transaction
      entities:
        - Payment
        - Transaction
        - PaymentMethod
      value_objects:
        - Amount
        - TransactionStatus

ubiquitous_language:
  order_domain:
    - "Order is placed"
    - "Order is confirmed"
    - "Order is shipped"
    - "Order is delivered"
  payment_domain:
    - "Payment is authorized"
    - "Payment is captured"
    - "Payment is refunded"

implementation:
  structure: |
    service/
    ├── domain/
    │   ├── aggregates/
    │   ├── entities/
    │   ├── value_objects/
    │   ├── repositories/
    │   └── services/
    ├── application/
    │   ├── commands/
    │   ├── queries/
    │   └── handlers/
    ├── infrastructure/
    │   ├── persistence/
    │   ├── messaging/
    │   └── http/
    └── interfaces/
        └── api/
```

### 2. API Gateway Pattern

```yaml
pattern: API Gateway
category: Integration
implementation: Kong API Gateway

responsibilities:
  - Single entry point for clients
  - Request routing to microservices
  - Authentication and authorization
  - Rate limiting and throttling
  - Request/response transformation
  - Protocol translation (REST to gRPC)
  - SSL termination
  - Load balancing
  - Caching
  - API versioning

benefits:
  - Simplified client code
  - Reduced round trips
  - Centralized security
  - Simplified monitoring
  - Protocol flexibility

anti_patterns:
  - Fat gateway with business logic
  - Tight coupling to services
  - Single point of failure (mitigate with HA)

configuration:
  routes:
    - path: /api/v1/users/*
      service: user-service
      strip_path: false
      plugins:
        - jwt-auth
        - rate-limiting:
            minute: 60
        - cors
        
    - path: /api/v1/products/*
      service: product-service
      plugins:
        - rate-limiting:
            minute: 300
        - cache:
            ttl: 300
        
    - path: /api/v1/orders/*
      service: order-service
      plugins:
        - jwt-auth
        - request-validator
        - rate-limiting:
            minute: 30

  plugins:
    - name: jwt-auth
      config:
        secret_is_base64: false
        claims_to_verify: [exp]
        
    - name: rate-limiting
      config:
        policy: redis
        redis_host: redis.data
        fault_tolerant: true
        
    - name: request-transformer
      config:
        add:
          headers:
            - "X-Request-ID:$(uuid)"
```

### 3. Saga Pattern (Distributed Transactions)

```yaml
pattern: Saga Pattern - Orchestration
category: Data Management
usage: Order Service

saga_definition:
  name: CreateOrderSaga
  type: orchestration  # vs choreography
  coordinator: Order Service
  
  participants:
    - Order Service
    - Inventory Service
    - Payment Service
    - Notification Service
  
  steps:
    - step: 1
      name: CreateOrder
      service: order-service
      action: createOrder
      compensation: cancelOrder
      timeout: 5s
      
    - step: 2
      name: ReserveInventory
      service: inventory-service
      action: reserveStock
      compensation: releaseStock
      timeout: 30s
      retry_policy:
        max_attempts: 3
        backoff: exponential
        
    - step: 3
      name: ProcessPayment
      service: payment-service
      action: chargePayment
      compensation: refundPayment
      timeout: 60s
      retry_policy:
        max_attempts: 2
        backoff: exponential
        
    - step: 4
      name: ConfirmOrder
      service: order-service
      action: confirmOrder
      timeout: 5s
  
  compensation_order: [3, 2, 1]  # Reverse
  
  state_machine: |
    PENDING -> RESERVING_INVENTORY
    RESERVING_INVENTORY -> INVENTORY_RESERVED | COMPENSATING
    INVENTORY_RESERVED -> PROCESSING_PAYMENT
    PROCESSING_PAYMENT -> PAYMENT_COMPLETED | COMPENSATING
    PAYMENT_COMPLETED -> CONFIRMED
    COMPENSATING -> CANCELLED

implementation:
  persistence:
    table: saga_instances
    columns:
      - saga_id (UUID)
      - saga_type (string)
      - current_step (int)
      - status (enum)
      - payload (json)
      - created_at
      - updated_at
      
  monitoring:
    metrics:
      - saga_duration_seconds
      - saga_step_duration_seconds
      - saga_success_total
      - saga_failure_total
      - saga_compensation_total
```

### 4. CQRS (Command Query Responsibility Segregation)

```yaml
pattern: CQRS
category: Data Management
usage: Order Service, Product Service

separation:
  commands:
    responsibility: Write operations
    model: Optimized for writes
    database: MySQL (ACID transactions)
    examples:
      - CreateOrder
      - UpdateProduct
      - CancelOrder
      
  queries:
    responsibility: Read operations
    model: Optimized for reads
    database: MongoDB (denormalized views)
    cache: Redis (frequently accessed)
    examples:
      - GetOrderById
      - ListUserOrders
      - SearchProducts

implementation:
  command_side:
    structure: |
      commands/
      ├── CreateOrderCommand.go
      ├── UpdateProductCommand.go
      └── handlers/
          ├── CreateOrderHandler.go
          └── UpdateProductHandler.go
    
    flow: |
      Client -> API -> Command Handler
               -> Validate Command
               -> Execute Business Logic
               -> Persist to Write DB
               -> Publish Event
               
  query_side:
    structure: |
      queries/
      ├── GetOrderQuery.go
      ├── ListOrdersQuery.go
      └── handlers/
          ├── GetOrderHandler.go
          └── ListOrdersHandler.go
    
    flow: |
      Client -> API -> Query Handler
               -> Check Cache
               -> Query Read DB
               -> Return Projection

  synchronization:
    method: Event-driven
    events:
      - OrderCreated -> Update read model
      - OrderUpdated -> Update read model
      - OrderCancelled -> Update read model
    
    eventual_consistency:
      acceptable_lag: <1s
      monitoring: true

benefits:
  - Scalability: Scale read and write independently
  - Performance: Optimize models separately
  - Flexibility: Different databases for different needs
  - Security: Separate access controls
```

### 5. Circuit Breaker Pattern

```yaml
pattern: Circuit Breaker
category: Reliability
usage: All external service calls

states:
  - CLOSED:
      behavior: Requests pass through
      transition: Open after failure threshold
      
  - OPEN:
      behavior: Requests fail immediately
      transition: Half-open after timeout
      fallback: Return cached data or default
      
  - HALF_OPEN:
      behavior: Limited test requests
      transition: Closed if success, Open if fail

configuration:
  order_to_payment:
    failure_threshold: 5
    success_threshold: 3
    timeout: 60s
    half_open_requests: 2
    fallback: queue_for_retry
    
  order_to_inventory:
    failure_threshold: 5
    success_threshold: 3
    timeout: 30s
    half_open_requests: 3
    fallback: check_cache_stock

implementation:
  go_example: |
    type CircuitBreaker struct {
        maxFailures  int
        timeout      time.Duration
        state        State
        failures     int
        lastFailTime time.Time
        mutex        sync.Mutex
    }
    
    func (cb *CircuitBreaker) Call(fn func() error) error {
        if cb.state == Open {
            if time.Since(cb.lastFailTime) > cb.timeout {
                cb.state = HalfOpen
            } else {
                return ErrCircuitOpen
            }
        }
        
        err := fn()
        
        if err != nil {
            cb.recordFailure()
        } else {
            cb.recordSuccess()
        }
        
        return err
    }

monitoring:
  metrics:
    - circuit_breaker_state{service="order",target="payment"}
    - circuit_breaker_failures_total
    - circuit_breaker_success_total
    
  alerts:
    - name: CircuitBreakerOpen
      condition: circuit_breaker_state == "open"
      duration: 5m
      severity: critical
```

### 6. Retry Pattern with Exponential Backoff

```yaml
pattern: Retry with Exponential Backoff
category: Reliability
usage: All transient failure scenarios

configuration:
  network_requests:
    max_attempts: 3
    initial_delay: 1s
    max_delay: 30s
    multiplier: 2
    jitter: true
    retryable_errors:
      - connection_timeout
      - connection_refused
      - service_unavailable
      
  kafka_publish:
    max_attempts: 5
    initial_delay: 100ms
    max_delay: 10s
    multiplier: 2
    
  database_queries:
    max_attempts: 2
    initial_delay: 500ms
    retryable_errors:
      - deadlock
      - lock_timeout

implementation:
  go_example: |
    type RetryConfig struct {
        MaxAttempts   int
        InitialDelay  time.Duration
        MaxDelay      time.Duration
        Multiplier    float64
        Jitter        bool
    }
    
    func RetryWithBackoff(fn func() error, cfg RetryConfig) error {
        var err error
        delay := cfg.InitialDelay
        
        for attempt := 1; attempt <= cfg.MaxAttempts; attempt++ {
            err = fn()
            if err == nil {
                return nil
            }
            
            if attempt < cfg.MaxAttempts {
                if cfg.Jitter {
                    delay = addJitter(delay)
                }
                time.Sleep(delay)
                delay = time.Duration(float64(delay) * cfg.Multiplier)
                if delay > cfg.MaxDelay {
                    delay = cfg.MaxDelay
                }
            }
        }
        return err
    }

best_practices:
  - Use idempotency keys for retries
  - Set maximum retry limits
  - Add jitter to prevent thundering herd
  - Log retry attempts for debugging
  - Implement circuit breaker alongside retries
```

### 7. Bulkhead Pattern

```yaml
pattern: Bulkhead Pattern
category: Reliability
usage: Resource isolation

concept: |
  Isolate resources into pools to prevent cascading failures.
  If one pool is exhausted, others continue to function.

implementation:
  connection_pools:
    database:
      user_db_pool:
        max_connections: 50
        min_idle: 10
        isolated: true
        
      product_db_pool:
        max_connections: 100
        min_idle: 20
        isolated: true
        
    http_clients:
      payment_gateway_pool:
        max_concurrent: 20
        queue_size: 100
        timeout: 60s
        
      inventory_service_pool:
        max_concurrent: 50
        queue_size: 200
        timeout: 30s
  
  thread_pools:
    api_requests:
      core_pool_size: 50
      max_pool_size: 200
      queue_capacity: 500
      
    background_jobs:
      core_pool_size: 10
      max_pool_size: 50
      queue_capacity: 1000

kubernetes_implementation:
  resource_limits:
    order_service:
      requests:
        cpu: "500m"
        memory: "512Mi"
      limits:
        cpu: "2000m"
        memory: "2Gi"
        
  network_policies:
    - from: order-service
      to: payment-service
      max_connections: 20
```

### 8. Event-Driven Architecture

```yaml
pattern: Event-Driven Architecture
category: Integration
implementation: Kafka + Outbox Pattern

event_types:
  domain_events:
    description: Business events that happened
    examples:
      - OrderCreated
      - PaymentCompleted
      - UserRegistered
    characteristics:
      - immutable
      - past_tense
      - business_meaningful
      
  integration_events:
    description: Events for inter-service communication
    examples:
      - StockReserved
      - PriceUpdated
    characteristics:
      - cross_service
      - eventual_consistency
      
  notification_events:
    description: Events triggering notifications
    examples:
      - SendOrderConfirmationEmail
      - SendLowStockAlert

event_schema:
  standard_fields:
    - event_id: UUID
    - event_type: string
    - aggregate_id: string
    - aggregate_type: string
    - timestamp: ISO8601
    - version: int
    - correlation_id: UUID
    - causation_id: UUID
    - metadata: object
    - payload: object

  example: |
    {
      "event_id": "550e8400-e29b-41d4-a716-446655440000",
      "event_type": "order.created",
      "aggregate_id": "order-12345",
      "aggregate_type": "order",
      "timestamp": "2026-01-09T10:30:45.123Z",
      "version": 1,
      "correlation_id": "req-abc123",
      "causation_id": "cart-xyz789",
      "metadata": {
        "user_agent": "Mozilla/5.0...",
        "ip_address": "192.168.1.1"
      },
      "payload": {
        "order_id": "order-12345",
        "user_id": "user-67890",
        "total": 299.99,
        "currency": "USD",
        "items": [...]
      }
    }

event_handling:
  at_least_once_delivery:
    - Use Kafka consumer offsets
    - Implement idempotent consumers
    - Store processed event IDs
    
  ordering_guarantees:
    - Use partition keys (user_id, order_id)
    - Single consumer per partition
    - Sequential processing within partition
    
  error_handling:
    - Retry with exponential backoff
    - Dead letter queue for poison messages
    - Alert on processing failures
```

### 9. Cache-Aside Pattern

```yaml
pattern: Cache-Aside (Lazy Loading)
category: Data Management
implementation: Redis

strategy:
  read_flow: |
    1. Check cache
    2. If hit: return cached data
    3. If miss: query database
    4. Store in cache
    5. Return data
    
  write_flow: |
    1. Update database
    2. Invalidate cache
    3. Next read will repopulate

configuration:
  product_cache:
    key_pattern: "product:{id}"
    ttl: 3600  # 1 hour
    invalidate_on:
      - product.updated
      - product.deleted
      - stock.changed
      
  user_cache:
    key_pattern: "user:{id}"
    ttl: 1800  # 30 minutes
    invalidate_on:
      - user.updated
      - user.deleted
      
  cart_cache:
    key_pattern: "cart:{user_id}"
    ttl: 604800  # 7 days
    invalidate_on:
      - cart.updated
      - order.created

cache_warming:
  popular_products:
    schedule: "0 */6 * * *"  # Every 6 hours
    query: "SELECT * FROM products ORDER BY views DESC LIMIT 1000"
    
  featured_products:
    schedule: "0 0 * * *"  # Daily
    query: "SELECT * FROM products WHERE featured = true"

cache_stampede_prevention:
  technique: probabilistic_early_expiration
  formula: |
    expiry_time = TTL * (1 - (current_time - creation_time) / TTL) * log(random())
    if current_time >= expiry_time:
        refresh_cache()
```

### 10. API Versioning Strategy

```yaml
pattern: API Versioning
category: API Design
strategy: URL Path Versioning

versioning_approach:
  url_path:
    format: "/api/v{version}/{resource}"
    examples:
      - /api/v1/users
      - /api/v2/users
      - /api/v1/products
    
    benefits:
      - Clear and explicit
      - Easy to route
      - Cacheable
      - Browser-friendly

version_lifecycle:
  v1:
    status: deprecated
    sunset_date: "2026-12-31"
    migration_guide: "https://docs.example.com/migration/v1-to-v2"
    
  v2:
    status: current
    released: "2026-01-01"
    
  v3:
    status: beta
    released: "2026-06-01"

backward_compatibility:
  breaking_changes:
    - Removing fields
    - Changing field types
    - Changing authentication
    - Removing endpoints
    
  non_breaking_changes:
    - Adding new fields
    - Adding new endpoints
    - Adding optional parameters
    - Deprecating fields (with notice)

deprecation_policy:
  notice_period: 12 months
  communication:
    - API response headers: "Sunset: Sat, 31 Dec 2026 23:59:59 GMT"
    - Email notifications
    - Documentation updates
    - Deprecation warnings in response
```

## Industry Best Practices Summary

### 1. The 12-Factor App Methodology

```yaml
twelve_factors:
  1_codebase: One codebase per service in Git
  2_dependencies: Explicit dependency declaration
  3_config: Store config in environment variables
  4_backing_services: Treat databases as attached resources
  5_build_release_run: Strict separation of build and run
  6_processes: Execute as stateless processes
  7_port_binding: Export services via port binding
  8_concurrency: Scale out via process model
  9_disposability: Fast startup and graceful shutdown
  10_dev_prod_parity: Keep dev, staging, prod similar
  11_logs: Treat logs as event streams
  12_admin_processes: Run admin tasks as one-off processes
```

### 2. Production Readiness Checklist

```yaml
production_readiness:
  observability:
    - [ ] Health check endpoints
    - [ ] Readiness probes
    - [ ] Metrics exposed
    - [ ] Distributed tracing
    - [ ] Structured logging
    - [ ] Error tracking
    
  reliability:
    - [ ] Circuit breakers implemented
    - [ ] Retry logic with backoff
    - [ ] Timeouts configured
    - [ ] Graceful degradation
    - [ ] Rate limiting
    - [ ] Bulkhead isolation
    
  security:
    - [ ] Authentication implemented
    - [ ] Authorization checks
    - [ ] Input validation
    - [ ] SQL injection prevention
    - [ ] XSS prevention
    - [ ] CSRF protection
    - [ ] Secrets in vault
    - [ ] TLS encryption
    
  scalability:
    - [ ] Horizontal scaling tested
    - [ ] Database connection pooling
    - [ ] Caching strategy
    - [ ] Async processing
    - [ ] Load testing completed
    
  operational:
    - [ ] CI/CD pipeline
    - [ ] Automated tests (>80% coverage)
    - [ ] Documentation complete
    - [ ] Runbooks created
    - [ ] Disaster recovery plan
    - [ ] Backup strategy
    - [ ] Monitoring alerts
```

### 3. SRE Principles

```yaml
sre_principles:
  slo_definition:
    availability: 99.9%  # 43.8 minutes downtime/month
    latency_p95: <200ms
    latency_p99: <500ms
    error_rate: <0.1%
    
  error_budget:
    calculation: (1 - SLO) * 100
    example: (1 - 0.999) * 100 = 0.1%
    policy: Stop releases if budget exhausted
    
  toil_reduction:
    goal: <50% time on toil
    automation_targets:
      - Deployment
      - Scaling
      - Incident response
      - Capacity planning
      
  incident_management:
    severity_levels:
      - SEV1: Service down, immediate response
      - SEV2: Major feature impaired
      - SEV3: Minor issues
    on_call_rotation: true
    postmortem_required: SEV1 and SEV2
```
