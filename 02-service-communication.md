# Service Communication Patterns

This diagram shows synchronous (REST) and asynchronous (Kafka events) communication between services.

```mermaid
graph LR
    subgraph "Client Requests"
        CLIENT[Client/Frontend]
    end

    subgraph "API Gateway"
        KONG[Kong Gateway]
    end

    subgraph "Synchronous Communication - REST/HTTP"
        KEYCLOAK[Keycloak<br/>Identity Provider]
        USER[User Service<br/>Lightweight]
        PRODUCT[Product Service]
        CART[Cart Service]
        ORDER[Order Service]
        PAYMENT[Payment Service]
        INVENTORY[Inventory Service]
        SEARCH[Search Service]
        REPORTING[Reporting Service]
    end

    subgraph "Data Infrastructure"
        CLICKHOUSE[(ClickHouse<br/>OLAP)]
        MINIO[(MinIO<br/>S3 Storage)]
        REDIS[(Redis<br/>Cache)]
        FLINK[Apache Flink<br/>CDC Pipeline]
    end

    subgraph "Event Bus - Kafka Topics"
        TOPIC_ORDER[order-events<br/>- order.created<br/>- order.updated<br/>- order.cancelled]
        TOPIC_PAYMENT[payment-events<br/>- payment.initiated<br/>- payment.completed<br/>- payment.failed]
        TOPIC_INVENTORY[inventory-events<br/>- stock.updated<br/>- stock.low<br/>- stock.reserved]
        TOPIC_USER[user-events<br/>- user.registered<br/>- user.updated]
        TOPIC_NOTIFY[notification-events<br/>- email.send<br/>- sms.send]
        TOPIC_REPORTING[reporting-events<br/>- report.generated<br/>- report.scheduled]
        TOPIC_ANALYTICS[analytics-events<br/>- cart.viewed<br/>- product.viewed]
    end

    subgraph "Event Consumers"
        NOTIFY[Notification Service]
        ANALYTICS[Analytics Service]
        RECOMMEND[Recommendation Service]
        REPORTING_CONSUMER[Reporting CDC Consumer]
    end

    %% Client to Gateway
    CLIENT -->|HTTPS| KONG
    
    %% Keycloak auth flow
    CLIENT -.->|Login/Register| KEYCLOAK
    KONG -.->|Verify OIDC Token| KEYCLOAK

    %% Gateway to Services (Sync)
    KONG -->|REST| USER
    KONG -->|REST| PRODUCT
    KONG -->|REST| CART
    KONG -->|REST| ORDER
    KONG -->|REST| SEARCH
    KONG -->|REST| REPORTING

    %% Reporting Service connections
    REPORTING -.->|Query OLAP| CLICKHOUSE
    REPORTING -.->|Store Reports| MINIO
    REPORTING -.->|Cache Results| REDIS
    
    %% CDC Pipeline (Flink)
    ORDER -.->|CDC| FLINK
    PAYMENT -.->|CDC| FLINK
    USER -.->|CDC| FLINK
    PRODUCT -.->|CDC| FLINK
    FLINK -.->|Sync| CLICKHOUSE

    %% Service to Service (Sync)
    CART -.->|GET /products/:id| PRODUCT
    CART -.->|GET /users/:id| USER
    ORDER -.->|POST /reserve| INVENTORY
    ORDER -.->|POST /charge| PAYMENT
    SEARCH -.->|Query| PRODUCT

    %% Services publishing to Kafka
    ORDER ==>|Publish| TOPIC_ORDER
    PAYMENT ==>|Publish| TOPIC_PAYMENT
    INVENTORY ==>|Publish| TOPIC_INVENTORY
    USER ==>|Publish| TOPIC_USER

    %% Kafka to Consumers
    TOPIC_ORDER ==>|Subscribe| NOTIFY
    TOPIC_ORDER ==>|Subscribe| ANALYTICS
    TOPIC_ORDER ==>|Subscribe| INVENTORY
    
    TOPIC_PAYMENT ==>|Subscribe| NOTIFY
    TOPIC_PAYMENT ==>|Subscribe| ANALYTICS
    TOPIC_PAYMENT ==>|Subscribe| ORDER
    
    TOPIC_INVENTORY ==>|Subscribe| NOTIFY
    TOPIC_INVENTORY ==>|Subscribe| ANALYTICS
    
    TOPIC_USER ==>|Subscribe| NOTIFY
    TOPIC_USER ==>|Subscribe| RECOMMEND
    
    %% Analytics events
    ANALYTICS ==>|Publish| TOPIC_ANALYTICS
    TOPIC_ANALYTICS ==>|Subscribe| REPORTING_CONSUMER
    
    %% Reporting events
    REPORTING ==>|Publish| TOPIC_REPORTING

    %% Notification to External
    NOTIFY -.->|Trigger| TOPIC_NOTIFY

    style KONG fill:#f96,stroke:#333,stroke-width:3px
    style TOPIC_ORDER fill:#96f,stroke:#333,stroke-width:2px
    style TOPIC_PAYMENT fill:#96f,stroke:#333,stroke-width:2px
    style TOPIC_INVENTORY fill:#96f,stroke:#333,stroke-width:2px
    style TOPIC_USER fill:#96f,stroke:#333,stroke-width:2px
```

