# Review Service - Complete Documentation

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

**Service Name**: Review Service  
**Technology**: Laravel (PHP 8.2+)  
**Primary Database**: MongoDB 6.0+  
**Cache**: Redis  
**Purpose**: Product reviews, ratings, moderation, sentiment analysis  
**Port**: 8002  
**Repository**: `review-service/`

### Key Features
- ✅ Verified purchase reviews
- ✅ Star ratings with detailed breakdowns
- ✅ Media attachments (images & videos)
- ✅ Review moderation workflow
- ✅ AI-powered sentiment analysis
- ✅ Helpfulness voting system
- ✅ Nested comments/replies
- ✅ Review flagging & reporting
- ✅ Seller/brand responses
- ✅ Real-time rating aggregation

### Architecture Strategy

#### MongoDB + Redis Hybrid Approach

1. **MongoDB (Primary Storage)**:
   - Reviews with embedded comments
   - Flexible schema for media attachments
   - Full-text search capabilities
   - Aggregation for rating summaries
   - Moderation queue tracking

2. **Redis (Cache + Real-time)**:
   - Product rating summaries (1 hour TTL)
   - User's review cache (30 min TTL)
   - Moderation queue count
   - Real-time voting updates

---

## Database Design

### Why MongoDB?
- **Flexible Schema**: Reviews have varying attributes (text, images, videos)
- **Embedded Documents**: Comments/replies nested within reviews
- **Text Search**: Full-text search on review content
- **Scalability**: Horizontal scaling for growing review volume
- **Aggregation**: Complex rating calculations and analytics
- **Document Size**: Large review text and media support (16MB limit)

### MongoDB Collections

#### 1. `reviews` Collection
**Purpose**: Main product reviews and ratings

```javascript
{
  _id: ObjectId("507f1f77bcf86cd799439011"),
  
  // Product and user references
  product_id: ObjectId("507f1f77bcf86cd799439012"),
  user_id: "12345",
  order_id: "ORDER-123456",          // Verified purchase
  order_item_id: "54321",
  
  // Review content
  title: "Excellent laptop for developers",
  review_text: "This Dell XPS 15 is fantastic for coding. The 4K display is crisp, keyboard is comfortable...",
  
  // Rating (1-5 stars)
  rating: 5,
  
  // Detailed ratings (optional)
  detailed_ratings: {
    quality: 5,
    value_for_money: 4,
    performance: 5,
    design: 5,
    durability: 4
  },
  
  // Media attachments
  media: [
    {
      type: "image",
      url: "https://cdn.example.com/reviews/img1.jpg",
      thumbnail_url: "https://cdn.example.com/reviews/thumb1.jpg",
      caption: "Unboxing photo",
      position: 0
    },
    {
      type: "video",
      url: "https://cdn.example.com/reviews/vid1.mp4",
      thumbnail_url: "https://cdn.example.com/reviews/vid1-thumb.jpg",
      duration_seconds: 45,
      position: 1
    }
  ],
  
  // Verified purchase badge
  verified_purchase: true,
  purchase_date: ISODate("2024-01-10T00:00:00Z"),
  
  // User information (denormalized for performance)
  user_info: {
    name: "John D.",                  // Masked for privacy
    verified_buyer: true,
    total_reviews: 23,
    helpful_votes_received: 156
  },
  
  // Helpfulness voting
  helpfulness: {
    helpful_count: 45,
    not_helpful_count: 2,
    total_votes: 47,
    helpfulness_score: 0.957          // helpful / total
  },
  
  // Engagement metrics
  engagement: {
    view_count: 1234,
    comment_count: 8,
    share_count: 3
  },
  
  // Moderation
  moderation: {
    status: "approved",               // pending, approved, rejected, flagged
    reviewed_by: "moderator_456",
    reviewed_at: ISODate("2024-01-15T10:00:00Z"),
    rejection_reason: null,
    flags: {
      spam: 0,
      inappropriate: 0,
      fake: 0
    }
  },
  
  // Sentiment analysis (AI-powered)
  sentiment: {
    score: 0.85,                      // -1 to 1 (negative to positive)
    label: "positive",                // positive, neutral, negative
    confidence: 0.92,
    keywords: ["excellent", "fantastic", "comfortable"],
    aspects: {
      "performance": 0.95,
      "design": 0.88,
      "value": 0.75
    }
  },
  
  // Seller/brand response
  seller_response: {
    responded: true,
    response_text: "Thank you for your positive feedback! We're glad you love the XPS 15.",
    responded_by: "dell_official",
    responded_at: ISODate("2024-01-16T14:00:00Z")
  },
  
  // Comments/replies (embedded for performance)
  comments: [
    {
      _id: ObjectId("507f1f77bcf86cd799439020"),
      user_id: "67890",
      user_name: "Jane S.",
      comment_text: "Great review! How's the battery life?",
      created_at: ISODate("2024-01-16T10:00:00Z"),
      parent_comment_id: null,        // For nested replies
      is_author_reply: false
    },
    {
      _id: ObjectId("507f1f77bcf86cd799439021"),
      user_id: "12345",
      user_name: "John D.",
      comment_text: "Battery lasts about 8-9 hours with moderate use.",
      created_at: ISODate("2024-01-16T11:00:00Z"),
      parent_comment_id: ObjectId("507f1f77bcf86cd799439020"),
      is_author_reply: true           // Author responding
    }
  ],
  
  // Badges & incentives
  badges: ["verified_purchase", "early_reviewer", "top_contributor"],
  
  // Visibility & featured
  is_featured: false,
  is_highlighted: true,               // Highlighted by admin
  is_hidden: false,                   // Hidden by user
  
  // Timestamps
  created_at: ISODate("2024-01-15T14:30:00Z"),
  updated_at: ISODate("2024-01-16T14:00:00Z"),
  published_at: ISODate("2024-01-15T15:00:00Z"),
  deleted_at: null
}
```

