# Inventory Service - Database Design

## Overview
**Service**: Inventory Service  
**Technology**: Go 1.21+  
**Database**: MongoDB 6.0+  
**Cache**: Redis (with distributed locking)  
**Purpose**: Stock management, reservations, multi-warehouse support  
**Port**: 9004

---

## Why MongoDB for Inventory?

- **Flexible Schema**: Different products have varying inventory attributes
- **High Write Throughput**: Frequent stock updates
- **Horizontal Scalability**: Native sharding for large inventories
- **Atomic Operations**: Document-level atomic updates
- **TTL Indexes**: Automatic expiration of reservations
- **Geospatial Queries**: Location-based warehouse routing

---

## MongoDB Collections

### 1. `inventory` Collection
**Purpose**: Main inventory tracking per SKU and warehouse

```javascript
{
  _id: ObjectId("507f1f77bcf86cd799439011"),
  
  // Product identification
  product_id: ObjectId("507f1f77bcf86cd799439012"),
  sku: "LAPTOP-DELL-XPS15-2024",
  variant_id: ObjectId("507f1f77bcf86cd799439013"), // Optional
  
  // Warehouse location
  warehouse_id: "WH-NYC-001",
  warehouse_name: "New York Fulfillment Center",
  warehouse_location: {
    type: "Point",
    coordinates: [-74.0060, 40.7128] // [longitude, latitude]
  },
  
  // Stock levels
  stock: {
    quantity: 150,              // Total available stock
    reserved: 25,               // Reserved for pending orders
    available: 125,             // quantity - reserved
    allocated: 10,              // Allocated to specific orders
    damaged: 3,                 // Damaged/defective units
    in_transit: 50,             // Coming from supplier
    quarantine: 2               // Quality check pending
  },
  
  // Thresholds & alerts
  thresholds: {
    low_stock: 20,
    reorder_point: 30,
    max_stock: 500,
    safety_stock: 15            // Buffer for demand fluctuations
  },
  
  // Reordering
  reorder: {
    automatic: true,
    supplier_id: "SUP-DELL-001",
    supplier_sku: "DELL-XPS15-9530",
    lead_time_days: 7,
    reorder_quantity: 100,
    last_reorder_date: ISODate("2024-01-10T00:00:00Z"),
    next_reorder_date: ISODate("2024-02-01T00:00:00Z")
  },
  
  // Bin location (warehouse organization)
  bin_location: {
    aisle: "A12",
    shelf: "S05",
    bin: "B03",
    zone: "Electronics"
  },
  
  // Product dimensions (for space management)
  dimensions: {
    length: 13.6,
    width: 9.1,
    height: 0.7,
    unit: "inches",
    weight: 4.2,
    weight_unit: "lbs",
    cubic_feet: 0.5
  },
  
  // Inventory tracking
  tracking: {
    batch_number: "BATCH-2024-001",
    lot_number: "LOT-XPS15-2024-Q1",
    serial_numbers: [
      { serial: "SN-XPS15-001", status: "available" },
      { serial: "SN-XPS15-002", status: "reserved" }
    ],
    expiry_date: null,          // For perishable items
    manufactured_date: ISODate("2024-01-01T00:00:00Z")
  },
  
  // Stock movement history (last 10 for quick access)
  recent_movements: [
    {
      type: "stock_in",
      quantity: 50,
      reference: "PO-2024-001",
      timestamp: ISODate("2024-01-15T10:00:00Z"),
      user: "admin_user_123"
    },
    {
      type: "reserved",
      quantity: -5,
      reference: "ORDER-123456",
      timestamp: ISODate("2024-01-15T14:30:00Z"),
      user: "system"
    }
  ],
  
  // Flags & status
  flags: {
    is_active: true,
    is_discontinued: false,
    allow_backorder: false,
    allow_preorder: false,
    track_serial_numbers: true
  },
  
  // Alerts (for low stock notifications)
  alerts: {
    low_stock_alert_sent: false,
    out_of_stock_alert_sent: false,
    last_alert_at: ISODate("2024-01-10T08:00:00Z")
  },
  
  // Performance metrics
  metrics: {
    turnover_rate: 4.5,         // Times per year
    days_on_hand: 81,            // Average days in inventory
    last_sale_date: ISODate("2024-01-15T14:30:00Z"),
    total_sales_quantity: 456,
    return_rate: 0.02            // 2% return rate
  },
  
  // Audit fields
  created_at: ISODate("2024-01-01T00:00:00Z"),
  updated_at: ISODate("2024-01-15T14:30:00Z"),
  last_sync_at: ISODate("2024-01-15T14:30:00Z")
}
```

