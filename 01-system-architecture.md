# High-Level System Architecture

This diagram shows the complete microservices architecture with all services, API gateway, databases, message broker, and external integrations.

```mermaid
graph TB
    subgraph "Client Layer"
        WEB[Next.js Web App]
        MOBILE[Mobile App]
        ADMIN[Admin Dashboard]
    end

    subgraph "Identity & Auth Layer"
        KEYCLOAK[Keycloak<br/>SSO/OAuth2/OIDC<br/>Port: 8080]
    end

    subgraph "Edge Layer"
        CDN[CDN - Static Assets]
        LB[Load Balancer]
    end

    subgraph "API Gateway Layer"
        KONG[Kong API Gateway<br/>- Auth<br/>- Rate Limiting<br/>- Routing<br/>- Load Balancing]
    end

    subgraph "Microservices Layer"
        subgraph "User Domain"
            USER[User Service - Lightweight<br/>Laravel<br/>Port: 8001<br/>Addresses/Wishlist/Preferences]
        end

        subgraph "Product Domain"
            PRODUCT[Product Service<br/>Express<br/>Port: 3001]
            SEARCH[Search Service<br/>Express<br/>Port: 3002]
        end

        subgraph "Order Domain"
            CART[Cart Service<br/>Go<br/>Port: 9001]
            ORDER[Order Service<br/>Go<br/>Port: 9002]
            PAYMENT[Payment Service<br/>Go<br/>Port: 9003]
        end

        subgraph "Inventory Domain"
            INVENTORY[Inventory Service<br/>Go<br/>Port: 9004]
        end

        subgraph "Engagement Domain"
            REVIEW[Review Service<br/>Laravel<br/>Port: 8002]
            RECOMMEND[Recommendation Service<br/>Express<br/>Port: 3003]
            NOTIFY[Notification Service<br/>Go<br/>Port: 9006]
        end

        subgraph "Admin Domain"
            ADMINAPI[Admin Service<br/>Laravel<br/>Port: 8004]
        end

        subgraph "Analytics Domain"
            ANALYTICS[Analytics Service<br/>Go<br/>Port: 9005]
            REPORTING[Reporting Service<br/>Python FastAPI<br/>Port: 8010]
        end
    end

    subgraph "Data Layer"
        subgraph "Identity Database"
            PG_KEYCLOAK[(PostgreSQL<br/>Keycloak DB)]
        end
        
        subgraph "Relational Databases"
            MYSQL_USER[(MySQL<br/>Users DB)]
            MYSQL_ORDER[(MySQL<br/>Orders DB)]
            MYSQL_PAYMENT[(MySQL<br/>Payments DB)]
            MYSQL_ANALYTICS[(TimescaleDB<br/>Analytics DB)]
        end
        
        subgraph "OLAP Warehouse"
            CLICKHOUSE[(ClickHouse<br/>Reporting OLAP)]
        end

        subgraph "Document Databases"
            MONGO_PRODUCT[(MongoDB<br/>Products DB)]
            MONGO_REVIEW[(MongoDB<br/>Reviews DB)]
            MONGO_INVENTORY[(MongoDB<br/>Inventory DB)]
            MONGO_RECOMMEND[(MongoDB<br/>Recommendations DB)]
        end

        subgraph "Cache & Session"
            REDIS[(Redis<br/>Cache/Session/Cart)]
        end

        subgraph "Object Storage"
            MINIO[(MinIO<br/>S3-Compatible Storage)]
        end

        subgraph "Search Engine"
            ELASTIC[(Elasticsearch<br/>Product Search)]
        end
    end

    subgraph "Message Broker"
        KAFKA[Apache Kafka<br/>Event Streaming]
    end

    subgraph "Service Discovery"
        CONSUL[Consul<br/>Service Registry]
    end

    subgraph "Observability Stack - LGTM"
        LOKI[Loki<br/>Logs Aggregation]
        GRAFANA[Grafana<br/>Unified Dashboards]
        TEMPO[Tempo<br/>Distributed Tracing]
        MIMIR[Mimir<br/>Metrics Storage]
        ALLOY[Grafana Alloy<br/>Telemetry Collector]
        OTEL[OpenTelemetry<br/>Instrumentation]
    end

    subgraph "External Services"
        STRIPE[Stripe API]
        PAYPAL[PayPal API]
        SMTP[SMTP Server]
        SMS[SMS Gateway]
        SHIPPING[Shipping APIs]
    end

    %% Client connections
    WEB --> KEYCLOAK
    MOBILE --> KEYCLOAK
    ADMIN --> KEYCLOAK
    
    WEB --> CDN
    WEB --> LB
    MOBILE --> LB
    ADMIN --> LB

    %% Load balancer to API Gateway
    LB --> KONG
    KONG -.->|Verify OIDC Tokens| KEYCLOAK
    KEYCLOAK --> PG_KEYCLOAK

    %% API Gateway to Services
    KONG --> USER
    KONG --> PRODUCT
    KONG --> SEARCH
    KONG --> CART
    KONG --> ORDER
    KONG --> PAYMENT
    KONG --> INVENTORY
    KONG --> REVIEW
    KONG --> RECOMMEND
    KONG --> NOTIFY
    KONG --> ADMINAPI
    KONG --> ANALYTICS
    KONG --> REPORTING

    %% Service to Database connections
    USER --> MYSQL_USER
    ORDER --> MYSQL_ORDER
    PAYMENT --> MYSQL_PAYMENT
    PRODUCT --> MONGO_PRODUCT
    REVIEW --> MONGO_REVIEW
    INVENTORY --> MONGO_INVENTORY
    RECOMMEND --> MONGO_RECOMMEND
    ANALYTICS --> MYSQL_ANALYTICS
    REPORTING --> CLICKHOUSE
    
    %% CDC Pipeline (Flink)
    MYSQL_USER -.->|Flink CDC| CLICKHOUSE
    MYSQL_ORDER -.->|Flink CDC| CLICKHOUSE
    MYSQL_PAYMENT -.->|Flink CDC| CLICKHOUSE
    MONGO_PRODUCT -.->|Flink CDC| CLICKHOUSE

    %% Cache connections
    USER --> REDIS
    CART --> REDIS
    ORDER --> REDIS
    PRODUCT --> REDIS
    RECOMMEND --> REDIS
    REPORTING --> REDIS
    
    %% Object Storage connections
    REPORTING --> MINIO

    %% Search connections
    SEARCH --> ELASTIC
    PRODUCT --> ELASTIC

    %% Kafka connections (Industry Standard)
    ORDER -.->|Events| KAFKA
    PAYMENT -.->|Events| KAFKA
    INVENTORY -.->|Events| KAFKA
    USER -.->|Events| KAFKA
    KAFKA -.->|Subscribe| NOTIFY
    KAFKA -.->|Subscribe| ANALYTICS
    KAFKA -.->|Subscribe| INVENTORY
    KAFKA -.->|Subscribe| RECOMMEND
    
    %% Istio Service Mesh
    USER -.->|Sidecar| ISTIO_PROXY
    PRODUCT -.->|Sidecar| ISTIO_PROXY
    ORDER -.->|Sidecar| ISTIO_PROXY
    ISTIO_PROXY -.->|Managed by| ISTIO_PILOT
    LB --> ISTIO_GATEWAY
    ISTIO_GATEWAY --> KONG

    %% Service Discovery
    USER -.-> CONSUL
    PRODUCT -.-> CONSUL
    ORDER -.-> CONSUL
    PAYMENT -.-> CONSUL
    INVENTORY -.-> CONSUL

    %% External service connections
    PAYMENT --> STRIPE
    PAYMENT --> PAYPAL
    NOTIFY --> SMTP
    NOTIFY --> SMS
    ORDER --> SHIPPING

    %% Observability connections - LGTM Stack
    USER -.->|OTLP| ALLOY
    PRODUCT -.->|OTLP| ALLOY
    ORDER -.->|OTLP| ALLOY
    PAYMENT -.->|OTLP| ALLOY
    INVENTORY -.->|OTLP| ALLOY
    
    ALLOY -.->|Metrics| MIMIR
    ALLOY -.->|Logs| LOKI
    ALLOY -.->|Traces| TEMPO
    
    MIMIR --> GRAFANA
    LOKI --> GRAFANA
    TEMPO --> GRAFANA

    style KONG fill:#f96,stroke:#333,stroke-width:3px
    style KAFKA fill:#96f,stroke:#333,stroke-width:2px
    style REDIS fill:#f66,stroke:#333,stroke-width:2px
    style ELASTIC fill:#ff6,stroke:#333,stroke-width:2px
    style GRAFANA fill:#f90,stroke:#333,stroke-width:3px
    style ALLOY fill:#9cf,stroke:#333,stroke-width:2px
```

