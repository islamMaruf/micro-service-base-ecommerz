# Performance Tuning Configuration

Complete performance optimization configuration for all system components.

## 1. Timeout Configuration

### Kong API Gateway Timeouts

```yaml
# kong-timeouts.yaml
apiVersion: configuration.konghq.com/v1
kind: KongIngress
metadata:
  name: service-timeouts
  namespace: gateway
upstream:
  hash_on: ip
  hash_fallback: none
  slots: 10000
proxy:
  connect_timeout: 5000      # 5 seconds to establish connection
  read_timeout: 30000        # 30 seconds to read response
  write_timeout: 30000       # 30 seconds to write request
  retries: 3
route:
  preserve_host: true
  protocols:
    - https
  https_redirect_status_code: 301
```

### Istio VirtualService Timeouts

```yaml
# istio-timeouts.yaml
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: user-service
  namespace: services
spec:
  hosts:
  - user-service
  http:
  - timeout: 10s              # Total request timeout
    retries:
      attempts: 3
      perTryTimeout: 3s       # Timeout per retry attempt
      retryOn: 5xx,reset,connect-failure,refused-stream
    match:
    - uri:
        prefix: /api/v1/users
    route:
    - destination:
        host: user-service
        port:
          number: 8001
---
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: order-service
  namespace: services
spec:
  hosts:
  - order-service
  http:
  - timeout: 15s              # Higher timeout for order creation
    retries:
      attempts: 2             # Fewer retries for idempotent operations
      perTryTimeout: 7s
      retryOn: 5xx,reset,connect-failure
    route:
    - destination:
        host: order-service
        port:
          number: 8002
---
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: payment-service
  namespace: services
spec:
  hosts:
  - payment-service
  http:
  - timeout: 30s              # Long timeout for external payment gateway
    retries:
      attempts: 1             # No retries for payment (must be idempotent)
      perTryTimeout: 30s
    route:
    - destination:
        host: payment-service
        port:
          number: 8003
```

### Istio Circuit Breaker

```yaml
# istio-circuit-breaker.yaml
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: user-service-circuit-breaker
  namespace: services
spec:
  host: user-service
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 100
      http:
        http1MaxPendingRequests: 50
        http2MaxRequests: 100
        maxRequestsPerConnection: 2
        maxRetries: 3
    outlierDetection:
      consecutive5xxErrors: 5
      interval: 30s
      baseEjectionTime: 30s
      maxEjectionPercent: 50
      minHealthPercent: 40
    loadBalancer:
      simple: LEAST_REQUEST
---
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: payment-service-circuit-breaker
  namespace: services
spec:
  host: payment-service
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 50
      http:
        http1MaxPendingRequests: 10
        http2MaxRequests: 50
        maxRequestsPerConnection: 1
    outlierDetection:
      consecutive5xxErrors: 3    # More aggressive for critical service
      interval: 10s
      baseEjectionTime: 60s
      maxEjectionPercent: 30
```

## 2. Database Performance Tuning

### MySQL Configuration

```ini
# mysql-config.cnf
[mysqld]
# General
max_connections = 1000
max_connect_errors = 100
table_open_cache = 2000
max_allowed_packet = 256M
thread_cache_size = 50
tmp_table_size = 64M
max_heap_table_size = 64M

# Query Cache (disabled in MySQL 8.0+)
query_cache_type = 0
query_cache_size = 0

# InnoDB Settings
innodb_buffer_pool_size = 8G          # 50-70% of total RAM
innodb_buffer_pool_instances = 8
innodb_log_file_size = 512M
innodb_log_buffer_size = 16M
innodb_flush_log_at_trx_commit = 2    # Performance over durability (acceptable for most cases)
innodb_flush_method = O_DIRECT
innodb_file_per_table = 1
innodb_open_files = 2000
innodb_io_capacity = 2000
innodb_io_capacity_max = 4000
innodb_read_io_threads = 8
innodb_write_io_threads = 8
innodb_thread_concurrency = 0
innodb_adaptive_hash_index = ON
innodb_change_buffering = all

# Slow Query Log
slow_query_log = 1
slow_query_log_file = /var/log/mysql/slow-query.log
long_query_time = 1                   # Log queries slower than 1 second
log_queries_not_using_indexes = 1

# Binary Logging (for replication)
log_bin = mysql-bin
binlog_format = ROW
binlog_expire_logs_seconds = 604800   # 7 days
sync_binlog = 1

# Replication
server_id = 1
gtid_mode = ON
enforce_gtid_consistency = ON
relay_log = relay-bin
relay_log_recovery = ON
```

