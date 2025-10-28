# Project Rules & Guidelines

**Last Updated:** January 27, 2025  
**Project:** Modern E-Commerce Platform  
**Stack:** Nuxt.js 3 + Medusa.js + Strapi  

---

## 🔴 ALWAYS RULES - Critical Context

### Documentation First - MANDATORY
```markdown
# ⚠️ ALWAYS read memory-bank/ecommerce_architecture.md before writing any code
#    Include entire database schema when implementing features
#
# ⚠️ ALWAYS read memory-bank/ecommerce_final_vision.md before implementing UI/UX
#    This is your game design document - must follow all UX specifications
#
# ⚠️ ALWAYS read memory-bank/ecommerce_sitemap.md before creating new routes
#
# ⚠️ ALWAYS read memory-bank/ecommerce_tech_stack.json before adding dependencies
```

### Architecture Enforcement - MANDATORY
```markdown
# ⚠️ ALWAYS maintain modular architecture - separate files for separate concerns
#    NO monolithic files (max 300 lines per component, 150 lines per utility)
#
# ⚠️ ALWAYS follow monorepo structure: frontend/, backend/, cms/, infra/, memory-bank/
#
# ⚠️ ALWAYS update memory-bank/ecommerce_architecture.md after adding major features
#    or completing milestones - keep documentation in sync with code
```

### Code Quality
```markdown
# ALWAYS use TypeScript with strict mode
# ALWAYS add tests (unit + E2E) for new features
# ALWAYS follow existing code patterns and conventions
# ALWAYS handle errors gracefully with user-friendly messages
```

### Performance
```markdown
# ALWAYS optimize for Lighthouse score >90
# ALWAYS implement lazy loading for images and components
# ALWAYS use Next.js ISR/SSG where appropriate
# ALWAYS ensure 60fps animations with GSAP/Framer Motion
```

---

## 📁 Project Structure

```
ecommerce/
├── memory-bank/                      # ⚠️ ALWAYS reference before coding
│   ├── ecommerce_architecture.md     # System architecture & database schema
│   ├── ecommerce_final_vision.md    # UX/UI specifications (GAME DESIGN DOC)
│   ├── ecommerce_sitemap.md         # Routes & pages structure
│   └── ecommerce_tech_stack.json    # Dependencies & versions
├── frontend/                         # Nuxt.js 3 application
│   ├── pages/                        # Pages (file-based routing)
│   ├── components/                   # Vue components (modular!)
│   ├── composables/                  # Vue composables (reusable logic)
│   ├── stores/                       # Pinia stores (state management)
│   ├── utils/                        # Utilities & helpers
│   └── public/                       # Static assets
├── backend/                          # Medusa.js backend
│   ├── src/
│   │   ├── models/                   # Data models
│   │   ├── services/                 # Business logic (modular!)
│   │   ├── routes/                   # API endpoints
│   │   └── middleware/               # Custom middleware
├── cms/                              # Strapi CMS
│   ├── src/
│   │   ├── api/                     # Content types
│   │   ├── components/              # Reusable components
│   │   └── config/                  # Configuration
└── infra/                            # Docker & deployment
    ├── docker-compose.yml            # Development environment
    └── kubernetes/                   # Production deployment
```

---

## 🎯 Development Principles

### Modularity - NO Monoliths

**✅ DO:**
```typescript
// Separate components
components/
├── Header.tsx
├── ProductCard.tsx
├── Cart.tsx
└── CheckoutForm.tsx

// Separate utilities
lib/
├── saleor.ts      // GraphQL client
├── strapi.ts      // CMS client
├── auth-store.ts  // Zustand store
└── formatMoney.ts // Money formatter
```

**❌ DON'T:**
```typescript
// ❌ Single massive component
components/AllFeaturesInOneFile.tsx (5000+ lines)

// ❌ Monolithic lib file
lib/all-utilities.ts (import * from everywhere)
```

### File Size Guidelines
- **Components**: Max 300 lines, split if larger
- **Utilities**: Max 150 lines per function
- **Stores**: One file per store (Zustand)
- **Pages**: Max 200 lines, extract to components

---

## 🏗️ Frontend Architecture

