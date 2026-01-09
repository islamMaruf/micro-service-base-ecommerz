# Reporting Service - Complete Documentation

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

**Service Name**: Reporting Service  
**Technology**: Python 3.11+ with FastAPI  
**Primary Database**: PostgreSQL 15+  
**Secondary Database**: ClickHouse 23.12+ (OLAP)  
**Cache**: Redis  
**Purpose**: Complex reports, business intelligence, scheduled reports, data exports  
**Port**: 9011  
**Repository**: `reporting-service/`

### Key Features
- ✅ Complex OLAP queries on historical data
- ✅ Scheduled report generation (daily, weekly, monthly)
- ✅ Multi-format exports (PDF, Excel, CSV)
- ✅ Custom report builder
- ✅ Data warehouse integration
- ✅ Executive dashboards
- ✅ Business intelligence metrics
- ✅ Cohort analysis and customer lifetime value
- ✅ Product performance reports

### Architecture Strategy

#### Two-Database Approach

1. **PostgreSQL (Metadata & Config)**:
   - Report definitions and schedules
   - User preferences
   - Report history and audit logs
   - Fast transactional operations

2. **ClickHouse (Data Warehouse)**:
   - Columnar storage for fast aggregations
   - Historical order data (2+ years)
   - Complex OLAP queries (50-200ms)
   - Materialized views for common reports
   - CDC pipeline from operational databases

---

## Database Design

### PostgreSQL Schema (Metadata)

#### 1. `report_definitions` Table
**Purpose**: Store custom report configurations

```sql
CREATE TABLE report_definitions (
    id BIGSERIAL PRIMARY KEY,
    report_id VARCHAR(50) UNIQUE NOT NULL,
    
    -- Report metadata
    name VARCHAR(255) NOT NULL,
    description TEXT,
    category VARCHAR(100) NOT NULL COMMENT 'sales, inventory, customer, product',
    
    -- Report configuration
    report_type VARCHAR(50) NOT NULL COMMENT 'tabular, chart, pivot, dashboard',
    data_source VARCHAR(50) NOT NULL COMMENT 'orders, products, customers',
    
    -- Query definition
    query_template TEXT NOT NULL,
    parameters JSONB DEFAULT '{}'::jsonb,
    
    -- Visualization
    visualization_config JSONB DEFAULT '{}'::jsonb,
    
    -- Access control
    created_by BIGINT NOT NULL,
    is_public BOOLEAN DEFAULT FALSE,
    allowed_roles VARCHAR(50)[] DEFAULT ARRAY['admin']::VARCHAR[],
    
    -- Status
    status VARCHAR(20) DEFAULT 'active' CHECK (status IN ('active', 'archived', 'draft')),
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    INDEX idx_report_category (category),
    INDEX idx_report_status (status),
    INDEX idx_report_created_by (created_by)
);
```

---

#### 2. `scheduled_reports` Table
**Purpose**: Report scheduling and automation

```sql
CREATE TABLE scheduled_reports (
    id BIGSERIAL PRIMARY KEY,
    schedule_id VARCHAR(50) UNIQUE NOT NULL,
    
    -- Report reference
    report_definition_id BIGINT NOT NULL,
    
    -- Schedule configuration
    schedule_type VARCHAR(20) NOT NULL CHECK (schedule_type IN ('once', 'daily', 'weekly', 'monthly')),
    cron_expression VARCHAR(100) NULL,
    timezone VARCHAR(50) DEFAULT 'UTC',
    
    -- Delivery
    delivery_method VARCHAR(20) NOT NULL CHECK (delivery_method IN ('email', 'download', 'api')),
    recipients TEXT[] DEFAULT ARRAY[]::TEXT[],
    
    -- Parameters
    report_parameters JSONB DEFAULT '{}'::jsonb,
    
    -- Output format
    output_format VARCHAR(10) DEFAULT 'pdf' CHECK (output_format IN ('pdf', 'xlsx', 'csv', 'json')),
    
    -- Status
    is_active BOOLEAN DEFAULT TRUE,
    last_run_at TIMESTAMP NULL,
    next_run_at TIMESTAMP NULL,
    
    -- Ownership
    created_by BIGINT NOT NULL,
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (report_definition_id) REFERENCES report_definitions(id) ON DELETE CASCADE,
    INDEX idx_schedule_next_run (next_run_at) WHERE is_active = TRUE,
    INDEX idx_schedule_created_by (created_by)
);
```