**Indexes**:
```javascript
// Product reviews lookup
db.reviews.createIndex({ product_id: 1, created_at: -1 });
db.reviews.createIndex({ product_id: 1, rating: -1 });
db.reviews.createIndex({ product_id: 1, "helpfulness.helpful_count": -1 });

// User reviews
db.reviews.createIndex({ user_id: 1, created_at: -1 });

// Order verification
db.reviews.createIndex({ order_id: 1 }, { unique: true });

// Moderation queue
db.reviews.createIndex({ "moderation.status": 1, created_at: -1 });

// Featured reviews
db.reviews.createIndex({ is_featured: 1, product_id: 1 });

// Text search index
db.reviews.createIndex(
  { 
    title: "text", 
    review_text: "text",
    "sentiment.keywords": "text"
  },
  { 
    name: "idx_text_search",
    weights: { 
      title: 10, 
      review_text: 5,
      "sentiment.keywords": 3
    }
  }
);

// Verified purchase filter
db.reviews.createIndex({ verified_purchase: 1, product_id: 1 });

// Rating distribution
db.reviews.createIndex({ product_id: 1, rating: 1 });

// Sentiment analysis
db.reviews.createIndex({ "sentiment.label": 1, product_id: 1 });

// Soft delete
db.reviews.createIndex({ deleted_at: 1 });
```

---

#### 2. `review_votes` Collection
**Purpose**: Track individual user votes on review helpfulness

```javascript
{
  _id: ObjectId("507f1f77bcf86cd799439030"),
  
  // References
  review_id: ObjectId("507f1f77bcf86cd799439011"),
  user_id: "67890",
  
  // Vote type
  vote: "helpful",                    // helpful, not_helpful
  
  // Timestamp
  created_at: ISODate("2024-01-16T12:00:00Z")
}
```

**Indexes**:
```javascript
db.review_votes.createIndex({ review_id: 1 });
db.review_votes.createIndex({ user_id: 1 });

// Unique constraint: one vote per user per review
db.review_votes.createIndex({ review_id: 1, user_id: 1 }, { unique: true });
```

---

#### 3. `review_flags` Collection
**Purpose**: User-reported issues with reviews

```javascript
{
  _id: ObjectId("507f1f77bcf86cd799439040"),
  
  // References
  review_id: ObjectId("507f1f77bcf86cd799439011"),
  flagged_by: "user_999",
  
  // Flag details
  flag_type: "spam",                  // spam, inappropriate, fake, offensive
  reason: "This review appears to be promotional spam",
  
  // Status
  status: "pending",                  // pending, resolved, dismissed
  resolved_by: null,
  resolved_at: null,
  resolution_notes: null,
  
  // Timestamp
  created_at: ISODate("2024-01-17T10:00:00Z")
}
```

**Indexes**:
```javascript
db.review_flags.createIndex({ review_id: 1 });
db.review_flags.createIndex({ flagged_by: 1 });
db.review_flags.createIndex({ status: 1, created_at: -1 });
db.review_flags.createIndex({ flag_type: 1 });
```

---

#### 4. `product_ratings_summary` Collection
**Purpose**: Aggregated rating statistics per product (cached)

```javascript
{
  _id: ObjectId("507f1f77bcf86cd799439050"),
  product_id: ObjectId("507f1f77bcf86cd799439012"),
  
  // Overall statistics
  total_reviews: 1523,
  verified_reviews: 1245,
  
  // Average ratings
  average_rating: 4.7,
  average_rating_verified: 4.8,
  
  // Rating distribution
  rating_distribution: {
    "5": 1200,
    "4": 250,
    "3": 50,
    "2": 15,
    "1": 8
  },
  
  // Detailed ratings averages
  detailed_ratings_avg: {
    quality: 4.8,
    value_for_money: 4.3,
    performance: 4.9,
    design: 4.7,
    durability: 4.5
  },
  
  // Sentiment breakdown
  sentiment_distribution: {
    positive: 1350,
    neutral: 150,
    negative: 23
  },
  
  // Most helpful reviews (top 5)
  most_helpful_review_ids: [
    ObjectId("507f1f77bcf86cd799439011"),
    ObjectId("507f1f77bcf86cd799439012")
  ],
  
  // Most recent reviews (top 10)
  recent_review_ids: [
    ObjectId("507f1f77bcf86cd799439013"),
    ObjectId("507f1f77bcf86cd799439014")
  ],
  
  // Timestamps
  last_review_at: ISODate("2024-01-17T14:30:00Z"),
  last_calculated_at: ISODate("2024-01-17T15:00:00Z"),
  created_at: ISODate("2024-01-01T00:00:00Z"),
  updated_at: ISODate("2024-01-17T15:00:00Z")
}
```