### Component Pattern (Vue.js)
```vue
<!-- Always use this structure -->
<template>
  <div class="component">
    <!-- Template with semantic HTML -->
  </div>
</template>

<script setup lang="ts">
// 1. Imports
import { ref, computed } from 'vue'
import type { ComponentProps } from './types'

// 2. Props definition with JSDoc
interface Props {
  /** Description of prop */
  prop: string
}
const props = defineProps<Props>()

// 3. State
const state = ref('')

// 4. Computed
const computedValue = computed(() => state.value)

// 5. Methods
function handleClick() {
  // Event handler
}

// 6. Lifecycle hooks
onMounted(() => {
  // Setup logic
})
</script>

<style scoped>
/* Component-specific styles */
</style>
```

### State Management (Pinia)
```typescript
// One store per feature domain
frontend/stores/cart.ts
frontend/stores/auth.ts
frontend/stores/wishlist.ts
frontend/stores/checkout.ts

// Always include:
// - Type definitions
// - State with proper typing
// - Actions with error handling
// - Getters for computed values
// - Persistence options (localStorage/IndexedDB)

// Example:
export const useCartStore = defineStore('cart', {
  state: () => ({
    items: [] as CartItem[]
  }),
  getters: {
    total: (state) => state.items.reduce(...)
  },
  actions: {
    async addItem(product) {
      // Action with error handling
    }
  }
})
```

### API Integration
```typescript
// Always use typed clients
import { medusaClient } from '@/composables/useMedusa'
import { strapiClient } from '@/composables/useStrapi'

// Always handle loading/error states with composables
const { data, pending, error } = useFetch('/api/products')

if (pending.value) return <Skeleton />
if (error.value) return <ErrorMessage />
if (!data.value) return

// Use data.value in template
```

---

## 🎨 Design System

### Styling Guidelines
```css
/* Use Tailwind utilities first */
<div className="flex items-center gap-4 bg-luxury text-white">

/* Custom CSS for complex animations only */
@keyframes shimmer {
  /* Complex animation logic */
}
```

### Animation Stack (Luxury Lab Aesthetic)
```typescript
// Animation priority:
1. GSAP (scroll-triggered, complex)
2. Framer Motion (components, transitions)
3. CSS keyframes (simple, performance-critical)
4. Anime.js (glitch effects, SVG)
5. Lenis (smooth scroll)
```

### Design Tokens
```typescript
// Always use design tokens from globals.css
// Colors: bg-luxury, text-gold, border-rouge
// Spacing: gap-4 (8px base grid)
// Typography: font-serif, font-sans, font-mono
```

---

## 🧪 Testing Standards

### File Structure
```typescript
// Unit tests alongside components
components/Header.tsx
components/Header.test.tsx

// E2E tests in cypress/e2e/
cypress/e2e/user-journey.cy.ts
```

### Test Coverage
```markdown
# ALWAYS write tests for:
- User interactions (clicks, form submissions)
- Edge cases (empty states, errors)
- Accessibility (ARIA labels, keyboard nav)
- Performance (animation timing, loading states)
```

### Test Data
```typescript
// Always mock external dependencies
jest.mock('@/lib/saleor')
jest.mock('@/lib/strapi')

// Use realistic test data
const mockProduct = {
  id: '1',
  name: 'Test Product',
  price: { amount: 5000, currency: 'EUR' }
}
```

---

## 🔧 Build & Commands

### Development Commands
```bash
# Frontend (Nuxt.js 3)
cd frontend
npm run dev        # Start dev server (http://localhost:3000)

# Backend (Medusa.js)
cd backend
npm run dev        # Start Medusa API (http://localhost:9000)

# CMS (Strapi)
cd cms
npm run develop    # Start Strapi Admin (http://localhost:1337)

# All services (Docker)
cd infra
docker-compose up  # Starts all services together
```

### Testing Commands
```bash
# Frontend (Nuxt.js)
cd frontend
npm run test       # Vitest unit tests
npm run test:e2e   # Playwright E2E tests
npm run lint       # ESLint check
npm run typecheck  # TypeScript validation

# Backend (Medusa.js)
cd backend
npm run test       # Jest unit tests
npm run test:integration  # Integration tests

# Full test suite
npm run test:all   # Runs all tests across projects
```

