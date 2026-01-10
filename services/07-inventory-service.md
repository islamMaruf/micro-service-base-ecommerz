# Inventory Service - Complete Documentation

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

**Service Name**: Inventory Service  
**Technology**: Go 1.21+  
**Primary Database**: MongoDB 6.0+  
**Cache**: Redis (with distributed locking)  
**Purpose**: Stock management, reservations, multi-warehouse support  
**Port**: 9004  
**Repository**: `inventory-service/`

### Key Features
- ✅ Real-time stock management (<50ms latency)
- ✅ Multi-warehouse support with geospatial routing
- ✅ Distributed stock reservations with TTL
- ✅ Automatic reorder point alerts
- ✅ Serial/batch number tracking
- ✅ Stock movement audit trail
- ✅ Low stock notifications
- ✅ Warehouse capacity management
- ✅ Distributed locking for concurrency control

### Architecture Strategy

#### MongoDB + Redis Hybrid Approach

1. **MongoDB (Primary Storage)**:
   - Inventory master data
   - Warehouse information
   - Stock movements (audit trail)
   - Reservations with TTL indexes
   - Flexible schema for product variations

2. **Redis (Cache + Locking)**:
   - Stock level cache (5 min TTL)
   - Distributed locks for atomic updates
   - Reservation tracking
   - Real-time availability checks

---

## Database Design

### Why MongoDB?
- **Flexible Schema**: Different products have varying inventory attributes
- **High Write Throughput**: Frequent stock updates (10k+ ops/sec)
- **Horizontal Scalability**: Native sharding for large inventories
- **Atomic Operations**: Document-level atomic updates
- **TTL Indexes**: Automatic expiration of reservations
- **Geospatial Queries**: Location-based warehouse routing

### MongoDB Collections

#### 1. `inventory` Collection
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

**Indexes**:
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

#### 2. `reservations` Collection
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

**Indexes**:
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

#### 3. `stock_movements` Collection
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

**Indexes**:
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

#### 4. `warehouses` Collection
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

**Indexes**:
```javascript
db.warehouses.createIndex({ code: 1 }, { unique: true });
db.warehouses.createIndex({ location: "2dsphere" });
db.warehouses.createIndex({ is_active: 1, is_primary: 1 });
```

---

#### 5. `outbox_events` Collection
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

**Indexes**:
```javascript
db.outbox_events.createIndex({ status: 1, created_at: 1 });
db.outbox_events.createIndex({ aggregate_type: 1, aggregate_id: 1 });
db.outbox_events.createIndex({ event_type: 1 });
db.outbox_events.createIndex({ idempotency_key: 1 }, { unique: true });

// TTL index for cleanup after 30 days
db.outbox_events.createIndex({ created_at: 1 }, { expireAfterSeconds: 2592000 });
```

---

### Redis Data Structures

#### Stock Level Cache

```redis
# Stock level cache
cache:stock:{sku}:{warehouse_id}
TTL: 5 minutes
Value: JSON {"available": 148, "reserved": 2, "quantity": 150}

# Example
SET cache:stock:LAPTOP-DELL-XPS15-2024:WH-NYC-001 '{"available":148,"reserved":2,"quantity":150}' EX 300
```

---

#### Distributed Lock

```redis
# Distributed lock for stock updates
lock:inventory:{sku}:{warehouse_id}
TTL: 5 seconds
Value: {node_id}:{transaction_id}

# Example
SET lock:inventory:LAPTOP-DELL-XPS15-2024:WH-NYC-001 "node-1:tx-abc123" NX EX 5
```

---

#### Reservation Tracking

```redis
# Reservation tracking
cache:reservation:{order_id}
TTL: 15 minutes
Value: JSON {"reservation_id": "RES-xxx", "expires_at": "..."}

# Example
SET cache:reservation:ORDER-123456 '{"reservation_id":"RES-20240115-143022","expires_at":"2024-01-15T14:45:00Z"}' EX 900
```

