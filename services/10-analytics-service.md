# Analytics Service - Complete Documentation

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

**Service Name**: Analytics Service  
**Technology**: Python 3.11+ with FastAPI  
**Primary Database**: TimescaleDB 2.11+ (PostgreSQL extension)  
**Cache**: Redis  
**Purpose**: Real-time analytics, time-series metrics, business intelligence  
**Port**: 9010  
**Repository**: `analytics-service/`

### Key Features
- ✅ Real-time event tracking (500K events/second)
- ✅ Time-series data optimization with hypertables
- ✅ Continuous aggregates for instant queries
- ✅ Automatic data compression (90%+ savings)
- ✅ Retention policies for data lifecycle
- ✅ Product performance analytics
- ✅ Revenue tracking and forecasting
- ✅ User behavior analysis
- ✅ System performance monitoring

### Architecture Strategy

#### TimescaleDB Benefits

1. **Hypertables**:
   - Automatic time-based partitioning
   - Optimized for time-series queries
   - Transparent to application layer

2. **Continuous Aggregates**:
   - Pre-computed rollups (hourly, daily)
   - Sub-second query performance
   - Automatic refresh policies

3. **Compression**:
   - 90%+ storage reduction
   - Columnar compression for old data
   - Configurable compression policies

4. **Retention Policies**:
   - Automatic data deletion
   - Tiered storage approach
   - 90 days raw + 2 years aggregates

---

## Database Design

### Why TimescaleDB?

- **Hypertables**: Automatic time-based partitioning
- **Continuous Aggregates**: Pre-computed rollups
- **Compression**: 90%+ storage savings
- **Time-Series Optimization**: Fast range queries
- **PostgreSQL Compatible**: Full SQL support
- **Real-time Ingestion**: High write throughput
- **Retention Policies**: Auto-delete old data

### TimescaleDB Schema

#### 1. `events` Hypertable
**Purpose**: Raw event stream (base for all analytics)

```sql
-- Create regular table first
CREATE TABLE events (
    id BIGSERIAL,
    event_time TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Event classification
    event_type VARCHAR(50) NOT NULL COMMENT 'page_view, add_to_cart, purchase, etc',
    event_category VARCHAR(50) NOT NULL COMMENT 'user_behavior, transaction, system',
    event_source VARCHAR(50) NULL COMMENT 'web, mobile_app, api',
    
    -- User & session
    user_id BIGINT NULL,
    session_id VARCHAR(100) NULL,
    anonymous_id VARCHAR(100) NULL COMMENT 'For non-logged-in users',
    
    -- Related entities
    product_id BIGINT NULL,
    order_id BIGINT NULL,
    cart_id BIGINT NULL,
    
    -- Event data
    properties JSONB NOT NULL DEFAULT '{}'::jsonb,
    
    -- Metadata
    device_type VARCHAR(20) NULL COMMENT 'desktop, mobile, tablet',
    browser VARCHAR(50) NULL,
    os VARCHAR(50) NULL,
    ip_address INET NULL,
    country_code CHAR(2) NULL,
    city VARCHAR(100) NULL,
    
    -- UTM tracking
    utm_source VARCHAR(100) NULL,
    utm_medium VARCHAR(100) NULL,
    utm_campaign VARCHAR(100) NULL,
    
    -- Request context
    referrer TEXT NULL,
    page_url TEXT NULL,
    
    PRIMARY KEY (id, event_time)
);

-- Convert to hypertable (partitioned by time)
SELECT create_hypertable('events', 'event_time', chunk_time_interval => INTERVAL '1 day');

-- Indexes
CREATE INDEX idx_events_type ON events (event_type, event_time DESC);
CREATE INDEX idx_events_user ON events (user_id, event_time DESC) WHERE user_id IS NOT NULL;
CREATE INDEX idx_events_session ON events (session_id, event_time DESC) WHERE session_id IS NOT NULL;
CREATE INDEX idx_events_product ON events (product_id, event_time DESC) WHERE product_id IS NOT NULL;
CREATE INDEX idx_events_order ON events (order_id, event_time DESC) WHERE order_id IS NOT NULL;

-- GIN index for JSONB properties
CREATE INDEX idx_events_properties ON events USING GIN (properties);

-- Retention policy (keep 90 days of raw events)
SELECT add_retention_policy('events', INTERVAL '90 days');

-- Compression (compress chunks older than 7 days)
ALTER TABLE events SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'event_type,event_category',
    timescaledb.compress_orderby = 'event_time DESC'
);

SELECT add_compression_policy('events', INTERVAL '7 days');
```