### Indexes for `inventory` Collection

```javascript
// Unique compound index: one inventory record per SKU per warehouse
db.inventory.createIndex({ sku: 1, warehouse_id: 1 }, { unique: true });

// Product lookup
db.inventory.createIndex({ product_id: 1 });
db.inventory.createIndex({ variant_id: 1 });

// Stock availability
db.inventory.createIndex({ "stock.available": 1 });
db.inventory.createIndex({ sku: 1, "stock.available": 1 });

// Low stock alerts
db.inventory.createIndex({ "stock.available": 1, "thresholds.low_stock": 1 });

// Warehouse queries
db.inventory.createIndex({ warehouse_id: 1 });

// Geospatial index for location-based queries
db.inventory.createIndex({ "warehouse_location": "2dsphere" });

// Active inventory
db.inventory.createIndex({ "flags.is_active": 1, "flags.is_discontinued": 1 });

// Reorder tracking
db.inventory.createIndex({ "reorder.next_reorder_date": 1 });

// Performance queries
db.inventory.createIndex({ "metrics.turnover_rate": 1 });
db.inventory.createIndex({ "metrics.last_sale_date": 1 });
```

---

### 2. `reservations` Collection
**Purpose**: Temporary stock reservations for pending orders

```javascript
{
  _id: ObjectId("507f1f77bcf86cd799439020"),
  
  // Reservation details
  reservation_id: "RES-20240115-143022",
  order_id: "ORDER-123456",
  user_id: "12345",
  
  // Inventory reference
  inventory_id: ObjectId("507f1f77bcf86cd799439011"),
  sku: "LAPTOP-DELL-XPS15-2024",
  warehouse_id: "WH-NYC-001",
  
  // Reservation quantity
  quantity_reserved: 2,
  
  // Status
  status: "active",              // active, released, expired, fulfilled
  
  // Expiration (TTL)
  reserved_at: ISODate("2024-01-15T14:30:00Z"),
  expires_at: ISODate("2024-01-15T14:45:00Z"), // 15 minutes TTL
  released_at: null,
  fulfilled_at: null,
  
  // Related entities
  saga_id: "uuid-saga-123",
  payment_id: null,
  
  // Notes
  notes: "Reserved for order checkout",
  
  // Audit
  created_at: ISODate("2024-01-15T14:30:00Z"),
  updated_at: ISODate("2024-01-15T14:30:00Z")
}
```

### Indexes for `reservations` Collection

```javascript
db.reservations.createIndex({ reservation_id: 1 }, { unique: true });
db.reservations.createIndex({ order_id: 1 });
db.reservations.createIndex({ inventory_id: 1 });
db.reservations.createIndex({ sku: 1, warehouse_id: 1 });
db.reservations.createIndex({ status: 1 });
db.reservations.createIndex({ saga_id: 1 });

// TTL index for automatic expiration
db.reservations.createIndex({ expires_at: 1 }, { expireAfterSeconds: 0 });

// Composite index for active reservations
db.reservations.createIndex({ status: 1, expires_at: 1 });
```

---

### 3. `stock_movements` Collection
**Purpose**: Complete audit trail of all stock changes

