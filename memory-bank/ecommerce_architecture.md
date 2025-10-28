# Modern E-Commerce - Architecture Documentation

**Framework:** Nuxt.js 3 + Medusa.js + Strapi  
**Architecture Type:** Headless E-Commerce with SSR/SSG Hybrid  
**Last Updated:** January 27, 2025

---

## 📋 Table of Contents

- [Architecture Overview](#architecture-overview)
- [System Architecture](#system-architecture)
- [Frontend Architecture](#frontend-architecture)
- [Backend Architecture](#backend-architecture)
- [State Management](#state-management)
- [Data Flow](#data-flow)
- [API Architecture](#api-architecture)
- [Database Design](#database-design)
- [Caching Strategy](#caching-strategy)
- [Performance Architecture](#performance-architecture)
- [Security Architecture](#security-architecture)
- [Deployment Architecture](#deployment-architecture)

---

## 🏗️ Architecture Overview

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Client Layer                             │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────┐ │
│  │   Web Browser    │  │  Mobile Browser  │  │  PWA/Native  │ │
│  │   (Desktop)      │  │   (Responsive)   │  │  (Optional)  │ │
│  └────────┬─────────┘  └────────┬─────────┘  └──────┬───────┘ │
└───────────┼──────────────────────┼────────────────────┼─────────┘
            │                      │                    │
            └──────────────────────┴────────────────────┘
                                   │
            ┌──────────────────────┴────────────────────────┐
            │           CDN Layer (Cloudflare)              │
            │  - Static assets caching                      │
            │  - Image optimization                         │
            │  - DDoS protection                            │
            └──────────────────────┬────────────────────────┘
                                   │
            ┌──────────────────────┴────────────────────────┐
            │         Frontend (Nuxt.js 3 SSR/SSG)         │
            │  ┌────────────────────────────────────────┐  │
            │  │  Presentation Layer                    │  │
            │  │  - Vue Components                      │  │
            │  │  - Tailwind CSS                        │  │
            │  │  - GSAP Animations                     │  │
            │  └────────────────┬───────────────────────┘  │
            │                   │                            │
            │  ┌────────────────┴───────────────────────┐  │
            │  │  State Management (Pinia)              │  │
            │  │  - Cart Store                          │  │
            │  │  - Auth Store                          │  │
            │  │  - Product Store                       │  │
            │  └────────────────┬───────────────────────┘  │
            └───────────────────┼────────────────────────────┘
                                │
                ┌───────────────┴────────────────┐
                │                                │
    ┌───────────▼─────────────┐    ┌────────────▼──────────────┐
    │  E-Commerce Backend      │    │  Content Management       │
    │  (Medusa.js)             │    │  (Strapi CMS)             │
    │  ┌────────────────────┐  │    │  ┌─────────────────────┐ │
    │  │ Product Service    │  │    │  │ Blog Service        │ │
    │  │ Cart Service       │  │    │  │ Page Service        │ │
    │  │ Order Service      │  │    │  │ Media Library       │ │
    │  │ Payment Service    │  │    │  │ i18n Service        │ │
    │  │ Fulfillment        │  │    │  └─────────────────────┘ │
    │  └────────────────────┘  │    └───────────────────────────┘
    └────────────┬──────────────┘                │
                 │                                │
                 └────────────┬───────────────────┘
                              │
            ┌─────────────────┴──────────────────────┐
            │                                         │
    ┌───────▼─────────┐  ┌────────▼────────┐  ┌────▼─────────┐
    │  PostgreSQL     │  │  Redis Cache    │  │ MeiliSearch  │
    │  (Primary DB)   │  │  (Session/Cart) │  │  (Search)    │
    └─────────────────┘  └─────────────────┘  └──────────────┘
```

---

## 💻 System Architecture

### Architecture Pattern: **Headless Commerce with Microservices**

```
┌──────────────────────────────────────────────────────────┐
│                  Frontend Layer                          │
│  ┌────────────────┐  ┌────────────────┐  ┌────────────┐ │
│  │  Static Pages  │  │  Dynamic Pages │  │  API Routes│ │
│  │  (SSG)         │  │  (SSR/ISR)     │  │  (Server)  │ │
│  └────────────────┘  └────────────────┘  └────────────┘ │
└───────────────┬──────────────────────────────────────────┘
                │
    ┌───────────┴────────────┐
    │                        │
┌───▼──────────────┐  ┌──────▼──────────────┐
│  API Gateway      │  │  BFF (Backend for   │
│  (Unified Entry)  │  │  Frontend)          │
└───┬──────────────┘  └──────┬──────────────┘
    │                        │
    └───────────┬────────────┘
                │
    ┌───────────┴────────────────────────────┐
    │                                        │
┌───▼─────────────────┐  ┌──────────────────▼───────────┐
│  E-Commerce Services │  │  Content Services            │
│  (Medusa.js)         │  │  (Strapi)                    │
│                      │  │                              │
│  ┌────────────────┐  │  │  ┌────────────────────────┐ │
│  │ Product Svc    │  │  │  │ Blog Content           │ │
│  │ Cart Svc       │  │  │  │ Page Content           │ │
│  │ Order Svc      │  │  │  │ Media Management       │ │
│  │ Customer Svc   │  │  │  │ Localization           │ │
│  │ Payment Svc    │  │  │  └────────────────────────┘ │
│  │ Inventory Svc  │  │  │                              │
│  └────────────────┘  │  └──────────────────────────────┘
└──────────────────────┘
```

### Service Communication

```
Frontend (Nuxt.js)
    │
    ├─ REST API ────→ Medusa.js (Products, Cart, Orders)
    ├─ REST API ────→ Strapi (Blog, Pages, Media)
    ├─ WebSocket ───→ Real-time updates (stock, prices)
    └─ GraphQL ─────→ MeiliSearch (Product search)
```

---

## 🎨 Frontend Architecture

### Component Architecture

```
app.vue (Root)
│
├── layouts/
│   ├── default.vue (Main layout)
│   │   ├── TheHeader
│   │   │   ├── TheNavigation
│   │   │   │   ├── NavigationMenu
│   │   │   │   ├── MegaMenu (Shop dropdown)
│   │   │   │   └── MobileMenu
│   │   │   ├── SearchBar
│   │   │   ├── CartButton (with counter)
│   │   │   ├── AccountButton
│   │   │   └── LanguageSwitcher
│   │   │
│   │   ├── <slot /> (Page content)
│   │   │
│   │   └── TheFooter
│   │       ├── FooterNavigation
│   │       ├── NewsletterSignup
│   │       ├── SocialLinks
│   │       └── PaymentBadges
│   │
│   ├── checkout.vue (Minimal layout for checkout)
│   └── account.vue (Account layout with sidebar)
│
├── pages/
│   ├── index.vue (Homepage)
│   ├── shop/
│   │   ├── index.vue (Product listing)
│   │   └── [category]/
│   │       └── [subcategory].vue
│   ├── products/
│   │   └── [slug].vue (Product detail)
│   ├── collections/
│   │   ├── index.vue
│   │   └── [slug].vue
│   ├── cart.vue
│   ├── checkout/
│   │   ├── index.vue (Shipping)
│   │   ├── payment.vue
│   │   └── success/[orderId].vue
│   ├── account/
│   │   ├── index.vue (Dashboard)
│   │   ├── orders/
│   │   │   ├── index.vue
│   │   │   └── [id].vue
│   │   ├── addresses.vue
│   │   ├── wishlists.vue
│   │   └── settings.vue
│   ├── auth/
│   │   ├── login.vue
│   │   ├── register.vue
│   │   └── forgot-password.vue
│   ├── blog/
│   │   ├── index.vue
│   │   └── [slug].vue
│   ├── about.vue
│   ├── contact.vue
│   └── help/
│       ├── index.vue
│       └── [slug].vue
│
└── components/
    ├── product/
    │   ├── ProductCard.vue
    │   ├── ProductGrid.vue
    │   ├── ProductGallery.vue
    │   ├── ProductInfo.vue
    │   ├── VariantSelector.vue
    │   ├── AddToCartButton.vue
    │   ├── ProductReviews.vue
    │   └── QuickView.vue
    │
    ├── cart/
    │   ├── CartItem.vue
    │   ├── CartSummary.vue
    │   ├── PromoCodeInput.vue
    │   └── EmptyCart.vue
    │
    ├── checkout/
    │   ├── AddressForm.vue
    │   ├── ShippingMethod.vue
    │   ├── PaymentMethod.vue
    │   ├── OrderSummary.vue
    │   └── ProgressSteps.vue
    │
    ├── common/
    │   ├── Button.vue
    │   ├── Input.vue
    │   ├── Select.vue
    │   ├── Modal.vue
    │   ├── Notification.vue
    │   ├── Loading.vue
    │   ├── Breadcrumbs.vue
    │   └── Pagination.vue
    │
    ├── filters/
    │   ├── FilterSidebar.vue
    │   ├── PriceRange.vue
    │   ├── ColorFilter.vue
    │   ├── SizeFilter.vue
    │   └── ActiveFilters.vue
    │
    └── animations/
        ├── FadeIn.vue
        ├── SlideUp.vue
        ├── PageTransition.vue
        └── ProductCardHover.vue
```

### Component Patterns

#### **Smart Components (Container)**
```typescript
// pages/shop/index.vue
<script setup lang="ts">
const productStore = useProductStore()
const { filters, products, loading } = storeToRefs(productStore)

const applyFilters = (newFilters: Filters) => {
  productStore.setFilters(newFilters)
  productStore.fetchProducts()
}
</script>

<template>
  <div>
    <FilterSidebar :filters="filters" @update="applyFilters" />
    <ProductGrid :products="products" :loading="loading" />
  </div>
</template>
```

#### **Dumb Components (Presentational)**
```typescript
// components/product/ProductCard.vue
<script setup lang="ts">
interface Props {
  product: Product
  showQuickView?: boolean
}
const props = defineProps<Props>()
const emit = defineEmits<{
  addToCart: [product: Product]
  addToWishlist: [product: Product]
}>()
</script>

<template>
  <div class="product-card">
    <ProductImage :src="product.thumbnail" />
    <ProductInfo :product="product" />
    <AddToCartButton @click="emit('addToCart', product)" />
  </div>
</template>
```

### Composition API Usage

```typescript
// composables/useCart.ts
export const useCart = () => {
  const cartStore = useCartStore()
  
  const addToCart = async (productId: string, variantId: string, quantity: number) => {
    try {
      await cartStore.addItem({ productId, variantId, quantity })
      // Show success notification
      useNotification().success('Added to cart')
    } catch (error) {
      useNotification().error('Failed to add to cart')
    }
  }
  
  const updateQuantity = async (itemId: string, quantity: number) => {
    await cartStore.updateItem(itemId, quantity)
  }
  
  return {
    cart: computed(() => cartStore.cart),
    itemCount: computed(() => cartStore.itemCount),
    total: computed(() => cartStore.total),
    addToCart,
    updateQuantity
  }
}
```

---

## 🔧 Backend Architecture

### Medusa.js Service Structure

```
medusa-backend/
│
├── src/
│   ├── api/
│   │   ├── routes/
│   │   │   ├── admin/         # Admin API endpoints
│   │   │   └── store/         # Storefront API endpoints
│   │   └── middlewares/
│   │       ├── auth.ts
│   │       ├── cors.ts
│   │       └── rate-limit.ts
│   │
│   ├── services/              # Custom business logic
│   │   ├── product-service.ts
│   │   ├── cart-service.ts
│   │   ├── order-service.ts
│   │   ├── customer-service.ts
│   │   ├── inventory-service.ts
│   │   └── recommendation-service.ts
│   │
│   ├── subscribers/           # Event handlers
│   │   ├── order-placed.ts
│   │   ├── product-updated.ts
│   │   └── customer-created.ts
│   │
│   ├── workflows/             # Business processes
│   │   ├── checkout-workflow.ts
│   │   ├── return-workflow.ts
│   │   └── inventory-sync.ts
│   │
│   └── models/                # Custom data models
│       ├── product-variant.ts
│       └── customer-group.ts
│
├── plugins/                   # Medusa plugins
│   ├── medusa-payment-stripe/
│   ├── medusa-fulfillment-shippo/
│   └── medusa-plugin-meilisearch/
│
└── medusa-config.js           # Configuration
```

### Medusa Core Services

```typescript
// Product Service
class ProductService {
  async listProducts(filters: ProductFilters): Promise<Product[]>
  async getProduct(id: string): Promise<Product>
  async updateStock(variantId: string, quantity: number): Promise<void>
  async getRelatedProducts(productId: string): Promise<Product[]>
}

// Cart Service  
class CartService {
  async create(): Promise<Cart>
  async addItem(cartId: string, item: LineItem): Promise<Cart>
  async updateItem(cartId: string, itemId: string, quantity: number): Promise<Cart>
  async removeItem(cartId: string, itemId: string): Promise<Cart>
  async applyDiscount(cartId: string, code: string): Promise<Cart>
}

// Order Service
class OrderService {
  async create(cartId: string): Promise<Order>
  async getOrder(id: string): Promise<Order>
  async updateShippingStatus(id: string, status: string): Promise<Order>
  async processRefund(id: string, amount: number): Promise<Refund>
}

// Customer Service
class CustomerService {
  async create(data: CustomerData): Promise<Customer>
  async authenticate(email: string, password: string): Promise<Customer>
  async getOrders(customerId: string): Promise<Order[]>
  async updateProfile(customerId: string, data: UpdateData): Promise<Customer>
}
```

### Event-Driven Architecture

```typescript
// Medusa Event Bus
medusa.on('order.placed', async (order: Order) => {
  // Send confirmation email
  await emailService.sendOrderConfirmation(order)
  
  // Update inventory
  await inventoryService.decrementStock(order.items)
  
  // Trigger fulfillment
  await fulfillmentService.createShipment(order)
  
  // Analytics
  await analyticsService.trackPurchase(order)
})

medusa.on('product.updated', async (product: Product) => {
  // Update search index
  await searchService.indexProduct(product)
  
  // Clear cache
  await cacheService.invalidate(`product:${product.id}`)
  
  // Notify subscribers (back in stock)
  if (product.inventory_quantity > 0) {
    await notificationService.notifySubscribers(product)
  }
})

medusa.on('cart.abandoned', async (cart: Cart) => {
  // Schedule abandoned cart email
  await emailService.scheduleAbandonedCartEmail(cart, { delay: '1h' })
})
```

---

## 📦 State Management

### Pinia Store Architecture

```typescript
// stores/cart.ts
export const useCartStore = defineStore('cart', () => {
  // State
  const cart = ref<Cart | null>(null)
  const loading = ref(false)
  const error = ref<string | null>(null)
  
  // Getters
  const itemCount = computed(() => 
    cart.value?.items.reduce((sum, item) => sum + item.quantity, 0) || 0
  )
  
  const subtotal = computed(() =>
    cart.value?.subtotal || 0
  )
  
  const total = computed(() =>
    cart.value?.total || 0
  )
  
  const hasItems = computed(() => itemCount.value > 0)
  
  // Actions
  const initCart = async () => {
    const cartId = localStorage.getItem('cart_id')
    if (cartId) {
      cart.value = await $fetch(`/api/cart/${cartId}`)
    } else {
      cart.value = await $fetch('/api/cart', { method: 'POST' })
      localStorage.setItem('cart_id', cart.value.id)
    }
  }
  
  const addItem = async (item: AddItemPayload) => {
    loading.value = true
    try {
      cart.value = await $fetch(`/api/cart/${cart.value.id}/items`, {
        method: 'POST',
        body: item
      })
    } catch (e) {
      error.value = e.message
      throw e
    } finally {
      loading.value = false
    }
  }
  
  const updateItem = async (itemId: string, quantity: number) => {
    cart.value = await $fetch(
      `/api/cart/${cart.value.id}/items/${itemId}`,
      { method: 'PATCH', body: { quantity } }
    )
  }
  
  const removeItem = async (itemId: string) => {
    cart.value = await $fetch(
      `/api/cart/${cart.value.id}/items/${itemId}`,
      { method: 'DELETE' }
    )
  }
  
  const applyDiscount = async (code: string) => {
    cart.value = await $fetch(`/api/cart/${cart.value.id}/discounts`, {
      method: 'POST',
      body: { code }
    })
  }
  
  const clear = () => {
    cart.value = null
    localStorage.removeItem('cart_id')
  }
  
  return {
    cart,
    loading,
    error,
    itemCount,
    subtotal,
    total,
    hasItems,
    initCart,
    addItem,
    updateItem,
    removeItem,
    applyDiscount,
    clear
  }
})
```

```typescript
// stores/auth.ts
export const useAuthStore = defineStore('auth', () => {
  const customer = ref<Customer | null>(null)
  const token = ref<string | null>(null)
  
  const isAuthenticated = computed(() => !!customer.value)
  
  const login = async (email: string, password: string) => {
    const response = await $fetch('/api/auth/login', {
      method: 'POST',
      body: { email, password }
    })
    customer.value = response.customer
    token.value = response.token
    localStorage.setItem('auth_token', response.token)
  }
  
  const logout = async () => {
    await $fetch('/api/auth/logout', { method: 'POST' })
    customer.value = null
    token.value = null
    localStorage.removeItem('auth_token')
  }
  
  const register = async (data: RegisterData) => {
    const response = await $fetch('/api/auth/register', {
      method: 'POST',
      body: data
    })
    customer.value = response.customer
    token.value = response.token
  }
  
  return {
    customer,
    token,
    isAuthenticated,
    login,
    logout,
    register
  }
})
```

```typescript
// stores/products.ts
export const useProductStore = defineStore('products', () => {
  const products = ref<Product[]>([])
  const filters = ref<ProductFilters>({})
  const sort = ref<SortOption>('newest')
  const pagination = ref({ page: 1, limit: 24, total: 0 })
  const loading = ref(false)
  
  const fetchProducts = async () => {
    loading.value = true
    const { data, meta } = await $fetch('/api/products', {
      query: {
        ...filters.value,
        sort: sort.value,
        page: pagination.value.page,
        limit: pagination.value.limit
      }
    })
    products.value = data
    pagination.value.total = meta.total
    loading.value = false
  }
  
  const setFilters = (newFilters: ProductFilters) => {
    filters.value = newFilters
    pagination.value.page = 1 // Reset to first page
  }
  
  const setSort = (newSort: SortOption) => {
    sort.value = newSort
    pagination.value.page = 1
  }
  
  return {
    products,
    filters,
    sort,
    pagination,
    loading,
    fetchProducts,
    setFilters,
    setSort
  }
})
```

---

## 🔄 Data Flow

### Complete Data Flow Diagram

```
User Action (Click "Add to Cart")
    │
    ▼
Component Event Handler
    │
    ▼
Store Action (cartStore.addItem())
    │
    ├─→ Optimistic Update (UI immediately reflects change)
    │
    ▼
API Request
    │
    ├─→ Nuxt API Route (/api/cart/[id]/items)
    │       │
    │       ▼
    │   Medusa.js Cart Service
    │       │
    │       ├─→ Validate product availability
    │       ├─→ Check inventory
    │       ├─→ Calculate prices
    │       ├─→ Update cart in PostgreSQL
    │       └─→ Update Redis cache
    │
    ▼
API Response (Updated cart)
    │
    ▼
Store Mutation (cart.value = newCart)
    │
    ▼
Vue Reactivity System
    │
    ├─→ Update cart badge count
    ├─→ Update cart sidebar
    ├─→ Show success notification
    └─→ Track analytics event
    │
    ▼
UI Re-render (Automatic via Vue 3 reactivity)
```

### Search Flow (MeiliSearch)

```
User Types in Search Bar
    │
    ▼
Debounced Input Handler (300ms)
    │
    ▼
Search Composable (useSearch())
    │
    ▼
MeiliSearch Query
    │
    ├─→ Typo tolerance
    ├─→ Faceted search
    ├─→ Highlighting
    └─→ Ranking
    │
    ▼
Search Results (< 50ms)
    │
    ├─→ Products
    ├─→ Categories
    ├─→ Suggestions
    │
    ▼
Display Results Dropdown
    │
    ├─→ Group by type
    ├─→ Highlight matches
    └─→ Show "View all results" link
```

---

## 🔌 API Architecture

### API Layers

```
┌────────────────────────────────────────┐
│        Nuxt Server Routes              │
│        (/server/api/*)                 │
│  ┌──────────────────────────────────┐  │
│  │  Request Validation              │  │
│  │  Authentication                  │  │
│  │  Rate Limiting                   │  │
│  └────────────┬─────────────────────┘  │
└───────────────┼────────────────────────┘
                │
    ┌───────────┴──────────────┐
    │                          │
┌───▼────────────────┐  ┌──────▼─────────────┐
│  Medusa.js API     │  │  Strapi API        │
│  (E-commerce)      │  │  (Content)         │
│                    │  │                    │
│  /store/*          │  │  /api/*            │
│  /admin/*          │  │  - Blog posts      │
│  - Products        │  │  - Pages           │
│  - Cart            │  │  - Media           │
│  - Orders          │  │  - i18n content    │
│  - Customers       │  │                    │
└────────────────────┘  └────────────────────┘
```

### API Route Examples

```typescript
// server/api/products/index.get.ts
export default defineEventHandler(async (event) => {
  const query = getQuery(event)
  
  // Parse filters
  const filters = {
    category_id: query.category,
    price_min: query.price_min,
    price_max: query.price_max,
    tags: query.tags?.split(','),
    limit: parseInt(query.limit) || 24,
    offset: parseInt(query.offset) || 0
  }
  
  // Fetch from Medusa
  const products = await $fetch('http://medusa:9000/store/products', {
    query: filters
  })
  
  return products
})

// server/api/cart/[id]/items.post.ts
export default defineEventHandler(async (event) => {
  const cartId = getRouterParam(event, 