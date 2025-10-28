# Modern E-Commerce - Sitemap

**Project Type:** Full-Stack E-Commerce Platform  
**Tech Stack:** Nuxt.js 3 + Medusa.js + Strapi  
**Last Updated:** January 27, 2025  
**Approach:** Immersive shopping experience with performance optimization

---

## 📋 Table of Contents

- [Main Navigation](#main-navigation)
- [Primary Pages](#primary-pages)
- [Shop Structure](#shop-structure)
- [User Account](#user-account)
- [Checkout Flow](#checkout-flow)
- [Content Pages](#content-pages)
- [Legal & Info](#legal--info)
- [Site Structure Diagram](#site-structure-diagram)
- [Route Patterns](#route-patterns)

---

## 🗺️ Main Navigation

### Desktop Navigation
```
Logo | Shop ▼ | Collections | New Arrivals | Sale | Blog | About
                                                    [Search] [Account] [Cart]
```

### Mobile Navigation
```
☰ → Full Menu + [Search] [Account] [Cart]
```

### Footer Navigation
```
Shop | About | Blog | Contact | Help | Account
[Newsletter Signup]
Social: Instagram | Twitter | Facebook | YouTube
```

---

## 📄 Primary Pages

### 🏠 **Homepage** (`/`)
**Type:** SSR + Dynamic content  
**Purpose:** Brand showcase, featured products, conversions

**Sections:**
- Hero section with seasonal campaign
- Featured collections (3-4 curated collections)
- New arrivals grid (8-12 products)
- Brand story (brief)
- Social proof (testimonials/reviews)
- Newsletter signup
- Instagram feed integration
- SEO landing for brand keywords

**Animations:**
- Hero parallax scroll
- Product card hover effects
- Smooth section reveals
- Loading skeleton states

---

## 🛍️ Shop Structure

### **Shop Overview** (`/shop`)
**Type:** SSR with client-side filtering  
**Purpose:** Main product discovery page

**Features:**
- All products grid (paginated)
- Sidebar filters:
  - Categories (multi-select)
  - Price range (slider)
  - Brands
  - Colors
  - Sizes
  - Ratings
  - Availability
- Sort options:
  - Newest
  - Price: Low to High
  - Price: High to Low
  - Best Selling
  - Top Rated
- View modes: Grid (2/3/4 columns) | List
- Active filters display with clear all
- Results count
- Load more / Infinite scroll

**URL Structure:**
```
/shop
/shop?category=clothing&sort=price-asc&price_min=20&price_max=100
```

---

### **Categories** (Dynamic routing)

#### Main Categories
- `/shop/parfum` - All Parfum (highest concentration)
- `/shop/edt` - Eau de Toilette
- `/shop/edc` - Eau de Cologne
- `/shop/sale` - All sale items

#### Sub-Categories
- `/shop/parfum/men` - Men's Parfum
- `/shop/parfum/women` - Women's Parfum
- `/shop/parfum/unisex` - Unisex Parfum
- `/shop/edt/woody` - Woody notes EDT
- `/shop/edt/fresh` - Fresh notes EDT
- `/shop/edc/summer` - Summer EDC
- `/shop/edc/winter` - Winter EDC

**Features per Category:**
- Category banner image
- Category description (SEO)
- Breadcrumbs
- Same filtering as /shop
- Related categories sidebar

---

### **Collections** (Curated)

**Overview Page:** `/collections`
- Grid of all collections
- Each with cover image and product count

**Individual Collections:**
- `/collections/summer-2025` - Seasonal collection
- `/collections/best-sellers` - Top products
- `/collections/new-arrivals` - Latest drops
- `/collections/sustainable` - Eco-friendly products
- `/collections/gift-guide` - Gift ideas

**Collection Features:**
- Hero image/video
- Collection story
- Filtered product grid
- Share functionality
- SEO optimized

---

### **Product Detail Page** (`/products/:slug`)
**Type:** ISR (Incremental Static Regeneration)  
**URL Example:** `/products/organic-cotton-tshirt-blue`

**Layout:**
```
[Product Images Gallery]  |  [Product Info]
- Main image (zoom)         |  - Title
- Thumbnails (4-6)          |  - Price (original + sale)
- 360° view (optional)      |  - Rating (stars + count)
- Video (if available)      |  - Short description
                            |  - Variant selector:
                            |    • Color swatches
                            |    • Size selector
                            |  - Quantity picker
                            |  - [Add to Cart] (CTA)
                            |  - [Add to Wishlist] ♡
                            |  - Delivery info
                            |  - Return policy link
-------------------------------------------
[Product Tabs]
- Description (full)
- Specifications
- Size Guide
- Reviews (with filter/sort)
- Shipping & Returns
-------------------------------------------
[Related Products]
- "You may also like" (4-6 products)
- "Frequently bought together"
-------------------------------------------
[Recently Viewed]
- User's browsing history (4-6 products)
```

**Features:**
- Real-time stock status
- Size availability indicator
- Estimated delivery date
- Share buttons (social)
- Schema.org Product markup
- Image zoom on hover
- Quick add to cart animation
- Variant-specific URL updates
- Breadcrumb navigation

**SEO:**
- Dynamic meta tags
- Product schema
- Canonical URLs
- Alternate hreflang (multi-language)

---

### **Search** (`/search`)
**Type:** Client-side with MeiliSearch  
**URL:** `/search?q=blue+shirt`

**Features:**
- Instant search (as you type)
- Search suggestions
- Results by relevance
- Typo tolerance
- Faceted search
- Search history (user-specific)
- Popular searches
- No results → Suggestions
- Search analytics tracking

**Results Display:**
- Same filtering as /shop
- Highlighted search terms
- Category breakdown
- Product count

---

## 👤 User Account

### **Account Dashboard** (`/account`)
**Authentication Required**

**Sidebar Menu:**
- Dashboard (overview)
- Orders
- Addresses
- Wishlists
- Reviews
- Settings
- Logout

---

### **Orders** (`/account/orders`)
**List View:**
- Order history (paginated)
- Each order shows:
  - Order number
  - Date
  - Status badge
  - Total
  - Quick view link

**Order Detail** (`/account/orders/:id`)
- Order summary
- Items list with images
- Shipping address
- Billing address
- Payment method (masked)
- Order timeline
- Track shipment (if available)
- Download invoice
- Request return/refund

---

### **Addresses** (`/account/addresses`)
- Saved addresses list
- Default shipping address
- Default billing address
- Add new address
- Edit/delete addresses
- Address validation on save

---

### **Wishlists** (`/account/wishlists`)
- Multiple wishlists support
- Default "My Wishlist"
- Create custom lists (e.g., "Birthday gifts")
- Move items between lists
- Share wishlist (public URL)
- Quick add to cart from wishlist
- Remove items

---

### **Reviews** (`/account/reviews`)
- Products to review
- Reviewed products
- Edit/delete reviews
- Upload review photos

---

### **Settings** (`/account/settings`)
- Personal information
- Email preferences
- Password change
- Delete account
- Privacy settings
- Newsletter subscription

---

### **Authentication Pages**

#### **Login** (`/auth/login`)
- Email + Password
- OAuth options (Google, GitHub)
- "Remember me" checkbox
- Forgot password link
- Create account link

#### **Register** (`/auth/register`)
- Email + Password
- Name
- Terms acceptance
- OAuth options
- Login link

#### **Forgot Password** (`/auth/forgot-password`)
- Email input
- Send reset link
- Confirmation message

#### **Reset Password** (`/auth/reset-password/:token`)
- New password input
- Password strength meter
- Confirmation

---

## 🛒 Checkout Flow

### **Cart** (`/cart`)
**Type:** Client-side rendering (fast interactions)

**Layout:**
```
[Cart Items]                    [Order Summary]
- Product image (thumb)         - Subtotal
- Product name + variant        - Shipping (calculated)
- Price (unit + total)          - Tax (calculated)
- Quantity selector             - Discount (if applied)
- Remove button                 - Total
- Update cart                   -------------------
                                - [Proceed to Checkout]
                                
[Recommended Products]          [Promo Code]
- Cross-sells                   - Input field
                                - Apply button

[Recently Viewed]
- Re-engagement
```

**Features:**
- Real-time stock check
- Auto-save cart (logged in users)
- Cart persistence (localStorage for guests)
- Quantity limits
- Apply promo codes
- Estimated delivery
- Free shipping threshold indicator
- Empty cart state with suggestions

**Animations:**
- Item add/remove transitions
- Quantity change animations
- Success notifications

---

### **Checkout** (`/checkout`)
**Type:** Multi-step or single-page (configurable)  
**Authentication:** Required or guest checkout

**Flow:**

#### **Step 1: Shipping** (`/checkout/shipping`)
- Use saved address or add new
- Address form validation
- Address autocomplete
- Shipping method selection:
  - Standard (free > $50)
  - Express (2-day)
  - Next day
- Estimated delivery dates
- Continue to payment

#### **Step 2: Payment** (`/checkout/payment`)
- Payment method selection:
  - Credit/Debit card (Stripe)
  - PayPal
  - Buy now pay later (Afterpay/Klarna)
  - Crypto (optional, BTCPay)
- Billing address (same as shipping or new)
- Order review:
  - Items
  - Shipping address
  - Shipping method
  - Promo code applied
- Terms acceptance
- [Place Order] (secure CTA)

#### **Step 3: Confirmation** (`/checkout/success/:orderId`)
- Order confirmation message
- Order number
- Order summary
- Estimated delivery
- Email confirmation sent
- Create account prompt (guest checkout)
- Continue shopping CTA
- Track order link

**Features:**
- Progress indicator
- Edit previous steps
- Saved payment methods (logged users)
- Address validation
- Real-time total updates
- Security badges
- Express checkout (Apple Pay, Google Pay)
- One-click checkout (returning customers)

**SEO:**
- noindex, nofollow for checkout pages

---

## 📝 Content Pages

### **Blog** (`/blog`)
**Type:** SSG (Static Site Generation)  
**CMS:** Strapi

**Blog Listing:**
- Featured post (hero)
- Post grid (3 columns)
- Categories filter
- Pagination
- Search within blog
- Sort by: Newest, Popular

**Categories:**
- `/blog/style-guides` - Fashion tips
- `/blog/sustainability` - Eco-friendly content
- `/blog/brand-stories` - Behind the scenes
- `/blog/community` - Customer features

**Individual Post:** (`/blog/:slug`)
- Hero image
- Title, date, author
- Reading time
- Social share buttons
- Article content (rich text)
- Related posts
- Comments (optional)
- Newsletter CTA
- Breadcrumbs

**SEO:**
- Article schema
- Author schema
- Breadcrumbs
- Meta descriptions
- Social preview images

---

### **About** (`/about`)
**Type:** SSG

**Sections:**
- Brand story (hero)
- Mission & values
- Team (optional)
- Timeline/milestones
- Sustainability commitment
- Press mentions
- Awards & certifications
- Social proof

---

### **Contact** (`/contact`)
**Type:** SSR

**Features:**
- Contact form:
  - Name
  - Email
  - Subject
  - Message
  - Submit
- Contact information:
  - Email
  - Phone
  - Address
  - Business hours
- FAQ links
- Live chat widget (optional)
- Social links

---

### **Help Center** (`/help`)
**Type:** SSG  
**CMS:** Strapi

**Sections:**
- FAQs (accordion)
- Popular topics:
  - Shipping & Delivery
  - Returns & Refunds
  - Payment Methods
  - Product Care
  - Size Guides
- Search FAQs
- Contact support CTA

**Individual FAQ:** (`/help/:slug`)
- Article content
- Related FAQs
- Was this helpful? (feedback)

---

### **Size Guide** (`/size-guide`)
**Type:** SSG

**Features:**
- Interactive size chart
- Measurement guide (with diagrams)
- Category-specific guides
- How to measure instructions
- Fit finder tool (optional)

---

### **Shipping & Delivery** (`/shipping`)
**Type:** SSG

**Content:**
- Shipping methods & costs
- Delivery times by region
- International shipping
- Order tracking
- Shipping restrictions

---

### **Returns & Refunds** (`/returns`)
**Type:** SSG

**Content:**
- Return policy (30 days)
- How to return
- Refund process
- Exchange process
- Return form link

---

### **Sustainability** (`/sustainability`)
**Type:** SSG

**Sections:**
- Commitment statement
- Materials sourcing
- Manufacturing process
- Carbon footprint
- Certifications
- Future goals
- Transparency reports

---

## ⚖️ Legal & Info

### **Privacy Policy** (`/legal/privacy`)
- Data collection
- Data usage
- Cookies
- User rights (GDPR)
- Contact information

### **Terms & Conditions** (`/legal/terms`)
- User agreement
- Purchasing terms
- Intellectual property
- Liability limitations
- Governing law

### **Cookie Policy** (`/legal/cookies`)
- Types of cookies
- Cookie consent
- Manage preferences
- Opt-out instructions

### **Accessibility Statement** (`/accessibility`)
- Commitment to accessibility
- Standards compliance (WCAG 2.1 AA)
- Contact for issues
- Continuous improvement

---

## 🗃️ Site Structure Diagram

```
/
├── / (Homepage)
│   ├── Hero section
│   ├── Featured collections
│   ├── New arrivals
│   └── Newsletter signup
│
├── /shop (All products)
│   ├── Filtering & sorting
│   ├── /shop/parfum
│   │   ├── /shop/parfum/men
│   │   ├── /shop/parfum/women
│   │   └── /shop/parfum/unisex
│   ├── /shop/edt
│   │   ├── /shop/edt/woody
│   │   ├── /shop/edt/fresh
│   │   └── /shop/edt/citrus
│   ├── /shop/edc
│   │   ├── /shop/edc/summer
│   │   └── /shop/edc/winter
│   └── /shop/sale
│
├── /collections
│   ├── /collections/summer-2025
│   ├── /collections/best-sellers
│   ├── /collections/new-arrivals
│   └── /collections/sustainable
│
├── /products/:slug (Product detail)
│   └── Dynamic product pages
│
├── /search (Search results)
│
├── /cart (Shopping cart)
│
├── /checkout
│   ├── /checkout/shipping
│   ├── /checkout/payment
│   └── /checkout/success/:orderId
│
├── /account (User dashboard)
│   ├── /account/orders
│   │   └── /account/orders/:id
│   ├── /account/addresses
│   ├── /account/wishlists
│   ├── /account/reviews
│   └── /account/settings
│
├── /auth
│   ├── /auth/login
│   ├── /auth/register
│   ├── /auth/forgot-password
│   └── /auth/reset-password/:token
│
├── /blog
│   ├── Blog listing
│   ├── /blog/:slug (Post detail)
│   └── /blog/:category
│
├── /about (Brand story)
├── /contact (Contact form)
├── /help (Help center)
│   └── /help/:slug (FAQ detail)
│
├── /size-guide
├── /shipping
├── /returns
├── /sustainability
│
└── /legal
    ├── /legal/privacy
    ├── /legal/terms
    ├── /legal/cookies
    └── /accessibility
```

---

## 🔗 Route Patterns

### Static Routes (SSG)
```typescript
// Pre-rendered at build time
[
  '/',
  '/shop',
  '/collections',
  '/about',
  '/contact',
  '/help',
  '/size-guide',
  '/shipping',
  '/returns',
  '/sustainability',
  '/legal/privacy',
  '/legal/terms',
  '/legal/cookies',
  '/accessibility'
]
```

### Dynamic Routes (ISR)
```typescript
// Incrementally generated
[
  '/products/:slug',      // Product pages
  '/blog/:slug',          // Blog posts
  '/help/:slug',          // Help articles
  '/collections/:slug',   // Collection pages
  '/shop/:category',      // Category pages
  '/shop/:category/:sub'  // Sub-category pages
]
```

### Client-Only Routes
```typescript
// No SSR, fast client interactions
[
  '/cart',
  '/account/*',
  '/checkout/*',
  '/auth/*'
]
```

### API Routes
```typescript
// Nuxt server routes
[
  '/api/products',         // Product listing
  '/api/products/:id',     // Product detail
  '/api/cart',             // Cart operations
  '/api/checkout',         // Checkout processing
  '/api/search',           // Search suggestions
  '/api/reviews',          // Review submission
  '/api/newsletter'        // Newsletter signup
]
```

---

## 🎯 User Journey Flows

### **First-Time Visitor**
```
Homepage → Browse Collections → Product Detail → Add to Cart
  → Create Account → Checkout → Order Confirmation
```

### **Returning Customer**
```
Homepage → Search → Product Detail → Quick Add to Cart
  → Express Checkout (saved info) → Order Confirmation
```

### **Browse & Research**
```
Homepage → Blog → Collection → Compare Products → Wishlist
  → Email reminder → Return → Purchase
```

### **Sale Shopper**
```
Newsletter → Sale Category → Filter by Price → Multi-add to Cart
  → Apply Promo → Checkout → Order Confirmation
```

---

## 📊 SEO Strategy per Page Type

### **Homepage**
- Primary: Brand keywords
- Secondary: Product category keywords
- Schema: Organization, LocalBusiness

### **Category Pages**
- Primary: Category + modifiers (e.g., "women's summer dresses")
- Secondary: Long-tail variations
- Schema: CollectionPage

### **Product Pages**
- Primary: Product name + brand
- Secondary: Product features, use cases
- Schema: Product, Offer, Review, AggregateRating

### **Blog**
- Primary: Topic keywords
- Secondary: Question-based keywords
- Schema: Article, BreadcrumbList

---

## 🚀 Performance Targets

### Page Load Times
- Homepage: < 2s (LCP)
- Category: < 2.5s (LCP)
- Product: < 2.5s (LCP)
- Cart: < 1s (interactive)
- Search: < 500ms (results)

### Optimization Strategies
- Critical CSS inlining
- Image lazy loading
- Code splitting
- Edge caching (CDN)
- Service Worker (PWA)

---

## 📱 Responsive Breakpoints

```css
/* Mobile First */
xs: 0-639px     /* Mobile */
sm: 640-767px   /* Large mobile */
md: 768-1023px  /* Tablet */
lg: 1024-1279px /* Desktop */
xl: 1280-1535px /* Large desktop */
2xl: 1536px+    /* Extra large */
```

### Mobile-Specific Features
- Sticky cart button
- Simplified navigation
- Swipeable product galleries
- Bottom sheet modals
- Touch-optimized filters

---

## 🔔 Special Features

### Progressive Web App (PWA)
- Offline product browsing
- Add to home screen
- Push notifications for:
  - Back in stock
  - Abandoned cart
  - Order updates
  - Flash sales

### Personalization
- Recently viewed products
- Recommended for you
- Saved searches
- Size preferences
- Favorite brands

### Social Features
- Instagram feed integration
- User-generated content
- Review photos
- Share wishlist
- Refer a friend

---

**Last Updated:** January 27, 2025  
**Status:** Active development  
**Framework:** Nuxt.js 3 + Medusa.js + Strapi