---

#### 2. `page_views` Hypertable
**Purpose**: Optimized page view tracking

```sql
CREATE TABLE page_views (
    id BIGSERIAL,
    view_time TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    user_id BIGINT NULL,
    session_id VARCHAR(100) NOT NULL,
    anonymous_id VARCHAR(100) NULL,
    
    -- Page details
    page_url TEXT NOT NULL,
    page_title VARCHAR(255) NULL,
    page_category VARCHAR(100) NULL COMMENT 'home, product, category, checkout',
    
    -- Referrer
    referrer TEXT NULL,
    referrer_domain VARCHAR(255) NULL,
    
    -- Duration
    time_on_page_seconds INT NULL,
    
    -- Device
    device_type VARCHAR(20) NULL,
    browser VARCHAR(50) NULL,
    
    -- Location
    country_code CHAR(2) NULL,
    
    PRIMARY KEY (id, view_time)
);

SELECT create_hypertable('page_views', 'view_time', chunk_time_interval => INTERVAL '1 day');

CREATE INDEX idx_page_views_session ON page_views (session_id, view_time DESC);
CREATE INDEX idx_page_views_user ON page_views (user_id, view_time DESC) WHERE user_id IS NOT NULL;
CREATE INDEX idx_page_views_category ON page_views (page_category, view_time DESC);

SELECT add_retention_policy('page_views', INTERVAL '90 days');
ALTER TABLE page_views SET (timescaledb.compress);
SELECT add_compression_policy('page_views', INTERVAL '7 days');
```

---

#### 3. `product_metrics` Hypertable
**Purpose**: Product-level metrics (views, carts, purchases)

```sql
CREATE TABLE product_metrics (
    metric_time TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    product_id BIGINT NOT NULL,
    
    -- Metrics (aggregated per minute)
    view_count INT DEFAULT 0,
    add_to_cart_count INT DEFAULT 0,
    remove_from_cart_count INT DEFAULT 0,
    purchase_count INT DEFAULT 0,
    wishlist_add_count INT DEFAULT 0,
    
    -- Revenue
    revenue_amount DECIMAL(12, 2) DEFAULT 0.00,
    
    PRIMARY KEY (product_id, metric_time)
);

SELECT create_hypertable('product_metrics', 'metric_time', 
    chunk_time_interval => INTERVAL '1 day',
    partitioning_column => 'product_id',
    number_partitions => 16
);

CREATE INDEX idx_product_metrics_product ON product_metrics (product_id, metric_time DESC);

-- Continuous aggregate: Hourly product metrics
CREATE MATERIALIZED VIEW product_metrics_hourly
WITH (timescaledb.continuous) AS
SELECT 
    time_bucket('1 hour', metric_time) AS hour,
    product_id,
    SUM(view_count) AS total_views,
    SUM(add_to_cart_count) AS total_add_to_cart,
    SUM(purchase_count) AS total_purchases,
    SUM(revenue_amount) AS total_revenue,
    CASE 
        WHEN SUM(view_count) > 0 THEN 
            ROUND(SUM(add_to_cart_count)::numeric / SUM(view_count) * 100, 2)
        ELSE 0 
    END AS cart_conversion_rate,
    CASE 
        WHEN SUM(add_to_cart_count) > 0 THEN 
            ROUND(SUM(purchase_count)::numeric / SUM(add_to_cart_count) * 100, 2)
        ELSE 0 
    END AS purchase_conversion_rate
FROM product_metrics
GROUP BY hour, product_id;

-- Refresh policy (every 5 minutes)
SELECT add_continuous_aggregate_policy('product_metrics_hourly',
    start_offset => INTERVAL '1 day',
    end_offset => INTERVAL '5 minutes',
    schedule_interval => INTERVAL '5 minutes'
);

-- Daily rollup
CREATE MATERIALIZED VIEW product_metrics_daily
WITH (timescaledb.continuous) AS
SELECT 
    time_bucket('1 day', metric_time) AS day,
    product_id,
    SUM(view_count) AS total_views,
    SUM(purchase_count) AS total_purchases,
    SUM(revenue_amount) AS total_revenue
FROM product_metrics
GROUP BY day, product_id;

SELECT add_retention_policy('product_metrics', INTERVAL '180 days');
ALTER TABLE product_metrics SET (timescaledb.compress);
SELECT add_compression_policy('product_metrics', INTERVAL '30 days');
```

