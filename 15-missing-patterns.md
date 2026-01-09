# Core Architecture Patterns Implementation

Implementation of Cache-Aside and Anti-Corruption Layer patterns for the e-commerce platform.

## 1. Cache-Aside Pattern Implementation

### Pattern Overview

```mermaid
graph LR
    APP[Application] --> CACHE{Check Cache}
    CACHE -->|Cache Hit| RETURN[Return Data]
    CACHE -->|Cache Miss| DB[(Database)]
    DB --> UPDATE_CACHE[Update Cache]
    UPDATE_CACHE --> RETURN
    
    KAFKA[Kafka Events] -.->|Invalidate| CACHE
```

### Cache TTL Configuration

```yaml
# config/cache/redis-ttl.yaml
cache_configuration:
  redis:
    host: redis-cluster
    port: 6379
    db: 0
    max_retries: 3
    pool_size: 100
    
  ttl_strategy:
    # User domain
    user_profile:
      ttl: 3600  # 1 hour
      key_pattern: "user:profile:{user_id}"
      invalidate_on:
        - user.updated
        - user.deleted
    
    user_addresses:
      ttl: 7200  # 2 hours
      key_pattern: "user:addresses:{user_id}"
      invalidate_on:
        - address.created
        - address.updated
        - address.deleted
    
    # Product domain
    product_details:
      ttl: 3600  # 1 hour
      key_pattern: "product:{product_id}"
      invalidate_on:
        - product.updated
        - product.price_changed
        - product.deleted
      warm_on_startup: true
      warm_strategy: "most_viewed_1000"
    
    product_list:
      ttl: 600  # 10 minutes
      key_pattern: "products:list:{category}:{page}"
      invalidate_on:
        - product.created
        - product.updated
        - product.deleted
    
    product_search_results:
      ttl: 300  # 5 minutes
      key_pattern: "search:{query_hash}"
      max_cached_queries: 10000
    
    # Cart domain
    cart_data:
      ttl: 604800  # 7 days
      key_pattern: "cart:{user_id}"
      invalidate_on:
        - cart.updated
        - order.created
    
    # Inventory domain
    stock_levels:
      ttl: 300  # 5 minutes (short TTL for accuracy)
      key_pattern: "inventory:stock:{product_id}"
      invalidate_on:
        - inventory.stock_updated
        - inventory.stock_reserved
    
    # Order domain
    order_details:
      ttl: 1800  # 30 minutes
      key_pattern: "order:{order_id}"
      invalidate_on:
        - order.updated
        - order.status_changed
    
    user_orders:
      ttl: 900  # 15 minutes
      key_pattern: "user:orders:{user_id}"
      invalidate_on:
        - order.created
        - order.updated
```

### Cache-Aside Implementation

**Go Implementation**:

```go
// pkg/cache/cache_aside.go
package cache

import (
    "context"
    "encoding/json"
    "fmt"
    "time"
    
    "github.com/go-redis/redis/v8"
)

type CacheAside struct {
    redis  *redis.Client
    config *CacheConfig
}

type CacheConfig struct {
    DefaultTTL time.Duration
    KeyPrefix  string
}

func NewCacheAside(redisClient *redis.Client, config *CacheConfig) *CacheAside {
    return &CacheAside{
        redis:  redisClient,
        config: config,
    }
}

// Get with cache-aside pattern
func (c *CacheAside) Get(ctx context.Context, key string, entity interface{}, loader func() (interface{}, error)) error {
    cacheKey := c.buildKey(key)
    
    // 1. Try to get from cache
    data, err := c.redis.Get(ctx, cacheKey).Bytes()
    if err == nil {
        // Cache hit - deserialize and return
        return json.Unmarshal(data, entity)
    }
    
    if err != redis.Nil {
        // Redis error (not cache miss)
        log.Errorf("Redis error: %v", err)
        // Continue to load from source
    }
    
    // 2. Cache miss - load from source
    result, err := loader()
    if err != nil {
        return err
    }
    
    // 3. Store in cache
    go c.Set(context.Background(), key, result, c.config.DefaultTTL)
    
    // 4. Return data
    return c.copyValue(result, entity)
}

// Set cache value
func (c *CacheAside) Set(ctx context.Context, key string, value interface{}, ttl time.Duration) error {
    cacheKey := c.buildKey(key)
    
    data, err := json.Marshal(value)
    if err != nil {
        return err
    }
    
    return c.redis.Set(ctx, cacheKey, data, ttl).Err()
}

// Delete cache entry
func (c *CacheAside) Delete(ctx context.Context, keys ...string) error {
    cacheKeys := make([]string, len(keys))
    for i, key := range keys {
        cacheKeys[i] = c.buildKey(key)
    }
    
    return c.redis.Del(ctx, cacheKeys...).Err()
}

// Example: Product Service
func (s *ProductService) GetProduct(ctx context.Context, productID string) (*Product, error) {
    var product Product
    
    err := s.cache.Get(
        ctx,
        fmt.Sprintf("product:%s", productID),
        &product,
        func() (interface{}, error) {
            // Load from MongoDB
            return s.repository.FindByID(ctx, productID)
        },
    )
    
    return &product, err
}
```

