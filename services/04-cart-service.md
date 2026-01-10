# Cart Service - Complete Documentation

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

**Service Name**: Cart Service  
**Technology**: Go 1.21+  
**Primary Database**: Redis (active carts)  
**Secondary Database**: MySQL 8.0+ (persistent carts)  
**Cache**: Redis  
**Purpose**: Shopping cart management with high-performance operations  
**Port**: 9001  
**Repository**: `cart-service/`

### Key Features
- ✅ Real-time cart management (sub-10ms latency)
- ✅ Guest & authenticated user carts
- ✅ Cart persistence across sessions
- ✅ Abandoned cart tracking
- ✅ Promo code application
- ✅ Stock validation
- ✅ Price synchronization
- ✅ Cart merging (guest to user)

### Architecture Strategy

#### Two-Tier Storage Approach

1. **Redis (Hot Storage)**:
   - Active carts (last 7 days)
   - Guest carts (24 hours)
   - Ultra-low latency (<10ms)
   - Session-based storage

2. **MySQL (Cold Storage)**:
   - Persistent carts for logged-in users
   - Cart history and analytics
   - Recovery after Redis eviction
   - Long-term retention

---

## Database Design

### Why Redis?
- **Sub-millisecond Latency**: In-memory storage for instant cart operations
- **Session Management**: Natural fit for ephemeral cart data
- **Atomic Operations**: INCR, DECR for quantity updates
- **TTL Support**: Automatic cart expiration
- **Pub/Sub**: Real-time cart updates
- **High Concurrency**: Handles 10k+ simultaneous cart operations

### Redis Data Structures

#### 1. Active Cart (Hash)

**Key Pattern**: `cart:user:{user_id}` or `cart:guest:{session_id}`

```redis
HSET cart:user:12345 
  "cart_id" "uuid-cart-12345"
  "user_id" "12345"
  "session_id" "sess_abc123"
  "created_at" "2024-01-15T10:00:00Z"
  "updated_at" "2024-01-15T14:30:00Z"
  "expires_at" "2024-01-22T10:00:00Z"
  "total_items" "3"
  "subtotal" "1899.99"
  "tax" "151.99"
  "shipping" "0.00"
  "discount" "100.00"
  "total" "1951.98"
  "currency" "USD"
  "promo_code" "SAVE100"
  "promo_discount" "100.00"

# TTL: 7 days for user carts, 24 hours for guest carts
EXPIRE cart:user:12345 604800
```

**Field Descriptions**:
- `cart_id`: Unique UUID for cart identification
- `user_id`: User ID (null for guest carts)
- `session_id`: Browser session ID
- `total_items`: Total quantity of all items
- `subtotal`: Sum of all item prices
- `tax`: Calculated tax (if applicable)
- `shipping`: Shipping cost
- `discount`: Total discounts applied
- `promo_code`: Applied promotional code
- `total`: Final cart total

---

#### 2. Cart Items (Hash)

**Key Pattern**: `cart:user:{user_id}:items`

```redis
HSET cart:user:12345:items 
  "507f1f77bcf86cd799439011" '{"product_id":"507f1f77bcf86cd799439011","sku":"LAPTOP-DELL-XPS15","name":"Dell XPS 15","price":1699.99,"quantity":1,"subtotal":1699.99,"image":"https://cdn.example.com/dell-xps.jpg","variant_id":"507f1f77bcf86cd799439014","attributes":{"color":"Silver","storage":"1TB"},"in_stock":true,"max_quantity":5,"added_at":"2024-01-15T10:30:00Z"}'
  "507f1f77bcf86cd799439012" '{"product_id":"507f1f77bcf86cd799439012","sku":"MOUSE-LOGITECH-MX3","name":"Logitech MX Master 3","price":99.99,"quantity":2,"subtotal":199.98,"image":"https://cdn.example.com/logitech-mx3.jpg","variant_id":null,"attributes":{},"in_stock":true,"max_quantity":10,"added_at":"2024-01-15T11:00:00Z"}'

# TTL matches parent cart
EXPIRE cart:user:12345:items 604800
```

