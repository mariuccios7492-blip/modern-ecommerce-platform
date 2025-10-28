● Express Shipping (2-3 business days)  ← Selected
  └─ $15.00
  └─ Estimated delivery: Jan 30
  
○ Next Day Delivery (Order before 2pm)
  └─ $29.00
  └─ Guaranteed delivery: Jan 28

Click su metodo:
• Radio button seleziona
• Order Summary shipping cost aggiorna
• Total ricalcola con animation
• Estimated delivery aggiorna
```

**Continue Button:**
```
[CONTINUE TO PAYMENT →]

States:
1. Disabled (form incomplete):
   [CONTINUE TO PAYMENT →]
   └─ Gray, non-cliccabile
   
2. Enabled (form valid):
   [CONTINUE TO PAYMENT →]
   └─ Hover: glow effect
   
3. Loading (submitting):
   [PROCESSING... ⟳]
   └─ Spinner animation
```

### Step 2: Payment

```
┌──────────────────────────────────────────────────────────┐
│  [🔒] NEUROMARKET SECURE CHECKOUT                        │
├──────────────────────────────────────────────────────────┤
│                                                           │
│  CHECKOUT PROGRESS                                        │
│  ①────────▶ ②═══════▶ ③────────▶ ✓                     │
│  Shipping   Payment    Review    Complete                │
│             (Current)                                     │
│                                                           │
├────────────────────────────────┬──────────────────────────┤
│                                │                          │
│  STEP 2: PAYMENT               │  ORDER SUMMARY           │
│                                │                          │
│  PAYMENT METHOD                │  Shipping to:            │
│                                │  John Doe                │
│  ● Credit/Debit Card           │  123 Main St             │
│  ○ PayPal                      │  New York, NY 10001      │
│  ○ Apple Pay                   │  [Edit]                  │
│  ○ Google Pay                  │                          │
│  ○ Crypto (BTC/ETH)            │  ─────────────────────   │
│                                │                          │
│  CARD DETAILS                  │  Subtotal     $377.00   │
│  ┌─────────────────────────┐   │  Shipping      $15.00   │
│  │ 💳 Stripe Secure Form  │   │  Tax            $86.24   │
│  │                         │   │  ─────────────────────   │
│  │ Card Number             │   │  Total        $478.24   │
│  │ [1234 5678 9012 3456]  │   │                          │
│  │                         │   │  ─────────────────────   │
│  │ Expiry      CVV         │   │                          │
│  │ [MM/YY]  [123]         │   │  🔒 256-bit encryption  │
│  │                         │   │  Your data is secure    │
│  │ Cardholder Name         │   │                          │
│  │ [JOHN DOE__________]   │   │                          │
│  │                         │   │                          │
│  │ ☑ Save for next time   │   │                          │
│  └─────────────────────────┘   │                          │
│                                │                          │
│  BILLING ADDRESS               │                          │
│  ● Same as shipping            │                          │
│  ○ Use different address       │                          │
│                                │                          │
│  [< BACK]  [CONTINUE →]       │                          │
│                                │                          │
└────────────────────────────────┴──────────────────────────┘
```

**Payment Method Selection:**

```
PAYMENT METHOD

● Credit/Debit Card
  └─ [Visa][MC][Amex][Discover]

○ PayPal
  └─ Fast & secure with PayPal

○ Apple Pay
  └─ Pay with Face ID

○ Google Pay
  └─ Quick checkout

○ Cryptocurrency
  └─ BTC, ETH, USDT accepted
```

**Stripe Card Form (Embedded):**
```
┌──────────────────────────────────────┐
│  💳 SECURE CARD DETAILS              │
│                                      │
│  Card Number                         │
│  [4242 4242 4242 4242____]          │
│   └─ Visa ✓                         │
│                                      │
│  Expiry Date          CVV            │
│  [12 / 25___]      [123__]          │
│   └─ Valid ✓        └─ Valid ✓      │
│                                      │
│  Name on Card                        │
│  [JOHN DOE___________________]      │
│                                      │
│  ☑ Save card for future purchases   │
│                                      │
│  🔒 Secured by Stripe                │
│                                      │
└──────────────────────────────────────┘

Real-time validation:
• Card number: Luhn algorithm check
• Expiry: Non-expired, valid format
• CVV: 3-4 digits based on card type
• Card brand detected automatically
• Visual feedback (✓/✗) istantaneo
```

**PayPal Option (se selezionato):**
```
○ PayPal

Click:
┌──────────────────────────────────────┐
│  PAY WITH PAYPAL                     │
│                                      │
│  You will be redirected to PayPal   │
│  to complete your purchase           │
│                                      │
│  Total: $478.24                      │
│                                      │
│  [CONTINUE TO PAYPAL →]              │
│                                      │
└──────────────────────────────────────┘
```

**Apple Pay (se disponibile):**
```
○ Apple Pay

Se device compatibile:
┌──────────────────────────────────────┐
│   Pay with Apple Pay                │
│                                      │
│  [●●●● ●●●● ●●●● 3456]              │
│  Visa ending in 3456                 │
│                                      │
│  Total: $478.24                      │
│                                      │
│  [PAY WITH  APPLE PAY]              │
│                                      │
└──────────────────────────────────────┘

Click:
• Face ID / Touch ID prompt
• Autenticazione biometrica
• Payment processing
```

### Step 3: Review Order

```
┌──────────────────────────────────────────────────────────┐
│  [🔒] NEUROMARKET SECURE CHECKOUT                        │
├──────────────────────────────────────────────────────────┤
│                                                           │
│  CHECKOUT PROGRESS                                        │
│  ①────────▶ ②────────▶ ③═══════▶ ✓                     │
│  Shipping   Payment    Review    Complete                │
│                        (Current)                          │
│                                                           │
├──────────────────────────────────────────────────────────┤
│                                                           │
│  STEP 3: REVIEW YOUR ORDER                               │
│                                                           │
│  ┌────────────────────────────────────────────────────┐  │
│  │  SHIPPING ADDRESS                          [Edit]  │  │
│  │  John Doe                                          │  │
│  │  123 Main Street                                   │  │
│  │  New York, NY 10001                                │  │
│  │  United States                                     │  │
│  │  +1 (555) 123-4567                                 │  │
│  └────────────────────────────────────────────────────┘  │
│                                                           │
│  ┌────────────────────────────────────────────────────┐  │
│  │  SHIPPING METHOD                           [Edit]  │  │
│  │  Express Shipping (2-3 days) - $15.00             │  │
│  │  Estimated delivery: January 30, 2025             │  │
│  └────────────────────────────────────────────────────┘  │
│                                                           │
│  ┌────────────────────────────────────────────────────┐  │
│  │  PAYMENT METHOD                            [Edit]  │  │
│  │  💳 Visa ending in 3456                           │  │
│  │  Expires: 12/25                                    │  │
│  └────────────────────────────────────────────────────┘  │
│                                                           │
│  ┌────────────────────────────────────────────────────┐  │
│  │  ORDER ITEMS (3)                                   │  │
│  │                                                     │  │
│  │  [IMG] Midnight Noir Parfum - 100ml                │  │
│  │        Qty: 1                          $159.00    │  │
│  │                                                     │  │
│  │  [IMG] Fresh Notes EDT - 50ml                      │  │
│  │        Qty: 2                           $58.00    │  │
│  │                                                     │  │
│  │  [IMG] Citrus Splash EDC - 30ml                    │  │
│  │        Qty: 1                           $39.00    │  │
│  │                                                     │  │
│  │  ─────────────────────────────────────────────     │  │
│  │  Subtotal:                             $377.00    │  │
│  │  Shipping (Express):                    $15.00    │  │
│  │  Tax (22%):                             $86.24    │  │
│  │  ─────────────────────────────────────────────     │  │
│  │  TOTAL:                                $478.24    │  │
│  │                                                     │  │
│  └────────────────────────────────────────────────────┘  │
│                                                           │
│  ┌────────────────────────────────────────────────────┐  │
│  │  ☑ I agree to the Terms & Conditions and          │  │
│  │    Privacy Policy                                  │  │
│  │                                                     │  │
│  │  ☑ Subscribe to newsletter for exclusive offers   │  │
│  └────────────────────────────────────────────────────┘  │
│                                                           │
│  [< BACK]  [PLACE ORDER - $478.24 →]                    │
│                                                           │
└──────────────────────────────────────────────────────────┘
```

**Place Order Button - Animazione Completa:**

```
Step 1: Ready state
┌────────────────────────────────────┐
│  [🔒 PLACE ORDER - $478.24 →]     │
└────────────────────────────────────┘

Hover:
• Glow effect intenso
• Subtle scale (103%)
• Cursor: pointer

Step 2: Click (0ms)
┌────────────────────────────────────┐
│  [PROCESSING ORDER... ⟳]          │
└────────────────────────────────────┘
• Button disabled
• Spinner rotante
• Background pulse animation

