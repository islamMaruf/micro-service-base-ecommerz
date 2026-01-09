# Search Service - Complete Documentation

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

**Service Name**: Search Service  
**Technology**: Python FastAPI  
**Primary Storage**: Elasticsearch 8.0+  
**Cache**: Redis  
**Purpose**: Full-text search, autocomplete, faceted search, search analytics  
**Port**: 3002  
**Repository**: `search-service/`

### Key Features
- ✅ Full-text search with relevance scoring
- ✅ Sub-50ms search latency
- ✅ Autocomplete with context-aware suggestions
- ✅ Faceted search (categories, brands, price ranges)
- ✅ Fuzzy matching for typo tolerance
- ✅ Synonym handling for better UX
- ✅ Search analytics and tracking
- ✅ Zero-result query monitoring
- ✅ Real-time product indexing
- ✅ Multi-field boosting strategies

### Architecture Strategy

#### Why Elasticsearch?

1. **Full-Text Search Excellence**:
   - Advanced text analysis with stemming
   - Synonym support for better matches
   - Fuzzy matching for typo tolerance
   - TF-IDF and BM25 ranking algorithms

2. **Performance**:
   - Inverted index for sub-50ms searches
   - Distributed architecture with sharding
   - Horizontal scalability
   - Real-time indexing capabilities

3. **Search Features**:
   - Faceted search with aggregations
   - Completion suggester for autocomplete
   - Highlighting of matching terms
   - Geolocation-based search

---

## Database Design

### Elasticsearch Indices Design

#### 1. `products` Index
**Purpose**: Main product search index synced from Product Service

##### Index Settings

```json
{
  "settings": {
    "number_of_shards": 3,
    "number_of_replicas": 2,
    "refresh_interval": "1s",
    "max_result_window": 10000,
    
    "analysis": {
      "analyzer": {
        "product_name_analyzer": {
          "type": "custom",
          "tokenizer": "standard",
          "filter": [
            "lowercase",
            "asciifolding",
            "product_synonym",
            "english_stemmer",
            "edge_ngram_filter"
          ]
        },
        "autocomplete_analyzer": {
          "type": "custom",
          "tokenizer": "standard",
          "filter": ["lowercase", "edge_ngram_filter"]
        },
        "autocomplete_search_analyzer": {
          "type": "custom",
          "tokenizer": "standard",
          "filter": ["lowercase"]
        }
      },
      
      "filter": {
        "edge_ngram_filter": {
          "type": "edge_ngram",
          "min_gram": 2,
          "max_gram": 20
        },
        "english_stemmer": {
          "type": "stemmer",
          "language": "english"
        },
        "product_synonym": {
          "type": "synonym",
          "synonyms": [
            "laptop, notebook, portable computer, mobile computer",
            "phone, mobile, smartphone, cell phone",
            "tv, television, smart tv",
            "ssd, solid state drive",
            "hdd, hard disk drive, hard drive",
            "ram, memory",
            "cpu, processor",
            "gpu, graphics card, video card"
          ]
        }
      }
    }
  },
  
  "mappings": {
    "properties": {
      "product_id": {
        "type": "keyword"
      },
      "sku": {
        "type": "keyword",
        "boost": 2.0
      },
      
      "name": {
        "type": "text",
        "analyzer": "product_name_analyzer",
        "search_analyzer": "standard",
        "boost": 3.0,
        "fields": {
          "keyword": {
            "type": "keyword"
          },
          "autocomplete": {
            "type": "text",
            "analyzer": "autocomplete_analyzer",
            "search_analyzer": "autocomplete_search_analyzer"
          },
          "ngram": {
            "type": "text",
            "analyzer": "edge_ngram_filter"
          },
          "suggest": {
            "type": "completion",
            "contexts": [
              {
                "name": "category",
                "type": "category"
              }
            ]
          }
        }
      },
      
      "description": {
        "type": "text",
        "analyzer": "product_name_analyzer",
        "boost": 1.5
      },
      "short_description": {
        "type": "text",
        "analyzer": "product_name_analyzer",
        "boost": 2.0
      },
      
      "brand": {
        "type": "keyword",
        "boost": 2.5,
        "fields": {
          "text": {
            "type": "text",
            "analyzer": "product_name_analyzer"
          }
        }
      },
      
      "categories": {
        "type": "nested",
        "properties": {
          "id": { "type": "keyword" },
          "name": { "type": "keyword" },
          "path": { "type": "keyword" },
          "level": { "type": "integer" }
        }
      },
      "category_ids": {
        "type": "keyword"
      },
      "category_names": {
        "type": "keyword"
      },
      
      "price": {
        "type": "object",
        "properties": {
          "regular": { "type": "float" },
          "sale": { "type": "float" },
          "currency": { "type": "keyword" }
        }
      },
      "price_sort": {
        "type": "float",
        "doc_values": true
      },
      
      "in_stock": {
        "type": "boolean"
      },
      "stock_quantity": {
        "type": "integer"
      },
      "backorder_allowed": {
        "type": "boolean"
      },
      
      "rating": {
        "type": "float",
        "doc_values": true
      },
      "review_count": {
        "type": "integer"
      },
      
      "attributes": {
        "type": "object",
        "enabled": true,
        "dynamic": true
      },
      
      "tags": {
        "type": "keyword",
        "boost": 1.5
      },
      
      "seo_keywords": {
        "type": "text",
        "analyzer": "product_name_analyzer",
        "boost": 1.0
      },
      
      "status": {
        "type": "keyword"
      },
      "visibility": {
        "type": "keyword"
      },
      "featured": {
        "type": "boolean"
      },
      "is_bestseller": {
        "type": "boolean"
      },
      "is_new_arrival": {
        "type": "boolean"
      },
      
      "image_url": {
        "type": "keyword",
        "index": false,
        "doc_values": false
      },
      "images": {
        "type": "nested",
        "properties": {
          "url": { "type": "keyword", "index": false },
          "alt": { "type": "text", "index": false }
        }
      },
      
      "view_count": {
        "type": "integer"
      },
      "purchase_count": {
        "type": "integer"
      },
      "cart_add_count": {
        "type": "integer"
      },
      "conversion_rate": {
        "type": "float"
      },
      
      "popularity_score": {
        "type": "float",
        "doc_values": true
      },
      
      "publish_date": {
        "type": "date"
      },
      "created_at": {
        "type": "date"
      },
      "updated_at": {
        "type": "date"
      },
      "last_purchased_at": {
        "type": "date"
      },
      
      "location": {
        "type": "geo_point"
      }
    }
  }
}
```