**PHP Laravel Implementation**:

```php
// app/Services/Cache/CacheAsideService.php
namespace App\Services\Cache;

use Illuminate\Support\Facades\Redis;
use Illuminate\Support\Facades\Log;

class CacheAsideService
{
    private $redis;
    private $defaultTTL = 3600;
    
    public function __construct()
    {
        $this->redis = Redis::connection();
    }
    
    /**
     * Get with cache-aside pattern
     */
    public function get(string $key, callable $loader, int $ttl = null): mixed
    {
        $cacheKey = $this->buildKey($key);
        
        // 1. Try to get from cache
        $cached = $this->redis->get($cacheKey);
        if ($cached !== null) {
            return json_decode($cached, true);
        }
        
        // 2. Cache miss - load from source
        $data = $loader();
        
        // 3. Store in cache (async)
        $this->setAsync($key, $data, $ttl ?? $this->defaultTTL);
        
        // 4. Return data
        return $data;
    }
    
    /**
     * Set cache value
     */
    public function set(string $key, $value, int $ttl = null): void
    {
        $cacheKey = $this->buildKey($key);
        $ttl = $ttl ?? $this->defaultTTL;
        
        $this->redis->setex($cacheKey, $ttl, json_encode($value));
    }
    
    /**
     * Delete cache entries
     */
    public function delete(string ...$keys): void
    {
        $cacheKeys = array_map(fn($key) => $this->buildKey($key), $keys);
        $this->redis->del(...$cacheKeys);
    }
    
    /**
     * Invalidate cache based on pattern
     */
    public function invalidatePattern(string $pattern): void
    {
        $keys = $this->redis->keys($this->buildKey($pattern));
        if (!empty($keys)) {
            $this->redis->del(...$keys);
        }
    }
}

// app/Services/UserService.php
class UserService
{
    private $cache;
    private $userRepository;
    
    public function getUser(int $userId): User
    {
        return $this->cache->get(
            "user:profile:{$userId}",
            fn() => $this->userRepository->find($userId),
            3600  // 1 hour TTL
        );
    }
    
    public function updateUser(int $userId, array $data): User
    {
        $user = $this->userRepository->update($userId, $data);
        
        // Invalidate cache
        $this->cache->delete("user:profile:{$userId}");
        
        // Publish event for other instances
        event(new UserUpdated($user));
        
        return $user;
    }
}
```

### Cache Warming Strategy

```yaml
# Cache warming on startup
cache_warming:
  enabled: true
  on_startup: true
  strategies:
    product_catalog:
      type: "most_viewed"
      count: 1000
      ttl: 3600
      query: "SELECT * FROM products ORDER BY view_count DESC LIMIT 1000"
    
    categories:
      type: "all"
      ttl: 86400
      
    popular_searches:
      type: "most_frequent"
      count: 500
      period: "7_days"
```

**Implementation**:

```go
// cmd/cache-warmer/main.go
package main

func warmCache(ctx context.Context) error {
    // Warm product catalog
    products, err := productRepo.GetMostViewed(ctx, 1000)
    if err != nil {
        return err
    }
    
    for _, product := range products {
        key := fmt.Sprintf("product:%s", product.ID)
        cache.Set(ctx, key, product, 1*time.Hour)
    }
    
    // Warm categories
    categories, err := categoryRepo.GetAll(ctx)
    if err != nil {
        return err
    }
    
    cache.Set(ctx, "categories:all", categories, 24*time.Hour)
    
    log.Info("Cache warming completed")
    return nil
}
```

### Cache Invalidation via Kafka

