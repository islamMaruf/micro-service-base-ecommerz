# Reporting Service - OLAP & CDC Architecture

Complete specification for the Reporting Service using Python, ClickHouse OLAP, and Apache Flink CDC.

## Service Overview

```yaml
service: reporting-service
technology: Python 3.11+ with FastAPI
port: 8010
purpose: Advanced reporting, OLAP queries, business intelligence

key_features:
  - OLAP queries on ClickHouse
  - Real-time data ingestion via Apache Flink CDC
  - Complex report generation (PDF, Excel, CSV)
  - Ad-hoc query builder
  - Scheduled reporting jobs
  - Data visualization and charting
  - MinIO integration for report storage
  - Machine learning insights (optional)
```

## Architecture Diagram

```mermaid
graph TB
    subgraph "Data Sources"
        MYSQL_USER[(MySQL<br/>User DB)]
        MYSQL_ORDER[(MySQL<br/>Order DB)]
        MYSQL_PAYMENT[(MySQL<br/>Payment DB)]
        MONGO_PROD[(MongoDB<br/>Product DB)]
        MONGO_INV[(MongoDB<br/>Inventory DB)]
    end
    
    subgraph "CDC Pipeline - Apache Flink"
        FLINK_SRC[Flink CDC Sources<br/>Debezium Connectors]
        FLINK_TRANS[Flink Transformation<br/>Stream Processing]
        FLINK_SINK[Flink Sinks<br/>ClickHouse Writer]
    end
    
    subgraph "OLAP Data Warehouse"
        CLICKHOUSE[(ClickHouse<br/>Columnar OLAP)]
        FACT_ORDERS[Fact: Orders]
        FACT_TRANS[Fact: Transactions]
        FACT_EVENTS[Fact: Events]
        DIM_USERS[Dimension: Users]
        DIM_PRODUCTS[Dimension: Products]
    end
    
    subgraph "Reporting Service"
        API[FastAPI REST<br/>Port 8010]
        QUERY[Query Engine]
        REPORT_GEN[Report Generator]
        SCHEDULER[Job Scheduler<br/>APScheduler]
        CACHE[Redis Cache]
    end
    
    subgraph "Storage & Output"
        MINIO[MinIO<br/>Object Storage]
        KAFKA[Kafka<br/>Events]
    end
    
    MYSQL_USER -.->|CDC| FLINK_SRC
    MYSQL_ORDER -.->|CDC| FLINK_SRC
    MYSQL_PAYMENT -.->|CDC| FLINK_SRC
    MONGO_PROD -.->|CDC| FLINK_SRC
    MONGO_INV -.->|CDC| FLINK_SRC
    
    FLINK_SRC --> FLINK_TRANS
    FLINK_TRANS --> FLINK_SINK
    FLINK_SINK --> CLICKHOUSE
    
    CLICKHOUSE --> FACT_ORDERS
    CLICKHOUSE --> FACT_TRANS
    CLICKHOUSE --> DIM_USERS
    
    API --> QUERY
    QUERY --> CLICKHOUSE
    QUERY --> CACHE
    API --> REPORT_GEN
    REPORT_GEN --> MINIO
    API --> SCHEDULER
    
    REPORT_GEN -.->|Publish| KAFKA
```

## Apache Flink CDC Configuration

### Flink Job: MySQL CDC to ClickHouse