---
## Er diagram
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

---

## API Endpoints

### Base Path: `/api/v1/inventory`

#### 1. Check Stock Availability

```http
GET /api/v1/inventory/check?sku=LAPTOP-DELL-XPS15-2024&quantity=2&warehouse_id=WH-NYC-001
Authorization: Bearer <token>
```

**Query Parameters**:
- `sku` (string, required)
- `quantity` (int, required)
- `warehouse_id` (string, optional) - If omitted, checks all warehouses

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "sku": "LAPTOP-DELL-XPS15-2024",
    "available": true,
    "warehouses": [
      {
        "warehouse_id": "WH-NYC-001",
        "warehouse_name": "New York Fulfillment Center",
        "quantity_available": 125,
        "can_fulfill": true,
        "estimated_ship_date": "2026-01-11T00:00:00Z"
      },
      {
        "warehouse_id": "WH-LA-001",
        "warehouse_name": "Los Angeles Distribution",
        "quantity_available": 85,
        "can_fulfill": true,
        "estimated_ship_date": "2026-01-12T00:00:00Z"
      }
    ],
    "total_available": 210,
    "nearest_warehouse": "WH-NYC-001"
  }
}
```

---

#### 2. Reserve Stock

```http
POST /api/v1/inventory/reserve
Authorization: Bearer <token>
Content-Type: application/json

{
  "order_id": "ORDER-123456",
  "saga_id": "uuid-saga-123",
  "items": [
    {
      "sku": "LAPTOP-DELL-XPS15-2024",
      "quantity": 2,
      "warehouse_id": "WH-NYC-001"
    }
  ]
}
```

**Response**: `201 Created`
```json
{
  "success": true,
  "data": {
    "reservation_id": "RES-20240115-143022",
    "order_id": "ORDER-123456",
    "expires_at": "2026-01-10T10:45:00Z",
    "items": [
      {
        "sku": "LAPTOP-DELL-XPS15-2024",
        "warehouse_id": "WH-NYC-001",
        "quantity_reserved": 2,
        "available_after": 123
      }
    ]
  },
  "message": "Stock reserved successfully"
}
```

**Error Cases**:
- `409` - Insufficient stock
- `404` - Product not found
- `422` - Invalid warehouse

---

#### 3. Release Reservation

```http
POST /api/v1/inventory/release
Authorization: Bearer <token>
Content-Type: application/json

{
  "reservation_id": "RES-20240115-143022",
  "reason": "Order cancelled"
}
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "reservation_id": "RES-20240115-143022",
    "status": "released",
    "quantity_restored": 2
  },
  "message": "Reservation released successfully"
}
```

---

#### 4. Fulfill Reservation (Commit Stock)

```http
POST /api/v1/inventory/fulfill
Authorization: Bearer <token>
Content-Type: application/json

{
  "reservation_id": "RES-20240115-143022",
  "order_id": "ORDER-123456"
}
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "reservation_id": "RES-20240115-143022",
    "status": "fulfilled",
    "stock_deducted": 2,
    "movement_number": "MOV-20240115-143025"
  },
  "message": "Stock fulfilled successfully"
}
```

---

#### 5. Adjust Stock

```http
POST /api/v1/inventory/adjust
Authorization: Bearer <admin_token>
Content-Type: application/json

{
  "sku": "LAPTOP-DELL-XPS15-2024",
  "warehouse_id": "WH-NYC-001",
  "adjustment": 50,
  "reason": "Stock count correction",
  "notes": "Physical inventory adjustment"
}
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "sku": "LAPTOP-DELL-XPS15-2024",
    "warehouse_id": "WH-NYC-001",
    "quantity_before": 150,
    "adjustment": 50,
    "quantity_after": 200,
    "movement_number": "MOV-20240115-150000"
  }
}
```

---

#### 6. Transfer Stock Between Warehouses

```http
POST /api/v1/inventory/transfer
Authorization: Bearer <admin_token>
Content-Type: application/json

