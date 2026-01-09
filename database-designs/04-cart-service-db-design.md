# Cart Service - Database Design

## Overview
**Service**: Cart Service  
**Technology**: Go 1.21+  
**Primary Database**: Redis (active carts)  
**Secondary Database**: MySQL 8.0+ (persistent carts)  
**Purpose**: Shopping cart management with high-performance operations  
**Port**: 9001

---

## Architecture Strategy

### Two-Tier Storage Approach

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

## Redis Data Structures

### Why Redis?
- **Sub-millisecond Latency**: In-memory storage for instant cart operations
- **Session Management**: Natural fit for ephemeral cart data
- **Atomic Operations**: INCR, DECR for quantity updates
- **TTL Support**: Automatic cart expiration
- **Pub/Sub**: Real-time cart updates
- **High Concurrency**: Handles 10k+ simultaneous cart operations

---

### 1. Active Cart (Hash)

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

### 2. Cart Items (Hash)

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

### 3. Cart Metadata (Hash)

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

### 4. Abandoned Carts (Sorted Set)

**Key Pattern**: `carts:abandoned`

```redis
# Track abandoned carts with timestamp scores
ZADD carts:abandoned 1705330200 "uuid-cart-12345"
ZADD carts:abandoned 1705330800 "uuid-cart-67890"

# Query abandoned carts older than 1 hour
ZRANGEBYSCORE carts:abandoned 0 (NOW-3600) WITHSCORES
```

---

### 5. Cart Operations Lock (String)

**Key Pattern**: `lock:cart:{cart_id}`

```redis
# Distributed lock for concurrent operations
SET lock:cart:uuid-cart-12345 "node-1" NX EX 5

# Release lock
DEL lock:cart:uuid-cart-12345
```

---

### 6. Price Cache (Hash)

**Key Pattern**: `cache:product:prices`

```redis
HSET cache:product:prices
  "507f1f77bcf86cd799439011" "1699.99"
  "507f1f77bcf86cd799439012" "99.99"

EXPIRE cache:product:prices 900  # 15 minutes
```

---

### 7. Stock Cache (Hash)

**Key Pattern**: `cache:product:stock`

```redis
HSET cache:product:stock
  "507f1f77bcf86cd799439011" "50"
  "507f1f77bcf86cd799439012" "120"

EXPIRE cache:product:stock 300  # 5 minutes
```

---

## MySQL Database Schema

### Why MySQL for Persistent Storage?
- **ACID Compliance**: Guaranteed data integrity
- **Complex Queries**: Join operations for analytics
- **Long-Term Storage**: Historical cart data
- **Backup & Recovery**: Reliable persistence
- **Relational Data**: User-cart-item relationships

---

### 1. `carts` Table