## Communication Matrix

### Synchronous (REST/gRPC)

| Source Service | Target Service | Method | Purpose |
|---------------|---------------|--------|---------|
| Client | Keycloak | POST /auth/realms/ecommerce/protocol/openid-connect/token | Authentication |
| Kong | Keycloak | POST /auth/realms/ecommerce/protocol/openid-connect/token/introspect | Token validation |
| Cart | Product | GET /products/:id | Get product details |
| Cart | User | GET /users/:id/addresses | Get shipping addresses |
| Order | Inventory | POST /inventory/reserve | Reserve stock |
| Order | Payment | POST /payments/charge | Process payment |
| Order | User | GET /users/:id/addresses | Get shipping address |
| Search | Product | Query | Sync product data |
| Recommendation | Product | GET /products | Get product details |
| Admin | All Services | Various | Management operations |
| Reporting | ClickHouse | SQL Query | OLAP analytics queries |
| Reporting | MinIO | PUT /reports/* | Store generated reports |
| Reporting | Redis | GET/SET | Cache query results |
| Flink CDC | MySQL/MongoDB | Debezium | Change data capture |
| Flink CDC | ClickHouse | INSERT | Real-time data sync |

### Asynchronous (Kafka Events)

#### Order Events Topic
```json
{
  "topic": "order-events",
  "events": [
    {
      "type": "order.created",
      "publishers": ["Order Service"],
      "subscribers": ["Inventory Service", "Notification Service", "Analytics Service"]
    },
    {
      "type": "order.completed",
      "publishers": ["Order Service"],
      "subscribers": ["Notification Service", "Analytics Service", "Recommendation Service"]
    },
    {
      "type": "order.cancelled",
      "publishers": ["Order Service"],
      "subscribers": ["Inventory Service", "Payment Service", "Notification Service"]
    }
  ]
}
```

#### Payment Events Topic
```json
{
  "topic": "payment-events",
  "events": [
    {
      "type": "payment.completed",
      "publishers": ["Payment Service"],
      "subscribers": ["Order Service", "Notification Service", "Analytics Service"]
    },
    {
      "type": "payment.failed",
      "publishers": ["Payment Service"],
      "subscribers": ["Order Service", "Notification Service"]
    },
    {
      "type": "payment.refunded",
      "publishers": ["Payment Service"],
      "subscribers": ["Order Service", "Notification Service", "Analytics Service"]
    }
  ]
}
```

#### Inventory Events Topic
```json
{
  "topic": "inventory-events",
  "events": [
    {
      "type": "stock.reserved",
      "publishers": ["Inventory Service"],
      "subscribers": ["Order Service", "Analytics Service"]
    },
    {
      "type": "stock.released",
      "publishers": ["Inventory Service"],
      "subscribers": ["Order Service"]
    },
    {
      "type": "stock.low",
      "publishers": ["Inventory Service"],
      "subscribers": ["Notification Service", "Admin Service"]
    }
  ]
}
```

#### User Events Topic
```json
{
  "topic": "user-events",
  "events": [
    {
      "type": "user.registered",
      "publishers": ["Keycloak (via webhook)", "User Service (profile created)"],
      "subscribers": ["Notification Service", "Recommendation Service", "Analytics Service"],
      "note": "Keycloak publishes after registration, User Service creates app profile"
    },
    {
      "type": "user.profile_updated",
      "publishers": ["User Service"],
      "subscribers": ["Recommendation Service"],
      "note": "Application data only (addresses, preferences, loyalty)"
    }
  ]
}
```

#### Reporting Events Topic
```json
{
  "topic": "reporting-events",
  "events": [
    {
      "type": "report.generated",
      "publishers": ["Reporting Service"],
      "subscribers": ["Notification Service", "Admin Service"],
      "payload": {
        "report_id": "uuid",
        "report_type": "sales|products|users",
        "format": "pdf|excel|csv",
        "url": "minio://reports/path",
        "generated_at": "timestamp"
      }
    },
    {
      "type": "report.scheduled",
      "publishers": ["Reporting Service"],
      "subscribers": ["Admin Service"]
    }
  ]
}
```

#### Analytics Events Topic
```json
{
  "topic": "analytics-events",
  "events": [
    {
      "type": "product.viewed",
      "publishers": ["Product Service"],
      "subscribers": ["Analytics Service", "Recommendation Service"]
    },
    {
      "type": "cart.viewed",
      "publishers": ["Cart Service"],
      "subscribers": ["Analytics Service", "Recommendation Service"]
    },
    {
      "type": "search.performed",
      "publishers": ["Search Service"],
      "subscribers": ["Analytics Service", "Recommendation Service"]
    }
  ]
}
```

## API Gateway Routing Rules

```yaml
routes:
  # Keycloak (Public - no auth required)
  - path: /auth/*
    service: keycloak
    methods: [POST, GET]
    plugins: [cors, rate-limiting]
    strip_path: false
    
  # User Service (Lightweight - addresses, wishlist, preferences)
  - path: /api/v1/users/*
    service: user-service
    methods: [GET, PUT, DELETE, POST]
    plugins: [oidc, rate-limiting]
    note: "No auth endpoints - handled by Keycloak"
    
  # Product Service
  - path: /api/v1/products/*
    service: product-service
    methods: [GET, POST, PUT, DELETE]
    plugins: [rate-limiting, cors]
    
  # Search Service
  - path: /api/v1/search/*
    service: search-service
    methods: [GET]
    plugins: [rate-limiting, cache]
    
  # Cart Service
  - path: /api/v1/cart/*
    service: cart-service
    methods: [GET, POST, PUT, DELETE]
    plugins: [oidc, rate-limiting]
    
  # Order Service
  - path: /api/v1/orders/*
    service: order-service
    methods: [GET, POST, PUT]
    plugins: [oidc, rate-limiting]
    
  # Payment Service
  - path: /api/v1/payments/*
    service: payment-service
    methods: [POST]
    plugins: [oidc, rate-limiting-strict, ip-restriction]
    
  # Admin Service
  - path: /api/v1/admin/*
    service: admin-service
    methods: [GET, POST, PUT, DELETE]
    plugins: [oidc, role-check-admin, rate-limiting]
    
  # Reporting Service
  - path: /api/v1/reports/*
    service: reporting-service
    methods: [GET, POST]
    plugins: [oidc, role-check-admin, rate-limiting, response-cache]
    note: "OLAP queries, report generation"
```

## Circuit Breaker Configuration

Services implement circuit breakers for external dependencies:

```yaml
circuit_breaker:
  failure_threshold: 5
  timeout: 30s
  half_open_requests: 3
  
  services:
    - payment-service:
        targets: [stripe-api, paypal-api]
        fallback: queue_for_retry
        
    - inventory-service:
        targets: [order-service]
        fallback: return_cached_stock
        
    - order-service:
        targets: [payment-service, inventory-service]
        fallback: saga_rollback
```

## Outbox Pattern for Event Publishing

Services use the Transactional Outbox pattern to guarantee event delivery:

```mermaid
sequenceDiagram
    participant Service as Order Service
    participant DB as Order Database
    participant Outbox as Outbox Table
    participant Poller as Outbox Poller
    participant Kafka as Kafka Broker
    
    Service->>DB: BEGIN TRANSACTION
    Service->>DB: INSERT INTO orders
    Service->>Outbox: INSERT INTO outbox_events
    Service->>DB: COMMIT
    
    Note over Poller: Polling every 100ms
    Poller->>Outbox: SELECT pending events
    Poller->>Kafka: Publish events
    Poller->>Outbox: UPDATE status = 'SENT'
```

### Services Using Outbox Pattern

| Service | Database | Events Published | Polling Interval |
|---------|----------|------------------|------------------|
| Order Service | MySQL | order.created, order.updated, order.cancelled | 100ms |
| Payment Service | MySQL | payment.completed, payment.failed, payment.refunded | 100ms |
| User Service | MySQL | user.profile_updated | 200ms |
| Inventory Service | MongoDB | stock.reserved, stock.released, stock.low | 150ms |
| Product Service | MongoDB | product.created, product.updated | 200ms |

### Outbox Event Schema

```json
{
  "id": 123,
  "aggregate_type": "order",
  "aggregate_id": "order-456",
  "event_type": "order.created",
  "payload": {"order_id": 456, "user_id": 789, "total": 99.99},
  "correlation_id": "req-abc-123",
  "partition_key": "user-789",
  "status": "PENDING",
  "retry_count": 0,
  "created_at": "2026-01-09T10:30:00Z"
}
```

## CDC Pipeline (Apache Flink)

Real-time data synchronization from operational databases to ClickHouse OLAP:

```mermaid
graph LR
    subgraph "Source Databases"
        MYSQL_ORDER[(MySQL Orders)]
        MYSQL_PAYMENT[(MySQL Payments)]
        MYSQL_USER[(MySQL Users)]
        MONGO_PRODUCT[(MongoDB Products)]
    end
    
    subgraph "Flink CDC Jobs"
        FLINK_ORDER[Flink Job<br/>Orders CDC]
        FLINK_PAYMENT[Flink Job<br/>Payments CDC]
        FLINK_USER[Flink Job<br/>Users CDC]
        FLINK_PRODUCT[Flink Job<br/>Products CDC]
    end
    
    subgraph "OLAP Warehouse"
        CLICKHOUSE[(ClickHouse)]
    end
    
    MYSQL_ORDER -->|Debezium| FLINK_ORDER
    MYSQL_PAYMENT -->|Debezium| FLINK_PAYMENT
    MYSQL_USER -->|Debezium| FLINK_USER
    MONGO_PRODUCT -->|Debezium| FLINK_PRODUCT
    
    FLINK_ORDER -->|fact_orders| CLICKHOUSE
    FLINK_PAYMENT -->|fact_transactions| CLICKHOUSE
    FLINK_USER -->|dim_users| CLICKHOUSE
    FLINK_PRODUCT -->|dim_products| CLICKHOUSE
```

### CDC Configuration

| Source | Target Table | Latency | Throughput |
|--------|--------------|---------|------------|
| MySQL Orders | fact_orders | <5 seconds | 1000 events/sec |
| MySQL Payments | fact_transactions | <5 seconds | 500 events/sec |
| MySQL Users | dim_users | <10 seconds | 100 events/sec |
| MongoDB Products | dim_products | <10 seconds | 200 events/sec |
| MongoDB Inventory | fact_inventory | <10 seconds | 500 events/sec |

## Correlation IDs & Distributed Tracing

All requests include `X-Correlation-ID` header for end-to-end tracing:

```yaml
http_request:
  headers:
    X-Correlation-ID: "req-abc-123"      # Generated by Kong
    X-Request-ID: "kong-xyz-789"        # Kong request ID
    Authorization: "Bearer <token>"     # Keycloak JWT
    
kafka_event:
  headers:
    correlation_id: "req-abc-123"       # Propagated from HTTP
    trace_id: "4bf92f3577b34da6"        # OpenTelemetry trace ID
    span_id: "a3ce929d0e0e4736"         # OpenTelemetry span ID
```

### Observability Integration (LGTM Stack)

- **Logs (Loki)**: All services emit structured JSON logs with correlation_id
- **Metrics (Mimir)**: Prometheus metrics include correlation_id as exemplar
- **Traces (Tempo)**: OpenTelemetry spans link to logs via correlation_id
- **Grafana**: Unified dashboard with log→trace→metric navigation

## Service Dependencies

```mermaid
graph TD
    ORDER[Order Service] -->|Critical| PAYMENT[Payment Service]
    ORDER -->|Critical| INVENTORY[Inventory Service]
    ORDER -->|Required| USER[User Service]
    
    CART[Cart Service] -->|Required| PRODUCT[Product Service]
    CART -->|Required| USER[User Service]
    
    SEARCH[Search Service] -->|Required| ELASTIC[Elasticsearch]
    PRODUCT -->|Sync| ELASTIC
    
    RECOMMEND[Recommendation] -->|Optional| USER
    RECOMMEND -->|Optional| PRODUCT
    
    NOTIFY[Notification] -->|Independent| SMTP[External SMTP]
    
    style ORDER fill:#f99,stroke:#333,stroke-width:2px
    style PAYMENT fill:#9f9,stroke:#333,stroke-width:2px
    style INVENTORY fill:#99f,stroke:#333,stroke-width:2px
```

## Retry Strategy

| Service Call | Max Retries | Backoff | Circuit Breaker |
|--------------|-------------|---------|-----------------|
| Payment API | 3 | Exponential (1s, 2s, 4s) | Yes |
| Inventory Check | 2 | Linear (500ms) | Yes |
| User Lookup | 1 | Immediate | No |
| Kafka Publish | 5 | Exponential | Yes |
| Email Send | 10 | Exponential | No |