**Indexes**:
```javascript
db.product_ratings_summary.createIndex({ product_id: 1 }, { unique: true });
db.product_ratings_summary.createIndex({ average_rating: -1 });
db.product_ratings_summary.createIndex({ total_reviews: -1 });
db.product_ratings_summary.createIndex({ last_review_at: -1 });
```

---

#### 5. `moderation_queue` Collection
**Purpose**: Pending reviews awaiting moderation

```javascript
{
  _id: ObjectId("507f1f77bcf86cd799439060"),
  
  review_id: ObjectId("507f1f77bcf86cd799439011"),
  product_id: ObjectId("507f1f77bcf86cd799439012"),
  user_id: "12345",
  
  // Priority
  priority: "normal",                 // high, normal, low
  
  // Auto-moderation results
  auto_moderation: {
    spam_score: 0.05,
    profanity_detected: false,
    contains_personal_info: false,
    language_detected: "en",
    recommended_action: "approve"
  },
  
  // Manual review
  assigned_to: "moderator_456",
  assigned_at: ISODate("2024-01-15T14:35:00Z"),
  
  // Status
  status: "pending",                  // pending, in_review, completed
  
  // Timestamps
  queued_at: ISODate("2024-01-15T14:30:00Z"),
  completed_at: null
}
```

**Indexes**:
```javascript
db.moderation_queue.createIndex({ status: 1, priority: -1, queued_at: 1 });
db.moderation_queue.createIndex({ review_id: 1 }, { unique: true });
db.moderation_queue.createIndex({ assigned_to: 1, status: 1 });
```

---

#### 6. `outbox_events` Collection
**Purpose**: Transactional outbox pattern for event publishing

```javascript
{
  _id: ObjectId("507f1f77bcf86cd799439070"),
  
  aggregate_type: "review",
  aggregate_id: ObjectId("507f1f77bcf86cd799439011"),
  event_type: "review.created",
  
  payload: {
    review_id: "507f1f77bcf86cd799439011",
    product_id: "507f1f77bcf86cd799439012",
    user_id: "12345",
    rating: 5,
    verified_purchase: true
  },
  
  status: "pending",
  published_at: null,
  retry_count: 0,
  error_message: null,
  
  idempotency_key: "review-created-507f1f77bcf86cd799439011",
  
  created_at: ISODate("2024-01-15T14:30:00Z")
}
```

**Indexes**:
```javascript
db.outbox_events.createIndex({ status: 1, created_at: 1 });
db.outbox_events.createIndex({ aggregate_type: 1, aggregate_id: 1 });
db.outbox_events.createIndex({ event_type: 1 });
db.outbox_events.createIndex({ idempotency_key: 1 }, { unique: true });

// TTL index for cleanup
db.outbox_events.createIndex({ created_at: 1 }, { expireAfterSeconds: 2592000 });
```

---

### Redis Cache Schema

#### Cache Keys

```redis
# Product ratings summary cache
product:{product_id}:ratings
TTL: 1 hour
Value: JSON (rating stats)

# User's review for product
user:{user_id}:product:{product_id}:review
TTL: 30 minutes
Value: Review ID

# Review content cache
review:{review_id}
TTL: 1 hour
Value: JSON (full review)

# Moderation queue count
moderation:queue:count
TTL: 5 minutes
Value: Integer

# User vote tracking
user:{user_id}:voted_reviews
TTL: 24 hours
Value: Set of review IDs
```

**Examples**:
```redis
# Cache product rating summary
SET product:507f1f77bcf86cd799439012:ratings '{"average_rating":4.7,"total_reviews":1523}' EX 3600

# Track user votes
SADD user:12345:voted_reviews 507f1f77bcf86cd799439011
EXPIRE user:12345:voted_reviews 86400

# Cache moderation queue count
SET moderation:queue:count 25 EX 300
```

---

## Er diagram
```mermaid
erDiagram
    reviews ||--o{ review_images : has
    reviews ||--o{ review_votes : receives
    reviews ||--o{ review_comments : has
    
    reviews {
        ObjectId _id PK
        long product_id
        long user_id
        string order_id
        integer rating
        string title
        text comment
        object verified_purchase
        object sentiment_analysis
        enum status "pending, approved, rejected, flagged"
        string moderation_reason
        long moderated_by
        date moderated_at
        integer helpful_count
        integer not_helpful_count
        date created_at
        date updated_at
    }
    
    review_images {
        ObjectId _id PK
        ObjectId review_id FK
        string url
        string thumbnail_url
        integer sort_order
        date uploaded_at
    }
    
    review_votes {
        ObjectId _id PK
        ObjectId review_id FK
        long user_id
        enum vote_type "helpful, not_helpful"
        date created_at
    }
    
    review_comments {
        ObjectId _id PK
        ObjectId review_id FK
        long user_id
        text comment
        enum comment_type "customer, vendor, support"
        date created_at
        date updated_at
    }
```


## API Endpoints

