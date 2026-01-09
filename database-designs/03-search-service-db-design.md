# Search Service - Database Design

## Overview
**Service**: Search Service  
**Technology**: Node.js 20+ with Express  
**Database**: Elasticsearch 8.0+  
**Cache**: Redis  
**Purpose**: Full-text search, autocomplete, faceted search, search analytics  
**Port**: 3002

---

## Why Elasticsearch?

- **Full-Text Search**: Advanced text analysis with stemming, synonyms, fuzzy matching
- **Sub-50ms Latency**: Optimized inverted index for fast searches
- **Faceted Search**: Real-time aggregations for filters (categories, brands, price ranges)
- **Autocomplete**: Completion suggester for instant suggestions
- **Relevance Scoring**: TF-IDF and BM25 algorithms for ranking
- **Horizontal Scalability**: Distributed architecture with sharding
- **Analytics**: Query analytics and search metrics

---

## Elasticsearch Indices Design

### 1. `products` Index
**Purpose**: Main product search index synced from Product Service

#### Index Settings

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
      // Identifiers
      "product_id": {
        "type": "keyword"
      },
      "sku": {
        "type": "keyword",
        "boost": 2.0
      },
      
      // Product Name (multi-field for different search strategies)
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
      
      // Description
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
      
      // Brand (keyword for exact match + text for search)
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
      
      // Categories (nested for hierarchical facets)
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
      
      // Pricing (for range filters and sorting)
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
      
      // Inventory
      "in_stock": {
        "type": "boolean"
      },
      "stock_quantity": {
        "type": "integer"
      },
      "backorder_allowed": {
        "type": "boolean"
      },
      
      // Reviews & Ratings
      "rating": {
        "type": "float",
        "doc_values": true
      },
      "review_count": {
        "type": "integer"
      },
      
      // Product Attributes (dynamic for flexible filters)
      "attributes": {
        "type": "object",
        "enabled": true,
        "dynamic": true
      },
      
      // Tags (for keyword search)
      "tags": {
        "type": "keyword",
        "boost": 1.5
      },
      
      // SEO
      "seo_keywords": {
        "type": "text",
        "analyzer": "product_name_analyzer",
        "boost": 1.0
      },
      
      // Product Status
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
      
      // Images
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
      
      // Analytics (for popularity boosting)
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
      
      // Popularity Score (computed field)
      "popularity_score": {
        "type": "float",
        "doc_values": true
      },
      
      // Timestamps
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
      
      // Geolocation (for location-based search)
      "location": {
        "type": "geo_point"
      }
    }
  }
}
```

#### Index Lifecycle Policy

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

### 2. `suggestions` Index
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
  "created_at": "2024-01-15T10:00:00Z"
}
```

---

### 3. `search_analytics` Index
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

### 4. `categories` Index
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

## Redis Cache Schema

### Cache Keys Structure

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

### Cache Implementation

```javascript
// cache/searchCache.js
const redis = require('redis');
const client = redis.createClient({
  host: process.env.REDIS_HOST || 'localhost',
  port: process.env.REDIS_PORT || 6379,
  password: process.env.REDIS_PASSWORD
});

class SearchCache {
  static async cacheSearchResults(query, filters, page, results) {
    const key = this.generateCacheKey(query, filters, page);
    await client.setEx(key, 900, JSON.stringify(results)); // 15 min TTL
  }
  
  static async getCachedSearchResults(query, filters, page) {
    const key = this.generateCacheKey(query, filters, page);
    const cached = await client.get(key);
    return cached ? JSON.parse(cached) : null;
  }
  
  static generateCacheKey(query, filters, page) {
    const queryHash = crypto.createHash('md5')
      .update(JSON.stringify({ query, filters }))
      .digest('hex');
    return `search:query:${queryHash}:page:${page}`;
  }
  
  static async cacheAutocomplete(prefix, suggestions) {
    const key = `autocomplete:${prefix.toLowerCase()}`;
    await client.setEx(key, 1800, JSON.stringify(suggestions)); // 30 min TTL
  }
  
  static async trackPopularSearch(query) {
    const key = `popular:searches:${new Date().toISOString().slice(0, 10)}`;
    await client.zIncrBy(key, 1, query);
    await client.expire(key, 86400); // 24 hours
  }
}
```

