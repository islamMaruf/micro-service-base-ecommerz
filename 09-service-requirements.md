# Complete Service Requirements & Implementation Guide

Comprehensive requirements for all 12 microservices with industry-standard patterns and best practices.

## Service Requirements Matrix

| Service | Tech Stack | Database | Message Broker | Cache | Search | API Type | Auth Required |
|---------|-----------|----------|----------------|-------|--------|----------|---------------|
| User Service (Lightweight) | Laravel (PHP 8.2+) | MySQL 8.0+ | Kafka | Redis | - | REST | Keycloak OIDC |
| Product Service | Express (Node 20+) | MongoDB 6.0+ | Kafka | Redis | Elasticsearch | REST | Optional |
| Search Service | Express (Node 20+) | Elasticsearch | - | Redis | Elasticsearch | REST | Optional |
| Cart Service | Go 1.21+ | Redis + MySQL | - | Redis | - | REST | Keycloak OIDC |
| Order Service | Go 1.21+ | MySQL 8.0+ | Kafka | Redis | - | REST + gRPC | Keycloak OIDC |
| Payment Service | Go 1.21+ | MySQL 8.0+ | Kafka | Redis | - | REST + gRPC | Keycloak OIDC |
| Inventory Service | Go 1.21+ | MongoDB 6.0+ | Kafka | Redis | - | REST + gRPC | Internal |
| Review Service | Laravel (PHP 8.2+) | MongoDB 6.0+ | Kafka | Redis | - | REST | Keycloak OIDC |
| Recommendation | Express (Node 20+) | MongoDB 6.0+ | Kafka | Redis | - | REST | Optional |
| Notification Service | Go 1.21+ | PostgreSQL 15+ | Kafka | Redis | - | Async | Internal |
| Admin Service | Laravel (PHP 8.2+) | - | - | Redis | - | REST + GraphQL | Keycloak OIDC + Admin Role |
| Analytics Service | Go 1.21+ | TimescaleDB 2.11+ | Kafka | Redis | - | REST + gRPC | Internal |
| Reporting Service | Python 3.11+ FastAPI | ClickHouse 23.12+ | Kafka + Flink CDC | Redis | - | REST | Keycloak OIDC + Admin Role |
| Keycloak (Identity) | Java (Quarkus) | PostgreSQL 15+ | - | - | - | OIDC/SAML | - |

## 1. User Service (Laravel - Lightweight)

**Note**: This is a lightweight service. All authentication, identity, credentials, OAuth2, sessions, and roles are handled by Keycloak. Kong API Gateway validates OIDC tokens with Keycloak before requests reach this service.

### Requirements