### Base Path: `/api/v1/reviews`

#### 1. Get Product Reviews

```http
GET /api/v1/reviews?product_id=101&page=1&limit=10&sort=helpful
Authorization: Bearer <token> (optional)
```

**Query Parameters**:
- `product_id` (int, required) - Product ID
- `page` (int, default: 1)
- `limit` (int, default: 10)
- `sort` (string) - `newest`, `oldest`, `helpful`, `rating_high`, `rating_low`
- `rating` (int) - Filter by rating (1-5)
- `verified_purchase` (bool) - Only verified purchases

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "product_id": 101,
    "summary": {
      "average_rating": 4.8,
      "total_reviews": 1250,
      "rating_distribution": {
        "5": 980,
        "4": 180,
        "3": 45,
        "2": 25,
        "1": 20
      },
      "verified_purchases": 1100,
      "with_images": 350,
      "with_videos": 45
    },
    "reviews": [
      {
        "id": 5001,
        "user": {
          "id": 12345,
          "name": "John D.",
          "avatar": "https://cdn.example.com/avatars/12345.jpg",
          "verified_buyer": true
        },
        "rating": 5,
        "title": "Excellent noise cancellation!",
        "content": "These headphones are amazing. The noise cancellation is industry-leading...",
        "verified_purchase": true,
        "purchase_date": "2025-12-10T00:00:00Z",
        "images": [
          {
            "url": "https://cdn.example.com/reviews/5001/img1.jpg",
            "thumbnail": "https://cdn.example.com/reviews/5001/thumb1.jpg"
          }
        ],
        "videos": [],
        "helpful_count": 145,
        "not_helpful_count": 5,
        "is_helpful_by_user": false,
        "sentiment": "positive",
        "sentiment_score": 0.92,
        "status": "approved",
        "comments": [
          {
            "id": 1,
            "user_name": "Jane S.",
            "content": "Thanks for the detailed review!",
            "created_at": "2025-12-15T10:00:00Z"
          }
        ],
        "created_at": "2025-12-12T10:00:00Z",
        "updated_at": "2025-12-12T10:00:00Z"
      }
    ]
  },
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 1250,
    "pages": 125
  }
}
```

---

#### 2. Get Single Review

```http
GET /api/v1/reviews/{review_id}
Authorization: Bearer <token> (optional)
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "id": 5001,
    "product_id": 101,
    "product_name": "Sony WH-1000XM5",
    "user": {
      "id": 12345,
      "name": "John D.",
      "avatar": "https://cdn.example.com/avatars/12345.jpg",
      "verified_buyer": true,
      "total_reviews": 45
    },
    "rating": 5,
    "title": "Excellent noise cancellation!",
    "content": "These headphones are amazing...",
    "verified_purchase": true,
    "purchase_date": "2025-12-10T00:00:00Z",
    "images": [
      {
        "url": "https://cdn.example.com/reviews/5001/img1.jpg",
        "thumbnail": "https://cdn.example.com/reviews/5001/thumb1.jpg"
      }
    ],
    "videos": [],
    "helpful_count": 145,
    "not_helpful_count": 5,
    "sentiment": "positive",
    "comments": [
      {
        "id": 1,
        "user_name": "Jane S.",
        "content": "Thanks for the detailed review!",
        "created_at": "2025-12-15T10:00:00Z"
      }
    ],
    "created_at": "2025-12-12T10:00:00Z"
  }
}
```

---

#### 3. Create Review

```http
POST /api/v1/reviews
Authorization: Bearer <token>
Content-Type: multipart/form-data

{
  "product_id": 101,
  "order_id": 50001,
  "rating": 5,
  "title": "Excellent noise cancellation!",
  "content": "These headphones are amazing...",
  "images": [file1.jpg, file2.jpg],
  "videos": [video1.mp4]
}
```

**Response**: `201 Created`
```json
{
  "success": true,
  "data": {
    "review_id": 5001,
    "product_id": 101,
    "rating": 5,
    "status": "pending_moderation"
  },
  "message": "Review submitted successfully. It will be published after moderation."
}
```

**Error Cases**:
- `400` - Invalid rating (must be 1-5)
- `409` - Review already exists for this product/order
- `422` - Product not purchased

---

#### 4. Update Review

```http
PATCH /api/v1/reviews/{review_id}
Authorization: Bearer <token>
Content-Type: application/json

{
  "title": "Updated title",
  "content": "Updated content...",
  "rating": 4
}
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "review_id": 5001,
    "status": "pending_moderation"
  },
  "message": "Review updated. Changes will be published after moderation."
}
```

---

#### 5. Delete Review

```http
DELETE /api/v1/reviews/{review_id}
Authorization: Bearer <token>
```

**Response**: `204 No Content`

---

#### 6. Mark Review Helpful

```http
POST /api/v1/reviews/{review_id}/helpful
Authorization: Bearer <token>
Content-Type: application/json

{
  "helpful": true
}
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "review_id": 5001,
    "helpful_count": 146,
    "not_helpful_count": 5
  }
}
```

---

#### 7. Add Comment to Review

```http
POST /api/v1/reviews/{review_id}/comments
Authorization: Bearer <token>
Content-Type: application/json