---

#### 4. `order_metrics` Hypertable
**Purpose**: Order and revenue metrics

```sql
CREATE TABLE order_metrics (
    metric_time TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Time dimensions
    hour_of_day SMALLINT NOT NULL CHECK (hour_of_day BETWEEN 0 AND 23),
    day_of_week SMALLINT NOT NULL CHECK (day_of_week BETWEEN 0 AND 6),
    
    -- Order data
    order_id BIGINT NOT NULL,
    user_id BIGINT NULL,
    
    -- Financial metrics
    subtotal DECIMAL(12, 2) NOT NULL,
    tax DECIMAL(12, 2) NOT NULL,
    shipping DECIMAL(12, 2) NOT NULL,
    discount DECIMAL(12, 2) DEFAULT 0.00,
    total DECIMAL(12, 2) NOT NULL,
    
    -- Order details
    item_count INT NOT NULL,
    unique_product_count INT NOT NULL,
    
    -- Status
    order_status VARCHAR(20) NOT NULL,
    payment_method VARCHAR(50) NULL,
    
    -- Location
    country_code CHAR(2) NULL,
    
    PRIMARY KEY (order_id, metric_time)
);

SELECT create_hypertable('order_metrics', 'metric_time', chunk_time_interval => INTERVAL '1 day');

CREATE INDEX idx_order_metrics_user ON order_metrics (user_id, metric_time DESC) WHERE user_id IS NOT NULL;
CREATE INDEX idx_order_metrics_status ON order_metrics (order_status, metric_time DESC);

-- Continuous aggregate: Hourly revenue
CREATE MATERIALIZED VIEW revenue_hourly
WITH (timescaledb.continuous) AS
SELECT 
    time_bucket('1 hour', metric_time) AS hour,
    COUNT(DISTINCT order_id) AS order_count,
    COUNT(DISTINCT user_id) AS customer_count,
    SUM(subtotal) AS subtotal,
    SUM(tax) AS tax,
    SUM(shipping) AS shipping,
    SUM(discount) AS discount,
    SUM(total) AS total_revenue,
    AVG(total) AS avg_order_value,
    SUM(item_count) AS total_items
FROM order_metrics
WHERE order_status = 'completed'
GROUP BY hour;

SELECT add_continuous_aggregate_policy('revenue_hourly',
    start_offset => INTERVAL '7 days',
    end_offset => INTERVAL '5 minutes',
    schedule_interval => INTERVAL '5 minutes'
);

-- Daily revenue by country
CREATE MATERIALIZED VIEW revenue_daily_by_country
WITH (timescaledb.continuous) AS
SELECT 
    time_bucket('1 day', metric_time) AS day,
    country_code,
    COUNT(DISTINCT order_id) AS order_count,
    SUM(total) AS total_revenue
FROM order_metrics
WHERE order_status = 'completed' AND country_code IS NOT NULL
GROUP BY day, country_code;

SELECT add_retention_policy('order_metrics', INTERVAL '365 days');
ALTER TABLE order_metrics SET (timescaledb.compress);
SELECT add_compression_policy('order_metrics', INTERVAL '90 days');
```

---