```python
# flink_cdc_jobs/mysql_orders_cdc.py
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.table import StreamTableEnvironment, EnvironmentSettings
from pyflink.table.descriptors import Schema, Kafka, ClickHouse

def create_orders_cdc_job():
    """
    CDC job to stream orders from MySQL to ClickHouse
    """
    # Create execution environment
    env = StreamExecutionEnvironment.get_execution_environment()
    env.set_parallelism(3)
    env.enable_checkpointing(10000)  # 10 seconds
    
    # Create table environment
    settings = EnvironmentSettings.new_instance() \
        .in_streaming_mode() \
        .build()
    table_env = StreamTableEnvironment.create(env, settings)
    
    # Create CDC source table (MySQL)
    table_env.execute_sql("""
        CREATE TABLE orders_source (
            order_id BIGINT,
            user_id BIGINT,
            order_date TIMESTAMP(3),
            total_amount DECIMAL(10, 2),
            status VARCHAR,
            payment_method VARCHAR,
            shipping_address STRING,
            created_at TIMESTAMP(3),
            updated_at TIMESTAMP(3),
            PRIMARY KEY (order_id) NOT ENFORCED
        ) WITH (
            'connector' = 'mysql-cdc',
            'hostname' = 'mysql-order-service',
            'port' = '3306',
            'username' = 'flink_cdc',
            'password' = '${CDC_PASSWORD}',
            'database-name' = 'order_db',
            'table-name' = 'orders',
            'server-id' = '5401-5404',
            'scan.startup.mode' = 'initial',
            'debezium.snapshot.mode' = 'initial'
        )
    """)
    
    # Create ClickHouse sink table
    table_env.execute_sql("""
        CREATE TABLE orders_sink (
            order_id UInt64,
            user_id UInt64,
            order_date DateTime,
            total_amount Decimal(10, 2),
            status String,
            payment_method String,
            shipping_address String,
            created_at DateTime,
            updated_at DateTime,
            _cdc_timestamp DateTime DEFAULT now()
        ) WITH (
            'connector' = 'clickhouse',
            'url' = 'clickhouse://clickhouse-cluster:8123',
            'database-name' = 'ecommerce_dw',
            'table-name' = 'fact_orders',
            'username' = 'default',
            'password' = '${CLICKHOUSE_PASSWORD}',
            'sink.batch-size' = '1000',
            'sink.flush-interval' = '5s',
            'sink.max-retries' = '3'
        )
    """)
    
    # Transform and insert
    table_env.execute_sql("""
        INSERT INTO orders_sink
        SELECT 
            order_id,
            user_id,
            order_date,
            total_amount,
            status,
            payment_method,
            shipping_address,
            created_at,
            updated_at
        FROM orders_source
    """)
    
    env.execute("MySQL Orders CDC to ClickHouse")

if __name__ == '__main__':
    create_orders_cdc_job()
```

### Flink Job: MongoDB CDC to ClickHouse

```python
# flink_cdc_jobs/mongo_products_cdc.py
from pyflink.datastream import StreamExecutionEnvironment
from pyflink.table import StreamTableEnvironment

def create_products_cdc_job():
    """
    CDC job to stream products from MongoDB to ClickHouse
    """
    env = StreamExecutionEnvironment.get_execution_environment()
    env.set_parallelism(2)
    env.enable_checkpointing(10000)
    
    table_env = StreamTableEnvironment.create(env)
    
    # MongoDB CDC source
    table_env.execute_sql("""
        CREATE TABLE products_source (
            _id STRING,
            sku STRING,
            name STRING,
            description STRING,
            price DECIMAL(10, 2),
            category STRING,
            stock INT,
            created_at TIMESTAMP(3),
            updated_at TIMESTAMP(3),
            PRIMARY KEY (_id) NOT ENFORCED
        ) WITH (
            'connector' = 'mongodb-cdc',
            'hosts' = 'mongodb-product-service:27017',
            'username' = 'flink_cdc',
            'password' = '${CDC_PASSWORD}',
            'database' = 'product_db',
            'collection' = 'products',
            'scan.startup.mode' = 'initial'
        )
    """)
    
    # ClickHouse sink
    table_env.execute_sql("""
        CREATE TABLE products_sink (
            product_id String,
            sku String,
            name String,
            price Decimal(10, 2),
            category String,
            stock Int32,
            updated_at DateTime
        ) WITH (
            'connector' = 'clickhouse',
            'url' = 'clickhouse://clickhouse-cluster:8123',
            'database-name' = 'ecommerce_dw',
            'table-name' = 'dim_products',
            'sink.batch-size' = '500'
        )
    """)
    
    table_env.execute_sql("""
        INSERT INTO products_sink
        SELECT 
            _id as product_id,
            sku,
            name,
            price,
            category,
            stock,
            updated_at
        FROM products_source
    """)
    
    env.execute("MongoDB Products CDC to ClickHouse")
```