{
  "content": "Thanks for the detailed review!"
}
```

**Response**: `201 Created`
```json
{
  "success": true,
  "data": {
    "comment_id": 1,
    "review_id": 5001,
    "content": "Thanks for the detailed review!",
    "created_at": "2026-01-09T10:30:00Z"
  }
}
```

---

#### 8. Flag Review

```http
POST /api/v1/reviews/{review_id}/flag
Authorization: Bearer <token>
Content-Type: application/json

{
  "reason": "spam",
  "details": "This is clearly spam content"
}
```

**Reasons**: `spam`, `inappropriate`, `offensive`, `fake`, `other`

**Response**: `200 OK`
```json
{
  "success": true,
  "message": "Review flagged for moderation"
}
```

---

#### 9. Get User's Reviews

```http
GET /api/v1/reviews/me?page=1&limit=10
Authorization: Bearer <token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": [
    {
      "id": 5001,
      "product_id": 101,
      "product_name": "Sony WH-1000XM5",
      "product_image": "https://cdn.example.com/products/101.jpg",
      "rating": 5,
      "title": "Excellent noise cancellation!",
      "status": "approved",
      "helpful_count": 145,
      "created_at": "2025-12-12T10:00:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 45,
    "pages": 5
  }
}
```

---

#### 10. Get Pending Reviews (Admin)

```http
GET /api/v1/reviews/pending?page=1&limit=20
Authorization: Bearer <admin_token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": [
    {
      "id": 5002,
      "product_id": 102,
      "user_name": "Jane S.",
      "rating": 4,
      "title": "Good product",
      "content": "Works as described...",
      "sentiment": "positive",
      "auto_moderation_flags": [],
      "created_at": "2026-01-09T09:00:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 15,
    "pages": 1
  }
}
```

---

#### 11. Moderate Review (Admin)

```http
PATCH /api/v1/reviews/{review_id}/moderate
Authorization: Bearer <admin_token>
Content-Type: application/json

{
  "action": "approve",
  "reason": "Review meets quality standards"
}
```

**Actions**: `approve`, `reject`, `flag_for_review`

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "review_id": 5002,
    "status": "approved"
  }
}
```

---

## System Flows

### 1. Submit Review Flow

```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant Gateway
    participant ReviewSvc as Review Service
    participant MongoDB
    participant Redis
    participant OrderSvc as Order Service
    participant SentimentAPI as Sentiment Analysis
    participant Kafka

    User->>Frontend: Submit review with rating & text
    Frontend->>Gateway: POST /api/v1/reviews
    Gateway->>ReviewSvc: Forward request
    
    ReviewSvc->>OrderSvc: Verify user purchased product
    OrderSvc-->>ReviewSvc: Purchase verified
    
    ReviewSvc->>MongoDB: Check if review exists for order
    MongoDB-->>ReviewSvc: No existing review
    
    ReviewSvc->>SentimentAPI: Analyze review text
    SentimentAPI-->>ReviewSvc: Sentiment score & keywords
    
    ReviewSvc->>ReviewSvc: Auto-moderation checks (spam, profanity)
    
    ReviewSvc->>MongoDB: Insert review document (status: pending)
    ReviewSvc->>MongoDB: Insert moderation_queue entry
    ReviewSvc->>MongoDB: Insert outbox_event
    
    ReviewSvc->>Redis: Invalidate product ratings cache
    ReviewSvc->>Kafka: Publish review.created event
    
    ReviewSvc-->>Gateway: 201 Created
    Gateway-->>Frontend: Review submitted
    Frontend->>User: "Review submitted for moderation"
```

---

### 2. Review Moderation Flow

```mermaid
sequenceDiagram
    actor Moderator
    participant AdminPanel
    participant ReviewSvc as Review Service
    participant MongoDB
    participant Redis
    participant ProductSvc as Product Service
    participant Kafka

    Moderator->>AdminPanel: View moderation queue
    AdminPanel->>ReviewSvc: GET /api/v1/reviews/pending
    ReviewSvc->>MongoDB: Query moderation_queue
    MongoDB-->>ReviewSvc: Pending reviews
    ReviewSvc-->>AdminPanel: List of reviews
    
    Moderator->>AdminPanel: Review content & approve
    AdminPanel->>ReviewSvc: PATCH /api/v1/reviews/{id}/moderate {action: approve}
    
    ReviewSvc->>MongoDB: Update review.moderation.status = approved
    ReviewSvc->>MongoDB: Update moderation_queue.status = completed
    ReviewSvc->>MongoDB: Set review.published_at
    
    ReviewSvc->>ReviewSvc: Trigger rating summary recalculation
    ReviewSvc->>MongoDB: Update product_ratings_summary
    
    ReviewSvc->>Redis: Invalidate caches
    ReviewSvc->>Redis: Update moderation:queue:count
    
    ReviewSvc->>ProductSvc: Update product rating (async)
    ReviewSvc->>Kafka: Publish review.approved event
    
    ReviewSvc-->>AdminPanel: 200 OK
    AdminPanel->>Moderator: Review published
```

---

### 3. Helpfulness Voting Flow