```sql
CREATE TABLE carts (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    cart_uuid VARCHAR(36) NOT NULL UNIQUE COMMENT 'UUID for Redis sync',
    
    -- User association
    user_id BIGINT UNSIGNED NULL COMMENT 'NULL for guest carts',
    session_id VARCHAR(100) NULL,
    
    -- Cart status
    status ENUM('active', 'abandoned', 'converted', 'expired', 'merged') DEFAULT 'active',
    
    -- Cart totals
    total_items INT UNSIGNED DEFAULT 0,
    subtotal DECIMAL(12, 2) DEFAULT 0.00,
    tax DECIMAL(10, 2) DEFAULT 0.00,
    shipping DECIMAL(10, 2) DEFAULT 0.00,
    discount DECIMAL(10, 2) DEFAULT 0.00,
    total DECIMAL(12, 2) DEFAULT 0.00,
    currency VARCHAR(3) DEFAULT 'USD',
    
    -- Promotions
    promo_code VARCHAR(50) NULL,
    promo_discount DECIMAL(10, 2) DEFAULT 0.00,
    
    -- Metadata
    ip_address VARCHAR(45) NULL,
    user_agent TEXT NULL,
    platform VARCHAR(20) NULL COMMENT 'web, mobile, app',
    device_type VARCHAR(20) NULL,
    
    -- UTM tracking
    utm_source VARCHAR(100) NULL,
    utm_medium VARCHAR(100) NULL,
    utm_campaign VARCHAR(100) NULL,
    utm_content VARCHAR(100) NULL,
    utm_term VARCHAR(100) NULL,
    
    -- Conversion tracking
    converted_to_order_id BIGINT UNSIGNED NULL,
    converted_at TIMESTAMP NULL,
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    last_activity_at TIMESTAMP NULL,
    expires_at TIMESTAMP NULL,
    abandoned_at TIMESTAMP NULL,
    deleted_at TIMESTAMP NULL,
    
    -- Indexes
    INDEX idx_user_id (user_id),
    INDEX idx_session_id (session_id),
    INDEX idx_status (status),
    INDEX idx_created_at (created_at),
    INDEX idx_abandoned_at (abandoned_at),
    INDEX idx_expires_at (expires_at),
    INDEX idx_converted_to_order_id (converted_to_order_id),
    
    -- Composite indexes
    INDEX idx_user_status (user_id, status),
    INDEX idx_status_updated (status, updated_at),
    
    -- Foreign key
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE SET NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

---

### 2. `cart_items` Table

```sql
CREATE TABLE cart_items (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    cart_id BIGINT UNSIGNED NOT NULL,
    
    -- Product reference (from Product Service)
    product_id VARCHAR(24) NOT NULL COMMENT 'MongoDB ObjectId',
    variant_id VARCHAR(24) NULL COMMENT 'MongoDB ObjectId',
    sku VARCHAR(100) NOT NULL,
    
    -- Product snapshot (at time of adding to cart)
    name VARCHAR(255) NOT NULL,
    image_url VARCHAR(512) NULL,
    
    -- Pricing
    price DECIMAL(10, 2) NOT NULL COMMENT 'Price at time of adding',
    original_price DECIMAL(10, 2) NULL,
    quantity INT UNSIGNED NOT NULL DEFAULT 1,
    subtotal DECIMAL(12, 2) GENERATED ALWAYS AS (price * quantity) STORED,
    
    -- Product attributes (JSON for flexibility)
    attributes JSON NULL COMMENT 'Color, size, etc',
    
    -- Inventory tracking
    in_stock BOOLEAN DEFAULT TRUE,
    stock_quantity INT UNSIGNED NULL,
    max_quantity INT UNSIGNED DEFAULT 10,
    
    -- Shipping details
    weight DECIMAL(10, 2) NULL,
    shipping_class VARCHAR(50) NULL,
    
    -- Timestamps
    added_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    -- Foreign key
    FOREIGN KEY (cart_id) REFERENCES carts(id) ON DELETE CASCADE,
    
    -- Indexes
    INDEX idx_cart_id (cart_id),
    INDEX idx_product_id (product_id),
    INDEX idx_sku (sku),
    INDEX idx_variant_id (variant_id),
    
    -- Unique constraint: one SKU per cart
    UNIQUE KEY idx_unique_cart_product (cart_id, product_id, variant_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

---

### 3. `cart_events` Table

**Purpose**: Event log for cart analytics and recovery

```sql
CREATE TABLE cart_events (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    cart_id BIGINT UNSIGNED NOT NULL,
    
    -- Event details
    event_type VARCHAR(50) NOT NULL COMMENT 'item_added, item_removed, quantity_changed, etc',
    event_data JSON NULL,
    
    -- Product reference
    product_id VARCHAR(24) NULL,
    sku VARCHAR(100) NULL,
    
    -- Changes
    quantity_before INT NULL,
    quantity_after INT NULL,
    price_before DECIMAL(10, 2) NULL,
    price_after DECIMAL(10, 2) NULL,
    
    -- Metadata
    ip_address VARCHAR(45) NULL,
    user_agent TEXT NULL,
    
    -- Timestamp
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    -- Foreign key
    FOREIGN KEY (cart_id) REFERENCES carts(id) ON DELETE CASCADE,
    
    -- Indexes
    INDEX idx_cart_id (cart_id),
    INDEX idx_event_type (event_type),
    INDEX idx_created_at (created_at),
    INDEX idx_product_id (product_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci
PARTITION BY RANGE (YEAR(created_at)) (
    PARTITION p2024 VALUES LESS THAN (2025),
    PARTITION p2025 VALUES LESS THAN (2026),
    PARTITION p2026 VALUES LESS THAN (2027),
    PARTITION pmax VALUES LESS THAN MAXVALUE
);
```

**Event Types**:
- `item_added`: Product added to cart
- `item_removed`: Product removed from cart
- `quantity_increased`: Item quantity increased
- `quantity_decreased`: Item quantity decreased
- `promo_applied`: Promo code applied
- `promo_removed`: Promo code removed
- `cart_cleared`: All items removed
- `cart_merged`: Guest cart merged with user cart

---

### 4. `cart_recovery` Table

**Purpose**: Track abandoned cart recovery campaigns

```sql
CREATE TABLE cart_recovery (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    cart_id BIGINT UNSIGNED NOT NULL,
    
    -- Recovery details
    email VARCHAR(255) NOT NULL,
    recovery_token VARCHAR(64) NOT NULL UNIQUE,
    
    -- Campaign tracking
    email_sent_at TIMESTAMP NULL,
    email_opened_at TIMESTAMP NULL,
    link_clicked_at TIMESTAMP NULL,
    recovered_at TIMESTAMP NULL,
    
    -- Recovery outcome
    status ENUM('pending', 'sent', 'opened', 'clicked', 'recovered', 'expired') DEFAULT 'pending',
    recovery_order_id BIGINT UNSIGNED NULL,
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMP NOT NULL,
    
    -- Foreign key
    FOREIGN KEY (cart_id) REFERENCES carts(id) ON DELETE CASCADE,
    
    -- Indexes
    INDEX idx_cart_id (cart_id),
    INDEX idx_recovery_token (recovery_token),
    INDEX idx_status (status),
    INDEX idx_expires_at (expires_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

---

### 5. `outbox_events` Table

**Purpose**: Transactional outbox pattern for event publishing

```sql
CREATE TABLE outbox_events (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    
    -- Event identification
    aggregate_type VARCHAR(50) NOT NULL DEFAULT 'cart',
    aggregate_id BIGINT UNSIGNED NOT NULL,
    event_type VARCHAR(100) NOT NULL,
    
    -- Event payload
    payload JSON NOT NULL,
    
    -- Publishing status
    status ENUM('pending', 'processing', 'published', 'failed') DEFAULT 'pending',
    published_at TIMESTAMP NULL,
    retry_count TINYINT UNSIGNED DEFAULT 0,
    error_message TEXT NULL,
    
    -- Idempotency
    idempotency_key VARCHAR(100) NULL UNIQUE,
    
    -- Timestamp
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    -- Indexes
    INDEX idx_status (status),
    INDEX idx_created_at (created_at),
    INDEX idx_aggregate (aggregate_type, aggregate_id),
    INDEX idx_event_type (event_type),
    
    -- Composite index for polling unpublished events
    INDEX idx_pending_events (status, created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

---

## Redis-MySQL Sync Strategy

### Write-Through Cache Pattern

```go
// cart/repository.go
package cart

import (
    "context"
    "encoding/json"
    "time"
)

type CartRepository struct {
    redis *redis.Client
    mysql *sql.DB
}

// AddItemToCart - Write to both Redis (hot) and MySQL (persistent)
func (r *CartRepository) AddItemToCart(ctx context.Context, cartID string, item CartItem) error {
    // 1. Acquire distributed lock
    lock := r.acquireLock(ctx, cartID)
    defer lock.Release()
    
    // 2. Write to Redis (hot storage)
    pipe := r.redis.Pipeline()
    itemJSON, _ := json.Marshal(item)
    pipe.HSet(ctx, fmt.Sprintf("cart:user:%s:items", cartID), item.ProductID, itemJSON)
    pipe.HIncrBy(ctx, fmt.Sprintf("cart:user:%s", cartID), "total_items", 1)
    pipe.HIncrByFloat(ctx, fmt.Sprintf("cart:user:%s", cartID), "subtotal", item.Subtotal)
    pipe.HSet(ctx, fmt.Sprintf("cart:user:%s", cartID), "updated_at", time.Now())
    _, err := pipe.Exec(ctx)
    if err != nil {
        return err
    }
    
    // 3. Write to MySQL (persistent storage)
    tx, _ := r.mysql.BeginTx(ctx, nil)
    _, err = tx.Exec(`
        INSERT INTO cart_items (cart_id, product_id, sku, name, price, quantity, attributes)
        VALUES (?, ?, ?, ?, ?, ?, ?)
        ON DUPLICATE KEY UPDATE quantity = quantity + VALUES(quantity), updated_at = NOW()
    `, cartID, item.ProductID, item.SKU, item.Name, item.Price, item.Quantity, item.Attributes)
    
    if err != nil {
        tx.Rollback()
        return err
    }
    
    // 4. Log event to outbox
    _, err = tx.Exec(`
        INSERT INTO outbox_events (aggregate_type, aggregate_id, event_type, payload, idempotency_key)
        VALUES ('cart', ?, 'cart.item_added', ?, ?)
    `, cartID, itemJSON, generateIdempotencyKey(cartID, item.ProductID))
    
    if err != nil {
        tx.Rollback()
        return err
    }
    
    tx.Commit()
    return nil
}

// GetCart - Read from Redis first (cache), fallback to MySQL
func (r *CartRepository) GetCart(ctx context.Context, userID string) (*Cart, error) {
    // 1. Try Redis first
    cartData, err := r.redis.HGetAll(ctx, fmt.Sprintf("cart:user:%s", userID)).Result()
    if err == nil && len(cartData) > 0 {
        return parseCartFromRedis(cartData), nil
    }
    
    // 2. Fallback to MySQL
    cart, err := r.loadCartFromMySQL(ctx, userID)
    if err != nil {
        return nil, err
    }
    
    // 3. Warm up Redis cache
    r.writeCartToRedis(ctx, cart)
    
    return cart, nil
}
```

---

## Cart Operations

### 1. Add Item to Cart

```go
func (s *CartService) AddItem(ctx context.Context, userID, productID string, quantity int) error {
    // 1. Validate stock availability
    inStock, stockQty := s.checkStock(productID)
    if !inStock || stockQty < quantity {
        return ErrInsufficientStock
    }
    
    // 2. Get product details and price
    product := s.getProductDetails(productID)
    
    // 3. Create cart item
    item := CartItem{
        ProductID: productID,
        SKU: product.SKU,
        Name: product.Name,
        Price: product.Price,
        Quantity: quantity,
        Subtotal: product.Price * float64(quantity),
    }
    
    // 4. Add to cart (Redis + MySQL)
    return s.repo.AddItemToCart(ctx, userID, item)
}
```

### 2. Update Item Quantity

```go
func (s *CartService) UpdateQuantity(ctx context.Context, userID, productID string, newQuantity int) error {
    if newQuantity == 0 {
        return s.RemoveItem(ctx, userID, productID)
    }
    
    // Validate stock
    inStock, stockQty := s.checkStock(productID)
    if !inStock || stockQty < newQuantity {
        return ErrInsufficientStock
    }
    
    // Update Redis
    s.redis.HSet(ctx, fmt.Sprintf("cart:user:%s:items", userID), productID, newQuantity)
    
    // Update MySQL
    s.mysql.Exec(`UPDATE cart_items SET quantity = ?, updated_at = NOW() WHERE cart_id = ? AND product_id = ?`, newQuantity, userID, productID)
    
    return nil
}
```

### 3. Merge Guest Cart to User Cart

```go
func (s *CartService) MergeGuestCart(ctx context.Context, guestSessionID, userID string) error {
    // 1. Load guest cart from Redis
    guestCart := s.repo.GetCartBySession(ctx, guestSessionID)
    if guestCart == nil {
        return nil // No guest cart to merge
    }
    
    // 2. Load user cart
    userCart := s.repo.GetCart(ctx, userID)
    
    // 3. Merge items (combine quantities for duplicates)
    for _, item := range guestCart.Items {
        s.repo.AddItemToCart(ctx, userID, item)
    }
    
    // 4. Delete guest cart
    s.redis.Del(ctx, fmt.Sprintf("cart:guest:%s", guestSessionID))
    
    // 5. Mark as merged in MySQL
    s.mysql.Exec(`UPDATE carts SET status = 'merged' WHERE session_id = ?`, guestSessionID)
    
    return nil
}
```

---

## Performance Optimization

### Redis Configuration

```ini
# redis.conf
maxmemory 4gb
maxmemory-policy allkeys-lru
save 900 1
save 300 10
save 60 10000
appendonly yes
appendfsync everysec
```

### Connection Pooling

```go
// Redis connection pool
redisClient := redis.NewClient(&redis.Options{
    Addr:         "localhost:6379",
    PoolSize:     100,
    MinIdleConns: 10,
    MaxRetries:   3,
    DialTimeout:  5 * time.Second,
    ReadTimeout:  3 * time.Second,
    WriteTimeout: 3 * time.Second,
})

// MySQL connection pool
db.SetMaxOpenConns(50)
db.SetMaxIdleConns(10)
db.SetConnMaxLifetime(time.Hour)
```

---

## Monitoring & Alerts

### Key Metrics

```sql
-- Active carts count
SELECT COUNT(*) FROM carts WHERE status = 'active' AND updated_at > DATE_SUB(NOW(), INTERVAL 7 DAY);

-- Cart abandonment rate
SELECT 
    COUNT(CASE WHEN status = 'abandoned' THEN 1 END) * 100.0 / COUNT(*) AS abandonment_rate
FROM carts 
WHERE created_at > DATE_SUB(NOW(), INTERVAL 30 DAY);

-- Average cart value
SELECT AVG(total) FROM carts WHERE status = 'active';

-- Cart conversion rate
SELECT 
    COUNT(CASE WHEN status = 'converted' THEN 1 END) * 100.0 / COUNT(*) AS conversion_rate
FROM carts 
WHERE created_at > DATE_SUB(NOW(), INTERVAL 30 DAY);
```

### Redis Monitoring

```bash
# Check memory usage
redis-cli INFO memory

# Monitor commands
redis-cli MONITOR

# Check slow queries
redis-cli SLOWLOG GET 10
```

---

## Summary

**Primary Storage**: Redis (in-memory)  
**Backup Storage**: MySQL (persistent)  
**Cache Strategy**: Write-through  
**TTL**: 7 days (user carts), 24 hours (guest carts)  
**Latency**: <10ms (Redis), <50ms (MySQL)  
**Throughput**: 3,000 operations/sec  
**Availability**: 99.9%  

**Best Practices Implemented**:
✅ Two-tier storage (Redis + MySQL)  
✅ Distributed locking for concurrency  
✅ Atomic operations with pipelining  
✅ Write-through cache pattern  
✅ Automatic cart expiration (TTL)  
✅ Guest cart merging  
✅ Event sourcing with outbox pattern  
✅ Cart abandonment tracking  
✅ Price and stock caching  
✅ Session-based cart management
