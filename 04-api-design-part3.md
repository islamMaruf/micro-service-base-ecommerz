# E-Commerce API Design Specification - Part 3

## 9. Review Service APIs

### Base Path: `/api/v1/reviews`

#### 9.1 Get Product Reviews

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
          "avatar": "...",
          "verified_buyer": true
        },
        "rating": 5,
        "title": "Excellent noise cancellation!",
        "content": "These headphones are amazing. The noise cancellation is industry-leading...",
        "verified_purchase": true,
        "purchase_date": "2025-12-10T00:00:00Z",
        "images": [
          {
            "url": "https://cdn.ecommerz.com/reviews/5001/img1.jpg",
            "thumbnail": "..."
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

#### 9.2 Get Single Review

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
      "avatar": "...",
      "verified_buyer": true,
      "total_reviews": 45
    },
    "rating": 5,
    "title": "Excellent noise cancellation!",
    "content": "These headphones are amazing...",
    "verified_purchase": true,
    "purchase_date": "2025-12-10T00:00:00Z",
    "images": [...],
    "videos": [],
    "helpful_count": 145,
    "not_helpful_count": 5,
    "sentiment": "positive",
    "comments": [...],
    "created_at": "2025-12-12T10:00:00Z"
  }
}
```

---

#### 9.3 Create Review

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

#### 9.4 Update Review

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

#### 9.5 Delete Review

```http
DELETE /api/v1/reviews/{review_id}
Authorization: Bearer <token>
```

**Response**: `204 No Content`

---

#### 9.6 Mark Review Helpful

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

#### 9.7 Add Comment to Review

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

#### 9.8 Flag Review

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

#### 9.9 Get User's Reviews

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
      "product_image": "...",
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

#### 9.10 Get Pending Reviews (Admin)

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
      "content": "...",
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

#### 9.11 Moderate Review (Admin)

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

## 10. Recommendation Service APIs

### Base Path: `/api/v1/recommendations`

#### 10.1 Get Personalized Recommendations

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

#### 10.2 Get Similar Products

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

#### 10.3 Frequently Bought Together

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

#### 10.4 Get Trending Products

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

#### 10.5 New Arrivals for You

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

#### 10.6 Complete Your Cart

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

#### 10.7 Recently Viewed Products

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

#### 10.8 Track Recommendation Click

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

## 11. Notification Service APIs

### Base Path: `/api/v1/notifications`

#### 11.1 Get User Notifications

```http
GET /api/v1/notifications?page=1&limit=20&unread_only=false
Authorization: Bearer <token>
```

**Query Parameters**:
- `page` (int, default: 1)
- `limit` (int, default: 20)
- `unread_only` (bool, default: false)
- `type` (string) - Filter by notification type

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "unread_count": 5,
    "notifications": [
      {
        "id": 1001,
        "type": "order_shipped",
        "title": "Your order has shipped!",
        "message": "Order #ORD-2026-50001 is on its way",
        "icon": "📦",
        "priority": 5,
        "read": false,
        "action_url": "/orders/50001",
        "data": {
          "order_id": 50001,
          "tracking_number": "1Z999AA10123456784"
        },
        "created_at": "2026-01-09T10:00:00Z"
      },
      {
        "id": 1002,
        "type": "promotion",
        "title": "50% Off Sale!",
        "message": "Limited time offer on electronics",
        "icon": "🎉",
        "priority": 8,
        "read": true,
        "action_url": "/deals/electronics",
        "created_at": "2026-01-08T09:00:00Z"
      }
    ]
  },
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 45,
    "pages": 3
  }
}
```

---

#### 11.2 Mark Notification as Read

```http
PATCH /api/v1/notifications/{notification_id}/read
Authorization: Bearer <token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "notification_id": 1001,
    "read": true
  }
}
```

---

#### 11.3 Mark All as Read

```http
POST /api/v1/notifications/read-all
Authorization: Bearer <token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "marked_count": 5
  }
}
```

---

#### 11.4 Delete Notification

```http
DELETE /api/v1/notifications/{notification_id}
Authorization: Bearer <token>
```

**Response**: `204 No Content`

---

#### 11.5 Get Notification Preferences

