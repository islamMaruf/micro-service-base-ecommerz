# E-Commerce API Design Specification

## API Standards & Conventions

### Base URL Structure
```
Production: https://api.ecommerz.com
Staging: https://api.staging.ecommerz.com
Development: http://localhost:8000
```

### Versioning
- **URL-based versioning**: `/api/v1/`
- **Header-based**: `Accept: application/vnd.ecommerz.v1+json` (optional)

### Authentication
- **Header**: `Authorization: Bearer <jwt_token>`
- **Token Type**: JWT (Keycloak-issued)
- **Expiry**: Access token: 15min, Refresh token: 7 days

### Standard Response Format

**Success Response**:
```json
{
  "success": true,
  "data": { /* response data */ },
  "meta": {
    "timestamp": "2026-01-09T10:30:00Z",
    "request_id": "req_abc123"
  }
}
```

**Error Response**:
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid request parameters",
    "details": [
      {
        "field": "email",
        "message": "Email is required"
      }
    ]
  },
  "meta": {
    "timestamp": "2026-01-09T10:30:00Z",
    "request_id": "req_abc123"
  }
}
```

### HTTP Status Codes
- `200` OK - Successful GET/PATCH/DELETE
- `201` Created - Successful POST
- `204` No Content - Successful DELETE with no response body
- `400` Bad Request - Invalid input
- `401` Unauthorized - Missing/invalid token
- `403` Forbidden - Insufficient permissions
- `404` Not Found - Resource doesn't exist
- `409` Conflict - Duplicate resource
- `422` Unprocessable Entity - Business logic error
- `429` Too Many Requests - Rate limit exceeded
- `500` Internal Server Error
- `503` Service Unavailable

### Pagination
```json
{
  "data": [...],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 450,
    "pages": 23,
    "has_more": true
  }
}
```

### Rate Limiting
- **Headers**:
  ```
  X-RateLimit-Limit: 1000
  X-RateLimit-Remaining: 998
  X-RateLimit-Reset: 1704988800
  ```
- **Limits**: 1000 requests/hour per user

---

## 1. Authentication Service APIs (Keycloak Integration)

### Base Path: `/api/v1/auth`

#### 1.1 Register New User

```http
POST /api/v1/auth/register
Content-Type: application/json

{
  "email": "john.doe@example.com",
  "password": "SecurePass123!",
  "first_name": "John",
  "last_name": "Doe",
  "phone": "+1234567890"
}
```

**Response**: `201 Created`
```json
{
  "success": true,
  "data": {
    "user_id": 12345,
    "email": "john.doe@example.com",
    "keycloak_id": "uuid-from-keycloak",
    "email_verified": false
  }
}
```

---

#### 1.2 Login (Username/Password)

```http
POST /api/v1/auth/login
Content-Type: application/json

{
  "email": "john.doe@example.com",
  "password": "SecurePass123!"
}
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "access_token": "eyJhbGciOiJSUzI1NiIs...",
    "refresh_token": "eyJhbGciOiJSUzI1NiIs...",
    "expires_in": 900,
    "token_type": "Bearer",
    "user": {
      "id": 12345,
      "email": "john.doe@example.com",
      "first_name": "John",
      "last_name": "Doe",
      "roles": ["customer"]
    }
  }
}
```

---

#### 1.3 OAuth2 Login

```http
GET /api/v1/auth/oauth/{provider}
```

**Providers**: `google`, `facebook`, `github`

**Flow**:
1. Redirects to provider (e.g., Google)
2. User authorizes
3. Callback to: `/api/v1/auth/oauth/{provider}/callback?code=xxx`
4. Returns JWT tokens

---

#### 1.4 Refresh Token

```http
POST /api/v1/auth/refresh
Content-Type: application/json

{
  "refresh_token": "eyJhbGciOiJSUzI1NiIs..."
}
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "access_token": "new_access_token...",
    "expires_in": 900
  }
}
```

---

#### 1.5 Logout

```http
POST /api/v1/auth/logout
Authorization: Bearer <token>