{
  "sku": "LAPTOP-DELL-XPS15-2024",
  "from_warehouse_id": "WH-NYC-001",
  "to_warehouse_id": "WH-LA-001",
  "quantity": 20,
  "notes": "Rebalancing inventory"
}
```

**Response**: `201 Created`
```json
{
  "success": true,
  "data": {
    "transfer_id": "TRF-20240115-160000",
    "sku": "LAPTOP-DELL-XPS15-2024",
    "from_warehouse_id": "WH-NYC-001",
    "to_warehouse_id": "WH-LA-001",
    "quantity": 20,
    "status": "in_transit",
    "estimated_arrival": "2026-01-12T00:00:00Z"
  }
}
```

---

#### 7. Get Stock Movements

```http
GET /api/v1/inventory/movements?sku=LAPTOP-DELL-XPS15-2024&warehouse_id=WH-NYC-001&page=1&limit=20
Authorization: Bearer <admin_token>
```

**Query Parameters**:
- `sku` (string, optional)
- `warehouse_id` (string, optional)
- `movement_type` (string, optional)
- `start_date` (date, optional)
- `end_date` (date, optional)

**Response**: `200 OK`
```json
{
  "success": true,
  "data": [
    {
      "movement_number": "MOV-20240115-143025",
      "movement_type": "stock_out",
      "sku": "LAPTOP-DELL-XPS15-2024",
      "warehouse_id": "WH-NYC-001",
      "quantity": -2,
      "quantity_before": 150,
      "quantity_after": 148,
      "reference_type": "order",
      "reference_id": "ORDER-123456",
      "performed_by": "system",
      "created_at": "2026-01-10T10:30:25Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 125,
    "pages": 7
  }
}
```

---

#### 8. Get Low Stock Alerts

```http
GET /api/v1/inventory/low-stock?warehouse_id=WH-NYC-001
Authorization: Bearer <admin_token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": [
    {
      "sku": "LAPTOP-DELL-XPS15-2024",
      "product_id": "507f1f77bcf86cd799439012",
      "warehouse_id": "WH-NYC-001",
      "current_stock": 18,
      "low_stock_threshold": 20,
      "reorder_point": 30,
      "recommended_reorder_quantity": 100,
      "supplier_id": "SUP-DELL-001",
      "lead_time_days": 7,
      "status": "critical"
    }
  ]
}
```

---

#### 9. Get Warehouse Stock Levels

```http
GET /api/v1/inventory/warehouses/WH-NYC-001/stock
Authorization: Bearer <admin_token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "warehouse_id": "WH-NYC-001",
    "warehouse_name": "New York Fulfillment Center",
    "summary": {
      "total_skus": 1250,
      "total_units": 45680,
      "total_value": 5678900.50,
      "low_stock_items": 15,
      "out_of_stock_items": 3
    },
    "top_items": [
      {
        "sku": "LAPTOP-DELL-XPS15-2024",
        "quantity": 150,
        "reserved": 25,
        "available": 125,
        "value": 254985.00
      }
    ]
  }
}
```

---

#### 10. Bulk Stock Update

```http
POST /api/v1/inventory/bulk-update
Authorization: Bearer <admin_token>
Content-Type: application/json