```yaml
service: user-service
technology: PHP 8.2+ with Laravel 10+
port: 8001

responsibilities:
  - User profile management (application data only)
  - Shipping address book management
  - Wishlist functionality
  - User preferences and settings
  - Loyalty points tracking
  - Payment method tokens (Stripe/PayPal customer IDs)
  - Link to Keycloak identity (keycloak_user_id)

note: |
  Authentication is handled by Keycloak. This service receives
  validated user context from Kong (user_id, email, roles) in
  JWT claims. No password management, no OAuth, no sessions.

database:
  primary: MySQL 8.0+
  tables:
    - users (keycloak_user_id, email, name, loyalty_points, preferences JSON)
    - addresses (shipping/billing addresses)
    - wishlist (user favorite products)
    - payment_tokens (Stripe customer IDs, PayPal billing agreements)
  
cache:
  type: Redis
  usage:
    - User profile cache
    - Address book cache
    - Wishlist cache

message_broker:
  type: Kafka
  events_published:
    - user.profile_updated
    - user.address_added
    - user.address_updated
    - user.wishlist_updated
    - user.loyalty_points_changed
  events_consumed:
    - user.registered (from Keycloak via Kong webhook)

apis:
  - GET /api/v1/users/profile
  - PUT /api/v1/users/profile
  - GET /api/v1/users/addresses
  - POST /api/v1/users/addresses
  - PUT /api/v1/users/addresses/{id}
  - DELETE /api/v1/users/addresses/{id}
  - GET /api/v1/users/wishlist
  - POST /api/v1/users/wishlist/{product_id}
  - DELETE /api/v1/users/wishlist/{product_id}
  - GET /api/v1/users/loyalty
  - GET /api/v1/users/payment-methods
  - POST /api/v1/users/payment-methods
  - DELETE /api/v1/users/payment-methods/{id}

dependencies:
  external:
    - Keycloak (identity provider - authentication handled externally)
    - Kong (receives validated OIDC tokens)
  internal:
    - Product Service (wishlist product details)

performance_requirements:
  - Response time: <100ms (95th percentile)
  - Throughput: 1000 req/s
  - Availability: 99.9%

security:
  - Authentication via Keycloak (Kong validates OIDC tokens)
  - Authorization: User can only access their own data
  - Rate limiting: 100 req/min per user
  - Input validation and sanitization
  - CORS configuration
  - HTTPS only
  - No password handling in this service

testing:
  - Unit tests: >80% coverage
  - Integration tests
  - E2E user profile flow tests
  - Load testing: 10k concurrent users

observability:
  - OpenTelemetry instrumentation
  - Structured JSON logging
  - Metrics: profile updates, address operations, wishlist changes
  - Traces: profile flow, address management
  - Alerts: high failure rate, slow response
  - Correlation ID propagation (X-Correlation-ID)

outbox_pattern:
  enabled: true
  table: outbox_events
  poller_interval: 200ms
  events: profile_updated, address_updated, wishlist_updated
```

### Implementation Structure

```
user-service/
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── ProfileController.php (user profile only)
│   │   │   ├── AddressController.php
│   │   │   ├── WishlistController.php
│   │   │   ├── LoyaltyController.php
│   │   │   └── PaymentMethodController.php
│   │   ├── Middleware/
│   │   │   ├── ValidateKeycloakToken.php (verify Kong-provided JWT)
│   │   │   └── RateLimiting.php
│   │   └── Requests/
│   │       ├── UpdateProfileRequest.php
│   │       └── AddAddressRequest.php
│   ├── Models/
│   │   ├── User.php (lightweight - no password field)
│   │   ├── Address.php
│   │   ├── Wishlist.php
│   │   └── PaymentToken.php
│   ├── Services/
│   │   ├── ProfileService.php
│   │   └── OutboxService.php
│   └── Events/
│       ├── ProfileUpdated.php
│       └── AddressUpdated.php
├── database/
│   ├── migrations/
│   │   ├── create_users_table.php (no password_hash, has keycloak_user_id)
│   │   ├── create_addresses_table.php
│   │   ├── create_wishlist_table.php
│   │   ├── create_payment_tokens_table.php
│   │   └── create_outbox_events_table.php
│   └── seeders/
├── tests/
│   ├── Unit/
│   └── Feature/
├── Dockerfile
├── docker-compose.yml
├── .env.example
└── composer.json
```

## 2. Product Service (Express/Node.js)

### Requirements