```go
// internal/consumer/cache_invalidation_consumer.go
package consumer

type CacheInvalidationConsumer struct {
    kafka  *kafka.Consumer
    cache  *cache.CacheAside
}

func (c *CacheInvalidationConsumer) Start(ctx context.Context) error {
    topics := []string{
        "user.updated",
        "product.updated",
        "inventory.stock_updated",
        "order.updated",
    }
    
    c.kafka.Subscribe(topics, nil)
    
    for {
        select {
        case <-ctx.Done():
            return nil
        default:
            msg, err := c.kafka.ReadMessage(-1)
            if err != nil {
                continue
            }
            
            c.handleCacheInvalidation(msg)
        }
    }
}

func (c *CacheInvalidationConsumer) handleCacheInvalidation(msg *kafka.Message) {
    var event Event
    json.Unmarshal(msg.Value, &event)
    
    switch msg.Topic {
    case "user.updated":
        c.cache.Delete(
            context.Background(),
            fmt.Sprintf("user:profile:%s", event.UserID),
            fmt.Sprintf("user:addresses:%s", event.UserID),
        )
        
    case "product.updated":
        c.cache.Delete(
            context.Background(),
            fmt.Sprintf("product:%s", event.ProductID),
        )
        // Invalidate product lists
        c.cache.InvalidatePattern("products:list:*")
        
    case "inventory.stock_updated":
        c.cache.Delete(
            context.Background(),
            fmt.Sprintf("inventory:stock:%s", event.ProductID),
        )
    }
}
```

## 2. Strangler Fig Pattern

### Pattern Overview

Used for migrating from legacy monolith to microservices.

```mermaid
graph TB
    subgraph "Phase 1: Initial"
        CLIENT1[Clients] --> PROXY1[API Gateway]
        PROXY1 --> LEGACY1[Legacy Monolith]
    end
    
    subgraph "Phase 2: Strangling"
        CLIENT2[Clients] --> PROXY2[API Gateway]
        PROXY2 -->|New Routes| NEW_SVC[New Microservices]
        PROXY2 -->|Old Routes| LEGACY2[Legacy Monolith]
    end
    
    subgraph "Phase 3: Complete"
        CLIENT3[Clients] --> PROXY3[API Gateway]
        PROXY3 --> NEW_SVC2[Microservices Only]
    end
```

### Migration Strategy

```yaml
# Kong API Gateway routing configuration
strangler_fig_migration:
  phase: 2  # Currently strangling legacy
  
  routes:
    # Phase 1: Already migrated to microservices
    user_management:
      path: /api/v1/users/*
      service: user-service
      migrated: true
      legacy_fallback: false
    
    auth:
      path: /api/v1/auth/*
      service: user-service
      migrated: true
      legacy_fallback: false
    
    # Phase 2: In progress - dual routing
    products:
      path: /api/v1/products/*
      service: product-service
      migrated: true
      legacy_fallback: true
      fallback_service: legacy-api
      canary_percentage: 80  # 80% to new service
    
    # Phase 3: Not yet migrated - legacy only
    customer_support:
      path: /api/v1/support/*
      service: legacy-api
      migrated: false
      migration_planned: "Q2 2026"
```

**Kong Configuration**:

```yaml
# kong-strangler-fig.yaml
services:
  - name: product-service-new
    url: http://product-service:3001
    
  - name: legacy-api
    url: http://legacy-monolith:8080

routes:
  # New service route
  - name: products-new
    service: product-service-new
    paths:
      - /api/v1/products
    plugins:
      - name: request-transformer
        config:
          add:
            headers:
              - X-Routed-To:new-service
      
      # Canary release plugin
      - name: canary
        config:
          start: 0
          duration: 3600
          steps: 20
          upstream_fallback: true
          upstream_host: legacy-api

  # Legacy fallback route
  - name: products-legacy-fallback
    service: legacy-api
    paths:
      - /api/v1/products
    plugins:
      - name: request-transformer
        config:
          add:
            headers:
              - X-Routed-To:legacy
      - name: response-transformer
        config:
          add:
            headers:
              - X-Deprecated:true
              - X-Migration-Date:2026-06-01
```

## 3. Anti-Corruption Layer (ACL)

### Pattern Overview

Protects domain model from external APIs (payment gateways).

```mermaid
graph TB
    DOMAIN[Payment Domain Model] --> ACL[Anti-Corruption Layer]
    ACL --> INTERFACE[PaymentGatewayInterface]
    INTERFACE --> STRIPE_ADAPTER[StripeAdapter]
    INTERFACE --> PAYPAL_ADAPTER[PayPalAdapter]
    STRIPE_ADAPTER --> STRIPE_API[Stripe API]
    PAYPAL_ADAPTER --> PAYPAL_API[PayPal API]
```

