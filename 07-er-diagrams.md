# Entity Relationship Diagrams - All Services

## Overview

This document contains comprehensive ER diagrams for all 12 microservices in the e-commerce platform. Each service owns its database following the database-per-service pattern.

---

## 1. User Service (MySQL)

```mermaid
erDiagram
    users ||--o{ addresses : has
    users ||--o{ wishlist_items : has
    users ||--o{ user_sessions : has
    users {
        bigint id PK
        string keycloak_id UK "UUID from Keycloak"
        string username UK
        string email UK
        string first_name
        string last_name
        string phone
        boolean phone_verified
        string avatar_url
        enum customer_type "regular, premium, vip"
        enum loyalty_tier "bronze, silver, gold, platinum"
        boolean marketing_consent
        enum account_status "active, suspended, deleted"
        timestamp email_verified_at
        timestamp last_login_at
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }
    
    addresses {
        bigint id PK
        bigint user_id FK
        enum address_type "shipping, billing, both"
        string label "home, office, etc"
        string recipient_name
        string phone
        string address_line1
        string address_line2
        string city
        string state
        string postal_code
        string country
        boolean is_default
        decimal latitude
        decimal longitude
        timestamp created_at
        timestamp updated_at
    }
    
    wishlist_items {
        bigint id PK
        bigint user_id FK
        bigint product_id "reference to Product Service"
        string product_name "denormalized"
        decimal price "denormalized"
        string image_url "denormalized"
        boolean in_stock "denormalized"
        text notes
        timestamp added_at
    }
    
    user_sessions {
        bigint id PK
        bigint user_id FK
        string session_id UK
        string refresh_token
        string device_info
        string ip_address
        string user_agent
        timestamp expires_at
        timestamp created_at
    }
```

**Indexes:**
- `idx_users_keycloak_id` on users(keycloak_id)
- `idx_users_email` on users(email)
- `idx_addresses_user_id` on addresses(user_id)
- `idx_wishlist_user_product` on wishlist_items(user_id, product_id)
- `idx_sessions_user_id` on user_sessions(user_id)

---

## 2. Product Service (MongoDB)

```mermaid
erDiagram
    products ||--o{ product_variants : has
    products ||--o{ product_images : has
    products }o--|| categories : belongs_to
    products }o--|| brands : belongs_to
    products ||--o{ product_attributes : has
    
    products {
        ObjectId _id PK
        string sku UK
        string slug UK
        string name
        text description
        text short_description
        ObjectId category_id FK
        ObjectId brand_id FK
        decimal price
        decimal compare_at_price
        decimal cost_price
        integer discount_percentage
        array tags
        object seo
        boolean is_active
        boolean is_featured
        boolean has_variants
        integer total_stock
        decimal weight
        object dimensions
        string meta_title
        string meta_description
        array meta_keywords
        date created_at
        date updated_at
        date deleted_at
    }
    
    product_variants {
        ObjectId _id PK
        ObjectId product_id FK
        string sku UK
        string variant_name
        array options
        decimal price
        decimal compare_at_price
        integer stock
        string barcode
        decimal weight
        array images
        boolean is_active
        date created_at
        date updated_at
    }
    
    product_images {
        ObjectId _id PK
        ObjectId product_id FK
        string url
        string thumbnail_url
        string alt_text
        integer sort_order
        boolean is_primary
        date uploaded_at
    }
    
    categories {
        ObjectId _id PK
        string slug UK
        string name
        text description
        ObjectId parent_id FK
        string icon_url
        string image_url
        integer sort_order
        boolean is_active
        object seo
        date created_at
        date updated_at
    }
    
    brands {
        ObjectId _id PK
        string slug UK
        string name
        text description
        string logo_url
        string website_url
        boolean is_active
        date created_at
        date updated_at
    }
    
    product_attributes {
        ObjectId _id PK
        ObjectId product_id FK
        string attribute_name
        string attribute_value
        string attribute_type
    }
```

**Indexes:**
- `{ sku: 1 }` unique
- `{ slug: 1 }` unique
- `{ category_id: 1, is_active: 1 }`
- `{ brand_id: 1 }`
- `{ tags: 1 }`
- `{ is_featured: 1, is_active: 1 }`
- `{ price: 1 }`
- `{ created_at: -1 }`
- Text index on `{ name: "text", description: "text", tags: "text" }`

---

## 3. Search Service (Elasticsearch)

**Index Structure** (Not traditional ER diagram)

