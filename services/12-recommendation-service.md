# Recommendation Service - Complete Documentation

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

**Service Name**: Recommendation Service  
**Technology**: Node.js 20+ with Express  
**Primary Database**: MongoDB 6.0+  
**Cache**: Redis  
**ML Engine**: TensorFlow.js (Node.js integration)  
**Purpose**: Personalized product recommendations, collaborative filtering, AI-powered suggestions  
**Port**: 9009  
**Repository**: `recommendation-service/`

### Key Features
- ✅ Personalized recommendations (hybrid algorithm)
- ✅ Product similarity (collaborative filtering)
- ✅ Frequently bought together
- ✅ Trending products (real-time)
- ✅ Cart completion suggestions
- ✅ Category-based recommendations
- ✅ User preference learning
- ✅ A/B testing framework
- ✅ Feedback loop integration
- ✅ ML-powered scoring (TensorFlow.js)

### Architecture Strategy

#### Three-Layer Approach

1. **Real-Time Layer (Redis)**:
   - Pre-computed recommendations (12h TTL)
   - Hot product similarity data
   - Trending products cache
   - User session data

2. **Operational Layer (MongoDB)**:
   - User preferences and history
   - Product similarity scores
   - Recommendation cache (24h)
   - A/B test configurations

3. **Batch Processing Layer (Python/Airflow)**:
   - Nightly model training
   - Similarity matrix computation
   - Trending score calculation
   - User affinity updates

---

## Database Design

### Why MongoDB?

- **Flexible Schema**: Complex recommendation data structures
- **Array Operations**: Efficient for handling product lists
- **Aggregation Pipeline**: Complex ML feature engineering
- **Horizontal Scaling**: Sharding by user_id
- **Fast Reads**: Optimized for read-heavy workloads
- **JSONB-like Storage**: Embedding scores and metadata
- **Geospatial Queries**: Location-based recommendations

### MongoDB Collections

#### 1. `user_preferences` Collection
**Purpose**: User browsing history, preferences, and affinities

```javascript
{
    _id: ObjectId("..."),
    user_id: 12345,  // Indexed
    
    // Browsing history
    viewed_products: [
        {
            product_id: 101,
            viewed_at: ISODate("2024-01-15T10:30:00Z"),
            view_count: 3,
            time_spent_seconds: 45
        }
        // Last 100 products
    ],
    
    // Search history
    search_queries: [
        {
            query: "wireless headphones",
            searched_at: ISODate("2024-01-15T09:00:00Z"),
            clicked_products: [101, 203, 305]
        }
        // Last 50 searches
    ],
    
    // Purchase history (from Order Service events)
    purchased_products: [
        {
            product_id: 450,
            purchased_at: ISODate("2024-01-10T14:20:00Z"),
            price: 89.99,
            rating: 5
        }
    ],
    
    // Wishlist & favorites
    wishlist_products: [567, 789, 901],
    favorited_categories: ["Electronics", "Books", "Home & Kitchen"],
    favorited_brands: ["Sony", "Apple", "Samsung"],
    
    // Cart interactions (from Cart Service events)
    cart_abandons: [
        {
            product_id: 234,
            abandoned_at: ISODate("2024-01-12T18:00:00Z"),
            price: 49.99
        }
    ],
    
    // Category affinity scores (0-1)
    category_scores: {
        "Electronics": 0.85,
        "Books": 0.72,
        "Clothing": 0.45,
        "Sports": 0.30
    },
    
    // Brand affinity scores
    brand_scores: {
        "Sony": 0.90,
        "Nike": 0.65,
        "Samsung": 0.78
    },
    
    // Price sensitivity
    avg_purchase_price: 75.50,
    price_range_preference: {
        min: 20.00,
        max: 150.00
    },
    
    // Engagement metrics
    total_page_views: 450,
    total_sessions: 45,
    avg_session_duration_minutes: 12.5,
    last_active_at: ISODate("2024-01-15T11:00:00Z"),
    
    // Demographics (from User Service)
    country: "US",
    city: "New York",
    age_range: "25-34",
    gender: "M",
    
    // Metadata
    created_at: ISODate("2023-06-01T10:00:00Z"),
    updated_at: ISODate("2024-01-15T11:00:00Z"),
    version: 5
}
```

