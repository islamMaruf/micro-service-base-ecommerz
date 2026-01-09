# Review Service - Database Design

## Overview
**Service**: Review Service  
**Technology**: Laravel (PHP 8.2+)  
**Database**: MongoDB 6.0+  
**Cache**: Redis  
**Purpose**: Product reviews, ratings, moderation, sentiment analysis  
**Port**: 8002

---

## Why MongoDB for Reviews?

- **Flexible Schema**: Reviews have varying attributes (text, images, videos)
- **Embedded Documents**: Comments/replies nested within reviews
- **Text Search**: Full-text search on review content
- **Scalability**: Horizontal scaling for growing review volume
- **Aggregation**: Complex rating calculations and analytics
- **Document Size**: Large review text and media support

---

## MongoDB Collections

### 1. `reviews` Collection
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

### Indexes for `reviews` Collection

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

### 2. `review_votes` Collection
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

### Indexes for `review_votes` Collection

```javascript
db.review_votes.createIndex({ review_id: 1 });
db.review_votes.createIndex({ user_id: 1 });

// Unique constraint: one vote per user per review
db.review_votes.createIndex({ review_id: 1, user_id: 1 }, { unique: true });
```

---

### 3. `review_flags` Collection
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

### Indexes for `review_flags` Collection

```javascript
db.review_flags.createIndex({ review_id: 1 });
db.review_flags.createIndex({ flagged_by: 1 });
db.review_flags.createIndex({ status: 1, created_at: -1 });
db.review_flags.createIndex({ flag_type: 1 });
```

---

### 4. `product_ratings_summary` Collection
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

### Indexes for `product_ratings_summary` Collection

```javascript
db.product_ratings_summary.createIndex({ product_id: 1 }, { unique: true });
db.product_ratings_summary.createIndex({ average_rating: -1 });
db.product_ratings_summary.createIndex({ total_reviews: -1 });
db.product_ratings_summary.createIndex({ last_review_at: -1 });
```

---

### 5. `review_moderation_queue` Collection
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

### Indexes for `review_moderation_queue` Collection

```javascript
db.review_moderation_queue.createIndex({ status: 1, priority: -1, queued_at: 1 });
db.review_moderation_queue.createIndex({ review_id: 1 }, { unique: true });
db.review_moderation_queue.createIndex({ assigned_to: 1, status: 1 });
```

---

### 6. `outbox_events` Collection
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

### Indexes for `outbox_events` Collection

```javascript
db.outbox_events.createIndex({ status: 1, created_at: 1 });
db.outbox_events.createIndex({ aggregate_type: 1, aggregate_id: 1 });
db.outbox_events.createIndex({ event_type: 1 });
db.outbox_events.createIndex({ idempotency_key: 1 }, { unique: true });

// TTL index for cleanup
db.outbox_events.createIndex({ created_at: 1 }, { expireAfterSeconds: 2592000 });
```

---

## Redis Cache Schema

### Cache Keys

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

---

## Laravel Eloquent Models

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
        'is_highlighted' => 'boolean',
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
    
    // Accessors
    public function getAverageRatingAttribute()
    {
        if (empty($this->detailed_ratings)) {
            return $this->rating;
        }
        
        return array_sum($this->detailed_ratings) / count($this->detailed_ratings);
    }
    
    public function getHelpfulnessPercentageAttribute()
    {
        $total = $this->helpfulness['total_votes'] ?? 0;
        if ($total === 0) return 0;
        
        $helpful = $this->helpfulness['helpful_count'] ?? 0;
        return round(($helpful / $total) * 100, 1);
    }
}
```

---

## Aggregation Pipelines

### Calculate Product Rating Summary

```javascript
db.reviews.aggregate([
  // Match approved reviews for product
  { $match: { 
      product_id: ObjectId("507f1f77bcf86cd799439012"),
      "moderation.status": "approved",
      deleted_at: null
  }},
  
  // Group and calculate statistics
  { $group: {
      _id: "$product_id",
      total_reviews: { $sum: 1 },
      verified_reviews: { 
        $sum: { $cond: ["$verified_purchase", 1, 0] }
      },
      average_rating: { $avg: "$rating" },
      rating_5: { $sum: { $cond: [{ $eq: ["$rating", 5] }, 1, 0] }},
      rating_4: { $sum: { $cond: [{ $eq: ["$rating", 4] }, 1, 0] }},
      rating_3: { $sum: { $cond: [{ $eq: ["$rating", 3] }, 1, 0] }},
      rating_2: { $sum: { $cond: [{ $eq: ["$rating", 2] }, 1, 0] }},
      rating_1: { $sum: { $cond: [{ $eq: ["$rating", 1] }, 1, 0] }},
      positive_sentiment: {
        $sum: { $cond: [{ $eq: ["$sentiment.label", "positive"] }, 1, 0] }
      },
      neutral_sentiment: {
        $sum: { $cond: [{ $eq: ["$sentiment.label", "neutral"] }, 1, 0] }
      },
      negative_sentiment: {
        $sum: { $cond: [{ $eq: ["$sentiment.label", "negative"] }, 1, 0] }
      }
  }},
  
  // Format output
  { $project: {
      product_id: "$_id",
      total_reviews: 1,
      verified_reviews: 1,
      average_rating: { $round: ["$average_rating", 1] },
      rating_distribution: {
        "5": "$rating_5",
        "4": "$rating_4",
        "3": "$rating_3",
        "2": "$rating_2",
        "1": "$rating_1"
      },
      sentiment_distribution: {
        positive: "$positive_sentiment",
        neutral: "$neutral_sentiment",
        negative: "$negative_sentiment"
      }
  }}
])
```

---

## Summary

**Database**: MongoDB 6.0+  
**Total Collections**: 6  
**Storage Engine**: WiredTiger  
**Compression**: Snappy  
**Estimated Size** (1M reviews): ~20GB  
**Query Performance**: <50ms for indexed queries  
**Scalability**: Horizontal via sharding  
**Availability**: 99.9% with replica sets  

**Best Practices Implemented**:
✅ Flexible document schema for reviews  
✅ Embedded comments for performance  
✅ Text search for review content  
✅ Sentiment analysis integration  
✅ Moderation workflow  
✅ Helpfulness voting system  
✅ Verified purchase badges  
✅ Media attachment support  
✅ Cached rating summaries  
✅ Event sourcing with outbox pattern