{
  "refresh_token": "eyJhbGciOiJSUzI1NiIs..."
}
```

**Response**: `204 No Content`

---

#### 1.6 Verify Email

```http
GET /api/v1/auth/verify-email?token={email_verification_token}
```

**Response**: `200 OK`
```json
{
  "success": true,
  "message": "Email verified successfully"
}
```

---

#### 1.7 Forgot Password

```http
POST /api/v1/auth/forgot-password
Content-Type: application/json

{
  "email": "john.doe@example.com"
}
```

**Response**: `200 OK`
```json
{
  "success": true,
  "message": "Password reset email sent"
}
```

---

#### 1.8 Reset Password

```http
POST /api/v1/auth/reset-password
Content-Type: application/json

{
  "token": "reset_token_from_email",
  "new_password": "NewSecurePass123!"
}
```

**Response**: `200 OK`

---

## 2. User Service APIs

### Base Path: `/api/v1/users`

#### 2.1 Get User Profile

```http
GET /api/v1/users/me
Authorization: Bearer <token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "id": 12345,
    "email": "john.doe@example.com",
    "first_name": "John",
    "last_name": "Doe",
    "phone": "+1234567890",
    "avatar": "https://cdn.ecommerz.com/avatars/12345.jpg",
    "loyalty_points": 1250,
    "created_at": "2025-06-15T10:00:00Z"
  }
}
```

---

#### 2.2 Update User Profile

```http
PATCH /api/v1/users/me
Authorization: Bearer <token>
Content-Type: application/json

{
  "first_name": "John",
  "last_name": "Smith",
  "phone": "+1234567890"
}
```

**Response**: `200 OK`

---

#### 2.3 Get User Addresses

```http
GET /api/v1/users/me/addresses
Authorization: Bearer <token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "type": "shipping",
      "is_default": true,
      "full_name": "John Doe",
      "street_address": "123 Main St",
      "apartment": "Apt 4B",
      "city": "New York",
      "state": "NY",
      "postal_code": "10001",
      "country": "US",
      "phone": "+1234567890"
    }
  ]
}
```

---

#### 2.4 Add Address

```http
POST /api/v1/users/me/addresses
Authorization: Bearer <token>
Content-Type: application/json

{
  "type": "shipping",
  "is_default": false,
  "full_name": "John Doe",
  "street_address": "456 Oak Ave",
  "city": "Los Angeles",
  "state": "CA",
  "postal_code": "90001",
  "country": "US",
  "phone": "+1234567890"
}
```

**Response**: `201 Created`

---

#### 2.5 Update Address

```http
PATCH /api/v1/users/me/addresses/{address_id}
Authorization: Bearer <token>
Content-Type: application/json

{
  "street_address": "789 Pine St",
  "is_default": true
}
```

**Response**: `200 OK`

---

#### 2.6 Delete Address

```http
DELETE /api/v1/users/me/addresses/{address_id}
Authorization: Bearer <token>
```

**Response**: `204 No Content`

---

#### 2.7 Get Wishlist

```http
GET /api/v1/users/me/wishlist
Authorization: Bearer <token>
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "product_id": 101,
      "product_name": "Sony WH-1000XM5",
      "price": 399.99,
      "image": "...",
      "in_stock": true,
      "added_at": "2025-12-10T10:00:00Z"
    }
  ]
}
```

---

#### 2.8 Add to Wishlist

```http
POST /api/v1/users/me/wishlist
Authorization: Bearer <token>
Content-Type: application/json