{
  "updates": [
    {
      "sku": "LAPTOP-DELL-XPS15-2024",
      "warehouse_id": "WH-NYC-001",
      "adjustment": 50
    },
    {
      "sku": "MOUSE-LOGITECH-MX3",
      "warehouse_id": "WH-NYC-001",
      "adjustment": 100
    }
  ],
  "reason": "Stock replenishment",
  "notes": "Weekly delivery from supplier"
}
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "total_updates": 2,
    "successful": 2,
    "failed": 0,
    "results": [
      {
        "sku": "LAPTOP-DELL-XPS15-2024",
        "status": "success",
        "quantity_after": 200
      },
      {
        "sku": "MOUSE-LOGITECH-MX3",
        "status": "success",
        "quantity_after": 250
      }
    ]
  }
}
```

---

## System Flows

### 1. Stock Reservation Flow (Order Checkout)

```mermaid
sequenceDiagram
    actor User
    participant OrderSvc as Order Service
    participant InventorySvc as Inventory Service
    participant MongoDB
    participant Redis
    participant Kafka

    User->>OrderSvc: Initiate checkout
    OrderSvc->>InventorySvc: POST /api/v1/inventory/reserve
    
    InventorySvc->>Redis: Acquire lock: lock:inventory:{sku}:{warehouse}
    Redis-->>InventorySvc: Lock acquired
    
    InventorySvc->>MongoDB: Find inventory by SKU & warehouse
    MongoDB-->>InventorySvc: Inventory document
    
    InventorySvc->>InventorySvc: Check if available >= quantity
    
    alt Sufficient stock
        InventorySvc->>MongoDB: Start transaction
        
        InventorySvc->>MongoDB: Create reservation document
        InventorySvc->>MongoDB: Update inventory (reserved +2, available -2)
        InventorySvc->>MongoDB: Insert stock_movement record
        InventorySvc->>MongoDB: Insert outbox_event
        
        InventorySvc->>MongoDB: Commit transaction
        
        InventorySvc->>Redis: Invalidate cache:stock:{sku}:{warehouse}
        InventorySvc->>Redis: SET cache:reservation:{order_id}
        InventorySvc->>Redis: Release lock
        
        InventorySvc->>Kafka: Publish stock.reserved event
        InventorySvc-->>OrderSvc: 201 Reservation created
        OrderSvc-->>User: Proceed to payment
    else Insufficient stock
        InventorySvc->>Redis: Release lock
        InventorySvc-->>OrderSvc: 409 Insufficient stock
        OrderSvc-->>User: Out of stock error
    end
```

---

### 2. Stock Fulfillment Flow (Order Paid)

```mermaid
sequenceDiagram
    participant PaymentSvc as Payment Service
    participant OrderSvc as Order Service
    participant InventorySvc as Inventory Service
    participant MongoDB
    participant Redis
    participant Kafka

    PaymentSvc->>OrderSvc: Payment confirmed
    OrderSvc->>InventorySvc: POST /api/v1/inventory/fulfill
    
    InventorySvc->>Redis: Acquire lock
    
    InventorySvc->>MongoDB: Find reservation by ID
    MongoDB-->>InventorySvc: Reservation document
    
    alt Reservation valid & active
        InventorySvc->>MongoDB: Start transaction
        
        InventorySvc->>MongoDB: Update reservation status = fulfilled
        InventorySvc->>MongoDB: Update inventory (quantity -2)
        InventorySvc->>MongoDB: Insert stock_movement (type: stock_out)
        InventorySvc->>MongoDB: Insert outbox_event
        
        InventorySvc->>MongoDB: Commit transaction
        
        InventorySvc->>Redis: Invalidate cache
        InventorySvc->>Redis: Release lock
        
        InventorySvc->>Kafka: Publish stock.fulfilled event
        InventorySvc-->>OrderSvc: 200 Stock fulfilled
        OrderSvc->>OrderSvc: Update order status to processing
    else Reservation expired/invalid
        InventorySvc->>Redis: Release lock
        InventorySvc-->>OrderSvc: 409 Reservation expired
        OrderSvc->>OrderSvc: Handle order cancellation
    end