```javascript
{
  _id: ObjectId("507f1f77bcf86cd799439030"),
  
  // Movement identification
  movement_number: "MOV-20240115-143022",
  movement_type: "stock_out",   // stock_in, stock_out, transfer, adjustment, return, damage
  
  // Inventory reference
  inventory_id: ObjectId("507f1f77bcf86cd799439011"),
  sku: "LAPTOP-DELL-XPS15-2024",
  warehouse_id: "WH-NYC-001",
  
  // Quantity & direction
  quantity: -2,                  // Negative for out, positive for in
  quantity_before: 150,
  quantity_after: 148,
  
  // Reference to source transaction
  reference_type: "order",       // order, purchase_order, transfer, return, adjustment
  reference_id: "ORDER-123456",
  
  // Transfer details (if movement_type is transfer)
  from_warehouse_id: "WH-NYC-001",
  to_warehouse_id: "WH-LA-001",
  
  // Cost tracking
  unit_cost: 1200.00,
  total_cost: 2400.00,
  currency: "USD",
  
  // Reason & notes
  reason: "Order fulfillment",
  notes: "Picked from bin A12-S05-B03",
  
  // Actor
  performed_by: "warehouse_user_456",
  performed_by_type: "user",     // user, admin, system
  
  // Batch/serial tracking
  batch_number: "BATCH-2024-001",
  serial_numbers: ["SN-XPS15-001", "SN-XPS15-002"],
  
  // Timestamp (immutable)
  created_at: ISODate("2024-01-15T14:30:00Z")
}
```

### Indexes for `stock_movements` Collection

```javascript
db.stock_movements.createIndex({ movement_number: 1 }, { unique: true });
db.stock_movements.createIndex({ inventory_id: 1, created_at: -1 });
db.stock_movements.createIndex({ sku: 1, warehouse_id: 1, created_at: -1 });
db.stock_movements.createIndex({ movement_type: 1 });
db.stock_movements.createIndex({ reference_type: 1, reference_id: 1 });
db.stock_movements.createIndex({ warehouse_id: 1, created_at: -1 });
db.stock_movements.createIndex({ created_at: -1 });
```

---

### 4. `warehouses` Collection
**Purpose**: Warehouse master data

```javascript
{
  _id: "WH-NYC-001",
  
  // Warehouse details
  name: "New York Fulfillment Center",
  code: "NYC-001",
  type: "fulfillment_center",    // fulfillment_center, distribution_center, retail_store
  
  // Address
  address: {
    line1: "123 Warehouse Blvd",
    city: "Brooklyn",
    state: "NY",
    postal_code: "11201",
    country: "US"
  },
  
  // Geolocation
  location: {
    type: "Point",
    coordinates: [-74.0060, 40.7128]
  },
  
  // Contact
  contact: {
    manager: "John Doe",
    email: "nyc.warehouse@example.com",
    phone: "+1-212-555-0100"
  },
  
  // Capacity
  capacity: {
    total_space_sqft: 100000,
    used_space_sqft: 65000,
    available_space_sqft: 35000,
    max_items: 50000,
    current_items: 32500
  },
  
  // Operating hours
  operating_hours: {
    timezone: "America/New_York",
    monday: { open: "08:00", close: "18:00" },
    tuesday: { open: "08:00", close: "18:00" },
    wednesday: { open: "08:00", close: "18:00" },
    thursday: { open: "08:00", close: "18:00" },
    friday: { open: "08:00", close: "18:00" },
    saturday: { open: "09:00", close: "14:00" },
    sunday: null
  },
  
  // Shipping coverage
  shipping_zones: ["NY", "NJ", "CT", "PA", "MA"],
  
  // Status
  is_active: true,
  is_primary: true,
  
  // Metrics
  metrics: {
    daily_shipments: 450,
    accuracy_rate: 0.998,
    average_pick_time_minutes: 12
  },
  
  // Audit
  created_at: ISODate("2023-01-01T00:00:00Z"),
  updated_at: ISODate("2024-01-15T00:00:00Z")
}
```

### Indexes for `warehouses` Collection

```javascript
db.warehouses.createIndex({ code: 1 }, { unique: true });
db.warehouses.createIndex({ location: "2dsphere" });
db.warehouses.createIndex({ is_active: 1, is_primary: 1 });
```