{
  "product_id": 101
}
```

**Response**: `201 Created`

---

#### 2.9 Remove from Wishlist

```http
DELETE /api/v1/users/me/wishlist/{product_id}
Authorization: Bearer <token>
```

**Response**: `204 No Content`

---

## 3. Product Service APIs

### Base Path: `/api/v1/products`

#### 3.1 List Products

```http
GET /api/v1/products?category=electronics&page=1&limit=20&sort=price_asc&filters[brand]=Sony,Samsung&filters[price_min]=100&filters[price_max]=500
Authorization: Bearer <token> (optional for public)
```

**Query Parameters**:
- `category` (string) - Filter by category
- `page` (int, default: 1) - Page number
- `limit` (int, default: 20, max: 100) - Items per page
- `sort` (string) - `price_asc`, `price_desc`, `rating`, `newest`, `popular`
- `filters[brand]` (string) - Comma-separated brands
- `filters[price_min]` (decimal) - Minimum price
- `filters[price_max]` (decimal) - Maximum price
- `filters[rating_min]` (decimal) - Minimum rating

**Response**: `200 OK`
```json
{
  "success": true,
  "data": [
    {
      "id": 101,
      "name": "Sony WH-1000XM5",
      "slug": "sony-wh-1000xm5",
      "category": "Electronics",
      "brand": "Sony",
      "price": 399.99,
      "compare_at_price": 449.99,
      "discount_percentage": 11,
      "images": [
        {
          "url": "https://cdn.ecommerz.com/products/101/main.jpg",
          "alt": "Sony WH-1000XM5",
          "is_primary": true
        }
      ],
      "rating": 4.8,
      "review_count": 1250,
      "in_stock": true,
      "stock_quantity": 45,
      "created_at": "2025-06-01T00:00:00Z"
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

#### 3.2 Get Product by ID

```http
GET /api/v1/products/{product_id}
Authorization: Bearer <token> (optional)
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "id": 101,
    "name": "Sony WH-1000XM5",
    "slug": "sony-wh-1000xm5",
    "description": "Industry-leading noise canceling with Dual Noise Sensor technology...",
    "category": "Electronics",
    "subcategory": "Headphones",
    "brand": "Sony",
    "sku": "SONY-WH1000XM5-BLK",
    "price": 399.99,
    "compare_at_price": 449.99,
    "cost_price": 250.00,
    "images": [
      {
        "url": "https://cdn.ecommerz.com/products/101/main.jpg",
        "alt": "Sony WH-1000XM5",
        "is_primary": true,
        "order": 1
      },
      {
        "url": "https://cdn.ecommerz.com/products/101/side.jpg",
        "alt": "Sony WH-1000XM5 Side View",
        "is_primary": false,
        "order": 2
      }
    ],
    "variants": [
      {
        "id": 1001,
        "name": "Black",
        "sku": "SONY-WH1000XM5-BLK",
        "price": 399.99,
        "stock_quantity": 45,
        "attributes": {
          "color": "Black"
        }
      },
      {
        "id": 1002,
        "name": "Silver",
        "sku": "SONY-WH1000XM5-SLV",
        "price": 399.99,
        "stock_quantity": 32,
        "attributes": {
          "color": "Silver"
        }
      }
    ],
    "specifications": {
      "weight": "250g",
      "battery_life": "30 hours",
      "connectivity": "Bluetooth 5.2",
      "warranty": "1 year"
    },
    "rating": 4.8,
    "review_count": 1250,
    "tags": ["wireless", "noise-cancelling", "premium"],
    "seo": {
      "meta_title": "Sony WH-1000XM5 - Premium Noise Cancelling Headphones",
      "meta_description": "...",
      "keywords": ["sony headphones", "noise cancelling", "wireless"]
    },
    "in_stock": true,
    "created_at": "2025-06-01T00:00:00Z",
    "updated_at": "2026-01-05T10:00:00Z"
  }
}
```

---

#### 3.3 Get Product by Slug

```http
GET /api/v1/products/slug/{slug}
Authorization: Bearer <token> (optional)
```

**Response**: Same as Get Product by ID

---

#### 3.4 Get Product Variants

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
      "id": 1001,
      "product_id": 101,
      "name": "Black",
      "sku": "SONY-WH1000XM5-BLK",
      "price": 399.99,
      "stock_quantity": 45,
      "attributes": {
        "color": "Black"
      },
      "images": ["..."]
    }
  ]
}
```

---

#### 3.5 Create Product (Admin)

```http
POST /api/v1/products
Authorization: Bearer <admin_token>
Content-Type: application/json