##### Index Lifecycle Policy

```json
{
  "policy": "product_search_policy",
  "phases": {
    "hot": {
      "min_age": "0ms",
      "actions": {
        "rollover": {
          "max_size": "50GB",
          "max_age": "30d"
        },
        "set_priority": {
          "priority": 100
        }
      }
    },
    "warm": {
      "min_age": "7d",
      "actions": {
        "shrink": {
          "number_of_shards": 1
        },
        "forcemerge": {
          "max_num_segments": 1
        },
        "set_priority": {
          "priority": 50
        }
      }
    },
    "delete": {
      "min_age": "90d",
      "actions": {
        "delete": {}
      }
    }
  }
}
```

---

#### 2. `suggestions` Index
**Purpose**: Autocomplete suggestions and query completions

```json
{
  "settings": {
    "number_of_shards": 1,
    "number_of_replicas": 2,
    "refresh_interval": "30s"
  },
  
  "mappings": {
    "properties": {
      "suggestion": {
        "type": "completion",
        "analyzer": "simple",
        "preserve_separators": true,
        "preserve_position_increments": true,
        "max_input_length": 50,
        "contexts": [
          {
            "name": "category",
            "type": "category",
            "path": "category_ids"
          },
          {
            "name": "brand",
            "type": "category",
            "path": "brand"
          }
        ]
      },
      "text": {
        "type": "keyword"
      },
      "category_ids": {
        "type": "keyword"
      },
      "brand": {
        "type": "keyword"
      },
      "weight": {
        "type": "integer"
      },
      "type": {
        "type": "keyword"
      },
      "popularity": {
        "type": "integer"
      },
      "created_at": {
        "type": "date"
      }
    }
  }
}
```