### Implementation

**Go Implementation**:

```go
// internal/domain/payment.go
package domain

// Domain model - free from external dependencies
type Payment struct {
    ID              string
    OrderID         string
    Amount          Money
    Currency        string
    Status          PaymentStatus
    PaymentMethod   PaymentMethod
    CustomerInfo    CustomerInfo
    CreatedAt       time.Time
}

type Money struct {
    Amount   int64  // Amount in cents
    Currency string
}

type PaymentStatus string

const (
    PaymentPending   PaymentStatus = "PENDING"
    PaymentCompleted PaymentStatus = "COMPLETED"
    PaymentFailed    PaymentStatus = "FAILED"
    PaymentRefunded  PaymentStatus = "REFUNDED"
)

// internal/domain/gateway_interface.go
// Domain interface (port)
type PaymentGatewayInterface interface {
    CreatePayment(ctx context.Context, request PaymentRequest) (*PaymentResponse, error)
    CapturePayment(ctx context.Context, transactionID string) error
    RefundPayment(ctx context.Context, transactionID string, amount Money) error
    GetPaymentStatus(ctx context.Context, transactionID string) (PaymentStatus, error)
}

type PaymentRequest struct {
    Amount         Money
    CustomerInfo   CustomerInfo
    PaymentMethod  PaymentMethod
    IdempotencyKey string
    Metadata       map[string]string
}

type PaymentResponse struct {
    TransactionID string
    Status        PaymentStatus
    Message       string
    CreatedAt     time.Time
}

// internal/infrastructure/stripe_adapter.go
package infrastructure

import (
    "github.com/stripe/stripe-go/v76"
    "github.com/stripe/stripe-go/v76/paymentintent"
)

// Adapter for Stripe API
type StripeAdapter struct {
    apiKey string
}

func NewStripeAdapter(apiKey string) *StripeAdapter {
    stripe.Key = apiKey
    return &StripeAdapter{apiKey: apiKey}
}

func (a *StripeAdapter) CreatePayment(ctx context.Context, request domain.PaymentRequest) (*domain.PaymentResponse, error) {
    // Translate domain model to Stripe model
    params := &stripe.PaymentIntentParams{
        Amount:   stripe.Int64(request.Amount.Amount),
        Currency: stripe.String(strings.ToLower(request.Amount.Currency)),
        Customer: stripe.String(a.translateCustomer(request.CustomerInfo)),
        PaymentMethodTypes: stripe.StringSlice([]string{
            a.translatePaymentMethod(request.PaymentMethod),
        }),
        Metadata: request.Metadata,
    }
    params.SetIdempotencyKey(request.IdempotencyKey)
    
    // Call Stripe API
    pi, err := paymentintent.New(params)
    if err != nil {
        return nil, a.translateError(err)
    }
    
    // Translate Stripe response to domain model
    return &domain.PaymentResponse{
        TransactionID: pi.ID,
        Status:        a.translateStatus(pi.Status),
        Message:       string(pi.Status),
        CreatedAt:     time.Unix(pi.Created, 0),
    }, nil
}

// Translator methods
func (a *StripeAdapter) translateStatus(stripeStatus stripe.PaymentIntentStatus) domain.PaymentStatus {
    switch stripeStatus {
    case stripe.PaymentIntentStatusSucceeded:
        return domain.PaymentCompleted
    case stripe.PaymentIntentStatusProcessing:
        return domain.PaymentPending
    case stripe.PaymentIntentStatusRequiresPaymentMethod,
         stripe.PaymentIntentStatusRequiresConfirmation,
         stripe.PaymentIntentStatusRequiresAction:
        return domain.PaymentPending
    case stripe.PaymentIntentStatusCanceled:
        return domain.PaymentFailed
    default:
        return domain.PaymentPending
    }
}

func (a *StripeAdapter) translatePaymentMethod(method domain.PaymentMethod) string {
    // Translate domain payment method to Stripe payment method
    switch method.Type {
    case "CREDIT_CARD":
        return "card"
    case "BANK_TRANSFER":
        return "sepa_debit"
    default:
        return "card"
    }
}

func (a *StripeAdapter) translateError(err error) error {
    // Translate Stripe errors to domain errors
    if stripeErr, ok := err.(*stripe.Error); ok {
        switch stripeErr.Code {
        case stripe.ErrorCodeCardDeclined:
            return domain.ErrPaymentDeclined
        case stripe.ErrorCodeInsufficientFunds:
            return domain.ErrInsufficientFunds
        default:
            return domain.ErrPaymentFailed
        }
    }
    return err
}

// internal/infrastructure/paypal_adapter.go
package infrastructure

import (
    "github.com/plutov/paypal/v4"
)

// Adapter for PayPal API
type PayPalAdapter struct {
    client *paypal.Client
}

func NewPayPalAdapter(clientID, secret string, isProduction bool) (*PayPalAdapter, error) {
    var client *paypal.Client
    var err error
    
    if isProduction {
        client, err = paypal.NewClient(clientID, secret, paypal.APIBaseLive)
    } else {
        client, err = paypal.NewClient(clientID, secret, paypal.APIBaseSandBox)
    }
    
    if err != nil {
        return nil, err
    }
    
    return &PayPalAdapter{client: client}, nil
}

func (a *PayPalAdapter) CreatePayment(ctx context.Context, request domain.PaymentRequest) (*domain.PaymentResponse, error) {
    // Translate domain model to PayPal model
    order, err := a.client.CreateOrder(ctx, paypal.OrderIntentCapture, []paypal.PurchaseUnitRequest{
        {
            Amount: &paypal.PurchaseUnitAmount{
                Currency: request.Amount.Currency,
                Value:    a.formatAmount(request.Amount.Amount),
            },
            CustomID: request.IdempotencyKey,
        },
    }, nil, nil)
    
    if err != nil {
        return nil, a.translateError(err)
    }
    
    // Translate PayPal response to domain model
    return &domain.PaymentResponse{
        TransactionID: order.ID,
        Status:        a.translateStatus(order.Status),
        Message:       order.Status,
        CreatedAt:     time.Now(),
    }, nil
}

func (a *PayPalAdapter) translateStatus(paypalStatus string) domain.PaymentStatus {
    switch paypalStatus {
    case "COMPLETED":
        return domain.PaymentCompleted
    case "CREATED", "SAVED", "APPROVED":
        return domain.PaymentPending
    case "VOIDED", "EXPIRED":
        return domain.PaymentFailed
    default:
        return domain.PaymentPending
    }
}

func (a *PayPalAdapter) formatAmount(amountInCents int64) string {
    // Convert cents to dollars
    return fmt.Sprintf("%.2f", float64(amountInCents)/100)
}

// internal/service/payment_service.go
package service

type PaymentService struct {
    gateway domain.PaymentGatewayInterface
    repo    PaymentRepository
}

func (s *PaymentService) ProcessPayment(ctx context.Context, req *ProcessPaymentRequest) (*domain.Payment, error) {
    // Use domain interface - doesn't know about Stripe or PayPal
    gatewayRequest := domain.PaymentRequest{
        Amount: domain.Money{
            Amount:   req.Amount,
            Currency: req.Currency,
        },
        CustomerInfo:   req.CustomerInfo,
        PaymentMethod:  req.PaymentMethod,
        IdempotencyKey: req.IdempotencyKey,
        Metadata: map[string]string{
            "order_id": req.OrderID,
        },
    }
    
    response, err := s.gateway.CreatePayment(ctx, gatewayRequest)
    if err != nil {
        return nil, err
    }
    
    // Create payment record in domain model
    payment := &domain.Payment{
        ID:            uuid.New().String(),
        OrderID:       req.OrderID,
        Amount:        gatewayRequest.Amount,
        Status:        response.Status,
        PaymentMethod: req.PaymentMethod,
        CustomerInfo:  req.CustomerInfo,
        CreatedAt:     time.Now(),
    }
    
    // Save to repository
    if err := s.repo.Save(ctx, payment); err != nil {
        return nil, err
    }
    
    return payment, nil
}

// Dependency injection - choose gateway at runtime
func NewPaymentService(gatewayType string) *PaymentService {
    var gateway domain.PaymentGatewayInterface
    
    switch gatewayType {
    case "stripe":
        gateway = infrastructure.NewStripeAdapter(os.Getenv("STRIPE_API_KEY"))
    case "paypal":
        gateway, _ = infrastructure.NewPayPalAdapter(
            os.Getenv("PAYPAL_CLIENT_ID"),
            os.Getenv("PAYPAL_SECRET"),
            false,
        )
    default:
        panic("unknown gateway type")
    }
    
    return &PaymentService{
        gateway: gateway,
        repo:    NewPaymentRepository(),
    }
}
```

This ACL pattern ensures:
1. Domain model is independent of external APIs
2. Easy to swap payment gateways
3. External API changes don't affect domain
4. Testable with mock adapters
