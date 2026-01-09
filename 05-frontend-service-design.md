# Frontend Service Design - Next.js E-Commerce Application

## Overview

**Technology Stack**: Next.js 14+ (React 18+)  
**Rendering**: SSR + SSG + CSR (Hybrid)  
**Port**: 3000  
**API Communication**: REST via Kong API Gateway  
**State Management**: Redux Toolkit + React Query  
**Styling**: Tailwind CSS  
**Authentication**: Keycloak (OAuth2/OIDC)

---

## Architecture Overview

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
    
    NextJS --> Gateway
    NextJS --> Keycloak
    NextJS --> CDN
    
    Gateway --> UserSvc[User Service]
    Gateway --> ProductSvc[Product Service]
    Gateway --> CartSvc[Cart Service]
    Gateway --> OrderSvc[Order Service]
```

---

## Directory Structure

```
frontend-service/
├── src/
│   ├── app/                      # Next.js 14 App Router
│   │   ├── (auth)/              # Auth layout group
│   │   │   ├── login/
│   │   │   │   └── page.tsx
│   │   │   ├── register/
│   │   │   │   └── page.tsx
│   │   │   └── layout.tsx
│   │   ├── (shop)/              # Main shop layout
│   │   │   ├── page.tsx         # Home page
│   │   │   ├── products/
│   │   │   │   ├── page.tsx     # Product listing
│   │   │   │   ├── [slug]/
│   │   │   │   │   └── page.tsx # Product detail
│   │   │   │   └── category/
│   │   │   │       └── [category]/
│   │   │   │           └── page.tsx
│   │   │   ├── search/
│   │   │   │   └── page.tsx
│   │   │   ├── cart/
│   │   │   │   └── page.tsx
│   │   │   ├── checkout/
│   │   │   │   └── page.tsx
│   │   │   └── layout.tsx
│   │   ├── (account)/           # User account layout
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
│   │   │   └── layout.tsx
│   │   ├── api/                 # API routes
│   │   │   ├── auth/
│   │   │   │   └── [...nextauth]/
│   │   │   │       └── route.ts
│   │   │   └── webhook/
│   │   │       └── route.ts
│   │   ├── layout.tsx           # Root layout
│   │   └── error.tsx
│   ├── components/              # React components
│   │   ├── layout/
│   │   │   ├── Header.tsx
│   │   │   ├── Footer.tsx
│   │   │   ├── Sidebar.tsx
│   │   │   └── Navigation.tsx
│   │   ├── product/
│   │   │   ├── ProductCard.tsx
│   │   │   ├── ProductGrid.tsx
│   │   │   ├── ProductDetail.tsx
│   │   │   └── ProductFilters.tsx
│   │   ├── cart/
│   │   │   ├── CartItem.tsx
│   │   │   ├── CartSummary.tsx
│   │   │   └── MiniCart.tsx
│   │   ├── checkout/
│   │   │   ├── CheckoutForm.tsx
│   │   │   ├── ShippingForm.tsx
│   │   │   ├── PaymentForm.tsx
│   │   │   └── OrderSummary.tsx
│   │   ├── common/
│   │   │   ├── Button.tsx
│   │   │   ├── Input.tsx
│   │   │   ├── Modal.tsx
│   │   │   ├── Spinner.tsx
│   │   │   └── Toast.tsx
│   │   └── features/
│   │       ├── SearchBar.tsx
│   │       ├── ReviewList.tsx
│   │       └── RecommendationCarousel.tsx
│   ├── lib/                     # Utilities & configs
│   │   ├── api/
│   │   │   ├── client.ts        # API client (axios)
│   │   │   ├── endpoints.ts
│   │   │   └── interceptors.ts
│   │   ├── auth/
│   │   │   ├── keycloak.ts
│   │   │   └── session.ts
│   │   ├── hooks/
│   │   │   ├── useAuth.ts
│   │   │   ├── useCart.ts
│   │   │   ├── useProducts.ts
│   │   │   └── useOrders.ts
│   │   ├── utils/
│   │   │   ├── formatters.ts
│   │   │   ├── validators.ts
│   │   │   └── constants.ts
│   │   └── types/
│   │       ├── product.ts
│   │       ├── cart.ts
│   │       ├── order.ts
│   │       └── user.ts
│   ├── store/                   # Redux store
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
│   └── fonts/
├── .env.local
├── .env.production
├── next.config.js
├── tailwind.config.js
├── tsconfig.json
└── package.json
```

---

## Page Routing & Rendering Strategy

### Server-Side Rendering (SSR)

**Use Cases**: Dynamic content that changes per request

1. **Product Detail Page** (`/products/[slug]`)
   - Fetch product data on each request
   - SEO optimized with meta tags
   - Dynamic Open Graph images

```typescript
// src/app/(shop)/products/[slug]/page.tsx
import { Metadata } from 'next';
import { getProductBySlug } from '@/lib/api/products';