## Architecture Principles

1. **Centralized Authentication**: Keycloak for SSO, OAuth2/OIDC, and identity management
2. **Separation of Concerns**: Identity (Keycloak) separate from application data (User Service)
3. **API Gateway Pattern**: Kong with OIDC plugin for token validation
4. **Database per Service**: Each microservice owns its data
5. **Event-Driven Architecture**: Async communication via Kafka
6. **Service Discovery**: Dynamic service registration with Consul
7. **Polyglot Persistence**: Choose the right database for each service
8. **Observability**: LGTM Stack (Loki, Grafana, Tempo, Mimir) with OpenTelemetry
9. **Scalability**: Horizontal scaling of stateless services
10. **Resilience**: Circuit breakers, retries, and fault isolation
11. **Outbox Pattern**: Transactional event publishing for guaranteed delivery
12. **CDC Pipeline**: Apache Flink for real-time data warehouse sync

## Service Ports

| Service | Port | Technology |
|---------|------|------------|
| User Service (lightweight) | 8001 | Laravel |
| Review Service | 8002 | Laravel |
| Admin Service | 8004 | Laravel |
| Product Service | 3001 | Express |
| Search Service | 3002 | Express |
| Recommendation Service | 3003 | Express |
| Cart Service | 9001 | Go |
| Order Service | 9002 | Go |
| Payment Service | 9003 | Go |
| Inventory Service | 9004 | Go |
| Analytics Service | 9005 | Go |
| Notification Service | 9006 | Go |
| Reporting Service | 8010 | Python FastAPI |
| Keycloak | 8080 | Java (Quarkus) |
| Kong API Gateway | 8000 | - |
| Kong Admin | 8001 | - |