**Suggestion Types**:
- `product`: Product names
- `category`: Category names
- `brand`: Brand names
- `query`: Popular search queries

**Example Document**:
```json
{
  "suggestion": {
    "input": ["Dell XPS 15", "XPS 15 Laptop", "Dell Laptop"],
    "weight": 150,
    "contexts": {
      "category": ["electronics", "laptops"],
      "brand": ["dell"]
    }
  },
  "text": "Dell XPS 15",
  "category_ids": ["electronics", "laptops"],
  "brand": "dell",
  "type": "product",
  "popularity": 150,
  "created_at": "2026-01-10T10:00:00Z"
}
```

---

#### 3. `search_analytics` Index
**Purpose**: Track search queries and user behavior for analytics

```json
{
  "settings": {
    "number_of_shards": 2,
    "number_of_replicas": 1,
    "refresh_interval": "5s"
  },
  
  "mappings": {
    "properties": {
      "query": {
        "type": "keyword",
        "fields": {
          "text": { "type": "text" }
        }
      },
      "normalized_query": {
        "type": "keyword"
      },
      "user_id": {
        "type": "keyword"
      },
      "session_id": {
        "type": "keyword"
      },
      "results_count": {
        "type": "integer"
      },
      "zero_results": {
        "type": "boolean"
      },
      "filters": {
        "type": "object",
        "enabled": true
      },
      "sort_by": {
        "type": "keyword"
      },
      "page": {
        "type": "integer"
      },
      "clicked_products": {
        "type": "keyword"
      },
      "clicked_position": {
        "type": "integer"
      },
      "response_time_ms": {
        "type": "integer"
      },
      "ip_address": {
        "type": "ip"
      },
      "user_agent": {
        "type": "keyword"
      },
      "timestamp": {
        "type": "date"
      }
    }
  }
}
```

---

#### 4. `categories` Index
**Purpose**: Category search and hierarchy

```json
{
  "settings": {
    "number_of_shards": 1,
    "number_of_replicas": 2
  },
  
  "mappings": {
    "properties": {
      "category_id": { "type": "keyword" },
      "name": { 
        "type": "text", 
        "fields": { "keyword": { "type": "keyword" } }
      },
      "slug": { "type": "keyword" },
      "parent_id": { "type": "keyword" },
      "level": { "type": "integer" },
      "path": { "type": "keyword" },
      "full_path_ids": { "type": "keyword" },
      "product_count": { "type": "integer" },
      "is_active": { "type": "boolean" },
      "position": { "type": "integer" }
    }
  }
}
```

---

### Redis Cache Schema

#### Cache Keys Structure

```redis
# Product search results cache
search:query:{hash}:page:{n}:filters:{hash}  
TTL: 15 minutes
Value: JSON array of product results

# Autocomplete suggestions cache
autocomplete:{prefix}
TTL: 30 minutes
Value: JSON array of suggestions

# Popular searches cache
popular:searches:{timeframe}
TTL: 1 hour
Value: Sorted set with scores (popularity)

# Facet aggregations cache
facets:category:{id}
TTL: 1 hour
Value: JSON object with brand, price range, attributes

# Zero-result queries (for monitoring)
zero_results:{date}
TTL: 24 hours
Value: Set of queries with zero results
```

#### Cache Implementation (Python)