```yaml
service: product-service
technology: Node.js 20+ with Express
port: 3001

responsibilities:
  - Product catalog management (CRUD)
  - Category management
  - Product images and media
  - Pricing and inventory sync
  - Product attributes and variants
  - Bulk operations
  - Search index synchronization

database:
  primary: MongoDB 6.0+
  collections:
    - products
    - categories
    - product_variants
    - product_images
  indexes:
    - sku (unique)
    - categories (multi-key)
    - price (range)
    - created_at (date)

cache:
  type: Redis
  usage:
    - Product details (TTL: 1h)
    - Category tree (TTL: 24h)
    - Popular products (TTL: 15min)

search:
  type: Elasticsearch
  index: products
  sync: real-time via Kafka events

message_broker:
  type: Kafka
  events_published:
    - product.created
    - product.updated
    - product.deleted
    - product.price_changed
    - product.stock_changed
  events_consumed:
    - inventory.stock_updated (for cache invalidation)

apis:
  - GET /api/v1/products
  - GET /api/v1/products/{id}
  - POST /api/v1/products (admin)
  - PUT /api/v1/products/{id} (admin)
  - DELETE /api/v1/products/{id} (admin)
  - GET /api/v1/categories
  - GET /api/v1/categories/{id}/products
  - POST /api/v1/products/bulk (admin)
  - GET /api/v1/products/{id}/variants
  - GET /api/v1/products/featured

dependencies:
  external:
    - CDN for images
    - Image processing service
  internal:
    - Inventory Service (stock check)
    - Search Service (sync)

performance_requirements:
  - Response time: <150ms (95th percentile)
  - Throughput: 5000 req/s (read-heavy)
  - Availability: 99.9%
  - Cache hit ratio: >80%

security:
  - Admin endpoints require JWT + role check
  - Input validation
  - Rate limiting: 300 req/min per IP
  - File upload validation (images)

testing:
  - Unit tests: >80% coverage
  - Integration tests with MongoDB
  - Cache invalidation tests
  - Elasticsearch sync tests

observability:
  - OpenTelemetry instrumentation
  - Structured JSON logging
  - Metrics: product views, cache hits, write operations
  - Traces: product creation flow
  - Alerts: cache miss rate >50%, sync lag

outbox_pattern:
  enabled: true
  collection: outbox_events
  poller_interval: 100ms
```

## 3. Search Service (Express/Node.js)

### Requirements

```yaml
service: search-service
technology: Node.js 20+ with Express
port: 3002

responsibilities:
  - Full-text product search
  - Faceted search (filters, categories)
  - Autocomplete suggestions
  - Search ranking and relevance
  - Search analytics
  - Query suggestions

database:
  primary: Elasticsearch 8.0+
  indices:
    - products (main search index)
    - categories (category search)
    - suggestions (autocomplete)

cache:
  type: Redis
  usage:
    - Popular search queries (TTL: 1h)
    - Autocomplete results (TTL: 30min)
    - Search filters (TTL: 1h)

message_broker:
  type: Kafka
  events_consumed:
    - product.created
    - product.updated
    - product.deleted
  events_published:
    - search.query_executed

apis:
  - GET /api/v1/search?q={query}&filters={}&page=1
  - GET /api/v1/search/suggestions?q={query}
  - GET /api/v1/search/facets
  - POST /api/v1/search/reindex (admin)
  - GET /api/v1/search/analytics

dependencies:
  external: []
  internal:
    - Product Service (data source)

performance_requirements:
  - Search latency: <50ms (95th percentile)
  - Throughput: 10000 req/s
  - Availability: 99.95%
  - Index lag: <1s

security:
  - Rate limiting: 100 req/min per IP
  - Query sanitization (prevent injection)
  - Admin endpoints require JWT

testing:
  - Unit tests: >80% coverage
  - Search relevance tests
  - Performance tests
  - Indexing tests

observability:
  - Search query logging
  - Metrics: search latency, queries/sec, zero-result rate
  - Traces: search execution
  - Alerts: high latency, indexing failures

outbox_pattern:
  enabled: false  # Read-only service
```

## 4. Cart Service (Go)

### Requirements