### Flink Deployment Configuration

```yaml
# flink-deployment.yaml
apiVersion: flink.apache.org/v1beta1
kind: FlinkDeployment
metadata:
  name: flink-cdc-cluster
  namespace: messaging
spec:
  image: flink:1.18-scala_2.12-java11
  flinkVersion: v1_18
  flinkConfiguration:
    taskmanager.numberOfTaskSlots: "4"
    state.backend: rocksdb
    state.checkpoints.dir: s3://minio/flink-checkpoints
    state.savepoints.dir: s3://minio/flink-savepoints
    execution.checkpointing.interval: 10s
    execution.checkpointing.mode: EXACTLY_ONCE
    restart-strategy: fixed-delay
    restart-strategy.fixed-delay.attempts: "3"
    restart-strategy.fixed-delay.delay: 10s
  
  jobManager:
    resource:
      memory: "2048m"
      cpu: 1
    replicas: 1
    
  taskManager:
    resource:
      memory: "4096m"
      cpu: 2
    replicas: 3
  
  job:
    jarURI: s3://minio/flink-jobs/ecommerce-cdc-jobs.jar
    parallelism: 3
    upgradeMode: savepoint
    state: running
```

## ClickHouse Schema

### Fact Tables

```sql
-- Fact table: Orders
CREATE TABLE IF NOT EXISTS ecommerce_dw.fact_orders (
    order_id UInt64,
    user_id UInt64,
    order_date DateTime,
    total_amount Decimal(10, 2),
    status String,
    payment_method String,
    shipping_address String,
    created_at DateTime,
    updated_at DateTime,
    cdc_timestamp DateTime DEFAULT now()
) ENGINE = MergeTree()
PARTITION BY toYYYYMM(order_date)
ORDER BY (order_date, order_id)
TTL order_date + INTERVAL 5 YEAR;

-- Fact table: Transactions
CREATE TABLE IF NOT EXISTS ecommerce_dw.fact_transactions (
    transaction_id UInt64,
    order_id UInt64,
    payment_method String,
    amount Decimal(10, 2),
    status String,
    gateway String,
    transaction_date DateTime,
    cdc_timestamp DateTime DEFAULT now()
) ENGINE = MergeTree()
PARTITION BY toYYYYMM(transaction_date)
ORDER BY (transaction_date, transaction_id)
TTL transaction_date + INTERVAL 7 YEAR;

-- Fact table: Product Views (from Kafka)
CREATE TABLE IF NOT EXISTS ecommerce_dw.fact_product_views (
    view_id UUID,
    user_id Nullable(UInt64),
    product_id String,
    session_id String,
    view_date DateTime,
    device_type String,
    referrer String
) ENGINE = MergeTree()
PARTITION BY toYYYYMM(view_date)
ORDER BY (view_date, product_id)
TTL view_date + INTERVAL 1 YEAR;

-- Fact table: Cart Events
CREATE TABLE IF NOT EXISTS ecommerce_dw.fact_cart_events (
    event_id UUID,
    user_id UInt64,
    product_id String,
    action String,  -- 'add', 'remove', 'update'
    quantity Int32,
    event_date DateTime
) ENGINE = MergeTree()
PARTITION BY toYYYYMM(event_date)
ORDER BY (event_date, user_id)
TTL event_date + INTERVAL 6 MONTH;
```

### Dimension Tables