---

### 5. `outbox_events` Collection
**Purpose**: Transactional outbox pattern for event publishing

```javascript
{
  _id: ObjectId("507f1f77bcf86cd799439050"),
  
  // Event identification
  aggregate_type: "inventory",
  aggregate_id: ObjectId("507f1f77bcf86cd799439011"),
  event_type: "stock.reserved",
  
  // Event payload
  payload: {
    sku: "LAPTOP-DELL-XPS15-2024",
    warehouse_id: "WH-NYC-001",
    quantity_reserved: 2,
    order_id: "ORDER-123456",
    available_after: 148
  },
  
  // Publishing status
  status: "pending",             // pending, processing, published, failed
  published_at: null,
  retry_count: 0,
  error_message: null,
  
  // Idempotency
  idempotency_key: "stock-reserved-ORDER-123456-LAPTOP-DELL-XPS15-2024",
  
  // Timestamp
  created_at: ISODate("2024-01-15T14:30:00Z")
}
```

### Indexes for `outbox_events` Collection

```javascript
db.outbox_events.createIndex({ status: 1, created_at: 1 });
db.outbox_events.createIndex({ aggregate_type: 1, aggregate_id: 1 });
db.outbox_events.createIndex({ event_type: 1 });
db.outbox_events.createIndex({ idempotency_key: 1 }, { unique: true });

// TTL index for cleanup after 30 days
db.outbox_events.createIndex({ created_at: 1 }, { expireAfterSeconds: 2592000 });
```

---

## Redis Distributed Locking

### Stock Update Lock

```redis
# Distributed lock for stock updates
lock:inventory:{sku}:{warehouse_id}
TTL: 5 seconds
Value: {node_id}:{transaction_id}

# Stock level cache
cache:stock:{sku}:{warehouse_id}
TTL: 5 minutes
Value: {"available": 148, "reserved": 2}

# Reservation tracking
cache:reservation:{order_id}
TTL: 15 minutes
Value: {"reservation_id": "RES-xxx", "expires_at": "..."}
```

---

## Go Implementation Example

### Stock Reservation with Distributed Locking

