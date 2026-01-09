# Database Configuration & Transaction Management

Complete database configuration with transaction isolation levels, connection pooling, and performance tuning.

## MySQL Transaction Isolation Configuration

### User Service Database Configuration

```yaml
# config/database/user-service-mysql.yaml
mysql:
  host: mysql-user-service
  port: 3306
  database: user_db
  
  connection_pool:
    max_connections: 50
    min_connections: 10
    max_idle_time: 300s
    connection_timeout: 30s
    
  transaction_isolation:
    default: READ_COMMITTED
    operations:
      user_registration: SERIALIZABLE  # Prevent duplicate emails
      user_update: READ_COMMITTED
      address_operations: READ_COMMITTED
      wishlist_operations: READ_COMMITTED
  
  slow_query_log:
    enabled: true
    threshold: 1000ms  # Log queries > 1s
    
  performance:
    query_cache_size: 256MB
    innodb_buffer_pool_size: 2GB
    max_allowed_packet: 64MB
```

**Laravel Implementation**:

```php
// config/database.php
'connections' => [
    'mysql' => [
        'driver' => 'mysql',
        'host' => env('DB_HOST', 'mysql-user-service'),
        'database' => env('DB_DATABASE', 'user_db'),
        'username' => env('DB_USERNAME', 'user_service'),
        'password' => env('DB_PASSWORD'),
        'charset' => 'utf8mb4',
        'collation' => 'utf8mb4_unicode_ci',
        'prefix' => '',
        'strict' => true,
        'engine' => 'InnoDB',
        'options' => [
            PDO::ATTR_PERSISTENT => false,
            PDO::ATTR_EMULATE_PREPARES => false,
        ],
        // Connection pooling via PHP-FPM/Swoole
        'pool' => [
            'min' => 10,
            'max' => 50,
            'idle_timeout' => 300,
        ],
    ],
],

// Custom transaction isolation levels
'transaction_levels' => [
    'default' => 'READ COMMITTED',
    'registration' => 'SERIALIZABLE',
];
```

```php
// app/Services/UserRegistrationService.php
namespace App\Services;

use Illuminate\Support\Facades\DB;
use App\Models\User;

class UserRegistrationService
{
    public function register(array $data): User
    {
        // Use SERIALIZABLE for registration to prevent duplicate emails
        return DB::transaction(function () use ($data) {
            // Set isolation level
            DB::statement('SET TRANSACTION ISOLATION LEVEL SERIALIZABLE');
            
            // Check if email exists (within transaction)
            $exists = User::where('email', $data['email'])->exists();
            if ($exists) {
                throw new \Exception('Email already registered');
            }
            
            // Create user
            $user = User::create([
                'email' => $data['email'],
                'password' => bcrypt($data['password']),
                'name' => $data['name'],
            ]);
            
            // Publish event via outbox
            $this->publishUserRegisteredEvent($user);
            
            return $user;
        });
    }
}
```

### Order Service Database Configuration

```yaml
# config/database/order-service-mysql.yaml
mysql:
  host: mysql-order-service
  port: 3306
  database: order_db
  
  connection_pool:
    max_connections: 100
    min_connections: 20
    max_idle_time: 300s
    connection_timeout: 30s
  
  transaction_isolation:
    default: READ_COMMITTED
    operations:
      order_creation: REPEATABLE_READ  # Prevent phantom reads
      order_update: READ_COMMITTED
      order_status_change: READ_COMMITTED
  
  performance:
    innodb_lock_wait_timeout: 50s
    max_connections: 1000
    slow_query_log: enabled
    long_query_time: 1  # seconds
```

**Go Implementation**:

```go
// internal/database/mysql.go
package database

import (
    "database/sql"
    "time"
    
    _ "github.com/go-sql-driver/mysql"
)

type MySQLConfig struct {
    Host             string
    Port             int
    Database         string
    Username         string
    Password         string
    MaxOpenConns     int
    MaxIdleConns     int
    ConnMaxLifetime  time.Duration
    ConnMaxIdleTime  time.Duration
}

func NewMySQLConnection(cfg MySQLConfig) (*sql.DB, error) {
    dsn := fmt.Sprintf("%s:%s@tcp(%s:%d)/%s?parseTime=true&loc=Local",
        cfg.Username, cfg.Password, cfg.Host, cfg.Port, cfg.Database)
    
    db, err := sql.Open("mysql", dsn)
    if err != nil {
        return nil, err
    }
    
    // Connection pool settings
    db.SetMaxOpenConns(cfg.MaxOpenConns)      // Default: 100
    db.SetMaxIdleConns(cfg.MaxIdleConns)      // Default: 20
    db.SetConnMaxLifetime(cfg.ConnMaxLifetime) // Default: 1 hour
    db.SetConnMaxIdleTime(cfg.ConnMaxIdleTime) // Default: 5 minutes
    
    return db, nil
}

// Transaction isolation level enum
type IsolationLevel string

const (
    ReadUncommitted IsolationLevel = "READ UNCOMMITTED"
    ReadCommitted   IsolationLevel = "READ COMMITTED"
    RepeatableRead  IsolationLevel = "REPEATABLE READ"
    Serializable    IsolationLevel = "SERIALIZABLE"
)

// Execute with specific isolation level
func ExecuteWithIsolation(db *sql.DB, level IsolationLevel, fn func(*sql.Tx) error) error {
    tx, err := db.Begin()
    if err != nil {
        return err
    }
    defer tx.Rollback()
    
    // Set isolation level
    _, err = tx.Exec(fmt.Sprintf("SET TRANSACTION ISOLATION LEVEL %s", level))
    if err != nil {
        return err
    }
    
    // Execute business logic
    if err := fn(tx); err != nil {
        return err
    }
    
    return tx.Commit()
}
```

```go
// internal/service/order_service.go
package service

import (
    "context"
    "database/sql"
    "order-service/internal/database"
    "order-service/internal/models"
)

type OrderService struct {
    db *sql.DB
}

func (s *OrderService) CreateOrder(ctx context.Context, req *CreateOrderRequest) (*models.Order, error) {
    var order *models.Order
    
    // Use REPEATABLE READ for order creation
    err := database.ExecuteWithIsolation(s.db, database.RepeatableRead, func(tx *sql.Tx) error {
        // Create order
        result, err := tx.ExecContext(ctx, `
            INSERT INTO orders (user_id, total_amount, status, created_at)
            VALUES (?, ?, ?, NOW())
        `, req.UserID, req.TotalAmount, "PENDING")
        
        if err != nil {
            return err
        }
        
        orderID, _ := result.LastInsertId()
        
        // Insert order items within same transaction
        for _, item := range req.Items {
            _, err := tx.ExecContext(ctx, `
                INSERT INTO order_items (order_id, product_id, quantity, price)
                VALUES (?, ?, ?, ?)
            `, orderID, item.ProductID, item.Quantity, item.Price)
            
            if err != nil {
                return err
            }
        }
        
        // Write to outbox for event publishing
        _, err = tx.ExecContext(ctx, `
            INSERT INTO outbox_events (aggregate_id, event_type, payload, created_at)
            VALUES (?, ?, ?, NOW())
        `, orderID, "order.created", orderPayload)
        
        // Fetch created order
        order, err = s.getOrderByID(tx, orderID)
        return err
    })
    
    return order, err
}
```

### Payment Service Database Configuration

```yaml
# config/database/payment-service-mysql.yaml
mysql:
  host: mysql-payment-service
  port: 3306
  database: payment_db
  
  connection_pool:
    max_connections: 100
    min_connections: 20
    max_idle_time: 300s
    connection_timeout: 30s
  
  transaction_isolation:
    default: SERIALIZABLE  # Critical financial data
    operations:
      payment_processing: SERIALIZABLE
      refund_processing: SERIALIZABLE
      transaction_logging: SERIALIZABLE
  
  audit:
    enabled: true
    log_all_queries: true
    
  performance:
    innodb_lock_wait_timeout: 60s
    innodb_flush_log_at_trx_commit: 1  # Full durability
```