```json
{
  "mappings": {
    "properties": {
      "product_id": { "type": "long" },
      "sku": { "type": "keyword" },
      "name": {
        "type": "text",
        "analyzer": "standard",
        "fields": {
          "keyword": { "type": "keyword" },
          "autocomplete": {
            "type": "text",
            "analyzer": "autocomplete"
          }
        }
      },
      "description": { "type": "text" },
      "category": {
        "type": "text",
        "fields": { "keyword": { "type": "keyword" } }
      },
      "brand": {
        "type": "text",
        "fields": { "keyword": { "type": "keyword" } }
      },
      "price": { "type": "double" },
      "rating": { "type": "float" },
      "review_count": { "type": "integer" },
      "tags": { "type": "keyword" },
      "in_stock": { "type": "boolean" },
      "images": { "type": "keyword" },
      "created_at": { "type": "date" },
      "popularity_score": { "type": "float" }
    }
  },
  "settings": {
    "analysis": {
      "analyzer": {
        "autocomplete": {
          "tokenizer": "autocomplete",
          "filter": ["lowercase"]
        }
      },
      "tokenizer": {
        "autocomplete": {
          "type": "edge_ngram",
          "min_gram": 2,
          "max_gram": 10,
          "token_chars": ["letter", "digit"]
        }
      }
    }
  }
}
```

---

## 4. Cart Service (MySQL + Redis)

### MySQL Schema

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

### Redis Cache Structure

```
Key Pattern: cart:{cart_id}
Value: JSON serialized cart object

Key Pattern: cart:user:{user_id}
Value: cart_id reference

Key Pattern: cart:session:{session_id}
Value: cart_id reference

TTL: 30 days for inactive carts
```

**Indexes:**
- `idx_carts_user_id` on carts(user_id)
- `idx_carts_session_id` on carts(session_id)
- `idx_carts_status` on carts(status, updated_at)
- `idx_cart_items_cart_id` on cart_items(cart_id)

---

## 5. Order Service (MySQL)

```mermaid
erDiagram
    orders ||--o{ order_items : contains
    orders ||--|| shipping_addresses : has
    orders ||--o{ order_status_history : tracks
    orders ||--o{ order_events : logs
    
    orders {
        bigint id PK
        string order_number UK "ORD-YYYYMMDD-XXXXX"
        bigint user_id FK
        string cart_id "reference to Cart Service"
        enum status "pending, confirmed, processing, shipped, delivered, cancelled, refunded"
        decimal subtotal
        decimal tax
        decimal shipping_cost
        decimal discount
        decimal total
        string currency
        enum payment_status "pending, authorized, captured, failed, refunded"
        string payment_id "reference to Payment Service"
        enum fulfillment_status "unfulfilled, partial, fulfilled"
        string tracking_number
        string carrier
        text customer_notes
        text internal_notes
        timestamp confirmed_at
        timestamp shipped_at
        timestamp delivered_at
        timestamp cancelled_at
        string cancelled_reason
        timestamp created_at
        timestamp updated_at
    }
    
    order_items {
        bigint id PK
        bigint order_id FK
        bigint product_id
        bigint variant_id
        string sku
        string product_name
        string variant_name
        decimal unit_price
        integer quantity
        decimal subtotal
        decimal tax
        decimal discount
        decimal total
        json attributes
        enum fulfillment_status "pending, fulfilled, cancelled"
        timestamp created_at
    }
    
    shipping_addresses {
        bigint id PK
        bigint order_id FK
        string recipient_name
        string phone
        string email
        string address_line1
        string address_line2
        string city
        string state
        string postal_code
        string country
        decimal latitude
        decimal longitude
        timestamp created_at
    }
    
    order_status_history {
        bigint id PK
        bigint order_id FK
        enum old_status
        enum new_status
        string changed_by
        text notes
        timestamp changed_at
    }
    
    order_events {
        bigint id PK
        bigint order_id FK
        string event_type
        json event_data
        string source
        timestamp occurred_at
    }
```

**Indexes:**
- `idx_orders_user_id` on orders(user_id)
- `idx_orders_status` on orders(status, created_at)
- `idx_orders_payment_status` on orders(payment_status)
- `idx_order_items_order_id` on order_items(order_id)
- `idx_order_items_product_id` on order_items(product_id)
- `idx_order_history_order_id` on order_status_history(order_id)

---

## 6. Payment Service (MySQL)