#### 5. `user_activity_metrics` Hypertable
**Purpose**: User engagement metrics

```sql
CREATE TABLE user_activity_metrics (
    metric_time TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    user_id BIGINT NOT NULL,
    
    -- Activity counts (per day)
    login_count INT DEFAULT 0,
    page_view_count INT DEFAULT 0,
    search_count INT DEFAULT 0,
    product_view_count INT DEFAULT 0,
    cart_action_count INT DEFAULT 0,
    order_count INT DEFAULT 0,
    review_count INT DEFAULT 0,
    
    -- Engagement metrics
    session_count INT DEFAULT 0,
    total_session_duration_seconds INT DEFAULT 0,
    
    PRIMARY KEY (user_id, metric_time)
);

SELECT create_hypertable('user_activity_metrics', 'metric_time', 
    chunk_time_interval => INTERVAL '7 days',
    partitioning_column => 'user_id',
    number_partitions => 16
);

CREATE INDEX idx_user_activity_user ON user_activity_metrics (user_id, metric_time DESC);

-- Weekly user cohorts
CREATE MATERIALIZED VIEW user_cohorts_weekly
WITH (timescaledb.continuous) AS
SELECT 
    time_bucket('1 week', metric_time) AS week,
    COUNT(DISTINCT user_id) AS active_users,
    COUNT(DISTINCT CASE WHEN order_count > 0 THEN user_id END) AS purchasing_users,
    AVG(page_view_count) AS avg_page_views,
    AVG(session_count) AS avg_sessions
FROM user_activity_metrics
GROUP BY week;

SELECT add_retention_policy('user_activity_metrics', INTERVAL '365 days');
ALTER TABLE user_activity_metrics SET (timescaledb.compress);
SELECT add_compression_policy('user_activity_metrics', INTERVAL '60 days');
```

---

#### 6. `system_metrics` Hypertable
**Purpose**: System performance monitoring

```sql
CREATE TABLE system_metrics (
    metric_time TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Service
    service_name VARCHAR(50) NOT NULL,
    instance_id VARCHAR(100) NULL,
    
    -- Metrics
    request_count INT DEFAULT 0,
    error_count INT DEFAULT 0,
    avg_response_time_ms DECIMAL(10, 2) DEFAULT 0.00,
    p95_response_time_ms DECIMAL(10, 2) DEFAULT 0.00,
    p99_response_time_ms DECIMAL(10, 2) DEFAULT 0.00,
    
    -- Resource usage
    cpu_usage_percent DECIMAL(5, 2) NULL,
    memory_usage_mb DECIMAL(10, 2) NULL,
    
    PRIMARY KEY (service_name, metric_time)
);

SELECT create_hypertable('system_metrics', 'metric_time', chunk_time_interval => INTERVAL '1 hour');

CREATE INDEX idx_system_metrics_service ON system_metrics (service_name, metric_time DESC);

SELECT add_retention_policy('system_metrics', INTERVAL '30 days');
ALTER TABLE system_metrics SET (timescaledb.compress);
SELECT add_compression_policy('system_metrics', INTERVAL '7 days');
```

---
## Er diagram
```mermaid
    erDiagram
    events ||--o{ event_attributes : has
    
    events {
        timestamp event_time PK
        string event_id UK
        string event_type
        bigint user_id
        string session_id
        string page_url
        string referrer
        json user_agent
        string ip_address
        string country
        string city
        json event_data
        timestamp created_at
    }
    
    event_attributes {
        timestamp event_time FK
        string event_id FK
        string attribute_key
        string attribute_value
    }
    
    product_metrics {
        date metric_date PK
        bigint product_id PK
        integer views
        integer add_to_cart
        integer purchases
        decimal revenue
        decimal avg_price
        integer unique_visitors
        decimal conversion_rate
    }
    
    user_metrics {
        date metric_date PK
        bigint user_id PK
        integer sessions
        integer page_views
        integer orders
        decimal revenue
        integer products_viewed
        integer cart_additions
    }
    
    revenue_metrics {
        timestamp hour_timestamp PK
        decimal total_revenue
        integer total_orders
        decimal avg_order_value
        integer unique_customers
        integer new_customers
        integer returning_customers
    }
```
---