Step 3: Processing (500-2000ms)
┌────────────────────────────────────┐
│  [●●●●●●●●░░░░] 67%               │
│  Confirming payment...             │
└────────────────────────────────────┘
• Progress bar avanza
• Status text aggiorna:
  - Verifying payment...
  - Creating order...
  - Confirming inventory...
  - Finalizing order...

Step 4: Success (2000ms)
┌────────────────────────────────────┐
│  [✓ ORDER PLACED!]                 │
└────────────────────────────────────┘
• Checkmark verde
• Celebrazione: Confetti animation
• Redirect dopo 1s
```

### Step 4: Order Confirmation

```
┌──────────────────────────────────────────────────────────┐
│  [☰] NEUROMARKET    [SEARCH]     [👤 LOGIN] [🛒 0]      │
├──────────────────────────────────────────────────────────┤
│                                                           │
│               🎉 ORDER CONFIRMED! 🎉                     │
│                                                           │
│  ┌────────────────────────────────────────────────────┐  │
│  │                                                     │  │
│  │          ✓ Thank you, John!                        │  │
│  │                                                     │  │
│  │  Your order #NK-2025-00123456 has been placed     │  │
│  │  successfully and is being processed.              │  │
│  │                                                     │  │
│  │  📧 Confirmation email sent to:                    │  │
│  │     john@example.com                               │  │
│  │                                                     │  │
│  │  📦 Estimated delivery:                            │  │
│  │     January 30, 2025                               │  │
│  │                                                     │  │
│  │  ─────────────────────────────────────────────     │  │
│  │                                                     │  │
│  │  ORDER SUMMARY                                     │  │
│  │                                                     │  │
│  │  Order Number:     #NK-2025-00123456               │  │
│  │  Order Date:       January 27, 2025                │  │
│  │  Total:            $478.24                         │  │
│  │  Payment Method:   Visa ****3456                   │  │
│  │                                                     │  │
│  │  [VIEW ORDER DETAILS]  [DOWNLOAD INVOICE]         │  │
│  │                                                     │  │
│  └────────────────────────────────────────────────────┘  │
│                                                           │
│  ┌────────────────────────────────────────────────────┐  │
│  │  WHAT'S NEXT?                                      │  │
│  │                                                     │  │
│  │  1. 📧 You'll receive order updates via email     │  │
│  │  2. 📦 Your order is being prepared                │  │
│  │  3. 🚚 Track shipping in your account              │  │
│  │  4. 📱 Download our app for easier tracking        │  │
│  │                                                     │  │
│  └────────────────────────────────────────────────────┘  │
│                                                           │
│  [CONTINUE SHOPPING]  [TRACK ORDER]  [GO TO ACCOUNT]    │
│                                                           │
│  ┌────────────────────────────────────────────────────┐  │
│  │  🎁 SPECIAL OFFER                                  │  │
│  │                                                     │  │
│  │  Get 15% off your next order!                      │  │
│  │  Use code: THANKYOU15                              │  │
│  │                                                     │  │
│  │  Valid for 30 days                                 │  │
│  │                                                     │  │
│  └────────────────────────────────────────────────────┘  │
│                                                           │
│  ┌────────────────────────────────────────────────────┐  │
│  │  CREATE AN ACCOUNT?                                │  │
│  │                                                     │  │
│  │  Save your info for faster checkout next time     │  │
│  │                                                     │  │
│  │  [CREATE ACCOUNT]  [MAYBE LATER]                  │  │
│  │                                                     │  │
│  └────────────────────────────────────────────────────┘  │
│                                                           │
│  PRODUCTS YOU MIGHT LIKE                                 │
│  ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐          │
│  │ [IMG]  │ │ [IMG]  │ │ [IMG]  │ │ [IMG]  │          │
│  └────────┘ └────────┘ └────────┘ └────────┘          │
│                                                           │
└──────────────────────────────────────────────────────────┘
```

**Confetti Animation:**
```
Al successo dell'ordine:
• Confetti particles esplodono dal centro
• Colori: Brand colors + gold
• Durata: 3 secondi
• Particelle cadono con fisica realistica
• Background: subtle overlay scuro
```

---

## 👤 FASE 7: ACCOUNT DASHBOARD - Il Quartier Generale (variabile)

### URL: `/account`

### Layout con Sidebar

```
┌──────────────────────────────────────────────────────────┐
│  [☰] NEUROMARKET    [SEARCH]     [👤 JOHN] [🛒 0]       │
├──────────────────────────────────────────────────────────┤
│                                                           │
│  Account > Dashboard                                      │
│                                                           │
├────────────────┬──────────────────────────────────────────┤
│                │                                          │
│  JOHN DOE      │  DASHBOARD                               │
│  john@mail.com │                                          │
│                │  Welcome back, John! 👋                 │
│  ───────────── │                                          │
│                │  ┌──────────────┬──────────────┐        │
│  ● Dashboard   │  │  ORDERS      │  WISHLIST    │        │
│  ○ Orders      │  │  45 total    │  12 items    │        │
│  ○ Addresses   │  │  3 pending   │  2 new       │        │
│  ○ Wishlists   │  │              │              │        │
│  ○ Reviews     │  │  [VIEW →]    │  [VIEW →]    │        │
│  ○ Settings    │  └──────────────┴──────────────┘        │
│  ───────────── │                                          │
│  ○ Logout      │  RECENT ORDERS                          │
│                │                                          │
│                │  ┌────────────────────────────────────┐  │
│                │  │ Order #NK-2025-00123456            │  │
│                │  │ January 27, 2025                   │  │
│                │  │                                     │  │
│                │  │ [IMG] Midnight Noir + 2 items      │  │
│                │  │                                     │  │
│                │  │ Status: ● Processing               │  │
│                │  │ Total: $478.24                     │  │
│                │  │                                     │  │
│                │  │ [TRACK ORDER]  [VIEW DETAILS]      │  │
│                │  └────────────────────────────────────┘  │
│                │                                          │
│                │  ┌────────────────────────────────────┐  │
│                │  │ Order #NK-2025-00098765            │  │
│                │  │ January 15, 2025                   │  │
│                │  │                                     │  │
│                │  │ [IMG] Atomic Fresh EDT + 1 item     │  │
│                │  │                                     │  │
│                │  │ Status: ✓ Delivered                │  │
│                │  │ Total: $249.00                     │  │
│                │  │                                     │  │
│                │  │ [REVIEW PRODUCTS]  [VIEW DETAILS]  │  │
│                │  └────────────────────────────────────┘  │
│                │                                          │
│                │  [VIEW ALL ORDERS →]                     │
│                │                                          │
│                │  ───────────────────────────────────     │
│                │                                          │
│                │  RECOMMENDED FOR YOU                     │
│                │  [Product grid basato su history]       │
│                │                                          │
└────────────────┴──────────────────────────────────────────┘
```

### Orders Page (`/account/orders`)

```
┌──────────────────────────────────────────────────────────┐
│  Account > Orders                                         │
├────────────────┬──────────────────────────────────────────┤
│                │                                          │
│  JOHN DOE      │  MY ORDERS (45)                          │
│  [Sidebar]     │                                          │
│                │  Filter: [All ▼]  Sort: [Recent ▼]      │
│                │                                          │
│                │  ┌────────────────────────────────────┐  │
│                │  │ ORDER #NK-2025-00123456            │  │
│                │  │ Placed: January 27, 2025           │  │
│                │  │                                     │  │
│                │  │ STATUS: ● PROCESSING               │  │
│                │  │ [━━━━━━●────────] 45%              │  │
│                │  │                                     │  │
│                │  │ Order confirmed                     │  │
│                │  │ Payment received                    │  │
│                │  │ → Preparing for shipment            │  │
│                │  │ Out for delivery                    │  │
│                │  │ Delivered                           │  │
│                │  │                                     │  │
│                │  │ ITEMS (3)                           │  │
│                │  │ [IMG] Midnight Noir Parfum $159.00│  │
│                │  │ [IMG] Fresh Notes EDT (x2)  $58.00 │  │
│                │  │ [IMG] Citrus Splash EDC     $39.00 │  │
│                │  │                                     │  │
│                │  │ Subtotal:        $377.00           │  │
│                │  │ Shipping:         $15.00           │  │
│                │  │ Tax:              $86.24           │  │
│                │  │ Total:           $478.24           │  │
│                │  │                                     │  │
│                │  │ SHIPPING TO:                        │  │
│                │  │ John Doe                            │  │
│                │  │ 123 Main Street                     │  │
│                │  │ New York, NY 10001                  │  │
│                │  │                                     │  │
│                │  │ Tracking: 1Z999AA10123456784       │  │
│                │  │ Carrier: Express Courier           │  │
│                │  │                                     │  │
│                │  │ [TRACK SHIPMENT]  [CONTACT SUPPORT]│  │
│                │  │ [CANCEL ORDER]    [DOWNLOAD INVOICE]│  │
│                │  │                                     │  │
│                │  └────────────────────────────────────┘  │
│                │                                          │
│                │  [More orders...]                        │
│                │                                          │
└────────────────┴──────────────────────────────────────────┘
```

**Order Status States:**
```
States con colori:
● Processing     (Orange)
● Shipped        (Blue)
● Out for delivery (Purple)
✓ Delivered      (Green)
✗ Cancelled      (Red)
↺ Returned       (Gray)
```

### Wishlist Page (`/account/wishlists`)

```
┌──────────────────────────────────────────────────────────┐
│  Account > Wishlists                                      │
├────────────────┬──────────────────────────────────────────┤
│                │                                          │
│  [Sidebar]     │  MY WISHLISTS                            │
│                │                                          │
│                │  ┌─────────────┐  ┌─────────────┐       │
│                │  │  My Wishlist│  │  Birthday   │       │
│                │  │  12 items   │  │  5 items    │       │
│                │  │  [VIEW]     │  │  [VIEW]     │       │
│                │  └─────────────┘  └─────────────┘       │
│                │                                          │
│                │  [+ CREATE NEW WISHLIST]                 │
│                │                                          │
│                │  ───────────────────────────────────     │
│                │                                          │
│                │  MY WISHLIST (12 items)                  │
│                │                                          │
│                │  ┌────────┐ ┌────────┐ ┌────────┐      │
│                │  │ [IMG]  │ │ [IMG]  │ │ [IMG]  │      │
│                │  │ Product│ │ Product│ │ Product│      │
│                │  │ $99.00 │ │ $149   │ │ $79.00 │      │
│                │  │        │ │        │ │        │      │
│                │  │ [CART] │ │ [CART] │ │ [CART] │      │
│                │  │ [×]    │ │ [×]    │ │ [×]    │      │
│                │  └────────┘ └────────┘ └────────┘      │
│                │                                          │
│                │  [ADD ALL TO CART]  [SHARE WISHLIST]    │
│                │                                          │
└────────────────┴──────────────────────────────────────────┘
```

---

## 📱 FASE 8: MOBILE EXPERIENCE - L'Ottimizzazione Touch

### Mobile Layout Differences

**Homepage Mobile:**
```
┌─────────────────────────┐
│ [☰]  NEURO  [🔍][👤][🛒]│
├─────────────────────────┤
│                         │
│    [HERO 3D MODEL]      │
│    Full-width           │
│    Swipe to rotate      │
│                         │
│    SPRING 2025          │
│    "Walk Into Future"   │
│                         │
│    [SHOP NOW]           │
│    Full-width button    │
│                         │
├─────────────────────────┤
│  COLLECTIONS            │
│  Horizontal scroll →    │
│  ┌───┐┌───┐┌───┐       │
│  │ 1 ││ 2 ││ 3 │       │
│  └───┘└───┘└───┘       │
│                         │
├─────────────────────────┤
│  NEW ARRIVALS           │
│  2-column grid          │
│  ┌─────┐ ┌─────┐       │
│  │ IMG │ │ IMG │       │
│  └─────┘ └─────┘       │
│  ┌─────┐ ┌─────┐       │
│  │ IMG │ │ IMG │       │
│  └─────┘ └─────┘       │
│                         │
└─────────────────────────┘
```

**Mobile Navigation - Bottom Sheet:**
```
Tap su [☰]:

Screen slides up from bottom
┌─────────────────────────┐
│  [×] MENU               │
├─────────────────────────┤
│                         │
│  → SHOP                 │
│  → COLLECTIONS          │
│  → JOURNAL              │
│  → ABOUT                │
│  → CONTACT              │
│                         │
│  ─────────────────      │
│                         │
│  [EN] [IT] [JP]         │
│                         │
│  [IG] [TW] [DC]         │
│                         │
└─────────────────────────┘

Swipe down: Chiude menu
Tap outside: Chiude menu
```

**Product Page Mobile:**
```
┌─────────────────────────┐
│ [←]  Product  [♡][↗]   │
├─────────────────────────┤
│                         │
│  [GALLERY SWIPER]       │
│  ● ○ ○ ○ ← Dots         │
│                         │
│  Midnight Noir Parfum   │
│  $189.00 $159.00        │
│  ★★★★☆ (127)           │
│                         │
│  NOTES: 🌲🌸🍋        │
│  VOLUME: [Tap to select]│
│                         │
│  [Accordion sections]   │
│  ▼ Description          │
│  ▶ Specifications       │
│  ▶ Notes Guide          │
│  ▶ Reviews              │
│                         │
│  Related Products →     │
│                         │
└─────────────────────────┘
│ [ADD TO CART] $159.00  │ ← Sticky bottom
└─────────────────────────┘
```

**Cart Mobile - Slide-in:**
```
Tap su [🛒]:

Slide da destra
┌─────────────────────────┐
│  [×] CART (3)           │
├─────────────────────────┤
│                         │
│  [IMG] Midnight Noir    │
│  $159.00  Qty: 1 [×]   │
│                         │
│  [IMG] Fresh Notes EDT  │
│  $58.00   Qty: 2 [×]   │
│                         │
│  [IMG] Citrus Splash EDC│
│  $39.00   Qty: 1 [×]   │
│                         │
│  ─────────────────      │
│  Subtotal:    $377.00   │
│  Shipping:     $15.00   │
│  Tax:          $86.24   │
│  ─────────────────      │
│  Total:       $478.24   │
│                         │
│  [CHECKOUT]             │
│  Full-width button      │
│                         │
└─────────────────────────┘
```

**Mobile Gestures:**
- **Swipe left**: Next product image
- **Swipe right**: Previous image
- **Pinch**: Zoom image
- **Double tap**: Quick zoom
- **Long press**: Quick view
- **Pull down**: Refresh page
- **Swipe up**: Infinite scroll

---

## 🎨 DESIGN SYSTEM - Il DNA Visivo

### Color Palette

```
PRIMARY COLORS:
┌─────────────────────────────────────┐
│ Electric Blue:  #00F0FF             │ ← Accenti, CTA
│ Deep Purple:    #6B2DD8             │ ← Links# E-Commerce Immersivo: Descrizione Completa dell'Esperienza Utente

**Ispirato a:** KPRVerse  
**Stack:** Nuxt.js 3 + Medusa.js + Strapi  
**Stile:** Cyberpunk/Futuristico con UX moderna  
**Data:** Gennaio 2025

---

## 🎬 FASE 1: PRIMO ACCESSO - L'Inizializzazione (0-10 secondi)

### Caricamento Immersivo

**Schermo Nero → Inizializzazione Sistema**

```
[00:00-00:02] Schermo completamente nero
              Un cursore lampeggiante appare al centro:
              > INITIALIZING COMMERCE PROTOCOL...
              
[00:02-00:04] Testo che scorre velocemente in stile terminale:
              > Loading secure payment systems... ✓
              > Connecting to product database... ✓
              > Initializing 3D engine... ✓
              > Preparing catalog [████████████] 98%
              
[00:04-00:06] BARRA DI PROGRESSO FUTURISTICA
              ┌─────────────────────────────────────────┐
              │ LOADING                         [98%]   │
              │ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓░░        │
              └─────────────────────────────────────────┘
              
              Sotto la barra:
              > reactor/checkout_engine
              > scan/3d_models/fragrances_catalog
              > upgrade/payment_gateway/stripe
              
[00:06-00:07] EFFETTO GLITCH RAPIDO
              L'intero schermo pulsa con interferenze CRT
              Linee di scansione orizzontali
              Colori RGB separati per un frame
              
[00:07-00:08] RIVELAZIONE DEL BRAND
              Dal centro esplode il logo del brand
              Effetto particellare 3D
              Nome brand: "NEUROMARKET" o "CYPHER STORE"
              Font: Monospace futuristico, peso bold
              
[00:08-00:09] Icona audio rotante appare:
              ┌─────────────────────────┐
              │   🔊  CLICK TO ENABLE   │
              │      AUDIO EXPERIENCE    │
              └─────────────────────────┘
              
[00:09-00:10] FADE IN verso homepage
              Transizione smooth con wipe effect verticale
```

**Audio Design:**
- Suono di startup elettronico (tipo boot system)
- Beep di conferma per ogni sistema caricato
- Whoosh profondo al reveal del logo
- Ambient music sottile quando il sito è caricato

---

## 🏠 FASE 2: HOMEPAGE - Il Portale del Brand (10-60 secondi)

### Layout Generale