**Indexes**:
```javascript
db.user_preferences.createIndex({ user_id: 1 }, { unique: true });
db.user_preferences.createIndex({ "viewed_products.product_id": 1 });
db.user_preferences.createIndex({ "purchased_products.product_id": 1 });
db.user_preferences.createIndex({ last_active_at: 1 });
db.user_preferences.createIndex({ country: 1, city: 1 });
```

---

#### 2. `product_similarity` Collection
**Purpose**: Product-to-product similarity scores (collaborative filtering)

```javascript
{
    _id: ObjectId("..."),
    product_id: 101,  // Source product
    
    // Similar products with scores
    similar_products: [
        {
            product_id: 203,
            similarity_score: 0.92,  // Cosine similarity
            common_buyers: 450,
            algorithm: "collaborative_filtering"
        },
        {
            product_id: 305,
            similarity_score: 0.88,
            common_buyers: 380,
            algorithm: "content_based"
        }
        // Top 50 similar products
    ],
    
    // Frequently bought together
    bought_together: [
        {
            product_id: 412,
            co_occurrence_count: 230,
            confidence: 0.75  // Association rule mining
        },
        {
            product_id: 513,
            co_occurrence_count: 180,
            confidence: 0.68
        }
        // Top 20 products
    ],
    
    // Also viewed products
    also_viewed: [
        {
            product_id: 678,
            co_view_count: 1200,
            sequence_score: 0.82  // Sequential pattern mining
        }
        // Top 30 products
    ],
    
    // Product features (for content-based filtering)
    features: {
        category: "Electronics",
        brand: "Sony",
        price_tier: "mid",  // low, mid, high
        attributes: ["wireless", "bluetooth", "noise-cancelling"],
        avg_rating: 4.5,
        review_count: 1250
    },
    
    // Model metadata
    model_version: "v2.3",
    last_trained_at: ISODate("2024-01-14T02:00:00Z"),
    training_data_size: 50000,
    
    // Timestamps
    created_at: ISODate("2023-08-15T10:00:00Z"),
    updated_at: ISODate("2024-01-14T02:00:00Z")
}
```

**Indexes**:
```javascript
db.product_similarity.createIndex({ product_id: 1 }, { unique: true });
db.product_similarity.createIndex({ "similar_products.product_id": 1 });
db.product_similarity.createIndex({ "features.category": 1 });
db.product_similarity.createIndex({ "features.brand": 1 });
```

---

#### 3. `recommendations` Collection
**Purpose**: Pre-computed recommendations for users (cache layer)

```javascript
{
    _id: ObjectId("..."),
    user_id: 12345,
    
    // Recommendation types
    personalized: {
        product_ids: [101, 203, 305, 412, 567],
        scores: [0.95, 0.92, 0.88, 0.85, 0.82],
        algorithm: "hybrid_cf_cbf",  // Collaborative + Content-Based
        generated_at: ISODate("2024-01-15T10:00:00Z"),
        ttl_expires_at: ISODate("2024-01-15T22:00:00Z")  // 12 hour TTL
    },
    
    trending_for_you: {
        product_ids: [789, 890, 901],
        scores: [0.91, 0.87, 0.83],
        algorithm: "trending_personalized",
        generated_at: ISODate("2024-01-15T09:00:00Z"),
        ttl_expires_at: ISODate("2024-01-15T21:00:00Z")
    },
    
    based_on_recent_views: {
        product_ids: [234, 345, 456],
        scores: [0.90, 0.86, 0.82],
        source_product_id: 101,  // Based on this product
        algorithm: "similar_products",
        generated_at: ISODate("2024-01-15T10:30:00Z"),
        ttl_expires_at: ISODate("2024-01-15T22:30:00Z")
    },
    
    new_arrivals_for_you: {
        product_ids: [1001, 1002, 1003],
        scores: [0.78, 0.75, 0.72],
        algorithm: "category_affinity",
        generated_at: ISODate("2024-01-15T08:00:00Z"),
        ttl_expires_at: ISODate("2024-01-15T20:00:00Z")
    },
    
    // Cart recommendations
    complete_your_cart: {
        product_ids: [567, 678],
        scores: [0.85, 0.80],
        algorithm: "cart_completion",
        cart_products: [101, 203],  // Current cart items
        generated_at: ISODate("2024-01-15T11:00:00Z"),
        ttl_expires_at: ISODate("2024-01-15T23:00:00Z")
    },
    
    // Email campaigns
    email_recommendations: {
        product_ids: [412, 513, 614],
        scores: [0.88, 0.84, 0.80],
        campaign_id: "weekly_digest_2024_01_15",
        generated_at: ISODate("2024-01-15T06:00:00Z")
    },
    
    // Metadata
    total_recommendation_count: 25,
    diversity_score: 0.72,  // Category diversity
    
    created_at: ISODate("2024-01-15T08:00:00Z"),
    updated_at: ISODate("2024-01-15T11:00:00Z")
}
```