**Go Implementation**:

```go
// internal/service/payment_service.go
package service

func (s *PaymentService) ProcessPayment(ctx context.Context, req *PaymentRequest) (*Payment, error) {
    var payment *Payment
    
    // Use SERIALIZABLE for payment processing (critical financial operation)
    err := database.ExecuteWithIsolation(s.db, database.Serializable, func(tx *sql.Tx) error {
        // Check for duplicate payment attempt (idempotency)
        var exists bool
        err := tx.QueryRowContext(ctx, `
            SELECT EXISTS(SELECT 1 FROM payments WHERE idempotency_key = ?)
        `, req.IdempotencyKey).Scan(&exists)
        
        if err != nil {
            return err
        }
        
        if exists {
            // Return existing payment
            return s.getPaymentByIdempotencyKey(tx, req.IdempotencyKey)
        }
        
        // Create payment record
        result, err := tx.ExecContext(ctx, `
            INSERT INTO payments (
                order_id, user_id, amount, currency, 
                status, gateway, idempotency_key, created_at
            ) VALUES (?, ?, ?, ?, ?, ?, ?, NOW())
        `, req.OrderID, req.UserID, req.Amount, req.Currency, 
           "PENDING", req.Gateway, req.IdempotencyKey)
        
        if err != nil {
            return err
        }
        
        paymentID, _ := result.LastInsertId()
        
        // Call external payment gateway (outside transaction scope would be better)
        gatewayResponse, err := s.callPaymentGateway(ctx, req)
        if err != nil {
            // Update status to FAILED
            tx.ExecContext(ctx, `
                UPDATE payments SET status = ?, error_message = ? WHERE id = ?
            `, "FAILED", err.Error(), paymentID)
            return err
        }
        
        // Update payment with gateway response
        _, err = tx.ExecContext(ctx, `
            UPDATE payments 
            SET status = ?, gateway_transaction_id = ?, updated_at = NOW()
            WHERE id = ?
        `, gatewayResponse.Status, gatewayResponse.TransactionID, paymentID)
        
        // Log transaction
        _, err = tx.ExecContext(ctx, `
            INSERT INTO transactions (
                payment_id, gateway, gateway_transaction_id, 
                amount, status, response_data, created_at
            ) VALUES (?, ?, ?, ?, ?, ?, NOW())
        `, paymentID, req.Gateway, gatewayResponse.TransactionID,
           req.Amount, gatewayResponse.Status, gatewayResponse.RawData)
        
        // Publish event via outbox
        _, err = tx.ExecContext(ctx, `
            INSERT INTO outbox_events (
                aggregate_id, event_type, payload, created_at
            ) VALUES (?, ?, ?, NOW())
        `, paymentID, "payment.completed", paymentEventPayload)
        
        payment, err = s.getPaymentByID(tx, paymentID)
        return err
    })
    
    return payment, err
}

func (s *PaymentService) ProcessRefund(ctx context.Context, paymentID int64, amount float64) error {
    // Use SERIALIZABLE for refund processing
    return database.ExecuteWithIsolation(s.db, database.Serializable, func(tx *sql.Tx) error {
        // Verify payment exists and can be refunded
        var payment Payment
        err := tx.QueryRowContext(ctx, `
            SELECT id, amount, status FROM payments WHERE id = ? FOR UPDATE
        `, paymentID).Scan(&payment.ID, &payment.Amount, &payment.Status)
        
        if err != nil {
            return err
        }
        
        if payment.Status != "COMPLETED" {
            return errors.New("payment not completed, cannot refund")
        }
        
        // Check total refunded amount
        var totalRefunded float64
        tx.QueryRowContext(ctx, `
            SELECT COALESCE(SUM(amount), 0) FROM refunds WHERE payment_id = ?
        `, paymentID).Scan(&totalRefunded)
        
        if totalRefunded + amount > payment.Amount {
            return errors.New("refund amount exceeds payment amount")
        }
        
        // Create refund record
        result, err := tx.ExecContext(ctx, `
            INSERT INTO refunds (
                payment_id, amount, status, reason, created_at
            ) VALUES (?, ?, ?, ?, NOW())
        `, paymentID, amount, "PENDING", req.Reason)
        
        // Update payment status if fully refunded
        if totalRefunded + amount == payment.Amount {
            tx.ExecContext(ctx, `
                UPDATE payments SET status = ? WHERE id = ?
            `, "REFUNDED", paymentID)
        }
        
        // Publish refund event
        refundID, _ := result.LastInsertId()
        _, err = tx.ExecContext(ctx, `
            INSERT INTO outbox_events (
                aggregate_id, event_type, payload, created_at
            ) VALUES (?, ?, ?, NOW())
        `, refundID, "payment.refunded", refundEventPayload)
        
        return err
    })
}
```