```

---

### 3. Reservation Release Flow (Order Cancelled)

```mermaid
sequenceDiagram
    actor User
    participant OrderSvc as Order Service
    participant InventorySvc as Inventory Service
    participant MongoDB
    participant Redis
    participant Kafka

    User->>OrderSvc: Cancel order
    OrderSvc->>InventorySvc: POST /api/v1/inventory/release
    
    InventorySvc->>Redis: Acquire lock
    
    InventorySvc->>MongoDB: Find reservation by ID
    MongoDB-->>InventorySvc: Reservation document
    
    InventorySvc->>MongoDB: Start transaction
    
    InventorySvc->>MongoDB: Update reservation status = released
    InventorySvc->>MongoDB: Update inventory (reserved -2, available +2)
    InventorySvc->>MongoDB: Insert stock_movement (type: released)
    InventorySvc->>MongoDB: Insert outbox_event
    
    InventorySvc->>MongoDB: Commit transaction
    
    InventorySvc->>Redis: Invalidate cache
    InventorySvc->>Redis: DEL cache:reservation:{order_id}
    InventorySvc->>Redis: Release lock
    
    InventorySvc->>Kafka: Publish stock.released event
    InventorySvc-->>OrderSvc: 200 Reservation released
    OrderSvc-->>User: Order cancelled
```

---

### 4. Automatic Reorder Point Alert Flow

```mermaid
sequenceDiagram
    participant Scheduler
    participant InventorySvc as Inventory Service
    participant MongoDB
    participant NotificationSvc as Notification Service
    participant Email

    Scheduler->>InventorySvc: Run low stock check (every 1 hour)
    
    InventorySvc->>MongoDB: Query inventory where available <= reorder_point
    MongoDB-->>InventorySvc: Low stock items
    
    loop For each low stock item
        InventorySvc->>InventorySvc: Check if alert already sent
        
        alt Alert not sent today
            InventorySvc->>MongoDB: Update alerts.low_stock_alert_sent = true
            InventorySvc->>MongoDB: Update alerts.last_alert_at
            
            InventorySvc->>NotificationSvc: Send low stock alert
            NotificationSvc->>Email: Email to procurement team
            
            alt Automatic reordering enabled
                InventorySvc->>InventorySvc: Create purchase order
                InventorySvc->>MongoDB: Log reorder action
            end
        end
    end
```

---

### 5. Warehouse Stock Transfer Flow

```mermaid
sequenceDiagram
    actor Admin
    participant InventorySvc as Inventory Service
    participant MongoDB
    participant Redis
    participant Kafka

    Admin->>InventorySvc: POST /api/v1/inventory/transfer
    
    InventorySvc->>Redis: Acquire lock for source warehouse
    InventorySvc->>Redis: Acquire lock for destination warehouse
    
    InventorySvc->>MongoDB: Verify source warehouse has sufficient stock
    
    InventorySvc->>MongoDB: Start transaction
    
    InventorySvc->>MongoDB: Update source inventory (quantity -20)
    InventorySvc->>MongoDB: Insert stock_movement (type: transfer_out)
    
    InventorySvc->>MongoDB: Update destination inventory (in_transit +20)
    InventorySvc->>MongoDB: Insert stock_movement (type: transfer_in)
    
    InventorySvc->>MongoDB: Create transfer record
    InventorySvc->>MongoDB: Insert outbox_events
    
    InventorySvc->>MongoDB: Commit transaction
    
    InventorySvc->>Redis: Invalidate both warehouse caches
    InventorySvc->>Redis: Release locks
    
    InventorySvc->>Kafka: Publish stock.transferred event
    InventorySvc-->>Admin: 201 Transfer initiated