**Indexes**:
```javascript
db.recommendations.createIndex({ user_id: 1 }, { unique: true });
db.recommendations.createIndex({ "personalized.ttl_expires_at": 1 }, { expireAfterSeconds: 0 });
db.recommendations.createIndex({ updated_at: 1 });
```

**TTL Index**: Automatically deletes expired recommendations
```javascript
db.recommendations.createIndex(
    { "personalized.ttl_expires_at": 1 }, 
    { expireAfterSeconds: 0 }
);
```

---

#### 4. `trending_products` Collection
**Purpose**: Global trending products (non-personalized)

```javascript
{
    _id: ObjectId("..."),
    time_window: "hourly",  // hourly, daily, weekly
    window_start: ISODate("2024-01-15T10:00:00Z"),
    window_end: ISODate("2024-01-15T11:00:00Z"),
    
    // Trending by category
    trending_by_category: {
        "Electronics": [
            {
                product_id: 101,
                trending_score: 95.5,  // Weighted score
                view_count: 1250,
                purchase_count: 45,
                velocity: 1.8  // Growth rate
            },
            {
                product_id: 203,
                trending_score: 89.2,
                view_count: 980,
                purchase_count: 32,
                velocity: 1.5
            }
            // Top 20 per category
        ],
        "Clothing": [
            // ...
        ]
    },
    
    // Overall trending
    trending_overall: [
        {
            product_id: 305,
            trending_score: 92.8,
            view_count: 2100,
            purchase_count: 78,
            cart_add_count: 120,
            velocity: 2.1
        }
        // Top 50 products
    ],
    
    // New trending (products launched <30 days)
    new_trending: [
        {
            product_id: 1001,
            trending_score: 85.0,
            launch_date: ISODate("2024-01-01T00:00:00Z"),
            days_since_launch: 14
        }
        // Top 20 new products
    ],
    
    // Metadata
    total_products_analyzed: 15000,
    algorithm: "time_decayed_popularity",
    computed_at: ISODate("2024-01-15T11:05:00Z")
}
```

**Indexes**:
```javascript
db.trending_products.createIndex({ time_window: 1, window_start: -1 });
db.trending_products.createIndex({ computed_at: -1 });
```

---

#### 5. `ab_test_variants` Collection
**Purpose**: A/B testing for recommendation algorithms

```javascript
{
    _id: ObjectId("..."),
    experiment_id: "rec_algo_test_2024_01",
    name: "Hybrid vs Pure Collaborative Filtering",
    status: "active",  // draft, active, completed
    
    // Variants
    variants: [
        {
            variant_id: "control",
            algorithm: "collaborative_filtering",
            traffic_percentage: 50,
            user_count: 25000
        },
        {
            variant_id: "treatment_a",
            algorithm: "hybrid_cf_cbf",
            traffic_percentage: 50,
            user_count: 25000
        }
    ],
    
    // Metrics
    metrics: {
        control: {
            click_through_rate: 0.08,
            conversion_rate: 0.023,
            avg_revenue_per_user: 45.50,
            engagement_rate: 0.12
        },
        treatment_a: {
            click_through_rate: 0.095,
            conversion_rate: 0.029,
            avg_revenue_per_user: 52.30,
            engagement_rate: 0.15
        }
    },
    
    // Statistical significance
    p_value: 0.012,
    confidence_level: 0.95,
    winner: "treatment_a",
    
    // Timeline
    start_date: ISODate("2024-01-01T00:00:00Z"),
    end_date: ISODate("2024-01-31T23:59:59Z"),
    created_at: ISODate("2023-12-28T10:00:00Z"),
    updated_at: ISODate("2024-01-15T11:00:00Z")
}
```

**Indexes**:
```javascript
db.ab_test_variants.createIndex({ experiment_id: 1 });
db.ab_test_variants.createIndex({ status: 1 });
db.ab_test_variants.createIndex({ start_date: 1, end_date: 1 });
```

---

#### 6. `recommendation_feedback` Collection
**Purpose**: Explicit and implicit feedback on recommendations