export async function generateMetadata({ params }: { params: { slug: string } }): Promise<Metadata> {
  const product = await getProductBySlug(params.slug);
  
  return {
    title: product.name,
    description: product.description,
    openGraph: {
      title: product.name,
      description: product.description,
      images: [product.images[0].url],
    },
  };
}

export default async function ProductPage({ params }: { params: { slug: string } }) {
  const product = await getProductBySlug(params.slug);
  
  return (
    <div>
      <ProductDetail product={product} />
      <ReviewList productId={product.id} />
      <RecommendationCarousel productId={product.id} />
    </div>
  );
}
```

2. **Search Results** (`/search`)
3. **User Dashboard** (`/profile`, `/orders`)

---

### Static Site Generation (SSG)

**Use Cases**: Content that can be pre-rendered

1. **Home Page** (`/`)
   - Featured products
   - Categories
   - Promotional banners

```typescript
// src/app/(shop)/page.tsx
import { getFeaturedProducts, getCategories } from '@/lib/api/products';

export const revalidate = 3600; // Revalidate every hour (ISR)

export default async function HomePage() {
  const [featuredProducts, categories] = await Promise.all([
    getFeaturedProducts(),
    getCategories(),
  ]);
  
  return (
    <div>
      <HeroSection />
      <CategoryGrid categories={categories} />
      <FeaturedProducts products={featuredProducts} />
      <TrendingSection />
    </div>
  );
}
```

2. **Category Pages** (`/products/category/[category]`)
3. **Static Pages** (`/about`, `/contact`, `/faq`)

---

### Client-Side Rendering (CSR)

**Use Cases**: Interactive components with user-specific data

1. **Shopping Cart**
2. **User Profile Editing**
3. **Real-time Search**
4. **Product Filters**

```typescript
// src/components/cart/MiniCart.tsx
'use client';

import { useCart } from '@/lib/hooks/useCart';
import { useAuth } from '@/lib/hooks/useAuth';

export default function MiniCart() {
  const { user } = useAuth();
  const { data: cart, isLoading } = useCart(user?.id);
  
  if (isLoading) return <Spinner />;
  
  return (
    <div className="mini-cart">
      <div className="cart-badge">{cart?.items.length || 0}</div>
      <CartDropdown items={cart?.items} />
    </div>
  );
}
```

---

## State Management

### Redux Store Structure

```typescript
// src/store/index.ts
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
    getDefaultMiddleware().concat(loggerMiddleware),
});

export type RootState = ReturnType<typeof store.getState>;
export type AppDispatch = typeof store.dispatch;
```

### Auth Slice

```typescript
// src/store/slices/authSlice.ts
import { createSlice, PayloadAction } from '@reduxjs/toolkit';

interface AuthState {
  user: User | null;
  accessToken: string | null;
  isAuthenticated: boolean;
}

const initialState: AuthState = {
  user: null,
  accessToken: null,
  isAuthenticated: false,
};

const authSlice = createSlice({
  name: 'auth',
  initialState,
  reducers: {
    setCredentials: (state, action: PayloadAction<{ user: User; accessToken: string }>) => {
      state.user = action.payload.user;
      state.accessToken = action.payload.accessToken;
      state.isAuthenticated = true;
    },
    logout: (state) => {
      state.user = null;
      state.accessToken = null;
      state.isAuthenticated = false;
    },
  },
});