```yaml
# mysql-statefulset.yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mysql-user-service
  namespace: databases
spec:
  serviceName: mysql-user-service
  replicas: 3
  template:
    spec:
      containers:
      - name: mysql
        image: mysql:8.0
        resources:
          requests:
            memory: "16Gi"
            cpu: "4"
          limits:
            memory: "16Gi"
            cpu: "8"
        env:
        - name: MYSQL_ROOT_PASSWORD
          valueFrom:
            secretKeyRef:
              name: mysql-secrets
              key: root-password
        volumeMounts:
        - name: config
          mountPath: /etc/mysql/conf.d
        - name: data
          mountPath: /var/lib/mysql
      volumes:
      - name: config
        configMap:
          name: mysql-config
  volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: ["ReadWriteOnce"]
      storageClassName: fast-ssd
      resources:
        requests:
          storage: 500Gi
```

### MySQL Query Optimization

```sql
-- Add indexes for common queries
-- User Service
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_created_at ON users(created_at DESC);
CREATE INDEX idx_users_status ON users(status);

-- Order Service
CREATE INDEX idx_orders_user_id ON orders(user_id);
CREATE INDEX idx_orders_created_at ON orders(created_at DESC);
CREATE INDEX idx_orders_status ON orders(status);
CREATE INDEX idx_orders_user_created ON orders(user_id, created_at DESC);

-- Composite index for common filter
CREATE INDEX idx_orders_user_status_created ON orders(user_id, status, created_at DESC);

-- Order Items
CREATE INDEX idx_order_items_order_id ON order_items(order_id);
CREATE INDEX idx_order_items_product_id ON order_items(product_id);

-- Payment Service
CREATE INDEX idx_transactions_order_id ON transactions(order_id);
CREATE INDEX idx_transactions_status ON transactions(status);
CREATE INDEX idx_transactions_created_at ON transactions(created_at DESC);

-- Analyze tables regularly
ANALYZE TABLE users;
ANALYZE TABLE orders;
ANALYZE TABLE order_items;
ANALYZE TABLE transactions;
```

### MongoDB Performance Configuration

```yaml
# mongodb-config.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: mongodb-config
  namespace: databases
data:
  mongod.conf: |
    storage:
      dbPath: /data/db
      journal:
        enabled: true
      wiredTiger:
        engineConfig:
          cacheSizeGB: 8              # 50% of RAM
          journalCompressor: snappy
        collectionConfig:
          blockCompressor: snappy
        indexConfig:
          prefixCompression: true
    
    systemLog:
      destination: file
      path: /var/log/mongodb/mongod.log
      logAppend: true
      component:
        query:
          verbosity: 1
    
    net:
      port: 27017
      maxIncomingConnections: 10000
      compression:
        compressors: snappy,zstd
    
    operationProfiling:
      mode: slowOp
      slowOpThresholdMs: 100
      slowOpSampleRate: 0.5
    
    replication:
      replSetName: rs0
      oplogSizeMB: 10240              # 10GB oplog
    
    setParameter:
      cursorTimeoutMillis: 600000     # 10 minutes
      transactionLifetimeLimitSeconds: 60
```

```javascript
// MongoDB indexes
// Product Service
db.products.createIndex({ "name": "text", "description": "text" });
db.products.createIndex({ "category": 1, "created_at": -1 });
db.products.createIndex({ "price": 1 });
db.products.createIndex({ "status": 1 });
db.products.createIndex({ "tags": 1 });

// Composite index for common queries
db.products.createIndex({ "category": 1, "status": 1, "price": 1 });

// Inventory Service
db.inventory.createIndex({ "product_id": 1 }, { unique: true });
db.inventory.createIndex({ "quantity": 1 });
db.inventory.createIndex({ "updated_at": -1 });

// Review Service
db.reviews.createIndex({ "product_id": 1, "created_at": -1 });
db.reviews.createIndex({ "user_id": 1 });
db.reviews.createIndex({ "rating": 1 });

// Compound index for review aggregation
db.reviews.createIndex({ "product_id": 1, "rating": 1, "created_at": -1 });
```

### Redis Performance Configuration

```conf
# redis.conf
# Memory
maxmemory 8gb
maxmemory-policy allkeys-lru

# Persistence
save 900 1
save 300 10
save 60 10000
stop-writes-on-bgsave-error yes
rdbcompression yes
rdbchecksum yes

# AOF
appendonly yes
appendfilename "appendonly.aof"
appendfsync everysec
no-appendfsync-on-rewrite no
auto-aof-rewrite-percentage 100
auto-aof-rewrite-min-size 64mb

# Networking
tcp-backlog 511
timeout 300
tcp-keepalive 300
maxclients 10000

# Slow log
slowlog-log-slower-than 10000
slowlog-max-len 128

# Cluster
cluster-enabled yes
cluster-config-file nodes.conf
cluster-node-timeout 15000
cluster-replica-validity-factor 10
cluster-migration-barrier 1
```