```javascript
{
    _id: ObjectId("..."),
    user_id: 12345,
    recommendation_id: ObjectId("..."),
    
    // Interaction details
    interaction_type: "click",  // view, click, add_to_cart, purchase, dismiss
    product_id: 101,
    position: 2,  // Position in recommendation list
    recommendation_type: "personalized",
    
    // Context
    session_id: "sess_abc123",
    page_url: "/products/101",
    device_type: "mobile",
    
    // Feedback
    implicit_feedback: {
        clicked: true,
        time_to_click_seconds: 3.5,
        added_to_cart: true,
        purchased: false,
        time_spent_on_product_seconds: 45
    },
    
    explicit_feedback: {
        liked: true,  // Thumbs up/down
        not_interested: false,
        rating: null
    },
    
    // Timestamps
    created_at: ISODate("2024-01-15T10:35:00Z")
}
```

**Indexes**:
```javascript
db.recommendation_feedback.createIndex({ user_id: 1, created_at: -1 });
db.recommendation_feedback.createIndex({ product_id: 1, interaction_type: 1 });
db.recommendation_feedback.createIndex({ recommendation_type: 1, created_at: -1 });
db.recommendation_feedback.createIndex({ created_at: 1 });  // For data pipelines
```

---

### Redis Cache Layer

```redis
# Pre-computed recommendations cache
rec:user:{user_id}:personalized
Value: JSON array of product IDs with scores
TTL: 12 hours

# Product similarity cache
rec:product:{product_id}:similar
Value: JSON array of similar product IDs
TTL: 24 hours

# Trending products cache
rec:trending:overall
rec:trending:category:{category_name}
TTL: 1 hour

# User affinity cache
rec:user:{user_id}:category_scores
TTL: 24 hours

# Real-time view tracking (before batch update to MongoDB)
rec:user:{user_id}:recent_views
Type: List (LPUSH, LTRIM 100)
TTL: 24 hours

# Recommendation click tracking (hot data)
rec:feedback:{product_id}:clicks:today
Type: Counter
TTL: 24 hours

# A/B test variant assignment
rec:ab_test:{user_id}:variant
TTL: Until experiment ends
```

---

## ER Diagram
```mermaid
erDiagram
    user_interactions ||--o{ collaborative_filters : generates
    product_similarities ||--o{ recommendation_cache : cached_in
    
    user_interactions {
        ObjectId _id PK
        long user_id
        long product_id
        enum interaction_type "view, cart, purchase, wishlist, rating"
        integer rating
        decimal engagement_score
        date interaction_date
        date created_at
    }
    
    collaborative_filters {
        ObjectId _id PK
        long user_id
        array similar_users
        object user_vectors
        date computed_at
        date expires_at
    }
    
    product_similarities {
        ObjectId _id PK
        long product_id
        array similar_products
        object similarity_scores
        enum algorithm "collaborative, content_based, hybrid"
        date computed_at
        date expires_at
    }
    
    recommendation_cache {
        ObjectId _id PK
        long user_id
        string recommendation_type
        array recommended_products
        object scores
        date generated_at
        date expires_at
    }
    ```

---

## API Endpoints

### Base Path: `/api/v1/recommendations`

#### 1. Get Personalized Recommendations

```http
GET /api/v1/recommendations/personalized?limit=10
Authorization: Bearer <token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "type": "personalized",
    "products": [
      {
        "id": 203,
        "name": "Bose QuietComfort 45",
        "price": 329.99,
        "image": "...",
        "rating": 4.7,
        "reason": "Based on your browsing history",
        "score": 0.95
      }
    ],
    "generated_at": "2026-01-09T10:30:00Z"
  }
}
```

---

#### 2. Get Similar Products

```http
GET /api/v1/recommendations/similar/{product_id}?limit=10
Authorization: Bearer <token> (optional)
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "type": "similar",
    "source_product_id": 101,
    "products": [
      {
        "id": 203,
        "name": "Bose QuietComfort 45",
        "price": 329.99,
        "image": "...",
        "rating": 4.7,
        "similarity_score": 0.92,
        "reason": "Customers who viewed this also viewed"
      }
    ]
  }
}
```

---

#### 3. Frequently Bought Together

