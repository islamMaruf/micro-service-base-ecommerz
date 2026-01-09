# Product Service - Database Design

## Overview
**Service**: Product Service  
**Technology**: Node.js 20+ with Express  
**Database**: MongoDB 6.0+  
**Search Engine**: Elasticsearch 8.0+  
**Purpose**: Product catalog management, categories, variants, pricing  
**Port**: 3001

---

## MongoDB Database Schema

### Why MongoDB?
- **Flexible Schema**: Products have varying attributes (electronics vs clothing)
- **Nested Documents**: Product variants, images, attributes in single document
- **Horizontal Scalability**: Native sharding support
- **JSON-like Documents**: Natural fit for REST API responses
- **High Read Performance**: Optimized for read-heavy catalog operations

---

## Collections Design

### 1. `products` Collection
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

// Geospatial index (if location-based inventory)
db.products.createIndex({ "location": "2dsphere" });
```

---

### 2. `categories` Collection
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

### 3. `product_variants` Collection
**Purpose**: Detailed variant information for products with multiple SKUs

```javascript
{
  _id: ObjectId("507f1f77bcf86cd799439014"),
  
  // Parent Product
  product_id: ObjectId("507f1f77bcf86cd799439011"),
  parent_sku: "LAPTOP-DELL-XPS15-2024",
  
  // Variant Details
  sku: "LAPTOP-DELL-XPS15-512GB-SILVER",
  name: "Dell XPS 15 9530 Laptop - Silver, 512GB",
  
  // Variant Attributes
  attributes: {
    color: "Silver",
    storage: "512GB",
    ram: "16GB"
  },
  
  // Pricing (can differ from parent)
  price: {
    regular: 1599.99,
    sale: 1499.99,
    currency: "USD"
  },
  
  // Inventory
  inventory: {
    stock_quantity: 20,
    reserved_quantity: 2,
    available_quantity: 18
  },
  
  // Images
  images: [
    {
      url: "https://cdn.example.com/variants/xps-silver-512.jpg",
      alt: "Dell XPS 15 Silver 512GB",
      type: "main"
    }
  ],
  
  // Status
  is_active: true,
  is_default: false,
  
  // Audit
  created_at: ISODate("2024-01-01T00:00:00Z"),
  updated_at: ISODate("2024-01-10T00:00:00Z")
}
```

### Indexes for `product_variants` Collection

```javascript
db.product_variants.createIndex({ sku: 1 }, { unique: true });
db.product_variants.createIndex({ product_id: 1 });
db.product_variants.createIndex({ product_id: 1, is_default: 1 });
db.product_variants.createIndex({ "attributes.color": 1 });
db.product_variants.createIndex({ "inventory.available_quantity": 1 });
```

---

### 4. `product_images` Collection
**Purpose**: Separate image management for CDN optimization

```javascript
{
  _id: ObjectId("507f1f77bcf86cd799439030"),
  
  // Product Reference
  product_id: ObjectId("507f1f77bcf86cd799439011"),
  variant_id: ObjectId("507f1f77bcf86cd799439014"), // Optional
  
  // Image Details
  url: "https://cdn.example.com/products/dell-xps-15-main.jpg",
  thumbnail_url: "https://cdn.example.com/products/thumbs/dell-xps-15-main.jpg",
  medium_url: "https://cdn.example.com/products/medium/dell-xps-15-main.jpg",
  large_url: "https://cdn.example.com/products/large/dell-xps-15-main.jpg",
  
  // Metadata
  alt: "Dell XPS 15 Front View",
  title: "Dell XPS 15 Laptop",
  type: "product",           // product, variant, lifestyle, 360_view
  position: 0,
  
  // Dimensions
  width: 1920,
  height: 1080,
  file_size: 245678,         // in bytes
  format: "jpg",
  
  // Storage
  storage_provider: "minio",
  storage_path: "/products/dell-xps-15/main.jpg",
  cdn_url: "https://cdn.example.com/products/dell-xps-15-main.jpg",
  
  // Status
  is_active: true,
  is_primary: true,
  
  // Audit
  uploaded_by: "admin_user_123",
  created_at: ISODate("2024-01-01T00:00:00Z"),
  updated_at: ISODate("2024-01-05T00:00:00Z")
}
```

### Indexes for `product_images` Collection

```javascript
db.product_images.createIndex({ product_id: 1, position: 1 });
db.product_images.createIndex({ product_id: 1, is_primary: 1 });
db.product_images.createIndex({ variant_id: 1 });
db.product_images.createIndex({ is_active: 1 });
```

---

### 5. `brands` Collection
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

### 6. `outbox_events` Collection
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

## Elasticsearch Index Schema

### Product Index Mapping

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

## MongoDB Configuration

### Connection String
```javascript
// config/database.js
module.exports = {
  mongodb: {
    url: process.env.MONGODB_URL || 'mongodb://product-service-db:27017/product_service',
    options: {
      useNewUrlParser: true,
      useUnifiedTopology: true,
      maxPoolSize: 50,
      minPoolSize: 10,
      serverSelectionTimeoutMS: 5000,
      socketTimeoutMS: 45000,
      family: 4,
      retryWrites: true,
      w: 'majority'
    }
  }
};
```

### Performance Tuning
```javascript
// MongoDB configuration (mongod.conf)
storage:
  wiredTiger:
    engineConfig:
      cacheSizeGB: 8
    collectionConfig:
      blockCompressor: snappy
    indexConfig:
      prefixCompression: true