```sql
-- Dimension table: Users (from CDC)
CREATE TABLE IF NOT EXISTS ecommerce_dw.dim_users (
    user_id UInt64,
    email String,
    first_name String,
    last_name String,
    phone Nullable(String),
    registration_date DateTime,
    last_login Nullable(DateTime),
    status String,
    updated_at DateTime
) ENGINE = ReplacingMergeTree(updated_at)
ORDER BY user_id;

-- Dimension table: Products (from CDC)
CREATE TABLE IF NOT EXISTS ecommerce_dw.dim_products (
    product_id String,
    sku String,
    name String,
    description String,
    price Decimal(10, 2),
    category String,
    brand Nullable(String),
    stock Int32,
    is_active UInt8,
    updated_at DateTime
) ENGINE = ReplacingMergeTree(updated_at)
ORDER BY product_id;

-- Dimension table: Categories
CREATE TABLE IF NOT EXISTS ecommerce_dw.dim_categories (
    category_id UInt32,
    category_name String,
    parent_category_id Nullable(UInt32),
    level UInt8,
    updated_at DateTime
) ENGINE = ReplacingMergeTree(updated_at)
ORDER BY category_id;
```

### Materialized Views

```sql
-- Materialized view: Daily sales summary
CREATE MATERIALIZED VIEW IF NOT EXISTS ecommerce_dw.mv_daily_sales
ENGINE = SummingMergeTree()
PARTITION BY toYYYYMM(order_date)
ORDER BY (order_date, status)
AS SELECT
    toDate(order_date) as order_date,
    status,
    count() as order_count,
    sum(total_amount) as total_revenue,
    avg(total_amount) as avg_order_value
FROM ecommerce_dw.fact_orders
GROUP BY order_date, status;

-- Materialized view: Product performance
CREATE MATERIALIZED VIEW IF NOT EXISTS ecommerce_dw.mv_product_performance
ENGINE = SummingMergeTree()
PARTITION BY toYYYYMM(order_date)
ORDER BY (product_id, order_date)
AS SELECT
    oi.product_id,
    toDate(o.order_date) as order_date,
    count() as units_sold,
    sum(oi.quantity * oi.price) as revenue
FROM ecommerce_dw.fact_orders o
INNER JOIN ecommerce_dw.fact_order_items oi ON o.order_id = oi.order_id
GROUP BY product_id, order_date;

-- Materialized view: User behavior
CREATE MATERIALIZED VIEW IF NOT EXISTS ecommerce_dw.mv_user_behavior
ENGINE = AggregatingMergeTree()
PARTITION BY toYYYYMM(order_date)
ORDER BY (user_id, order_date)
AS SELECT
    user_id,
    toDate(order_date) as order_date,
    countState() as order_count,
    sumState(total_amount) as total_spent,
    maxState(order_date) as last_order_date
FROM ecommerce_dw.fact_orders
GROUP BY user_id, order_date;
```

## Reporting Service Implementation

### Project Structure

```
reporting-service/
├── app/
│   ├── __init__.py
│   ├── main.py
│   ├── api/
│   │   ├── __init__.py
│   │   ├── v1/
│   │   │   ├── __init__.py
│   │   │   ├── reports.py
│   │   │   ├── queries.py
│   │   │   ├── exports.py
│   │   │   └── schedules.py
│   ├── core/
│   │   ├── __init__.py
│   │   ├── config.py
│   │   ├── database.py
│   │   ├── cache.py
│   │   └── auth.py
│   ├── models/
│   │   ├── __init__.py
│   │   ├── report.py
│   │   └── query.py
│   ├── services/
│   │   ├── __init__.py
│   │   ├── query_engine.py
│   │   ├── report_generator.py
│   │   ├── scheduler.py
│   │   ├── minio_service.py
│   │   └── kafka_producer.py
│   ├── utils/
│   │   ├── __init__.py
│   │   ├── clickhouse_utils.py
│   │   ├── pdf_generator.py
│   │   └── excel_generator.py
│   └── schemas/
│       ├── __init__.py
│       ├── report_schema.py
│       └── query_schema.py
├── tests/
│   ├── unit/
│   └── integration/
├── requirements.txt
├── Dockerfile
├── docker-compose.yml
└── README.md
```

### Main Application