```http
GET /api/v1/recommendations/bought-together/{product_id}?limit=5
Authorization: Bearer <token> (optional)
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "type": "bought_together",
    "source_product_id": 101,
    "bundle": [
      {
        "id": 205,
        "name": "Headphone Case",
        "price": 29.99,
        "image": "...",
        "co_purchase_count": 450
      },
      {
        "id": 310,
        "name": "Audio Cable",
        "price": 19.99,
        "image": "...",
        "co_purchase_count": 320
      }
    ],
    "bundle_price": 449.97,
    "bundle_discount": 20.00,
    "bundle_total": 429.97
  }
}
```

---

#### 4. Get Trending Products

```http
GET /api/v1/recommendations/trending?category=electronics&limit=20
Authorization: Bearer <token> (optional)
```

**Query Parameters**:
- `category` (string, optional)
- `limit` (int, default: 20)
- `timeframe` (string) - `hourly`, `daily`, `weekly`

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "type": "trending",
    "timeframe": "daily",
    "category": "electronics",
    "products": [
      {
        "id": 305,
        "name": "Apple AirPods Pro",
        "price": 249.99,
        "image": "...",
        "rating": 4.8,
        "trending_score": 95.5,
        "view_count": 12500,
        "purchase_count": 450,
        "velocity": 2.1
      }
    ]
  }
}
```

---

#### 5. New Arrivals for You

```http
GET /api/v1/recommendations/new-for-you?limit=10
Authorization: Bearer <token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "type": "new_for_you",
    "products": [
      {
        "id": 1001,
        "name": "New Product",
        "price": 199.99,
        "image": "...",
        "rating": 4.5,
        "launch_date": "2026-01-01T00:00:00Z",
        "relevance_score": 0.85,
        "reason": "Matches your interest in Electronics"
      }
    ]
  }
}
```

---

#### 6. Complete Your Cart

```http
GET /api/v1/recommendations/complete-cart?limit=5
Authorization: Bearer <token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "type": "complete_cart",
    "cart_items": [101, 203],
    "products": [
      {
        "id": 567,
        "name": "Charging Cable",
        "price": 19.99,
        "image": "...",
        "reason": "Often purchased with items in your cart",
        "score": 0.88
      }
    ]
  }
}
```

---

#### 7. Recently Viewed Products

```http
GET /api/v1/recommendations/recently-viewed?limit=10
Authorization: Bearer <token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "type": "recently_viewed",
    "products": [
      {
        "id": 101,
        "name": "Sony WH-1000XM5",
        "price": 399.99,
        "image": "...",
        "viewed_at": "2026-01-09T10:00:00Z"
      }
    ]
  }
}
```

---

#### 8. Track Recommendation Click

```http
POST /api/v1/recommendations/track
Authorization: Bearer <token>
Content-Type: application/json

{
  "recommendation_type": "personalized",
  "product_id": 203,
  "position": 1,
  "action": "click"
}
```

**Actions**: `view`, `click`, `add_to_cart`, `purchase`

**Response**: `204 No Content`

---

## System Flows

### 1. Get Personalized Recommendations Flow

```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant Gateway
    participant RecSvc as Recommendation Service
    participant Redis
    participant MongoDB
    participant ProductSvc as Product Service

    User->>Frontend: Browse homepage
    Frontend->>Gateway: GET /api/v1/recommendations/personalized
    Gateway->>RecSvc: Forward request
    
    RecSvc->>Redis: GET rec:user:12345:personalized
    
    alt Cache Hit
        Redis-->>RecSvc: Cached recommendations
    else Cache Miss
        RecSvc->>MongoDB: GET user_preferences (user_id: 12345)
        MongoDB-->>RecSvc: User data
        
        RecSvc->>RecSvc: Run hybrid algorithm (CF + CBF)
        RecSvc->>MongoDB: Query product_similarity
        MongoDB-->>RecSvc: Similar products
        
        RecSvc->>RecSvc: Score and rank products
        RecSvc->>Redis: SET rec:user:12345:personalized (TTL: 12h)
    end
    
    RecSvc->>ProductSvc: Batch GET products details
    ProductSvc-->>RecSvc: Product info
    
    RecSvc-->>Gateway: Recommendations
    Gateway-->>Frontend: Product list
    Frontend->>User: Display "Recommended for You"