{
  "name": "Sony WH-1000XM5",
  "slug": "sony-wh-1000xm5",
  "description": "...",
  "category": "Electronics",
  "brand": "Sony",
  "sku": "SONY-WH1000XM5-BLK",
  "price": 399.99,
  "compare_at_price": 449.99,
  "cost_price": 250.00,
  "images": [...],
  "specifications": {...},
  "tags": ["wireless", "noise-cancelling"]
}
```

**Response**: `201 Created`

---

#### 3.6 Update Product (Admin)

```http
PATCH /api/v1/products/{product_id}
Authorization: Bearer <admin_token>
Content-Type: application/json

{
  "price": 379.99,
  "stock_quantity": 50
}
```

**Response**: `200 OK`

---

#### 3.7 Delete Product (Admin)

```http
DELETE /api/v1/products/{product_id}
Authorization: Bearer <admin_token>
```

**Response**: `204 No Content`

---

#### 3.8 Get Categories

```http
GET /api/v1/products/categories
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "name": "Electronics",
      "slug": "electronics",
      "parent_id": null,
      "level": 1,
      "image": "...",
      "product_count": 450,
      "children": [
        {
          "id": 10,
          "name": "Headphones",
          "slug": "headphones",
          "parent_id": 1,
          "level": 2,
          "product_count": 120
        }
      ]
    }
  ]
}
```

---

#### 3.9 Get Brands

```http
GET /api/v1/products/brands
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "name": "Sony",
      "slug": "sony",
      "logo": "...",
      "product_count": 85
    }
  ]
}
```

---

## 4. Search Service APIs

### Base Path: `/api/v1/search`

#### 4.1 Search Products

```http
GET /api/v1/search?q=wireless+headphones&page=1&limit=20&filters[category]=electronics&filters[price_min]=100
Authorization: Bearer <token> (optional)
```

**Query Parameters**:
- `q` (string, required) - Search query
- `page` (int, default: 1)
- `limit` (int, default: 20)
- `filters[category]` (string)
- `filters[brand]` (string)
- `filters[price_min]` (decimal)
- `filters[price_max]` (decimal)
- `filters[rating_min]` (decimal)

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "query": "wireless headphones",
    "results": [
      {
        "id": 101,
        "name": "Sony WH-1000XM5",
        "description": "...",
        "price": 399.99,
        "image": "...",
        "rating": 4.8,
        "score": 0.95,
        "highlight": {
          "name": ["<em>Wireless</em> Noise Cancelling <em>Headphones</em>"]
        }
      }
    ],
    "total": 45,
    "took_ms": 28
  },
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 45,
    "pages": 3
  },
  "facets": {
    "brands": [
      { "value": "Sony", "count": 12 },
      { "value": "Bose", "count": 8 }
    ],
    "price_ranges": [
      { "range": "0-100", "count": 5 },
      { "range": "100-300", "count": 20 },
      { "range": "300-500", "count": 15 }
    ],
    "categories": [
      { "value": "Electronics", "count": 45 }
    ]
  }
}
```

---

#### 4.2 Search Suggestions (Autocomplete)

```http
GET /api/v1/search/suggestions?q=wirel
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": {
    "suggestions": [
      "wireless headphones",
      "wireless earbuds",
      "wireless mouse",
      "wireless keyboard"
    ],
    "products": [
      {
        "id": 101,
        "name": "Sony WH-1000XM5 Wireless Headphones",
        "price": 399.99,
        "image": "..."
      }
    ]
  }
}
```

---

#### 4.3 Popular Searches

```http
GET /api/v1/search/popular?limit=10
```

**Response**: `200 OK`
```json
{
  "success": true,
  "data": [
    {
      "query": "wireless headphones",
      "search_count": 15420
    },
    {
      "query": "laptop",
      "search_count": 12350
    }
  ]
}
```

---

This is part 1 of the API documentation. Continuing in next message...