```yaml
service: cart-service
technology: Go 1.21+
port: 9001

responsibilities:
  - Shopping cart management
  - Add/remove items
  - Update quantities
  - Cart persistence
  - Guest cart support
  - Cart expiration
  - Price calculation

database:
  primary: Redis (temporary)
  secondary: MySQL (persistent carts)
  tables:
    - persistent_carts
    - cart_items

cache:
  type: Redis
  usage:
    - Active carts (TTL: 7 days)
    - Guest carts (TTL: 24 hours)
    - Product price cache

message_broker:
  type: Kafka
  events_published:
    - cart.created
    - cart.updated
    - cart.abandoned
    - cart.converted

apis:
  - GET /api/v1/cart
  - POST /api/v1/cart/items
  - PUT /api/v1/cart/items/{item_id}
  - DELETE /api/v1/cart/items/{item_id}
  - DELETE /api/v1/cart
  - POST /api/v1/cart/merge (guest to user)
  - GET /api/v1/cart/summary

dependencies:
  external: []
  internal:
    - Product Service (product details, prices)
    - Inventory Service (stock check)

performance_requirements:
  - Response time: <50ms (95th percentile)
  - Throughput: 3000 req/s
  - Availability: 99.9%
  - Data consistency: eventual

security:
  - JWT authentication (optional for guest)
  - Cart ownership validation
  - Rate limiting: 120 req/min per user

testing:
  - Unit tests: >85% coverage
  - Integration tests with Redis
  - Concurrency tests
  - Cart expiration tests

observability:
  - Metrics: cart conversion rate, abandoned carts
  - Traces: cart operations
  - Alerts: high cart abandonment rate

outbox_pattern:
  enabled: true
  table: outbox_events
  poller_interval: 100ms
```

## 5. Order Service (Go)

### Requirements

```yaml
service: order-service
technology: Go 1.21+
port: 9002

responsibilities:
  - Order creation and management
  - Order status tracking
  - Order history
  - Saga orchestration (inventory + payment)
  - Order cancellation
  - Shipping integration
  - Invoice generation

database:
  primary: MySQL 8.0+
  tables:
    - orders
    - order_items
    - order_status_history
    - shipping_info
    - outbox_events

cache:
  type: Redis
  usage:
    - Order details (TTL: 1h)
    - User order history (TTL: 15min)
    - Order status cache

message_broker:
  type: Kafka
  events_published:
    - order.created
    - order.confirmed
    - order.cancelled
    - order.shipped
    - order.delivered
  events_consumed:
    - payment.completed
    - payment.failed
    - inventory.reserved
    - inventory.reservation_failed

apis:
  rest:
    - POST /api/v1/orders
    - GET /api/v1/orders
    - GET /api/v1/orders/{id}
    - PUT /api/v1/orders/{id}/cancel
    - GET /api/v1/orders/{id}/status
    - GET /api/v1/orders/{id}/invoice
  grpc:
    - CreateOrder
    - GetOrder
    - CancelOrder

dependencies:
  external:
    - Shipping API (UPS/FedEx)
    - Invoice generation service
  internal:
    - User Service (user details)
    - Inventory Service (stock reservation)
    - Payment Service (payment processing)
    - Cart Service (cart data)

performance_requirements:
  - Response time: <200ms (95th percentile)
  - Throughput: 500 req/s
  - Availability: 99.99%
  - Saga completion: <10s

security:
  - JWT authentication
  - Order ownership validation
  - Rate limiting: 30 orders/min per user
  - Idempotency keys

testing:
  - Unit tests: >85% coverage
  - Integration tests
  - Saga compensation tests
  - Load testing: 10k orders/hour

observability:
  - Metrics: order success rate, average order value
  - Traces: full order flow with saga
  - Alerts: saga failures, high cancellation rate

outbox_pattern:
  enabled: true
  table: outbox_events
  poller_interval: 100ms

saga_pattern:
  enabled: true
  steps:
    - CreateOrder
    - ReserveInventory
    - ProcessPayment
    - ConfirmOrder
  compensation:
    - CancelOrder
    - ReleaseInventory
    - RefundPayment
```

## 6. Payment Service (Go)

### Requirements