## API Endpoints

### Base Path: `/api/v1/analytics`

#### 1. Track Event

```http
POST /api/v1/analytics/events
Authorization: Bearer <token>
Content-Type: application/json

{
  "event_type": "product_view",
  "event_category": "user_behavior",
  "properties": {
    "product_id": 101,
    "product_name": "Sony WH-1000XM5",
    "category": "Electronics",
    "price": 399.99,
    "page_url": "/products/101"
  },
  "session_id": "sess_abc123",
  "device_type": "mobile"
}
```

**Event Types**:
- `page_view`, `product_view`, `category_view`
- `search`, `add_to_cart`, `remove_from_cart`
- `checkout_start`, `purchase`, `order_complete`
- `review_submit`, `wishlist_add`

**Response**: `201 Created`
```json
{
  "success": true,
  "data": {
    "event_id": "evt_abc123",
    "tracked_at": "2026-01-10T10:30:00Z"
  }
}
```

---

#### 2. Get Product Analytics

```http
GET /api/v1/analytics/products/{product_id}?period=7d
Authorization: Bearer <admin_token>
```

**Periods**: `24h`, `7d`, `30d`, `90d`

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "product_id": 101,
    "period": "7d",
    "metrics": {
      "views": 12500,
      "unique_visitors": 8200,
      "add_to_cart": 1250,
      "purchases": 450,
      "revenue": 179995.50,
      "conversion_rate": 3.6,
      "cart_conversion_rate": 10.0,
      "purchase_conversion_rate": 36.0,
      "avg_time_on_page_seconds": 125
    },
    "trends": {
      "views_change": 15.5,
      "purchases_change": 12.3
    },
    "time_series": [
      {
        "date": "2026-01-03",
        "views": 1800,
        "purchases": 65
      },
      {
        "date": "2026-01-04",
        "views": 1750,
        "purchases": 62
      }
    ]
  }
}
```

---

#### 3. Get Dashboard Summary

```http
GET /api/v1/analytics/dashboard?period=today
Authorization: Bearer <admin_token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "period": "today",
    "overview": {
      "revenue": 125450.50,
      "orders": 450,
      "customers": 380,
      "avg_order_value": 278.78,
      "conversion_rate": 3.2
    },
    "comparisons": {
      "revenue_change": 12.5,
      "orders_change": 8.3,
      "customers_change": 15.2
    },
    "top_products": [
      {
        "product_id": 101,
        "name": "Sony WH-1000XM5",
        "revenue": 17999.55,
        "units_sold": 45
      }
    ],
    "top_categories": [
      {
        "category": "Electronics",
        "revenue": 78500.00,
        "orders": 280
      }
    ],
    "traffic_sources": [
      {
        "source": "organic",
        "visitors": 8500,
        "conversion_rate": 3.5
      },
      {
        "source": "paid",
        "visitors": 4200,
        "conversion_rate": 4.2
      }
    ]
  }
}
```

---

#### 4. Get Revenue Report

```http
GET /api/v1/analytics/revenue?start_date=2026-01-01&end_date=2026-01-09&group_by=day
Authorization: Bearer <admin_token>
```

**Query Parameters**:
- `start_date` (date, required)
- `end_date` (date, required)
- `group_by` (string) - `hour`, `day`, `week`, `month`
- `category` (string, optional)
- `country` (string, optional)

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "period": {
      "start": "2026-01-01",
      "end": "2026-01-09"
    },
    "summary": {
      "total_revenue": 850340.50,
      "total_orders": 3250,
      "avg_order_value": 261.64,
      "total_customers": 2800
    },
    "time_series": [
      {
        "date": "2026-01-01",
        "revenue": 95450.50,
        "orders": 365,
        "customers": 310
      },
      {
        "date": "2026-01-02",
        "revenue": 98120.00,
        "orders": 378,
        "customers": 325
      }
    ]
  }
}
```

