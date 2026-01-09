# Database Architecture

This diagram shows the database-per-service pattern with polyglot persistence strategy.

## Overview - Architecture Diagram

```mermaid
architecture-beta
    group postgres(cloud)[PostgreSQL Cluster]
    group mysql(cloud)[MySQL Cluster]
    group mongo(cloud)[MongoDB Cluster]
    group cache(cloud)[Redis Cache Layer]
    group olap(cloud)[ClickHouse OLAP]
    group search(cloud)[Elasticsearch]
    group storage(cloud)[MinIO Storage]
    
    service keycloak(server)[Keycloak] in postgres
    service notification(server)[Notification] in postgres
    service user(server)[User Service] in mysql
    service order(server)[Order Service] in mysql
    service payment(server)[Payment Service] in mysql
    service analytics(server)[Analytics] in mysql
    
    service product(server)[Product Service] in mongo
    service inventory(server)[Inventory Service] in mongo
    service review(server)[Review Service] in mongo
    service recommend(server)[Recommendation] in mongo
    
    service cart(server)[Cart Service] in cache
    service searchsvc(server)[Search Service] in search
    service reporting(server)[Reporting] in olap
    service flink(server)[Flink CDC] in olap
    service minio(disk)[MinIO Objects] in storage
    
    service kong(internet)[Kong Gateway]
    
    kong:R --> L:keycloak
    kong:R --> L:user
    kong:R --> L:order
    kong:R --> L:payment
    kong:R --> L:product
    kong:R --> L:cart
    
    order:B --> T:flink
    payment:B --> T:flink
    user:B --> T:flink
    product:B --> T:flink
    
    flink:R --> L:reporting
    reporting:B --> T:minio
```

## Detailed View - Component Diagram