```
┌────────────────────────────────────────────────────────────┐
│  [☰] NEUROMARKET    [SEARCH]     [👤 LOGIN] [🛒 0]        │ Header fisso
├────────────────────────────────────────────────────────────┤
│                                                             │
│                    HERO SECTION                            │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐  │
│  │                                                       │  │
│  │         [MODELLO 3D ROTANTE DEL PRODOTTO HERO]      │  │
│  │              Profumo in flacone levitante           │  │
│  │              Ruota lentamente sull'asse Y            │  │
│  │              Particelle luminose intorno             │  │
│  │                                                       │  │
│  │         SPRING COLLECTION 2025                       │  │
│  │         "SENSE THE FUTURE"                          │  │
│  │                                                       │  │
│  │         [SHOP NOW]  [EXPLORE ↓]                     │  │
│  │                                                       │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                             │
│                    ↓ Scroll indicator animato               │
│                                                             │
├────────────────────────────────────────────────────────────┤
│                                                             │
│               FEATURED COLLECTIONS                          │
│                                                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐       │
│  │   [IMG 3D]  │  │   [IMG 3D]  │  │   [IMG 3D]  │       │
│  │   PARFUM    │  │     EDT     │  │     EDC     │       │
│  │  125 Items  │  │   89 Items  │  │   47 Items  │       │
│  └─────────────┘  └─────────────┘  └─────────────┘       │
│                                                             │
├────────────────────────────────────────────────────────────┤
│                                                             │
│                  NEW ARRIVALS                               │
│                  [Grid di 8 prodotti]                       │
│                                                             │
├────────────────────────────────────────────────────────────┤
│                                                             │
│               BRAND STORY SECTION                           │
│          [Immagine grande + testo filosofia]                │
│                                                             │
└────────────────────────────────────────────────────────────┘
```

### Dettagli Interattivi Homepage

#### **Header (Sticky, sempre visibile)**
```
┌─────────────────────────────────────────────────────────────┐
│ [☰]  NEUROMARKET                           [🔍] [👤] [🛒 2] │
│                                                              │
│      └─ Hover: Menu slide-in da sinistra                    │
│             Background: dark blur                            │
│             Animazione: smooth 300ms                         │
└─────────────────────────────────────────────────────────────┘
```

**Menu Hamburger (☰) espanso:**
```
┌──────────────────────────────────────┐
│  ╳ CLOSE                             │
│                                      │
│  → SHOP                              │  ← Hover: freccia si illumina
│     └─ Parfum                        │
│     └─ Eau de Toilette              │
│     └─ Eau de Cologne                │
│     └─ Sale                          │
│                                      │
│  → COLLECTIONS                       │
│     └─ New Arrivals                  │
│     └─ Best Sellers                  │
│     └─ Limited Edition               │
│                                      │
│  → JOURNAL                           │
│  → ABOUT                             │
│  → CONTACT                           │
│                                      │
│  ────────────────────────             │
│                                      │
│  [EN] [IT] [JP]                      │  ← Language selector
│                                      │
│  Instagram  Twitter  Discord         │
│                                      │
└──────────────────────────────────────┘
```

**Search Bar (🔍) espansa:**
```
┌────────────────────────────────────────────────────────┐
│  [🔍] Search products...              [×]              │
│                                                         │
│  TRENDING SEARCHES                                     │
│  → Luxury fragrances                                  │
│  → Woody scents                                        │
│  → Fresh notes                                         │
│                                                         │
│  ─────────────────────────────────────────             │
│                                                         │
│  SUGGESTED                                             │
│  [IMG] Midnight Noir Parfum          $189.00          │
│  [IMG] Atomic Fresh EDT               $149.00          │
│  [IMG] Quantum Citrus EDC            $129.00          │
│                                                         │
└────────────────────────────────────────────────────────┘
```

**Cart Icon (🛒) hover:**
```
┌────────────────────────────────────┐
│  YOUR CART (2 items)               │
│                                    │
│  [IMG] Midnight Noir   $189.00    │
│  ↑↓ Qty: 1                        │
│                                    │
│  [IMG] Fresh Notes     $49.00     │
│  ↑↓ Qty: 2                        │
│                                    │
│  ─────────────────────             │
│  Subtotal:             $247.00    │
│                                    │
│  [VIEW CART]  [CHECKOUT →]        │
│                                    │
└────────────────────────────────────┘
```

#### **Hero Section - Modello 3D Interattivo**

**Comportamento:**
- Modello 3D (scarpa futuristica) al centro
- **Auto-rotate**: Ruota lentamente (0.5 RPM)
- **Mouse move**: Se l'utente muove il mouse, il modello segue leggermente il cursore
- **Hover sul modello**: 
  - Si ferma la rotazione
  - Zoom in leggero (110%)
  - Particelle luminose aumentano
  - Appare tooltip: "Click to explore in 3D"
- **Click sul modello**: 
  - Full-screen overlay con viewer 3D completo
  - Controlli: Ruota 360°, Zoom, Pan
  - Hotspot informativi sul prodotto
  - [CLOSE] [ADD TO CART] buttons

**Effetti visivi:**
```
        ╱╲
       ╱  ╲       ← Particelle luminose fluttuanti
      ╱    ╲         (simili a KPRVerse)
    ╱ Parfum ╲     
    ╱  MODEL ╲    ← Oggetto 3D GLB/GLTF
   ╱    3D    ╲      con texture KTX2
  ╱____________╲
  
  [········]        ← Ombra soft proiettata
```

**Testo Hero:**
```
  SPRING COLLECTION 2025
  ═══════════════════════
  
  "WALK INTO THE FUTURE"
  
  [SHOP NOW →]  [EXPLORE COLLECTION ↓]
  
  └─ Pulsanti con effetto neon on hover
     Background: transparent → gradient blue
     Border: 2px solid → glowing
```

#### **Featured Collections**

**Comportamento delle card:**
```
┌───────────────────────┐
│                       │
│   [IMMAGINE 3D]       │  ← Hover: Zoom 105% + elevazione
│   levemente animata   │     Shadow aumenta
│                       │     Background gradient appare
│   Parfum              │
│   125 ITEMS           │  ← Contatore aggiornato real-time
│                       │
│   [EXPLORE →]         │  ← Appare solo on hover
│                       │
└───────────────────────┘
```

**Effetto parallasse sullo scroll:**
- Le 3 card si muovono a velocità leggermente diverse
- Quelle in primo piano più veloci
- Crea senso di profondità 3D

#### **New Arrivals Grid**

**Layout responsive:**
```
Desktop (4 colonne):
┌────┐ ┌────┐ ┌────┐ ┌────┐
│ 1  │ │ 2  │ │ 3  │ │ 4  │
└────┘ └────┘ └────┘ └────┘
┌────┐ ┌────┐ ┌────┐ ┌────┐
│ 5  │ │ 6  │ │ 7  │ │ 8  │
└────┘ └────┘ └────┘ └────┘

Tablet (3 colonne), Mobile (2 colonne)
```

**Singola Product Card:**
```
┌─────────────────────────┐
│                         │
│   [IMMAGINE PRODOTTO]   │  ← Image principale
│    hover → video loop   │     oppure immagine secondaria
│                         │
│  ♡                      │  ← Wishlist icon (top-right)
│                         │
│  NEW ARRIVAL            │  ← Badge (se applicabile)
│                         │
├─────────────────────────┤
│  Midnight Noir Parfum   │  ← Nome prodotto
│  $189.00                │  ← Prezzo
│  ★★★★☆ (127)           │  ← Rating + reviews
│                         │
│  [QUICK VIEW]           │  ← Appare on hover
│  [ADD TO CART]          │  ← Appare on hover
│                         │
└─────────────────────────┘
```

**Interazioni card:**
1. **Hover**: 
   - Immagine cambia (principale → secondaria) oppure play video
   - Shadow aumenta
   - [QUICK VIEW] e [ADD TO CART] slide up
   - Icona ♡ si anima (pulse)

2. **Click su Quick View**:
   - Modal overlay appare (600ms fade)
   - Contenuto:
     ```
     ┌────────────────────────────────────────┐
     │  [×]                                   │
     │                                        │
     │  [Gallery]         | Product Info     │
     │  ┌──────────┐      | Midnight Noir    │
     │  │ IMG 3D   │      | $189.00          │
     │  │ rotabile │      |                  │
     │  └──────────┘      | ★★★★☆ (127)     │
     │  [○][○][○][○]      |                  │
     │                    | Concentration: [Parfum][EDT]   │
     │                    | Volume: [50ml][100ml]   │
     │                    |                  │
     │                    | [ADD TO CART →]  │
     │                    | [♡ WISHLIST]     │
     │                    |                  │
     │                    | [View Full]      │
     │                                        │
     └────────────────────────────────────────┘
     ```

3. **Click su Add to Cart**:
   - Animazione: Prodotto "vola" verso l'icona carrello
   - Particle trail durante il volo
   - Cart counter si aggiorna (0 → 1)
   - Notifica toast appare:
     ```
     ┌────────────────────────────────┐
     │ ✓ Added to cart!              │
     │ Midnight Noir Parfum          │
     │ [VIEW CART] [CHECKOUT]        │
     └────────────────────────────────┘
     ```

#### **Brand Story Section**

