# E-Commerce System Flow Design

## Table of Contents
1. [Architecture Overview](#architecture-overview)
2. [User Registration & Authentication Flow](#user-registration--authentication-flow)
3. [Product Browsing & Search Flow](#product-browsing--search-flow)
4. [Shopping Cart Flow](#shopping-cart-flow)
5. [Order Placement Flow (Saga Pattern)](#order-placement-flow-saga-pattern)
6. [Payment Processing Flow](#payment-processing-flow)
7. [Order Fulfillment Flow](#order-fulfillment-flow)
8. [Review & Rating Flow](#review--rating-flow)
9. [Recommendation Flow](#recommendation-flow)
10. [Notification Flow](#notification-flow)

---

## Architecture Overview

```mermaid
graph TB
    Client[Client Apps: Web/Mobile]
    Gateway[Kong API Gateway :8000]
    Keycloak[Keycloak Auth :8080]
    
    Client --> Gateway
    Gateway --> Keycloak
    
    Gateway --> UserSvc[User Service :9001]
    Gateway --> ProductSvc[Product Service :9002]
    Gateway --> SearchSvc[Search Service :9003]
    Gateway --> CartSvc[Cart Service :9004]
    Gateway --> OrderSvc[Order Service :9005]
    Gateway --> PaymentSvc[Payment Service :9007]
    Gateway --> InventorySvc[Inventory Service :9008]
    Gateway --> ReviewSvc[Review Service :9012]
    Gateway --> RecommendSvc[Recommendation Service :9009]
    Gateway --> NotificationSvc[Notification Service :9006]
    Gateway --> AnalyticsSvc[Analytics Service :9010]
    Gateway --> ReportingSvc[Reporting Service :9011]
    Gateway --> FrontendSvc[Frontend Service :3000]
    
    Kafka[Apache Kafka]
    Redis[Redis Cache/Queue]
    
    UserSvc --> Kafka
    ProductSvc --> Kafka
    CartSvc --> Kafka
    OrderSvc --> Kafka
    PaymentSvc --> Kafka
    InventorySvc --> Kafka
    ReviewSvc --> Kafka
    NotificationSvc --> Kafka
    
    UserSvc --> Redis
    ProductSvc --> Redis
    CartSvc --> Redis
    OrderSvc --> Redis
    RecommendSvc --> Redis
```

---

## User Registration & Authentication Flow

### 1. New User Registration

```mermaid
sequenceDiagram
    actor User
    participant Frontend as Frontend Service
    participant Gateway as Kong API Gateway
    participant Keycloak as Keycloak
    participant UserSvc as User Service
    participant DB as MySQL (users)
    participant Kafka as Kafka
    participant NotifSvc as Notification Service

    User->>Frontend: Fill registration form
    Frontend->>Gateway: POST /api/v1/auth/register
    Gateway->>Keycloak: Create user in Keycloak
    Keycloak-->>Gateway: User created (user_id)
    
    Gateway->>UserSvc: POST /api/v1/users
    UserSvc->>DB: Insert user profile
    UserSvc->>DB: Insert to outbox_events
    DB-->>UserSvc: Success
    
    UserSvc->>Kafka: Publish user.created event
    UserSvc-->>Gateway: 201 Created {user_id, email}
    Gateway-->>Frontend: User created
    Frontend->>User: Show "Registration successful"
    
    Kafka->>NotifSvc: Consume user.created
    NotifSvc->>NotifSvc: Send welcome email
```

**Flow Steps**:
1. User submits registration form (email, password, name)
2. Frontend validates input client-side
3. Gateway forwards to Keycloak for user creation
4. Keycloak creates user with email/password
5. Gateway calls User Service to create profile
6. User Service stores profile in MySQL
7. Outbox pattern: Event stored in outbox_events table
8. Outbox publisher sends event to Kafka
9. Notification Service consumes event and sends welcome email
10. Frontend shows success message

**Error Handling**:
- Email already exists → 409 Conflict
- Invalid email format → 400 Bad Request
- Keycloak error → 503 Service Unavailable

---

### 2. User Login Flow

```mermaid
sequenceDiagram
    actor User
    participant Frontend as Frontend Service
    participant Gateway as Kong API Gateway
    participant Keycloak as Keycloak
    participant Redis as Redis Cache

    User->>Frontend: Enter email/password
    Frontend->>Gateway: POST /api/v1/auth/login
    Gateway->>Keycloak: Authenticate user
    Keycloak->>Keycloak: Verify credentials
    Keycloak-->>Gateway: JWT access_token + refresh_token
    
    Gateway->>Redis: Cache token metadata
    Redis-->>Gateway: OK
    
    Gateway-->>Frontend: 200 OK {access_token, refresh_token, user_info}
    Frontend->>Frontend: Store tokens in httpOnly cookie/localStorage
    Frontend->>User: Redirect to dashboard
```

**JWT Token Structure**:
```json
{
  "sub": "user_12345",
  "email": "user@example.com",
  "roles": ["customer"],
  "exp": 1704988800,
  "iat": 1704985200,
  "iss": "https://keycloak.ecommerz.com/realms/ecommerce"
}
```

---

### 3. OAuth2 Login (Google/Facebook)

```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant Gateway
    participant Keycloak
    participant Google as Google OAuth
    participant UserSvc as User Service

    User->>Frontend: Click "Login with Google"
    Frontend->>Gateway: GET /api/v1/auth/oauth/google
    Gateway->>Keycloak: Redirect to OAuth2 flow
    Keycloak->>Google: Authorization request
    Google->>User: Show consent screen
    User->>Google: Grant permission
    Google->>Keycloak: Authorization code
    Keycloak->>Google: Exchange code for tokens
    Google-->>Keycloak: Access token + user info
    
    Keycloak->>UserSvc: Check if user exists
    alt User exists
        UserSvc-->>Keycloak: User found
    else New user
        UserSvc->>UserSvc: Create user profile
        UserSvc-->>Keycloak: User created
    end
    
    Keycloak-->>Gateway: JWT tokens
    Gateway-->>Frontend: Redirect with tokens
    Frontend->>User: Login successful
```

---

## Product Browsing & Search Flow

### 1. Product Listing with Filters

```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant Gateway
    participant ProductSvc as Product Service
    participant Cache as Redis Cache
    participant MongoDB as MongoDB

    User->>Frontend: Browse category "Electronics"
    Frontend->>Gateway: GET /api/v1/products?category=electronics&page=1&limit=20
    Gateway->>Gateway: Verify JWT token
    
    Gateway->>ProductSvc: Forward request
    ProductSvc->>Cache: Check cache key: products:category:electronics:page:1
    
    alt Cache hit
        Cache-->>ProductSvc: Cached products
        ProductSvc-->>Gateway: 200 OK {products[]}
    else Cache miss
        ProductSvc->>MongoDB: Query products collection
        MongoDB-->>ProductSvc: Products data
        ProductSvc->>Cache: Store in cache (TTL: 30min)
        ProductSvc-->>Gateway: 200 OK {products[]}
    end
    
    Gateway-->>Frontend: Products list
    Frontend->>User: Display products grid
```

**API Request**:
```http
GET /api/v1/products?category=electronics&page=1&limit=20&sort=price_asc&filters[brand]=Sony,Samsung
Authorization: Bearer <jwt_token>
```

**API Response**:
```json
{
  "data": [
    {
      "id": 101,
      "name": "Sony WH-1000XM5",
      "category": "Electronics",
      "price": 399.99,
      "images": ["https://cdn.ecommerz.com/products/101/main.jpg"],
      "rating": 4.8,
      "in_stock": true
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 450,
    "pages": 23
  }
}
```

---

### 2. Product Search Flow

```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant Gateway
    participant SearchSvc as Search Service
    participant ES as Elasticsearch
    participant Cache as Redis
    participant AnalyticsSvc as Analytics Service

    User->>Frontend: Type "wireless headphones"
    Frontend->>Gateway: GET /api/v1/search?q=wireless+headphones
    Gateway->>SearchSvc: Forward search query
    
    SearchSvc->>Cache: Check cache: search:hash(wireless+headphones)
    
    alt Cache miss
        SearchSvc->>ES: Full-text search query
        ES->>ES: Analyze query, fuzzy matching
        ES-->>SearchSvc: Search results with scores
        SearchSvc->>Cache: Cache results (TTL: 5min)
    else Cache hit
        Cache-->>SearchSvc: Cached results
    end
    
    SearchSvc->>AnalyticsSvc: Track search event (async)
    SearchSvc-->>Gateway: 200 OK {results[]}
    Gateway-->>Frontend: Search results
    Frontend->>User: Display results with highlighting
```

**Elasticsearch Query**:
```json
{
  "query": {
    "multi_match": {
      "query": "wireless headphones",
      "fields": ["name^3", "description", "category", "brand^2"],
      "fuzziness": "AUTO",
      "operator": "or"
    }
  },
  "highlight": {
    "fields": {
      "name": {},
      "description": {}
    }
  },
  "size": 20
}
```

---

### 3. Product Detail View

```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant Gateway
    participant ProductSvc as Product Service
    participant ReviewSvc as Review Service
    participant RecommendSvc as Recommendation Service
    participant InventorySvc as Inventory Service
    participant Cache as Redis

    User->>Frontend: Click on product
    Frontend->>Gateway: GET /api/v1/products/101
    
    par Fetch product details
        Gateway->>ProductSvc: GET /api/v1/products/101
        ProductSvc->>Cache: Get product:101
        alt Cache hit
            Cache-->>ProductSvc: Product data
        else Cache miss
            ProductSvc->>ProductSvc: Query MongoDB
            ProductSvc->>Cache: Cache product (30min)
        end
        ProductSvc-->>Gateway: Product details
    and Fetch reviews
        Gateway->>ReviewSvc: GET /api/v1/reviews?product_id=101&limit=5
        ReviewSvc-->>Gateway: Recent reviews
    and Check inventory
        Gateway->>InventorySvc: GET /api/v1/inventory/101
        InventorySvc-->>Gateway: Stock status
    and Get recommendations
        Gateway->>RecommendSvc: GET /api/v1/recommendations/similar/101
        RecommendSvc-->>Gateway: Similar products
    end
    
    Gateway-->>Frontend: Aggregated response
    Frontend->>User: Display product page with all data
```

**Aggregated Response**:
```json
{
  "product": {
    "id": 101,
    "name": "Sony WH-1000XM5",
    "description": "...",
    "price": 399.99,
    "images": ["..."],
    "specifications": {...}
  },
  "inventory": {
    "in_stock": true,
    "quantity": 45,
    "warehouses": ["NY-01", "LA-02"]
  },
  "reviews": {
    "average_rating": 4.8,
    "total_count": 1250,
    "recent_reviews": [...]
  },
  "recommendations": {
    "similar_products": [102, 103, 104],
    "frequently_bought_together": [205, 310]
  }
}
```

---

## Shopping Cart Flow

### 1. Add to Cart

```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant Gateway
    participant CartSvc as Cart Service
    participant Redis as Redis (Hot)
    participant MySQL as MySQL (Persistent)
    participant InventorySvc as Inventory Service
    participant Kafka

    User->>Frontend: Click "Add to Cart"
    Frontend->>Gateway: POST /api/v1/cart/items {product_id: 101, quantity: 2}
    Gateway->>Gateway: Extract user_id from JWT
    Gateway->>CartSvc: Add item to cart
    
    CartSvc->>InventorySvc: Check stock availability
    InventorySvc-->>CartSvc: Stock available
    
    CartSvc->>Redis: HMSET cart:user_12345 product_101 2
    Redis-->>CartSvc: OK
    
    CartSvc->>MySQL: INSERT INTO cart_items (async write-through)
    
    CartSvc->>Kafka: Publish cart.item_added event
    CartSvc-->>Gateway: 201 Created
    Gateway-->>Frontend: Cart updated
    Frontend->>Frontend: Update cart badge count
    Frontend->>User: Show "Added to cart" notification
```

**Redis Cart Structure**:
```redis
HGETALL cart:user_12345
{
  "product_101": "2",
  "product_203": "1",
  "product_305": "3",
  "updated_at": "2026-01-09T10:30:00Z"
}
```

---

### 2. View Cart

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
    Gateway->>CartSvc: Get user cart
    
    CartSvc->>Redis: HGETALL cart:user_12345
    Redis-->>CartSvc: Cart items {product_id: quantity}
    
    CartSvc->>ProductSvc: GET /api/v1/products/batch (ids: [101, 203, 305])
    ProductSvc-->>CartSvc: Product details
    
    CartSvc->>CartSvc: Calculate totals
    CartSvc-->>Gateway: Cart with product details
    Gateway-->>Frontend: Cart data
    Frontend->>User: Display cart with items, prices, total
```

**Cart Response**:
```json
{
  "cart_id": "cart_12345",
  "user_id": 12345,
  "items": [
    {
      "product_id": 101,
      "name": "Sony WH-1000XM5",
      "price": 399.99,
      "quantity": 2,
      "subtotal": 799.98,
      "image": "..."
    }
  ],
  "summary": {
    "subtotal": 799.98,
    "tax": 79.99,
    "shipping": 0.00,
    "discount": 0.00,
    "total": 879.97
  }
}
```

---

### 3. Update Cart Item

```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant Gateway
    participant CartSvc as Cart Service
    participant Redis
    participant MySQL

    User->>Frontend: Change quantity to 3
    Frontend->>Gateway: PATCH /api/v1/cart/items/101 {quantity: 3}
    Gateway->>CartSvc: Update cart item
    
    CartSvc->>Redis: HSET cart:user_12345 product_101 3
    Redis-->>CartSvc: OK
    
    CartSvc->>MySQL: UPDATE cart_items SET quantity=3
    CartSvc-->>Gateway: 200 OK
    Gateway-->>Frontend: Updated cart
    Frontend->>User: Show new total
```

---

## Order Placement Flow (Saga Pattern)

### Complete Order Saga with Compensation

```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant Gateway
    participant OrderSvc as Order Service
    participant InventorySvc as Inventory Service
    participant PaymentSvc as Payment Service
    participant CartSvc as Cart Service
    participant NotifSvc as Notification Service
    participant Kafka

    User->>Frontend: Click "Place Order"
    Frontend->>Gateway: POST /api/v1/orders
    Gateway->>OrderSvc: Create order
    
    Note over OrderSvc: SAGA START
    OrderSvc->>OrderSvc: Create order record (status: PENDING)
    OrderSvc->>OrderSvc: Create saga_state (step: 1)
    
    Note over OrderSvc,InventorySvc: Step 1: Reserve Inventory
    OrderSvc->>Kafka: Publish order.created event
    Kafka->>InventorySvc: Consume order.created
    InventorySvc->>InventorySvc: Reserve stock (TTL: 15min)
    
    alt Inventory reserved
        InventorySvc->>Kafka: Publish inventory.reserved
        Kafka->>OrderSvc: Consume inventory.reserved
        OrderSvc->>OrderSvc: Update saga (step: 2)
        
        Note over OrderSvc,PaymentSvc: Step 2: Process Payment
        OrderSvc->>Kafka: Publish payment.requested
        Kafka->>PaymentSvc: Consume payment.requested
        PaymentSvc->>PaymentSvc: Call Stripe API
        
        alt Payment successful
            PaymentSvc->>Kafka: Publish payment.completed
            Kafka->>OrderSvc: Consume payment.completed
            OrderSvc->>OrderSvc: Update order status: CONFIRMED
            OrderSvc->>OrderSvc: Update saga: COMPLETED
            
            Note over OrderSvc,CartSvc: Step 3: Clear Cart
            OrderSvc->>Kafka: Publish order.confirmed
            Kafka->>CartSvc: Consume order.confirmed
            CartSvc->>CartSvc: Clear user cart
            
            Kafka->>InventorySvc: Consume order.confirmed
            InventorySvc->>InventorySvc: Commit inventory reservation
            
            Kafka->>NotifSvc: Consume order.confirmed
            NotifSvc->>NotifSvc: Send confirmation email
            
            OrderSvc-->>Gateway: 201 Created {order_id}
            Gateway-->>Frontend: Order placed
            Frontend->>User: Show success page
            
        else Payment failed
            PaymentSvc->>Kafka: Publish payment.failed
            Kafka->>OrderSvc: Consume payment.failed
            
            Note over OrderSvc: COMPENSATION START
            OrderSvc->>OrderSvc: Update saga: COMPENSATING
            OrderSvc->>Kafka: Publish inventory.release_requested
            Kafka->>InventorySvc: Consume inventory.release_requested
            InventorySvc->>InventorySvc: Release reservation
            InventorySvc->>Kafka: Publish inventory.released
            
            OrderSvc->>OrderSvc: Update order status: PAYMENT_FAILED
            OrderSvc->>OrderSvc: Update saga: FAILED
            OrderSvc-->>Gateway: 402 Payment Required
            Gateway-->>Frontend: Payment failed
            Frontend->>User: Show error message
        end
        
    else Inventory not available
        InventorySvc->>Kafka: Publish inventory.unavailable
        Kafka->>OrderSvc: Consume inventory.unavailable
        OrderSvc->>OrderSvc: Update order status: CANCELLED
        OrderSvc->>OrderSvc: Update saga: FAILED
        OrderSvc-->>Gateway: 409 Conflict
        Gateway-->>Frontend: Out of stock
        Frontend->>User: Show out of stock error
    end
```

**Saga State Table**:
```sql
CREATE TABLE saga_states (
  id BIGINT PRIMARY KEY,
  order_id BIGINT,
  saga_type VARCHAR(50),
  current_step INT,
  status ENUM('PENDING', 'IN_PROGRESS', 'COMPLETED', 'COMPENSATING', 'FAILED'),
  payload JSON,
  created_at TIMESTAMP,
  updated_at TIMESTAMP
);
```

---

## Payment Processing Flow

### 1. Create Payment Intent (Stripe)

```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant Gateway
    participant PaymentSvc as Payment Service
    participant Stripe as Stripe API
    participant Redis as Redis Cache
    participant MySQL

    User->>Frontend: Proceed to payment
    Frontend->>Gateway: POST /api/v1/payments/intent {order_id, amount}
    Gateway->>PaymentSvc: Create payment intent
    
    PaymentSvc->>Stripe: Create PaymentIntent
    Note over Stripe: amount: 87997 (cents)<br/>currency: usd
    Stripe-->>PaymentSvc: PaymentIntent {client_secret, id}
    
    PaymentSvc->>MySQL: INSERT INTO payments
    PaymentSvc->>Redis: Cache payment:intent:{intent_id}
    PaymentSvc-->>Gateway: 200 OK {client_secret, payment_id}
    
    Gateway-->>Frontend: Payment intent created
    Frontend->>Frontend: Initialize Stripe.js
    Frontend->>User: Show payment form
```

---

### 2. Confirm Payment

```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant Stripe as Stripe.js
    participant Gateway
    participant PaymentSvc as Payment Service
    participant StripeAPI as Stripe API
    participant Kafka
    participant OrderSvc as Order Service

    User->>Frontend: Enter card details
    Frontend->>Stripe: confirmCardPayment(client_secret, card_details)
    Stripe->>StripeAPI: Confirm payment
    
    alt Payment successful
        StripeAPI-->>Stripe: Payment succeeded
        Stripe-->>Frontend: {status: 'succeeded'}
        
        Frontend->>Gateway: POST /api/v1/payments/confirm {payment_intent_id}
        Gateway->>PaymentSvc: Confirm payment
        
        PaymentSvc->>StripeAPI: Retrieve PaymentIntent
        StripeAPI-->>PaymentSvc: PaymentIntent details
        
        PaymentSvc->>PaymentSvc: Update payment status: CAPTURED
        PaymentSvc->>Kafka: Publish payment.completed
        PaymentSvc-->>Gateway: 200 OK
        
        Kafka->>OrderSvc: Consume payment.completed
        OrderSvc->>OrderSvc: Update order: CONFIRMED
        
        Gateway-->>Frontend: Payment confirmed
        Frontend->>User: Show order confirmation
        
    else Payment requires action (3D Secure)
        StripeAPI-->>Stripe: requires_action
        Stripe->>User: Show 3D Secure modal
        User->>Stripe: Complete authentication
        Stripe->>StripeAPI: Confirm with authentication
        StripeAPI-->>Stripe: Payment succeeded
        Note over Frontend: Continue with success flow
        
    else Payment failed
        StripeAPI-->>Stripe: Payment failed
        Stripe-->>Frontend: {error: 'card_declined'}
        Frontend->>Gateway: POST /api/v1/payments/failed
        Gateway->>PaymentSvc: Record failure
        PaymentSvc->>Kafka: Publish payment.failed
        PaymentSvc-->>Gateway: 402 Payment Required
        Gateway-->>Frontend: Payment failed
        Frontend->>User: Show error message
    end
```

---

### 3. Refund Processing

```mermaid
sequenceDiagram
    actor Admin
    participant AdminPanel as Admin Panel
    participant Gateway
    participant PaymentSvc as Payment Service
    participant Stripe as Stripe API
    participant OrderSvc as Order Service
    participant Kafka
    participant NotifSvc as Notification Service

    Admin->>AdminPanel: Approve refund request
    AdminPanel->>Gateway: POST /api/v1/payments/{payment_id}/refund {amount, reason}
    Gateway->>PaymentSvc: Process refund
    
    PaymentSvc->>PaymentSvc: Validate refund eligibility
    PaymentSvc->>Stripe: Create refund
    Stripe->>Stripe: Process refund
    Stripe-->>PaymentSvc: Refund created {refund_id}
    
    PaymentSvc->>PaymentSvc: Update payment status: REFUNDED
    PaymentSvc->>PaymentSvc: INSERT INTO payment_transactions
    
    PaymentSvc->>Kafka: Publish payment.refunded
    Kafka->>OrderSvc: Consume payment.refunded
    OrderSvc->>OrderSvc: Update order status: REFUNDED
    
    Kafka->>NotifSvc: Consume payment.refunded
    NotifSvc->>NotifSvc: Send refund confirmation email
    
    PaymentSvc-->>Gateway: 200 OK {refund_id}
    Gateway-->>AdminPanel: Refund processed
    AdminPanel->>Admin: Show success message
```

---

## Order Fulfillment Flow

### 1. Order Processing & Shipment

```mermaid
sequenceDiagram
    participant OrderSvc as Order Service
    participant InventorySvc as Inventory Service
    participant ShippingSvc as Shipping Service (3rd Party)
    participant Kafka
    participant NotifSvc as Notification Service
    participant AnalyticsSvc as Analytics Service
    actor Customer

    Note over OrderSvc: Order status: CONFIRMED
    OrderSvc->>InventorySvc: GET /api/v1/inventory/allocate {order_id}
    InventorySvc->>InventorySvc: Determine optimal warehouse
    InventorySvc->>InventorySvc: Allocate stock from warehouse
    InventorySvc-->>OrderSvc: Allocation successful {warehouse_id}
    
    OrderSvc->>OrderSvc: Update order status: PROCESSING
    OrderSvc->>Kafka: Publish order.processing
    
    OrderSvc->>ShippingSvc: Create shipment
    ShippingSvc->>ShippingSvc: Generate label
    ShippingSvc-->>OrderSvc: Shipment created {tracking_number, carrier}
    
    OrderSvc->>OrderSvc: Update order status: SHIPPED
    OrderSvc->>Kafka: Publish order.shipped
    
    Kafka->>NotifSvc: Consume order.shipped
    NotifSvc->>Customer: Send shipping notification email
    NotifSvc->>Customer: Send SMS with tracking link
    
    Kafka->>AnalyticsSvc: Consume order.shipped
    AnalyticsSvc->>AnalyticsSvc: Record fulfillment metrics
    
    Note over ShippingSvc: Carrier delivers package
    ShippingSvc->>OrderSvc: Webhook: delivery_confirmed
    OrderSvc->>OrderSvc: Update order status: DELIVERED
    OrderSvc->>Kafka: Publish order.delivered
    
    Kafka->>NotifSvc: Consume order.delivered
    NotifSvc->>Customer: Send delivery confirmation
    NotifSvc->>Customer: Request review
    
    Kafka->>InventorySvc: Consume order.delivered
    InventorySvc->>InventorySvc: Update inventory metrics
```

---

### 2. Order Cancellation Flow

```mermaid
sequenceDiagram
    actor Customer
    participant Frontend
    participant Gateway
    participant OrderSvc as Order Service
    participant PaymentSvc as Payment Service
    participant InventorySvc as Inventory Service
    participant Kafka
    participant NotifSvc as Notification Service

    Customer->>Frontend: Request cancellation
    Frontend->>Gateway: POST /api/v1/orders/{order_id}/cancel {reason}
    Gateway->>OrderSvc: Cancel order
    
    OrderSvc->>OrderSvc: Validate cancellation (not shipped yet)
    
    alt Can cancel
        OrderSvc->>OrderSvc: Update status: CANCELLED
        OrderSvc->>Kafka: Publish order.cancelled
        
        Kafka->>InventorySvc: Consume order.cancelled
        InventorySvc->>InventorySvc: Release inventory allocation
        
        Kafka->>PaymentSvc: Consume order.cancelled
        PaymentSvc->>PaymentSvc: Initiate automatic refund
        
        Kafka->>NotifSvc: Consume order.cancelled
        NotifSvc->>Customer: Send cancellation confirmation
        
        OrderSvc-->>Gateway: 200 OK
        Gateway-->>Frontend: Cancellation successful
        Frontend->>Customer: Show confirmation
        
    else Already shipped
        OrderSvc-->>Gateway: 409 Conflict "Cannot cancel shipped order"
        Gateway-->>Frontend: Error message
        Frontend->>Customer: Show "Contact support for return"
    end
```

---

## Review & Rating Flow

### 1. Submit Product Review

```mermaid
sequenceDiagram
    actor Customer
    participant Frontend
    participant Gateway
    participant ReviewSvc as Review Service
    participant OrderSvc as Order Service
    participant ProductSvc as Product Service
    participant Kafka
    participant NotifSvc as Notification Service
    participant MongoDB

    Customer->>Frontend: Write review (rating, text, images)
    Frontend->>Gateway: POST /api/v1/reviews {product_id, rating, comment}
    Gateway->>ReviewSvc: Create review
    
    ReviewSvc->>OrderSvc: Verify purchase
    OrderSvc-->>ReviewSvc: Purchase verified
    
    ReviewSvc->>ReviewSvc: Run sentiment analysis
    ReviewSvc->>ReviewSvc: Check for spam/profanity
    
    alt Valid review
        ReviewSvc->>MongoDB: INSERT review {status: pending}
        ReviewSvc->>Kafka: Publish review.submitted
        ReviewSvc-->>Gateway: 201 Created
        Gateway-->>Frontend: Review submitted for moderation
        
        Kafka->>NotifSvc: Consume review.submitted
        NotifSvc->>NotifSvc: Notify vendor
        
        Note over ReviewSvc: Moderation (auto or manual)
        ReviewSvc->>ReviewSvc: Auto-approve if sentiment score > 0.7
        ReviewSvc->>MongoDB: UPDATE review {status: approved}
        ReviewSvc->>Kafka: Publish review.approved
        
        Kafka->>ProductSvc: Consume review.approved
        ProductSvc->>ProductSvc: Recalculate average rating
        ProductSvc->>ProductSvc: Update review count
        
        Kafka->>NotifSvc: Consume review.approved
        NotifSvc->>Customer: Send approval notification
        
    else Spam detected
        ReviewSvc->>MongoDB: INSERT review {status: rejected}
        ReviewSvc-->>Gateway: 400 Bad Request
        Gateway-->>Frontend: Review rejected
        Frontend->>Customer: Show error message
    end
```

---

### 2. Review Moderation Flow

```mermaid
sequenceDiagram
    participant Cron as Scheduled Job
    participant ReviewSvc as Review Service
    participant MongoDB
    participant AIService as AI Sentiment Service
    actor Moderator
    participant AdminPanel

    Cron->>ReviewSvc: Trigger moderation check (every 5 min)
    ReviewSvc->>MongoDB: Find reviews {status: pending}
    MongoDB-->>ReviewSvc: Pending reviews
    
    loop For each review
        ReviewSvc->>AIService: Analyze sentiment & content
        AIService-->>ReviewSvc: {sentiment_score, flags}
        
        alt Auto-approve criteria
            Note over ReviewSvc: Sentiment > 0.7<br/>No profanity<br/>Verified purchase
            ReviewSvc->>MongoDB: UPDATE status: approved
            ReviewSvc->>ReviewSvc: Trigger approval events
            
        else Requires manual review
            ReviewSvc->>MongoDB: UPDATE status: flagged
            ReviewSvc->>AdminPanel: Add to moderation queue
            
            Moderator->>AdminPanel: Review flagged content
            Moderator->>AdminPanel: Approve or Reject
            AdminPanel->>ReviewSvc: POST /api/v1/reviews/{id}/moderate
            ReviewSvc->>MongoDB: UPDATE status
        end
    end
```

---

## Recommendation Flow

### 1. Personalized Recommendations Generation

```mermaid
sequenceDiagram
    participant Cron as ML Job Scheduler
    participant RecommendSvc as Recommendation Service
    participant AnalyticsSvc as Analytics Service
    participant MongoDB
    participant Redis as Redis Cache

    Cron->>RecommendSvc: Trigger recommendation generation (daily)
    RecommendSvc->>AnalyticsSvc: GET /api/v1/analytics/user-interactions
    AnalyticsSvc-->>RecommendSvc: User behavior data
    
    RecommendSvc->>RecommendSvc: Run collaborative filtering
    Note over RecommendSvc: Matrix factorization<br/>User-User similarity<br/>Item-Item similarity
    
    RecommendSvc->>RecommendSvc: Calculate recommendations
    RecommendSvc->>MongoDB: Store user_recommendations
    RecommendSvc->>Redis: Cache top 20 recommendations per user
    
    Note over Redis: Cache structure:<br/>recommend:user:{user_id}<br/>TTL: 24 hours
```

---

### 2. Real-Time Recommendation Serving

```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant Gateway
    participant RecommendSvc as Recommendation Service
    participant Redis as Redis Cache
    participant MongoDB
    participant ProductSvc as Product Service

    User->>Frontend: View product page
    Frontend->>Gateway: GET /api/v1/recommendations/personalized
    Gateway->>RecommendSvc: Get recommendations
    
    RecommendSvc->>Redis: GET recommend:user:{user_id}
    
    alt Cache hit
        Redis-->>RecommendSvc: Cached product IDs
    else Cache miss
        RecommendSvc->>MongoDB: Query user_recommendations
        MongoDB-->>RecommendSvc: Recommended product IDs
        RecommendSvc->>Redis: Cache recommendations
    end
    
    RecommendSvc->>ProductSvc: GET /api/v1/products/batch {ids}
    ProductSvc-->>RecommendSvc: Product details
    
    RecommendSvc-->>Gateway: Recommendations with details
    Gateway-->>Frontend: Product recommendations
    Frontend->>User: Display "Recommended for You" section
```

---

### 3. Similar Products (Content-Based)

```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant Gateway
    participant RecommendSvc as Recommendation Service
    participant Redis
    participant MongoDB as MongoDB (products)
    participant ProductSvc as Product Service

    User->>Frontend: View product ID 101
    Frontend->>Gateway: GET /api/v1/recommendations/similar/101
    Gateway->>RecommendSvc: Get similar products
    
    RecommendSvc->>Redis: GET similar:product:101
    
    alt Cache hit
        Redis-->>RecommendSvc: Similar product IDs
    else Cache miss
        RecommendSvc->>ProductSvc: GET /api/v1/products/101
        ProductSvc-->>RecommendSvc: Product attributes
        
        RecommendSvc->>RecommendSvc: Calculate similarity
        Note over RecommendSvc: Compare:<br/>- Category<br/>- Brand<br/>- Price range<br/>- Tags<br/>- Features
        
        RecommendSvc->>MongoDB: Find similar products
        MongoDB-->>RecommendSvc: Similar product IDs
        RecommendSvc->>Redis: Cache results (TTL: 1 hour)
    end
    
    RecommendSvc->>ProductSvc: GET /api/v1/products/batch
    ProductSvc-->>RecommendSvc: Product details
    
    RecommendSvc-->>Gateway: Similar products
    Gateway-->>Frontend: Product list
    Frontend->>User: Display "Similar Products" carousel
```

---

## Notification Flow

### 1. Multi-Channel Notification Delivery

```mermaid
sequenceDiagram
    participant Kafka
    participant NotifSvc as Notification Service
    participant Redis as Redis Queue
    participant EmailWorker as Email Worker
    participant SMSWorker as SMS Worker
    participant PushWorker as Push Notification Worker
    participant DB as PostgreSQL
    actor User

    Kafka->>NotifSvc: Event received (order.shipped)
    NotifSvc->>DB: Get user notification preferences
    DB-->>NotifSvc: Preferences {email: true, sms: true, push: false}
    
    NotifSvc->>DB: Create notification record
    NotifSvc->>DB: INSERT INTO notifications
    
    par Email notification
        NotifSvc->>Redis: LPUSH email_queue {notification_id}
        Redis->>EmailWorker: Pop from queue
        EmailWorker->>EmailWorker: Render template
        EmailWorker->>EmailWorker: Send via SendGrid
        EmailWorker->>DB: UPDATE status: sent
        EmailWorker->>User: Email delivered
        
    and SMS notification
        NotifSvc->>Redis: LPUSH sms_queue {notification_id}
        Redis->>SMSWorker: Pop from queue
        SMSWorker->>SMSWorker: Send via Twilio
        SMSWorker->>DB: UPDATE status: sent
        SMSWorker->>User: SMS delivered
        
    and In-app notification
        NotifSvc->>DB: INSERT in-app notification
        NotifSvc->>Redis: PUBLISH user:{user_id}:notifications
        Redis->>User: WebSocket push
        Note over User: Real-time notification badge
    end
```

---

### 2. Notification Preferences Management

```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant Gateway
    participant NotifSvc as Notification Service
    participant DB as PostgreSQL

    User->>Frontend: Update notification settings
    Frontend->>Gateway: PATCH /api/v1/notifications/preferences
    Gateway->>NotifSvc: Update preferences
    
    NotifSvc->>DB: UPDATE notification_preferences
    Note over DB: {<br/>  email_enabled: true,<br/>  sms_enabled: false,<br/>  push_enabled: true,<br/>  quiet_hours: "22:00-08:00"<br/>}
    
    NotifSvc-->>Gateway: 200 OK
    Gateway-->>Frontend: Preferences updated
    Frontend->>User: Show success message
```

---

### 3. Batch Notification Processing

```mermaid
sequenceDiagram
    participant Cron as Scheduled Job
    participant NotifSvc as Notification Service
    participant DB as PostgreSQL
    participant Redis as Redis Queue
    participant EmailWorker as Email Worker
    actor Users

    Note over Cron: Daily promotional email (9 AM)
    Cron->>NotifSvc: Trigger batch notification
    NotifSvc->>DB: Get eligible users
    Note over DB: WHERE marketing_consent=true<br/>AND email_enabled=true<br/>AND NOT in quiet_hours
    
    DB-->>NotifSvc: User list (10,000 users)
    
    loop Process in batches of 100
        NotifSvc->>DB: Bulk INSERT notifications
        NotifSvc->>Redis: LPUSH email_queue (batch)
    end
    
    loop Workers process queue
        Redis->>EmailWorker: Pop batch
        EmailWorker->>EmailWorker: Send emails
        EmailWorker->>DB: Bulk UPDATE status
        EmailWorker->>Users: Emails delivered
    end
    
    NotifSvc->>NotifSvc: Track delivery metrics
    NotifSvc->>NotifSvc: Log campaign results
```

---

## Event-Driven Architecture Summary

### Kafka Topics Structure

```yaml
topics:
  # User events
  - user.created
  - user.updated
  - user.deleted
  
  # Product events
  - product.created
  - product.updated
  - product.deleted
  - product.viewed
  
  # Cart events
  - cart.item_added
  - cart.item_removed
  - cart.item_updated
  - cart.abandoned
  
  # Order events
  - order.created
  - order.confirmed
  - order.processing
  - order.shipped
  - order.delivered
  - order.cancelled
  - order.refunded
  
  # Payment events
  - payment.requested
  - payment.completed
  - payment.failed
  - payment.refunded
  
  # Inventory events
  - inventory.reserved
  - inventory.released
  - inventory.unavailable
  - inventory.low_stock
  
  # Review events
  - review.submitted
  - review.approved
  - review.rejected
  
  # Notification events
  - notification.email_sent
  - notification.sms_sent
  - notification.push_sent
```

---

### Event Schema Example

```json
{
  "event_id": "evt_abc123",
  "event_type": "order.confirmed",
  "event_version": "1.0",
  "timestamp": "2026-01-09T10:30:00Z",
  "source": "order-service",
  "data": {
    "order_id": "ORD-20260109-00123",
    "user_id": 12345,
    "total_amount": 879.97,
    "currency": "USD",
    "items": [
      {
        "product_id": 101,
        "quantity": 2,
        "price": 399.99
      }
    ],
    "shipping_address": {
      "recipient": "John Doe",
      "address": "123 Main St",
      "city": "New York",
      "state": "NY",
      "postal_code": "10001"
    }
  },
  "metadata": {
    "correlation_id": "req_xyz789",
    "causation_id": "evt_previous",
    "user_agent": "Mozilla/5.0...",
    "ip_address": "192.168.1.100"
  }
}
```

---

## System Flow Completion Summary

This document now covers all major flows in the e-commerce platform:

✅ **User Authentication** - Registration, login, OAuth2  
✅ **Product Browsing** - Listing, search, detail views  
✅ **Shopping Cart** - Add, view, update items  
✅ **Order Placement** - Complete saga pattern with compensation  
✅ **Payment Processing** - Stripe integration with 3D Secure  
✅ **Order Fulfillment** - Processing, shipping, delivery, cancellation  
✅ **Review & Rating** - Submission, moderation, approval  
✅ **Recommendations** - Personalized, similar products, content-based  
✅ **Notifications** - Multi-channel delivery, preferences, batch processing  

All flows use:
- Event-driven architecture with Kafka
- Saga pattern for distributed transactions
- Redis caching for performance
- Outbox pattern for reliable event publishing
- Proper error handling and compensation logic