```yaml
service: payment-service
technology: Go 1.21+
port: 9003

responsibilities:
  - Payment processing
  - Multiple payment gateway support (Stripe, PayPal)
  - Payment method management
  - Refund processing
  - Webhook handling
  - Payment reconciliation
  - PCI DSS compliance

database:
  primary: MySQL 8.0+
  tables:
    - payments
    - transactions
    - refunds
    - payment_methods
    - webhook_logs
    - outbox_events

cache:
  type: Redis
  usage:
    - Payment status (TTL: 5min)
    - Idempotency keys (TTL: 24h)

message_broker:
  type: Kafka
  events_published:
    - payment.initiated
    - payment.completed
    - payment.failed
    - payment.refunded
  events_consumed:
    - order.cancelled (trigger refund)

apis:
  rest:
    - POST /api/v1/payments/charge
    - POST /api/v1/payments/refund
    - GET /api/v1/payments/{id}
    - POST /api/v1/payments/methods
    - GET /api/v1/payments/methods
    - DELETE /api/v1/payments/methods/{id}
    - POST /api/v1/payments/webhooks/stripe
    - POST /api/v1/payments/webhooks/paypal
  grpc:
    - ChargePayment
    - RefundPayment
    - GetPayment

dependencies:
  external:
    - Stripe API
    - PayPal API
  internal:
    - Order Service (order validation)

performance_requirements:
  - Response time: <500ms (95th percentile)
  - Throughput: 200 req/s
  - Availability: 99.99%
  - Idempotency: guaranteed

security:
  - PCI DSS Level 1 compliance
  - TLS 1.3 required
  - No credit card storage (use tokens)
  - Webhook signature verification
  - IP whitelisting for webhooks
  - Strong encryption at rest
  - Audit logging

testing:
  - Unit tests: >90% coverage
  - Integration tests with test gateways
  - Webhook handling tests
  - Refund flow tests
  - Compliance tests

observability:
  - Metrics: payment success rate, average transaction value
  - Traces: payment flow
  - Alerts: high failure rate, webhook delays
  - Audit logs: all payment operations

outbox_pattern:
  enabled: true
  table: outbox_events
  poller_interval: 50ms  # Faster for critical events

circuit_breaker:
  enabled: true
  failure_threshold: 5
  timeout: 60s
  half_open_requests: 2
```

## 7. Inventory Service (Go)

### Requirements

```yaml
service: inventory-service
technology: Go 1.21+
port: 9004

responsibilities:
  - Stock management
  - Inventory reservation
  - Stock updates
  - Multi-warehouse support
  - Low stock alerts
  - Inventory reconciliation
  - Stock history

database:
  primary: MongoDB 6.0+
  collections:
    - inventory
    - reservations
    - warehouses
    - stock_history

cache:
  type: Redis
  usage:
    - Stock levels (TTL: 5min)
    - Reservations (TTL: 15min)
    - Distributed locks

message_broker:
  type: Kafka
  events_published:
    - stock.updated
    - stock.reserved
    - stock.released
    - stock.low
  events_consumed:
    - order.created (reserve stock)
    - order.cancelled (release stock)
    - payment.failed (release stock)

apis:
  rest:
    - GET /api/v1/inventory/{sku}
    - POST /api/v1/inventory/reserve
    - POST /api/v1/inventory/release
    - PUT /api/v1/inventory/{sku} (admin)
    - GET /api/v1/inventory/low-stock (admin)
  grpc:
    - ReserveStock
    - ReleaseStock
    - CheckStock
    - UpdateStock

dependencies:
  external:
    - Warehouse management system
  internal:
    - Order Service (reservations)

performance_requirements:
  - Response time: <100ms (95th percentile)
  - Throughput: 2000 req/s
  - Availability: 99.9%
  - Consistency: strong

security:
  - Internal service authentication
  - Rate limiting: 1000 req/min
  - Distributed locking for concurrency

testing:
  - Unit tests: >85% coverage
  - Concurrency tests
  - Reservation timeout tests
  - Stock reconciliation tests

observability:
  - Metrics: stock levels, reservation rate
  - Traces: reservation flow
  - Alerts: low stock, failed reservations

outbox_pattern:
  enabled: true
  collection: outbox_events
  poller_interval: 100ms

distributed_locking:
  enabled: true
  backend: redis
  ttl: 30s
```

## 8-12. Additional Services Summary

### Review Service (Laravel)
- MongoDB for flexible review schema
- Sentiment analysis integration
- Moderation queue
- Review helpfulness voting