## MongoDB Transaction Configuration

### Product Service Configuration

```yaml
# config/database/product-service-mongodb.yaml
mongodb:
  uri: mongodb://mongodb-product-service:27017
  database: product_db
  
  connection_pool:
    max_pool_size: 100
    min_pool_size: 10
    max_idle_time: 300s
  
  transactions:
    default_write_concern: majority
    default_read_concern: majority
    read_preference: primaryPreferred
  
  indexes:
    products:
      - field: sku
        unique: true
      - fields: [category, price]
        name: category_price_idx
      - field: created_at
        name: created_at_idx
  
  performance:
    max_time_ms: 5000  # Query timeout
    cursor_timeout: 600s
```

**Node.js Implementation**:

```javascript
// config/database.js
const { MongoClient, WriteConcern, ReadConcern } = require('mongodb');

class DatabaseConnection {
  constructor() {
    this.client = null;
    this.db = null;
  }

  async connect() {
    const uri = process.env.MONGODB_URI;
    
    this.client = new MongoClient(uri, {
      maxPoolSize: 100,
      minPoolSize: 10,
      maxIdleTimeMS: 300000,
      serverSelectionTimeoutMS: 5000,
      socketTimeoutMS: 45000,
    });

    await this.client.connect();
    this.db = this.client.db('product_db');
    
    console.log('Connected to MongoDB');
  }

  getCollection(name) {
    return this.db.collection(name);
  }

  async withTransaction(callback, options = {}) {
    const session = this.client.startSession();
    
    try {
      const transactionOptions = {
        readConcern: { level: options.readConcern || 'majority' },
        writeConcern: { w: options.writeConcern || 'majority' },
        readPreference: 'primary',
      };

      const result = await session.withTransaction(
        async () => callback(session),
        transactionOptions
      );

      return result;
    } finally {
      await session.endSession();
    }
  }
}

module.exports = new DatabaseConnection();
```

```javascript
// services/productService.js
const db = require('../config/database');

class ProductService {
  async createProduct(productData) {
    return await db.withTransaction(async (session) => {
      const products = db.getCollection('products');
      
      // Check for duplicate SKU
      const existing = await products.findOne(
        { sku: productData.sku },
        { session }
      );
      
      if (existing) {
        throw new Error('Product with this SKU already exists');
      }
      
      // Insert product
      const result = await products.insertOne(
        {
          ...productData,
          created_at: new Date(),
          updated_at: new Date(),
        },
        { session }
      );
      
      // Write to outbox for event publishing
      const outbox = db.getCollection('outbox_events');
      await outbox.insertOne(
        {
          aggregate_id: result.insertedId.toString(),
          event_type: 'product.created',
          payload: productData,
          created_at: new Date(),
          processed: false,
        },
        { session }
      );
      
      return result.insertedId;
    }, { writeConcern: 'majority', readConcern: 'majority' });
  }

  async updateProduct(productId, updates) {
    return await db.withTransaction(async (session) => {
      const products = db.getCollection('products');
      
      const result = await products.findOneAndUpdate(
        { _id: productId },
        { 
          $set: { 
            ...updates, 
            updated_at: new Date() 
          } 
        },
        { 
          session,
          returnDocument: 'after',
        }
      );
      
      if (!result.value) {
        throw new Error('Product not found');
      }
      
      // Publish update event
      const outbox = db.getCollection('outbox_events');
      await outbox.insertOne(
        {
          aggregate_id: productId.toString(),
          event_type: 'product.updated',
          payload: result.value,
          created_at: new Date(),
          processed: false,
        },
        { session }
      );
      
      return result.value;
    });
  }
}

module.exports = new ProductService();
```