```python
# cache/search_cache.py
import redis
import json
import hashlib
from typing import Optional, List, Dict, Any

class SearchCache:
    def __init__(self, redis_client: redis.Redis):
        self.redis = redis_client
    
    def cache_search_results(self, query: str, filters: Dict, page: int, results: List[Dict]) -> None:
        """Cache search results with 15 minute TTL"""
        key = self._generate_cache_key(query, filters, page)
        self.redis.setex(key, 900, json.dumps(results))
    
    def get_cached_search_results(self, query: str, filters: Dict, page: int) -> Optional[List[Dict]]:
        """Retrieve cached search results"""
        key = self._generate_cache_key(query, filters, page)
        cached = self.redis.get(key)
        return json.loads(cached) if cached else None
    
    def _generate_cache_key(self, query: str, filters: Dict, page: int) -> str:
        """Generate cache key from query parameters"""
        query_hash = hashlib.md5(
            json.dumps({"query": query, "filters": filters}, sort_keys=True).encode()
        ).hexdigest()
        return f"search:query:{query_hash}:page:{page}"
    
    def cache_autocomplete(self, prefix: str, suggestions: List[Dict]) -> None:
        """Cache autocomplete suggestions with 30 minute TTL"""
        key = f"autocomplete:{prefix.lower()}"
        self.redis.setex(key, 1800, json.dumps(suggestions))
    
    def get_cached_autocomplete(self, prefix: str) -> Optional[List[Dict]]:
        """Retrieve cached autocomplete suggestions"""
        key = f"autocomplete:{prefix.lower()}"
        cached = self.redis.get(key)
        return json.loads(cached) if cached else None
    
    def track_popular_search(self, query: str) -> None:
        """Track popular searches with daily sorted set"""
        from datetime import date
        key = f"popular:searches:{date.today().isoformat()}"
        self.redis.zincrby(key, 1, query)
        self.redis.expire(key, 86400)  # 24 hours
    
    def get_popular_searches(self, limit: int = 10) -> List[str]:
        """Get most popular searches"""
        from datetime import date
        key = f"popular:searches:{date.today().isoformat()}"
        return self.redis.zrevrange(key, 0, limit - 1)
```

---

## API Endpoints

### Base Path: `/api/v1/search`

#### 1. Product Search

```http
GET /api/v1/search/products?q=laptop&category=electronics&brand=dell&min_price=500&max_price=2000&sort=relevance&page=1&size=24
```

**Query Parameters**:
- `q` (required): Search query
- `category`: Filter by category
- `brand`: Filter by brand (can be multiple)
- `min_price`, `max_price`: Price range filter
- `in_stock`: Filter in-stock items only
- `rating`: Minimum rating filter
- `sort`: Sort by (relevance, price_asc, price_desc, rating, newest, popularity)
- `page`: Page number (default: 1)
- `size`: Results per page (default: 24)

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "query": "laptop",
    "total": 1247,
    "page": 1,
    "size": 24,
    "total_pages": 52,
    "took_ms": 45,
    "products": [
      {
        "product_id": "507f1f77bcf86cd799439011",
        "sku": "LAPTOP-DELL-XPS15",
        "name": "Dell XPS 15 Laptop",
        "brand": "Dell",
        "description": "High-performance laptop with...",
        "price": {
          "regular": 1899.99,
          "sale": 1699.99,
          "currency": "USD"
        },
        "rating": 4.7,
        "review_count": 342,
        "in_stock": true,
        "image_url": "https://cdn.example.com/dell-xps.jpg",
        "categories": [
          {
            "id": "electronics",
            "name": "Electronics",
            "path": "/electronics/computers/laptops"
          }
        ],
        "highlights": {
          "name": ["<em>Dell</em> XPS 15 <em>Laptop</em>"],
          "description": ["High-performance <em>laptop</em>..."]
        }
      }
    ],
    "facets": {
      "brands": [
        { "key": "Dell", "count": 234 },
        { "key": "HP", "count": 187 },
        { "key": "Lenovo", "count": 156 }
      ],
      "price_ranges": [
        { "key": "0-500", "count": 145 },
        { "key": "500-1000", "count": 423 },
        { "key": "1000-2000", "count": 567 },
        { "key": "2000+", "count": 112 }
      ],
      "categories": [
        { "key": "Laptops", "count": 847 },
        { "key": "Gaming Laptops", "count": 234 },
        { "key": "Business Laptops", "count": 166 }
      ],
      "ratings": [
        { "key": "4+", "count": 892 },
        { "key": "3+", "count": 1134 },
        { "key": "2+", "count": 1203 }
      ]
    }
  }
}
```

---

#### 2. Autocomplete Suggestions

```http
GET /api/v1/search/autocomplete?q=dell xp&category=electronics
```

**Query Parameters**:
- `q` (required): Search prefix (min 2 chars)
- `category`: Filter by category context
- `limit`: Max suggestions (default: 10)

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "suggestions": [
      {
        "text": "Dell XPS 15",
        "type": "product",
        "category": "Laptops",
        "popularity": 150
      },
      {
        "text": "Dell XPS 13",
        "type": "product",
        "category": "Laptops",
        "popularity": 120
      },
      {
        "text": "Dell XPS Desktop",
        "type": "product",
        "category": "Desktops",
        "popularity": 85
      }
    ],
    "took_ms": 12
  }
}
```

