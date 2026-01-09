# E-Commerce API Design Specification - Part 2

## 5. Cart Service APIs

### Base Path: `/api/v1/cart`

#### 5.1 Get Cart

```http
GET /api/v1/cart
Authorization: Bearer <token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "cart_id": "cart_12345",
    "user_id": 12345,
    "items": [
      {
        "id": "item_1",
        "product_id": 101,
        "variant_id": 1001,
        "name": "Sony WH-1000XM5",
        "variant_name": "Black",
        "sku": "SONY-WH1000XM5-BLK",
        "price": 399.99,
        "quantity": 2,
        "subtotal": 799.98,
        "image": "https://cdn.ecommerz.com/products/101/main.jpg",
        "in_stock": true,
        "max_quantity": 5,
        "added_at": "2026-01-08T10:00:00Z"
      }
    ],
    "summary": {
      "items_count": 3,
      "subtotal": 1199.97,
      "tax": 119.99,
      "shipping": 0.00,
      "discount": 50.00,
      "promo_code": "SAVE50",
      "total": 1269.96
    },
    "expires_at": "2026-01-10T10:00:00Z",
    "updated_at": "2026-01-09T10:00:00Z"
  }
}
```

---

#### 5.2 Add Item to Cart

```http
POST /api/v1/cart/items
Authorization: Bearer <token>
Content-Type: application/json

{
  "product_id": 101,
  "variant_id": 1001,
  "quantity": 2
}
```

**Response**: `201 Created`
```json
{
  "success": true,
  "data": {
    "item_id": "item_1",
    "product_id": 101,
    "quantity": 2,
    "subtotal": 799.98
  },
  "message": "Item added to cart"
}
```

**Error Cases**:
- `404` - Product not found
- `409` - Out of stock
- `422` - Exceeds max quantity

---

#### 5.3 Update Cart Item

```http
PATCH /api/v1/cart/items/{item_id}
Authorization: Bearer <token>
Content-Type: application/json

{
  "quantity": 3
}
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "item_id": "item_1",
    "quantity": 3,
    "subtotal": 1199.97
  }
}
```

---

#### 5.4 Remove Item from Cart

```http
DELETE /api/v1/cart/items/{item_id}
Authorization: Bearer <token>
```

**Response**: `204 No Content`

---

#### 5.5 Clear Cart

```http
DELETE /api/v1/cart
Authorization: Bearer <token>
```

**Response**: `204 No Content`

---

#### 5.6 Apply Promo Code

```http
POST /api/v1/cart/promo-code
Authorization: Bearer <token>
Content-Type: application/json

{
  "code": "SAVE50"
}
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "code": "SAVE50",
    "discount_type": "fixed",
    "discount_value": 50.00,
    "new_total": 1219.96
  },
  "message": "Promo code applied successfully"
}
```

**Error Cases**:
- `404` - Invalid promo code
- `422` - Promo code expired
- `422` - Minimum order not met

---

#### 5.7 Remove Promo Code

```http
DELETE /api/v1/cart/promo-code
Authorization: Bearer <token>
```

**Response**: `200 OK`

---

#### 5.8 Merge Guest Cart

```http
POST /api/v1/cart/merge
Authorization: Bearer <token>
Content-Type: application/json

{
  "guest_cart_id": "guest_cart_abc123"
}
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "merged_items": 3,
    "cart": { /* full cart object */ }
  }
}
```

---

## 6. Order Service APIs

### Base Path: `/api/v1/orders`

#### 6.1 Create Order

```http
POST /api/v1/orders
Authorization: Bearer <token>
Content-Type: application/json

{
  "cart_id": "cart_12345",
  "shipping_address_id": 1,
  "billing_address_id": 1,
  "shipping_method": "standard",
  "payment_method": "credit_card",
  "notes": "Please leave at door"
}
```

**Response**: `201 Created`
```json
{
  "success": true,
  "data": {
    "order_id": 50001,
    "order_number": "ORD-2026-50001",
    "status": "pending",
    "items": [
      {
        "product_id": 101,
        "name": "Sony WH-1000XM5",
        "quantity": 2,
        "price": 399.99,
        "subtotal": 799.98
      }
    ],
    "summary": {
      "subtotal": 1199.97,
      "tax": 119.99,
      "shipping": 0.00,
      "discount": 50.00,
      "total": 1269.96
    },
    "shipping_address": {
      "full_name": "John Doe",
      "street_address": "123 Main St",
      "city": "New York",
      "state": "NY",
      "postal_code": "10001",
      "country": "US"
    },
    "created_at": "2026-01-09T10:30:00Z"
  },
  "message": "Order placed successfully"
}
```