```http
GET /api/v1/notifications/preferences
Authorization: Bearer <token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "email_enabled": true,
    "sms_enabled": true,
    "push_enabled": true,
    "in_app_enabled": true,
    "preferences": {
      "order_updates": {
        "email": true,
        "sms": true,
        "push": true
      },
      "marketing": {
        "email": false,
        "sms": false,
        "push": false
      },
      "account_alerts": {
        "email": true,
        "sms": true,
        "push": true
      },
      "product_recommendations": {
        "email": true,
        "push": false
      },
      "price_drops": {
        "email": true,
        "push": true
      },
      "review_reminders": {
        "email": true
      }
    },
    "quiet_hours": {
      "enabled": true,
      "start": "22:00",
      "end": "08:00",
      "timezone": "America/New_York"
    },
    "frequency_limits": {
      "max_emails_per_day": 10,
      "max_sms_per_day": 3,
      "max_push_per_day": 20
    }
  }
}
```

---

#### 11.6 Update Notification Preferences

```http
PATCH /api/v1/notifications/preferences
Authorization: Bearer <token>
Content-Type: application/json

{
  "email_enabled": true,
  "preferences": {
    "marketing": {
      "email": false,
      "sms": false
    }
  },
  "quiet_hours": {
    "enabled": true,
    "start": "22:00",
    "end": "08:00"
  }
}
```

**Response**: `200 OK`

---

#### 11.7 Send Test Notification (Admin)

```http
POST /api/v1/notifications/test
Authorization: Bearer <admin_token>
Content-Type: application/json

{
  "user_id": 12345,
  "channel": "email",
  "template": "order_confirmation",
  "data": {
    "order_number": "ORD-2026-50001",
    "total": 1269.96
  }
}
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "notification_id": "test_abc123",
    "status": "sent"
  }
}
```

---

## 12. Analytics Service APIs

### Base Path: `/api/v1/analytics`

#### 12.1 Track Event

```http
POST /api/v1/analytics/events
Authorization: Bearer <token>
Content-Type: application/json

{
  "event_type": "product_view",
  "event_category": "user_behavior",
  "properties": {
    "product_id": 101,
    "product_name": "Sony WH-1000XM5",
    "category": "Electronics",
    "price": 399.99,
    "page_url": "/products/101"
  },
  "session_id": "sess_abc123",
  "device_type": "mobile"
}
```

**Event Types**:
- `page_view`, `product_view`, `category_view`
- `search`, `add_to_cart`, `remove_from_cart`
- `checkout_start`, `purchase`, `order_complete`
- `review_submit`, `wishlist_add`

**Response**: `201 Created`
```json
{
  "success": true,
  "data": {
    "event_id": "evt_abc123",
    "tracked_at": "2026-01-09T10:30:00Z"
  }
}
```

---

#### 12.2 Get Product Analytics

```http
GET /api/v1/analytics/products/{product_id}?period=7d
Authorization: Bearer <admin_token>
```

**Periods**: `24h`, `7d`, `30d`, `90d`

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "product_id": 101,
    "period": "7d",
    "metrics": {
      "views": 12500,
      "unique_visitors": 8200,
      "add_to_cart": 1250,
      "purchases": 450,
      "revenue": 179995.50,
      "conversion_rate": 3.6,
      "cart_conversion_rate": 10.0,
      "purchase_conversion_rate": 36.0,
      "avg_time_on_page_seconds": 125
    },
    "trends": {
      "views_change": 15.5,
      "purchases_change": 12.3
    },
    "time_series": [
      {
        "date": "2026-01-03",
        "views": 1800,
        "purchases": 65
      },
      {
        "date": "2026-01-04",
        "views": 1750,
        "purchases": 62
      }
    ]
  }
}
```

---

#### 12.3 Get Dashboard Summary

```http
GET /api/v1/analytics/dashboard?period=today
Authorization: Bearer <admin_token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "period": "today",
    "overview": {
      "revenue": 125450.50,
      "orders": 450,
      "customers": 380,
      "avg_order_value": 278.78,
      "conversion_rate": 3.2
    },
    "comparisons": {
      "revenue_change": 12.5,
      "orders_change": 8.3,
      "customers_change": 15.2
    },
    "top_products": [
      {
        "product_id": 101,
        "name": "Sony WH-1000XM5",
        "revenue": 17999.55,
        "units_sold": 45
      }
    ],
    "top_categories": [
      {
        "category": "Electronics",
        "revenue": 78500.00,
        "orders": 280
      }
    ],
    "traffic_sources": [
      {
        "source": "organic",
        "visitors": 8500,
        "conversion_rate": 3.5
      },
      {
        "source": "paid",
        "visitors": 4200,
        "conversion_rate": 4.2
      }
    ]
  }
}
```

---

#### 12.4 Get Revenue Report

```http
GET /api/v1/analytics/revenue?start_date=2026-01-01&end_date=2026-01-09&group_by=day
Authorization: Bearer <admin_token>
```

**Query Parameters**:
- `start_date` (date, required)
- `end_date` (date, required)
- `group_by` (string) - `hour`, `day`, `week`, `month`
- `category` (string, optional)
- `country` (string, optional)

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "period": {
      "start": "2026-01-01",
      "end": "2026-01-09"
    },
    "summary": {
      "total_revenue": 850340.50,
      "total_orders": 3250,
      "avg_order_value": 261.64,
      "total_customers": 2800
    },
    "time_series": [
      {
        "date": "2026-01-01",
        "revenue": 95450.50,
        "orders": 365,
        "customers": 310
      },
      {
        "date": "2026-01-02",
        "revenue": 98120.00,
        "orders": 378,
        "customers": 325
      }
    ]
  }
}
```