**Layout:**
```
┌──────────────────────────────────────────────────────┐
│                                                       │
│  [LARGE IMAGE]              OUR VISION               │
│   split screen           "We blend technology        │
│   50% immagine           with streetwear to          │
│   50% testo              create the future           │
│                          of fashion"                 │
│                                                       │
│                          [READ MORE →]               │
│                                                       │
└──────────────────────────────────────────────────────┘
```

**Effetto parallasse:**
- Immagine scorre più lenta del testo
- Effetto "depth" quando si scrolla

---

## 🛍️ FASE 3: PAGINA SHOP - Il Catalogo Interattivo (1-5 minuti)

### URL: `/shop` o `/shop/parfum`

### Layout Completo

```
┌────────────────────────────────────────────────────────────┐
│  [☰] NEUROMARKET    [SEARCH]     [👤 LOGIN] [🛒 2]        │
├────────────────────────────────────────────────────────────┤
│                                                             │
│  Home > Shop > Parfum                        ← Breadcrumbs   │
│                                                             │
├──────────────┬─────────────────────────────────────────────┤
│              │                                              │
│   FILTERS    │         PARFUM (125 products)             │
│   [Sidebar]  │                                              │
│              │  Sort: [Newest ▼]     View: [▦][▥]         │
│              │                                              │
│  CATEGORIES  │  ┌────┐ ┌────┐ ┌────┐ ┌────┐              │
│  □ Parfum    │  │ 1  │ │ 2  │ │ 3  │ │ 4  │              │
│  □ EDT       │  └────┘ └────┘ └────┘ └────┘              │
│  □ Parfum    │  ┌────┐ ┌────┐ ┌────┐ ┌────┐              │
│              │  │ 5  │ │ 6  │ │ 7  │ │ 8  │              │
│  PRICE       │  └────┘ └────┘ └────┘ └────┘              │
│  [$0───$500] │                                              │
│              │  [LOAD MORE]                                │
│  BRAND       │                                              │
│  □ Nike      │                                              │
│  □ Adidas    │                                              │
│  □ NEURO     │                                              │
│              │                                              │
│  NOTES       │                                              │
│  🌲🌸🍋🌿🌶️ │                                              │
│              │                                              │
│  VOLUME      │                                              │
│  [10ml][30ml]│                                              │
│  [50ml][100ml]│                                              │
│              │                                              │
│  RATING      │                                              │
│  ★★★★★       │                                              │
│  ★★★★☆       │                                              │
│              │                                              │
│  [RESET ALL] │                                              │
│              │                                              │
└──────────────┴─────────────────────────────────────────────┘
```

### Dettagli Filtri Sidebar

**Comportamento interattivo:**

1. **Categories** (Accordion)
   ```
   ▼ CATEGORIES
     ☑ Parfum (125)      ← Checked (pagina attuale)
     ☐ EDT (89)          ← Hover: underline
     ☐ EDC (47)        ← Click: URL cambia + reload
   ```

2. **Price Range** (Slider)
   ```
   PRICE RANGE
   
   $0 ←──────●════●──────→ $500
        $120      $350
   
   ← Dual-handle slider
   ← Aggiornamento real-time mentre si dragging
   ← Debounce di 300ms prima del fetch
   ```

3. **Brand** (Multi-select checkboxes)
   ```
   BRAND
   ☑ Nike (45)           ← Selected
   ☐ Adidas (38)         ← Hover: background subtle
   ☑ NEURO (42)          ← Selected
   ☐ Puma (12)
   ☐ Vans (8)
   ```

4. **Notes** (Swatch selector)
   ```
   NOTES FAMILY
   🌲 🌸 🍋 🌿 🌶️ ⚫ 🌟  ← Click: toggle selection
   ↑              ↑       Border appears when selected
   Selected       Not (woody/floral/citrus/herbal/spicy/dark/sparkly)
   ```

5. **Volume** (Grid selector)
   ```
   VOLUME (ML)
   ┌────┬────┬────┬────┐
   │ 10 │ 30 │ 50 │100 │  ← Click: toggle
   ├────┼────┼────┼────┤     Selected: filled background
   │ 150│ 200│250 │ 300│     Unavailable: disabled + strike
   └────┴────┴────┴────┘
   ```

6. **Rating** (Star filter)
   ```
   RATING
   ★★★★★ & Up (89)       ← Click: filter ≥ 5 stars
   ★★★★☆ & Up (112)      ← Click: filter ≥ 4 stars
   ★★★☆☆ & Up (125)      ← Click: filter ≥ 3 stars
   ```

**Active Filters Display:**
```
┌──────────────────────────────────────────────────────┐
│  Active Filters:                                     │
│  [× Nike] [× $120-$350] [× Black] [× 42] [Clear All]│
└──────────────────────────────────────────────────────┘
```

### Product Grid Behavior

**Loading State:**
```
┌────────────────────────────────────────────┐
│  Filtering products...                     │
│                                            │
│  ▓▓▓▓▓▓▓▓░░░░░░░░                         │
│                                            │
│  [Skeleton cards loading animation]       │
│  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐    │
│  │░░░░░░│ │░░░░░░│ │░░░░░░│ │░░░░░░│    │
│  │░░░░░░│ │░░░░░░│ │░░░░░░│ │░░░░░░│    │
│  └──────┘ └──────┘ └──────┘ └──────┘    │
└────────────────────────────────────────────┘
```

**No Results State:**
```
┌────────────────────────────────────────────┐
│                                            │
│          🔍                                │
│                                            │
│    No products found                       │
│    matching your filters                   │
│                                            │
│    Try adjusting your search:              │
│    • Remove some filters                   │
│    • Change price range                    │
│    • Try different keywords                │
│                                            │
│    [CLEAR FILTERS]                         │
│                                            │
└────────────────────────────────────────────┘
```

**Sort Options Dropdown:**
```
Sort by: [Newest ▼]
        ▼
┌──────────────────────┐
│ ● Newest             │  ← Selected (radio button)
│ ○ Price: Low to High │
│ ○ Price: High to Low │
│ ○ Best Selling       │
│ ○ Top Rated          │
│ ○ Name: A-Z          │
└──────────────────────┘
```

### Infinite Scroll vs Load More

**Opzione 1: Load More Button**
```
[Product Grid]
...
┌────────────────────────────┐
│   Showing 12 of 125        │
│   [LOAD MORE PRODUCTS]     │
└────────────────────────────┘
```

**Opzione 2: Infinite Scroll**
- Scroll verso il basso
- Quando si raggiunge 80% della pagina
- Loading spinner appare
- Nuovi prodotti vengono aggiunti automaticamente

---

## 📦 FASE 4: PAGINA PRODOTTO - Il Showcase 3D (2-10 minuti)

### URL: `/products/midnight-noir-parfum`

### Layout Completo