---

#### 3. Search Suggestions (Did You Mean?)

```http
GET /api/v1/search/suggestions?q=labtop
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "original_query": "labtop",
    "suggestions": [
      {
        "text": "laptop",
        "score": 0.85,
        "frequency": 12450
      },
      {
        "text": "lab top",
        "score": 0.42,
        "frequency": 23
      }
    ]
  }
}
```

---

#### 4. Popular Searches

```http
GET /api/v1/search/popular?limit=10
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "popular_searches": [
      { "query": "iphone 15", "count": 1245 },
      { "query": "macbook pro", "count": 987 },
      { "query": "samsung tv", "count": 845 },
      { "query": "gaming laptop", "count": 723 }
    ]
  }
}
```

---

#### 5. Category Facets

```http
GET /api/v1/search/facets?category=electronics
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "category": "electronics",
    "facets": {
      "brands": [
        { "key": "Samsung", "count": 456 },
        { "key": "Apple", "count": 389 },
        { "key": "Sony", "count": 234 }
      ],
      "price_stats": {
        "min": 9.99,
        "max": 4999.99,
        "avg": 567.45
      },
      "attributes": {
        "color": [
          { "key": "Black", "count": 567 },
          { "key": "White", "count": 345 }
        ],
        "size": [
          { "key": "Medium", "count": 234 },
          { "key": "Large", "count": 198 }
        ]
      }
    }
  }
}
```

---

#### 6. Search Analytics

```http
POST /api/v1/search/analytics/track
Authorization: Bearer <token>
Content-Type: application/json

{
  "query": "laptop",
  "results_count": 1247,
  "clicked_product_id": "507f1f77bcf86cd799439011",
  "clicked_position": 3,
  "filters": {
    "category": "electronics",
    "brand": "dell"
  }
}
```

**Response**: `201 Created`
```json
{
  "success": true,
  "message": "Analytics tracked"
}
```

---

#### 7. Reindex Product

```http
POST /api/v1/search/reindex/{product_id}
Authorization: Bearer <admin_token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "message": "Product reindexed successfully",
  "product_id": "507f1f77bcf86cd799439011"
}
```

---

## System Flows

### 1. Product Search Flow

```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant Gateway
    participant SearchSvc as Search Service
    participant ES as Elasticsearch
    participant Redis
    participant Analytics

    User->>Frontend: Enter search: "dell laptop"
    Frontend->>Gateway: GET /api/v1/search/products?q=dell laptop
    Gateway->>SearchSvc: Forward request
    
    SearchSvc->>Redis: Check cache for query
    alt Cache Hit
        Redis-->>SearchSvc: Return cached results
    else Cache Miss
        SearchSvc->>ES: Execute search query
        ES-->>SearchSvc: Products + Facets
        SearchSvc->>Redis: Cache results (15 min)
    end
    
    SearchSvc->>Analytics: Track search async
    SearchSvc->>Redis: Increment popular search
    
    SearchSvc-->>Gateway: 200 OK {products, facets}
    Gateway-->>Frontend: Search results
    Frontend->>User: Display products with filters
```

---

### 2. Autocomplete Flow

```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant Gateway
    participant SearchSvc as Search Service
    participant ES as Elasticsearch
    participant Redis

    User->>Frontend: Type "dell xp"
    Frontend->>Gateway: GET /api/v1/search/autocomplete?q=dell xp
    Gateway->>SearchSvc: Forward request
    
    SearchSvc->>Redis: Check autocomplete cache
    alt Cache Hit
        Redis-->>SearchSvc: Return cached suggestions
    else Cache Miss
        SearchSvc->>ES: Query suggestions index
        ES-->>SearchSvc: Completion suggestions
        SearchSvc->>Redis: Cache suggestions (30 min)
    end
    
    SearchSvc-->>Gateway: 200 OK {suggestions}
    Gateway-->>Frontend: Autocomplete list
    Frontend->>User: Show dropdown suggestions
```