## 3. Kafka Performance Tuning

### Kafka Broker Configuration

```properties
# server.properties
# Broker
broker.id=0
num.network.threads=8
num.io.threads=16
socket.send.buffer.bytes=102400
socket.receive.buffer.bytes=102400
socket.request.max.bytes=104857600

# Log Configuration
num.partitions=10                          # Default partitions per topic
default.replication.factor=3
min.insync.replicas=2
log.retention.hours=168                    # 7 days
log.segment.bytes=1073741824              # 1GB
log.retention.check.interval.ms=300000

# Performance
compression.type=lz4                       # Best performance
message.max.bytes=1048576                 # 1MB max message
replica.lag.time.max.ms=10000

# Replication
replica.fetch.max.bytes=1048576
replica.fetch.wait.max.ms=500
replica.high.watermark.checkpoint.interval.ms=5000

# Log Flush
log.flush.interval.messages=10000
log.flush.interval.ms=1000

# ZooKeeper
zookeeper.connection.timeout.ms=18000

# Group Coordinator
group.initial.rebalance.delay.ms=3000
offsets.topic.replication.factor=3
transaction.state.log.replication.factor=3
transaction.state.log.min.isr=2
```

### Kafka Topic Configuration

```yaml
# kafka-topics.yaml
apiVersion: kafka.strimzi.io/v1beta2
kind: KafkaTopic
metadata:
  name: order-events
  namespace: kafka
spec:
  partitions: 20                           # Scale based on throughput
  replicas: 3
  config:
    compression.type: lz4
    cleanup.policy: delete
    retention.ms: 604800000                # 7 days
    segment.bytes: 1073741824
    min.insync.replicas: 2
    message.timestamp.type: CreateTime
    max.message.bytes: 1048576
---
apiVersion: kafka.strimzi.io/v1beta2
kind: KafkaTopic
metadata:
  name: payment-events
  namespace: kafka
spec:
  partitions: 10
  replicas: 3
  config:
    compression.type: lz4
    cleanup.policy: delete
    retention.ms: 2592000000               # 30 days (compliance)
    min.insync.replicas: 2
---
apiVersion: kafka.strimzi.io/v1beta2
kind: KafkaTopic
metadata:
  name: inventory-events
  namespace: kafka
spec:
  partitions: 15
  replicas: 3
  config:
    compression.type: lz4
    cleanup.policy: compact                # Compaction for latest state
    min.cleanable.dirty.ratio: 0.5
    delete.retention.ms: 86400000          # 1 day
```

### Kafka Producer Configuration

```go
// Go Kafka producer with performance tuning
package kafka

import (
    "github.com/segmentio/kafka-go"
    "github.com/segmentio/kafka-go/compress"
)

func NewProducer(brokers []string, topic string) *kafka.Writer {
    return &kafka.Writer{
        Addr:     kafka.TCP(brokers...),
        Topic:    topic,
        Balancer: &kafka.LeastBytes{},
        
        // Performance tuning
        Compression: compress.Lz4,
        BatchSize:   100,                   // Batch up to 100 messages
        BatchBytes:  1048576,               // Or 1MB, whichever comes first
        BatchTimeout: 10 * time.Millisecond,
        
        // Reliability
        RequiredAcks: kafka.RequireOne,     // Wait for leader acknowledgment
        Async:        false,                // Synchronous for reliability
        
        // Connection pooling
        MaxAttempts:      3,
        WriteTimeout:     10 * time.Second,
        ReadTimeout:      10 * time.Second,
        
        // Compression
        CompressionCodec: compress.NewLz4Codec(),
    }
}
```

### Kafka Consumer Configuration

```go
// Go Kafka consumer with performance tuning
func NewConsumer(brokers []string, topic string, groupID string) *kafka.Reader {
    return kafka.NewReader(kafka.ReaderConfig{
        Brokers:        brokers,
        Topic:          topic,
        GroupID:        groupID,
        
        // Performance
        MinBytes:       1024,               // Wait for at least 1KB
        MaxBytes:       10485760,           // Read up to 10MB
        MaxWait:        100 * time.Millisecond,
        CommitInterval: 1 * time.Second,
        
        // Partition assignment
        StartOffset:    kafka.LastOffset,
        
        // Connection pooling
        ReadBackoffMin: 100 * time.Millisecond,
        ReadBackoffMax: 1 * time.Second,
        
        // Concurrency
        QueueCapacity:  100,
        
        // Error handling
        ErrorLogger: kafka.LoggerFunc(logError),
    })
}
```