```mermaid
graph TB
    subgraph "Relational Databases - MySQL"
        subgraph "Keycloak Database - PostgreSQL"
            KEYCLOAK_USERS[users<br/>- id, username, email<br/>- credentials, enabled]
            KEYCLOAK_ROLES[roles<br/>- id, name, realm_id<br/>- description]
            KEYCLOAK_SESSIONS[user_sessions<br/>- id, user_id, ip_address<br/>- started, last_access]
        end
        
        subgraph "Notification Database - PostgreSQL"
            NOTIF_LOGS[notification_logs<br/>- id, user_id, type<br/>- status, sent_at, content]
            NOTIF_TEMPLATES[notification_templates<br/>- id, name, type<br/>- subject, body, variables]
        end
        
        subgraph "Users Database"
            USERS_TBL[users<br/>- id, keycloak_user_id<br/>- loyalty_points, preferences]
            ADDRESSES_TBL[addresses<br/>- id, user_id, type<br/>- street, city, country]
            WISHLIST_TBL[wishlist<br/>- id, user_id, product_id<br/>- added_at]
        end

        subgraph "Orders Database"
            ORDERS_TBL[orders<br/>- id, user_id, status<br/>- total, currency, created_at]
            ORDER_ITEMS_TBL[order_items<br/>- id, order_id, product_id<br/>- quantity, price, subtotal]
            SHIPPING_TBL[shipping<br/>- id, order_id<br/>- address, carrier, tracking]
            OUTBOX_ORDERS[outbox_events<br/>- id, aggregate_type, event_type<br/>- payload, status, created_at]
        end

        subgraph "Payments Database"
            PAYMENTS_TBL[payments<br/>- id, order_id, user_id<br/>- amount, status, gateway]
            TRANSACTIONS_TBL[transactions<br/>- id, payment_id<br/>- gateway_id, response, status]
            REFUNDS_TBL[refunds<br/>- id, payment_id<br/>- amount, reason, status]
            OUTBOX_PAYMENTS[outbox_events<br/>- id, aggregate_type, event_type<br/>- payload, status, created_at]
        end

        subgraph "Analytics Database - TimescaleDB"
            EVENTS_TBL[events<br/>- timestamp, event_type<br/>- user_id, data, source]
            METRICS_TBL[metrics<br/>- timestamp, metric_name<br/>- value, tags]
        end
    end
    
    subgraph "OLAP Warehouse - ClickHouse"
        FACT_ORDERS[fact_orders<br/>- order_id, user_id<br/>- order_date, total_amount]
        FACT_TRANSACTIONS[fact_transactions<br/>- transaction_id, order_id<br/>- amount, status, gateway]
        DIM_USERS[dim_users<br/>- user_id, email<br/>- registration_date, status]
        DIM_PRODUCTS[dim_products<br/>- product_id, sku, name<br/>- price, category]
    end

    subgraph "Document Databases - MongoDB"
        subgraph "Products Collection"
            PRODUCTS_COL{{products<br/>- _id, sku, name, description<br/>- price, images, categories<br/>- attributes, metadata}}
            CATEGORIES_COL{{categories<br/>- _id, name, slug<br/>- parent_id, children<br/>- description, image}}
        end

        subgraph "Reviews Collection"
            REVIEWS_COL{{reviews<br/>- _id, product_id, user_id<br/>- rating, title, content<br/>- verified, helpful_count<br/>- created_at, moderated}}
        end

        subgraph "Inventory Collection"
            INVENTORY_COL{{inventory<br/>- _id, product_id, sku<br/>- quantity, reserved<br/>- warehouse_id, location<br/>- last_updated}}
            RESERVATIONS_COL{{reservations<br/>- _id, order_id, product_id<br/>- quantity, expires_at<br/>- status}}
        end

        subgraph "Recommendations Collection"
            USER_PREFS_COL{{user_preferences<br/>- _id, user_id<br/>- viewed_products<br/>- purchased_products<br/>- categories, tags}}
            RECOMMENDATIONS_COL{{recommendations<br/>- _id, user_id<br/>- product_ids<br/>- algorithm, score<br/>- generated_at}}
        end
    end

    subgraph "Cache Layer - Redis"
        SESSIONS[Sessions Store<br/>Key: session:user_id<br/>TTL: 24h]
        CART_CACHE[Cart Cache<br/>Key: cart:user_id<br/>TTL: 7 days]
        PRODUCT_CACHE[Product Cache<br/>Key: product:id<br/>TTL: 1h]
        RATE_LIMIT[Rate Limiting<br/>Key: ratelimit:ip<br/>TTL: 1m]
        LOCK[Distributed Locks<br/>Key: lock:resource<br/>TTL: 30s]
    end

    subgraph "Search Engine - Elasticsearch"
        PRODUCT_INDEX[Products Index<br/>- id, name, description<br/>- categories, price<br/>- attributes, tags<br/>Full-text search]
    end
    
    subgraph "Object Storage - MinIO"
        REPORTS_BUCKET[reports/<br/>- PDF reports<br/>- Excel exports<br/>- CSV data]
        FLINK_BUCKET[flink/<br/>- checkpoints<br/>- savepoints]
        MEDIA_BUCKET[media/<br/>- product images<br/>- user uploads]
    end

    subgraph "Services Access Pattern"
        KEYCLOAK_SVC[Keycloak<br/>Java]
        USER_SVC[User Service<br/>Laravel<br/>Lightweight]
        ORDER_SVC[Order Service<br/>Go]
        PAYMENT_SVC[Payment Service<br/>Go]
        PRODUCT_SVC[Product Service<br/>Express]
        REVIEW_SVC[Review Service<br/>Laravel]
        INVENTORY_SVC[Inventory Service<br/>Go]
        RECOMMEND_SVC[Recommendation<br/>Express]
        CART_SVC[Cart Service<br/>Go]
        SEARCH_SVC[Search Service<br/>Express]
        ANALYTICS_SVC[Analytics Service<br/>Go]
        NOTIFY_SVC[Notification Service<br/>Go]
        REPORTING_SVC[Reporting Service<br/>Python FastAPI]
        FLINK_CDC[Apache Flink<br/>CDC Pipeline]
    end

    %% Service to Database connections
    KEYCLOAK_SVC -->|Read/Write| KEYCLOAK_USERS
    KEYCLOAK_SVC -->|Read/Write| KEYCLOAK_ROLES
    KEYCLOAK_SVC -->|Read/Write| KEYCLOAK_SESSIONS
    
    USER_SVC -->|Read/Write| USERS_TBL
    USER_SVC -->|Read/Write| ADDRESSES_TBL
    USER_SVC -->|Read/Write| WISHLIST_TBL
    
    NOTIFY_SVC -->|Read/Write| NOTIF_LOGS
    NOTIFY_SVC -->|Read| NOTIF_TEMPLATES
    
    ORDER_SVC -->|Read/Write| ORDERS_TBL
    ORDER_SVC -->|Read/Write| ORDER_ITEMS_TBL
    ORDER_SVC -->|Read/Write| SHIPPING_TBL
    ORDER_SVC -->|Write| OUTBOX_ORDERS
    
    PAYMENT_SVC -->|Read/Write| PAYMENTS_TBL
    PAYMENT_SVC -->|Read/Write| TRANSACTIONS_TBL
    PAYMENT_SVC -->|Read/Write| REFUNDS_TBL
    PAYMENT_SVC -->|Write| OUTBOX_PAYMENTS
    
    PRODUCT_SVC -->|Read/Write| PRODUCTS_COL
    PRODUCT_SVC -->|Read/Write| CATEGORIES_COL
    
    REVIEW_SVC -->|Read/Write| REVIEWS_COL
    
    INVENTORY_SVC -->|Read/Write| INVENTORY_COL
    INVENTORY_SVC -->|Read/Write| RESERVATIONS_COL
    
    RECOMMEND_SVC -->|Read/Write| USER_PREFS_COL
    RECOMMEND_SVC -->|Read/Write| RECOMMENDATIONS_COL
    
    ANALYTICS_SVC -->|Write| EVENTS_TBL
    ANALYTICS_SVC -->|Write| METRICS_TBL
    
    REPORTING_SVC -->|Query| FACT_ORDERS
    REPORTING_SVC -->|Query| FACT_TRANSACTIONS
    REPORTING_SVC -->|Query| DIM_USERS
    REPORTING_SVC -->|Query| DIM_PRODUCTS
    REPORTING_SVC -->|Store Reports| REPORTS_BUCKET
    
    %% CDC Pipeline (Flink)
    FLINK_CDC -.->|Read| ORDERS_TBL
    FLINK_CDC -.->|Read| PAYMENTS_TBL
    FLINK_CDC -.->|Read| USERS_TBL
    FLINK_CDC -.->|Read| PRODUCTS_COL
    FLINK_CDC -->|Write| FACT_ORDERS
    FLINK_CDC -->|Write| FACT_TRANSACTIONS
    FLINK_CDC -->|Write| DIM_USERS
    FLINK_CDC -->|Write| DIM_PRODUCTS
    FLINK_CDC -->|Checkpoints| FLINK_BUCKET

    %% Cache connections
    USER_SVC -.->|Cache| SESSIONS
    CART_SVC -.->|Cache| CART_CACHE
    PRODUCT_SVC -.->|Cache| PRODUCT_CACHE
    REPORTING_SVC -.->|Cache Query Results| PRODUCT_CACHE
    USER_SVC -.->|Rate Limit| RATE_LIMIT
    ORDER_SVC -.->|Locks| LOCK
    INVENTORY_SVC -.->|Locks| LOCK

    %% Search connections
    PRODUCT_SVC -.->|Sync| PRODUCT_INDEX
    SEARCH_SVC -->|Query| PRODUCT_INDEX

    style USERS_TBL fill:#9cf,stroke:#333,stroke-width:2px
    style ORDERS_TBL fill:#9cf,stroke:#333,stroke-width:2px
    style PAYMENTS_TBL fill:#9cf,stroke:#333,stroke-width:2px
    style PRODUCTS_COL fill:#9f9,stroke:#333,stroke-width:2px
    style REVIEWS_COL fill:#9f9,stroke:#333,stroke-width:2px
    style INVENTORY_COL fill:#9f9,stroke:#333,stroke-width:2px
    style CART_CACHE fill:#f99,stroke:#333,stroke-width:2px
    style PRODUCT_INDEX fill:#ff9,stroke:#333,stroke-width:2px
```