---

### 3. Product Indexing Flow (Real-Time Sync)

```mermaid
sequenceDiagram
    participant ProductSvc as Product Service
    participant Kafka
    participant SearchSvc as Search Service
    participant ES as Elasticsearch
    participant Redis

    ProductSvc->>Kafka: Publish: product.created/updated
    Kafka->>SearchSvc: Consume event
    
    SearchSvc->>SearchSvc: Transform product data
    SearchSvc->>SearchSvc: Calculate popularity score
    
    SearchSvc->>ES: Index/Update document
    ES-->>SearchSvc: Acknowledge
    
    SearchSvc->>Redis: Invalidate related caches
    SearchSvc->>Redis: Update suggestion index
    
    Note over SearchSvc: Product searchable in <1s
```

---

### 4. Search Analytics Flow

```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant Gateway
    participant SearchSvc as Search Service
    participant ES as Elasticsearch
    participant Kafka

    User->>Frontend: Click on search result #3
    Frontend->>Gateway: POST /api/v1/search/analytics/track
    Gateway->>SearchSvc: Forward analytics data
    
    SearchSvc->>ES: Index to search_analytics
    SearchSvc->>Kafka: Publish: search.clicked event
    
    SearchSvc-->>Gateway: 201 Created
    Gateway-->>Frontend: Success
    
    Note over SearchSvc: Analytics for ML/recommendations
```

---

## Inter-Service Communication

### Services Called by Search Service

1. **Product Service**
   - **Purpose**: Fetch product details for reindexing
   - **Endpoint**: `GET /api/v1/products/{id}`
   - **Protocol**: REST (sync)
   - **Frequency**: On-demand reindex requests

2. **Inventory Service**
   - **Purpose**: Get real-time stock status
   - **Endpoint**: `GET /api/v1/inventory/bulk-check`
   - **Protocol**: REST (sync)
   - **Frequency**: During search result enrichment

### Services That Call Search Service

1. **Frontend Service**
   - **Purpose**: Product search, autocomplete
   - **Protocol**: REST via API Gateway
   - **Endpoints**: All public search endpoints

2. **Recommendation Service**
   - **Purpose**: Find similar products
   - **Endpoint**: `POST /api/v1/search/similar`
   - **Protocol**: REST (sync)

### Event Consumption

Search Service consumes these Kafka events:

- `product.created` → Index new product
- `product.updated` → Update product index
- `product.deleted` → Remove from index
- `inventory.updated` → Update stock status
- `review.created` → Update rating/review_count

**Example Event Consumer**:
```python
# consumers/product_sync_consumer.py
from kafka import KafkaConsumer
from elasticsearch import Elasticsearch
import json

class ProductSyncConsumer:
    def __init__(self, es_client: Elasticsearch):
        self.es = es_client
        self.consumer = KafkaConsumer(
            'product.events',
            bootstrap_servers=['kafka:9092'],
            group_id='search-sync-group',
            value_deserializer=lambda m: json.loads(m.decode('utf-8'))
        )
    
    def start(self):
        for message in self.consumer:
            event = message.value
            self.process_event(event)
    
    def process_event(self, event: dict):
        event_type = event['event_type']
        payload = event['payload']
        
        if event_type in ['product.created', 'product.updated']:
            self.index_product(payload)
        elif event_type == 'product.deleted':
            self.delete_product(payload['product_id'])
    
    def index_product(self, product: dict):
        doc = self.transform_for_search(product)
        self.es.index(
            index='products',
            id=product['_id'],
            document=doc,
            refresh='wait_for'
        )
    
    def transform_for_search(self, product: dict) -> dict:
        return {
            'product_id': product['_id'],
            'sku': product['sku'],
            'name': product['name'],
            'description': product['description'],
            'brand': product.get('brand'),
            'categories': product.get('categories', []),
            'price': product.get('price', {}),
            'price_sort': product.get('price', {}).get('sale', 0),
            'in_stock': product.get('inventory', {}).get('in_stock', False),
            'rating': product.get('reviews', {}).get('average_rating', 0),
            'review_count': product.get('reviews', {}).get('total_reviews', 0),
            'popularity_score': self.calculate_popularity(product),
            'tags': product.get('tags', []),
            'status': product.get('status'),
            'visibility': product.get('visibility'),
            'created_at': product.get('created_at'),
            'updated_at': product.get('updated_at')
        }
    
    def calculate_popularity(self, product: dict) -> float:
        analytics = product.get('analytics', {})
        return (
            (analytics.get('view_count', 0) * 0.1) +
            (analytics.get('purchase_count', 0) * 10) +
            (analytics.get('cart_add_count', 0) * 2) +
            (analytics.get('wishlist_count', 0) * 0.5)
        )
```