### Recommendation Service (Express)
- Collaborative filtering algorithm
- User preference tracking
- Personalized product suggestions
- ML model integration

### Notification Service (Go)

**Purpose**: High-performance notification processing (email/SMS for order confirmations, shipping updates, promotional campaigns)

**Technology Stack**:
- Language: Go 1.21+
- Database: PostgreSQL 15+ (notification logs, template storage, delivery tracking)
- Message Queue: Apache Kafka (primary event source)
- Cache: Redis (template caching, rate limiting)
- Email: SMTP + SendGrid/AWS SES
- SMS: Twilio API

**Port**: 9006

**Key Features**:
- **Multi-Channel Support**:
  - Email notifications (transactional + marketing)
  - SMS notifications (OTP, order updates)
  - Push notifications (mobile apps)
  - In-app notifications
- **High Concurrency**: Goroutines for parallel processing (1000+ notifications/second)
- **Template Engine**: Go html/template for email rendering
- **Event-Driven**: Kafka consumer for async notification triggers
- **Rate Limiting**: Redis-based per-user rate limits
- **Retry Logic**: Exponential backoff for failed deliveries
- **Delivery Tracking**: Status updates (sent, delivered, failed, bounced)
- **Priority Queues**: Critical notifications processed first
- **Batch Processing**: Bulk email campaigns

**API Endpoints**:
```go
// Triggered by Kafka events, minimal API exposure
POST /internal/notifications/send           // Manual trigger (admin only)
GET  /internal/notifications/:id/status     // Check delivery status
GET  /internal/notifications/templates      // List templates
```

**Kafka Event Subscriptions**:
- `order.created` → Order confirmation email
- `order.shipped` → Shipping notification
- `payment.completed` → Payment receipt
- `payment.failed` → Payment failure alert
- `user.registered` → Welcome email
- `user.password_reset` → Password reset link
- `inventory.low_stock` → Stock alert (admin)
- `review.submitted` → Review confirmation

**Performance Targets**:
- Throughput: 1000+ notifications/second
- Latency: <100ms processing time
- Delivery: 99.9% success rate
- Retry: 3 attempts with exponential backoff

**Database Schema** (PostgreSQL):
```sql
CREATE TABLE notification_logs (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT NOT NULL,
    type VARCHAR(50) NOT NULL,  -- email, sms, push
    channel VARCHAR(50),         -- sendgrid, twilio
    template_id INT,
    subject VARCHAR(255),
    recipient VARCHAR(255) NOT NULL,
    status VARCHAR(50) NOT NULL, -- pending, sent, delivered, failed
    error_message TEXT,
    sent_at TIMESTAMP,
    delivered_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE notification_templates (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL UNIQUE,
    type VARCHAR(50) NOT NULL,   -- email, sms
    subject VARCHAR(255),
    body TEXT NOT NULL,
    variables JSONB,             -- Template variables
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);
```

### Admin Service (Laravel Full Stack)
- **Port**: 8008
- **Technology**: Laravel 10+ (PHP 8.2+) with Blade/Livewire frontend
- **Purpose**: Complete admin dashboard (frontend + backend combined)
- **Architecture**: Monolithic Laravel application (not just API)
- **Frontend Options**:
  - Option 1: Laravel Blade templates (server-rendered HTML)
  - Option 2: Laravel Livewire (reactive components without JavaScript)
  - Option 3: Inertia.js with Vue.js (hybrid SPA approach)
- **Key Features**:
  - **User Management**: CRUD operations, role management, permissions, user activity logs
  - **Product Management**: Product CRUD, category management, bulk operations, image uploads to MinIO
  - **Order Management**: Order listing, status updates, order details, refund processing
  - **Inventory Management**: Stock levels, low stock alerts, inventory adjustments
  - **Analytics Dashboard**: Real-time metrics with Chart.js, sales graphs, revenue trends
  - **Content Management**: CMS for landing pages, banners, promotions
  - **System Settings**: Configuration management, email templates, payment gateway settings
  - **Reports**: Integration with Reporting Service, scheduled reports viewer
  - **Notifications**: Admin notifications, system alerts
  - **Audit Logs**: Track all admin actions