**Error Cases**:
- `400` - Cart is empty
- `409` - Items out of stock
- `422` - Invalid address
- `402` - Payment failed

---

#### 6.2 Get Orders List

```http
GET /api/v1/orders?page=1&limit=10&status=completed
Authorization: Bearer <token>
```

**Query Parameters**:
- `page` (int, default: 1)
- `limit` (int, default: 10)
- `status` (string) - `pending`, `confirmed`, `processing`, `shipped`, `delivered`, `cancelled`
- `date_from` (date)
- `date_to` (date)

**Response**: `200 OK`
```json
{
  "success": true,
  "data": [
    {
      "order_id": 50001,
      "order_number": "ORD-2026-50001",
      "status": "shipped",
      "items_count": 3,
      "total": 1269.96,
      "created_at": "2026-01-09T10:30:00Z",
      "tracking_number": "1Z999AA10123456784"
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

#### 6.3 Get Order Details

```http
GET /api/v1/orders/{order_id}
Authorization: Bearer <token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "order_id": 50001,
    "order_number": "ORD-2026-50001",
    "status": "shipped",
    "items": [
      {
        "product_id": 101,
        "name": "Sony WH-1000XM5",
        "variant": "Black",
        "sku": "SONY-WH1000XM5-BLK",
        "quantity": 2,
        "price": 399.99,
        "subtotal": 799.98,
        "image": "...",
        "refundable": true
      }
    ],
    "summary": {
      "subtotal": 1199.97,
      "tax": 119.99,
      "shipping": 0.00,
      "discount": 50.00,
      "total": 1269.96,
      "paid": 1269.96,
      "refunded": 0.00
    },
    "shipping_address": {
      "full_name": "John Doe",
      "street_address": "123 Main St",
      "apartment": "Apt 4B",
      "city": "New York",
      "state": "NY",
      "postal_code": "10001",
      "country": "US",
      "phone": "+1234567890"
    },
    "billing_address": { /* same structure */ },
    "shipping": {
      "method": "standard",
      "carrier": "UPS",
      "tracking_number": "1Z999AA10123456784",
      "tracking_url": "https://ups.com/track/1Z999AA10123456784",
      "estimated_delivery": "2026-01-15T00:00:00Z",
      "shipped_at": "2026-01-10T14:00:00Z"
    },
    "payment": {
      "method": "credit_card",
      "last4": "4242",
      "brand": "Visa",
      "status": "paid",
      "transaction_id": "txn_abc123",
      "paid_at": "2026-01-09T10:31:00Z"
    },
    "timeline": [
      {
        "status": "pending",
        "timestamp": "2026-01-09T10:30:00Z",
        "message": "Order placed"
      },
      {
        "status": "confirmed",
        "timestamp": "2026-01-09T10:31:00Z",
        "message": "Payment confirmed"
      },
      {
        "status": "processing",
        "timestamp": "2026-01-09T15:00:00Z",
        "message": "Order is being prepared"
      },
      {
        "status": "shipped",
        "timestamp": "2026-01-10T14:00:00Z",
        "message": "Order shipped"
      }
    ],
    "notes": "Please leave at door",
    "created_at": "2026-01-09T10:30:00Z",
    "updated_at": "2026-01-10T14:00:00Z"
  }
}
```

---

#### 6.4 Cancel Order

```http
POST /api/v1/orders/{order_id}/cancel
Authorization: Bearer <token>
Content-Type: application/json

{
  "reason": "Changed my mind"
}
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "order_id": 50001,
    "status": "cancelled",
    "refund_status": "pending",
    "refund_amount": 1269.96
  },
  "message": "Order cancelled successfully. Refund will be processed in 3-5 business days."
}
```

**Error Cases**:
- `422` - Order cannot be cancelled (already shipped)

---

#### 6.5 Request Refund

```http
POST /api/v1/orders/{order_id}/refund
Authorization: Bearer <token>
Content-Type: application/json