---

#### 5. Get User Behavior Funnel

```http
GET /api/v1/analytics/funnel?period=7d
Authorization: Bearer <admin_token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "period": "7d",
    "funnel": [
      {
        "step": "product_view",
        "users": 125000,
        "conversion_rate": 100.0
      },
      {
        "step": "add_to_cart",
        "users": 12500,
        "conversion_rate": 10.0,
        "drop_off": 90.0
      },
      {
        "step": "checkout_start",
        "users": 6250,
        "conversion_rate": 50.0,
        "drop_off": 50.0
      },
      {
        "step": "purchase",
        "users": 4500,
        "conversion_rate": 72.0,
        "drop_off": 28.0
      }
    ],
    "overall_conversion": 3.6
  }
}
```

---

#### 6. Get Customer Cohort Analysis

```http
GET /api/v1/analytics/cohorts?cohort_type=monthly&start_month=2025-06
Authorization: Bearer <admin_token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "cohort_type": "monthly",
    "cohorts": [
      {
        "cohort_month": "2025-06",
        "total_customers": 1250,
        "retention": {
          "month_0": 100.0,
          "month_1": 45.2,
          "month_2": 32.5,
          "month_3": 28.8,
          "month_4": 25.6,
          "month_5": 23.4,
          "month_6": 21.8
        },
        "revenue_per_customer": {
          "month_0": 125.50,
          "month_1": 89.30,
          "month_2": 112.45
        }
      }
    ]
  }
}
```

---

#### 7. Export Analytics Data

```http
POST /api/v1/analytics/export
Authorization: Bearer <admin_token>
Content-Type: application/json

{
  "report_type": "revenue",
  "start_date": "2026-01-01",
  "end_date": "2026-01-09",
  "format": "csv"
}
```

**Formats**: `csv`, `xlsx`, `json`

**Response**: `202 Accepted`
```json
{
  "success": true,
  "data": {
    "export_id": "exp_abc123",
    "status": "processing",
    "estimated_time": 60
  },
  "message": "Export is being generated. You'll receive an email when it's ready."
}
```

---

## System Flows

### 1. Event Tracking Flow

```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant Gateway
    participant AnalyticsSvc as Analytics Service
    participant TimescaleDB
    participant Redis
    participant Kafka

    User->>Frontend: Perform action (view product)
    Frontend->>Frontend: Capture event data
    Frontend->>Gateway: POST /api/v1/analytics/events
    Gateway->>AnalyticsSvc: Forward event
    
    AnalyticsSvc->>AnalyticsSvc: Validate event data
    AnalyticsSvc->>TimescaleDB: INSERT INTO events
    TimescaleDB-->>AnalyticsSvc: Event inserted
    
    AnalyticsSvc->>Redis: INCR event:count:{type}:today
    AnalyticsSvc->>Kafka: Publish event for streaming
    
    AnalyticsSvc-->>Gateway: 201 Created
    Gateway-->>Frontend: Success
```

---

### 2. Real-Time Dashboard Query Flow

```mermaid
sequenceDiagram
    actor Admin
    participant AdminUI
    participant Gateway
    participant AnalyticsSvc as Analytics Service
    participant Redis
    participant TimescaleDB

    Admin->>AdminUI: Open dashboard
    AdminUI->>Gateway: GET /api/v1/analytics/dashboard?period=today
    Gateway->>AnalyticsSvc: Forward request
    
    AnalyticsSvc->>Redis: GET dashboard:today
    
    alt Cache Hit
        Redis-->>AnalyticsSvc: Cached data
        AnalyticsSvc-->>Gateway: Return cached dashboard
    else Cache Miss
        AnalyticsSvc->>TimescaleDB: Query continuous aggregates
        TimescaleDB-->>AnalyticsSvc: Aggregated metrics
        AnalyticsSvc->>Redis: SET dashboard:today (TTL: 5 min)
        AnalyticsSvc-->>Gateway: Return dashboard data
    end
    
    Gateway-->>AdminUI: Dashboard data
    AdminUI->>Admin: Display metrics & charts
```