operationProfiling:
  mode: slowOp
  slowOpThresholdMs: 100

replication:
  replSetName: "product-replica-set"
  oplogSizeMB: 10240

sharding:
  clusterRole: shardsvr
```

---

## Scaling Strategy

### Horizontal Scaling
1. **Sharding Strategy**:
   - Shard Key: `sku` (even distribution, unique)
   - 3 shards for 10M+ products
   - Hash-based sharding for uniform distribution

```javascript
sh.enableSharding("product_service");
sh.shardCollection("product_service.products", { sku: "hashed" });
```

2. **Replica Set**:
   - 1 Primary + 2 Secondary replicas
   - Read preference: secondaryPreferred for reads
   - Write concern: majority

### Caching Strategy (Redis)
```javascript
// Cache keys
product:{sku}           -> TTL: 1 hour
product:{id}            -> TTL: 1 hour
category:{id}:products  -> TTL: 30 minutes
featured:products       -> TTL: 15 minutes
brand:{slug}:products   -> TTL: 1 hour
```

---

## Data Migration & Seeding

### Sample Product Seed Script
```javascript
// seeds/products.seed.js
const products = [
  {
    sku: "LAPTOP-DELL-XPS15-2024",
    name: "Dell XPS 15 9530 Laptop",
    slug: "dell-xps-15-9530-laptop",
    description: "Powerful 15-inch laptop...",
    category_ids: [ObjectId("..."), ObjectId("...")],
    brand: "Dell",
    price: { regular: 1899.99, sale: 1699.99, currency: "USD" },
    inventory: { stock_quantity: 50, in_stock: true },
    images: [...],
    status: "active",
    visibility: "visible",
    created_at: new Date()
  }
];

db.products.insertMany(products);
```

---

## Monitoring & Analytics

### Key Metrics
```javascript
// Total products
db.products.countDocuments({ deleted_at: null });

// Products by category
db.products.aggregate([
  { $match: { deleted_at: null, status: "active" } },
  { $unwind: "$category_ids" },
  { $group: { _id: "$category_ids", count: { $sum: 1 } } }
]);

// Low stock products
db.products.find({
  "inventory.available_quantity": { $lt: "$inventory.low_stock_threshold" },
  status: "active"
});

// Best selling products
db.products.find({ status: "active" })
  .sort({ "analytics.purchase_count": -1 })
  .limit(10);
```

### Performance Monitoring
```javascript
// Slow query detection
db.setProfilingLevel(1, { slowms: 100 });
db.system.profile.find().sort({ ts: -1 }).limit(10);

// Index usage stats
db.products.aggregate([
  { $indexStats: {} }
]);
```

---

## Backup & Recovery

### Backup Strategy
```bash
# Daily backup with mongodump
mongodump --host product-service-db:27017 \
  --db product_service \
  --out /backups/$(date +%Y%m%d) \
  --gzip

# Continuous oplog backup
mongodump --host product-service-db:27017 \
  --oplog \
  --out /backups/oplog
```

### Point-in-Time Recovery
```bash
mongorestore --host product-service-db:27017 \
  --db product_service \
  --oplogReplay \
  /backups/20240115
```

---

## Summary

**Total Collections**: 6  
**Storage Engine**: WiredTiger  
**Compression**: Snappy  
**Estimated Size** (100K products): ~15GB  
**Query Performance**: <50ms for indexed queries  
**Scalability**: Horizontal via sharding  
**Availability**: 99.9% with replica sets  

**Best Practices Implemented**:
✅ Flexible schema with JSON documents  
✅ Embedded documents for related data  
✅ Comprehensive indexing strategy  
✅ Text search optimization  
✅ Sharding for horizontal scaling  
✅ Replica sets for high availability  
✅ Outbox pattern for event sourcing  
✅ Soft deletes for audit trail  
✅ Caching strategy with Redis  
✅ Elasticsearch for advanced search