---

#### 3. `report_executions` Table
**Purpose**: Track report execution history

```sql
CREATE TABLE report_executions (
    id BIGSERIAL PRIMARY KEY,
    execution_id VARCHAR(50) UNIQUE NOT NULL,
    
    -- Report reference
    report_definition_id BIGINT NOT NULL,
    schedule_id BIGINT NULL,
    
    -- Execution details
    status VARCHAR(20) DEFAULT 'pending' CHECK (status IN ('pending', 'running', 'completed', 'failed')),
    
    -- Performance metrics
    started_at TIMESTAMP NOT NULL,
    completed_at TIMESTAMP NULL,
    execution_time_ms INT NULL,
    
    -- Results
    row_count INT NULL,
    file_size_bytes BIGINT NULL,
    file_url TEXT NULL,
    
    -- Error handling
    error_message TEXT NULL,
    error_stack TEXT NULL,
    
    -- Execution context
    executed_by BIGINT NOT NULL,
    parameters JSONB DEFAULT '{}'::jsonb,
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (report_definition_id) REFERENCES report_definitions(id) ON DELETE CASCADE,
    FOREIGN KEY (schedule_id) REFERENCES scheduled_reports(id) ON DELETE SET NULL,
    INDEX idx_execution_status (status),
    INDEX idx_execution_created (created_at)
);
```

---

#### 4. `report_templates` Table
**Purpose**: Pre-built report templates

```sql
CREATE TABLE report_templates (
    id BIGSERIAL PRIMARY KEY,
    template_id VARCHAR(50) UNIQUE NOT NULL,
    
    -- Template metadata
    name VARCHAR(255) NOT NULL,
    description TEXT,
    category VARCHAR(100) NOT NULL,
    
    -- Template content
    html_template TEXT NULL,
    css_styles TEXT NULL,
    
    -- Configuration
    default_parameters JSONB DEFAULT '{}'::jsonb,
    
    -- Status
    is_active BOOLEAN DEFAULT TRUE,
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    INDEX idx_template_category (category),
    INDEX idx_template_active (is_active)
);
```

---

### ClickHouse Schema (Data Warehouse)

#### 1. `orders_fact` Table
**Purpose**: Order transactions (fact table)

```sql
CREATE TABLE orders_fact (
    order_id UInt64,
    order_date DateTime,
    user_id UInt64,
    
    -- Financial
    subtotal Decimal(12, 2),
    tax Decimal(12, 2),
    shipping Decimal(12, 2),
    discount Decimal(12, 2),
    total Decimal(12, 2),
    
    -- Dimensions
    payment_method LowCardinality(String),
    order_status LowCardinality(String),
    currency FixedString(3),
    
    -- Location
    country_code FixedString(2),
    city String,
    
    -- Product details (arrays for order items)
    product_ids Array(UInt64),
    product_categories Array(String),
    product_quantities Array(UInt16),
    product_prices Array(Decimal(12, 2)),
    
    -- Timestamps
    created_at DateTime DEFAULT now(),
    updated_at DateTime DEFAULT now()
)
ENGINE = MergeTree()
PARTITION BY toYYYYMM(order_date)
ORDER BY (order_date, order_id)
SETTINGS index_granularity = 8192;

-- TTL: Keep 2 years
ALTER TABLE orders_fact MODIFY TTL order_date + INTERVAL 2 YEAR;
```

---

#### 2. `products_dimension` Table
**Purpose**: Product reference data (SCD Type 2)

```sql
CREATE TABLE products_dimension (
    product_id UInt64,
    product_name String,
    category String,
    brand String,
    base_price Decimal(10, 2),
    
    -- Timestamps
    valid_from DateTime,
    valid_to DateTime DEFAULT toDateTime('2099-12-31'),
    is_current UInt8 DEFAULT 1
)
ENGINE = ReplacingMergeTree(valid_to)
ORDER BY (product_id, valid_from);
```

---

#### 3. `users_dimension` Table
**Purpose**: User reference data (SCD Type 2)

```sql
CREATE TABLE users_dimension (
    user_id UInt64,
    email String,
    user_type LowCardinality(String) COMMENT 'guest, registered, premium',
    country_code FixedString(2),
    registration_date Date,
    
    -- SCD Type 2
    valid_from DateTime,
    valid_to DateTime DEFAULT toDateTime('2099-12-31'),
    is_current UInt8 DEFAULT 1
)
ENGINE = ReplacingMergeTree(valid_to)
ORDER BY (user_id, valid_from);
```