### Event Publishing

Search Service publishes these events to Kafka:

- `search.query.executed`
- `search.zero.results`
- `search.product.clicked`

---

## Error Handling

### Error Response Format

```json
{
  "success": false,
  "error": {
    "code": "SEARCH_QUERY_INVALID",
    "message": "Search query must be at least 2 characters",
    "details": {
      "query": "a",
      "min_length": 2
    }
  },
  "timestamp": "2026-01-10T10:30:00Z",
  "request_id": "req_abc123"
}
```

### Common Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `SEARCH_QUERY_INVALID` | 400 | Invalid search query |
| `SEARCH_QUERY_TOO_SHORT` | 400 | Query less than 2 chars |
| `ELASTICSEARCH_UNAVAILABLE` | 503 | ES cluster unavailable |
| `SEARCH_TIMEOUT` | 504 | Search took too long |
| `INVALID_FILTERS` | 400 | Invalid filter parameters |
| `PAGE_OUT_OF_RANGE` | 400 | Page number too large |
| `REINDEX_FAILED` | 500 | Product reindex failed |

---

## Performance Considerations

### Caching Strategy

1. **Search Results**: Redis cache (15 min TTL)
   - Key includes query, filters, page
   - Cache hit rate target: >60%

2. **Autocomplete Suggestions**: Redis cache (30 min TTL)
   - Prefix-based caching
   - Cache hit rate target: >80%

3. **Popular Searches**: Redis sorted set (24 hours)
   - Daily aggregation
   - Real-time popularity tracking

4. **Facet Aggregations**: Redis cache (1 hour TTL)
   - Category-specific facets
   - Reduces ES load

### Optimization Techniques

1. **Query Optimization**
   - Use `bool` queries with `filter` context (no scoring)
   - Limit `max_result_window` to prevent deep pagination
   - Use `track_total_hits: 10000` instead of exact counts
   - Disable scoring for filters using `constant_score`

2. **Index Optimization**
   - Proper shard sizing (20-50GB per shard)
   - Replica shards for read scalability
   - Index lifecycle management for data retention
   - Force merge for read-only indices

3. **Batch Operations**
   - Bulk indexing for product sync (batch size: 1000)
   - Async analytics tracking
   - Background suggestion index updates

4. **Connection Pooling**
   - ES connection pool: 10-20 connections
   - Redis connection pool: 50-100 connections
   - HTTP client pool for service calls

### Monitoring Metrics

- **Search Latency**: P95 < 50ms, P99 < 100ms
- **Indexing Latency**: P95 < 200ms
- **Cache Hit Rate**: >60% for searches, >80% for autocomplete
- **ES Cluster Health**: Green status
- **Zero Result Rate**: <5% of searches
- **Query Throughput**: >10,000 queries/sec

### Scaling Strategy

1. **Elasticsearch Horizontal Scaling**:
   - Add more nodes to cluster
   - Increase shard count for large indices
   - Use dedicated master nodes

2. **Redis Clustering**:
   - Redis Cluster for distributed caching
   - Separate cache instances per use case

3. **Service Scaling**:
   - Deploy multiple Search Service instances
   - Load balancer distribution
   - Auto-scaling based on CPU/memory