## Data Consistency Strategy

### Strong Consistency (ACID)
```yaml
PostgreSQL Databases:
  - Keycloak Database:
      transactions: true
      isolation_level: READ_COMMITTED
      use_case: Identity, auth, sessions
      
  - Notification Database:
      transactions: true
      isolation_level: READ_COMMITTED
      use_case: Notification logs, templates

MySQL Databases:
  - Users Database:
      transactions: true
      isolation_level: READ_COMMITTED
      use_case: User app data (addresses, wishlist)
      note: "Authentication removed - handled by Keycloak"
      
  - Orders Database:
      transactions: true
      isolation_level: REPEATABLE_READ
      use_case: Order creation, status updates
      outbox_pattern: true
      
  - Payments Database:
      transactions: true
      isolation_level: SERIALIZABLE
      use_case: Payment processing, refunds
      outbox_pattern: true

ClickHouse (OLAP):
  - Reporting Warehouse:
      consistency: eventual
      replication: async
      use_case: Analytics, BI, reporting
      data_source: CDC via Flink
```

### Eventual Consistency
```yaml
MongoDB Collections:
  - Products:
      replication: enabled
      write_concern: majority
      read_preference: nearest
      
  - Inventory:
      replication: enabled
      write_concern: majority
      consistency: eventual
      sync_interval: 5s
```

## Outbox Pattern Implementation

For reliable event publishing with transactional guarantees:

### Outbox Table Schema (MySQL)
```sql
CREATE TABLE outbox_events (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    aggregate_type VARCHAR(100) NOT NULL COMMENT 'order, payment, user',
    aggregate_id VARCHAR(255) NOT NULL,
    event_type VARCHAR(100) NOT NULL COMMENT 'order.created, payment.completed',
    payload JSON NOT NULL,
    correlation_id VARCHAR(255) DEFAULT NULL,
    partition_key VARCHAR(255) DEFAULT NULL,
    status ENUM('PENDING', 'SENT', 'FAILED') DEFAULT 'PENDING',
    retry_count INT DEFAULT 0,
    max_retries INT DEFAULT 5,
    next_retry_at TIMESTAMP NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    sent_at TIMESTAMP NULL,
    INDEX idx_status_created (status, created_at),
    INDEX idx_event_type (event_type, created_at)
) ENGINE=InnoDB;
```

### Services Using Outbox Pattern

| Service | Database | Events | Polling Interval |
|---------|----------|--------|------------------|
| Order Service | MySQL Orders | order.created, order.updated, order.cancelled | 100ms |
| Payment Service | MySQL Payments | payment.completed, payment.failed, payment.refunded | 100ms |
| User Service | MySQL Users | user.profile_updated | 200ms |
| Inventory Service | MongoDB | stock.reserved, stock.released, stock.low | 150ms |
| Product Service | MongoDB | product.created, product.updated | 200ms |

## Replication Strategy

```mermaid
graph LR
    subgraph "MySQL Replication - Master-Slave"
        MASTER_MYSQL[(MySQL Master<br/>Write Operations)]
        SLAVE1_MYSQL[(MySQL Slave 1<br/>Read Operations)]
        SLAVE2_MYSQL[(MySQL Slave 2<br/>Read Operations)]
        
        MASTER_MYSQL -->|Async Replication| SLAVE1_MYSQL
        MASTER_MYSQL -->|Async Replication| SLAVE2_MYSQL
    end

    subgraph "MongoDB Replica Set"
        PRIMARY_MONGO[(MongoDB Primary)]
        SECONDARY1_MONGO[(MongoDB Secondary 1)]
        SECONDARY2_MONGO[(MongoDB Secondary 2)]
        
        PRIMARY_MONGO -->|Oplog Replication| SECONDARY1_MONGO
        PRIMARY_MONGO -->|Oplog Replication| SECONDARY2_MONGO
    end

    subgraph "Redis Sentinel"
        REDIS_MASTER[(Redis Master)]
        REDIS_REPLICA1[(Redis Replica 1)]
        REDIS_SENTINEL[Sentinel<br/>Monitoring & Failover]
        
        REDIS_MASTER -->|Replication| REDIS_REPLICA1
        REDIS_SENTINEL -.->|Monitor| REDIS_MASTER
        REDIS_SENTINEL -.->|Monitor| REDIS_REPLICA1
    end

    style MASTER_MYSQL fill:#f96,stroke:#333,stroke-width:3px
    style PRIMARY_MONGO fill:#9f6,stroke:#333,stroke-width:3px
    style REDIS_MASTER fill:#f66,stroke:#333,stroke-width:3px
```

## Sharding Strategy

### Orders Database Sharding
```yaml
sharding:
  strategy: range_based
  shard_key: created_at
  shards:
    - shard_1:
        range: "2024-01-01 to 2024-06-30"
        server: mysql-shard-1
        
    - shard_2:
        range: "2024-07-01 to 2024-12-31"
        server: mysql-shard-2
        
    - shard_3:
        range: "2025-01-01 to 2025-06-30"
        server: mysql-shard-3
```

### Products MongoDB Sharding
```yaml
sharding:
  strategy: hash_based
  shard_key: _id
  num_shards: 3
  distribution: automatic
  balancing: enabled
```

## Caching Strategy

### Cache Layers
```yaml
L1_Cache:
  type: Application Memory
  scope: Service instance
  ttl: 5 minutes
  use_case: Hot product data
  
L2_Cache:
  type: Redis
  scope: Distributed
  ttl: 1 hour
  use_case: Product details, user sessions
  invalidation: event-driven
  
L3_Cache:
  type: CDN
  scope: Edge locations
  ttl: 24 hours
  use_case: Static assets, product images
```

### Cache Invalidation
```yaml
invalidation_strategies:
  - cache_aside:
      services: [Product, User]
      pattern: |
        1. Check cache
        2. If miss, query DB
        3. Update cache
        4. Return data
        
  - write_through:
      services: [Cart]
      pattern: |
        1. Write to cache
        2. Write to DB
        3. Return success
        
  - event_based:
      services: [All]
      pattern: |
        1. Service publishes update event
        2. Cache service subscribes
        3. Invalidate related keys
```