---

#### 4. Materialized Views

```sql
-- Daily sales summary
CREATE MATERIALIZED VIEW sales_daily_mv
ENGINE = SummingMergeTree()
PARTITION BY toYYYYMM(order_date)
ORDER BY (order_date, country_code, product_category)
AS SELECT
    toDate(order_date) AS order_date,
    country_code,
    arrayJoin(product_categories) AS product_category,
    count() AS order_count,
    sum(total) AS total_revenue,
    sum(discount) AS total_discount,
    avg(total) AS avg_order_value
FROM orders_fact
GROUP BY order_date, country_code, product_category;

-- Top products by revenue
CREATE MATERIALIZED VIEW top_products_mv
ENGINE = AggregatingMergeTree()
PARTITION BY toYYYYMM(order_date)
ORDER BY (order_date, product_id)
AS SELECT
    toDate(order_date) AS order_date,
    arrayJoin(product_ids) AS product_id,
    sumState(arraySum(product_prices)) AS total_revenue,
    countState() AS order_count
FROM orders_fact
GROUP BY order_date, product_id;

-- User lifetime value
CREATE MATERIALIZED VIEW user_ltv_mv
ENGINE = SummingMergeTree()
ORDER BY user_id
AS SELECT
    user_id,
    count() AS total_orders,
    sum(total) AS lifetime_value,
    min(order_date) AS first_order_date,
    max(order_date) AS last_order_date,
    avg(total) AS avg_order_value
FROM orders_fact
GROUP BY user_id;
```

---

## API Endpoints

### Base Path: `/api/v1/reports`

#### 1. Get Available Reports

```http
GET /api/v1/reports?category=sales&page=1&limit=20
Authorization: Bearer <admin_token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "report_id": "sales_daily",
      "name": "Daily Sales Report",
      "description": "Daily revenue breakdown by category and country",
      "category": "sales",
      "report_type": "tabular",
      "is_public": true,
      "created_at": "2025-12-01T10:00:00Z"
    },
    {
      "id": 2,
      "report_id": "top_products",
      "name": "Top Products by Revenue",
      "description": "Best-selling products in last 30 days",
      "category": "product",
      "report_type": "chart",
      "is_public": true,
      "created_at": "2025-12-01T10:00:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 45,
    "pages": 3
  }
}
```

---

#### 2. Generate Report

```http
POST /api/v1/reports/{report_id}/generate
Authorization: Bearer <admin_token>
Content-Type: application/json

{
  "parameters": {
    "start_date": "2026-01-01",
    "end_date": "2026-01-09",
    "category": "Electronics"
  },
  "output_format": "pdf"
}
```

**Response**: `202 Accepted`
```json
{
  "success": true,
  "data": {
    "execution_id": "exec_abc123",
    "status": "processing",
    "estimated_time_seconds": 30
  },
  "message": "Report is being generated. Check status at /api/v1/reports/executions/exec_abc123"
}
```

---

#### 3. Get Report Execution Status

```http
GET /api/v1/reports/executions/{execution_id}
Authorization: Bearer <admin_token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "execution_id": "exec_abc123",
    "report_id": "sales_daily",
    "report_name": "Daily Sales Report",
    "status": "completed",
    "started_at": "2026-01-10T10:00:00Z",
    "completed_at": "2026-01-10T10:00:25Z",
    "execution_time_ms": 25000,
    "row_count": 1250,
    "file_size_bytes": 2457600,
    "download_url": "https://cdn.ecommerz.com/reports/exec_abc123.pdf",
    "expires_at": "2026-01-17T10:00:25Z"
  }
}
```

---

#### 4. Download Report

```http
GET /api/v1/reports/executions/{execution_id}/download
Authorization: Bearer <admin_token>
```

**Response**: `200 OK` with file attachment

---

#### 5. Create Custom Report

```http
POST /api/v1/reports
Authorization: Bearer <admin_token>
Content-Type: application/json

{
  "name": "Custom Sales Report",
  "description": "Sales by product category and country",
  "category": "sales",
  "report_type": "tabular",
  "data_source": "orders",
  "query_template": "SELECT country_code, category, SUM(revenue) FROM sales_daily_mv WHERE order_date >= {{start_date}} AND order_date <= {{end_date}} GROUP BY country_code, category",
  "parameters": {
    "start_date": {
      "type": "date",
      "required": true
    },
    "end_date": {
      "type": "date",
      "required": true
    }
  },
  "is_public": false
}
```