export const { setCredentials, logout } = authSlice.actions;
export default authSlice.reducer;
```

### Cart Slice

```typescript
// src/store/slices/cartSlice.ts
import { createSlice, PayloadAction } from '@reduxjs/toolkit';

interface CartState {
  items: CartItem[];
  total: number;
  isOpen: boolean;
}

const initialState: CartState = {
  items: [],
  total: 0,
  isOpen: false,
};

const cartSlice = createSlice({
  name: 'cart',
  initialState,
  reducers: {
    addItem: (state, action: PayloadAction<CartItem>) => {
      const existingItem = state.items.find(item => item.product_id === action.payload.product_id);
      if (existingItem) {
        existingItem.quantity += action.payload.quantity;
      } else {
        state.items.push(action.payload);
      }
      state.total = calculateTotal(state.items);
    },
    removeItem: (state, action: PayloadAction<string>) => {
      state.items = state.items.filter(item => item.id !== action.payload);
      state.total = calculateTotal(state.items);
    },
    updateQuantity: (state, action: PayloadAction<{ id: string; quantity: number }>) => {
      const item = state.items.find(item => item.id === action.payload.id);
      if (item) {
        item.quantity = action.payload.quantity;
        state.total = calculateTotal(state.items);
      }
    },
    clearCart: (state) => {
      state.items = [];
      state.total = 0;
    },
    toggleCart: (state) => {
      state.isOpen = !state.isOpen;
    },
  },
});

export const { addItem, removeItem, updateQuantity, clearCart, toggleCart } = cartSlice.actions;
export default cartSlice.reducer;
```

---

## React Query for Server State

```typescript
// src/lib/hooks/useProducts.ts
import { useQuery } from '@tanstack/react-query';
import { getProducts } from '@/lib/api/products';

export function useProducts(filters: ProductFilters) {
  return useQuery({
    queryKey: ['products', filters],
    queryFn: () => getProducts(filters),
    staleTime: 5 * 60 * 1000, // 5 minutes
    cacheTime: 30 * 60 * 1000, // 30 minutes
  });
}

export function useProduct(slug: string) {
  return useQuery({
    queryKey: ['product', slug],
    queryFn: () => getProductBySlug(slug),
    staleTime: 10 * 60 * 1000,
  });
}
```

```typescript
// src/lib/hooks/useCart.ts
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import { getCart, addToCart, updateCartItem } from '@/lib/api/cart';

export function useCart(userId?: number) {
  return useQuery({
    queryKey: ['cart', userId],
    queryFn: () => getCart(),
    enabled: !!userId,
  });
}

export function useAddToCart() {
  const queryClient = useQueryClient();
  
  return useMutation({
    mutationFn: addToCart,
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['cart'] });
    },
  });
}
```

---

## API Client Configuration

```typescript
// src/lib/api/client.ts
import axios from 'axios';
import { getSession } from 'next-auth/react';

const apiClient = axios.create({
  baseURL: process.env.NEXT_PUBLIC_API_URL || 'http://localhost:8000/api/v1',
  timeout: 10000,
  headers: {
    'Content-Type': 'application/json',
  },
});

// Request interceptor - Add auth token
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

// Response interceptor - Handle errors
apiClient.interceptors.response.use(
  (response) => response.data,
  async (error) => {
    if (error.response?.status === 401) {
      // Redirect to login
      window.location.href = '/login';
    }
    return Promise.reject(error);
  }
);

export default apiClient;
```

---

## Key Components

### Product Card

```typescript
// src/components/product/ProductCard.tsx
'use client';

import Image from 'next/image';
import Link from 'next/link';
import { useAddToCart } from '@/lib/hooks/useCart';
import { Product } from '@/lib/types/product';

interface ProductCardProps {
  product: Product;
}