**Item Structure** (JSON):
```json
{
  "product_id": "507f1f77bcf86cd799439011",
  "sku": "LAPTOP-DELL-XPS15",
  "name": "Dell XPS 15 Laptop",
  "price": 1699.99,
  "original_price": 1899.99,
  "quantity": 1,
  "subtotal": 1699.99,
  "image": "https://cdn.example.com/dell-xps.jpg",
  "variant_id": "507f1f77bcf86cd799439014",
  "attributes": {
    "color": "Silver",
    "storage": "1TB"
  },
  "in_stock": true,
  "stock_quantity": 50,
  "max_quantity": 5,
  "weight": 4.2,
  "shipping_class": "standard",
  "added_at": "2024-01-15T10:30:00Z",
  "updated_at": "2024-01-15T14:30:00Z"
}
```

---

#### 3. Cart Metadata (Hash)

**Key Pattern**: `cart:meta:{cart_id}`

```redis
HSET cart:meta:uuid-cart-12345
  "ip_address" "192.168.1.100"
  "user_agent" "Mozilla/5.0..."
  "platform" "web"
  "device_type" "desktop"
  "referrer" "https://google.com"
  "utm_source" "google"
  "utm_medium" "cpc"
  "utm_campaign" "summer_sale"
  "last_activity" "2024-01-15T14:30:00Z"
  "page_views" "5"
  "time_on_site" "320"

EXPIRE cart:meta:uuid-cart-12345 604800
```

---

#### 4. Abandoned Carts (Sorted Set)

**Key Pattern**: `carts:abandoned`

```redis
# Track abandoned carts with timestamp scores
ZADD carts:abandoned 1705330200 "uuid-cart-12345"
ZADD carts:abandoned 1705330800 "uuid-cart-67890"

# Query abandoned carts older than 1 hour
ZRANGEBYSCORE carts:abandoned 0 (NOW-3600) WITHSCORES
```

---

#### 5. Cart Operations Lock (String)

**Key Pattern**: `lock:cart:{cart_id}`

```redis
# Distributed lock for concurrent operations
SET lock:cart:uuid-cart-12345 "node-1" NX EX 5

# Release lock
DEL lock:cart:uuid-cart-12345
```

---

#### 6. Price Cache (Hash)

**Key Pattern**: `cache:product:prices`

```redis
HSET cache:product:prices
  "507f1f77bcf86cd799439011" "1699.99"
  "507f1f77bcf86cd799439012" "99.99"

EXPIRE cache:product:prices 900  # 15 minutes
```

---

#### 7. Stock Cache (Hash)

**Key Pattern**: `cache:product:stock`

```redis
HSET cache:product:stock
  "507f1f77bcf86cd799439011" "50"
  "507f1f77bcf86cd799439012" "120"

EXPIRE cache:product:stock 300  # 5 minutes
```

---

## ER diagram

```mermaid
erDiagram
    carts ||--o{ cart_items : contains
    carts {
        bigint id PK
        string cart_id UK "UUID"
        bigint user_id FK "NULL for guest carts"
        string session_id "for guest tracking"
        decimal subtotal
        decimal tax
        decimal discount
        decimal total
        string currency
        string promo_code
        decimal promo_discount
        enum status "active, abandoned, converted, merged"
        timestamp expires_at
        timestamp created_at
        timestamp updated_at
    }
    
    cart_items {
        bigint id PK
        bigint cart_id FK
        bigint product_id "reference to Product Service"
        bigint variant_id "NULL if no variant"
        string product_name "denormalized"
        string variant_name "denormalized"
        decimal unit_price
        integer quantity
        decimal subtotal
        decimal discount
        decimal total
        string image_url "denormalized"
        json attributes "color, size, etc"
        timestamp added_at
        timestamp updated_at
    }
```