## 4. Elasticsearch Performance Tuning

```yaml
# elasticsearch-config.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: elasticsearch-config
  namespace: databases
data:
  elasticsearch.yml: |
    cluster.name: ecommerce-search
    node.name: ${HOSTNAME}
    
    # Performance
    indices.memory.index_buffer_size: 30%
    indices.queries.cache.size: 20%
    indices.fielddata.cache.size: 40%
    
    # Thread pools
    thread_pool:
      search:
        size: 30
        queue_size: 1000
      write:
        size: 30
        queue_size: 500
      get:
        size: 10
        queue_size: 500
    
    # Circuit breakers
    indices.breaker.total.limit: 70%
    indices.breaker.request.limit: 40%
    indices.breaker.fielddata.limit: 40%
    
    # Discovery
    discovery.seed_hosts:
      - elasticsearch-0
      - elasticsearch-1
      - elasticsearch-2
    cluster.initial_master_nodes:
      - elasticsearch-0
      - elasticsearch-1
      - elasticsearch-2
```

```json
// Product search index configuration
{
  "settings": {
    "number_of_shards": 5,
    "number_of_replicas": 2,
    "refresh_interval": "5s",
    "max_result_window": 10000,
    "analysis": {
      "analyzer": {
        "product_analyzer": {
          "type": "custom",
          "tokenizer": "standard",
          "filter": ["lowercase", "stop", "snowball"]
        }
      }
    }
  },
  "mappings": {
    "properties": {
      "name": {
        "type": "text",
        "analyzer": "product_analyzer",
        "fields": {
          "keyword": { "type": "keyword" }
        }
      },
      "description": {
        "type": "text",
        "analyzer": "product_analyzer"
      },
      "category": { "type": "keyword" },
      "price": { "type": "double" },
      "tags": { "type": "keyword" },
      "created_at": { "type": "date" }
    }
  }
}
```

## 5. Application-Level Performance

### Go Service Connection Pooling

```go
// Database connection pool
func NewMySQLDB(dsn string) (*sql.DB, error) {
    db, err := sql.Open("mysql", dsn)
    if err != nil {
        return nil, err
    }
    
    // Connection pool settings
    db.SetMaxOpenConns(100)               // Maximum connections
    db.SetMaxIdleConns(25)                // Idle connections
    db.SetConnMaxLifetime(5 * time.Minute)
    db.SetConnMaxIdleTime(2 * time.Minute)
    
    return db, nil
}

// HTTP client with connection pooling
func NewHTTPClient() *http.Client {
    return &http.Client{
        Timeout: 30 * time.Second,
        Transport: &http.Transport{
            MaxIdleConns:        100,
            MaxIdleConnsPerHost: 20,
            MaxConnsPerHost:     100,
            IdleConnTimeout:     90 * time.Second,
            TLSHandshakeTimeout: 10 * time.Second,
            ExpectContinueTimeout: 1 * time.Second,
            
            // Disable keep-alives if needed
            DisableKeepAlives: false,
        },
    }
}
```

### Laravel Query Optimization

```php
// config/database.php
'mysql' => [
    'driver' => 'mysql',
    'options' => [
        PDO::ATTR_PERSISTENT => true,              // Persistent connections
        PDO::MYSQL_ATTR_USE_BUFFERED_QUERY => true,
    ],
    'pool' => [
        'min_connections' => 10,
        'max_connections' => 100,
        'connect_timeout' => 10,
        'wait_timeout' => 3,
        'heartbeat' => 60,
        'max_idle_time' => 120,
    ],
];

// Eager loading to prevent N+1 queries
$orders = Order::with(['items.product', 'user', 'payment'])
    ->where('status', 'completed')
    ->get();

// Chunking for large datasets
Order::where('created_at', '<', now()->subDays(30))
    ->chunk(1000, function ($orders) {
        foreach ($orders as $order) {
            // Process order
        }
    });

// Query caching
$products = Cache::remember('featured_products', 3600, function () {
    return Product::where('featured', true)
        ->with('category')
        ->get();
});
```

This performance configuration provides:
- ✅ Kong/Istio timeout configuration
- ✅ Circuit breaker patterns
- ✅ MySQL query optimization and indexing
- ✅ MongoDB performance tuning
- ✅ Redis caching configuration
- ✅ Kafka producer/consumer tuning
- ✅ Elasticsearch sharding and thread pools
- ✅ Application-level connection pooling
- ✅ Database query optimization strategies
