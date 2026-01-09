# Frontend Service - Complete Documentation

## Table of Contents
1. [Service Overview](#service-overview)
2. [Architecture Design](#architecture-design)
3. [Directory Structure](#directory-structure)
4. [Page Routes & Components](#page-routes--components)
5. [User Flows](#user-flows)
6. [Backend Service Integration](#backend-service-integration)
7. [State Management](#state-management)
8. [Error Handling](#error-handling)
9. [Performance Considerations](#performance-considerations)
10. [Security Considerations](#security-considerations)
11. [Testing Strategy](#testing-strategy)
12. [Deployment](#deployment)
13. [Future Enhancements](#future-enhancements)

---

## Service Overview

**Service Name**: Frontend Service  
**Technology**: Next.js 14+ (React 18+)  
**Rendering**: SSR + SSG + CSR (Hybrid)  
**Port**: 3000  
**API Communication**: REST via Kong API Gateway  
**State Management**: Redux Toolkit + React Query  
**Styling**: Tailwind CSS + shadcn/ui  
**Authentication**: Keycloak (OAuth2/OIDC)

### Key Features
- ✅ Hybrid rendering (SSR for SEO, CSR for interactivity)
- ✅ App Router with nested layouts (Next.js 14)
- ✅ Type-safe with TypeScript
- ✅ Responsive design (mobile-first)
- ✅ Real-time cart updates
- ✅ Optimistic UI updates
- ✅ Image optimization (Next.js Image)
- ✅ Code splitting & lazy loading
- ✅ PWA support (offline mode)
- ✅ Internationalization (i18n) ready

### Architecture Strategy

#### Hybrid Rendering Approach

1. **SSR (Server-Side Rendering)**:
   - Product detail pages (SEO critical)
   - Category pages
   - Landing pages
   - First page load optimization

2. **SSG (Static Site Generation)**:
   - Home page
   - Static marketing pages
   - Blog posts (if applicable)
   - Revalidated on-demand

3. **CSR (Client-Side Rendering)**:
   - User dashboard
   - Cart management
   - Checkout flow
   - Real-time features

---

## Architecture Design

### High-Level Architecture

```mermaid
graph TB
    Browser[Browser/Client]
    
    subgraph "Frontend Service :3000"
        NextJS[Next.js App]
        SSR[SSR Pages]
        SSG[SSG Pages]
        CSR[CSR Components]
        Redux[Redux Store]
        ReactQuery[React Query Cache]
        Middleware[Next.js Middleware]
    end
    
    Gateway[Kong API Gateway :8000]
    Keycloak[Keycloak :8080]
    CDN[CDN for Static Assets]
    
    Browser --> NextJS
    NextJS --> SSR
    NextJS --> SSG
    NextJS --> CSR
    CSR --> Redux
    CSR --> ReactQuery
    NextJS --> Middleware
    
    NextJS --> Gateway
    Middleware --> Keycloak
    NextJS --> CDN
    
    Gateway --> UserSvc[User Service]
    Gateway --> ProductSvc[Product Service]
    Gateway --> CartSvc[Cart Service]
    Gateway --> OrderSvc[Order Service]
    Gateway --> ReviewSvc[Review Service]
    Gateway --> RecommendSvc[Recommendation Service]
```

### Technology Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Framework** | Next.js 14 | React framework with SSR/SSG |
| **UI Library** | React 18 | Component-based UI |
| **Language** | TypeScript 5 | Type safety |
| **Styling** | Tailwind CSS | Utility-first CSS |
| **UI Components** | shadcn/ui | Accessible components |
| **State Management** | Redux Toolkit | Global state |
| **Server State** | React Query | API cache & sync |
| **Forms** | React Hook Form + Zod | Form validation |
| **Authentication** | NextAuth.js | Keycloak integration |
| **HTTP Client** | Axios | API requests |
| **Icons** | Lucide React | Icon library |
| **Analytics** | Google Analytics 4 | User tracking |

---

## Directory Structure

```
frontend-service/
├── src/
│   ├── app/                          # Next.js 14 App Router
│   │   ├── (auth)/                   # Auth layout group
│   │   │   ├── login/
│   │   │   │   └── page.tsx
│   │   │   ├── register/
│   │   │   │   └── page.tsx
│   │   │   ├── forgot-password/
│   │   │   │   └── page.tsx
│   │   │   └── layout.tsx
│   │   ├── (shop)/                   # Main shop layout
│   │   │   ├── page.tsx              # Home page (SSG)
│   │   │   ├── products/
│   │   │   │   ├── page.tsx          # Product listing (SSR)
│   │   │   │   ├── [slug]/
│   │   │   │   │   └── page.tsx      # Product detail (SSR)
│   │   │   │   └── category/
│   │   │   │       └── [category]/
│   │   │   │           └── page.tsx
│   │   │   ├── search/
│   │   │   │   └── page.tsx          # Search results (CSR)
│   │   │   ├── cart/
│   │   │   │   └── page.tsx          # Cart page (CSR)
│   │   │   ├── checkout/
│   │   │   │   └── page.tsx          # Checkout (CSR)
│   │   │   └── layout.tsx
│   │   ├── (account)/                # User account layout
│   │   │   ├── profile/
│   │   │   │   └── page.tsx
│   │   │   ├── orders/
│   │   │   │   ├── page.tsx
│   │   │   │   └── [id]/
│   │   │   │       └── page.tsx
│   │   │   ├── wishlist/
│   │   │   │   └── page.tsx
│   │   │   ├── addresses/
│   │   │   │   └── page.tsx
│   │   │   ├── settings/
│   │   │   │   └── page.tsx
│   │   │   └── layout.tsx
│   │   ├── api/                      # API routes
│   │   │   ├── auth/
│   │   │   │   └── [...nextauth]/
│   │   │   │       └── route.ts
│   │   │   └── webhook/
│   │   │       └── route.ts
│   │   ├── layout.tsx                # Root layout
│   │   ├── error.tsx
│   │   ├── loading.tsx
│   │   └── not-found.tsx
│   ├── components/                   # React components
│   │   ├── layout/
│   │   │   ├── Header.tsx
│   │   │   ├── Footer.tsx
│   │   │   ├── Sidebar.tsx
│   │   │   ├── Navigation.tsx
│   │   │   └── MobileNav.tsx
│   │   ├── product/
│   │   │   ├── ProductCard.tsx
│   │   │   ├── ProductGrid.tsx
│   │   │   ├── ProductDetail.tsx
│   │   │   ├── ProductFilters.tsx
│   │   │   ├── ProductGallery.tsx
│   │   │   └── ProductReviews.tsx
│   │   ├── cart/
│   │   │   ├── CartItem.tsx
│   │   │   ├── CartSummary.tsx
│   │   │   ├── MiniCart.tsx
│   │   │   └── EmptyCart.tsx
│   │   ├── checkout/
│   │   │   ├── CheckoutForm.tsx
│   │   │   ├── ShippingForm.tsx
│   │   │   ├── PaymentForm.tsx
│   │   │   ├── OrderSummary.tsx
│   │   │   └── CheckoutSteps.tsx
│   │   ├── common/
│   │   │   ├── Button.tsx
│   │   │   ├── Input.tsx
│   │   │   ├── Modal.tsx
│   │   │   ├── Spinner.tsx
│   │   │   ├── Toast.tsx
│   │   │   ├── Breadcrumbs.tsx
│   │   │   └── Pagination.tsx
│   │   └── features/
│   │       ├── SearchBar.tsx
│   │       ├── ReviewList.tsx
│   │       ├── RecommendationCarousel.tsx
│   │       ├── WishlistButton.tsx
│   │       └── CompareProducts.tsx
│   ├── lib/                          # Utilities & configs
│   │   ├── api/
│   │   │   ├── client.ts             # Axios instance
│   │   │   ├── endpoints.ts          # API endpoints
│   │   │   └── interceptors.ts       # Request/response interceptors
│   │   ├── auth/
│   │   │   ├── next-auth.config.ts   # NextAuth config
│   │   │   ├── keycloak.ts           # Keycloak provider
│   │   │   └── session.ts            # Session utilities
│   │   ├── hooks/
│   │   │   ├── useAuth.ts
│   │   │   ├── useCart.ts
│   │   │   ├── useProducts.ts
│   │   │   ├── useOrders.ts
│   │   │   └── useDebounce.ts
│   │   ├── utils/
│   │   │   ├── formatters.ts         # Date, currency formatters
│   │   │   ├── validators.ts         # Form validators
│   │   │   ├── constants.ts
│   │   │   └── cn.ts                 # Class name utility
│   │   └── types/
│   │       ├── product.ts
│   │       ├── cart.ts
│   │       ├── order.ts
│   │       └── user.ts
│   ├── store/                        # Redux store
│   │   ├── index.ts
│   │   ├── slices/
│   │   │   ├── authSlice.ts
│   │   │   ├── cartSlice.ts
│   │   │   ├── productSlice.ts
│   │   │   └── uiSlice.ts
│   │   └── middleware/
│   │       └── logger.ts
│   └── styles/
│       ├── globals.css
│       └── tailwind.css
├── public/
│   ├── images/
│   ├── icons/
│   ├── fonts/
│   └── manifest.json
├── .env.local
├── .env.production
├── next.config.js
├── tailwind.config.js
├── tsconfig.json
├── package.json
└── README.md
```

---

## Page Routes & Components

### Route Structure

| Route | Rendering | Purpose | Protected |
|-------|-----------|---------|-----------|
| `/` | SSG | Home page | No |
| `/products` | SSR | Product listing | No |
| `/products/[slug]` | SSR | Product detail | No |
| `/products/category/[category]` | SSR | Category page | No |
| `/search` | CSR | Search results | No |
| `/cart` | CSR | Shopping cart | No |
| `/checkout` | CSR | Checkout flow | Yes |
| `/login` | CSR | Login page | No |
| `/register` | CSR | Registration | No |
| `/account/profile` | CSR | User profile | Yes |
| `/account/orders` | CSR | Order history | Yes |
| `/account/orders/[id]` | CSR | Order detail | Yes |
| `/account/wishlist` | CSR | Wishlist | Yes |
| `/account/addresses` | CSR | Saved addresses | Yes |
| `/account/settings` | CSR | Account settings | Yes |

### Key Components

#### 1. ProductCard Component

```typescript
// components/product/ProductCard.tsx
import Image from 'next/image';
import Link from 'next/link';
import { Product } from '@/lib/types/product';

interface ProductCardProps {
  product: Product;
}

export function ProductCard({ product }: ProductCardProps) {
  return (
    <Link href={`/products/${product.slug}`}>
      <div className="group relative overflow-hidden rounded-lg border">
        <div className="aspect-square overflow-hidden bg-gray-100">
          <Image
            src={product.images[0]}
            alt={product.name}
            width={300}
            height={300}
            className="object-cover transition-transform group-hover:scale-105"
          />
        </div>
        <div className="p-4">
          <h3 className="font-semibold text-lg">{product.name}</h3>
          <p className="text-sm text-gray-600 line-clamp-2">{product.description}</p>
          <div className="mt-2 flex items-center justify-between">
            <span className="text-lg font-bold">${product.price}</span>
            {product.original_price && (
              <span className="text-sm text-gray-400 line-through">
                ${product.original_price}
              </span>
            )}
          </div>
          <div className="mt-2 flex items-center">
            <span className="text-yellow-500">★</span>
            <span className="ml-1 text-sm">{product.rating}</span>
            <span className="ml-1 text-sm text-gray-500">
              ({product.reviews_count})
            </span>
          </div>
        </div>
      </div>
    </Link>
  );
}
```

#### 2. MiniCart Component

```typescript
// components/cart/MiniCart.tsx
'use client';

import { useCart } from '@/lib/hooks/useCart';
import { ShoppingCart } from 'lucide-react';
import { Button } from '@/components/common/Button';
import Link from 'next/link';

export function MiniCart() {
  const { items, total, removeItem } = useCart();
  
  return (
    <div className="relative">
      <Button variant="ghost" className="relative">
        <ShoppingCart className="h-6 w-6" />
        {items.length > 0 && (
          <span className="absolute -top-1 -right-1 h-5 w-5 rounded-full bg-red-500 text-xs text-white flex items-center justify-center">
            {items.length}
          </span>
        )}
      </Button>
      
      {/* Dropdown content */}
      <div className="absolute right-0 mt-2 w-80 bg-white rounded-lg shadow-lg">
        {items.length === 0 ? (
          <p className="p-4 text-center text-gray-500">Your cart is empty</p>
        ) : (
          <>
            <div className="max-h-96 overflow-y-auto p-4">
              {items.map((item) => (
                <div key={item.id} className="flex gap-3 mb-3">
                  <Image src={item.image} alt={item.name} width={60} height={60} />
                  <div className="flex-1">
                    <h4 className="font-semibold text-sm">{item.name}</h4>
                    <p className="text-sm text-gray-600">
                      {item.quantity} × ${item.price}
                    </p>
                  </div>
                  <button onClick={() => removeItem(item.id)}>×</button>
                </div>
              ))}
            </div>
            <div className="border-t p-4">
              <div className="flex justify-between font-semibold mb-3">
                <span>Total:</span>
                <span>${total}</span>
              </div>
              <Link href="/checkout">
                <Button className="w-full">Checkout</Button>
              </Link>
            </div>
          </>
        )}
      </div>
    </div>
  );
}
```

---

## User Flows

### 1. Product Browsing Flow

```mermaid
sequenceDiagram
    actor User
    participant Browser
    participant NextJS
    participant Redux
    participant Gateway
    participant ProductSvc

    User->>Browser: Visit home page
    Browser->>NextJS: GET /
    NextJS->>NextJS: SSG - Serve cached page
    NextJS-->>Browser: HTML with products
    
    User->>Browser: Click category
    Browser->>NextJS: GET /products/category/electronics
    NextJS->>Gateway: Fetch products (SSR)
    Gateway->>ProductSvc: GET /api/v1/products?category=electronics
    ProductSvc-->>Gateway: Products list
    Gateway-->>NextJS: Products data
    NextJS-->>Browser: Rendered HTML
    
    User->>Browser: Apply filters (client-side)
    Browser->>Redux: Update filter state
    Redux-->>Browser: Re-render with filters
```

### 2. Add to Cart Flow

```mermaid
sequenceDiagram
    actor User
    participant Browser
    participant Redux
    participant ReactQuery
    participant Gateway
    participant CartSvc

    User->>Browser: Click "Add to Cart"
    Browser->>Redux: Optimistic update (add item)
    Browser->>Browser: Show success toast
    
    Redux->>ReactQuery: mutate(addToCart)
    ReactQuery->>Gateway: POST /api/v1/cart/items
    Gateway->>CartSvc: Forward request
    CartSvc-->>Gateway: Success
    Gateway-->>ReactQuery: Cart updated
    
    alt Success
        ReactQuery->>Redux: Confirm optimistic update
    else Error
        ReactQuery->>Redux: Rollback optimistic update
        Browser->>Browser: Show error toast
    end
```

### 3. Checkout Flow

```mermaid
sequenceDiagram
    actor User
    participant Browser
    participant NextJS
    participant Gateway
    participant CartSvc
    participant OrderSvc
    participant PaymentSvc

    User->>Browser: Navigate to /checkout
    Browser->>NextJS: Protected route check
    NextJS->>NextJS: Verify authentication
    
    Browser->>Gateway: GET /api/v1/cart
    Gateway->>CartSvc: Fetch cart
    CartSvc-->>Browser: Cart with items
    
    User->>Browser: Fill shipping info
    User->>Browser: Select payment method
    User->>Browser: Click "Place Order"
    
    Browser->>Gateway: POST /api/v1/orders
    Gateway->>OrderSvc: Create order (saga start)
    OrderSvc->>PaymentSvc: Process payment
    PaymentSvc-->>OrderSvc: Payment successful
    OrderSvc-->>Gateway: Order created
    Gateway-->>Browser: Order confirmation
    
    Browser->>Browser: Redirect to /account/orders/[id]
```

### 4. Authentication Flow

```mermaid
sequenceDiagram
    actor User
    participant Browser
    participant NextAuth
    participant Keycloak
    participant Gateway
    participant UserSvc

    User->>Browser: Click "Login"
    Browser->>NextAuth: signIn()
    NextAuth->>Keycloak: Redirect to login page
    Keycloak-->>User: Show login form
    
    User->>Keycloak: Enter credentials
    Keycloak->>Keycloak: Validate credentials
    Keycloak->>Gateway: Get user profile
    Gateway->>UserSvc: GET /api/v1/users/me
    UserSvc-->>Gateway: User data
    Gateway-->>Keycloak: User profile
    
    Keycloak-->>NextAuth: JWT tokens
    NextAuth->>Browser: Set session cookie
    Browser->>Browser: Redirect to dashboard
```

---

## Backend Service Integration

### Services Used by Frontend

#### 1. User Service
- **Purpose**: User authentication, profile management
- **Endpoints**:
  - `GET /api/v1/users/me` - Get current user
  - `PATCH /api/v1/users/me` - Update profile
  - `GET /api/v1/users/me/addresses` - List addresses
  - `POST /api/v1/users/me/addresses` - Add address

#### 2. Product Service
- **Purpose**: Product catalog, categories
- **Endpoints**:
  - `GET /api/v1/products` - List products (with filters)
  - `GET /api/v1/products/:id` - Product details
  - `GET /api/v1/categories` - Category tree
  - `GET /api/v1/brands` - Brand list

#### 3. Cart Service
- **Purpose**: Shopping cart management
- **Endpoints**:
  - `GET /api/v1/cart` - Get cart
  - `POST /api/v1/cart/items` - Add item
  - `PATCH /api/v1/cart/items/:id` - Update quantity
  - `DELETE /api/v1/cart/items/:id` - Remove item
  - `POST /api/v1/cart/promo-code` - Apply promo

#### 4. Order Service
- **Purpose**: Order placement and history
- **Endpoints**:
  - `POST /api/v1/orders` - Create order
  - `GET /api/v1/orders` - List orders
  - `GET /api/v1/orders/:id` - Order details
  - `POST /api/v1/orders/:id/cancel` - Cancel order

#### 5. Review Service
- **Purpose**: Product reviews and ratings
- **Endpoints**:
  - `GET /api/v1/reviews?product_id=:id` - Product reviews
  - `POST /api/v1/reviews` - Submit review
  - `POST /api/v1/reviews/:id/helpful` - Mark helpful

#### 6. Recommendation Service
- **Purpose**: Personalized recommendations
- **Endpoints**:
  - `GET /api/v1/recommendations/personalized` - User recommendations
  - `GET /api/v1/recommendations/similar/:id` - Similar products
  - `GET /api/v1/recommendations/trending` - Trending products

#### 7. Search Service
- **Purpose**: Product search
- **Endpoints**:
  - `GET /api/v1/search?q=:query` - Search products
  - `GET /api/v1/search/autocomplete?q=:query` - Autocomplete

### API Client Configuration

```typescript
// lib/api/client.ts
import axios from 'axios';

export const apiClient = axios.create({
  baseURL: process.env.NEXT_PUBLIC_API_URL || 'http://localhost:8000',
  timeout: 10000,
  headers: {
    'Content-Type': 'application/json',
  },
});

// Request interceptor
apiClient.interceptors.request.use(
  async (config) => {
    const session = await getSession();
    if (session?.accessToken) {
      config.headers.Authorization = `Bearer ${session.accessToken}`;
    }
    return config;
  },
  (error) => Promise.reject(error)
);

// Response interceptor
apiClient.interceptors.response.use(
  (response) => response.data,
  (error) => {
    if (error.response?.status === 401) {
      // Redirect to login
      window.location.href = '/login';
    }
    return Promise.reject(error);
  }
);
```

---

## State Management

### Redux Store Structure

```typescript
// store/index.ts
import { configureStore } from '@reduxjs/toolkit';
import authReducer from './slices/authSlice';
import cartReducer from './slices/cartSlice';
import uiReducer from './slices/uiSlice';

export const store = configureStore({
  reducer: {
    auth: authReducer,
    cart: cartReducer,
    ui: uiReducer,
  },
  middleware: (getDefaultMiddleware) =>
    getDefaultMiddleware({
      serializableCheck: false,
    }),
});

export type RootState = ReturnType<typeof store.getState>;
export type AppDispatch = typeof store.dispatch;
```

### Cart Slice Example

```typescript
// store/slices/cartSlice.ts
import { createSlice, PayloadAction } from '@reduxjs/toolkit';

interface CartItem {
  id: string;
  product_id: number;
  name: string;
  price: number;
  quantity: number;
  image: string;
}

interface CartState {
  items: CartItem[];
  total: number;
  itemCount: number;
}

const initialState: CartState = {
  items: [],
  total: 0,
  itemCount: 0,
};

export const cartSlice = createSlice({
  name: 'cart',
  initialState,
  reducers: {
    addItem: (state, action: PayloadAction<CartItem>) => {
      const existing = state.items.find(
        (item) => item.product_id === action.payload.product_id
      );
      
      if (existing) {
        existing.quantity += action.payload.quantity;
      } else {
        state.items.push(action.payload);
      }
      
      state.itemCount = state.items.reduce((sum, item) => sum + item.quantity, 0);
      state.total = state.items.reduce(
        (sum, item) => sum + item.price * item.quantity,
        0
      );
    },
    removeItem: (state, action: PayloadAction<string>) => {
      state.items = state.items.filter((item) => item.id !== action.payload);
      state.itemCount = state.items.reduce((sum, item) => sum + item.quantity, 0);
      state.total = state.items.reduce(
        (sum, item) => sum + item.price * item.quantity,
        0
      );
    },
    updateQuantity: (state, action: PayloadAction<{ id: string; quantity: number }>) => {
      const item = state.items.find((item) => item.id === action.payload.id);
      if (item) {
        item.quantity = action.payload.quantity;
      }
      state.itemCount = state.items.reduce((sum, item) => sum + item.quantity, 0);
      state.total = state.items.reduce(
        (sum, item) => sum + item.price * item.quantity,
        0
      );
    },
    clearCart: (state) => {
      state.items = [];
      state.total = 0;
      state.itemCount = 0;
    },
  },
});

export const { addItem, removeItem, updateQuantity, clearCart } = cartSlice.actions;
export default cartSlice.reducer;
```

### React Query Integration

```typescript
// lib/hooks/useCart.ts
import { useMutation, useQuery, useQueryClient } from '@tanstack/react-query';
import { apiClient } from '@/lib/api/client';
import { useAppDispatch } from '@/store/hooks';
import { addItem, removeItem } from '@/store/slices/cartSlice';

export function useCart() {
  const queryClient = useQueryClient();
  const dispatch = useAppDispatch();

  const { data: cart } = useQuery({
    queryKey: ['cart'],
    queryFn: () => apiClient.get('/api/v1/cart'),
  });

  const addToCartMutation = useMutation({
    mutationFn: (item: CartItem) => apiClient.post('/api/v1/cart/items', item),
    onMutate: async (item) => {
      // Optimistic update
      dispatch(addItem(item));
    },
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['cart'] });
    },
    onError: (error, item) => {
      // Rollback
      dispatch(removeItem(item.id));
    },
  });

  return {
    cart,
    addToCart: addToCartMutation.mutate,
    isAdding: addToCartMutation.isPending,
  };
}
```

---

## Error Handling

### Error Boundary

```typescript
// app/error.tsx
'use client';

import { useEffect } from 'react';
import { Button } from '@/components/common/Button';

export default function Error({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  useEffect(() => {
    console.error(error);
  }, [error]);

  return (
    <div className="flex min-h-screen flex-col items-center justify-center">
      <h2 className="text-2xl font-bold mb-4">Something went wrong!</h2>
      <p className="text-gray-600 mb-6">{error.message}</p>
      <Button onClick={reset}>Try again</Button>
    </div>
  );
}
```

### API Error Handling

```typescript
// lib/utils/errorHandler.ts
export function handleApiError(error: any) {
  if (error.response) {
    // Server responded with error
    const { status, data } = error.response;
    
    switch (status) {
      case 400:
        return { message: data.error?.message || 'Invalid request' };
      case 401:
        return { message: 'Please login to continue', redirectTo: '/login' };
      case 403:
        return { message: 'You don not have permission' };
      case 404:
        return { message: 'Resource not found' };
      case 500:
        return { message: 'Server error. Please try again later' };
      default:
        return { message: 'An error occurred' };
    }
  } else if (error.request) {
    // Request made but no response
    return { message: 'Network error. Please check your connection' };
  } else {
    // Something else happened
    return { message: error.message || 'An unexpected error occurred' };
  }
}
```

### Toast Notifications

```typescript
// components/common/Toast.tsx
import { toast } from 'sonner';

export const showToast = {
  success: (message: string) => {
    toast.success(message);
  },
  error: (message: string) => {
    toast.error(message);
  },
  loading: (message: string) => {
    return toast.loading(message);
  },
  promise: <T,>(promise: Promise<T>, messages: {
    loading: string;
    success: string;
    error: string;
  }) => {
    return toast.promise(promise, messages);
  },
};
```

---

## Performance Considerations

### 1. Image Optimization

```typescript
// Use Next.js Image component
import Image from 'next/image';

<Image
  src={product.image}
  alt={product.name}
  width={300}
  height={300}
  quality={85}
  loading="lazy"
  placeholder="blur"
  blurDataURL={product.blurHash}
/>
```

### 2. Code Splitting

```typescript
// Dynamic imports for heavy components
import dynamic from 'next/dynamic';

const ProductGallery = dynamic(
  () => import('@/components/product/ProductGallery'),
  {
    loading: () => <Skeleton />,
    ssr: false,
  }
);

const ReviewForm = dynamic(
  () => import('@/components/review/ReviewForm'),
  {
    loading: () => <p>Loading form...</p>,
  }
);
```

### 3. API Response Caching

```typescript
// React Query configuration
export const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 5 * 60 * 1000, // 5 minutes
      cacheTime: 10 * 60 * 1000, // 10 minutes
      refetchOnWindowFocus: false,
      retry: 1,
    },
  },
});
```

### 4. Debounced Search

```typescript
// lib/hooks/useDebounce.ts
import { useEffect, useState } from 'react';

export function useDebounce<T>(value: T, delay: number): T {
  const [debouncedValue, setDebouncedValue] = useState<T>(value);

  useEffect(() => {
    const handler = setTimeout(() => {
      setDebouncedValue(value);
    }, delay);

    return () => {
      clearTimeout(handler);
    };
  }, [value, delay]);

  return debouncedValue;
}

// Usage in SearchBar
const [query, setQuery] = useState('');
const debouncedQuery = useDebounce(query, 300);

useEffect(() => {
  if (debouncedQuery) {
    searchProducts(debouncedQuery);
  }
}, [debouncedQuery]);
```

### 5. Virtual Scrolling

```typescript
// Use react-window for long lists
import { FixedSizeList } from 'react-window';

<FixedSizeList
  height={600}
  itemCount={products.length}
  itemSize={200}
  width="100%"
>
  {({ index, style }) => (
    <div style={style}>
      <ProductCard product={products[index]} />
    </div>
  )}
</FixedSizeList>
```

### Performance Metrics

- **First Contentful Paint (FCP)**: < 1.8s
- **Largest Contentful Paint (LCP)**: < 2.5s
- **Time to Interactive (TTI)**: < 3.8s
- **Cumulative Layout Shift (CLS)**: < 0.1
- **First Input Delay (FID)**: < 100ms

---

## Security Considerations

### 1. Authentication

- JWT tokens stored in HTTP-only cookies
- CSRF protection enabled
- Session timeout: 15 minutes (access token)
- Refresh token rotation

### 2. Input Validation

```typescript
// Using Zod for form validation
import { z } from 'zod';

const loginSchema = z.object({
  email: z.string().email('Invalid email address'),
  password: z.string().min(8, 'Password must be at least 8 characters'),
});

const checkoutSchema = z.object({
  shippingAddress: z.object({
    street: z.string().min(1, 'Street is required'),
    city: z.string().min(1, 'City is required'),
    zip: z.string().regex(/^\d{5}$/, 'Invalid ZIP code'),
  }),
  paymentMethod: z.enum(['credit_card', 'paypal']),
});
```

### 3. XSS Protection

```typescript
// Sanitize user input
import DOMPurify from 'isomorphic-dompurify';

const sanitizedHTML = DOMPurify.sanitize(userInput);
```

### 4. Environment Variables

```bash
# .env.local
NEXT_PUBLIC_API_URL=https://api.ecommerz.com
NEXT_PUBLIC_CDN_URL=https://cdn.ecommerz.com
NEXTAUTH_URL=https://ecommerz.com
NEXTAUTH_SECRET=your-secret-key
KEYCLOAK_CLIENT_ID=ecommerce-frontend
KEYCLOAK_CLIENT_SECRET=your-client-secret
KEYCLOAK_ISSUER=https://keycloak.ecommerz.com/realms/ecommerce
```

### 5. CSP Headers

```javascript
// next.config.js
const securityHeaders = [
  {
    key: 'Content-Security-Policy',
    value: [
      "default-src 'self'",
      "script-src 'self' 'unsafe-eval' 'unsafe-inline'",
      "style-src 'self' 'unsafe-inline'",
      "img-src 'self' data: https://cdn.ecommerz.com",
      "font-src 'self' data:",
      "connect-src 'self' https://api.ecommerz.com",
    ].join('; '),
  },
  {
    key: 'X-Frame-Options',
    value: 'DENY',
  },
  {
    key: 'X-Content-Type-Options',
    value: 'nosniff',
  },
];
```

---

## Testing Strategy

### 1. Unit Tests (Jest + React Testing Library)

```typescript
// __tests__/components/ProductCard.test.tsx
import { render, screen } from '@testing-library/react';
import { ProductCard } from '@/components/product/ProductCard';

describe('ProductCard', () => {
  const mockProduct = {
    id: 1,
    name: 'Test Product',
    price: 99.99,
    image: '/test-image.jpg',
    rating: 4.5,
  };

  it('renders product name', () => {
    render(<ProductCard product={mockProduct} />);
    expect(screen.getByText('Test Product')).toBeInTheDocument();
  });

  it('displays price', () => {
    render(<ProductCard product={mockProduct} />);
    expect(screen.getByText('$99.99')).toBeInTheDocument();
  });
});
```

### 2. Integration Tests

```typescript
// __tests__/flows/checkout.test.tsx
import { render, screen, waitFor } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { CheckoutPage } from '@/app/(shop)/checkout/page';

describe('Checkout Flow', () => {
  it('completes checkout successfully', async () => {
    render(<CheckoutPage />);
    
    // Fill shipping address
    await userEvent.type(screen.getByLabelText('Street'), '123 Main St');
    await userEvent.type(screen.getByLabelText('City'), 'New York');
    
    // Select payment method
    await userEvent.click(screen.getByLabelText('Credit Card'));
    
    // Submit order
    await userEvent.click(screen.getByText('Place Order'));
    
    // Verify success
    await waitFor(() => {
      expect(screen.getByText('Order placed successfully')).toBeInTheDocument();
    });
  });
});
```

### 3. E2E Tests (Playwright)

```typescript
// e2e/checkout.spec.ts
import { test, expect } from '@playwright/test';

test('complete purchase flow', async ({ page }) => {
  // Navigate to product
  await page.goto('/products/laptop-dell-xps15');
  
  // Add to cart
  await page.click('[data-testid="add-to-cart"]');
  await expect(page.locator('[data-testid="cart-count"]')).toHaveText('1');
  
  // Go to checkout
  await page.click('[data-testid="cart-icon"]');
  await page.click('text=Checkout');
  
  // Fill form
  await page.fill('[name="email"]', 'test@example.com');
  await page.fill('[name="street"]', '123 Main St');
  
  // Complete order
  await page.click('text=Place Order');
  await expect(page).toHaveURL(/\/account\/orders\/\d+/);
});
```

---

## Deployment

### Environment Variables

```bash
# Production
NEXT_PUBLIC_API_URL=https://api.ecommerz.com
NEXT_PUBLIC_CDN_URL=https://cdn.ecommerz.com
NEXTAUTH_URL=https://ecommerz.com
NEXTAUTH_SECRET=production-secret-key
KEYCLOAK_CLIENT_ID=ecommerce-frontend
KEYCLOAK_CLIENT_SECRET=production-client-secret
KEYCLOAK_ISSUER=https://keycloak.ecommerz.com/realms/ecommerce
NEXT_PUBLIC_GA_ID=G-XXXXXXXXXX
```

### Build Configuration

```javascript
// next.config.js
/** @type {import('next').NextConfig} */
const nextConfig = {
  output: 'standalone',
  images: {
    domains: ['cdn.ecommerz.com', 's3.amazonaws.com'],
    formats: ['image/avif', 'image/webp'],
  },
  experimental: {
    optimizeCss: true,
  },
  compress: true,
  swcMinify: true,
  async headers() {
    return [
      {
        source: '/:path*',
        headers: securityHeaders,
      },
    ];
  },
  async rewrites() {
    return [
      {
        source: '/api/:path*',
        destination: 'https://api.ecommerz.com/api/:path*',
      },
    ];
  },
};

module.exports = nextConfig;
```

### Docker Configuration

```dockerfile
# Dockerfile
FROM node:20-alpine AS base

# Dependencies
FROM base AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci

# Builder
FROM base AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build

# Runner
FROM base AS runner
WORKDIR /app

ENV NODE_ENV production

RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs

COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs

EXPOSE 3000

ENV PORT 3000

CMD ["node", "server.js"]
```

### Health Check

```typescript
// app/api/health/route.ts
export async function GET() {
  return Response.json({
    status: 'healthy',
    version: process.env.npm_package_version,
    timestamp: new Date().toISOString(),
  });
}
```

---

## Future Enhancements

1. **Progressive Web App (PWA)**
   - Offline support
   - Push notifications
   - Install prompts

2. **Internationalization (i18n)**
   - Multi-language support
   - Currency conversion
   - RTL support

3. **Advanced Features**
   - Voice search
   - AR product preview
   - Live chat support
   - Social login (Apple, Twitter)

4. **Performance**
   - Service workers
   - WebAssembly for heavy computations
   - Edge functions

5. **Analytics**
   - Heatmaps (Hotjar)
   - Session recordings
   - A/B testing framework

6. **Accessibility**
   - WCAG 2.1 Level AA compliance
   - Screen reader optimization
   - Keyboard navigation improvements

---

## Summary

### Technical Specifications

- **Framework**: Next.js 14 with App Router
- **Rendering**: Hybrid (SSR + SSG + CSR)
- **Type Safety**: TypeScript 5
- **Styling**: Tailwind CSS + shadcn/ui
- **State**: Redux Toolkit + React Query
- **Authentication**: NextAuth.js with Keycloak
- **Testing**: Jest + React Testing Library + Playwright
- **Deployment**: Docker + Kubernetes

### Key Metrics

- **Performance Score**: 95+ (Lighthouse)
- **Accessibility Score**: 100 (Lighthouse)
- **Bundle Size**: < 200KB (gzipped)
- **Page Load**: < 2s (First Contentful Paint)
- **Time to Interactive**: < 3s

### Best Practices

- ✅ Server-side rendering for SEO
- ✅ Code splitting & lazy loading
- ✅ Image optimization
- ✅ Caching strategies
- ✅ Error boundaries
- ✅ Security headers
- ✅ Responsive design
- ✅ Accessibility (WCAG 2.1)
- ✅ Progressive enhancement
- ✅ Performance monitoring

---

**Status**: ✅ Complete Documentation  
**Last Updated**: January 10, 2026