```python
# app/main.py
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from app.api.v1 import reports, queries, exports, schedules
from app.core.config import settings
from app.services.scheduler import ReportScheduler
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

app = FastAPI(
    title="E-Commerce Reporting Service",
    description="OLAP and BI reporting with ClickHouse",
    version="1.0.0"
)

app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.CORS_ORIGINS,
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# Include routers
app.include_router(reports.router, prefix="/api/v1/reports", tags=["reports"])
app.include_router(queries.router, prefix="/api/v1/queries", tags=["queries"])
app.include_router(exports.router, prefix="/api/v1/exports", tags=["exports"])
app.include_router(schedules.router, prefix="/api/v1/schedules", tags=["schedules"])

# Start scheduler
scheduler = ReportScheduler()

@app.on_event("startup")
async def startup_event():
    logger.info("Starting Reporting Service...")
    scheduler.start()
    logger.info("Report scheduler started")

@app.on_event("shutdown")
async def shutdown_event():
    logger.info("Shutting down Reporting Service...")
    scheduler.shutdown()

@app.get("/health")
async def health_check():
    return {"status": "healthy", "service": "reporting"}
```

### Query Engine Service

```python
# app/services/query_engine.py
from clickhouse_driver import Client
from typing import List, Dict, Any
import logging
from app.core.cache import get_cache

logger = logging.getLogger(__name__)

class QueryEngine:
    def __init__(self):
        self.client = Client(
            host='clickhouse-cluster',
            port=9000,
            user='reporting',
            password='secure_password',
            database='ecommerce_dw'
        )
        self.cache = get_cache()
    
    async def execute_query(
        self, 
        query: str, 
        params: Dict[str, Any] = None,
        use_cache: bool = True
    ) -> List[Dict]:
        """
        Execute OLAP query on ClickHouse
        """
        cache_key = f"query:{hash(query)}:{hash(str(params))}"
        
        # Check cache
        if use_cache:
            cached = await self.cache.get(cache_key)
            if cached:
                logger.info("Query result from cache")
                return cached
        
        try:
            # Execute query
            result = self.client.execute(
                query,
                params=params or {},
                with_column_types=True
            )
            
            # Format result
            columns = [col[0] for col in result[1]]
            rows = result[0]
            
            formatted = [
                dict(zip(columns, row)) for row in rows
            ]
            
            # Cache result
            if use_cache:
                await self.cache.set(cache_key, formatted, ttl=300)
            
            return formatted
            
        except Exception as e:
            logger.error(f"Query execution failed: {e}")
            raise
    
    async def get_sales_report(
        self,
        start_date: str,
        end_date: str,
        group_by: str = 'day'
    ) -> List[Dict]:
        """
        Generate sales report
        """
        query = """
        SELECT
            toStartOfDay(order_date) as date,
            count(*) as order_count,
            sum(total_amount) as total_revenue,
            avg(total_amount) as avg_order_value,
            uniq(user_id) as unique_customers
        FROM fact_orders
        WHERE order_date BETWEEN %(start_date)s AND %(end_date)s
            AND status = 'completed'
        GROUP BY date
        ORDER BY date DESC
        """
        
        return await self.execute_query(
            query,
            params={'start_date': start_date, 'end_date': end_date}
        )
    
    async def get_product_performance(
        self,
        limit: int = 100
    ) -> List[Dict]:
        """
        Get top performing products
        """
        query = """
        SELECT
            p.product_id,
            p.name,
            p.category,
            count(*) as units_sold,
            sum(oi.quantity * oi.price) as revenue,
            avg(r.rating) as avg_rating
        FROM fact_order_items oi
        JOIN dim_products p ON oi.product_id = p.product_id
        LEFT JOIN fact_reviews r ON p.product_id = r.product_id
        WHERE oi.order_date >= today() - INTERVAL 30 DAY
        GROUP BY p.product_id, p.name, p.category
        ORDER BY revenue DESC
        LIMIT %(limit)s
        """
        
        return await self.execute_query(query, params={'limit': limit})
    
    async def get_user_segments(self) -> List[Dict]:
        """
        User segmentation analysis
        """
        query = """
        WITH user_stats AS (
            SELECT
                user_id,
                count(*) as order_count,
                sum(total_amount) as total_spent,
                max(order_date) as last_order_date,
                dateDiff('day', max(order_date), now()) as days_since_last_order
            FROM fact_orders
            GROUP BY user_id
        )
        SELECT
            CASE
                WHEN order_count >= 10 THEN 'VIP'
                WHEN order_count >= 5 THEN 'Loyal'
                WHEN days_since_last_order <= 30 THEN 'Active'
                WHEN days_since_last_order <= 90 THEN 'At Risk'
                ELSE 'Inactive'
            END as segment,
            count(*) as user_count,
            avg(total_spent) as avg_lifetime_value,
            avg(order_count) as avg_orders
        FROM user_stats
        GROUP BY segment
        ORDER BY user_count DESC
        """
        
        return await self.execute_query(query)
```