```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant ReviewSvc as Review Service
    participant MongoDB
    participant Redis

    User->>Frontend: Click "Helpful" button
    Frontend->>ReviewSvc: POST /api/v1/reviews/{id}/helpful {helpful: true}
    
    ReviewSvc->>Redis: Check user:{user_id}:voted_reviews
    
    alt Already voted
        ReviewSvc-->>Frontend: 409 Already voted
        Frontend->>User: "You've already voted"
    else Not voted
        ReviewSvc->>MongoDB: Insert review_vote document
        ReviewSvc->>MongoDB: Update review.helpfulness.helpful_count (+1)
        ReviewSvc->>MongoDB: Recalculate helpfulness_score
        
        ReviewSvc->>Redis: SADD user:{user_id}:voted_reviews {review_id}
        ReviewSvc->>Redis: Invalidate review cache
        
        ReviewSvc-->>Frontend: 200 OK {new counts}
        Frontend->>User: Update UI with new count
    end
```

---

### 4. Review Flagging & Investigation Flow

```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant ReviewSvc as Review Service
    participant MongoDB
    participant NotificationSvc as Notification Service
    actor Moderator

    User->>Frontend: Flag review as spam
    Frontend->>ReviewSvc: POST /api/v1/reviews/{id}/flag
    
    ReviewSvc->>MongoDB: Insert review_flag document
    ReviewSvc->>MongoDB: Update review.moderation.flags.spam (+1)
    
    alt Flags exceed threshold (e.g., 3 flags)
        ReviewSvc->>MongoDB: Update review.moderation.status = flagged
        ReviewSvc->>MongoDB: Create high-priority moderation_queue entry
        ReviewSvc->>NotificationSvc: Notify moderation team
        NotificationSvc->>Moderator: Email alert
    end
    
    ReviewSvc-->>Frontend: 200 OK
    Frontend->>User: "Thank you for reporting"
```

---

### 5. Rating Summary Recalculation Flow

```mermaid
sequenceDiagram
    participant Scheduler
    participant ReviewSvc as Review Service
    participant MongoDB
    participant Redis
    participant ProductSvc as Product Service

    Scheduler->>ReviewSvc: Run recalculation job (every 15 min)
    
    ReviewSvc->>MongoDB: Aggregation: Get products with new reviews
    MongoDB-->>ReviewSvc: List of product IDs
    
    loop For each product
        ReviewSvc->>MongoDB: Aggregate reviews for product
        MongoDB-->>ReviewSvc: Rating stats
        
        ReviewSvc->>ReviewSvc: Calculate average_rating, distribution, sentiment
        ReviewSvc->>MongoDB: Upsert product_ratings_summary
        
        ReviewSvc->>Redis: SET product:{id}:ratings (1 hour TTL)
        ReviewSvc->>ProductSvc: Update product.rating field (async)
    end
    
    ReviewSvc->>ReviewSvc: Log completion
```

---

## Inter-Service Communication

### Services Called by Review Service

1. **Order Service**
   - **Purpose**: Verify user purchased product
   - **Endpoint**: `GET /api/v1/orders/verify-purchase`
   - **Protocol**: REST (sync)

2. **Product Service**
   - **Purpose**: Validate product exists, update product ratings
   - **Endpoints**: 
     - `GET /api/v1/products/{id}`
     - `PATCH /api/v1/products/{id}/rating`
   - **Protocol**: REST (sync + async)

3. **Sentiment Analysis Service** (External API)
   - **Purpose**: Analyze review text sentiment
   - **Endpoint**: External ML API
   - **Protocol**: REST (sync)

4. **Notification Service**
   - **Purpose**: Send review-related notifications
   - **Endpoint**: `POST /api/v1/notifications/send`
   - **Protocol**: REST (async)

5. **Media Upload Service**
   - **Purpose**: Handle image/video uploads
   - **Endpoint**: `POST /api/v1/media/upload`
   - **Protocol**: REST (sync)

### Services That Call Review Service

1. **Product Service**
   - **Purpose**: Display reviews on product pages
   - **Endpoint**: `GET /api/v1/reviews?product_id={id}`
   - **Protocol**: REST (sync)

2. **Order Service**
   - **Purpose**: Send review reminders after delivery
   - **Endpoint**: `POST /api/v1/reviews/reminder`
   - **Protocol**: REST (async)

3. **Recommendation Service**
   - **Purpose**: Use reviews for product recommendations
   - **Endpoint**: `GET /api/v1/reviews?product_id={id}`
   - **Protocol**: REST (sync)

### Event Publishing

Review Service publishes these events to Kafka:

- `review.created`
- `review.updated`
- `review.deleted`
- `review.approved`
- `review.rejected`
- `review.flagged`
- `review.helpful_voted`

**Example Event**:
```json
{
  "event_type": "review.approved",
  "timestamp": "2026-01-10T10:30:00Z",
  "data": {
    "review_id": "507f1f77bcf86cd799439011",
    "product_id": "507f1f77bcf86cd799439012",
    "user_id": "12345",
    "rating": 5,
    "verified_purchase": true,
    "sentiment": "positive"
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
    "code": "REVIEW_ALREADY_EXISTS",
    "message": "You have already reviewed this product",
    "details": {
      "product_id": 101,
      "existing_review_id": 5001
    }
  },
  "timestamp": "2026-01-10T10:30:00Z",
  "request_id": "req_abc123"
}
```