---

### 3. Product Analytics Query Flow

```mermaid
sequenceDiagram
    actor Admin
    participant AdminUI
    participant Gateway
    participant AnalyticsSvc as Analytics Service
    participant Redis
    participant TimescaleDB

    Admin->>AdminUI: View product analytics (ID: 101)
    AdminUI->>Gateway: GET /api/v1/analytics/products/101?period=7d
    Gateway->>AnalyticsSvc: Forward request
    
    AnalyticsSvc->>Redis: GET analytics:product:101:7d
    
    alt Cache Hit
        Redis-->>AnalyticsSvc: Cached analytics
    else Cache Miss
        AnalyticsSvc->>TimescaleDB: Query product_metrics_hourly
        TimescaleDB-->>AnalyticsSvc: Product metrics
        AnalyticsSvc->>TimescaleDB: Query product_metrics_daily
        TimescaleDB-->>AnalyticsSvc: Trend data
        AnalyticsSvc->>AnalyticsSvc: Calculate conversion rates
        AnalyticsSvc->>Redis: SETEX analytics:product:101:7d 300
    end
    
    AnalyticsSvc-->>Gateway: Product analytics
    Gateway-->>AdminUI: Analytics data
    AdminUI->>Admin: Display charts & metrics
```

---

### 4. Data Compression & Retention Flow

```mermaid
sequenceDiagram
    participant CronJob
    participant TimescaleDB
    participant Storage

    loop Every Hour
        CronJob->>TimescaleDB: Check for chunks eligible for compression
        TimescaleDB->>TimescaleDB: Identify chunks older than 7 days
        TimescaleDB->>TimescaleDB: Compress chunks (columnar format)
        TimescaleDB->>Storage: Save compressed data
        Note over TimescaleDB: 90%+ storage reduction
    end
    
    loop Daily
        CronJob->>TimescaleDB: Check retention policies
        TimescaleDB->>TimescaleDB: Identify data older than 90 days
        TimescaleDB->>TimescaleDB: DELETE old chunks
        Note over TimescaleDB: Automatic data lifecycle
    end
```

---

## Inter-Service Communication

### Services Called by Analytics Service

1. **Product Service**
   - **Purpose**: Enrich event data with product details
   - **Endpoint**: `GET /api/v1/products/{id}`
   - **Protocol**: REST (async)

2. **User Service**
   - **Purpose**: Get user demographics for segmentation
   - **Endpoint**: `GET /api/v1/users/{id}`
   - **Protocol**: REST (async)

### Services That Call Analytics Service

1. **All Services**
   - **Purpose**: Track events and metrics
   - **Endpoint**: `POST /api/v1/analytics/events`
   - **Protocol**: REST (async via queue)

2. **Admin Dashboard**
   - **Purpose**: Display analytics and reports
   - **Endpoints**: All GET endpoints
   - **Protocol**: REST (sync)

### Event Publishing

Analytics Service publishes these events to Kafka:

- `analytics.event.tracked`
- `analytics.metrics.calculated`
- `analytics.anomaly.detected`

**Example Event**:
```json
{
  "event_type": "analytics.event.tracked",
  "timestamp": "2026-01-10T10:30:00Z",
  "data": {
    "event_id": "evt_abc123",
    "event_type": "product_view",
    "user_id": 12345,
    "product_id": 101
  }
}
```

---

## Error Handling

### Error Response Format

```json
{
  "success": false,
  "error": {
    "code": "INVALID_EVENT_TYPE",
    "message": "Event type 'invalid_event' is not supported",
    "details": {
      "event_type": "invalid_event",
      "supported_types": ["page_view", "product_view", "purchase"]
    }
  },
  "timestamp": "2026-01-10T10:30:00Z",
  "request_id": "req_abc123"
}
```