---

## Search Query Examples

### 1. Full-Text Search with Filters

```json
{
  "query": {
    "bool": {
      "must": [
        {
          "multi_match": {
            "query": "dell laptop",
            "fields": [
              "name^3",
              "brand^2.5",
              "short_description^2",
              "description^1.5",
              "tags^1.5",
              "seo_keywords"
            ],
            "type": "best_fields",
            "fuzziness": "AUTO",
            "operator": "and"
          }
        }
      ],
      "filter": [
        { "term": { "status": "active" } },
        { "term": { "visibility": "visible" } },
        { "term": { "in_stock": true } },
        { "range": { "price.sale": { "gte": 500, "lte": 2000 } } },
        { "terms": { "brand": ["dell", "hp", "lenovo"] } },
        {
          "nested": {
            "path": "categories",
            "query": {
              "term": { "categories.name": "laptops" }
            }
          }
        }
      ],
      "should": [
        { "term": { "featured": { "value": true, "boost": 1.5 } } },
        { "term": { "is_bestseller": { "value": true, "boost": 1.3 } } }
      ]
    }
  },
  "sort": [
    { "_score": { "order": "desc" } },
    { "popularity_score": { "order": "desc" } }
  ],
  "from": 0,
  "size": 24,
  "track_total_hits": true,
  "highlight": {
    "fields": {
      "name": {},
      "description": {}
    }
  },
  "aggs": {
    "brands": {
      "terms": { "field": "brand", "size": 20 }
    },
    "price_ranges": {
      "range": {
        "field": "price.sale",
        "ranges": [
          { "to": 500 },
          { "from": 500, "to": 1000 },
          { "from": 1000, "to": 2000 },
          { "from": 2000 }
        ]
      }
    },
    "categories": {
      "nested": { "path": "categories" },
      "aggs": {
        "category_names": {
          "terms": { "field": "categories.name", "size": 10 }
        }
      }
    },
    "ratings": {
      "histogram": {
        "field": "rating",
        "interval": 1,
        "min_doc_count": 0
      }
    }
  }
}
```

### 2. Autocomplete Suggestion

```json
{
  "suggest": {
    "product_suggest": {
      "prefix": "dell xp",
      "completion": {
        "field": "name.suggest",
        "size": 10,
        "skip_duplicates": true,
        "fuzzy": {
          "fuzziness": "AUTO"
        },
        "contexts": {
          "category": ["electronics", "laptops"]
        }
      }
    }
  }
}
```

### 3. Faceted Search (Category Drill-Down)

```json
{
  "query": {
    "bool": {
      "filter": [
        { "term": { "category_ids": "electronics" } },
        { "term": { "status": "active" } }
      ]
    }
  },
  "size": 0,
  "aggs": {
    "sub_categories": {
      "terms": { "field": "category_names", "size": 50 }
    },
    "brands": {
      "terms": { "field": "brand", "size": 20 }
    },
    "price_stats": {
      "stats": { "field": "price.sale" }
    },
    "stock_status": {
      "terms": { "field": "in_stock" }
    }
  }
}
```

### 4. Popular Products (Trending)

```json
{
  "query": {
    "function_score": {
      "query": {
        "bool": {
          "filter": [
            { "term": { "status": "active" } },
            { "term": { "in_stock": true } }
          ]
        }
      },
      "functions": [
        {
          "field_value_factor": {
            "field": "popularity_score",
            "factor": 1.2,
            "modifier": "log1p"
          }
        },
        {
          "gauss": {
            "created_at": {
              "origin": "now",
              "scale": "30d",
              "decay": 0.5
            }
          }
        }
      ],
      "score_mode": "multiply",
      "boost_mode": "multiply"
    }
  },
  "sort": [{ "_score": "desc" }],
  "size": 20
}
```

---

## Elasticsearch Configuration

### elasticsearch.yml