## Database Schema Examples

### Users Table (MySQL) - Lightweight Service
```sql
CREATE TABLE users (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    keycloak_user_id VARCHAR(255) UNIQUE NOT NULL COMMENT 'Link to Keycloak identity',
    email VARCHAR(255) UNIQUE NOT NULL COMMENT 'Cached from Keycloak',
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    phone VARCHAR(20),
    loyalty_points INT DEFAULT 0,
    preferences JSON COMMENT 'App-specific preferences',
    status ENUM('active', 'inactive') DEFAULT 'active',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_keycloak_user_id (keycloak_user_id),
    INDEX idx_email (email),
    INDEX idx_status (status)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- Note: password_hash removed - authentication handled by Keycloak
-- Note: email_verified_at removed - handled by Keycloak
```

### Products Collection (MongoDB)
```javascript
{
  _id: ObjectId("..."),
  sku: "PROD-12345",
  name: "Premium Laptop",
  slug: "premium-laptop-15inch",
  description: "High-performance laptop...",
  short_description: "15-inch premium laptop",
  price: {
    amount: 1299.99,
    currency: "USD",
    discount: 0,
    final_price: 1299.99
  },
  images: [
    {
      url: "https://cdn.example.com/img1.jpg",
      alt: "Front view",
      is_primary: true
    }
  ],
  categories: [
    { id: "cat-1", name: "Electronics" },
    { id: "cat-2", name: "Computers" }
  ],
  attributes: {
    brand: "TechBrand",
    color: "Silver",
    weight: "1.8kg",
    warranty: "2 years"
  },
  stock_info: {
    available: true,
    quantity: 50  // Cached from inventory service
  },
  rating: {
    average: 4.5,
    count: 128
  },
  metadata: {
    views: 1532,
    purchases: 89,
    created_at: ISODate("2024-01-15T10:30:00Z"),
    updated_at: ISODate("2024-02-20T14:22:00Z")
  }
}
```

### Inventory Collection (MongoDB)
```javascript
{
  _id: ObjectId("..."),
  product_id: "PROD-12345",
  sku: "PROD-12345",
  warehouses: [
    {
      warehouse_id: "WH-001",
      location: "New York",
      quantity: 30,
      reserved: 5,
      available: 25
    },
    {
      warehouse_id: "WH-002",
      location: "Los Angeles",
      quantity: 20,
      reserved: 2,
      available: 18
    }
  ],
  total_quantity: 50,
  total_reserved: 7,
  total_available: 43,
  reorder_point: 10,
  reorder_quantity: 50,
  last_updated: ISODate("2024-02-20T15:30:00Z"),
  history: [
    {
      type: "restock",
      quantity: 50,
      warehouse_id: "WH-001",
      timestamp: ISODate("2024-02-15T10:00:00Z")
    }
  ]
}
```

## Backup Strategy

```yaml
backup_strategy:
  postgresql:
    databases: [keycloak, notification]
    type: pg_dump
    frequency: daily
    time: "01:00 UTC"
    retention: 30 days
    point_in_time_recovery: enabled
    
  mysql:
    type: full_backup
    frequency: daily
    time: "02:00 UTC"
    retention: 30 days
    incremental: true
    incremental_frequency: hourly
    
  mongodb:
    type: replica_set_backup
    frequency: every_6_hours
    point_in_time_recovery: enabled
    retention: 30 days
    
  clickhouse:
    type: table_snapshot
    frequency: daily
    retention: 14 days
    storage: s3://backups/clickhouse/
    incremental: true
    
  redis:
    type: RDB + AOF
    rdb_frequency: every_hour
    aof: always
    backup_location: s3://backups/redis/
    
  elasticsearch:
    type: snapshot
    frequency: daily
    retention: 7 days
    repository: s3://backups/elasticsearch/
    
  minio:
    type: object_versioning
    versioning: enabled
    lifecycle_policy: |
      - reports: 90 days retention
      - flink checkpoints: 7 days retention
      - media: permanent (with glacier archival after 1 year)
```

## Database Indexing Strategy

```yaml
critical_indexes:
  users:
    - email (unique)
    - status
    - created_at
    
  orders:
    - user_id
    - status
    - created_at (for sharding)
    - composite: (user_id, status, created_at)
    
  products:
    - sku (unique)
    - categories
    - price
    - rating.average
    - text: (name, description) for search
    
  inventory:
    - product_id (unique)
    - warehouse_id
    - composite: (total_available, reorder_point)
```