### Common Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `INVALID_EVENT_TYPE` | 400 | Unsupported event type |
| `MISSING_REQUIRED_FIELD` | 400 | Required field missing |
| `INVALID_DATE_RANGE` | 400 | Invalid date range |
| `UNAUTHORIZED_ACCESS` | 403 | Admin access required |
| `PRODUCT_NOT_FOUND` | 404 | Product does not exist |
| `EXPORT_FAILED` | 500 | Data export failed |
| `DATABASE_ERROR` | 500 | TimescaleDB error |

---

## Performance Considerations

### Caching Strategy

1. **Dashboard Data**: Redis cache (5 min TTL)
2. **Product Analytics**: Redis cache (5 min TTL)
3. **Revenue Reports**: Redis cache (15 min TTL)
4. **Real-time Counters**: Redis (updated on every event)

### Optimization Techniques

1. **Continuous Aggregates**
   - Pre-compute hourly and daily rollups
   - Sub-second query performance
   - Automatic refresh every 5 minutes

2. **Compression**
   - Compress chunks older than 7 days
   - 90%+ storage reduction
   - Columnar compression format

3. **Partitioning**
   - Time-based partitioning (1 day chunks)
   - Space partitioning by user_id/product_id
   - Parallel query execution

4. **Batch Processing**
   - Batch insert events (1000 per batch)
   - Use COPY for bulk imports
   - Async processing via queue

### Monitoring Metrics

- **Event ingestion rate**: Target >500K events/sec
- **Query latency**: P95 < 100ms, P99 < 500ms
- **Cache hit rate**: >80%
- **Compression ratio**: >90%
- **Disk usage**: Monitor chunk sizes

### Scaling Strategy

1. **Horizontal Scaling**: Deploy multiple Analytics Service instances
2. **TimescaleDB Clustering**: Multi-node deployment for high availability
3. **Read Replicas**: For heavy analytical queries
4. **Kafka Partitioning**: Distribute event ingestion load

---

## Security Considerations

### Authentication & Authorization

- All endpoints require valid JWT token
- Admin endpoints require admin role
- Event tracking endpoints accept service tokens

### Data Protection

- PII data anonymized in analytics
- IP addresses hashed before storage
- Encrypted connections (TLS)

### Rate Limiting

- Event tracking: 1000 events/min per user
- Dashboard queries: 100 requests/min per admin

---

## Testing Strategy

### Unit Tests
- Event validation logic
- Metric calculation formulas
- Date range validation

### Integration Tests
- TimescaleDB hypertable operations
- Continuous aggregate refresh
- Redis caching

### Load Tests
- 500K events/second ingestion
- 1000 concurrent dashboard queries
- Compression & retention policies

---

## Deployment

### Environment Variables

```bash
# TimescaleDB
TIMESCALEDB_HOST=timescaledb:5432
TIMESCALEDB_DATABASE=analytics_db
TIMESCALEDB_USER=analytics_user
TIMESCALEDB_PASSWORD=secret

# Redis
REDIS_HOST=redis-cluster:6379
REDIS_PASSWORD=secret
REDIS_DB=1

# Kafka
KAFKA_BROKERS=kafka-1:9092,kafka-2:9092
KAFKA_TOPIC_PREFIX=ecommerce

# Service URLs
PRODUCT_SERVICE_URL=http://product-service:8000
USER_SERVICE_URL=http://user-service:8001

# Config
PORT=9010
LOG_LEVEL=info
EVENT_BATCH_SIZE=1000
CACHE_TTL_SECONDS=300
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
    "timescaledb": "ok",
    "redis": "ok",
    "kafka": "ok"
  },
  "metrics": {
    "events_per_second": 45000,
    "cache_hit_rate": 85.5
  },
  "uptime": 86400
}
```

---

## Future Enhancements

1. **Predictive Analytics**: ML-powered forecasting
2. **Anomaly Detection**: Real-time alert system
3. **Custom Dashboards**: User-defined metrics
4. **Real-time Streaming**: WebSocket updates
5. **Multi-tenancy**: Per-tenant analytics
6. **Data Warehouse Integration**: BigQuery, Snowflake
7. **Advanced Segmentation**: Behavioral cohorts
8. **A/B Testing Integration**: Experiment tracking