### Build Commands
```bash
# Frontend production build
cd frontend
npm run build      # Nuxt.js SSG/SSR build
npm run preview    # Preview production build locally

# Backend production build
cd backend
npm run build        # Transpile TypeScript

# Docker production
cd infra
docker-compose -f docker-compose.prod.yml up --build
```

---

## 📚 Stack References

### Core Technologies
| Layer | Technology | Version | Purpose |
|-------|-----------|---------|---------|
| Frontend | Nuxt.js | 3.x | Vue.js SSR/SSG framework |
| UI Library | Vue.js | 3.x | Progressive JavaScript framework |
| Backend | Medusa.js | 2.x | E-commerce engine (Opensource) |
| CMS | Strapi | 4.x | Headless content management |
| Database | PostgreSQL | 15+ | Primary data storage |
| Cache | Redis | 7+ | Session/cache layer |
| Search | MeiliSearch | 1.x | Full-text search engine |
| State | Pinia | 2.x | Vue state management |

### Animation Stack (Luxury Lab Aesthetic)
| Library | Bundle | Use Case |
|---------|--------|-----------|
| GSAP | ~15KB | ScrollTrigger, parallax effects |
| Anime.js | ~17KB | Glitch effects, SVG animations |
| Framer Motion | N/A | Not used (Vue/Nuxt project) |
| Lenis | ~14KB | Smooth scroll |
| **Total** | **~46KB** | **Optimized animation stack** |

### Design System
- **Colors**: Luxury Lab aesthetic (white dominant, gold accents, rouge CTAs)
- **Typography**: Montserrat (sans), IBM Plex Mono (technical)
- **Spacing**: 8px base grid system
- **Components**: Tailwind + shadcn/ui patterns

---

## 🚀 Deployment Strategy

### Environments
```yaml
Development:
  Frontend (Nuxt.js): http://localhost:3000
  Backend (Medusa.js): http://localhost:9000
  CMS (Strapi): http://localhost:1337
  Database (PostgreSQL): localhost:5432
  Cache (Redis): localhost:6379
  Search (MeiliSearch): localhost:7700
  
Staging:
  Domain: staging.example.com
  Auto-deploy: main branch
  Env: Docker Compose
  
Production:
  Domain: example.com
  Manual deploy: tags only
  Env: Kubernetes or Docker Compose
```

### CI/CD Pipeline
```yaml
# Always run before deploy:
- Lint (ESLint + Prettier)
- Type check (TypeScript)
- Unit tests (Vitest for Nuxt, Jest for Medusa)
- E2E tests (Playwright)
- Build check (Nuxt.js SSG/SSR)
- Lighthouse audit (>90)
```

---

## 💡 Best Practices

### Component Design - MODULARITY FIRST
```vue
<!-- ✅ GOOD: Single responsibility -->
<template>
  <ProductCard :product="product" />
</template>
<script setup lang="ts">
// ProductCard.vue - Only display logic
interface ProductCardProps {
  product: Product
}
const props = defineProps<ProductCardProps>()
</script>

<!-- ❌ BAD: Does everything -->
<template>
  <!-- AllFeatures.vue - 200+ lines, multiple responsibilities -->
</template>
<script setup lang="ts">
// ❌ Contains: display + cart + wishlist + filters + navigation
// Split into separate components!
</script>
```

### Error Handling
```typescript
// Always wrap with try-catch
try {
  const data = await fetch()
} catch (error) {
  console.error('Operation failed:', error)
  // Show user-friendly error
  return <ErrorMessage message="Failed to load data" />
}
```

### Accessibility
```typescript
// Always include ARIA labels
<button aria-label="Add to cart" data-testid="add-to-cart">
  
// Support keyboard navigation
<button 
  onKeyDown={(e) => e.key === 'Enter' && handleClick()}
  aria-keyboard-shortcuts="Enter"
>
```

### Performance (Nuxt.js Optimizations)
```vue
<!-- Lazy load heavy components -->
<template>
  <LazyProductGallery v-if="showGallery" />
</template>

<!-- Use async components -->
<script setup lang="ts">
const HeavyComponent = defineAsyncComponent(() => 
  import('./HeavyComponent.vue')
)

// Use <ClientOnly> for client-only components
<ClientOnly>
  <InteractiveMap />
</ClientOnly>

<!-- Use useLazyAsyncData for API calls -->
const { data } = await useLazyAsyncData('products', () => 
  $fetch('/api/products')
)
</script>
```