### Common Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `REVIEW_NOT_FOUND` | 404 | Review does not exist |
| `PRODUCT_NOT_PURCHASED` | 422 | User hasn't purchased product |
| `REVIEW_ALREADY_EXISTS` | 409 | Review already exists for order |
| `INVALID_RATING` | 400 | Rating must be 1-5 |
| `UNAUTHORIZED_ACCESS` | 403 | Cannot modify others' reviews |
| `ALREADY_VOTED` | 409 | User already voted on review |
| `MODERATION_PENDING` | 422 | Review pending moderation |
| `MEDIA_UPLOAD_FAILED` | 500 | Failed to upload media |

---

## Performance Considerations

### Caching Strategy

1. **Product Ratings Summary**: Redis cache (1 hour TTL)
2. **User's Reviews**: Redis cache (30 min TTL)
3. **Review Content**: Redis cache (1 hour TTL)
4. **Moderation Queue Count**: Redis cache (5 min TTL)

### Optimization Techniques

1. **Embedded Comments**
   - Store comments within review document
   - Eliminates join queries
   - Trade-off: Document size limit (16MB)

2. **Denormalized User Info**
   - Cache user name, avatar in review
   - Reduces queries to User Service
   - Update via event listeners

3. **Aggregation Pipeline Optimization**
   - Pre-calculate rating summaries
   - Store in `product_ratings_summary`
   - Rebuild incrementally

4. **Text Search Indexes**
   - MongoDB full-text search
   - Weighted fields for relevance
   - Async indexing for large datasets

### Monitoring Metrics

- **Review creation rate**: Track reviews/day
- **Moderation queue size**: Alert if >100 pending
- **Response time**: P95 < 100ms, P99 < 200ms
- **Sentiment analysis accuracy**: Monitor ML model performance
- **Cache hit rate**: Target >90%

### Scaling Strategy

1. **Horizontal Scaling**: Multiple Laravel workers
2. **MongoDB Sharding**: Shard by `product_id`
3. **Read Replicas**: MongoDB replicas for read queries
4. **CDN**: Cache images/videos via CDN
5. **Async Processing**: Queue jobs for sentiment analysis

---

## Security Considerations

### Authentication & Authorization

- All endpoints require valid JWT token (except public read)
- Users can only edit/delete own reviews
- Admins have moderation privileges
- Rate limiting: 10 reviews/day per user

### Data Protection

- User names masked for privacy (e.g., "John D.")
- Email addresses never exposed
- Moderate UGC for policy violations
- GDPR compliance: Right to delete reviews

### Input Validation

- Rating: 1-5 integer
- Title: 10-100 characters
- Content: 50-5000 characters
- Media: Max 5 images, 1 video per review
- File size: Max 10MB per image, 100MB per video

### Content Moderation

- Auto-moderation for spam/profanity
- Manual review for flagged content
- Sentiment analysis for quality checks
- IP-based abuse detection

---

## Testing Strategy

### Unit Tests
- Rating calculation logic
- Sentiment score computation
- Helpfulness ranking algorithm

### Integration Tests
- Order Service purchase verification
- Product Service rating updates
- Media upload integration

### Load Tests
- 1,000 concurrent review submissions
- 10M reviews in database
- Aggregation query performance

---

## Deployment

### Environment Variables

```bash
# MongoDB
MONGODB_URI=mongodb://mongo-reviews:27017/reviews_db
MONGODB_DATABASE=reviews_db
MONGODB_MAX_POOL_SIZE=100

# Redis
REDIS_HOST=redis-cluster:6379
REDIS_PASSWORD=secret
REDIS_DB=2

# Service URLs
ORDER_SERVICE_URL=http://order-service:9002
PRODUCT_SERVICE_URL=http://product-service:8000
NOTIFICATION_SERVICE_URL=http://notification-service:8003
MEDIA_SERVICE_URL=http://media-service:8005

# Sentiment Analysis
SENTIMENT_API_URL=https://api.sentimentanalyzer.com
SENTIMENT_API_KEY=secret_key

# Kafka
KAFKA_BROKERS=kafka-1:9092,kafka-2:9092
KAFKA_TOPIC_PREFIX=ecommerce

# Config
APP_PORT=8002
LOG_LEVEL=info
REVIEW_MODERATION_ENABLED=true
AUTO_APPROVE_VERIFIED_BUYERS=false
MAX_REVIEWS_PER_DAY=10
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
    "order_service": "ok",
    "product_service": "ok",
    "sentiment_api": "ok"
  },
  "metrics": {
    "pending_moderation": 15,
    "avg_response_time_ms": 45
  },
  "uptime": 86400
}
```

---

## Future Enhancements

1. **Video Reviews**: Native video recording in-app
2. **Q&A Integration**: Questions on review pages
3. **Review Rewards**: Points/badges for quality reviews
4. **AI Summarization**: Auto-generate review summaries
5. **Multi-Language**: Translate reviews automatically
6. **Review Analytics**: Detailed insights for sellers
7. **Verified Expert Reviews**: Certification program
8. **Review Templates**: Guided review creation