{
  "items": [
    {
      "order_item_id": 1,
      "quantity": 1,
      "reason": "Defective product"
    }
  ],
  "refund_type": "full"
}
```

**Response**: `201 Created`
```json
{
  "success": true,
  "data": {
    "refund_id": 1001,
    "order_id": 50001,
    "amount": 399.99,
    "status": "pending",
    "created_at": "2026-01-15T10:00:00Z"
  },
  "message": "Refund request submitted"
}
```

---

#### 6.6 Track Order

```http
GET /api/v1/orders/{order_id}/tracking
Authorization: Bearer <token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "order_id": 50001,
    "tracking_number": "1Z999AA10123456784",
    "carrier": "UPS",
    "status": "in_transit",
    "estimated_delivery": "2026-01-15T00:00:00Z",
    "events": [
      {
        "status": "picked_up",
        "location": "New York, NY",
        "timestamp": "2026-01-10T14:00:00Z",
        "description": "Package picked up"
      },
      {
        "status": "in_transit",
        "location": "Philadelphia, PA",
        "timestamp": "2026-01-11T08:00:00Z",
        "description": "Package in transit"
      }
    ]
  }
}
```

---

## 7. Payment Service APIs

### Base Path: `/api/v1/payments`

#### 7.1 Create Payment Intent

```http
POST /api/v1/payments/intent
Authorization: Bearer <token>
Content-Type: application/json

{
  "order_id": 50001,
  "amount": 1269.96,
  "currency": "USD",
  "payment_method": "credit_card"
}
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "payment_intent_id": "pi_abc123",
    "client_secret": "pi_abc123_secret_xyz",
    "amount": 1269.96,
    "currency": "USD",
    "status": "requires_payment_method"
  }
}
```

---

#### 7.2 Confirm Payment

```http
POST /api/v1/payments/{payment_intent_id}/confirm
Authorization: Bearer <token>
Content-Type: application/json

{
  "payment_method_id": "pm_card_visa_4242"
}
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "payment_id": 1001,
    "status": "succeeded",
    "amount": 1269.96,
    "transaction_id": "txn_abc123",
    "receipt_url": "https://api.ecommerz.com/receipts/txn_abc123"
  },
  "message": "Payment successful"
}
```

**Error Cases**:
- `402` - Payment failed
- `422` - Invalid payment method
- `422` - Insufficient funds

---

#### 7.3 Get Payment Methods

```http
GET /api/v1/payments/methods
Authorization: Bearer <token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": [
    {
      "id": "pm_1",
      "type": "credit_card",
      "brand": "Visa",
      "last4": "4242",
      "exp_month": 12,
      "exp_year": 2028,
      "is_default": true,
      "created_at": "2025-06-01T00:00:00Z"
    },
    {
      "id": "pm_2",
      "type": "credit_card",
      "brand": "Mastercard",
      "last4": "5555",
      "exp_month": 6,
      "exp_year": 2027,
      "is_default": false,
      "created_at": "2025-08-15T00:00:00Z"
    }
  ]
}
```

---

#### 7.4 Add Payment Method

```http
POST /api/v1/payments/methods
Authorization: Bearer <token>
Content-Type: application/json

{
  "payment_method_id": "pm_card_mastercard_5555",
  "is_default": false
}
```

**Response**: `201 Created`
```json
{
  "success": true,
  "data": {
    "id": "pm_2",
    "type": "credit_card",
    "brand": "Mastercard",
    "last4": "5555",
    "is_default": false
  }
}
```

---

#### 7.5 Delete Payment Method

```http
DELETE /api/v1/payments/methods/{payment_method_id}
Authorization: Bearer <token>
```

**Response**: `204 No Content`

---

#### 7.6 Set Default Payment Method

```http
PATCH /api/v1/payments/methods/{payment_method_id}/default
Authorization: Bearer <token>
```

**Response**: `200 OK`

---

#### 7.7 Process Refund

```http
POST /api/v1/payments/{payment_id}/refund
Authorization: Bearer <admin_token>
Content-Type: application/json