**Response**: `201 Created`
```json
{
  "success": true,
  "data": {
    "report_id": "custom_sales_001",
    "name": "Custom Sales Report",
    "status": "active"
  }
}
```

---

#### 6. Schedule Report

```http
POST /api/v1/reports/{report_id}/schedules
Authorization: Bearer <admin_token>
Content-Type: application/json

{
  "schedule_type": "weekly",
  "cron_expression": "0 9 * * MON",
  "timezone": "America/New_York",
  "delivery_method": "email",
  "recipients": ["admin@ecommerz.com", "manager@ecommerz.com"],
  "output_format": "xlsx",
  "report_parameters": {
    "period": "last_7_days"
  }
}
```

**Response**: `201 Created`
```json
{
  "success": true,
  "data": {
    "schedule_id": "sched_abc123",
    "report_id": "sales_daily",
    "schedule_type": "weekly",
    "next_run_at": "2026-01-13T09:00:00-05:00",
    "is_active": true
  }
}
```

---

#### 7. Get Scheduled Reports

```http
GET /api/v1/reports/schedules?active=true
Authorization: Bearer <admin_token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": [
    {
      "schedule_id": "sched_abc123",
      "report_id": "sales_daily",
      "report_name": "Daily Sales Report",
      "schedule_type": "weekly",
      "next_run_at": "2026-01-13T09:00:00-05:00",
      "last_run_at": "2026-01-06T09:00:00-05:00",
      "last_status": "completed",
      "is_active": true
    }
  ]
}
```

---

#### 8. Delete Scheduled Report

```http
DELETE /api/v1/reports/schedules/{schedule_id}
Authorization: Bearer <admin_token>
```

**Response**: `204 No Content`

---

#### 9. Sales Dashboard Report

```http
POST /api/v1/reports/dashboard/sales
Authorization: Bearer <admin_token>
Content-Type: application/json

{
  "start_date": "2026-01-01",
  "end_date": "2026-01-09",
  "output_format": "pdf"
}
```

**Response**: `202 Accepted`

---

#### 10. Customer Lifetime Value Report

```http
POST /api/v1/reports/customers/ltv
Authorization: Bearer <admin_token>
Content-Type: application/json

{
  "min_orders": 3,
  "top_n": 1000,
  "output_format": "xlsx"
}
```

**Response**: `202 Accepted`

---

## System Flows

### 1. Generate Report Flow

```mermaid
sequenceDiagram
    actor Admin
    participant AdminUI
    participant Gateway
    participant ReportingSvc as Reporting Service
    participant PostgreSQL
    participant ClickHouse
    participant Redis
    participant S3

    Admin->>AdminUI: Request report
    AdminUI->>Gateway: POST /api/v1/reports/{id}/generate
    Gateway->>ReportingSvc: Forward request
    
    ReportingSvc->>PostgreSQL: Create execution record
    PostgreSQL-->>ReportingSvc: Execution ID
    
    ReportingSvc-->>Gateway: 202 Accepted {execution_id}
    Gateway-->>AdminUI: Processing
    AdminUI->>Admin: Show "Report generating..."
    
    ReportingSvc->>Redis: SET execution:status:exec_abc123 "running"
    ReportingSvc->>ClickHouse: Execute query
    ClickHouse-->>ReportingSvc: Result set (1250 rows)
    
    ReportingSvc->>ReportingSvc: Generate PDF/Excel
    ReportingSvc->>S3: Upload report file
    S3-->>ReportingSvc: File URL
    
    ReportingSvc->>PostgreSQL: Update execution (completed, file_url)
    ReportingSvc->>Redis: SET execution:status:exec_abc123 "completed"
    
    Note over AdminUI: Admin polls for status
    AdminUI->>Gateway: GET /api/v1/reports/executions/exec_abc123
    Gateway->>ReportingSvc: Check status
    ReportingSvc->>Redis: GET execution:status:exec_abc123
    Redis-->>ReportingSvc: "completed"
    ReportingSvc-->>AdminUI: Report ready with download URL
    AdminUI->>Admin: Show download button
```

---

### 2. Scheduled Report Execution Flow