---

#### 12.5 Get User Behavior Funnel

```http
GET /api/v1/analytics/funnel?period=7d
Authorization: Bearer <admin_token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "period": "7d",
    "funnel": [
      {
        "step": "product_view",
        "users": 125000,
        "conversion_rate": 100.0
      },
      {
        "step": "add_to_cart",
        "users": 12500,
        "conversion_rate": 10.0,
        "drop_off": 90.0
      },
      {
        "step": "checkout_start",
        "users": 6250,
        "conversion_rate": 50.0,
        "drop_off": 50.0
      },
      {
        "step": "purchase",
        "users": 4500,
        "conversion_rate": 72.0,
        "drop_off": 28.0
      }
    ],
    "overall_conversion": 3.6
  }
}
```

---

#### 12.6 Get Customer Cohort Analysis

```http
GET /api/v1/analytics/cohorts?cohort_type=monthly&start_month=2025-06
Authorization: Bearer <admin_token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "cohort_type": "monthly",
    "cohorts": [
      {
        "cohort_month": "2025-06",
        "total_customers": 1250,
        "retention": {
          "month_0": 100.0,
          "month_1": 45.2,
          "month_2": 32.5,
          "month_3": 28.8,
          "month_4": 25.6,
          "month_5": 23.4,
          "month_6": 21.8
        },
        "revenue_per_customer": {
          "month_0": 125.50,
          "month_1": 89.30,
          "month_2": 112.45
        }
      }
    ]
  }
}
```

---

#### 12.7 Export Analytics Data

```http
POST /api/v1/analytics/export
Authorization: Bearer <admin_token>
Content-Type: application/json

{
  "report_type": "revenue",
  "start_date": "2026-01-01",
  "end_date": "2026-01-09",
  "format": "csv"
}
```

**Formats**: `csv`, `xlsx`, `json`

**Response**: `202 Accepted`
```json
{
  "success": true,
  "data": {
    "export_id": "exp_abc123",
    "status": "processing",
    "estimated_time": 60
  },
  "message": "Export is being generated. You'll receive an email when it's ready."
}
```

---

## 13. Admin Service APIs

### Base Path: `/api/v1/admin`

#### 13.1 Get System Health

```http
GET /api/v1/admin/health
Authorization: Bearer <admin_token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "status": "healthy",
    "services": [
      {
        "name": "user-service",
        "status": "up",
        "response_time_ms": 45,
        "last_check": "2026-01-09T10:30:00Z"
      },
      {
        "name": "product-service",
        "status": "up",
        "response_time_ms": 38
      },
      {
        "name": "order-service",
        "status": "up",
        "response_time_ms": 52
      }
    ],
    "databases": [
      {
        "name": "mysql-users",
        "status": "healthy",
        "connections": 25,
        "max_connections": 100
      },
      {
        "name": "mongodb-products",
        "status": "healthy",
        "response_time_ms": 12
      }
    ],
    "cache": {
      "redis": {
        "status": "up",
        "memory_used": "2.5GB",
        "hit_rate": 82.5
      }
    }
  }
}
```

---

#### 13.2 Get System Metrics

```http
GET /api/v1/admin/metrics?period=1h
Authorization: Bearer <admin_token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "period": "1h",
    "requests": {
      "total": 125000,
      "per_second": 34.7,
      "errors": 125,
      "error_rate": 0.1
    },
    "response_times": {
      "p50": 45,
      "p95": 180,
      "p99": 450,
      "avg": 68
    },
    "by_endpoint": [
      {
        "endpoint": "GET /api/v1/products",
        "requests": 25000,
        "avg_response_time": 42
      }
    ]
  }
}
```

---

This completes Part 3 with Review, Recommendation, Notification, Analytics, and Admin APIs. Ready to continue with Frontend Service design and Keycloak flows?