- **Real-time Features**:
  - Laravel Echo for WebSocket connections
  - Real-time order notifications
  - Live dashboard metrics updates
  - Real-time inventory alerts
- **UI Components**:
  - AdminLTE 3 or Tabler dashboard template
  - DataTables for listing pages
  - Chart.js for graphs and analytics
  - Select2 for enhanced dropdowns
  - SweetAlert2 for confirmations
- **APIs**:
  - REST API for external integrations
  - GraphQL API for complex queries
  - All CRUD operations for entities
- **Authentication**: 
  - Admin-only JWT authentication
  - Role-based access control (Super Admin, Admin, Manager)
  - 2FA support
- **File Management**: MinIO integration for uploads (product images, documents)
- **Caching**: Redis for session storage and data caching
- **Background Jobs**: Laravel Queue for async tasks (bulk operations, reports)

### Analytics Service (Go)
- TimescaleDB for time-series data
- Real-time metrics aggregation
- Business intelligence queries
- Report generation

### Reporting Service (Python FastAPI)
- **Port**: 8010
- **Technology**: Python 3.11+ with FastAPI framework
- **Databases**: ClickHouse (OLAP), TimescaleDB (time-series)
- **CDC Pipeline**: Apache Flink for real-time data ingestion from MySQL and MongoDB
- **Object Storage**: MinIO for report file storage (PDF, Excel, CSV)
- **Purpose**: Advanced reporting, business intelligence, and data analytics
- **Key Features**:
  - OLAP queries on ClickHouse columnar database
  - Real-time CDC from operational databases via Apache Flink
  - Complex report generation (PDF with charts, Excel with formatting, CSV)
  - Ad-hoc query builder with SQL interface
  - Scheduled reporting jobs (cron-based)
  - Data visualization and charting (matplotlib, seaborn)
  - Customer segmentation and behavioral analysis
  - Sales forecasting and trend analysis
  - Product performance analytics
  - Revenue and financial reports
  - Export reports to MinIO with presigned URLs
  - Kafka event publishing for report notifications
- **Data Sources**:
  - MySQL databases (users, orders, payments, transactions) via Flink CDC
  - MongoDB collections (products, inventory, reviews) via Flink CDC
  - Kafka event streams (real-time user activity)
  - TimescaleDB (aggregated time-series metrics)
- **APIs**:
  - POST /api/v1/reports/sales (generate sales report)
  - POST /api/v1/reports/products (product performance)
  - GET /api/v1/reports/user-segments (segmentation analysis)
  - POST /api/v1/queries/adhoc (execute custom SQL query)
  - POST /api/v1/schedules (create scheduled report)
  - GET /api/v1/exports/{report_id} (download report)
- **Security**: JWT authentication, row-level security, query validation
- **Performance**: <100ms OLAP queries, 1M+ rows/sec ingestion via Flink

## Cross-Cutting Concerns

### All Services Must Implement:

1. **Health Checks**
   - `/health` - Liveness probe
   - `/health/ready` - Readiness probe
   - `/health/startup` - Startup probe

2. **Observability**
   - OpenTelemetry SDK
   - Structured JSON logs
   - Metrics export to Mimir
   - Trace export to Tempo

3. **Security**
   - JWT validation middleware
   - Input validation
   - Rate limiting
   - CORS configuration
   - HTTPS only

4. **Resilience**
   - Circuit breakers
   - Retries with exponential backoff
   - Timeouts
   - Bulkheads

5. **Documentation**
   - OpenAPI 3.0 spec
   - README with setup instructions
   - Architecture decision records (ADRs)

6. **Testing**
   - >80% code coverage
   - Integration tests
   - Contract tests
   - Performance tests

7. **Deployment**
   - Dockerfile (multi-stage)
   - Helm charts
   - Kubernetes manifests
   - CI/CD pipelines