```mermaid
sequenceDiagram
    participant CronJob
    participant ReportingSvc as Reporting Service
    participant PostgreSQL
    participant ClickHouse
    participant S3
    participant EmailService

    loop Every Minute
        CronJob->>ReportingSvc: Check scheduled reports
        ReportingSvc->>PostgreSQL: SELECT WHERE next_run_at <= NOW()
        PostgreSQL-->>ReportingSvc: Scheduled reports (2 found)
        
        loop For each scheduled report
            ReportingSvc->>PostgreSQL: Get report definition
            ReportingSvc->>ClickHouse: Execute query with parameters
            ClickHouse-->>ReportingSvc: Data
            
            ReportingSvc->>ReportingSvc: Generate report (PDF/Excel)
            ReportingSvc->>S3: Upload file
            S3-->>ReportingSvc: File URL
            
            ReportingSvc->>PostgreSQL: Create execution record
            
            alt Delivery: Email
                ReportingSvc->>EmailService: Send email with attachment
            end
            
            ReportingSvc->>PostgreSQL: Update schedule (next_run_at)
        end
    end
```

---

### 3. Custom Report Creation Flow

```mermaid
sequenceDiagram
    actor Admin
    participant AdminUI
    participant Gateway
    participant ReportingSvc as Reporting Service
    participant PostgreSQL
    participant ClickHouse

    Admin->>AdminUI: Open report builder
    AdminUI->>Admin: Display query editor
    Admin->>AdminUI: Write custom query
    
    AdminUI->>Gateway: POST /api/v1/reports (validate)
    Gateway->>ReportingSvc: Validate query
    
    ReportingSvc->>ClickHouse: EXPLAIN query
    ClickHouse-->>ReportingSvc: Query plan (valid)
    
    ReportingSvc->>PostgreSQL: INSERT report_definitions
    PostgreSQL-->>ReportingSvc: Report ID
    
    ReportingSvc-->>Gateway: 201 Created
    Gateway-->>AdminUI: Success
    AdminUI->>Admin: Report saved
```

---

### 4. Data Warehouse ETL Flow (CDC Pipeline)

```mermaid
sequenceDiagram
    participant OrderDB as Order Service DB (MySQL)
    participant Debezium
    participant Kafka
    participant ClickHouse
    participant ReportingSvc as Reporting Service

    OrderDB->>Debezium: Detect data change (new order)
    Debezium->>Kafka: Publish CDC event
    Kafka->>ClickHouse: Stream to Kafka table engine
    
    ClickHouse->>ClickHouse: Materialized view transforms data
    ClickHouse->>ClickHouse: INSERT into orders_fact
    
    Note over ClickHouse: Data immediately available for reports
    
    ReportingSvc->>ClickHouse: Query orders_fact
    ClickHouse-->>ReportingSvc: Fresh data (<5 sec latency)
```

---

## Inter-Service Communication

### Services Called by Reporting Service

1. **Product Service**
   - **Purpose**: Get product metadata for enrichment
   - **Endpoint**: `GET /api/v1/products/{id}`
   - **Protocol**: REST (async)

2. **Notification Service**
   - **Purpose**: Send report delivery emails
   - **Endpoint**: `POST /api/v1/notifications/send`
   - **Protocol**: REST (async)

3. **Storage Service (MinIO/S3)**
   - **Purpose**: Store generated report files
   - **Protocol**: S3 API

### Services That Call Reporting Service

1. **Admin Dashboard**
   - **Purpose**: Display reports and analytics
   - **Endpoints**: All report endpoints
   - **Protocol**: REST (sync)

2. **Analytics Service**
   - **Purpose**: Historical data queries
   - **Endpoint**: Various report generation endpoints
   - **Protocol**: REST (sync)

### Event Publishing

Reporting Service publishes these events to Kafka:

- `reporting.report.generated`
- `reporting.schedule.executed`
- `reporting.export.completed`

**Example Event**:
```json
{
  "event_type": "reporting.report.generated",
  "timestamp": "2026-01-10T10:30:00Z",
  "data": {
    "execution_id": "exec_abc123",
    "report_id": "sales_daily",
    "status": "completed",
    "row_count": 1250,
    "file_url": "https://cdn.ecommerz.com/reports/exec_abc123.pdf"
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
    "code": "QUERY_TIMEOUT",
    "message": "Report query exceeded maximum execution time",
    "details": {
      "execution_id": "exec_abc123",
      "timeout_seconds": 300
    }
  },
  "timestamp": "2026-01-10T10:30:00Z",
  "request_id": "req_abc123"
}
```