```

---

### 2. Similar Products Recommendation Flow

```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant Gateway
    participant RecSvc as Recommendation Service
    participant Redis
    participant MongoDB
    participant ProductSvc as Product Service

    User->>Frontend: View product (ID: 101)
    Frontend->>Gateway: GET /api/v1/recommendations/similar/101
    Gateway->>RecSvc: Forward request
    
    RecSvc->>Redis: GET rec:product:101:similar
    
    alt Cache Hit
        Redis-->>RecSvc: Cached similar products
    else Cache Miss
        RecSvc->>MongoDB: GET product_similarity (product_id: 101)
        MongoDB-->>RecSvc: Similarity data
        
        RecSvc->>Redis: SET rec:product:101:similar (TTL: 24h)
    end
    
    RecSvc->>ProductSvc: Batch GET product details
    ProductSvc-->>RecSvc: Product info
    
    RecSvc-->>Gateway: Similar products
    Gateway-->>Frontend: Product list
    Frontend->>User: Display "Customers also viewed"
```

---

### 3. Track User Interaction Flow

```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant Gateway
    participant RecSvc as Recommendation Service
    participant Redis
    participant MongoDB
    participant Kafka

    User->>Frontend: Click recommended product
    Frontend->>Gateway: POST /api/v1/recommendations/track
    Gateway->>RecSvc: Track interaction
    
    RecSvc->>Redis: LPUSH rec:user:12345:recent_views {product_id}
    RecSvc->>Redis: INCR rec:feedback:101:clicks:today
    
    RecSvc->>MongoDB: INSERT recommendation_feedback
    MongoDB-->>RecSvc: Inserted
    
    RecSvc->>Kafka: Publish interaction event
    
    RecSvc-->>Gateway: 204 No Content
    Gateway-->>Frontend: Success
    
    Note over RecSvc: Feedback used in nightly model training
```

---

### 4. Nightly Model Training Flow (Batch)

```mermaid
sequenceDiagram
    participant Airflow
    participant RecSvc as Recommendation Service
    participant MongoDB
    participant Redis
    participant PythonML as ML Training Script

    loop Every Night at 2 AM
        Airflow->>PythonML: Trigger training job
        
        PythonML->>MongoDB: Export user purchase history
        MongoDB-->>PythonML: User-product matrix
        
        PythonML->>PythonML: Compute product similarity (collaborative filtering)
        PythonML->>PythonML: Compute user affinities
        
        PythonML->>MongoDB: Update product_similarity collection
        PythonML->>MongoDB: Update user_preferences (category_scores)
        
        PythonML->>Redis: FLUSHDB rec:* (clear old cache)
        
        PythonML->>Airflow: Training complete
    end