```

---

## Inter-Service Communication

### Services Called by Inventory Service

1. **Product Service**
   - **Purpose**: Validate product exists, fetch product details
   - **Endpoint**: `GET /api/v1/products/{id}`
   - **Protocol**: REST (sync)

2. **Notification Service**
   - **Purpose**: Send low stock alerts
   - **Endpoint**: `POST /api/v1/notifications/send`
   - **Protocol**: REST (async)

### Services That Call Inventory Service

1. **Cart Service**
   - **Purpose**: Check stock availability when adding to cart
   - **Endpoint**: `GET /api/v1/inventory/check`
   - **Protocol**: REST (sync)

2. **Order Service**
   - **Purpose**: Reserve, fulfill, or release stock
   - **Endpoints**: 
     - `POST /api/v1/inventory/reserve`
     - `POST /api/v1/inventory/fulfill`
     - `POST /api/v1/inventory/release`
   - **Protocol**: REST (sync) + Saga pattern

3. **Product Service**
   - **Purpose**: Display stock availability on product pages
   - **Endpoint**: `GET /api/v1/inventory/check`
   - **Protocol**: REST (sync)

### Event Publishing

Inventory Service publishes these events to Kafka:

- `inventory.stock.reserved`
- `inventory.stock.fulfilled`
- `inventory.stock.released`
- `inventory.stock.adjusted`
- `inventory.stock.transferred`
- `inventory.low_stock_alert`
- `inventory.out_of_stock`

**Example Event**:
```json
{
  "event_type": "inventory.stock.reserved",
  "timestamp": "2026-01-10T10:30:00Z",
  "data": {
    "reservation_id": "RES-20240115-143022",
    "order_id": "ORDER-123456",
    "sku": "LAPTOP-DELL-XPS15-2024",
    "warehouse_id": "WH-NYC-001",
    "quantity_reserved": 2,
    "available_after": 123,
    "expires_at": "2026-01-10T10:45:00Z"
  }
}
```

---

## Error Handling

### Error Response Format

```json
{
  "success": false,
  "error": {
    "code": "INSUFFICIENT_STOCK",
    "message": "Not enough stock available to fulfill request",
    "details": {
      "sku": "LAPTOP-DELL-XPS15-2024",
      "warehouse_id": "WH-NYC-001",
      "requested_quantity": 5,
      "available_quantity": 3
    }
  },
  "timestamp": "2026-01-10T10:30:00Z",
  "request_id": "req_abc123"
}
```

### Common Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `INSUFFICIENT_STOCK` | 409 | Not enough stock available |
| `INVENTORY_NOT_FOUND` | 404 | Inventory record not found |
| `WAREHOUSE_NOT_FOUND` | 404 | Warehouse does not exist |
| `RESERVATION_NOT_FOUND` | 404 | Reservation does not exist |
| `RESERVATION_EXPIRED` | 409 | Reservation has expired |
| `LOCK_ACQUISITION_FAILED` | 409 | Could not acquire lock |
| `INVALID_QUANTITY` | 422 | Quantity must be positive |
| `WAREHOUSE_INACTIVE` | 422 | Warehouse is not active |
| `SKU_DISCONTINUED` | 422 | Product SKU discontinued |

---

## Performance Considerations

### Caching Strategy

1. **Stock Levels**: Redis cache (5 min TTL)
2. **Warehouse Data**: Redis cache (1 hour TTL)
3. **Product Info**: Redis cache (15 min TTL)

### Optimization Techniques

1. **Distributed Locking**
   - Redis `SET NX EX` for atomic stock updates
   - Per-SKU + warehouse granularity
   - 5-second lock timeout

2. **TTL Reservations**
   - MongoDB TTL index on `expires_at`
   - Automatic cleanup of expired reservations
   - 15-minute default reservation window

3. **Batch Operations**
   - Bulk stock updates via single transaction
   - Batch event publishing
   - Aggregation pipelines for reporting

4. **Connection Pooling**
   - MongoDB connection pool: 50-100 connections
   - Redis connection pool: 50 connections

### Monitoring Metrics

- **Stock operations/sec**: Target >5,000 ops/sec
- **Response time**: P95 < 50ms, P99 < 100ms
- **Lock contention rate**: <1%
- **Reservation expiry rate**: Track for optimization
- **Low stock alert accuracy**: >95%

### Scaling Strategy

1. **Horizontal Scaling**: Deploy multiple service instances
2. **MongoDB Sharding**: Shard by `sku` + `warehouse_id`
3. **Read Replicas**: MongoDB read replicas for queries
4. **Redis Clustering**: Cluster for high-volume locking

---

## Security Considerations

### Authentication & Authorization

- All endpoints require valid JWT token
- Admin-only endpoints for stock adjustments
- Role-based access: `warehouse_manager`, `admin`, `system`

### Data Protection

- Sensitive supplier data encrypted at rest
- Audit trail for all stock movements
- No PII stored in inventory service

### Input Validation

- Quantity: 1-10000 range
- SKU: Alphanumeric validation
- Warehouse ID: Validated against master list

### Idempotency

- Idempotency keys for reservation operations
- Duplicate detection via unique constraints

---

## Testing Strategy

### Unit Tests
- Stock calculation logic
- Reservation TTL handling
- Lock acquisition/release

### Integration Tests
- MongoDB transaction handling
- Redis locking mechanism
- Product Service integration

### Load Tests
- 5,000 concurrent reservations
- 1M inventory records
- Geospatial warehouse queries

---

## Deployment

### Environment Variables

```bash
# MongoDB
MONGODB_URI=mongodb://mongo-inventory:27017/inventory_db
MONGODB_DATABASE=inventory_db
MONGODB_MAX_POOL_SIZE=100