---

## Laravel Implementation Example

### Review Model

```php
<?php

namespace App\Models;

use MongoDB\Laravel\Eloquent\Model;

class Review extends Model
{
    protected $connection = 'mongodb';
    protected $collection = 'reviews';
    
    protected $fillable = [
        'product_id', 'user_id', 'order_id', 'title', 'review_text',
        'rating', 'detailed_ratings', 'media', 'verified_purchase'
    ];
    
    protected $casts = [
        'detailed_ratings' => 'array',
        'media' => 'array',
        'user_info' => 'array',
        'helpfulness' => 'array',
        'engagement' => 'array',
        'moderation' => 'array',
        'sentiment' => 'array',
        'seller_response' => 'array',
        'comments' => 'array',
        'badges' => 'array',
        'verified_purchase' => 'boolean',
        'is_featured' => 'boolean',
        'purchase_date' => 'datetime',
        'created_at' => 'datetime',
        'updated_at' => 'datetime',
        'published_at' => 'datetime'
    ];
    
    // Scopes
    public function scopeApproved($query)
    {
        return $query->where('moderation.status', 'approved');
    }
    
    public function scopeVerifiedPurchase($query)
    {
        return $query->where('verified_purchase', true);
    }
    
    public function scopeForProduct($query, $productId)
    {
        return $query->where('product_id', $productId);
    }
    
    public function scopeHighRated($query, $minRating = 4)
    {
        return $query->where('rating', '>=', $minRating);
    }
    
    // Calculate helpfulness percentage
    public function getHelpfulnessPercentageAttribute()
    {
        $total = $this->helpfulness['total_votes'] ?? 0;
        if ($total === 0) return 0;
        
        $helpful = $this->helpfulness['helpful_count'] ?? 0;
        return round(($helpful / $total) * 100, 1);
    }
}
```

### Review Service

```php
<?php

namespace App\Services;

use App\Models\Review;
use App\Jobs\AnalyzeSentiment;
use App\Jobs\UpdateProductRating;
use Illuminate\Support\Facades\Cache;

class ReviewService
{
    public function createReview(array $data): Review
    {
        // Verify purchase
        $this->verifyPurchase($data['user_id'], $data['product_id'], $data['order_id']);
        
        // Check for duplicate
        if ($this->reviewExists($data['order_id'])) {
            throw new \Exception('Review already exists for this order');
        }
        
        // Create review
        $review = Review::create([
            'product_id' => $data['product_id'],
            'user_id' => $data['user_id'],
            'order_id' => $data['order_id'],
            'title' => $data['title'],
            'review_text' => $data['content'],
            'rating' => $data['rating'],
            'verified_purchase' => true,
            'moderation' => [
                'status' => 'pending',
                'reviewed_by' => null,
                'reviewed_at' => null
            ]
        ]);
        
        // Async sentiment analysis
        AnalyzeSentiment::dispatch($review);
        
        // Invalidate cache
        Cache::forget("product:{$data['product_id']}:ratings");
        
        return $review;
    }
    
    public function voteHelpful(string $reviewId, string $userId, bool $helpful): void
    {
        $cacheKey = "user:{$userId}:voted_reviews";
        
        // Check if already voted
        if (Cache::sismember($cacheKey, $reviewId)) {
            throw new \Exception('Already voted on this review');
        }
        
        // Record vote
        ReviewVote::create([
            'review_id' => $reviewId,
            'user_id' => $userId,
            'vote' => $helpful ? 'helpful' : 'not_helpful'
        ]);
        
        // Update review
        $field = $helpful ? 'helpfulness.helpful_count' : 'helpfulness.not_helpful_count';
        Review::where('_id', $reviewId)->increment($field);
        
        // Cache vote
        Cache::sadd($cacheKey, $reviewId);
        Cache::expire($cacheKey, 86400); // 24 hours
    }
    
    private function verifyPurchase(string $userId, string $productId, string $orderId): void
    {
        // Call Order Service to verify purchase
        $response = Http::get("http://order-service:9002/api/v1/orders/verify-purchase", [
            'user_id' => $userId,
            'product_id' => $productId,
            'order_id' => $orderId
        ]);
        
        if (!$response->successful()) {
            throw new \Exception('Product not purchased');
        }
    }
}
```

---

## Summary

**Technology**: Laravel (PHP 8.2+)  
**Primary Database**: MongoDB 6.0+  
**Cache**: Redis  
**Total Collections**: 6  
**Estimated Size** (1M reviews): ~20GB  
**Query Performance**: <50ms for indexed queries  
**Target Throughput**: 1,000+ reviews/day  
**Scalability**: Horizontal via sharding  
**Availability**: 99.9% with replica sets  

**Best Practices Implemented**:
✅ Flexible document schema for reviews  
✅ Embedded comments for performance  
✅ Full-text search on review content  
✅ AI-powered sentiment analysis  
✅ Comprehensive moderation workflow  
✅ Helpfulness voting system  
✅ Verified purchase badges  
✅ Media attachment support  
✅ Cached rating summaries  
✅ Event sourcing with outbox pattern  
✅ GDPR compliance (soft deletes)  
✅ Auto-moderation filters

---
