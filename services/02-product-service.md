# Product Service - Complete Documentation

## Table of Contents
1. [Service Overview](#service-overview)
2. [Database Design](#database-design)
3. [Database ER DIAGRAM](#database-er-diagram)
4. [API Endpoints](#api-endpoints)
5. [System Flows](#system-flows)
6. [Inter-Service Communication](#inter-service-communication)
7. [Error Handling](#error-handling)
8. [Performance Considerations](#performance-considerations)

---

## Service Overview

**Service Name**: Product Service  
**Technology**: Laravel (PHP 8.2+)  
**Primary Database**: MongoDB 6.0+  
**Search Engine**: Elasticsearch 8.0+  
**Cache**: Redis  
**Purpose**: Product catalog management with flexible schema  
**Port**: 3001  
**Repository**: `product-service/`

### Key Features
- ✅ Product catalog management
- ✅ Product variants (color, size, storage, etc.)
- ✅ Category hierarchy (multi-level)
- ✅ Brand management
- ✅ Image management with CDN
- ✅ SEO metadata optimization
- ✅ Price management & sales
- ✅ Inventory integration
- ✅ Full-text search (Elasticsearch)
- ✅ Product recommendations

### Architecture Strategy

#### Why MongoDB?
- **Flexible Schema**: Products have varying attributes (electronics vs clothing)
- **Nested Documents**: Product variants, images, attributes in single document
- **Horizontal Scalability**: Native sharding support
- **JSON-like Documents**: Natural fit for REST API responses
- **High Read Performance**: Optimized for read-heavy catalog operations

#### Why Laravel?
- **Rapid Development**: Eloquent ORM, built-in features
- **MongoDB Integration**: Laravel MongoDB package (jenssegers/mongodb)
- **API Development**: Laravel Sanctum for API authentication
- **Caching**: Built-in Redis support
- **Queue Management**: Background jobs for image processing

---

## Database Design

### MongoDB Collections

#### 1. `products` Collection
**Purpose**: Main product catalog with all product details

```javascript
{
  _id: ObjectId("507f1f77bcf86cd799439011"),
  
  // Basic Information
  sku: "LAPTOP-DELL-XPS15-2024",
  name: "Dell XPS 15 9530 Laptop",
  slug: "dell-xps-15-9530-laptop",
  description: "Powerful 15-inch laptop with Intel Core i7",
  short_description: "Professional laptop for creators",
  
  // Category & Classification
  category_ids: [
    ObjectId("507f1f77bcf86cd799439012"),  // Electronics
    ObjectId("507f1f77bcf86cd799439013")   // Laptops
  ],
  category_path: ["Electronics", "Computers", "Laptops"],
  
  // Brand & Manufacturer
  brand: "Dell",
  manufacturer: "Dell Inc.",
  model_number: "XPS9530-I7-32GB",
  
  // Pricing
  price: {
    regular: 1899.99,
    sale: 1699.99,
    currency: "USD",
    cost: 1200.00,          // For profit calculation
    msrp: 1999.99           // Manufacturer suggested retail price
  },
  
  // Inventory (synced from Inventory Service)
  inventory: {
    stock_quantity: 50,
    reserved_quantity: 5,
    available_quantity: 45,  // stock - reserved
    low_stock_threshold: 10,
    in_stock: true,
    backorder_allowed: false,
    preorder_available: false,
    preorder_release_date: null
  },
  
  // Product Attributes (flexible JSON)
  attributes: {
    processor: "Intel Core i7-13700H",
    ram: "32GB DDR5",
    storage: "1TB NVMe SSD",
    display: "15.6\" 4K OLED Touch",
    graphics: "NVIDIA RTX 4060",
    weight: "4.2 lbs",
    dimensions: "13.6 x 9.1 x 0.7 inches",
    battery_life: "Up to 10 hours",
    warranty: "1 year"
  },
  
  // Product Images
  images: [
    {
      url: "https://cdn.example.com/products/dell-xps-15-main.jpg",
      alt: "Dell XPS 15 Front View",
      type: "main",
      position: 0,
      width: 1920,
      height: 1080
    },
    {
      url: "https://cdn.example.com/products/dell-xps-15-side.jpg",
      alt: "Dell XPS 15 Side View",
      type: "gallery",
      position: 1,
      width: 1920,
      height: 1080
    }
  ],
  
  // SEO
  seo: {
    meta_title: "Dell XPS 15 9530 Laptop - High Performance",
    meta_description: "Buy Dell XPS 15 with Intel i7, 32GB RAM, RTX 4060",
    meta_keywords: ["dell xps", "laptop", "gaming", "creator"],
    canonical_url: "https://example.com/products/dell-xps-15-9530-laptop"
  },
  
  // Product Variants (if applicable)
  has_variants: true,
  variant_options: ["color", "storage"],
  variants: [
    {
      _id: ObjectId("507f1f77bcf86cd799439014"),
      sku: "LAPTOP-DELL-XPS15-512GB-SILVER",
      attributes: {
        color: "Silver",
        storage: "512GB"
      },
      price: 1599.99,
      stock_quantity: 20,
      image_url: "https://cdn.example.com/variants/xps-silver.jpg"
    },
    {
      _id: ObjectId("507f1f77bcf86cd799439015"),
      sku: "LAPTOP-DELL-XPS15-1TB-SILVER",
      attributes: {
        color: "Silver",
        storage: "1TB"
      },
      price: 1899.99,
      stock_quantity: 30,
      image_url: "https://cdn.example.com/variants/xps-silver-1tb.jpg"
    }
  ],
  
  // Shipping
  shipping: {
    weight: 4.2,          // in lbs
    weight_unit: "lbs",
    length: 13.6,         // in inches
    width: 9.1,
    height: 0.7,
    dimension_unit: "inches",
    free_shipping: true,
    shipping_class: "standard"
  },
  
  // Reviews & Ratings (aggregated from Review Service)
  reviews: {
    average_rating: 4.7,
    total_reviews: 1523,
    rating_distribution: {
      "5": 1200,
      "4": 250,
      "3": 50,
      "2": 15,
      "1": 8
    },
    last_updated: ISODate("2024-01-15T10:30:00Z")
  },
  
  // Product Status & Visibility
  status: "active",          // active, draft, archived, out_of_stock
  visibility: "visible",     // visible, hidden, catalog_only
  featured: true,
  is_bestseller: true,
  is_new_arrival: false,
  publish_date: ISODate("2024-01-01T00:00:00Z"),
  
  // Related Products
  related_product_ids: [
    ObjectId("507f1f77bcf86cd799439016"),
    ObjectId("507f1f77bcf86cd799439017")
  ],
  cross_sell_product_ids: [
    ObjectId("507f1f77bcf86cd799439018")
  ],
  upsell_product_ids: [
    ObjectId("507f1f77bcf86cd799439019")
  ],
  
  // Tags & Labels
  tags: ["laptop", "gaming", "creator", "dell", "high-performance"],
  labels: ["Sale", "Free Shipping", "Limited Stock"],
  
  // Analytics
  analytics: {
    view_count: 15234,
    purchase_count: 456,
    cart_add_count: 890,
    wishlist_count: 234,
    conversion_rate: 0.029,     // 2.9%
    last_purchased_at: ISODate("2024-01-15T14:22:00Z")
  },
  
  // Audit Fields
  created_by: "admin_user_123",
  updated_by: "admin_user_123",
  created_at: ISODate("2024-01-01T00:00:00Z"),
  updated_at: ISODate("2024-01-15T10:30:00Z"),
  deleted_at: null            // Soft delete
}
```

## Database Er diagram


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
---

### Indexes for `products` Collection

```javascript
// Unique index on SKU
db.products.createIndex({ sku: 1 }, { unique: true });

// Text search index for full-text search
db.products.createIndex(
  { 
    name: "text", 
    description: "text", 
    "seo.meta_keywords": "text",
    brand: "text"
  },
  { 
    name: "idx_text_search",
    weights: { 
      name: 10, 
      brand: 5,
      description: 2,
      "seo.meta_keywords": 3
    }
  }
);

// Category lookup
db.products.createIndex({ category_ids: 1 });

// Price range queries
db.products.createIndex({ "price.sale": 1 });
db.products.createIndex({ "price.regular": 1 });

// Stock availability
db.products.createIndex({ "inventory.in_stock": 1, "inventory.available_quantity": 1 });

// Featured & bestseller products
db.products.createIndex({ featured: 1, created_at: -1 });
db.products.createIndex({ is_bestseller: 1, "analytics.purchase_count": -1 });

// Status and visibility
db.products.createIndex({ status: 1, visibility: 1 });

// Slug for URL lookup
db.products.createIndex({ slug: 1 }, { unique: true });

// Brand filtering
db.products.createIndex({ brand: 1 });

// Recent products
db.products.createIndex({ created_at: -1 });

// Soft delete
db.products.createIndex({ deleted_at: 1 });

// Compound index for common queries
db.products.createIndex({ 
  status: 1, 
  visibility: 1, 
  "inventory.in_stock": 1,
  "price.sale": 1 
});
```

---

#### 2. `categories` Collection
**Purpose**: Product category hierarchy

```javascript
{
  _id: ObjectId("507f1f77bcf86cd799439012"),
  
  // Category Information
  name: "Laptops",
  slug: "laptops",
  description: "Browse our collection of laptops",
  
  // Hierarchy
  parent_id: ObjectId("507f1f77bcf86cd799439020"), // Electronics
  level: 2,                    // 0=root, 1=main, 2=sub, 3=sub-sub
  path: "electronics/computers/laptops",
  full_path_ids: [
    ObjectId("507f1f77bcf86cd799439020"),  // Electronics
    ObjectId("507f1f77bcf86cd799439021"),  // Computers
    ObjectId("507f1f77bcf86cd799439012")   // Laptops
  ],
  
  // Display
  image_url: "https://cdn.example.com/categories/laptops.jpg",
  icon: "laptop-icon",
  banner_url: "https://cdn.example.com/banners/laptops-banner.jpg",
  color: "#0066CC",
  
  // SEO
  seo: {
    meta_title: "Buy Laptops Online - Best Deals",
    meta_description: "Shop laptops from top brands like Dell, HP, Lenovo",
    meta_keywords: ["laptops", "notebooks", "computers"]
  },
  
  // Product Count (cached)
  product_count: 1245,
  active_product_count: 1100,
  
  // Display Order
  position: 3,
  is_active: true,
  is_featured: true,
  show_in_menu: true,
  
  // Audit Fields
  created_at: ISODate("2024-01-01T00:00:00Z"),
  updated_at: ISODate("2024-01-10T00:00:00Z"),
  deleted_at: null
}
```

### Indexes for `categories` Collection

```javascript
db.categories.createIndex({ slug: 1 }, { unique: true });
db.categories.createIndex({ parent_id: 1 });
db.categories.createIndex({ level: 1, position: 1 });
db.categories.createIndex({ is_active: 1, show_in_menu: 1 });
db.categories.createIndex({ full_path_ids: 1 });
db.categories.createIndex({ deleted_at: 1 });
```

---

#### 3. `brands` Collection
**Purpose**: Brand management for filtering and SEO

```javascript
{
  _id: ObjectId("507f1f77bcf86cd799439040"),
  
  // Brand Information
  name: "Dell",
  slug: "dell",
  description: "Dell Technologies - Computer hardware manufacturer",
  
  // Media
  logo_url: "https://cdn.example.com/brands/dell-logo.png",
  banner_url: "https://cdn.example.com/brands/dell-banner.jpg",
  
  // SEO
  seo: {
    meta_title: "Dell Computers & Laptops - Buy Online",
    meta_description: "Shop Dell laptops, desktops, and accessories",
    meta_keywords: ["dell", "computers", "laptops"]
  },
  
  // Stats (cached)
  product_count: 456,
  average_rating: 4.5,
  
  // Display
  is_featured: true,
  position: 5,
  
  // Contact
  website: "https://www.dell.com",
  support_email: "support@dell.com",
  
  // Audit
  created_at: ISODate("2024-01-01T00:00:00Z"),
  updated_at: ISODate("2024-01-10T00:00:00Z")
}
```

### Indexes for `brands` Collection

```javascript
db.brands.createIndex({ slug: 1 }, { unique: true });
db.brands.createIndex({ name: 1 });
db.brands.createIndex({ is_featured: 1, position: 1 });
```

---

#### 4. `outbox_events` Collection
**Purpose**: Transactional outbox pattern for event publishing

```javascript
{
  _id: ObjectId("507f1f77bcf86cd799439050"),
  
  // Event Identification
  aggregate_type: "product",
  aggregate_id: ObjectId("507f1f77bcf86cd799439011"),
  event_type: "product.created",
  
  // Event Payload
  payload: {
    product_id: "507f1f77bcf86cd799439011",
    sku: "LAPTOP-DELL-XPS15-2024",
    name: "Dell XPS 15 9530 Laptop",
    price: 1699.99,
    category_ids: ["507f1f77bcf86cd799439012"],
    status: "active"
  },
  
  // Publishing Status
  status: "pending",         // pending, processing, published, failed
  published_at: null,
  retry_count: 0,
  error_message: null,
  
  // Idempotency
  idempotency_key: "product-created-507f1f77bcf86cd799439011",
  
  // Timestamp
  created_at: ISODate("2024-01-15T10:30:00Z")
}
```

### Indexes for `outbox_events` Collection

```javascript
db.outbox_events.createIndex({ status: 1, created_at: 1 });
db.outbox_events.createIndex({ aggregate_type: 1, aggregate_id: 1 });
db.outbox_events.createIndex({ event_type: 1 });
db.outbox_events.createIndex({ idempotency_key: 1 }, { unique: true });
db.outbox_events.createIndex({ created_at: 1 }, { expireAfterSeconds: 2592000 }); // 30 days TTL
```

---

### Elasticsearch Index Schema

#### Product Index Mapping

```json
{
  "settings": {
    "number_of_shards": 3,
    "number_of_replicas": 2,
    "analysis": {
      "analyzer": {
        "product_analyzer": {
          "type": "custom",
          "tokenizer": "standard",
          "filter": ["lowercase", "asciifolding", "product_synonym", "snowball"]
        }
      },
      "filter": {
        "product_synonym": {
          "type": "synonym",
          "synonyms": [
            "laptop, notebook, portable computer",
            "phone, mobile, smartphone",
            "tv, television"
          ]
        }
      }
    }
  },
  "mappings": {
    "properties": {
      "product_id": { "type": "keyword" },
      "sku": { "type": "keyword" },
      "name": { 
        "type": "text", 
        "analyzer": "product_analyzer",
        "fields": {
          "keyword": { "type": "keyword" },
          "suggest": { "type": "completion" }
        }
      },
      "description": { 
        "type": "text", 
        "analyzer": "product_analyzer" 
      },
      "brand": { 
        "type": "keyword",
        "fields": {
          "text": { "type": "text" }
        }
      },
      "categories": {
        "type": "nested",
        "properties": {
          "id": { "type": "keyword" },
          "name": { "type": "keyword" },
          "path": { "type": "keyword" }
        }
      },
      "price": {
        "type": "object",
        "properties": {
          "regular": { "type": "float" },
          "sale": { "type": "float" }
        }
      },
      "in_stock": { "type": "boolean" },
      "stock_quantity": { "type": "integer" },
      "rating": { "type": "float" },
      "review_count": { "type": "integer" },
      "attributes": { "type": "object", "enabled": false },
      "tags": { "type": "keyword" },
      "created_at": { "type": "date" },
      "updated_at": { "type": "date" }
    }
  }
}
```

---

## API Endpoints

### Base Path: `/api/v1/products`

#### 1. List Products

```http
GET /api/v1/products?category=electronics&page=1&limit=20&sort=price_asc&filters[brand]=Sony,Samsung&filters[price_min]=100&filters[price_max]=500
Authorization: Bearer <token> (optional for public)
```

**Query Parameters**:
- `category` (string) - Filter by category slug
- `page` (int, default: 1) - Page number
- `limit` (int, default: 20, max: 100) - Items per page
- `sort` (string) - `price_asc`, `price_desc`, `rating`, `newest`, `popular`
- `filters[brand]` (string) - Comma-separated brands
- `filters[price_min]` (decimal) - Minimum price
- `filters[price_max]` (decimal) - Maximum price
- `filters[rating_min]` (decimal) - Minimum rating
- `filters[in_stock]` (boolean) - Only in-stock products

**Response**: `200 OK`
```json
{
  "success": true,
  "data": [
    {
      "id": "507f1f77bcf86cd799439011",
      "name": "Dell XPS 15 Laptop",
      "slug": "dell-xps-15-9530-laptop",
      "sku": "LAPTOP-DELL-XPS15-2024",
      "category": "Laptops",
      "brand": "Dell",
      "price": {
        "regular": 1899.99,
        "sale": 1699.99,
        "currency": "USD"
      },
      "discount_percentage": 10.53,
      "images": [
        {
          "url": "https://cdn.example.com/products/dell-xps-main.jpg",
          "alt": "Dell XPS 15",
          "is_primary": true
        }
      ],
      "rating": 4.7,
      "review_count": 1523,
      "in_stock": true,
      "stock_quantity": 45,
      "featured": true,
      "is_bestseller": true,
      "tags": ["laptop", "gaming", "creator"],
      "created_at": "2024-01-01T00:00:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 450,
    "pages": 23,
    "has_more": true
  },
  "filters_applied": {
    "category": "electronics",
    "brand": ["Sony", "Samsung"],
    "price_range": [100, 500]
  }
}
```

---

#### 2. Get Product by ID

```http
GET /api/v1/products/{product_id}
Authorization: Bearer <token> (optional)
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "id": "507f1f77bcf86cd799439011",
    "name": "Dell XPS 15 9530 Laptop",
    "slug": "dell-xps-15-9530-laptop",
    "sku": "LAPTOP-DELL-XPS15-2024",
    "description": "Powerful 15-inch laptop with Intel Core i7...",
    "short_description": "Professional laptop for creators",
    "category": {
      "id": "507f1f77bcf86cd799439012",
      "name": "Laptops",
      "slug": "laptops",
      "path": "electronics/computers/laptops"
    },
    "brand": "Dell",
    "manufacturer": "Dell Inc.",
    "model_number": "XPS9530-I7-32GB",
    "price": {
      "regular": 1899.99,
      "sale": 1699.99,
      "currency": "USD",
      "msrp": 1999.99
    },
    "discount_percentage": 10.53,
    "images": [
      {
        "url": "https://cdn.example.com/products/dell-xps-15-main.jpg",
        "alt": "Dell XPS 15 Front View",
        "type": "main",
        "position": 0
      },
      {
        "url": "https://cdn.example.com/products/dell-xps-15-side.jpg",
        "alt": "Dell XPS 15 Side View",
        "type": "gallery",
        "position": 1
      }
    ],
    "variants": [
      {
        "id": "507f1f77bcf86cd799439014",
        "sku": "LAPTOP-DELL-XPS15-512GB-SILVER",
        "attributes": {
          "color": "Silver",
          "storage": "512GB"
        },
        "price": 1599.99,
        "stock_quantity": 20,
        "image_url": "https://cdn.example.com/variants/xps-silver.jpg"
      }
    ],
    "attributes": {
      "processor": "Intel Core i7-13700H",
      "ram": "32GB DDR5",
      "storage": "1TB NVMe SSD",
      "display": "15.6\" 4K OLED Touch",
      "graphics": "NVIDIA RTX 4060",
      "weight": "4.2 lbs",
      "warranty": "1 year"
    },
    "inventory": {
      "in_stock": true,
      "stock_quantity": 50,
      "available_quantity": 45,
      "low_stock_threshold": 10
    },
    "shipping": {
      "weight": 4.2,
      "free_shipping": true,
      "shipping_class": "standard"
    },
    "reviews": {
      "average_rating": 4.7,
      "total_reviews": 1523,
      "rating_distribution": {
        "5": 1200,
        "4": 250,
        "3": 50,
        "2": 15,
        "1": 8
      }
    },
    "related_products": [
      {
        "id": "507f1f77bcf86cd799439016",
        "name": "Dell USB-C Adapter",
        "price": 79.99,
        "image": "..."
      }
    ],
    "tags": ["laptop", "gaming", "creator", "dell"],
    "labels": ["Sale", "Free Shipping"],
    "seo": {
      "meta_title": "Dell XPS 15 9530 Laptop - High Performance",
      "meta_description": "Buy Dell XPS 15 with Intel i7, 32GB RAM, RTX 4060",
      "meta_keywords": ["dell xps", "laptop", "gaming"],
      "canonical_url": "https://example.com/products/dell-xps-15-9530-laptop"
    },
    "status": "active",
    "featured": true,
    "is_bestseller": true,
    "created_at": "2024-01-01T00:00:00Z",
    "updated_at": "2024-01-15T10:30:00Z"
  }
}
```

---

#### 3. Get Product by Slug

```http
GET /api/v1/products/slug/{slug}
Authorization: Bearer <token> (optional)
```

**Response**: Same as Get Product by ID

---

#### 4. Get Product Variants

```http
GET /api/v1/products/{product_id}/variants
Authorization: Bearer <token> (optional)
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": [
    {
      "id": "507f1f77bcf86cd799439014",
      "product_id": "507f1f77bcf86cd799439011",
      "sku": "LAPTOP-DELL-XPS15-512GB-SILVER",
      "attributes": {
        "color": "Silver",
        "storage": "512GB"
      },
      "price": 1599.99,
      "stock_quantity": 20,
      "image_url": "https://cdn.example.com/variants/xps-silver.jpg",
      "in_stock": true
    }
  ]
}
```

---

#### 5. Create Product (Admin)

```http
POST /api/v1/products
Authorization: Bearer <admin_token>
Content-Type: application/json

{
  "sku": "LAPTOP-DELL-XPS15-2024",
  "name": "Dell XPS 15 9530 Laptop",
  "slug": "dell-xps-15-9530-laptop",
  "description": "Powerful 15-inch laptop...",
  "short_description": "Professional laptop",
  "category_ids": ["507f1f77bcf86cd799439012"],
  "brand": "Dell",
  "manufacturer": "Dell Inc.",
  "price": {
    "regular": 1899.99,
    "sale": 1699.99,
    "currency": "USD"
  },
  "attributes": {
    "processor": "Intel Core i7",
    "ram": "32GB"
  },
  "images": [
    {
      "url": "https://cdn.example.com/products/dell-xps.jpg",
      "alt": "Dell XPS 15",
      "type": "main",
      "position": 0
    }
  ],
  "tags": ["laptop", "gaming"],
  "status": "active",
  "visibility": "visible"
}
```

**Response**: `201 Created`
```json
{
  "success": true,
  "data": {
    "id": "507f1f77bcf86cd799439011",
    "sku": "LAPTOP-DELL-XPS15-2024",
    "name": "Dell XPS 15 9530 Laptop",
    "slug": "dell-xps-15-9530-laptop",
    "created_at": "2026-01-10T10:30:00Z"
  },
  "message": "Product created successfully"
}
```

---

#### 6. Update Product (Admin)

```http
PATCH /api/v1/products/{product_id}
Authorization: Bearer <admin_token>
Content-Type: application/json

{
  "price": {
    "regular": 1899.99,
    "sale": 1599.99
  },
  "featured": true
}
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "id": "507f1f77bcf86cd799439011",
    "price": {
      "regular": 1899.99,
      "sale": 1599.99
    },
    "updated_at": "2026-01-10T10:35:00Z"
  },
  "message": "Product updated successfully"
}
```

---

#### 7. Delete Product (Admin)

```http
DELETE /api/v1/products/{product_id}
Authorization: Bearer <admin_token>
```

**Response**: `204 No Content`

**Process**:
- Soft delete (set `deleted_at` timestamp)
- Publish `product.deleted` event
- Remove from Elasticsearch index

---

#### 8. Get Categories

```http
GET /api/v1/products/categories?level=1&parent_id=null
```

**Query Parameters**:
- `level` (int) - Filter by hierarchy level
- `parent_id` (string) - Filter by parent category
- `show_in_menu` (boolean) - Only menu categories

**Response**: `200 OK`
```json
{
  "success": true,
  "data": [
    {
      "id": "507f1f77bcf86cd799439012",
      "name": "Electronics",
      "slug": "electronics",
      "parent_id": null,
      "level": 1,
      "path": "electronics",
      "image_url": "https://cdn.example.com/categories/electronics.jpg",
      "product_count": 1245,
      "position": 1,
      "is_featured": true,
      "children": [
        {
          "id": "507f1f77bcf86cd799439013",
          "name": "Laptops",
          "slug": "laptops",
          "parent_id": "507f1f77bcf86cd799439012",
          "level": 2,
          "product_count": 450
        }
      ]
    }
  ]
}
```

---

#### 9. Get Category by Slug

```http
GET /api/v1/products/categories/{slug}
```

**Response**: `200 OK`

---

#### 10. Get Brands

```http
GET /api/v1/products/brands?featured=true
```

**Query Parameters**:
- `featured` (boolean) - Only featured brands
- `letter` (string) - Filter by first letter

**Response**: `200 OK`
```json
{
  "success": true,
  "data": [
    {
      "id": "507f1f77bcf86cd799439040",
      "name": "Dell",
      "slug": "dell",
      "logo_url": "https://cdn.example.com/brands/dell-logo.png",
      "product_count": 456,
      "average_rating": 4.5,
      "is_featured": true
    }
  ]
}
```

---

#### 11. Get Brand by Slug

```http
GET /api/v1/products/brands/{slug}
```

**Response**: `200 OK`

---

#### 12. Get Featured Products

```http
GET /api/v1/products/featured?limit=10
```

**Response**: `200 OK`

---

#### 13. Get Bestsellers

```http
GET /api/v1/products/bestsellers?limit=10
```

**Response**: `200 OK`

---

#### 14. Get New Arrivals

```http
GET /api/v1/products/new-arrivals?limit=10
```

**Response**: `200 OK`

---

#### 15. Get Related Products

```http
GET /api/v1/products/{product_id}/related?limit=5
```

**Response**: `200 OK`

---

## System Flows

### 1. Create Product Flow (Admin)

```mermaid
sequenceDiagram
    actor Admin
    participant Frontend
    participant Gateway
    participant ProductSvc as Product Service
    participant MongoDB
    participant Elasticsearch
    participant Kafka
    participant InventorySvc as Inventory Service

    Admin->>Frontend: Fill product form
    Frontend->>Gateway: POST /api/v1/products
    Gateway->>Gateway: Validate admin JWT
    Gateway->>ProductSvc: Forward request
    
    ProductSvc->>ProductSvc: Validate product data
    ProductSvc->>ProductSvc: Generate slug from name
    ProductSvc->>ProductSvc: Optimize images (async job)
    
    ProductSvc->>MongoDB: BEGIN SESSION
    ProductSvc->>MongoDB: db.products.insertOne()
    ProductSvc->>MongoDB: db.outbox_events.insertOne()
    ProductSvc->>MongoDB: COMMIT SESSION
    
    ProductSvc-->>Gateway: 201 Created {product}
    Gateway-->>Frontend: Success
    
    ProductSvc->>Elasticsearch: Index product document
    ProductSvc->>Kafka: Publish product.created event
    
    Kafka->>InventorySvc: Consume product.created
    InventorySvc->>InventorySvc: Create inventory record
    
    Frontend->>Admin: Show success message
```

---

### 2. Get Product Details Flow

```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant Gateway
    participant ProductSvc as Product Service
    participant Redis
    participant MongoDB
    participant InventorySvc as Inventory Service

    User->>Frontend: Click on product
    Frontend->>Gateway: GET /api/v1/products/{id}
    Gateway->>ProductSvc: Forward request
    
    ProductSvc->>Redis: GET cache:product:{id}
    
    alt Cache Hit
        Redis-->>ProductSvc: Cached product data
    else Cache Miss
        ProductSvc->>MongoDB: db.products.findOne({_id})
        MongoDB-->>ProductSvc: Product document
        
        ProductSvc->>InventorySvc: GET /api/v1/inventory/{product_id}
        InventorySvc-->>ProductSvc: Real-time stock data
        
        ProductSvc->>ProductSvc: Merge product + inventory
        ProductSvc->>Redis: SET cache:product:{id} (TTL: 1 hour)
    end
    
    ProductSvc->>ProductSvc: Track view (async)
    
    ProductSvc-->>Gateway: 200 OK {product}
    Gateway-->>Frontend: Product data
    Frontend->>User: Display product page
```

---

### 3. Product Search Flow

```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant Gateway
    participant ProductSvc as Product Service
    participant Elasticsearch
    participant Redis

    User->>Frontend: Enter search query "laptop"
    Frontend->>Gateway: GET /api/v1/search?q=laptop
    Gateway->>ProductSvc: Forward search request
    
    ProductSvc->>Redis: GET cache:search:laptop
    
    alt Cache Hit
        Redis-->>ProductSvc: Cached results
    else Cache Miss
        ProductSvc->>Elasticsearch: Search query with filters
        Elasticsearch-->>ProductSvc: Search results with scores
        
        ProductSvc->>ProductSvc: Enrich with product data
        ProductSvc->>Redis: SET cache:search:laptop (TTL: 15 min)
    end
    
    ProductSvc-->>Gateway: 200 OK {results, facets}
    Gateway-->>Frontend: Search results
    Frontend->>User: Display search results
```

---

### 4. Update Product Price Flow

```mermaid
sequenceDiagram
    actor Admin
    participant Frontend
    participant Gateway
    participant ProductSvc as Product Service
    participant MongoDB
    participant Redis
    participant Kafka
    participant UserSvc as User Service

    Admin->>Frontend: Update product price
    Frontend->>Gateway: PATCH /api/v1/products/{id}
    Gateway->>ProductSvc: Forward update
    
    ProductSvc->>MongoDB: db.products.updateOne({price})
    ProductSvc->>MongoDB: db.outbox_events.insertOne()
    
    ProductSvc->>Redis: DEL cache:product:{id}
    ProductSvc->>Elasticsearch: Update price in index
    
    ProductSvc-->>Gateway: 200 OK
    
    ProductSvc->>Kafka: Publish product.price_changed event
    
    Kafka->>UserSvc: Consume price change
    UserSvc->>UserSvc: Check wishlist price alerts
    UserSvc->>Kafka: Publish wishlist.price_drop events
```

---

### 5. Product Recommendation Flow

```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant ProductSvc as Product Service
    participant MongoDB
    participant Redis
    participant RecommendationSvc as Recommendation Service

    Frontend->>ProductSvc: GET /api/v1/products/{id}/related
    
    ProductSvc->>Redis: GET cache:related:{id}
    
    alt Cache Hit
        Redis-->>ProductSvc: Cached recommendations
    else Cache Miss
        ProductSvc->>MongoDB: Get product details
        
        ProductSvc->>RecommendationSvc: GET recommendations
        RecommendationSvc-->>ProductSvc: Product IDs
        
        ProductSvc->>MongoDB: Batch fetch products
        ProductSvc->>Redis: SET cache:related:{id} (TTL: 1 hour)
    end
    
    ProductSvc-->>Frontend: Related products
    Frontend->>User: Display recommendations
```

---

## Inter-Service Communication

### Services Called by Product Service

1. **Inventory Service**
   - **Purpose**: Real-time stock availability
   - **Endpoint**: `GET /api/v1/inventory/{product_id}`
   - **Protocol**: REST (sync)

2. **Review Service**
   - **Purpose**: Aggregate product ratings
   - **Endpoint**: `GET /api/v1/reviews/product/{product_id}/summary`
   - **Protocol**: REST (sync)

3. **Recommendation Service**
   - **Purpose**: AI-based product recommendations
   - **Endpoint**: `POST /api/v1/recommendations/similar`
   - **Protocol**: REST (sync)

4. **MinIO/S3**
   - **Purpose**: Image storage and CDN
   - **Protocol**: S3 API

### Services That Call Product Service

1. **Cart Service**
   - **Purpose**: Validate product exists, fetch details
   - **Endpoint**: `GET /api/v1/products/{id}`
   - **Protocol**: REST (sync)

2. **Order Service**
   - **Purpose**: Fetch product details for order
   - **Endpoint**: `GET /api/v1/products/{id}`
   - **Protocol**: REST (sync)

3. **User Service**
   - **Purpose**: Wishlist product details
   - **Endpoint**: `GET /api/v1/products/{id}`
   - **Protocol**: REST (sync)

4. **Search Service**
   - **Purpose**: Full-text search
   - **Endpoint**: Elasticsearch queries (internal)

### Event Publishing

Product Service publishes these events to Kafka:

- `product.created`
- `product.updated`
- `product.deleted`
- `product.price_changed`
- `product.stock_changed`
- `product.viewed`
- `product.added_to_cart`

**Example Event**:
```json
{
  "event_type": "product.price_changed",
  "timestamp": "2026-01-10T10:30:00Z",
  "data": {
    "product_id": "507f1f77bcf86cd799439011",
    "sku": "LAPTOP-DELL-XPS15-2024",
    "old_price": 1699.99,
    "new_price": 1599.99,
    "discount_percentage": 5.88
  }
}
```

### Event Consumption

Product Service consumes these events from Kafka:

- `inventory.stock_updated` → Update product stock cache
- `review.created` → Update product rating
- `order.completed` → Increment purchase count

---

## Error Handling

### Error Response Format

```json
{
  "success": false,
  "error": {
    "code": "PRODUCT_NOT_FOUND",
    "message": "Product with given ID does not exist",
    "details": {
      "product_id": "507f1f77bcf86cd799439011"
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
| `PRODUCT_ALREADY_EXISTS` | 409 | SKU already exists |
| `INVALID_SKU` | 422 | Invalid SKU format |
| `INVALID_CATEGORY` | 422 | Category does not exist |
| `INVALID_BRAND` | 422 | Brand does not exist |
| `INVALID_PRICE` | 422 | Price must be positive |
| `SLUG_ALREADY_EXISTS` | 409 | Product slug already taken |
| `CATEGORY_NOT_FOUND` | 404 | Category does not exist |
| `BRAND_NOT_FOUND` | 404 | Brand does not exist |
| `INSUFFICIENT_STOCK` | 422 | Product out of stock |

---

## Performance Considerations

### Caching Strategy

1. **Product Details**: Redis cache (1 hour TTL)
   - Key: `cache:product:{id}`
   - Invalidate on product update

2. **Product List**: Redis cache (30 min TTL)
   - Key: `cache:products:category:{slug}`
   - Invalidate on product CRUD

3. **Search Results**: Redis cache (15 min TTL)
   - Key: `cache:search:{query_hash}`
   - Short TTL for fresh results

4. **Categories**: Redis cache (24 hours TTL)
   - Key: `cache:categories`
   - Rarely changes

5. **Brands**: Redis cache (24 hours TTL)
   - Key: `cache:brands`

### Database Optimization

1. **MongoDB Indexes**: All queries use proper indexes
2. **Sharding**: Shard by SKU for >10M products
3. **Replica Sets**: 1 primary + 2 secondary replicas
4. **Connection Pooling**: 10-50 connections per instance

### Elasticsearch Optimization

1. **Index Refresh**: 30 seconds (near real-time)
2. **Shard Strategy**: 3 shards for 1M products
3. **Replica Count**: 2 replicas for high availability
4. **Query Caching**: Elasticsearch query cache enabled

### Image Optimization

1. **CDN**: CloudFlare for image delivery
2. **Lazy Loading**: Frontend lazy loads images
3. **Responsive Images**: Multiple sizes (thumbnail, medium, large)
4. **Compression**: WebP format with fallback
5. **Background Processing**: Laravel queue for image optimization

### Monitoring Metrics

- **Product views/sec**: Track popularity
- **Search queries/sec**: Monitor search load
- **API response time**: P95 < 100ms, P99 < 200ms
- **MongoDB query time**: <50ms for indexed queries
- **Elasticsearch query time**: <100ms
- **Cache hit rate**: >85%

### Scaling Strategy

1. **Horizontal Scaling**: Deploy 3-5 service instances
2. **MongoDB Sharding**: Shard by SKU hash
3. **Elasticsearch Scaling**: Add nodes for search load
4. **CDN**: Offload image requests to CDN
5. **Read Replicas**: MongoDB secondaries for read queries

---

## Security Considerations

### Authentication & Authorization

- Public endpoints: Product list, details (read-only)
- Admin endpoints: Create, update, delete (require admin JWT)
- Rate limiting: 1000 requests/hour per IP

### Data Protection

- No sensitive data in products
- Admin credentials in environment variables
- API keys encrypted at rest

### Input Validation

- SKU: Alphanumeric, 3-50 chars
- Price: Positive decimal, max 999999.99
- Slug: Lowercase, alphanumeric with hyphens
- Images: URL validation, max 10 images per product

---

## Testing Strategy

### Unit Tests
- Product validation logic
- Price calculation
- Slug generation
- Image URL validation

### Integration Tests
- MongoDB CRUD operations
- Elasticsearch indexing
- Redis caching
- Kafka event publishing

### Load Tests
- 10,000 concurrent product reads
- 1,000 product searches/sec
- 1 million products in MongoDB

---

## Deployment

### Environment Variables

```bash
# Application
APP_NAME=product-service
APP_ENV=production
APP_PORT=3001

# MongoDB
MONGODB_URL=mongodb://product-service-db:27017/product_service
MONGODB_USERNAME=product_user
MONGODB_PASSWORD=${MONGODB_PASSWORD}

# Elasticsearch
ELASTICSEARCH_HOST=elasticsearch:9200
ELASTICSEARCH_USERNAME=elastic
ELASTICSEARCH_PASSWORD=${ELASTICSEARCH_PASSWORD}

# Redis Cache
REDIS_HOST=redis-cluster
REDIS_PORT=6379
REDIS_PASSWORD=${REDIS_PASSWORD}

# Kafka
KAFKA_BROKERS=kafka-1:9092,kafka-2:9092
KAFKA_TOPIC_PREFIX=ecommerce

# MinIO/S3
MINIO_ENDPOINT=minio:9000
MINIO_ACCESS_KEY=${MINIO_ACCESS_KEY}
MINIO_SECRET_KEY=${MINIO_SECRET_KEY}
MINIO_BUCKET=product-images

# Service URLs
INVENTORY_SERVICE_URL=http://inventory-service:9004
REVIEW_SERVICE_URL=http://review-service:9008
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
    "elasticsearch": "ok",
    "redis": "ok",
    "kafka": "ok"
  },
  "uptime": 86400,
  "timestamp": "2026-01-10T10:30:00Z"
}
```

---

## Future Enhancements

1. **AR/VR Product Views**: 3D product visualization
2. **AI-Powered Search**: Natural language search
3. **Dynamic Pricing**: Real-time price optimization
4. **Product Videos**: Video hosting and streaming
5. **Bulk Import**: CSV/Excel import for products
6. **Multi-Language**: I18n support for global markets
7. **Product Bundles**: Create product bundles
8. **Compare Products**: Side-by-side comparison
9. **Product Questions**: Q&A section for products
10. **Subscription Products**: Recurring delivery products

---

## Summary

**Total Collections**: 4  
**Storage Engine**: WiredTiger (MongoDB)  
**Search Engine**: Elasticsearch  
**Estimated Size** (100K products): ~15GB  
**Query Performance**: <50ms for indexed queries  
**Search Performance**: <100ms for Elasticsearch queries  
**Scalability**: Horizontal via sharding  
**Availability**: 99.9% with replica sets  

**Best Practices Implemented**:
✅ Flexible schema with MongoDB  
✅ Embedded documents for related data  
✅ Comprehensive indexing strategy  
✅ Full-text search with Elasticsearch  
✅ Sharding for horizontal scaling  
✅ Replica sets for high availability  
✅ Outbox pattern for event sourcing  
✅ Soft deletes for audit trail  
✅ Redis caching for performance  
✅ CDN for image delivery  
✅ SEO optimization  
✅ Product variants support