4. **CDN Integration**:
   - Cache popular search results at edge
   - Serve static suggestion lists

---

## Security Considerations

### Authentication & Authorization

- Search endpoints are public (no auth required)
- Admin endpoints (reindex) require admin JWT token
- Rate limiting per IP: 100 requests/min for search
- API key authentication for service-to-service calls

### Data Protection

- No PII stored in Elasticsearch
- User-specific searches logged with hashed user_id
- Search analytics anonymized after 30 days
- Elasticsearch cluster authentication enabled

### Input Validation

- Query length: 2-200 characters
- Page number: 1-100 max
- Results per page: 1-100 max
- Filter values sanitized to prevent injection

### Query Safety

- Prevent script injection in queries
- Sanitize user input before ES queries
- Disable dynamic scripting in ES
- Implement query complexity limits

---

## Testing Strategy

### Unit Tests
- Query builder logic
- Search result transformation
- Popularity score calculation
- Cache key generation

### Integration Tests
- Elasticsearch indexing operations
- Cache read/write operations
- Kafka event consumption
- Product sync workflows

### Load Tests
- 10,000 concurrent searches
- 100,000 products indexed
- Cache performance under load
- ES cluster stress testing

### End-to-End Tests
- Complete search flow
- Autocomplete functionality
- Analytics tracking
- Faceted search accuracy

---

## Deployment

### Environment Variables

```bash
# Elasticsearch
ELASTICSEARCH_HOSTS=http://es-node-1:9200,http://es-node-2:9200
ELASTICSEARCH_USERNAME=elastic
ELASTICSEARCH_PASSWORD=secret
ELASTICSEARCH_INDEX_PREFIX=ecommerce

# Redis
REDIS_HOST=redis:6379
REDIS_PASSWORD=secret
REDIS_DB=0

# Service URLs
PRODUCT_SERVICE_URL=http://product-service:8000
INVENTORY_SERVICE_URL=http://inventory-service:9004

# Kafka
KAFKA_BROKERS=kafka-1:9092,kafka-2:9092
KAFKA_GROUP_ID=search-sync-group

# Config
PORT=3002
LOG_LEVEL=info
CACHE_TTL_SEARCH=900
CACHE_TTL_AUTOCOMPLETE=1800

# Performance
MAX_SEARCH_RESULTS=10000
DEFAULT_PAGE_SIZE=24
MAX_PAGE_SIZE=100
SEARCH_TIMEOUT_MS=5000
```

### Elasticsearch Configuration

```yaml
# elasticsearch.yml
cluster.name: ecommerce-search-cluster
node.name: search-node-1

network.host: 0.0.0.0
http.port: 9200
transport.port: 9300

path.data: /var/lib/elasticsearch
path.logs: /var/log/elasticsearch

bootstrap.memory_lock: true

discovery.seed_hosts: ["search-node-1:9300", "search-node-2:9300"]
cluster.initial_master_nodes: ["search-node-1", "search-node-2"]

thread_pool.search.size: 30
thread_pool.search.queue_size: 1000

xpack.security.enabled: true
xpack.security.transport.ssl.enabled: true
```

### JVM Options

```bash
# Heap size (50% of RAM, max 32GB)
-Xms8g
-Xmx8g

# GC settings
-XX:+UseG1GC
-XX:MaxGCPauseMillis=200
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
    "elasticsearch": {
      "status": "green",
      "nodes": 3,
      "indices": 4
    },
    "redis": "ok",
    "kafka": "ok"
  },
  "metrics": {
    "avg_search_latency_ms": 42,
    "cache_hit_rate": 0.67,
    "indexed_products": 125430
  },
  "uptime": 86400
}
```

---

## Future Enhancements

1. **AI-Powered Search**: Vector search for semantic matching
2. **Personalization**: User-specific search ranking
3. **Visual Search**: Image-based product search
4. **Voice Search**: Speech-to-text search integration
5. **Multi-Language**: Support for multiple languages
6. **A/B Testing**: Experiment with ranking algorithms
7. **Smart Filters**: AI-suggested filters based on query
8. **Search History**: User search history and saved searches