```mermaid
erDiagram
    payments ||--o{ payment_transactions : has
    payment_methods ||--o{ payments : used_in
    
    payments {
        bigint id PK
        string payment_id UK "PAY-YYYYMMDD-XXXXX"
        bigint user_id FK
        string order_id "reference to Order Service"
        enum payment_method "credit_card, debit_card, paypal, stripe, wallet"
        bigint payment_method_id FK
        decimal amount
        string currency
        enum status "pending, authorized, captured, failed, cancelled, refunded"
        string gateway "stripe, paypal"
        string gateway_payment_id
        string gateway_payment_intent
        json gateway_response
        string failure_reason
        text customer_notes
        timestamp authorized_at
        timestamp captured_at
        timestamp failed_at
        timestamp refunded_at
        timestamp created_at
        timestamp updated_at
    }
    
    payment_transactions {
        bigint id PK
        bigint payment_id FK
        string transaction_id UK
        enum transaction_type "authorize, capture, refund, void"
        decimal amount
        string currency
        enum status "success, failed, pending"
        json gateway_response
        string failure_reason
        timestamp processed_at
        timestamp created_at
    }
    
    payment_methods {
        bigint id PK
        bigint user_id FK
        enum method_type "credit_card, debit_card, paypal, wallet"
        string provider "stripe, paypal"
        string provider_customer_id
        string provider_payment_method_id
        json card_details
        boolean is_default
        timestamp expires_at
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }
```

**Indexes:**
- `idx_payments_user_id` on payments(user_id)
- `idx_payments_order_id` on payments(order_id)
- `idx_payments_status` on payments(status)
- `idx_transactions_payment_id` on payment_transactions(payment_id)
- `idx_payment_methods_user_id` on payment_methods(user_id)

---

## 7. Inventory Service (MongoDB)

```mermaid
erDiagram
    inventory ||--o{ inventory_movements : tracks
    inventory ||--o{ inventory_reservations : has
    inventory ||--|| warehouses : stored_in
    
    inventory {
        ObjectId _id PK
        long product_id
        long variant_id
        ObjectId warehouse_id FK
        integer quantity
        integer reserved_quantity
        integer available_quantity
        integer reorder_point
        integer reorder_quantity
        string bin_location
        boolean track_inventory
        boolean allow_backorder
        date last_stock_check
        date created_at
        date updated_at
    }
    
    inventory_movements {
        ObjectId _id PK
        long product_id
        long variant_id
        ObjectId warehouse_id FK
        enum movement_type "purchase, sale, return, adjustment, transfer, damage, loss"
        integer quantity
        integer quantity_before
        integer quantity_after
        string reference_id
        string reference_type
        string reason
        string performed_by
        date performed_at
    }
    
    inventory_reservations {
        ObjectId _id PK
        string reservation_id UK
        long product_id
        long variant_id
        ObjectId warehouse_id FK
        integer quantity
        string order_id
        enum status "pending, confirmed, cancelled, expired"
        date expires_at
        date created_at
        date updated_at
    }
    
    warehouses {
        ObjectId _id PK
        string code UK
        string name
        object address
        string manager_name
        string phone
        string email
        boolean is_active
        date created_at
        date updated_at
    }
```

**Indexes:**
- `{ product_id: 1, variant_id: 1, warehouse_id: 1 }` unique
- `{ available_quantity: 1 }`
- `{ warehouse_id: 1 }`
- `{ product_id: 1, inventory_movements.performed_at: -1 }`
- `{ reservation_id: 1 }` unique
- `{ order_id: 1 }`
- `{ expires_at: 1, status: 1 }`

---

## 8. Review Service (MongoDB)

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

**Indexes:**
- `{ product_id: 1, created_at: -1 }`
- `{ user_id: 1 }`
- `{ rating: 1 }`
- `{ status: 1 }`
- `{ review_id: 1, user_id: 1 }` unique (for votes)

---

## 9. Notification Service (PostgreSQL)

```mermaid
erDiagram
    notifications ||--o| notification_preferences : configured_by
    notifications {
        bigint id PK
        bigint user_id FK
        string notification_type
        string title
        text message
        json data
        enum channel "in_app, email, sms, push"
        enum status "pending, sent, delivered, failed, read"
        string external_id
        text error_message
        timestamp read_at
        timestamp sent_at
        timestamp delivered_at
        timestamp created_at
    }
    
    notification_preferences {
        bigint id PK
        bigint user_id FK
        string notification_type
        boolean email_enabled
        boolean sms_enabled
        boolean push_enabled
        boolean in_app_enabled
        time quiet_hours_start
        time quiet_hours_end
        integer max_frequency_per_day
        timestamp created_at
        timestamp updated_at
    }
    
    notification_templates {
        bigint id PK
        string template_key UK
        string name
        text subject
        text body_text
        text body_html
        json variables
        string channel
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }
```