---

## 📖 Documentation

### Code Comments
```typescript
/**
 * Adds product to cart with optimistic update
 * @param productId - UUID of product
 * @param variantId - UUID of variant
 * @param quantity - Quantity to add
 * @returns Updated cart or error
 */
export async function addToCart(
  productId: string,
  variantId: string, 
  quantity: number
) {
  // Implementation
}
```

### Commit Messages
```bash
feat: add product quick view modal
fix: resolve cart hydration mismatch
refactor: split Header into modular components
docs: update API integration guide
test: add E2E tests for checkout flow
```

---

## 🎯 Module Splitting Examples

### Product Feature (E-commerce Profumi)
```typescript
// ✅ Split across multiple focused files - MODULAR APPROACH

// Nuxt.js Structure
frontend/
├── composables/
│   ├── useProducts.ts          // Data fetching (Medusa.js)
│   ├── useProductFilters.ts    // Filtering logic
│   └── useProductSearch.ts     // Search functionality
├── components/
│   ├── ProductCard.vue          // Product card display (max 200 lines)
│   ├── ProductDetails.vue       // Product detail page (max 300 lines)
│   ├── ProductGallery.vue       // Image gallery (separate!)
│   └── ProductAccordion.vue     // Reviews/ingredients accordion
├── stores/
│   └── products.ts              // Pinia store for product state
└── utils/
    └── formatPrice.ts           // Money formatting utilities

// Backend Structure (Medusa.js)
backend/src/
├── services/
│   ├── product-service.ts       // Business logic (modular!)
│   ├── variant-service.ts        // Variant handling
│   └── search-service.ts         // Search integration
└── routes/
    ├── products/
    │   ├── list.ts               // Product listing
    │   └── detail.ts             // Product details
    └── search.ts                 // Search endpoint
```

### Cart Feature - MODULAR ARCHITECTURE
```typescript
// ✅ Separate concerns - NO MONOLITH

// Frontend (Nuxt.js + Pinia)
frontend/stores/
├── cart.ts                       // Cart state (items, totals)
├── checkout.ts                   // Checkout flow state
└── wishlist.ts                  // Wishlist state

frontend/components/
├── CartDrawer.vue                // Sidebar cart (max 250 lines)
├── CartItem.vue                  // Single cart item (max 150 lines)
├── CartSummary.vue               // Totals calculation (max 150 lines)
├── AddToCartButton.vue           // CTA button (max 100 lines)
└── CheckoutProgress.vue          // Multi-step indicator

// Backend (Medusa.js Services)
backend/src/services/
├── cart-service.ts               // Cart operations
├── checkout-service.ts           // Checkout flow
└── payment-service.ts            // Payment processing

// ❌ NEVER create CartWithEverything.vue (500+ lines monolith)
```

---

## ⚠️ Common Anti-Patterns to Avoid

### ❌ Monolithic Files
```typescript
// BAD: One massive component
AllFeaturesComponent.tsx (1000+ lines)

// GOOD: Split by feature
features/
├── products/
│   ├── ProductCard.tsx
│   ├── ProductGrid.tsx
│   └── ProductFilters.tsx
└── cart/
    ├── Cart.tsx
    ├── CartItem.tsx
    └── CartSummary.tsx
```

### ❌ Tight Coupling
```typescript
// BAD: Direct import of everything
import { saleorClient, cartStore, ProductCard } from '@/everything'

// GOOD: Explicit, modular imports
import { ProductCard } from '@/components/product/ProductCard'
import { useCart } from '@/lib/cart-store'
```

### ❌ Duplicate Logic
```typescript
// BAD: Same logic in multiple files
// formatPrice() defined 5 times

// GOOD: Single source of truth
// lib/formatMoney.ts - used everywhere
```

---

## 🔍 Quality Checklist

Before committing code:

- [ ] ✅ Read memory-bank documentation
- [ ] ✅ TypeScript: No errors
- [ ] ✅ ESLint: No warnings
- [ ] ✅ Tests: All passing
- [ ] ✅ Component: <300 lines
- [ ] ✅ Performance: Lighthouse >90
- [ ] ✅ Accessibility: WCAG 2.1 AA
- [ ] ✅ Mobile: Responsive design
- [ ] ✅ Loading: Skeleton states
- [ ] ✅ Error: Graceful handling
- [ ] ✅ Documentation: Code comments

---

## 🎯 E-commerce Profumi - Specific Guidelines

### Product Types
- **Primary**: Parfum (20-30% concentration, longest lasting)
- **Secondary**: Eau de Parfum (EDP) 15-20%, Eau de Toilette (EDT) 5-15%, Eau de Cologne (EDC) 2-5%
- **Attributes**: Volume (ml), Concentration, Notes (Top/Heart/Base), Sillage, Longevity, Gender (Uomo/Donna/Unisex)

### Data Model (Medusa.js)
```typescript
// Products have variants (different volumes)
Product {
  name: "Midnight Noir Parfum"
  variants: [
    { id: "30ml", price: 89.00, sku: "MID-NOIR-30" },
    { id: "50ml", price: 129.00, sku: "MID-NOIR-50" },
    { id: "100ml", price: 189.00, sku: "MID-NOIR-100" }
  ]
  metadata: {
    concentration: "Parfum",
    olfactoryFamily: "Woody",
    notes_top: "Bergamot, Pink Pepper",
    notes_heart: "Rose, Jasmine",
    notes_base: "Amber, Sandalwood",
    longevity: "8-12 hours",
    sillage: "Strong"
  }
}
```

### Content Integration (Strapi CMS)
```typescript
// Blog Posts & Guides stored in Strapi
Content Types:
├── blog-post (title, slug, content, featuredImage, publishDate)
├── guide-olifattiva (olfactory wheel, notes explanation)
└── ingredients (natural ingredients, sourcing stories)

// Product content enrichment from Strapi
- Lifestyle imagery
- Olfactory descriptors
- Ingredient stories
- Usage recommendations
```

---

## 🏁 ALWAYS Rules Summary

### Before Writing ANY Code
1. ⚠️ **READ** `memory-bank/ecommerce_architecture.md` (entire database schema)
2. ⚠️ **READ** `memory-bank/ecommerce_final_vision.md` (UX specifications)
3. ⚠️ **READ** `memory-bank/ecommerce_sitemap.md` (routes structure)
4. ⚠️ **CHECK** `memory-bank/ecommerce_tech_stack.json` (dependencies)

### While Coding
1. ⚠️ **Maintain modularity** - max 300 lines per component, 150 per utility
2. ⚠️ **Separate concerns** - one file, one responsibility
3. ⚠️ **Use TypeScript strict mode** - no `any` types
4. ⚠️ **Handle errors gracefully** - try-catch, user-friendly messages

### After Major Changes
1. ⚠️ **UPDATE** `memory-bank/ecommerce_architecture.md` when adding features
2. ⚠️ **UPDATE** related documentation files
3. ⚠️ **TEST** all functionality (unit + E2E)
4. ⚠️ **VERIFY** Lighthouse score >90

---

## 📚 Quick Reference

### Internal Documentation
- `memory-bank/ecommerce_architecture.md` - **READ FIRST** - System architecture & database schema
- `memory-bank/ecommerce_final_vision.md` - **READ BEFORE UI/UX** - Complete design specifications  
- `memory-bank/ecommerce_sitemap.md` - Routes & navigation structure
- `memory-bank/ecommerce_tech_stack.json` - Technology stack & versions

### External Documentation
- [Nuxt.js 3 Docs](https://nuxt.com/docs)
- [Vue.js 3 Guide](https://vuejs.org/guide/)
- [Medusa.js Docs](https://docs.medusajs.com/)
- [Strapi CMS Docs](https://docs.strapi.io/)
- [Pinia State Management](https://pinia.vuejs.org/)

---

**Remember**: The goal is maintainable, performant, modular code.  
**If in doubt**: Read the memory-bank docs first.  
**Always**: Keep components small, focused, and testable.  
**Never**: Create monolithic files or skip reading documentation.