```go
package inventory

import (
    "context"
    "fmt"
    "time"
    "github.com/go-redis/redis/v8"
    "go.mongodb.org/mongo-driver/mongo"
)

type InventoryService struct {
    mongo *mongo.Database
    redis *redis.Client
}

func (s *InventoryService) ReserveStock(ctx context.Context, req *ReserveStockRequest) error {
    lockKey := fmt.Sprintf("lock:inventory:%s:%s", req.SKU, req.WarehouseID)
    
    // 1. Acquire distributed lock
    lock, err := s.acquireLock(ctx, lockKey, 5*time.Second)
    if err != nil {
        return fmt.Errorf("failed to acquire lock: %w", err)
    }
    defer s.releaseLock(ctx, lockKey, lock)
    
    // 2. Check stock availability
    inventory, err := s.getInventory(ctx, req.SKU, req.WarehouseID)
    if err != nil {
        return err
    }
    
    if inventory.Stock.Available < req.Quantity {
        return ErrInsufficientStock
    }
    
    // 3. Create reservation (MongoDB transaction)
    session, err := s.mongo.Client().StartSession()
    if err != nil {
        return err
    }
    defer session.EndSession(ctx)
    
    err = mongo.WithSession(ctx, session, func(sc mongo.SessionContext) error {
        // Begin transaction
        if err := session.StartTransaction(); err != nil {
            return err
        }
        
        // Create reservation record
        reservation := &Reservation{
            ReservationID: generateReservationID(),
            OrderID:       req.OrderID,
            InventoryID:   inventory.ID,
            SKU:           req.SKU,
            WarehouseID:   req.WarehouseID,
            Quantity:      req.Quantity,
            Status:        "active",
            ReservedAt:    time.Now(),
            ExpiresAt:     time.Now().Add(15 * time.Minute),
        }
        
        _, err := s.mongo.Collection("reservations").InsertOne(sc, reservation)
        if err != nil {
            session.AbortTransaction(sc)
            return err
        }
        
        // Update inventory (atomic operation)
        update := bson.M{
            "$inc": bson.M{
                "stock.reserved":  req.Quantity,
                "stock.available": -req.Quantity,
            },
            "$set": bson.M{
                "updated_at": time.Now(),
            },
        }
        
        _, err = s.mongo.Collection("inventory").UpdateOne(
            sc,
            bson.M{"_id": inventory.ID},
            update,
        )
        if err != nil {
            session.AbortTransaction(sc)
            return err
        }
        
        // Log stock movement
        movement := &StockMovement{
            MovementNumber: generateMovementNumber(),
            MovementType:   "reserved",
            InventoryID:    inventory.ID,
            SKU:            req.SKU,
            WarehouseID:    req.WarehouseID,
            Quantity:       -req.Quantity,
            ReferenceType:  "order",
            ReferenceID:    req.OrderID,
            CreatedAt:      time.Now(),
        }
        
        _, err = s.mongo.Collection("stock_movements").InsertOne(sc, movement)
        if err != nil {
            session.AbortTransaction(sc)
            return err
        }
        
        // Publish event to outbox
        event := &OutboxEvent{
            AggregateType: "inventory",
            AggregateID:   inventory.ID,
            EventType:     "stock.reserved",
            Payload:       reservation,
            Status:        "pending",
            CreatedAt:     time.Now(),
        }
        
        _, err = s.mongo.Collection("outbox_events").InsertOne(sc, event)
        if err != nil {
            session.AbortTransaction(sc)
            return err
        }
        
        // Commit transaction
        return session.CommitTransaction(sc)
    })
    
    if err != nil {
        return err
    }
    
    // 4. Invalidate cache
    s.redis.Del(ctx, fmt.Sprintf("cache:stock:%s:%s", req.SKU, req.WarehouseID))
    
    return nil
}

func (s *InventoryService) acquireLock(ctx context.Context, key string, ttl time.Duration) (string, error) {
    lockValue := fmt.Sprintf("%s:%s", os.Hostname(), uuid.New().String())
    
    ok, err := s.redis.SetNX(ctx, key, lockValue, ttl).Result()
    if err != nil {
        return "", err
    }
    if !ok {
        return "", ErrLockAcquisitionFailed
    }
    
    return lockValue, nil
}

func (s *InventoryService) releaseLock(ctx context.Context, key, lockValue string) error {
    script := `
        if redis.call("get", KEYS[1]) == ARGV[1] then
            return redis.call("del", KEYS[1])
        else
            return 0
        end
    `
    return s.redis.Eval(ctx, script, []string{key}, lockValue).Err()
}
```

---

## MongoDB Configuration

```yaml
# mongod.conf
storage:
  wiredTiger:
    engineConfig:
      cacheSizeGB: 4
    collectionConfig:
      blockCompressor: snappy

replication:
  replSetName: "inventory-replica-set"
  oplogSizeMB: 10240

sharding:
  clusterRole: shardsvr

operationProfiling:
  mode: slowOp
  slowOpThresholdMs: 100
```

---

## Summary

**Database**: MongoDB 6.0+  
**Total Collections**: 5  
**Storage Engine**: WiredTiger  
**Compression**: Snappy  
**Estimated Size** (100K SKUs): ~10GB  
**Query Performance**: <20ms for indexed queries  
**Scalability**: Horizontal via sharding  
**Consistency**: Strong (with transactions)  
**Availability**: 99.9% with replica sets  

**Best Practices Implemented**:
✅ Distributed locking for concurrency  
✅ MongoDB transactions for atomicity  
✅ TTL indexes for automatic reservation expiry  
✅ Geospatial indexing for warehouse routing  
✅ Complete audit trail via stock movements  
✅ Real-time stock synchronization  
✅ Multi-warehouse support  
✅ Automatic low-stock alerts  
✅ Outbox pattern for event publishing  
✅ Serial number tracking