### MySQL Schema (Persistent Storage)

#### `carts` Table

```sql
CREATE TABLE carts (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    cart_id VARCHAR(50) UNIQUE NOT NULL COMMENT 'UUID cart identifier',
    user_id BIGINT UNSIGNED NULL COMMENT 'NULL for guest carts',
    session_id VARCHAR(100) NULL,
    
    total_items INT DEFAULT 0,
    subtotal DECIMAL(10, 2) DEFAULT 0.00,
    tax DECIMAL(10, 2) DEFAULT 0.00,
    shipping DECIMAL(10, 2) DEFAULT 0.00,
    discount DECIMAL(10, 2) DEFAULT 0.00,
    total DECIMAL(10, 2) DEFAULT 0.00,
    currency VARCHAR(3) DEFAULT 'USD',
    
    promo_code VARCHAR(50) NULL,
    promo_discount DECIMAL(10, 2) DEFAULT 0.00,
    
    status ENUM('active', 'abandoned', 'converted', 'expired') DEFAULT 'active',
    
    ip_address VARCHAR(45) NULL,
    user_agent TEXT NULL,
    platform VARCHAR(50) NULL,
    device_type VARCHAR(50) NULL,
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    expires_at TIMESTAMP NULL,
    converted_at TIMESTAMP NULL COMMENT 'When cart became an order',
    
    INDEX idx_user_id (user_id),
    INDEX idx_session_id (session_id),
    INDEX idx_status (status),
    INDEX idx_created_at (created_at),
    INDEX idx_expires_at (expires_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

---

#### `cart_items` Table

```sql
CREATE TABLE cart_items (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    cart_id BIGINT UNSIGNED NOT NULL,
    
    product_id BIGINT UNSIGNED NOT NULL,
    variant_id BIGINT UNSIGNED NULL,
    sku VARCHAR(100) NOT NULL,
    name VARCHAR(255) NOT NULL,
    
    price DECIMAL(10, 2) NOT NULL,
    original_price DECIMAL(10, 2) NULL,
    quantity INT NOT NULL DEFAULT 1,
    subtotal DECIMAL(10, 2) NOT NULL,
    
    image_url VARCHAR(500) NULL,
    attributes JSON NULL COMMENT 'Product variant attributes',
    
    in_stock BOOLEAN DEFAULT TRUE,
    stock_quantity INT NULL,
    max_quantity INT DEFAULT 10,
    
    weight DECIMAL(8, 2) NULL,
    shipping_class VARCHAR(50) NULL,
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    FOREIGN KEY (cart_id) REFERENCES carts(id) ON DELETE CASCADE,
    INDEX idx_cart_id (cart_id),
    INDEX idx_product_id (product_id),
    INDEX idx_variant_id (variant_id),
    INDEX idx_sku (sku)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

---

## API Endpoints

### Base Path: `/api/v1/cart`

#### 1. Get Cart

```http
GET /api/v1/cart
Authorization: Bearer <token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "cart_id": "cart_12345",
    "user_id": 12345,
    "items": [
      {
        "id": "item_1",
        "product_id": 101,
        "variant_id": 1001,
        "name": "Sony WH-1000XM5",
        "variant_name": "Black",
        "sku": "SONY-WH1000XM5-BLK",
        "price": 399.99,
        "quantity": 2,
        "subtotal": 799.98,
        "image": "https://cdn.ecommerz.com/products/101/main.jpg",
        "in_stock": true,
        "max_quantity": 5,
        "added_at": "2026-01-08T10:00:00Z"
      }
    ],
    "summary": {
      "items_count": 3,
      "subtotal": 1199.97,
      "tax": 119.99,
      "shipping": 0.00,
      "discount": 50.00,
      "promo_code": "SAVE50",
      "total": 1269.96
    },
    "expires_at": "2026-01-10T10:00:00Z",
    "updated_at": "2026-01-09T10:00:00Z"
  }
}
```

---

#### 2. Add Item to Cart

```http
POST /api/v1/cart/items
Authorization: Bearer <token>
Content-Type: application/json

{
  "product_id": 101,
  "variant_id": 1001,
  "quantity": 2
}
```

**Response**: `201 Created`
```json
{
  "success": true,
  "data": {
    "item_id": "item_1",
    "product_id": 101,
    "quantity": 2,
    "subtotal": 799.98
  },
  "message": "Item added to cart"
}
```

**Error Cases**:
- `404` - Product not found
- `409` - Out of stock
- `422` - Exceeds max quantity

---

#### 3. Update Cart Item

```http
PATCH /api/v1/cart/items/{item_id}
Authorization: Bearer <token>
Content-Type: application/json

{
  "quantity": 3
}
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "item_id": "item_1",
    "quantity": 3,
    "subtotal": 1199.97
  }
}
```

---

#### 4. Remove Item from Cart

```http
DELETE /api/v1/cart/items/{item_id}
Authorization: Bearer <token>
```

**Response**: `204 No Content`

---

#### 5. Clear Cart

```http
DELETE /api/v1/cart
Authorization: Bearer <token>
```

**Response**: `204 No Content`

---

#### 6. Apply Promo Code

```http
POST /api/v1/cart/promo-code
Authorization: Bearer <token>
Content-Type: application/json

{
  "code": "SAVE50"
}
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "code": "SAVE50",
    "discount_type": "fixed",
    "discount_value": 50.00,
    "new_total": 1219.96
  },
  "message": "Promo code applied successfully"
}
```

**Error Cases**:
- `404` - Invalid promo code
- `422` - Promo code expired
- `422` - Minimum order not met

---

#### 7. Remove Promo Code

```http
DELETE /api/v1/cart/promo-code
Authorization: Bearer <token>
```

**Response**: `200 OK`

---

#### 8. Merge Guest Cart

```http
POST /api/v1/cart/merge
Authorization: Bearer <token>
Content-Type: application/json

{
  "guest_cart_id": "guest_cart_abc123"
}
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "merged_items": 3,
    "cart": { /* full cart object */ }
  }
}
```

---

## System Flows

### 1. Add to Cart Flow

```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant Gateway
    participant CartSvc as Cart Service
    participant Redis
    participant ProductSvc as Product Service
    participant InventorySvc as Inventory Service

    User->>Frontend: Click "Add to Cart"
    Frontend->>Gateway: POST /api/v1/cart/items {product_id: 101, quantity: 2}
    Gateway->>Gateway: Validate JWT token
    Gateway->>CartSvc: Forward request
    
    CartSvc->>ProductSvc: GET /api/v1/products/101 (verify exists)
    ProductSvc-->>CartSvc: Product details
    
    CartSvc->>InventorySvc: Check stock availability
    InventorySvc-->>CartSvc: In stock: 45 units
    
    CartSvc->>Redis: GET cart:user:12345
    Redis-->>CartSvc: Existing cart or null
    
    CartSvc->>Redis: HSET cart:user:12345:items {product_101: {quantity:2, ...}}
    CartSvc->>Redis: HSET cart:user:12345 {total_items:3, total:1299.97}
    CartSvc->>Redis: EXPIRE cart:user:12345 604800
    
    CartSvc-->>Gateway: 201 Created {item added}
    Gateway-->>Frontend: Success response
    Frontend->>User: Show "Added to cart" notification
```

---

### 2. View Cart Flow

```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant Gateway
    participant CartSvc as Cart Service
    participant Redis
    participant ProductSvc as Product Service

    User->>Frontend: Navigate to cart page
    Frontend->>Gateway: GET /api/v1/cart
    Gateway->>CartSvc: Forward request
    
    CartSvc->>Redis: HGETALL cart:user:12345
    Redis-->>CartSvc: Cart metadata
    
    CartSvc->>Redis: HGETALL cart:user:12345:items
    Redis-->>CartSvc: Cart items
    
    loop For each item
        CartSvc->>ProductSvc: Validate price & availability
        ProductSvc-->>CartSvc: Current price, stock status
    end
    
    CartSvc->>CartSvc: Recalculate totals if prices changed
    CartSvc-->>Gateway: 200 OK {cart with items}
    Gateway-->>Frontend: Cart data
    Frontend->>User: Display cart with items, prices, total
```

---

### 3. Update Cart Item Flow

```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant Gateway
    participant CartSvc as Cart Service
    participant Redis
    participant InventorySvc as Inventory Service

    User->>Frontend: Change quantity to 5
    Frontend->>Gateway: PATCH /api/v1/cart/items/item_1 {quantity: 5}
    Gateway->>CartSvc: Forward request
    
    CartSvc->>InventorySvc: Check stock for quantity: 5
    InventorySvc-->>CartSvc: Stock available
    
    CartSvc->>Redis: Update item quantity
    CartSvc->>Redis: Recalculate cart totals
    
    CartSvc-->>Gateway: 200 OK {updated item}
    Gateway-->>Frontend: Success
    Frontend->>User: Show new total
```

---

### 4. Merge Guest Cart (After Login)

```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant Gateway
    participant CartSvc as Cart Service
    participant Redis

    User->>Frontend: Login after browsing as guest
    Frontend->>Gateway: POST /api/v1/cart/merge {guest_cart_id}
    Gateway->>CartSvc: Forward merge request
    
    CartSvc->>Redis: GET cart:guest:abc123 (guest cart)
    CartSvc->>Redis: GET cart:user:12345 (user cart)
    
    CartSvc->>CartSvc: Merge logic: combine items, resolve duplicates
    
    CartSvc->>Redis: HSET cart:user:12345 (merged cart)
    CartSvc->>Redis: DEL cart:guest:abc123 (delete guest cart)
    
    CartSvc-->>Gateway: 200 OK {merged cart}
    Gateway-->>Frontend: Cart updated
    Frontend->>User: Show merged cart
```

---

## Inter-Service Communication

### Services Called by Cart Service

1. **Product Service**
   - **Purpose**: Validate product exists, fetch current price
   - **Endpoint**: `GET /api/v1/products/{id}`
   - **Protocol**: REST (sync)

2. **Inventory Service**
   - **Purpose**: Check stock availability
   - **Endpoint**: `GET /api/v1/inventory/check`
   - **Protocol**: REST (sync)

3. **Promotion Service** (if exists)
   - **Purpose**: Validate promo codes
   - **Endpoint**: `POST /api/v1/promotions/validate`
   - **Protocol**: REST (sync)

### Services That Call Cart Service

1. **Order Service**
   - **Purpose**: Convert cart to order
   - **Endpoint**: `GET /api/v1/cart/{cart_id}`
   - **Protocol**: REST (sync)

2. **Frontend Service**
   - **Purpose**: All cart operations
   - **Protocol**: REST via API Gateway

### Event Publishing

Cart Service publishes these events to Kafka:

- `cart.item.added`
- `cart.item.removed`
- `cart.item.updated`
- `cart.abandoned`
- `cart.converted` (to order)

**Example Event**:
```json
{
  "event_type": "cart.item.added",
  "timestamp": "2026-01-10T10:30:00Z",
  "data": {
    "cart_id": "cart_12345",
    "user_id": 12345,
    "product_id": 101,
    "quantity": 2,
    "price": 399.99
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
    "code": "PRODUCT_OUT_OF_STOCK",
    "message": "Product is currently out of stock",
    "details": {
      "product_id": 101,
      "requested_quantity": 5,
      "available_quantity": 0
    }
  },
  "timestamp": "2026-01-10T10:30:00Z",
  "request_id": "req_abc123"
}
```

### Common Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `CART_NOT_FOUND` | 404 | Cart does not exist |
| `PRODUCT_NOT_FOUND` | 404 | Product does not exist |
| `PRODUCT_OUT_OF_STOCK` | 409 | Product unavailable |
| `QUANTITY_EXCEEDS_LIMIT` | 422 | Quantity exceeds max allowed |
| `INVALID_PROMO_CODE` | 404 | Promo code invalid |
| `PROMO_CODE_EXPIRED` | 422 | Promo code expired |
| `CART_ITEM_NOT_FOUND` | 404 | Item not in cart |
| `CART_LOCKED` | 409 | Cart is being modified |

---

## Performance Considerations

### Caching Strategy

1. **Cart Data**: Redis primary storage (7 days TTL)
2. **Product Prices**: Redis cache (15 min TTL)
3. **Stock Data**: Redis cache (5 min TTL)
4. **Promo Codes**: Redis cache (1 hour TTL)

### Optimization Techniques

1. **Distributed Locking**
   - Use Redis `SET NX EX` for cart modifications
   - Prevents race conditions on concurrent updates

2. **Batch Operations**
   - Use Redis pipelines for multiple operations
   - Reduces network round trips

3. **Async Operations**
   - Cart abandonment tracking (async)
   - Analytics events (async via Kafka)
   - MySQL persistence (async background job)

4. **Connection Pooling**
   - Redis connection pool: 50-100 connections
   - HTTP client pool for service calls

### Monitoring Metrics

- **Cart operations/sec**: Target >10,000 ops/sec
- **Response time**: P95 < 50ms, P99 < 100ms
- **Redis hit rate**: >95%
- **Cart abandonment rate**: Track for recovery campaigns
- **Cart conversion rate**: Track business metrics

### Scaling Strategy

1. **Horizontal Scaling**: Deploy multiple Cart Service instances
2. **Redis Clustering**: Shard carts across Redis cluster
3. **Read Replicas**: MySQL read replicas for analytics queries
4. **CDN**: Cache product images referenced in cart

---

## Security Considerations

### Authentication & Authorization

- All endpoints require valid JWT token (except guest carts)
- Users can only access their own carts
- Guest carts identified by secure session ID

### Data Protection

- PII data encrypted at rest in MySQL
- Sensitive data (payment info) never stored in cart
- Rate limiting: 100 requests/min per user

### Input Validation

- Quantity: 1-100 range
- Product ID: Positive integer validation
- Promo codes: Alphanumeric, 3-20 chars

---

## Testing Strategy

### Unit Tests
- Cart calculation logic
- Promo code validation
- Item quantity limits

### Integration Tests
- Product Service integration
- Inventory Service integration
- Redis operations

### Load Tests
- 10,000 concurrent cart operations
- 1 million carts in Redis
- Cart conversion under load

---

## Deployment

### Environment Variables

```bash
# Redis
REDIS_HOST=redis-cluster:6379
REDIS_PASSWORD=secret
REDIS_DB=0

# MySQL
MYSQL_HOST=mysql:3306
MYSQL_DATABASE=cart_db
MYSQL_USER=cart_user
MYSQL_PASSWORD=secret

# Service URLs
PRODUCT_SERVICE_URL=http://product-service:8000
INVENTORY_SERVICE_URL=http://inventory-service:9004

# Kafka
KAFKA_BROKERS=kafka-1:9092,kafka-2:9092
KAFKA_TOPIC_PREFIX=ecommerce

# Config
PORT=9001
LOG_LEVEL=info
CART_TTL_DAYS=7
GUEST_CART_TTL_HOURS=24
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
    "redis": "ok",
    "mysql": "ok",
    "product_service": "ok",
    "inventory_service": "ok"
  },
  "uptime": 86400
}
```

---

## Future Enhancements

1. **Save for Later**: Move items to wishlist
2. **Share Cart**: Generate shareable cart links
3. **Cart Templates**: Save recurring carts
4. **Smart Recommendations**: AI-based cart suggestions
5. **Multi-Currency**: Support multiple currencies
6. **Bulk Operations**: Add multiple items at once