# Redis
REDIS_HOST=redis-cluster:6379
REDIS_PASSWORD=secret
REDIS_DB=1

# Service URLs
PRODUCT_SERVICE_URL=http://product-service:8000
NOTIFICATION_SERVICE_URL=http://notification-service:8003

# Kafka
KAFKA_BROKERS=kafka-1:9092,kafka-2:9092
KAFKA_TOPIC_PREFIX=ecommerce

# Config
PORT=9004
LOG_LEVEL=info
RESERVATION_TTL_MINUTES=15
LOCK_TIMEOUT_SECONDS=5
STOCK_CACHE_TTL_SECONDS=300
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
    "redis": "ok",
    "product_service": "ok",
    "notification_service": "ok"
  },
  "metrics": {
    "active_reservations": 125,
    "low_stock_items": 15
  },
  "uptime": 86400
}
```

---

## Future Enhancements

1. **Predictive Reordering**: AI-based demand forecasting
2. **Multi-Channel Inventory**: Unified view across online/retail
3. **Drop-Shipping Support**: Direct supplier fulfillment
4. **Inventory Aging**: FIFO/LIFO tracking
5. **Quality Control**: Inspection workflow integration
6. **Returns Processing**: Automated restocking workflow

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
    "go.mongodb.org/mongo-driver/bson"
)

type InventoryService struct {
    mongo *mongo.Database
    redis *redis.Client
}

type ReserveStockRequest struct {
    OrderID     string
    SKU         string
    WarehouseID string
    Quantity    int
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
        
        return session.CommitTransaction(sc)
    })
    
    if err != nil {
        return err
    }
    
    // 4. Invalidate cache
    cacheKey := fmt.Sprintf("cache:stock:%s:%s", req.SKU, req.WarehouseID)
    s.redis.Del(ctx, cacheKey)
    
    return nil
}

func (s *InventoryService) acquireLock(ctx context.Context, key string, ttl time.Duration) (string, error) {
    lockValue := fmt.Sprintf("%s:%s", getNodeID(), generateTxID())
    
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

## Summary

**Technology**: Go 1.21+  
**Primary Database**: MongoDB 6.0+  
**Cache**: Redis  
**Total Collections**: 5  
**Estimated Size** (100K SKUs): ~10GB  
**Query Performance**: <20ms for indexed queries  
**Target Throughput**: 5,000+ ops/sec  
**Scalability**: Horizontal via sharding  
**Consistency**: Strong (with transactions)  
**Availability**: 99.9% with replica sets  

**Best Practices Implemented**:
✅ Distributed locking for concurrency control  
✅ MongoDB transactions for atomicity  
✅ TTL indexes for automatic reservation expiry  
✅ Geospatial indexing for warehouse routing  
✅ Complete audit trail via stock movements  
✅ Real-time stock synchronization  
✅ Multi-warehouse support  
✅ Automatic low-stock alerts  
✅ Outbox pattern for event publishing  
✅ Serial number tracking  
✅ Saga pattern compatibility

---