### Report Generator Service

```python
# app/services/report_generator.py
from typing import Dict, Any, List
import logging
from datetime import datetime
from app.services.minio_service import MinIOService
from app.services.kafka_producer import KafkaProducer
from app.utils.pdf_generator import PDFGenerator
from app.utils.excel_generator import ExcelGenerator
import uuid

logger = logging.getLogger(__name__)

class ReportGenerator:
    def __init__(self):
        self.minio = MinIOService()
        self.kafka = KafkaProducer()
        self.pdf_gen = PDFGenerator()
        self.excel_gen = ExcelGenerator()
    
    async def generate_report(
        self,
        report_type: str,
        data: List[Dict],
        format: str = 'pdf',
        metadata: Dict[str, Any] = None
    ) -> Dict[str, str]:
        """
        Generate report in specified format
        """
        report_id = str(uuid.uuid4())
        timestamp = datetime.utcnow().isoformat()
        
        try:
            # Generate file based on format
            if format == 'pdf':
                file_data = await self.pdf_gen.generate(
                    report_type, data, metadata
                )
                extension = 'pdf'
                content_type = 'application/pdf'
            
            elif format == 'excel':
                file_data = await self.excel_gen.generate(
                    report_type, data, metadata
                )
                extension = 'xlsx'
                content_type = 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet'
            
            elif format == 'csv':
                file_data = await self.excel_gen.generate_csv(data)
                extension = 'csv'
                content_type = 'text/csv'
            
            else:
                raise ValueError(f"Unsupported format: {format}")
            
            # Upload to MinIO
            filename = f"{report_type}_{report_id}_{timestamp}.{extension}"
            object_name = f"reports/{datetime.utcnow().strftime('%Y/%m/%d')}/{filename}"
            
            url = await self.minio.upload_report(
                object_name=object_name,
                data=file_data,
                content_type=content_type
            )
            
            # Publish event
            await self.kafka.publish_event(
                topic='reporting.report_generated',
                event={
                    'report_id': report_id,
                    'report_type': report_type,
                    'format': format,
                    'url': url,
                    'generated_at': timestamp,
                    'metadata': metadata
                }
            )
            
            logger.info(f"Report generated: {report_id}")
            
            return {
                'report_id': report_id,
                'url': url,
                'format': format,
                'generated_at': timestamp
            }
            
        except Exception as e:
            logger.error(f"Report generation failed: {e}")
            raise
```

### MinIO Service Integration

```python
# app/services/minio_service.py
from minio import Minio
from minio.error import S3Error
import logging
from app.core.config import settings
from io import BytesIO

logger = logging.getLogger(__name__)

class MinIOService:
    def __init__(self):
        self.client = Minio(
            endpoint=settings.MINIO_ENDPOINT,
            access_key=settings.MINIO_ACCESS_KEY,
            secret_key=settings.MINIO_SECRET_KEY,
            secure=settings.MINIO_SECURE
        )
        self.bucket = 'reports'
        self._ensure_bucket()
    
    def _ensure_bucket(self):
        """Ensure reports bucket exists"""
        try:
            if not self.client.bucket_exists(self.bucket):
                self.client.make_bucket(self.bucket)
                logger.info(f"Created bucket: {self.bucket}")
        except S3Error as e:
            logger.error(f"Bucket creation failed: {e}")
    
    async def upload_report(
        self,
        object_name: str,
        data: bytes,
        content_type: str
    ) -> str:
        """Upload report to MinIO"""
        try:
            self.client.put_object(
                bucket_name=self.bucket,
                object_name=object_name,
                data=BytesIO(data),
                length=len(data),
                content_type=content_type
            )
            
            # Generate presigned URL (valid for 7 days)
            url = self.client.presigned_get_object(
                bucket_name=self.bucket,
                object_name=object_name,
                expires=timedelta(days=7)
            )
            
            logger.info(f"Report uploaded: {object_name}")
            return url
            
        except S3Error as e:
            logger.error(f"Upload failed: {e}")
            raise
```