## Database Allocation

| Database | Services | Type |
|----------|----------|------|
| PostgreSQL Keycloak | Keycloak (identity, auth, sessions) | Relational |
| PostgreSQL Notification | Notification Service | Relational |
| MySQL Users | User Service (addresses, wishlist, preferences) | Relational |
| MySQL Orders | Order Service | Relational |
| MySQL Payments | Payment Service | Relational |
| TimescaleDB | Analytics Service | Time-series |
| ClickHouse | Reporting Service (OLAP, BI) | Columnar OLAP |
| MongoDB Products | Product Service | Document |
| MongoDB Reviews | Review Service | Document |
| MongoDB Inventory | Inventory Service | Document |
| MongoDB Recommendations | Recommendation Service | Document |
| Redis | Cart, User, Product, Order, Reporting | Cache/Session |
| Elasticsearch | Search Service, Product Service | Full-text search |
| MinIO | Reporting Service, Flink (checkpoints) | S3-compatible Object Storage |

## CDC Pipeline

| Source | Target | Technology | Purpose |
|--------|--------|------------|---------|  
| MySQL (Users, Orders, Payments) | ClickHouse | Apache Flink CDC | Real-time data warehouse sync |
| MongoDB (Products, Inventory) | ClickHouse | Apache Flink CDC | Product analytics |