export default function ProductCard({ product }: ProductCardProps) {
  const addToCart = useAddToCart();
  
  const handleAddToCart = () => {
    addToCart.mutate({
      product_id: product.id,
      quantity: 1,
    });
  };
  
  return (
    <div className="product-card rounded-lg border p-4 hover:shadow-lg transition">
      <Link href={`/products/${product.slug}`}>
        <div className="relative h-64 mb-4">
          <Image
            src={product.images[0]?.url}
            alt={product.name}
            fill
            className="object-cover rounded"
          />
          {product.discount_percentage > 0 && (
            <span className="absolute top-2 right-2 bg-red-500 text-white px-2 py-1 rounded text-sm">
              -{product.discount_percentage}%
            </span>
          )}
        </div>
        <h3 className="font-semibold text-lg mb-2">{product.name}</h3>
        <div className="flex items-center mb-2">
          <span className="text-yellow-500">★</span>
          <span className="ml-1">{product.rating}</span>
          <span className="ml-1 text-gray-500">({product.review_count})</span>
        </div>
        <div className="flex items-center justify-between">
          <div>
            <span className="text-2xl font-bold">${product.price}</span>
            {product.compare_at_price > product.price && (
              <span className="ml-2 line-through text-gray-500">
                ${product.compare_at_price}
              </span>
            )}
          </div>
        </div>
      </Link>
      <button
        onClick={handleAddToCart}
        disabled={!product.in_stock}
        className="mt-4 w-full bg-blue-600 text-white py-2 rounded hover:bg-blue-700 disabled:bg-gray-300"
      >
        {product.in_stock ? 'Add to Cart' : 'Out of Stock'}
      </button>
    </div>
  );
}
```

### Search Bar with Autocomplete

```typescript
// src/components/features/SearchBar.tsx
'use client';

import { useState, useEffect } from 'react';
import { useRouter } from 'next/navigation';
import { useDebounce } from '@/lib/hooks/useDebounce';
import { searchSuggestions } from '@/lib/api/search';

export default function SearchBar() {
  const router = useRouter();
  const [query, setQuery] = useState('');
  const [suggestions, setSuggestions] = useState([]);
  const [isOpen, setIsOpen] = useState(false);
  
  const debouncedQuery = useDebounce(query, 300);
  
  useEffect(() => {
    if (debouncedQuery.length >= 3) {
      searchSuggestions(debouncedQuery).then(data => {
        setSuggestions(data.suggestions);
        setIsOpen(true);
      });
    } else {
      setSuggestions([]);
      setIsOpen(false);
    }
  }, [debouncedQuery]);
  
  const handleSearch = (e: React.FormEvent) => {
    e.preventDefault();
    if (query.trim()) {
      router.push(`/search?q=${encodeURIComponent(query)}`);
      setIsOpen(false);
    }
  };
  
  return (
    <div className="relative">
      <form onSubmit={handleSearch}>
        <input
          type="text"
          value={query}
          onChange={(e) => setQuery(e.target.value)}
          placeholder="Search products..."
          className="w-full px-4 py-2 border rounded-lg"
        />
      </form>
      
      {isOpen && suggestions.length > 0 && (
        <div className="absolute z-50 w-full mt-2 bg-white border rounded-lg shadow-lg">
          {suggestions.map((suggestion, index) => (
            <div
              key={index}
              className="px-4 py-2 hover:bg-gray-100 cursor-pointer"
              onClick={() => {
                setQuery(suggestion);
                router.push(`/search?q=${encodeURIComponent(suggestion)}`);
                setIsOpen(false);
              }}
            >
              {suggestion}
            </div>
          ))}
        </div>
      )}
    </div>
  );
}
```

### Checkout Flow

```typescript
// src/app/(shop)/checkout/page.tsx
'use client';

import { useState } from 'react';
import { useCart } from '@/lib/hooks/useCart';
import { useAuth } from '@/lib/hooks/useAuth';
import { createOrder } from '@/lib/api/orders';
import { useRouter } from 'next/navigation';
import ShippingForm from '@/components/checkout/ShippingForm';
import PaymentForm from '@/components/checkout/PaymentForm';
import OrderSummary from '@/components/checkout/OrderSummary';