### Common Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `REPORT_NOT_FOUND` | 404 | Report definition not found |
| `INVALID_PARAMETERS` | 400 | Invalid report parameters |
| `QUERY_TIMEOUT` | 504 | Query execution timeout |
| `INVALID_DATE_RANGE` | 400 | Invalid date range |
| `UNAUTHORIZED_ACCESS` | 403 | Admin access required |
| `EXECUTION_FAILED` | 500 | Report generation failed |
| `EXPORT_FORMAT_UNSUPPORTED` | 400 | Unsupported export format |

---

## Performance Considerations

### Caching Strategy

1. **Report Results**: Redis cache (1 hour TTL for common reports)
2. **Execution Status**: Redis (24 hours TTL)
3. **Report Definitions**: Redis (indefinite, invalidate on change)
4. **Materialized Views**: ClickHouse (pre-aggregated data)

### Optimization Techniques

1. **Materialized Views**
   - Pre-compute common aggregations
   - Daily, weekly, monthly rollups
   - 100x faster than raw queries

2. **Query Optimization**
   - Use materialized views instead of fact tables
   - Partition by date for time-based queries
   - Index frequently filtered columns

3. **Columnar Storage**
   - ClickHouse columnar format
   - Only read needed columns
   - 10:1 compression ratio

4. **Parallel Processing**
   - Multi-threaded report generation
   - Async file generation
   - Queue-based processing

### Monitoring Metrics

- **Query execution time**: P95 < 30s, P99 < 60s
- **Report generation success rate**: >98%
- **Cache hit rate**: >60%
- **Scheduled report success rate**: >99%
- **Average file size**: Track for optimization

### Scaling Strategy

1. **Horizontal Scaling**: Multiple Reporting Service instances
2. **ClickHouse Clustering**: Distributed query execution
3. **Worker Queue**: Separate report generation workers
4. **CDN for Reports**: Cache frequently accessed reports

---

## Security Considerations

### Authentication & Authorization

- All endpoints require admin JWT token
- Report access based on user roles
- Scheduled reports owned by creator

### Data Protection

- Encrypt sensitive data in reports
- Audit log all report executions
- Secure file storage (S3 encryption)

### Input Validation

- Parameterized queries (SQL injection prevention)
- Date range limits (max 2 years)
- File size limits (max 100MB)

---

## Testing Strategy

### Unit Tests
- Query template rendering
- Parameter validation
- Date range calculations

### Integration Tests
- ClickHouse query execution
- PDF/Excel generation
- S3 file upload

### Load Tests
- 100 concurrent report generations
- Large dataset queries (10M+ rows)
- Scheduled report execution

---

## Deployment

### Environment Variables

```bash
# PostgreSQL (Metadata)
POSTGRES_HOST=postgres:5432
POSTGRES_DATABASE=reporting_db
POSTGRES_USER=reporting_user
POSTGRES_PASSWORD=secret

# ClickHouse (Data Warehouse)
CLICKHOUSE_HOST=clickhouse:9000
CLICKHOUSE_DATABASE=warehouse_db
CLICKHOUSE_USER=default
CLICKHOUSE_PASSWORD=secret

# Redis
REDIS_HOST=redis-cluster:6379
REDIS_PASSWORD=secret
REDIS_DB=2

# S3/MinIO
S3_ENDPOINT=https://minio.ecommerz.com
S3_ACCESS_KEY=minioadmin
S3_SECRET_KEY=secret
S3_BUCKET=reports

# Email Service
EMAIL_SERVICE_URL=http://notification-service:9008

# Config
PORT=9011
LOG_LEVEL=info
QUERY_TIMEOUT_SECONDS=300
MAX_REPORT_SIZE_MB=100
REPORT_RETENTION_DAYS=30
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
    "postgresql": "ok",
    "clickhouse": "ok",
    "redis": "ok",
    "s3": "ok"
  },
  "metrics": {
    "active_executions": 3,
    "scheduled_reports": 25
  },
  "uptime": 86400
}
```

---

## Future Enhancements

1. **AI-Powered Insights**: Auto-generate insights from data
2. **Natural Language Queries**: Query builder with NLP
3. **Interactive Dashboards**: Real-time drill-down
4. **Data Visualization Library**: Custom charts and graphs
5. **Report Sharing**: Public report links
6. **Version Control**: Report definition versioning
7. **Collaborative Editing**: Multi-user report builder
8. **Mobile Optimization**: Responsive report layouts