```
┌─────────────────────────────────────────────────────────────────┐
│  [☰] NEUROMARKET    [SEARCH]     [👤 LOGIN] [🛒 2]             │
├─────────────────────────────────────────────────────────────────┤
│  Home > Shop > Parfum > Midnight Noir                  │
├──────────────────────────┬──────────────────────────────────────┤
│                          │                                       │
│   PRODUCT GALLERY        │   PRODUCT INFORMATION                │
│   [Left 60%]             │   [Right 40%]                        │
│                          │                                       │
│  ┌────────────────────┐  │   Midnight Noir Parfum               │
│  │                    │  │   $189.00 $159.00                    │
│  │   MAIN IMAGE 3D    │  │   ★★★★☆ 4.5/5 (127 reviews)        │
│  │   [Rotabile 360°]  │  │                                       │
│  │   [Zoom enabled]   │  │   A captivating fragrance designed... │
│  │                    │  │                                       │
│  │   [🔍 Zoom]        │  │   CONCENTRATION                     │
│  │   [↻ 360° View]    │  │   ▮ Parfum  ▮ EDT  ▮ EDC           │
│  │   [📷 AR View]      │  │   ▮ Selected                        │
│  │                    │  │                                       │
│  └────────────────────┘  │   VOLUME (ML)                        │
│                          │   [10][30][50][100]                  │
│  [📷][📷][📷][📷][▶️]   │          ↑ 100ml selected            │
│   Thumbnails + Video     │                                       │
│                          │   QUANTITY                            │
│                          │   [-]  [1]  [+]                      │
│                          │                                       │
│                          │   ┌──────────────────────────────┐   │
│                          │   │  [ADD TO CART] $159.00      │   │
│                          │   └──────────────────────────────┘   │
│                          │                                       │
│                          │   [♡ ADD TO WISHLIST]                │
│                          │   [↗ SHARE]                          │
│                          │                                       │
│                          │   ✓ Free shipping over $50            │
│                          │   ✓ 30-day returns                   │
│                          │   ✓ In stock, ships in 24h          │
│                          │                                       │
├──────────────────────────┴──────────────────────────────────────┤
│                                                                  │
│  [TABS: Description | Specifications | Notes Guide | Reviews ]   │
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  DESCRIPTION (Active tab)                                  │ │
│  │                                                            │ │
│  │  The Midnight Noir Parfum represents the pinnacle of...│ │
│  │  [Full rich text content]                                 │ │
│  │                                                            │ │
│  └────────────────────────────────────────────────────────────┘ │
│                                                                  │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  YOU MAY ALSO LIKE                                              │
│  ┌────┐ ┌────┐ ┌────┐ ┌────┐                                  │
│  │    │ │    │ │    │ │    │                                  │
│  └────┘ └────┘ └────┘ └────┘                                  │
│                                                                  │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  RECENTLY VIEWED                                                │
│  ┌────┐ ┌────┐ ┌────┐ ┌────┐                                  │
│  │    │ │    │ │    │ │    │                                  │
│  └────┘ └────┘ └────┘ └────┘                                  │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

### Gallery Interattiva Dettagliata

**Main Image Area - Modalità 3D**

```
┌──────────────────────────────────────┐
│                                      │
│         [MODELLO 3D PRODOTTO]        │
│                                      │
│    ╱╲                                │
│   ╱  ╲     Scarpa 3D rotante         │
│  ╱    ╲    • Mouse drag: rotate      │
│╱ parfum ╲   • Scroll: zoom            │
│╱  3D   ╲  • Double click: fullscreen│
│─────────                             │
│                                      │
│  [Hotspots informativi]              │
│  ① Note di testa profumate           │
│  ② Note di cuore eleganti            │
│  ③ Note di fondo durature             │
│                                      │
│  Controls:                           │
│  [🔍 Zoom] [↻ Auto-rotate ON]       │
│  [📷 AR View] [⛶ Fullscreen]        │
│                                      │
└──────────────────────────────────────┘
```

**Controlli 3D:**

1. **🔍 Zoom Click**:
   - Entra in fullscreen mode
   - Background diventa dark blur
   - Controlli avanzati appaiono:
     ```
     ┌─────────────────────────────────┐
     │  [×] Close                      │
     │                                 │
     │  [  FULL 3D MODEL VIEWER   ]   │
     │                                 │
     │  [━━━━━━●════] Zoom slider     │
     │  [○] Auto-rotate               │
     │  [📷] Snapshot                 │
     │  [↺] Reset view                │
     │                                 │
     │  Click & drag to rotate         │
     │  Scroll to zoom                 │
     │                                 │
     └─────────────────────────────────┘
     ```

2. **↻ Auto-rotate**:
   - Toggle ON/OFF
   - Quando ON: Rotazione continua 360°
   - Quando OFF: Solo controllo manuale

3. **📷 AR Try-On** (se disponibile su mobile):
   - Attiva fotocamera
   - Overlay AR del prodotto
   - Visualizza il prodotto "sui piedi" in real-time
   - [CAPTURE] per screenshot
   - [SHARE] per condivisione social

**Thumbnails Gallery:**
```
┌────┐ ┌────┐ ┌────┐ ┌────┐ ┌────┐
│ 1  │ │ 2  │ │ 3  │ │ 4  │ │▶️  │
└────┘ └────┘ └────┘ └────┘ └────┘
  ↑                            ↑
Active                      Video
(border glow)
```

**Click su thumbnail:**
- Transizione smooth (300ms crossfade)
- Main image cambia
- Thumbnail attiva ottiene border luminoso
- Thumbnail precedente perde l'highlight

**Click su video (▶️):**
- Main area diventa video player
- Controls: Play/Pause, Volume, Fullscreen
- Video in loop (prodotto mostrato da vari angoli)
- Durata: 15-30 secondi

### Product Information Panel

**Prezzo e Offerta:**
```
Midnight Noir Parfum

$189.00  $159.00        ← Original | Sale (strikethrough)
   ↑         ↑
 Gray     Bold green

SAVE 16%                ← Badge rosso in alto a destra
```

**Rating Interattivo:**
```
★★★★☆ 4.5/5 (127 reviews)
      ↑          ↑
  Hover: tooltip  Click: scroll to reviews tab
  "4.5 out of 5"
```

**Concentration Selector:**
```
CONCENTRATION: Parfum
┌────┐ ┌────┐ ┌────┐
│ ▮ Parfum │ │ ▮ EDT  │ │ ▮ EDC │
│ ✓  │ │    │ │    │
└────┘ └────┘ └────┘
Parfum EDT EDC

Hover su concentration:
┌────────────────┐
│ EDT (15%)      │  ← Tooltip con tipo
│ -$30.00        │  ← Se prezzo diverso
└────────────────┘

Click su concentration:
• Checkmark si sposta
• Main info cambia (smooth morph)
• URL si aggiorna: ?concentration=edt
• Se non disponibile: disabled + "Out of stock"
```

**Volume Selector:**
```
VOLUME (ML)
┌────┬────┬────┬────┬────┬────┐
│ 10 │ 30 │ 50 │100 │150 │200 │
└────┴────┴────┴────┴────┴────┘
                  ↑
         Selected (filled background)

States:
• Available: White background, hover → light gray
• Selected: Dark fill, white text
• Low stock: Orange badge "Only 2 left!"
• Out of stock: Strikethrough, disabled, gray

Click su volume:
• Selection cambia
• Se low stock: warning appare
• Stock status aggiorna in real-time
```

**Quantity Selector:**
```
QUANTITY
┌───┬───┬───┐
│ - │ 1 │ + │
└───┴───┴───┘

Behavior:
• Min: 1
• Max: Stock disponibile (es. 10)
• [-] click: decrementa
• [+] click: incrementa
• Click su numero: diventa input field editabile
• Se raggiungi max: [+] diventa disabled
```

**Add to Cart Button - Animazione Completa:**

**Stato normale:**
```
┌──────────────────────────────────┐
│  [🛒 ADD TO CART] $159.00       │  ← Hover: glow effect
└──────────────────────────────────┘     background pulse
```

**Click su "Add to Cart" - Sequenza animata:**

```
Step 1 (0ms): Click rilevato
┌──────────────────────────────────┐
│  [ADDING...] ⟳                   │  ← Spinner rotante
└──────────────────────────────────┘

Step 2 (300ms): Successo
┌──────────────────────────────────┐
│  [✓ ADDED TO CART]               │  ← Checkmark + green
└──────────────────────────────────┘

Step 3 (600ms): Animazione prodotto
• Mini immagine del prodotto "vola" dal bottone
• Segue traiettoria bezier verso cart icon
• Particle trail dietro (stile comet)
• Durata volo: 800ms

Step 4 (1400ms): Cart update
• Cart icon badge (2 → 3) con bounce animation
• Badge pulsa 2 volte
• Toast notification appare top-right

Step 5 (2000ms): Button reset
┌──────────────────────────────────┐
│  [🛒 ADD TO CART] $159.00       │  ← Ritorna normale
└──────────────────────────────────┘
```

**Toast Notification:**
```
┌────────────────────────────────────┐
│  ✓ Added to cart!                 │
│                                    │
│  [IMG] Midnight Noir Parfum        │
│  Volume: 100ml | Parfum            │
│                                    │
│  [VIEW CART]  [CHECKOUT →]        │
└────────────────────────────────────┘
↑
Slide in from right
Auto-dismiss dopo 5s
```

**Wishlist Button:**
```
[♡ ADD TO WISHLIST]

Click:
• Cuore diventa filled (♡ → ♥)
• Color cambia (gray → red)
• Pulse animation
• Testo: "ADD TO" → "ADDED TO"
• Mini notification: "Added to wishlist"

Se già in wishlist:
[♥ REMOVE FROM WISHLIST]
```

**Share Button:**
```
[↗ SHARE]

Click:
┌──────────────────────────┐
│  Share this product      │
│                          │
│  [📋] Copy link         │
│  [📘] Facebook          │
│  [🐦] Twitter           │
│  [📧] Email             │
│  [💬] WhatsApp          │
│                          │
└──────────────────────────┘
```

**Info Badges:**
```
✓ Free shipping over $50
✓ 30-day returns
✓ In stock, ships in 24h
✓ 2-year warranty included

Hover su badge:
┌────────────────────────────┐
│  FREE SHIPPING             │
│  Orders over $50 ship free │
│  Estimated delivery: 3-5d  │
└────────────────────────────┘
```

### Product Tabs Section

**Tab Navigation:**
```
┌─────────────┬─────────────┬─────────────┬─────────────┐
│ Description │Specifications│  Notes Guide │ Reviews(127)│
└─────────────┴─────────────┴─────────────┴─────────────┘
      ↑ Active (underline accent)