{
  "amount": 399.99,
  "reason": "Product defect"
}
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "refund_id": 1001,
    "payment_id": 1001,
    "amount": 399.99,
    "status": "succeeded",
    "transaction_id": "refund_abc123"
  }
}
```

---

#### 7.8 Get Payment History

```http
GET /api/v1/payments/history?page=1&limit=10
Authorization: Bearer <token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": [
    {
      "payment_id": 1001,
      "order_id": 50001,
      "amount": 1269.96,
      "status": "succeeded",
      "method": "credit_card",
      "last4": "4242",
      "created_at": "2026-01-09T10:31:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 25,
    "pages": 3
  }
}
```

---

## 8. Inventory Service APIs

### Base Path: `/api/v1/inventory`

#### 8.1 Check Stock Availability

```http
GET /api/v1/inventory/{product_id}
Authorization: Bearer <token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "product_id": 101,
    "in_stock": true,
    "total_quantity": 145,
    "available_quantity": 120,
    "reserved_quantity": 25,
    "warehouses": [
      {
        "warehouse_id": "NY-01",
        "name": "New York Warehouse",
        "quantity": 75,
        "available": 60,
        "location": {
          "city": "New York",
          "state": "NY",
          "country": "US"
        }
      },
      {
        "warehouse_id": "LA-02",
        "name": "Los Angeles Warehouse",
        "quantity": 70,
        "available": 60,
        "location": {
          "city": "Los Angeles",
          "state": "CA",
          "country": "US"
        }
      }
    ],
    "low_stock_threshold": 50,
    "is_low_stock": false
  }
}
```

---

#### 8.2 Batch Check Stock

```http
POST /api/v1/inventory/batch-check
Authorization: Bearer <token>
Content-Type: application/json

{
  "product_ids": [101, 203, 305]
}
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": [
    {
      "product_id": 101,
      "in_stock": true,
      "available_quantity": 120
    },
    {
      "product_id": 203,
      "in_stock": true,
      "available_quantity": 85
    },
    {
      "product_id": 305,
      "in_stock": false,
      "available_quantity": 0
    }
  ]
}
```

---

#### 8.3 Reserve Inventory (Internal)

```http
POST /api/v1/inventory/reserve
Authorization: Bearer <service_token>
Content-Type: application/json

{
  "order_id": 50001,
  "items": [
    {
      "product_id": 101,
      "quantity": 2,
      "warehouse_id": "NY-01"
    }
  ],
  "ttl_minutes": 15
}
```

**Response**: `201 Created`
```json
{
  "success": true,
  "data": {
    "reservation_id": "res_abc123",
    "order_id": 50001,
    "items": [
      {
        "product_id": 101,
        "quantity": 2,
        "warehouse_id": "NY-01",
        "reserved_until": "2026-01-09T10:45:00Z"
      }
    ],
    "expires_at": "2026-01-09T10:45:00Z"
  }
}
```

---

#### 8.4 Release Reservation (Internal)

```http
DELETE /api/v1/inventory/reserve/{reservation_id}
Authorization: Bearer <service_token>
```

**Response**: `204 No Content`

---

#### 8.5 Update Stock (Admin)

```http
PATCH /api/v1/inventory/{product_id}
Authorization: Bearer <admin_token>
Content-Type: application/json

{
  "warehouse_id": "NY-01",
  "quantity": 150,
  "operation": "set"
}
```

**Operations**: `set`, `increment`, `decrement`

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "product_id": 101,
    "warehouse_id": "NY-01",
    "previous_quantity": 75,
    "new_quantity": 150
  }
}
```

---

#### 8.6 Get Stock Movements

```http
GET /api/v1/inventory/{product_id}/movements?page=1&limit=20
Authorization: Bearer <admin_token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": [
    {
      "id": 1001,
      "product_id": 101,
      "warehouse_id": "NY-01",
      "type": "purchase_order",
      "quantity": 100,
      "reference_id": "PO-2026-001",
      "notes": "New stock from supplier",
      "created_at": "2026-01-05T10:00:00Z",
      "created_by": "admin_user"
    },
    {
      "id": 1002,
      "product_id": 101,
      "warehouse_id": "NY-01",
      "type": "order_fulfillment",
      "quantity": -2,
      "reference_id": "ORD-2026-50001",
      "created_at": "2026-01-09T10:35:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 156,
    "pages": 8
  }
}
```

---

#### 8.7 Get Low Stock Products

```http
GET /api/v1/inventory/low-stock?threshold=50&page=1&limit=20
Authorization: Bearer <admin_token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": [
    {
      "product_id": 305,
      "product_name": "Apple AirPods Pro",
      "total_quantity": 25,
      "low_stock_threshold": 50,
      "warehouses": [
        {
          "warehouse_id": "NY-01",
          "quantity": 15
        },
        {
          "warehouse_id": "LA-02",
          "quantity": 10
        }
      ]
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 12,
    "pages": 1
  }
}
```

---

This completes part 2 with Cart, Order, Payment, and Inventory APIs. Shall I continue with part 3 covering Review, Recommendation, Notification, and Analytics APIs?