### Inventory Service Configuration

```yaml
# config/database/inventory-service-mongodb.yaml
mongodb:
  uri: mongodb://mongodb-inventory-service:27017
  database: inventory_db
  
  connection_pool:
    max_pool_size: 100
    min_pool_size: 20
    max_idle_time: 300s
  
  transactions:
    default_write_concern: majority  # Critical for stock accuracy
    default_read_concern: linearizable  # Must read latest stock
    read_preference: primary  # Always read from primary
  
  indexes:
    inventory:
      - field: sku
        unique: true
      - field: product_id
      - field: warehouse_id
      - fields: [product_id, warehouse_id]
        unique: true
  
  performance:
    max_time_ms: 3000
    enable_retryable_writes: true
```

**Go Implementation**:

```go
// internal/database/mongodb.go
package database

import (
    "context"
    "go.mongodb.org/mongo-driver/mongo"
    "go.mongodb.org/mongo-driver/mongo/options"
    "go.mongodb.org/mongo-driver/mongo/readconcern"
    "go.mongodb.org/mongo-driver/mongo/writeconcern"
)

type MongoDB struct {
    client *mongo.Client
    db     *mongo.Database
}

func NewMongoDB(uri, dbName string) (*MongoDB, error) {
    clientOptions := options.Client().
        ApplyURI(uri).
        SetMaxPoolSize(100).
        SetMinPoolSize(20).
        SetMaxConnIdleTime(300 * time.Second)
    
    client, err := mongo.Connect(context.Background(), clientOptions)
    if err != nil {
        return nil, err
    }
    
    return &MongoDB{
        client: client,
        db:     client.Database(dbName),
    }, nil
}

func (m *MongoDB) WithTransaction(ctx context.Context, fn func(mongo.SessionContext) error, opts *TransactionOptions) error {
    session, err := m.client.StartSession()
    if err != nil {
        return err
    }
    defer session.EndSession(ctx)
    
    // Transaction options
    txnOpts := options.Transaction().
        SetReadConcern(readconcern.Linearizable()).  // Strongest consistency
        SetWriteConcern(writeconcern.New(writeconcern.WMajority())).
        SetReadPreference(readpref.Primary())
    
    _, err = session.WithTransaction(ctx, func(sessCtx mongo.SessionContext) (interface{}, error) {
        return nil, fn(sessCtx)
    }, txnOpts)
    
    return err
}
```