Click su tab:
• Smooth scroll to tab content
• Active indicator slide animation (200ms)
• Content fade transition (300ms)
```

**Tab 1: Description**
```
┌──────────────────────────────────────────────────┐
│  DESCRIPTION                                     │
│                                                  │
│  The Midnight Noir Parfum represents the pinnacle│
│  of perfumery craftsmanship. Featuring:          │
│                                                  │
│  • TOP NOTES EXCELLENCE                         │
│    Zesty bergamot and black pepper that        │
│    create an unforgettable first impression.    │
│                                                  │
│  • HEART COMPOSITION                            │
│    Lavender and iris blend perfectly to       │
│    reveal sophisticated middle notes.          │
│                                                  │
│  • LONG-LASTING BASE                           │
│    Vanilla and sandalwood provide depth that   │
│    lingers throughout the day.                 │
│                                                  │
│  [READ MORE ↓]                                  │
│                                                  │
│  [IMAGE: Cross-section del prodotto]            │
│  [IMAGE: Technology diagram]                    │
│                                                  │
└──────────────────────────────────────────────────┘
```

**Tab 2: Specifications**
```
┌──────────────────────────────────────────────────┐
│  SPECIFICATIONS                                  │
│                                                  │
│  COMPOSITION                                     │
│  Concentration:   Parfum (20-30%)               │
│  Alcohol:         Denatured ethanol            │
│  Water:           Purified                      │
│  Carrier:         DPB solution (15%)           │
│                                                  │
│  FEATURES                                        │
│  Longevity:        8-10 hours                   │
│  Sillage:          Strong                       │
│  Projection:       Medium                        │
│  Season:           All seasons                  │
│                                                  │
│  APPLICATION GUIDE                               │
│  • Apply to pulse points                       │
│  • Avoid rubbing wrists together                │
│  • Store in cool, dry place                     │
│                                                  │
│  INGREDIENTS                                     │
│  Bergamot oil, Lavender essence                 │
│  Iris extract, Vanilla bourbon                  │
│  Sandalwood, Black pepper                       │
│                                                  │
└──────────────────────────────────────────────────┘
```

**Tab 3: Notes Guide**
```
┌──────────────────────────────────────────────────┐
│  SCENT NOTES GUIDE                               │
│                                                  │
│  [INTERACTIVE OLFACTIVE WHEEL]                   │
│  ┌──────────────────────────────────────┐       │
│  │  [IMAGE: Fragrance pyramid]          │       │
│  │                                       │       │
│  │  Visual guide to scent notes         │       │
│  │  Click to explore each family       │       │
│  └──────────────────────────────────────┘       │
│                                                  │
│  NOTES BREAKDOWN                                 │
│  ┌──────────┬──────────────┬───────────┐       │
│  │ TOP      │ MIDDLE/HEART │ BASE      │       │
│  ├──────────┼──────────────┼───────────┤       │
│  │ Citrus   │ Floral       │ Woody     │       │
│  │ Fresh    │ Spicy        │ Vanilla   │       │
│  │ Citrus   │ Woody        │ Musky     │       │
│  │          │ Fruity       │ Amber     │       │
│  └──────────┴──────────────┴───────────┘       │
│                                                  │
│  HOW TO CHOOSE                                   │
│  This fragrance opens with zesty citrus notes,  │
│  evolves into floral heart, settles on woody base│
│  For warmer climates, consider lighter EDT      │
│                                                  │
│  NEED HELP?                                      │
│  [📧 ASK OUR FRAGRANCE EXPERTS]                 │
│                                                  │
└──────────────────────────────────────────────────┘
```

**Tab 4: Reviews (127)**
```
┌──────────────────────────────────────────────────┐
│  CUSTOMER REVIEWS                                │
│                                                  │
│  ★★★★☆ 4.5 out of 5                            │
│  Based on 127 reviews                           │
│                                                  │
│  Rating Breakdown:                               │
│  ★★★★★ ▓▓▓▓▓▓▓▓▓▓▓▓░░ 89 (70%)                │
│  ★★★★☆ ▓▓▓▓▓░░░░░░░░ 23 (18%)                 │
│  ★★★☆☆ ▓▓░░░░░░░░░░░ 10 (8%)                  │
│  ★★☆☆☆ ▓░░░░░░░░░░░░  3 (2%)                  │
│  ★☆☆☆☆ ▓░░░░░░░░░░░░  2 (2%)                  │
│                                                  │
│  [WRITE A REVIEW]                               │
│                                                  │
│  ┌ Sort by: [Most Recent ▼]                    │
│  └ Filter: [Verified Purchase ☑]               │
│                                                  │
│  ┌────────────────────────────────────────────┐ │
│  │ ★★★★★ "Game changer!"                     │ │
│  │ by Sarah M. | Verified Purchase | 2 days ago│ │
│  │                                            │ │
│  │ This fragrance is incredible! The scent    │ │
│  │ is unmatched and they look amazing...     │ │
│  │                                            │ │
│  │ [👍 Helpful (45)] [👎 Not helpful (2)]    │ │
│  │ [💬 Reply] [⚠ Report]                     │ │
│  └────────────────────────────────────────────┘ │
│                                                  │
│  ┌────────────────────────────────────────────┐ │
│  │ ★★★★☆ "Great but projection is lighter"  │ │
│  │ by John D. | Verified Purchase | 1 week ago │ │
│  │                                            │ │
│  │ Love the design but I had to size up.     │ │
│  │ [3 PHOTOS attached]                       │ │
│  │                                            │ │
│  │ [👍 Helpful (23)] [👎 Not helpful (1)]    │ │
│  └────────────────────────────────────────────┘ │
│                                                  │
│  [LOAD MORE REVIEWS]                            │
│                                                  │
└──────────────────────────────────────────────────┘
```

**Write a Review Modal:**
```
┌────────────────────────────────────────────────┐
│  [×] WRITE A REVIEW                            │
│                                                │
│  Midnight Noir Parfum - 100ml                  │
│                                                │
│  Rating: [☆][☆][☆][☆][☆] ← Click to rate     │
│                                                │
│  Review Title:                                 │
│  [___________________________________]         │
│                                                │
│  Your Review:                                  │
│  [                                   ]         │
│  [                                   ]         │
│  [                                   ]         │
│                                                │
│  Add Photos (optional):                        │
│  [📷 Choose files]                            │
│                                                │
│  Your Name:                                    │
│  [___________________________________]         │
│                                                │
│  Your Email (not shown):                       │
│  [___________________________________]         │
│                                                │
│  ☑ I agree to terms and conditions            │
│                                                │
│  [CANCEL]  [SUBMIT REVIEW]                    │
│                                                │
└────────────────────────────────────────────────┘
```

### Related Products Section

```
YOU MAY ALSO LIKE

┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│   [IMAGE]   │ │   [IMAGE]   │ │   [IMAGE]   │ │   [IMAGE]   │
│             │ │             │ │             │ │             │
│ Atomic EDT  │ │ Woody EDC   │ │ Floral EDT  │ │ Fresh EDT   │
│ $29.00      │ │ $39.00      │ │ $59.00      │ │ $25.00      │
│ ★★★★★       │ │ ★★★★☆       │ │ ★★★★★       │ │ ★★★★☆       │
│             │ │             │ │             │ │             │
│ [QUICK ADD] │ │ [QUICK ADD] │ │ [QUICK ADD] │ │ [QUICK ADD] │
└─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘

← → Swipe navigation arrows (mobile)
```

**Quick Add Behavior:**
- Click: Prodotto aggiunto al cart immediatamente
- Se ha varianti: Mini modal per selezione
- Animation: Prodotto vola al carrello
- Notification toast conferma

---

## 🛒 FASE 5: CARRELLO - La Lista degli Oggetti del Desiderio (30 secondi - 2 minuti)

### URL: `/cart`

### Layout Completo

```
┌───────────────────────────────────────────────────────────────┐
│  [☰] NEUROMARKET    [SEARCH]     [👤 LOGIN] [🛒 3]          │
├───────────────────────────────────────────────────────────────┤
│                                                                │
│                    YOUR CART (3 items)                         │
│                                                                │
├────────────────────────────────┬───────────────────────────────┤
│                                │                               │
│  CART ITEMS                    │  ORDER SUMMARY                │
│                                │                               │
│  ┌──────────────────────────┐  │  Subtotal:        $377.00    │
│  │ [IMG] Midnight Noir     │  │  Shipping:         $15.00    │
│  │       100ml, Parfum     │  │  Tax (22%):        $86.24    │
│  │                          │  │  ─────────────────────────    │
│  │ $159.00                  │  │  Total:           $478.24    │
│  │                          │  │                               │
│  │ [-] 1 [+]     [🗑]       │  │  ─────────────────────────    │
│  │                          │  │                               │
│  │ ♡ Save for later         │  │  PROMO CODE                  │
│  └──────────────────────────┘  │  [____________] [APPLY]      │
│                                │                               │
│  ┌──────────────────────────┐  │  ─────────────────────────    │
│  │ [IMG] Fresh Notes EDT    │  │                               │
│  │       50ml               │  │  ✓ Free shipping > $50       │
│  │                          │  │    You're $23 away!          │
│  │ $29.00                   │  │                               │
│  │                          │  │  ┌─────────────────────────┐ │
│  │ [-] 2 [+]     [🗑]       │  │  │ [CHECKOUT →]           │ │
│  │                          │  │  │                         │ │
│  │ ♡ Save for later         │  │  └─────────────────────────┘ │
│  └──────────────────────────┘  │                               │
│                                │  [Continue Shopping]          │
│  ┌──────────────────────────┐  │                               │
│  │ [IMG] Citrus Splash EDC│  │  WE ACCEPT                    │
│  │       30ml           │  │  [💳][🅿][🍎][G]            │
│  │                          │  │                               │
│  │ $39.00                   │  │  🔒 Secure Checkout          │
│  │                          │  │                               │
│  │ [-] 1 [+]     [🗑]       │  │                               │
│  │                          │  │                               │
│  │ ♡ Save for later         │  │                               │
│  └──────────────────────────┘  │                               │
│                                │                               │
├────────────────────────────────┴───────────────────────────────┤
│                                                                │
│  FREQUENTLY BOUGHT TOGETHER                                    │
│  ┌────────┐ ┌────────┐ ┌────────┐                            │
│  │ [IMG]  │ │ [IMG]  │ │ [IMG]  │                            │
│  │ Woody  │ │ Floral  │ │ Fresh  │                            │
│  │ EDT    │ │ EDT    │ │ EDC   │                            │
│  │ $25    │ │ $19    │ │ $79    │                            │
│  │[+ ADD] │ │[+ ADD] │ │[+ ADD] │                            │
│  └────────┘ └────────┘ └────────┘                            │
│                                                                │
└────────────────────────────────────────────────────────────────┘
```

### Cart Item Dettagliato

**Singolo Item:**
```
┌────────────────────────────────────────────────┐
│  [THUMBNAIL]    PRODUCT INFO                   │
│   ┌──────┐                                     │
│   │ IMG  │     Midnight Noir Parfum             │
│   │ 80px │     Volume: 100ml | Concentrated     │
│   └──────┘                                     │
│              ★★★★☆ 4.5/5                      │
│                                                │
│              PRICE BREAKDOWN                   │
│              Unit price:    $159.00            │
│              Quantity:      × 1                │
│              ──────────────────                │
│              Line total:    $159.00            │
│                                                │
│              QUANTITY                          │
│              ┌───┬───┬───┐                    │
│              │ - │ 1 │ + │                    │
│              └───┴───┴───┘                    │
│                    ↑                           │
│              Blur effect quando change         │
│              Debounce 500ms                    │
│                                                │
│              ♡ Save for later    [🗑 Remove]  │
│              └─ Click: move to wishlist       │
│                                                │
└────────────────────────────────────────────────┘
```

**Interazioni Item:**

1. **Quantity Change [-][+]:**
   ```
   Click su [-]:
   • Se qty = 1: Mostra confirm dialog
     ┌──────────────────────────────┐
     │ Remove this item?            │
     │ [CANCEL] [REMOVE]            │
     └──────────────────────────────┘
   • Se qty > 1: Decrementa
   
   Click su [+]:
   • Incrementa quantity
   • Se raggiunge stock max: disabilita [+]
   • Se low stock: warning appare
   
   Dopo change:
   • Item area pulsa brevemente
   • Order Summary aggiorna con animation
   • Totals contano up/down (number animation)
   ```

2. **Remove Item [🗑]:**
   ```
   Click:
   • Slide out animation (300ms)
   • Item scompare
   • Altri items slide up per riempire spazio
   • Undo notification appare:
   
   ┌────────────────────────────────┐
   │ Item removed from cart         │
   │ [UNDO]                         │
   └────────────────────────────────┘
   
   Timer: 5s per undo
   Se timer scade: Rimozione permanente
   ```

3. **Save for Later ♡:**
   ```
   Click:
   • Item slide out from cart
   • Appare in "Saved Items" section sotto
   • Success message
   • Cart total si aggiorna
   ```

### Order Summary Panel

**Promo Code:**
```
PROMO CODE
[enter_code_______] [APPLY]

Stati:

1. Empty:
   [                ] [APPLY]

2. Typing:
   [SUMMER20________] [APPLY]
                       ↑ Attivo

3. Applied (Valid):
   [SUMMER20] ✓ -20% Applied
   [REMOVE]

4. Applied (Invalid):
   [INVALID123] ✗ Code not valid
   [TRY AGAIN]

Valid code animation:
• Input border diventa verde
• Checkmark appare
• Discount line appare in summary con slide-down
• Total si aggiorna con count-down animation
```

**Free Shipping Progress:**
```
✓ Free shipping on orders over $50

Current: $377.00

Progress bar:
[▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓░░]  $377/$50

Text: "You've qualified for free shipping! 🎉"

Se sotto $50:
[▓▓▓▓▓▓▓▓░░░░░░░░░░░░]  $27/$50

Text: "Add $23 more for free shipping"
```

**Checkout Button:**
```
┌─────────────────────────────────┐
│  [🔒 SECURE CHECKOUT]           │
│  Total: $478.24                 │
└─────────────────────────────────┘

Hover:
• Background gradient animation
• Glow effect aumenta
• Subtle scale up (102%)

Click:
• Button disabilitato temporaneamente
• Loading spinner
• Redirect a /checkout dopo 500ms
```

### Empty Cart State

```
┌────────────────────────────────────┐
│                                    │
│         🛒                         │
│                                    │
│    Your cart is empty              │
│                                    │
│    Start adding items to see       │
│    them here!                      │
│                                    │
│    [START SHOPPING]                │
│                                    │
│    ──────────────────              │
│                                    │
│    POPULAR PRODUCTS                │
│    [Grid di prodotti suggeriti]    │
│                                    │
└────────────────────────────────────┘
```

---

## 💳 FASE 6: CHECKOUT - Il Portale di Pagamento (2-5 minuti)

### URL: `/checkout`

### Layout Multi-Step

```
┌──────────────────────────────────────────────────────────┐
│  [🔒] NEUROMARKET SECURE CHECKOUT                        │
├──────────────────────────────────────────────────────────┤
│                                                           │
│  CHECKOUT PROGRESS                                        │
│  ①═══════▶ ②────────▶ ③────────▶ ✓                     │
│  Shipping   Payment    Review    Complete                │
│                                                           │
├────────────────────────────────┬──────────────────────────┤
│                                │                          │
│  STEP 1: SHIPPING              │  ORDER SUMMARY           │
│                                │                          │
│  CONTACT INFORMATION           │  3 items      $377.00   │
│  [email@example.com_____]      │  Shipping      $15.00   │
│                                │  Tax            $86.24   │
│  ☑ Email me order updates      │  ─────────────────────   │
│                                │  Total        $478.24   │
│  SHIPPING ADDRESS              │                          │
│  [First Name________]          │  ─────────────────────   │
│  [Last Name_________]          │                          │
│  [Address 1_________]          │  [IMG] Midnight Noir x1  │
│  [Address 2_________]          │  [IMG] Fresh Notes EDT x2│
│  [City______________]          │  [IMG] Citrus Splash x1  │
│  [Country___________▼]         │                          │
│  [ZIP Code__________]          │  [< BACK TO CART]       │
│  [Phone_____________]          │                          │
│                                │                          │
│  ☐ Save this address           │                          │
│                                │                          │
│  SHIPPING METHOD               │                          │
│  ○ Standard (5-7 days)  Free   │                          │
│  ● Express (2-3 days)   $15.00 │                          │
│  ○ Next Day            $29.00  │                          │
│                                │                          │
│  [CONTINUE TO PAYMENT →]       │                          │
│                                │                          │
└────────────────────────────────┴──────────────────────────┘
```

### Step 1: Shipping Details

**Form Validation in Real-Time:**

```
Email field:
[email@example.com_____]
                    ✓   ← Checkmark verde se valid
                    ✗   ← X rossa se invalid

Invalid state:
[invalid-email______]
 └─ ✗ Please enter a valid email
    Border diventa rosso

Valid state:
[john@example.com___]
 └─ ✓ Looks good!
    Border diventa verde
```

**Address Autocomplete:**
```
Address field con autocomplete:
[123 Main St________]
  ↓
┌──────────────────────────────┐
│ 123 Main Street, NYC, NY     │ ← Suggestions da API
│ 123 Main Street, LA, CA      │
│ 123 Main Ave, Boston, MA     │
└──────────────────────────────┘

Click su suggestion:
• Tutti i campi si auto-compilano
• Smooth animation (fields pulse)
• Validation immediata
```

**Shipping Method Selection:**
```
SHIPPING METHOD

○ Standard Shipping (5-7 business days)
  └─ FREE
  
● Express Shipping (2-3 business days)  ← Selected
  └─ $15.00
  └─ Estimated delivery: Jan 30
  