export default function CheckoutPage() {
  const router = useRouter();
  const { user } = useAuth();
  const { data: cart } = useCart(user?.id);
  const [step, setStep] = useState(1);
  const [shippingAddress, setShippingAddress] = useState(null);
  const [paymentMethod, setPaymentMethod] = useState(null);
  
  const handlePlaceOrder = async () => {
    try {
      const order = await createOrder({
        cart_id: cart.cart_id,
        shipping_address_id: shippingAddress.id,
        payment_method: paymentMethod,
      });
      
      router.push(`/orders/${order.order_id}/confirmation`);
    } catch (error) {
      console.error('Order failed:', error);
    }
  };
  
  return (
    <div className="container mx-auto px-4 py-8">
      <div className="grid grid-cols-1 lg:grid-cols-3 gap-8">
        <div className="lg:col-span-2">
          {step === 1 && (
            <ShippingForm
              onComplete={(address) => {
                setShippingAddress(address);
                setStep(2);
              }}
            />
          )}
          {step === 2 && (
            <PaymentForm
              onComplete={(method) => {
                setPaymentMethod(method);
                setStep(3);
              }}
            />
          )}
          {step === 3 && (
            <div>
              <h2>Review Your Order</h2>
              <button onClick={handlePlaceOrder}>Place Order</button>
            </div>
          )}
        </div>
        
        <div>
          <OrderSummary cart={cart} />
        </div>
      </div>
    </div>
  );
}
```

---

## Performance Optimization

### Image Optimization

```typescript
// Use Next.js Image component with automatic optimization
<Image
  src={product.image}
  alt={product.name}
  width={800}
  height={600}
  priority={isAboveFold}
  placeholder="blur"
  blurDataURL={product.blurDataUrl}
/>
```

### Code Splitting

```typescript
// Dynamic imports for heavy components
import dynamic from 'next/dynamic';

const ReviewList = dynamic(() => import('@/components/features/ReviewList'), {
  loading: () => <Spinner />,
  ssr: false,
});
```

### Caching Strategy

```typescript
// next.config.js
module.exports = {
  images: {
    domains: ['cdn.ecommerz.com'],
    formats: ['image/avif', 'image/webp'],
  },
  experimental: {
    optimizeCss: true,
  },
  headers: async () => [
    {
      source: '/:all*(svg|jpg|png|webp)',
      headers: [
        {
          key: 'Cache-Control',
          value: 'public, max-age=31536000, immutable',
        },
      ],
    },
  ],
};
```

---

## Environment Variables

```bash
# .env.local
NEXT_PUBLIC_API_URL=http://localhost:8000/api/v1
NEXT_PUBLIC_KEYCLOAK_URL=http://localhost:8080
NEXT_PUBLIC_KEYCLOAK_REALM=ecommerce
NEXT_PUBLIC_KEYCLOAK_CLIENT_ID=frontend-client

# Server-side only
KEYCLOAK_CLIENT_SECRET=your-secret-here
NEXTAUTH_SECRET=your-nextauth-secret
NEXTAUTH_URL=http://localhost:3000
```

---

## SEO Optimization

```typescript
// src/app/layout.tsx
import { Metadata } from 'next';

export const metadata: Metadata = {
  title: {
    default: 'E-Commerz - Your Online Shopping Destination',
    template: '%s | E-Commerz',
  },
  description: 'Shop the latest products at the best prices',
  keywords: ['ecommerce', 'online shopping', 'electronics', 'fashion'],
  authors: [{ name: 'E-Commerz' }],
  openGraph: {
    type: 'website',
    locale: 'en_US',
    url: 'https://ecommerz.com',
    siteName: 'E-Commerz',
  },
  twitter: {
    card: 'summary_large_image',
    site: '@ecommerz',
  },
  robots: {
    index: true,
    follow: true,
  },
};
```

---

## Deployment

### Production Build

```bash
npm run build
npm run start
```

### Docker Configuration

```dockerfile
# Dockerfile
FROM node:20-alpine AS base

FROM base AS deps
WORKDIR /app
COPY package*.json ./
RUN npm ci

FROM base AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build

FROM base AS runner
WORKDIR /app

ENV NODE_ENV=production

COPY --from=builder /app/public ./public
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static

EXPOSE 3000
CMD ["node", "server.js"]
```

---

This completes the Frontend Service design. Ready to continue with Keycloak integration details?