**Indexes:**
- `idx_notifications_user_id` on notifications(user_id, created_at)
- `idx_notifications_status` on notifications(status)
- `idx_preferences_user_id` on notification_preferences(user_id)

---

## 10. Analytics & Reporting Service (TimescaleDB / ClickHouse)

```mermaid
erDiagram
    events ||--o{ event_attributes : has
    
    events {
        timestamp event_time PK
        string event_id UK
        string event_type
        bigint user_id
        string session_id
        string page_url
        string referrer
        json user_agent
        string ip_address
        string country
        string city
        json event_data
        timestamp created_at
    }
    
    event_attributes {
        timestamp event_time FK
        string event_id FK
        string attribute_key
        string attribute_value
    }
    
    product_metrics {
        date metric_date PK
        bigint product_id PK
        integer views
        integer add_to_cart
        integer purchases
        decimal revenue
        decimal avg_price
        integer unique_visitors
        decimal conversion_rate
    }
    
    user_metrics {
        date metric_date PK
        bigint user_id PK
        integer sessions
        integer page_views
        integer orders
        decimal revenue
        integer products_viewed
        integer cart_additions
    }
    
    revenue_metrics {
        timestamp hour_timestamp PK
        decimal total_revenue
        integer total_orders
        decimal avg_order_value
        integer unique_customers
        integer new_customers
        integer returning_customers
    }
```

**Indexes (TimescaleDB):**
- Hypertable on events (partitioned by event_time)
- `idx_events_user_id` on events(user_id, event_time DESC)
- `idx_events_type` on events(event_type, event_time DESC)
- `idx_product_metrics_date` on product_metrics(metric_date, product_id)

---

## 11. Recommendation Service (MongoDB)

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

**Indexes:**
- `{ user_id: 1, interaction_date: -1 }`
- `{ product_id: 1, interaction_type: 1 }`
- `{ user_id: 1 }` unique (collaborative_filters)
- `{ product_id: 1 }` unique (product_similarities)
- `{ user_id: 1, recommendation_type: 1, expires_at: 1 }`

---

## 12. Admin Service (MySQL)

```mermaid
erDiagram
    admin_users ||--o{ admin_roles : has
    admin_roles ||--o{ admin_permissions : has
    admin_users ||--o{ admin_activity_logs : generates
    
    admin_users {
        bigint id PK
        string keycloak_id UK
        string username UK
        string email UK
        string first_name
        string last_name
        boolean is_super_admin
        boolean is_active
        timestamp last_login_at
        timestamp created_at
        timestamp updated_at
    }
    
    admin_roles {
        bigint id PK
        string name UK
        string description
        boolean is_system_role
        timestamp created_at
        timestamp updated_at
    }
    
    admin_permissions {
        bigint id PK
        bigint role_id FK
        string resource
        string action
        json constraints
        timestamp created_at
    }
    
    admin_activity_logs {
        bigint id PK
        bigint admin_user_id FK
        string action
        string resource_type
        string resource_id
        json changes
        string ip_address
        string user_agent
        timestamp created_at
    }
    
    admin_user_roles {
        bigint admin_user_id FK
        bigint role_id FK
        timestamp assigned_at
    }
```

**Indexes:**
- `idx_admin_users_keycloak_id` on admin_users(keycloak_id)
- `idx_admin_permissions_role_id` on admin_permissions(role_id)
- `idx_admin_logs_user_id` on admin_activity_logs(admin_user_id, created_at)
- `idx_admin_user_roles` on admin_user_roles(admin_user_id, role_id)

---

## Database Summary

| Service | Database | Storage Engine | Justification |
|---------|----------|----------------|---------------|
| User | MySQL | InnoDB | ACID transactions for user data |
| Product | MongoDB | WiredTiger | Flexible schema for product variants |
| Search | Elasticsearch | Lucene | Full-text search optimization |
| Cart | MySQL + Redis | InnoDB + In-memory | Hot data in Redis, persistence in MySQL |
| Order | MySQL | InnoDB | ACID for transactional integrity |
| Payment | MySQL | InnoDB | ACID for financial data |
| Inventory | MongoDB | WiredTiger | High write throughput for stock updates |
| Review | MongoDB | WiredTiger | Document-oriented user content |
| Notification | PostgreSQL | MVCC | Queue-like operations with JSONB |
| Analytics | TimescaleDB | Columnar | Time-series data optimization |
| Recommendation | MongoDB | WiredTiger | Graph-like relationships |
| Admin | MySQL | InnoDB | Structured permissions model |

---

This completes all ER diagrams for the e-commerce microservices platform!