### API Endpoints

```python
# app/api/v1/reports.py
from fastapi import APIRouter, Depends, HTTPException
from app.services.query_engine import QueryEngine
from app.services.report_generator import ReportGenerator
from app.schemas.report_schema import ReportRequest, ReportResponse
from typing import List

router = APIRouter()
query_engine = QueryEngine()
report_gen = ReportGenerator()

@router.post("/sales", response_model=ReportResponse)
async def generate_sales_report(request: ReportRequest):
    """Generate sales report"""
    data = await query_engine.get_sales_report(
        start_date=request.start_date,
        end_date=request.end_date
    )
    
    report = await report_gen.generate_report(
        report_type='sales',
        data=data,
        format=request.format,
        metadata=request.metadata
    )
    
    return report

@router.post("/products", response_model=ReportResponse)
async def generate_product_report(request: ReportRequest):
    """Generate product performance report"""
    data = await query_engine.get_product_performance(
        limit=request.limit or 100
    )
    
    report = await report_gen.generate_report(
        report_type='products',
        data=data,
        format=request.format
    )
    
    return report

@router.get("/user-segments")
async def get_user_segments():
    """Get user segmentation analysis"""
    return await query_engine.get_user_segments()
```

## Requirements

```txt
# requirements.txt
fastapi==0.104.1
uvicorn[standard]==0.24.0
clickhouse-driver==0.2.6
redis==5.0.1
minio==7.2.0
kafka-python==2.0.2
APScheduler==3.10.4
pandas==2.1.3
openpyxl==3.1.2
reportlab==4.0.7
matplotlib==3.8.2
seaborn==0.13.0
Pillow==10.1.0
pydantic==2.5.0
pydantic-settings==2.1.0
python-multipart==0.0.6
PyJWT==2.8.0
bcrypt==4.1.1
aiofiles==23.2.1
python-dotenv==1.0.0
structlog==23.2.0

# Flink dependencies
apache-flink==1.18.0
apache-flink-libraries==1.18.0
```

## Dockerfile

```dockerfile
FROM python:3.11-slim

WORKDIR /app

# Install system dependencies
RUN apt-get update && apt-get install -y \
    gcc \
    g++ \
    && rm -rf /var/lib/apt/lists/*

# Copy requirements
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application
COPY app/ ./app/

# Create non-root user
RUN useradd -m -u 1000 reporting && chown -R reporting:reporting /app
USER reporting

EXPOSE 8010

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8010"]
```

## Kubernetes Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: reporting-service
  namespace: services
spec:
  replicas: 3
  selector:
    matchLabels:
      app: reporting-service
  template:
    metadata:
      labels:
        app: reporting-service
    spec:
      containers:
      - name: reporting-service
        image: reporting-service:latest
        ports:
        - containerPort: 8010
        env:
        - name: CLICKHOUSE_HOST
          value: "clickhouse-cluster"
        - name: MINIO_ENDPOINT
          value: "minio:9000"
        - name: KAFKA_BOOTSTRAP_SERVERS
          value: "kafka:9092"
        resources:
          requests:
            memory: "512Mi"
            cpu: "500m"
          limits:
            memory: "2Gi"
            cpu: "2000m"
        livenessProbe:
          httpGet:
            path: /health
            port: 8010
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /health
            port: 8010
          initialDelaySeconds: 10
          periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: reporting-service
  namespace: services
spec:
  selector:
    app: reporting-service
  ports:
  - port: 8010
    targetPort: 8010
  type: ClusterIP
```