```

---

## Inter-Service Communication

### Services Called by Recommendation Service

1. **Product Service**
   - **Purpose**: Get product details for recommendations
   - **Endpoint**: `GET /api/v1/products/batch`
   - **Protocol**: REST (sync)

2. **Cart Service**
   - **Purpose**: Get current cart items for cart completion
   - **Endpoint**: `GET /api/v1/cart`
   - **Protocol**: REST (sync)

3. **Analytics Service**
   - **Purpose**: Get trending product data
   - **Endpoint**: `GET /api/v1/analytics/trending`
   - **Protocol**: REST (async)

### Services That Call Recommendation Service

1. **Frontend Service**
   - **Purpose**: Display recommendations on all pages
   - **Endpoints**: All recommendation endpoints
   - **Protocol**: REST (sync)

2. **Email Service**
   - **Purpose**: Personalized product emails
   - **Endpoint**: `GET /api/v1/recommendations/personalized`
   - **Protocol**: REST (async)

### Event Consumption

Recommendation Service consumes these events from Kafka:

- `product.viewed` → Update user_preferences
- `cart.item.added` → Update user preferences
- `order.completed` → Update purchased_products
- `review.submitted` → Update product features

**Example Event Handler**:
```javascript
kafka.on('product.viewed', async (event) => {
    const { user_id, product_id } = event.data;
    
    // Update Redis for real-time tracking
    await redis.lpush(`rec:user:${user_id}:recent_views`, product_id);
    await redis.ltrim(`rec:user:${user_id}:recent_views`, 0, 99);
    
    // Batch update to MongoDB (every 5 minutes)
    await updateQueue.add({ user_id, product_id, action: 'view' });
});
```

---

## Error Handling

### Error Response Format

```json
{
  "success": false,
  "error": {
    "code": "PRODUCT_NOT_FOUND",
    "message": "Product ID 999999 does not exist",
    "details": {
      "product_id": 999999
    }
  },
  "timestamp": "2026-01-10T10:30:00Z",
  "request_id": "req_abc123"
}
```

### Common Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `PRODUCT_NOT_FOUND` | 404 | Product does not exist |
| `USER_NOT_FOUND` | 404 | User preferences not found |
| `NO_RECOMMENDATIONS` | 200 | No recommendations available (returns empty) |
| `INVALID_LIMIT` | 400 | Limit must be 1-100 |
| `ALGORITHM_ERROR` | 500 | Recommendation algorithm failed |

---

## Performance Considerations

### Caching Strategy

1. **User Recommendations**: Redis (12 hours TTL)
2. **Product Similarity**: Redis (24 hours TTL)
3. **Trending Products**: Redis (1 hour TTL)
4. **User Preferences**: MongoDB (frequently updated)

### Optimization Techniques

1. **Pre-computation**
   - Generate recommendations during off-peak hours
   - Store in MongoDB with TTL
   - Serve from cache for instant response

2. **Lazy Loading**
   - Generate recommendations on first request
   - Cache for subsequent requests
   - Background refresh before expiry

3. **Batch Processing**
   - Batch product detail fetches
   - Batch MongoDB queries
   - Parallel async operations

4. **Smart Fallbacks**
   - If personalized fails → trending products
   - If similar products fail → category products
   - Always return something relevant

### Monitoring Metrics

- **Recommendation latency**: P95 < 100ms
- **Cache hit rate**: >80%
- **Algorithm accuracy**: CTR >8%, conversion >2%
- **Coverage**: >95% users have recommendations
- **Diversity score**: Target >0.7 (category diversity)

### Scaling Strategy

1. **Horizontal Scaling**: Deploy multiple Recommendation Service instances
2. **MongoDB Sharding**: Shard by user_id for horizontal scaling
3. **Redis Clustering**: Distribute cache across nodes
4. **ML Model Caching**: Cache TensorFlow.js models in memory

---

## Security Considerations

### Authentication & Authorization

- Public endpoints (trending) don't require auth
- Personalized endpoints require valid JWT
- Users can only access their own recommendations

### Data Protection

- User preferences anonymized for ML training
- PII removed from feedback data
- Encrypted connections (TLS)

### Rate Limiting

- Personalized recommendations: 100 requests/min per user
- Tracking endpoint: 1000 events/min per user
- Public endpoints: 1000 requests/min

---

## Testing Strategy

### Unit Tests
- Recommendation algorithm logic
- Score calculation formulas
- Fallback mechanisms

### Integration Tests
- MongoDB query operations
- Redis caching
- Product Service integration

### Load Tests
- 10,000 concurrent recommendation requests
- 1M users with cached recommendations
- Algorithm performance under load

---

## Deployment

### Environment Variables

```bash
# MongoDB
MONGODB_URI=mongodb://mongodb:27017/recommendation_db
MONGODB_USER=rec_user
MONGODB_PASSWORD=secret

# Redis
REDIS_HOST=redis-cluster:6379
REDIS_PASSWORD=secret
REDIS_DB=3

# Service URLs
PRODUCT_SERVICE_URL=http://product-service:8000
CART_SERVICE_URL=http://cart-service:9001
ANALYTICS_SERVICE_URL=http://analytics-service:9010

# Kafka
KAFKA_BROKERS=kafka-1:9092,kafka-2:9092
KAFKA_TOPIC_PREFIX=ecommerce

# ML Configuration
ML_MODEL_PATH=/models/recommendation_model
TENSORFLOW_THREADS=4

# Config
PORT=9009
LOG_LEVEL=info
RECOMMENDATION_LIMIT=50
CACHE_TTL_HOURS=12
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
    "mongodb": "ok",
    "redis": "ok",
    "product_service": "ok"
  },
  "metrics": {
    "cache_hit_rate": 85.5,
    "avg_recommendation_count": 12.3
  },
  "uptime": 86400
}
```

---

## Future Enhancements

1. **Deep Learning Models**: Neural collaborative filtering
2. **Real-time Personalization**: Sub-second adaptation
3. **Context-Aware Recommendations**: Time, location, weather
4. **Social Recommendations**: Friend-based suggestions
5. **Multi-Armed Bandit**: Exploration vs exploitation
6. **Cross-sell Optimization**: Bundle recommendations
7. **Seasonal Trends**: Holiday-specific recommendations
8. **Visual Similarity**: Image-based recommendations (CNN)