```go
// internal/service/inventory_service.go
package service

type InventoryService struct {
    db *database.MongoDB
}

func (s *InventoryService) ReserveStock(ctx context.Context, req *ReserveStockRequest) error {
    return s.db.WithTransaction(ctx, func(sessCtx mongo.SessionContext) error {
        inventory := s.db.Collection("inventory")
        
        // Read current stock with FOR UPDATE semantics (using findOneAndUpdate)
        filter := bson.M{
            "product_id": req.ProductID,
            "warehouse_id": req.WarehouseID,
        }
        
        var inv Inventory
        err := inventory.FindOne(sessCtx, filter).Decode(&inv)
        if err != nil {
            return err
        }
        
        // Check available stock
        availableStock := inv.Quantity - inv.Reserved
        if availableStock < req.Quantity {
            return errors.New("insufficient stock")
        }
        
        // Reserve stock
        update := bson.M{
            "$inc": bson.M{
                "reserved": req.Quantity,
            },
            "$set": bson.M{
                "updated_at": time.Now(),
            },
        }
        
        result, err := inventory.UpdateOne(sessCtx, filter, update)
        if err != nil {
            return err
        }
        
        if result.ModifiedCount == 0 {
            return errors.New("failed to reserve stock")
        }
        
        // Create reservation record
        reservations := s.db.Collection("reservations")
        _, err = reservations.InsertOne(sessCtx, bson.M{
            "order_id":     req.OrderID,
            "product_id":   req.ProductID,
            "warehouse_id": req.WarehouseID,
            "quantity":     req.Quantity,
            "expires_at":   time.Now().Add(15 * time.Minute),
            "status":       "RESERVED",
            "created_at":   time.Now(),
        })
        
        if err != nil {
            return err
        }
        
        // Publish event via outbox
        outbox := s.db.Collection("outbox_events")
        _, err = outbox.InsertOne(sessCtx, bson.M{
            "aggregate_id": req.ProductID,
            "event_type":   "stock.reserved",
            "payload": bson.M{
                "order_id":   req.OrderID,
                "product_id": req.ProductID,
                "quantity":   req.Quantity,
            },
            "created_at": time.Now(),
            "processed":  false,
        })
        
        return err
    }, nil)
}

func (s *InventoryService) ReleaseStock(ctx context.Context, orderID string) error {
    return s.db.WithTransaction(ctx, func(sessCtx mongo.SessionContext) error {
        reservations := s.db.Collection("reservations")
        inventory := s.db.Collection("inventory")
        
        // Find all reservations for this order
        cursor, err := reservations.Find(sessCtx, bson.M{
            "order_id": orderID,
            "status":   "RESERVED",
        })
        if err != nil {
            return err
        }
        defer cursor.Close(sessCtx)
        
        for cursor.Next(sessCtx) {
            var reservation Reservation
            if err := cursor.Decode(&reservation); err != nil {
                return err
            }
            
            // Release stock
            _, err := inventory.UpdateOne(
                sessCtx,
                bson.M{
                    "product_id":   reservation.ProductID,
                    "warehouse_id": reservation.WarehouseID,
                },
                bson.M{
                    "$inc": bson.M{
                        "reserved": -reservation.Quantity,
                    },
                    "$set": bson.M{
                        "updated_at": time.Now(),
                    },
                },
            )
            if err != nil {
                return err
            }
            
            // Update reservation status
            _, err = reservations.UpdateOne(
                sessCtx,
                bson.M{"_id": reservation.ID},
                bson.M{
                    "$set": bson.M{
                        "status":     "RELEASED",
                        "updated_at": time.Now(),
                    },
                },
            )
            if err != nil {
                return err
            }
        }
        
        // Publish event
        outbox := s.db.Collection("outbox_events")
        _, err = outbox.InsertOne(sessCtx, bson.M{
            "aggregate_id": orderID,
            "event_type":   "stock.released",
            "payload": bson.M{
                "order_id": orderID,
            },
            "created_at": time.Now(),
            "processed":  false,
        })
        
        return err
    }, nil)
}
```

## Database Performance Monitoring

```yaml
# Prometheus metrics for database monitoring
metrics:
  mysql:
    - mysql_global_status_queries
    - mysql_global_status_slow_queries
    - mysql_global_status_threads_connected
    - mysql_global_status_threads_running
    - mysql_global_status_innodb_row_lock_waits
    - mysql_global_status_innodb_row_lock_time
    - mysql_info_schema_processlist_seconds
    
  mongodb:
    - mongodb_connections
    - mongodb_opcounters_total
    - mongodb_op_latencies_histogram
    - mongodb_locks_timeAcquiringMicros
    - mongodb_wiredtiger_cache_bytes
    
  connection_pools:
    - db_connection_pool_size
    - db_connection_pool_idle
    - db_connection_pool_active
    - db_connection_wait_time

alerts:
  - name: HighDatabaseConnections
    expr: mysql_global_status_threads_connected > 800
    severity: warning
    
  - name: SlowQueries
    expr: rate(mysql_global_status_slow_queries[5m]) > 10
    severity: warning
    
  - name: LockWaitTime
    expr: mysql_global_status_innodb_row_lock_time > 10000
    severity: critical
```

This configuration ensures ACID properties, prevents race conditions, and maintains data consistency across all database operations.