```yaml
cluster.name: ecommerce-search-cluster
node.name: search-node-1

# Network
network.host: 0.0.0.0
http.port: 9200
transport.port: 9300

# Paths
path.data: /var/lib/elasticsearch
path.logs: /var/log/elasticsearch

# Memory
bootstrap.memory_lock: true

# Discovery
discovery.seed_hosts: ["search-node-1:9300", "search-node-2:9300"]
cluster.initial_master_nodes: ["search-node-1", "search-node-2"]

# Performance
thread_pool.search.size: 30
thread_pool.search.queue_size: 1000

# Security
xpack.security.enabled: true
xpack.security.transport.ssl.enabled: true
```

### JVM Options

```bash
# Heap size (50% of available RAM, max 32GB)
-Xms8g
-Xmx8g

# GC settings
-XX:+UseG1GC
-XX:MaxGCPauseMillis=200
```

---

## Synchronization Strategy

### Real-Time Sync via Kafka

```javascript
// consumers/productSyncConsumer.js
const kafka = require('kafkajs');
const { Client } = require('@elastic/elasticsearch');

const esClient = new Client({ node: 'http://elasticsearch:9200' });

const consumer = kafka.consumer({ groupId: 'search-sync-group' });

async function syncProductToElasticsearch(event) {
  const { event_type, payload } = event;
  
  switch (event_type) {
    case 'product.created':
    case 'product.updated':
      await esClient.index({
        index: 'products',
        id: payload.product_id,
        document: transformProductForSearch(payload),
        refresh: 'wait_for'
      });
      break;
      
    case 'product.deleted':
      await esClient.delete({
        index: 'products',
        id: payload.product_id
      });
      break;
  }
}

function transformProductForSearch(product) {
  return {
    product_id: product._id,
    sku: product.sku,
    name: product.name,
    description: product.description,
    brand: product.brand,
    categories: product.categories,
    price: product.price,
    in_stock: product.inventory?.in_stock || false,
    rating: product.reviews?.average_rating || 0,
    review_count: product.reviews?.total_reviews || 0,
    popularity_score: calculatePopularityScore(product),
    created_at: product.created_at,
    updated_at: product.updated_at
  };
}

function calculatePopularityScore(product) {
  const { analytics } = product;
  return (
    (analytics.view_count * 0.1) +
    (analytics.purchase_count * 10) +
    (analytics.cart_add_count * 2) +
    (analytics.wishlist_count * 0.5)
  );
}
```

### Bulk Reindexing

```bash
# Full reindex from MongoDB to Elasticsearch
POST _reindex
{
  "source": {
    "remote": {
      "host": "http://product-service:3001",
      "path": "/api/v1/products/export"
    }
  },
  "dest": {
    "index": "products"
  }
}
```

---

## Monitoring & Alerts

### Key Metrics

```bash
# Cluster health
GET /_cluster/health

# Index stats
GET /products/_stats

# Search performance
GET /products/_search_shards

# Slow query log
GET /products/_settings/index.search.slowlog.*
```

### Prometheus Metrics

```yaml
# Elasticsearch exporter metrics
elasticsearch_cluster_health_status
elasticsearch_indices_search_query_time_seconds
elasticsearch_indices_search_query_total
elasticsearch_indices_indexing_index_time_seconds_total
```

---

## Summary

**Primary Storage**: Elasticsearch 8.0+  
**Cache Layer**: Redis  
**Sync Method**: Kafka event streaming  
**Search Latency**: <50ms (95th percentile)  
**Throughput**: 10,000 searches/sec  
**Index Size** (100K products): ~5GB  
**Availability**: 99.95% with replica shards  

**Best Practices Implemented**:
✅ Multi-field analysis for relevance  
✅ Autocomplete with context-aware suggestions  
✅ Faceted search with aggregations  
✅ Synonym handling for better UX  
✅ Fuzzy matching for typo tolerance  
✅ Function scoring for personalization  
✅ Caching for performance  
✅ Real-time sync via Kafka  
✅ Search analytics tracking  
✅ Zero-result query monitoring
