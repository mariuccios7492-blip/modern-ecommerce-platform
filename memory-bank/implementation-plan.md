# E-Commerce Platform Implementation Plan

**Project:** Modern E-Commerce Platform (Perfume Shop)  
**Stack:** Nuxt.js 3 + Medusa.js + Strapi + MeiliSearch  
**Target:** Full-stack immersive shopping experience  
**Last Updated:** January 27, 2025

---

## Table of Contents

- [Phase -1: Project Kickoff](#phase--1-project-kickoff)
  - [Project Timeline & Dependencies](#project-timeline--dependencies)
  - [Success Metrics & Scope](#success-metrics--scope)
  - [Team Roles & Responsibilities](#team-roles--responsibilities)
  - [Prerequisites Checklist](#prerequisites-checklist)
1. [Phase 0: Project Setup & Infrastructure](#phase-0-project-setup--infrastructure)
2. [Phase 1: Backend - Medusa.js E-Commerce Engine](#phase-1-backend---medusajs-e-commerce-engine)
3. [Phase 2: CMS - Strapi Setup](#phase-2-cms---strapi-setup)
4. [Phase 3: Frontend - Nuxt.js Foundation](#phase-3-frontend---nuxtjs-foundation)
5. [Phase 4: State Management & API Integration](#phase-4-state-management--api-integration)
6. [Phase 5: Search Implementation](#phase-5-search-implementation)
  - [Phase 5.5: Cross-System Integration](#phase-55-cross-system-integration)
7. [Phase 6: Homepage & Product Listing](#phase-6-homepage--product-listing)
8. [Phase 7: Product Detail Page](#phase-7-product-detail-page)
9. [Phase 8: Cart & Checkout Flow](#phase-8-cart--checkout-flow)
10. [Phase 9: User Authentication & Account](#phase-9-user-authentication--account)
11. [Phase 10: Payment Integration](#phase-10-payment-integration)
12. [Phase 11: Content Pages & Blog](#phase-11-content-pages--blog)
13. [Phase 12: Advanced Features](#phase-12-advanced-features)
14. [Phase 13: Performance Optimization](#phase-13-performance-optimization)
15. [Phase 14: SEO & Analytics](#phase-14-seo--analytics)
16. [Phase 15: Testing & Quality Assurance](#phase-15-testing--quality-assurance)
17. [Phase 16: Deployment & DevOps](#phase-16-deployment--devops)
18. [Project Timeline & Dependencies](#project-timeline--dependencies-1)

---

## Phase -1: Project Kickoff

**Duration:** 1 week | **Prerequisites:** Project approval, budget allocation, stakeholder sign-off**

Before any technical work begins, establish the project foundation, define success criteria, assemble the team, and plan the execution strategy.

---

### Project Timeline & Dependencies

#### Critical Path Overview

**Sequential Path (Must complete in order):**
```
Phase -1 (Kickoff) → Phase 0 (Infrastructure) → Phase 1 (Backend APIs) → Phase 4 (Integration) → Phase 7 (Product Pages) → Phase 8 (Checkout) → Phase 10 (Payments) → Launch
```

#### Parallel Work Opportunities

**Week 1-2: Foundation Setup (Parallel)**
- **Track A**: Phase 0 (Infrastructure) - DevOps Engineer
- **Track B**: Phase 1 (Medusa Backend) - Backend Developer  
- **Track C**: Phase 2 (Strapi CMS) - Backend/Content Developer
- **Track D**: Design System & Mockups - Designer (blocks Phase 3)

**Week 3-6: Frontend & Integration (Parallel)**
- **Track A**: Phase 3 (Nuxt Setup) → Phase 4 (State Management) - Frontend Developer
- **Track B**: Phase 5 (Search) → Phase 6 (Homepage) - Frontend Developer
- **Track C**: Phase 1 + Phase 10 (Backend + Payments) - Backend Developer

**Week 7-12: Core Features (Parallel)**
- **Track A**: Phase 7 (Product Pages) → Phase 9 (Auth) - Frontend Developer
- **Track B**: Phase 8 (Checkout) - Frontend + Backend Dev
- **Track C**: Phase 11 (Content Pages) - Frontend + Content Creator

**Week 13-16: Advanced Features & Polish (Parallel)**
- **Track A**: Phase 12 (Advanced Features) - Frontend Developer
- **Track B**: Phase 13 (Performance) → Phase 14 (SEO) - Full Stack
- **Track C**: Phase 15 (Testing) → Phase 16 (Deployment) - All Team

#### Phase Dependency Matrix

| Phase | Depends On | Can Run Parallel With | Blocks |
|-------|------------|---------------------|--------|
| -1 (Kickoff) | - | - | All phases |
| 0 (Infrastructure) | -1 | 1, 2, 3 (setup only) | 1, 2, 3 |
| 1 (Medusa) | 0, -1 | 2, 3.1-3.3 | 4, 7, 8 |
| 2 (Strapi) | 0, -1 | 1, 3.1-3.3 | 11 |
| 3 (Nuxt) | 0, -1, Designer | 1, 2 | 4, 5, 6, 7 |
| 4 (State) | 1, 3 | 5 | 7, 8, 9 |
| 5 (Search) | 1, 3 | 4, 6 | - |
| 6 (Homepage) | 3, 4 | 5 | 7 |
| 7 (Product) | 4, 6, 1 | 9 | 8 |
| 8 (Checkout) | 4, 7 | 9 | 10 |
| 9 (Auth) | 4 | 8 | - |
| 10 (Payments) | 1, 8 | 11 | - |
| 11 (Content) | 2, 3 | 10 | - |
| 12 (Advanced) | 7, 8, 9 | 13 | - |
| 13 (Performance) | All phases | 14, 15 | 16 |
| 14 (SEO) | All phases | 13, 15 | 16 |
| 15 (Testing) | All phases | 13, 14 | 16 |
| 16 (Deploy) | 13, 14, 15 | - | Launch |

#### Estimated Timeline by Sprint

- **Sprint 1-2 (Weeks 1-4)**: Phases -1, 0, 1, 2, 3 (Foundation & Setup)
- **Sprint 3-5 (Weeks 5-10)**: Phases 4, 5, 6 (Core Frontend & Features)
- **Sprint 6-8 (Weeks 11-16)**: Phases 7, 8, 9, 10 (Commerce Features)
- **Sprint 9-10 (Weeks 17-20)**: Phases 10, 11, 12 (Content & Advanced)
- **Sprint 11-12 (Weeks 21-24)**: Phases 13, 14, 15, 16 (Polish, Testing, Launch)

**Total Estimated Time:** 16-24 weeks with team of 3-4 developers

---

### Step -1.1: Define Success Metrics & Scope

**Instructions:**
- Create success criteria document (`docs/success-metrics.md`) with:

**Minimum Viable Product (MVP) Requirements:**
- ✅ 20-50 products across 3 main categories (Parfum, EDT, EDC)
- ✅ Full shopping cart and checkout flow
- ✅ Stripe payment integration
- ✅ User authentication and account management
- ✅ Basic search functionality
- ✅ Product detail pages with images, pricing, variants
- ✅ Order management for customers and admin
- ✅ Email notifications (order confirmations)
- ✅ Responsive mobile design
- ✅ SSL and basic security

**Technical Performance Targets:**
- Page load time: < 2 seconds (LCP)
- Lighthouse score: > 90 (Performance, Accessibility, SEO)
- Uptime target: 99.5% (allowed downtime: ~3.5 hours/month)
- Error rate: < 1%
- API response time: < 500ms (95th percentile)
- Core Web Vitals: All in "Good" range

**Business Success Criteria (Post-Launch):**
- Revenue: $X in first month
- Conversion rate: > 2%
- Average order value: > $150
- Customer acquisition: X new customers/month
- Cart abandonment: < 60%
- Customer satisfaction: > 4.5/5 average rating

**Launch Blockers (Must-Have Before Going Live):**
- [ ] Payment processing works flawlessly
- [ ] No critical security vulnerabilities
- [ ] At least 20 products with complete data
- [ ] Email notifications functional
- [ ] Mobile responsive on all key pages
- [ ] GDPR compliance (cookie consent, privacy policy)
- [ ] SSL certificate active
- [ ] Backup system configured

**Post-Launch Enhancement Features (Phase 2):**
- Multi-language support beyond English
- Advanced analytics and reporting
- Loyalty program
- Abandoned cart recovery automation
- Advanced product recommendations
- Social login (Google, GitHub)

**Validation Test:**
- ✅ Stakeholders sign off on MVP scope
- ✅ Timeline approved with realistic buffer
- ✅ Budget approved for development + 3 months hosting
- ✅ Success metrics documented and agreed upon
- ✅ Launch date target set: [MM/DD/YYYY]

---

### Step -1.2: Team Roles & Responsibilities

**Instructions:**
- Define team structure and document in `docs/team-roles.md`:

**Core Team Members (Recommended):**

1. **Project Lead / Product Manager** (1 person)
   - Overall coordination and timeline management
   - Stakeholder communication
   - Feature prioritization decisions
   - Sprint planning and retrospectives

2. **Backend Developer(s)** (1-2 people)
   - Medusa.js setup and customization
   - Strapi CMS configuration
   - Database design and optimization
   - API development and integration
   - Payment gateway setup (Stripe)

3. **Frontend Developer(s)** (1-2 people)
   - Nuxt.js application development
   - Component library creation
   - State management (Pinia stores)
   - UI/UX implementation
   - Performance optimization

4. **DevOps Engineer** (1 person, part-time acceptable)
   - Infrastructure setup (Docker, cloud)
   - CI/CD pipeline configuration
   - Monitoring and logging setup
   - Deployment procedures
   - Backup and disaster recovery

5. **UI/UX Designer** (1 person, part-time acceptable)
   - Design system creation
   - Mockups and wireframes
   - Component specifications
   - Brand guidelines
   - Asset creation (images, icons)

6. **QA/Testing** (1 person, part-time or contractor)
   - Test strategy and planning
   - Manual testing execution
   - Test automation setup
   - Bug tracking and regression testing
   - Cross-browser and device testing

7. **Content Creator / Copywriter** (1 person, part-time)
   - Product descriptions and metadata
   - Blog content creation
   - Help center content
   - Legal page content (with legal review)
   - Email templates

**Decision-Making Authority:**
- **Project Lead**: Feature scope, timeline adjustments
- **Backend Dev**: Technical architecture decisions
- **Frontend Dev**: UI/UX implementation decisions
- **DevOps**: Infrastructure and deployment decisions
- **All team**: Code review, technical design review

**Communication Protocols:**
- Daily standup: 15 minutes (daily at 10 AM)
- Weekly planning: 1 hour (Monday morning)
- Sprint review: 2 hours every 2 weeks
- Ad-hoc: Slack for quick questions
- Documentation: Confluence/Notion for decisions

**Validation Test:**
- ✅ All team members acknowledge their responsibilities
- ✅ Communication tools set up (Slack, project management)
- ✅ Escalation paths defined for blockers
- ✅ Team calendar created with recurring meetings
- ✅ Onboarding completed for all team members

---

### Step -1.3: Prerequisites Checklist

**Instructions:**
- Complete skills assessment and account setup:

**Skills Verification Required:**

**All Developers:**
- [ ] TypeScript proficiency (intermediate+)
- [ ] Git/GitHub workflow knowledge
- [ ] Docker basic understanding

**Backend Developer:**
- [ ] Node.js/Express experience
- [ ] PostgreSQL and SQL proficiency
- [ ] REST API design knowledge
- [ ] Experience with e-commerce platforms (preferred)

**Frontend Developer:**
- [ ] Vue 3 and Composition API proficiency
- [ ] Nuxt.js experience (or strong willingness to learn)
- [ ] Tailwind CSS familiarity
- [ ] Responsive design principles

**DevOps Engineer:**
- [ ] Docker and container orchestration
- [ ] Cloud provider experience (AWS/GCP/DigitalOcean)
- [ ] CI/CD pipeline setup (GitHub Actions preferred)
- [ ] Server monitoring and logging

**External Accounts Needed:**

**Week 1 (Before Coding Starts):**
- [ ] **Stripe Account**: Business account created, test keys obtained
- [ ] **Domain**: Domain purchased, DNS configured
- [ ] **Email Service**: SendGrid/Mailgun account with verified domain
- [ ] **Cloud Provider**: DigitalOcean/AWS account with billing set up
- [ ] **Git Repository**: GitHub organization created, team added
- [ ] **Monitoring**: Sentry account created, DSN obtained
- [ ] **CDN**: Cloudflare account created

**Week 2:**
- [ ] **Analytics**: Google Analytics 4 property created
- [ ] **Search Console**: Google Search Console verified
- [ ] **SSL**: Let's Encrypt ready (or commercial cert)
- [ ] **Webhook Testing**: Ngrok account for local testing

**Week 3+:**
- [ ] **Social Media**: Brand accounts created (Instagram, Facebook)
- [ ] **Status Page**: Uptime Kuma or status page service
- [ ] **Backup Storage**: S3-compatible storage configured

**Access Documentation:**
- Create `docs/accounts-access.md` with:
  - Account holder for each service
  - Login credentials (stored securely, password manager)
  - Purpose of each account
  - Renewal dates for paid services
  - Team member access levels

**Validation Test:**
- ✅ All team members can access required accounts
- ✅ Test API calls work with credentials
- ✅ SSH access to servers configured
- ✅ Domain DNS is configured correctly
- ✅ Stripe test mode verified with test card
- ✅ All credentials stored in password manager
- ✅ Billing alerts configured to prevent overage

---

## Phase 0: Project Setup & Infrastructure

**Duration:** 1 week | **Can Run in Parallel With:** Design phase, content planning

### Step 0.1: Initialize Development Environment

**Instructions:**
- Install Node.js version 20.11.0 LTS on your development machine
- Install pnpm version 8.15.0 globally: `npm install -g pnpm@8.15.0`
- Install Docker Desktop version 24.0.7 for containerization
- Install Git for version control
- Set up a code editor (VS Code recommended) with extensions:
  - TypeScript (built-in)
  - Vue Language Features (Volar)
  - Tailwind CSS IntelliSense
  - ESLint
  - Prettier
  - GitLens

**Exact Technology Versions (Document in `docs/technology-versions.md`):**

```markdown
## Technology Stack Versions

**Core Framework:**
- Node.js: 20.11.0 LTS
- pnpm: 8.15.0
- TypeScript: 5.3.3

**Frontend Stack:**
- Nuxt: 3.10.0
- Vue: 3.4.15 (via Nuxt)
- Pinia: 2.1.7
- @nuxtjs/tailwindcss: 6.11.0
- Tailwind CSS: 3.4.1
- @nuxt/image: 1.3.0
- GSAP: 3.12.5

**Backend Stack:**
- Medusa: 2.0.0 (latest stable v2)
- Strapi: 4.17.0
- PostgreSQL: 15.5
- Redis: 7.2.4

**Search & Data:**
- MeiliSearch: 1.6.0
- @medusajs/medusa-plugin-meilisearch: 2.0.0

**Payment:**
- @stripe/stripe-js: 2.4.0
- @medusajs/medusa-payment-stripe: 2.0.0

**Testing:**
- Vitest: 1.2.1
- @nuxt/test-utils: 3.10.0
- Playwright: 1.41.0

**DevOps:**
- Docker: 24.0.7
- Docker Compose: 2.24.0
```

**Version Locking Policy:**
- Use exact versions (no `^` or `~`) in all `package.json` files
- Security patches allowed with team approval
- Major version upgrades require testing sprint

**Validation Test:**
- Run `node --version` and verify it shows v20.11.0
- Run `pnpm --version` and confirm 8.15.0
- Run `docker --version` and verify Docker 24.0.7
- Run `git --version` to confirm Git installation
- Create `docs/technology-versions.md` with version documentation
- Verify all team members have identical versions

### Step 0.2: Create Project Repository

**Instructions:**
- Create a new Git repository with a clear name (e.g., `neuromarket-ecommerce`)
- Initialize with a README.md explaining the project
- Create a `.gitignore` file that excludes `node_modules/`, `.env` files, and build artifacts
- Set up branch protection rules for the main branch requiring pull requests

**Validation Test:**
- Clone the repository to a new location
- Verify `.gitignore` is working by creating a `node_modules` folder and confirming it's not tracked
- Attempt to push directly to main and confirm it's blocked

### Step 0.3: Create Docker Compose Infrastructure

**Instructions:**
- Create a `docker-compose.yml` file in the project root
- Define services for PostgreSQL (version 15+), Redis (version 7+), and MeiliSearch
- Configure PostgreSQL with database name `ecommerce_db`, user `medusa_user`, and a secure password
- Set up persistent volumes for all database services
- Configure network bridge for inter-service communication
- Add health checks for each service

**Validation Test:**
- Run `docker-compose up -d` to start all services
- Run `docker ps` and verify all containers are running and healthy
- Connect to PostgreSQL using `psql` and verify the database exists
- Access MeiliSearch admin UI at `http://localhost:7700`
- Connect to Redis using `redis-cli` and run `PING` command

### Step 0.4: Set Up Environment Variables

**Instructions:**
- Create a `.env.example` file with all required environment variables as placeholders
- Include variables for database connections, API keys, JWT secrets, and service URLs
- Create a local `.env` file based on `.env.example` with actual development values
- Document each environment variable's purpose in a separate `ENV_VARIABLES.md` file
- Ensure `.env` is in `.gitignore`

**Validation Test:**
- Verify `.env.example` is tracked in Git
- Verify `.env` is NOT tracked in Git
- Attempt to start services and confirm they read from `.env` correctly
- Check that changing a value in `.env` affects service behavior

### Step 0.5: Create Project Structure

**Instructions:**
- Create a monorepo structure with three main directories: `frontend/`, `backend/`, and `cms/`
- Inside `frontend/`, prepare for Nuxt.js structure
- Inside `backend/`, prepare for Medusa.js setup
- Inside `cms/`, prepare for Strapi installation
- Create a `docs/` folder for documentation
- Create a `scripts/` folder for utility scripts

**Validation Test:**
- Verify folder structure matches the plan
- Create a test file in each directory and ensure it's accessible
- Run `tree` command (or equivalent) to visualize structure

### Step 0.7: Set Up Third-Party Services

**Instructions:**
- Configure external service accounts BEFORE starting development work

**Week 1 Services (Critical - Set up immediately):**

1. **Stripe Account Setup:**
   - Create Stripe business account at https://dashboard.stripe.com/register
   - Complete business verification (name, address, tax ID if applicable)
   - Navigate to Developers → API keys
   - Get test publishable key (starts with `pk_test_`)
   - Get test secret key (starts with `sk_test_`)
   - Add webhook endpoint for local testing: https://webhook.site/unique-id
   - Test with test card: 4242 4242 4242 4242
   - Document credentials in `docs/accounts-access.md`

2. **Domain & DNS Configuration:**
   - Purchase domain through registrar (GoDaddy, Namecheap, Google Domains)
   - Configure basic DNS records:
     - A record: `@` → Cloud provider IP (staging)
     - CNAME record: `www` → `@`
     - TXT record: Email verification for domain emails
   - Save domain registrar credentials securely
   - Document domain renewal date

3. **Email Service Provider:**
   - Sign up for SendGrid or Mailgun
   - Verify sending domain:
     - Add DNS records (SPF, DKIM)
     - Complete domain verification
   - Create API key for sending emails
   - Set up domain authentication
   - Test sending capability with test email
   - Document API key in environment variables

4. **Cloud Provider Setup:**
   - Create account on chosen provider (DigitalOcean recommended for simplicity):
     - DigitalOcean: https://m.do.co/c/[your-code]
     - AWS: https://aws.amazon.com
     - GCP: https://cloud.google.com
   - Set up billing:
     - Add payment method
     - Set spending alerts ($50/month for staging, $200/month for production)
     - Configure billing notifications
   - Create initial project/resource group
   - Generate SSH key pair for server access
   - Document server access credentials

5. **Git Repository Setup:**
   - Create GitHub organization (or use existing)
   - Invite all team members
   - Set up branch protection rules for main branch
   - Create initial project structure with README
   - Document repository access

6. **Monitoring Account:**
   - Create Sentry account (error tracking): https://sentry.io
   - Create new project for backend, frontend, and CMS
   - Get DSN (Data Source Name) for each project
   - Configure environment (development, staging, production)
   - Document Sentry DSNs in environment variables

7. **CDN Setup:**
   - Create Cloudflare account: https://dash.cloudflare.com/sign-up
   - Add domain to Cloudflare
   - Configure DNS through Cloudflare
   - Enable SSL/TLS with automatic certificate
   - Document Cloudflare API key and zone ID

**Week 2 Services (Secondary - Set up during Phase 0):**

8. **Analytics Setup:**
   - Create Google Analytics 4 property: https://analytics.google.com
   - Get Measurement ID (format: G-XXXXXXXXXX)
   - Configure data stream for web platform
   - Enable enhanced e-commerce
   - Document measurement ID

9. **Search Console:**
   - Set up Google Search Console: https://search.google.com/search-console
   - Verify domain ownership (DNS TXT record method)
   - Submit sitemap (to be created later)
   - Document verification status

10. **Webhook Testing Tool:**
    - Set up Ngrok account for local webhook testing: https://ngrok.com
    - Install Ngrok CLI locally
    - Create auth token
    - Test tunnel to local Medusa webhook endpoints
    - Document Ngrok token

**Week 3+ Services (As Needed):**

11. **Social Media Accounts** (if part of strategy):
    - Create brand Instagram account
    - Create brand Facebook page
    - Link to website in bio/description
    - Document account credentials

12. **Status Page:**
    - Set up Uptime Kuma (self-hosted) or status page service
    - Configure monitors for key endpoints
    - Document status page URL

**Service Credential Management:**
- Create `docs/accounts-access.md`:
  ```markdown
  # Third-Party Service Access
  
  ## Stripe
  - Account Type: [Test / Live]
  - Account Holder: [Name]
  - Publishable Key: pk_test_...
  - Secret Key: [stored in password manager]
  
  ## Cloud Provider (DigitalOcean)
  - Account: [email]
  - Access Token: [stored in password manager]
  
  [Continue for all services]
  ```
- Use password manager (1Password, LastPass, Bitwarden)
- Share access with team members securely
- Set up 2FA on all accounts
- Review and update credentials monthly

**Validation Test:**
- ✅ All Week 1 services are set up and credentials documented
- ✅ Test API calls to each service work successfully
- ✅ Stripe test card transaction works in test mode
- ✅ Email service can send test emails
- ✅ Cloud provider API tokens are valid
- ✅ SSH access to staging server works
- ✅ Sentry account shows test errors correctly
- ✅ All credentials stored in password manager
- ✅ Billing alerts configured on all paid services
- ✅ Team members have appropriate access levels
- ✅ 2FA enabled on critical accounts (Stripe, cloud provider, domain registrar)

---

## Phase 1: Backend - Medusa.js E-Commerce Engine

**Duration:** 2 weeks | **Can Run in Parallel With:** Phase 2 (Strapi), Phase 3.1-3.3 (Nuxt initialization)

### Step 1.1: Initialize Medusa.js Project

**Instructions:**
- Navigate to the `backend/` directory
- Install Medusa CLI globally using pnpm
- Run Medusa create command to initialize a new project with TypeScript
- Configure Medusa to use the PostgreSQL database from Docker Compose
- Configure Medusa to use the Redis instance from Docker Compose
- Set the admin panel port to 7001 and storefront API port to 9000

**Validation Test:**
- Run `pnpm run dev` in the backend directory
- Access Medusa Admin at `http://localhost:7001`
- Verify the admin login page loads
- Check logs for successful database connection
- Confirm Redis connection in logs

### Step 1.2: Configure Medusa Database

**Instructions:**
- Run Medusa migrations to create the base schema in PostgreSQL
- Seed the database with initial data (regions, currencies, sample products)
- Verify all tables are created correctly
- Create a test admin user through the CLI
- Document the database schema in `docs/database-schema.md`

**Validation Test:**
- Connect to PostgreSQL and run `\dt` to list all tables
- Verify key tables exist: `product`, `cart`, `order`, `customer`, `region`
- Log into Medusa Admin with the test admin user
- Check that seeded data appears in the admin panel
- Create a test product through the admin and verify it's in the database

### Step 1.3: Set Up Medusa Plugins - Payment

**Instructions:**
- Install the official Stripe payment plugin for Medusa
- Configure Stripe plugin with test API keys in `.env`
- Enable Stripe in the Medusa configuration file
- Set up webhook endpoints for Stripe payment events
- Configure payment methods for at least two regions (US, EU)

**Validation Test:**
- Restart Medusa server and check logs for Stripe plugin initialization
- Navigate to Settings > Payment Providers in Medusa Admin
- Verify Stripe appears as an available payment provider
- Create a test order through Medusa Admin and select Stripe payment
- Use Stripe test cards to simulate a payment

### Step 1.4: Set Up Medusa Plugins - Fulfillment

**Instructions:**
- Install a fulfillment plugin (e.g., manual fulfillment or Shippo)
- Configure shipping options (Standard, Express, Next Day)
- Set up shipping profiles for different product types
- Configure shipping rates based on regions
- Create fulfillment providers in Medusa configuration

**Validation Test:**
- Check Medusa Admin Settings > Fulfillment
- Verify shipping options appear correctly
- Create a test order and confirm shipping options are available
- Calculate shipping for different addresses and verify rates
- Test fulfillment workflow from order creation to shipping

### Step 1.5: Set Up Medusa Plugins - MeiliSearch

**Instructions:**
- Install the official MeiliSearch plugin for Medusa
- Configure the plugin to connect to the MeiliSearch container
- Set up product indexing with all required fields (title, description, price, categories, tags)
- Configure faceted search attributes (category, price, brand, rating)
- Set up sortable attributes (price, created_at, updated_at)
- Enable typo tolerance and synonym support

**Validation Test:**
- Restart Medusa and verify MeiliSearch connection in logs
- Check MeiliSearch admin UI for the products index
- Add a product in Medusa Admin and verify it appears in MeiliSearch within seconds
- Perform a search query through MeiliSearch UI
- Test typo tolerance by searching with intentional misspellings

### Step 1.6: Configure Product Categories and Collections

**Instructions:**
- Create product categories in Medusa Admin: Parfum, EDT (Eau de Toilette), EDC (Eau de Cologne)
- Set up sub-categories under each main category (Men, Women, Unisex for Parfum; Woody, Fresh, Citrus for EDT; Summer, Winter for EDC)
- Create product collections (New Arrivals, Best Sellers, Sale, Sustainable, Gift Guide)
- Configure category metadata for SEO
- Set up category images and banners

**Validation Test:**
- Navigate to Products > Categories in Medusa Admin
- Verify all categories and sub-categories are created
- Assign test products to categories
- View categories through the API at `http://localhost:9000/store/product-categories`
- Verify category hierarchy is correct

### Step 1.7: Create Sample Product Data

**Instructions:**
- Create at least 20 realistic perfume products in Medusa Admin following the data schema defined in Step 1.7.5
- Each product should have: title, description, multiple variants (volumes: 10ml, 30ml, 50ml, 100ml), images, pricing, inventory
- Add product variants for different concentrations (Parfum, EDT, EDC) where applicable
- Set up product options (Volume, Concentration)
- Add product metadata: scent notes (top, middle, base), longevity, sillage, season suitability
- Assign products to appropriate categories and collections

**Validation Test:**
- Verify all 20 products appear in Medusa Admin product list
- Check that each product has at least 2 variants
- View individual product through API: `http://localhost:9000/store/products/:id`
- Verify product data includes all fields (images, variants, options, metadata)
- Confirm products appear in their assigned categories

### Step 1.7.5: Define Product Data Schema

**Instructions:**
- Document complete product data structure and create `docs/data-schemas.md`:

**Example Product: "Midnight Noir Eau de Parfum"**

```
Product Structure:
- Title: "Midnight Noir Eau de Parfum" (SEO-optimized, 60 characters max)
- Handle/Slug: "midnight-noir-edp" (URL-friendly, lowercase with hyphens)
- Description (500-800 words, rich text):
  * Brand story paragraph (2-3 sentences)
  * Detailed scent profile with storytelling
  * Usage recommendations (time of day, season, occasion)
  * Key features highlighting (longevity, projection, uniqueness)
  * Composition highlights
  
- Short Description (150 characters, plain text):
  "A dark, sophisticated blend of black pepper, iris, and vanilla. Perfect for evening wear in fall and winter."
  
- Categories: ["Parfum", "Men's Fragrances", "Woody Fragrances"]
- Collections: ["New Arrivals", "Fall 2025", "Best Sellers"]
- Tags: ["woody", "spicy", "evening wear", "longlasting", "luxury", "masculine"]
- Brand: "NeuroBrand" (create brand entity)

- Base Price: $189.00 (for smallest variant)
- Compare at Price: $210.00 (optional, for "sale" display)
- SKU Pattern: "MN-EDP-{volume}" (e.g., MN-EDP-50ml)
- Barcode: EAN-13 format (optional)
- Product Type: Simple or Configurable

Product Variants Structure:
Each variant represents a different size (volume):
1. 10ml EDP Travel Size:
   - SKU: MN-EDP-10ml
   - Price: $45.00
   - Inventory: 50 units
   - Weight: 0.05 kg
   - Dimensions: 6cm x 3cm x 3cm
   - Requires shipping: Yes
   - Track inventory: Yes
   
2. 30ml EDP Travel:
   - SKU: MN-EDP-30ml
   - Price: $89.00
   - Inventory: 100 units
   - Weight: 0.12 kg
   - Dimensions: 8cm x 4cm x 4cm

3. 50ml EDP Standard:
   - SKU: MN-EDP-50ml
   - Price: $149.00
   - Inventory: 150 units
   - Weight: 0.18 kg
   - Dimensions: 10cm x 5cm x 5cm

4. 100ml EDP Large:
   - SKU: MN-EDP-100ml
   - Price: $189.00
   - Inventory: 200 units
   - Weight: 0.35 kg
   - Dimensions: 12cm x 6cm x 6cm

Product Images (Minimum 5 per product):
1. Hero Shot (Primary):
   - Clean white background
   - Product centered
   - 2000x2000px (square)
   - Format: WebP + JPEG fallback
   - Alt text: "Midnight Noir Eau de Parfum - 100ml bottle on white background"
   
2. Lifestyle Shot:
   - Product in use context
   - 1600x1200px (4:3)
   - Alt text: "Midnight Noir EDP being applied - lifestyle"

3. Close-Up Detail:
   - Cap, atomizer detail
   - 1200x1200px
   - Alt text: "Midnight Noir bottle cap detail - elegant black finish"

4. Packaging Shot:
   - Brand box/container
   - 1600x1200px
   - Alt text: "Midnight Noir EDP in elegant black gift box"

5. Size Comparison:
   - Multiple sizes shown together
   - 1600x1000px
   - Alt text: "Midnight Noir EDP available in four sizes: 10ml, 30ml, 50ml, 100ml"

Product Options:
Option Name: "Volume"
- Type: Text
- Required: Yes
- Values: ["10ml", "30ml", "50ml", "100ml"]

Option Name: "Concentration" (if product exists in multiple concentrations)
- Type: Text
- Required: Yes
- Values: ["Parfum", "EDP", "EDT", "EDC"]

Custom Metadata (Medusa Custom Fields):
Store these in Medusa product metadata field:

```json
{
  "concentration": "20-25%",
  "concentration_type": "Parfum",
  "alcohol_percentage": "60-70%",
  "made_in": "France",
  "scent_family": "Woody Oriental",
  
  "scent_notes": {
    "top": ["bergamot", "black pepper", "cardamom", "pink pepper"],
    "heart": ["lavender", "iris", "geranium", "orris root"],
    "base": ["vanilla bourbon", "sandalwood", "patchouli", "amber"]
  },
  
  "performance": {
    "longevity": "8-12 hours",
    "projection": "Strong (2-3 feet)",
    "sillage": "Long-lasting trail",
    "season_suitability": ["Fall", "Winter"],
    "time_of_day": ["Evening", "Night"]
  },
  
  "occasion": ["Special Events", "Date Night", "Formal", "Intimate"],
  "target_audience": ["Men", "Unisex"],
  "bottle_info": {
    "material": "Glass",
    "color": "Deep Black",
    "closure": "Magnetic Cap",
    "atomizer": "Premium Spray"
  },
  
  "brand_info": {
    "house": "NeuroPerfumes",
    "perfumer": "Master Perfumer Name",
    "year_launched": "2024",
    "series": "Noir Collection"
  },
  
  "seo": {
    "keywords": ["woody perfume", "spicy fragrance", "men's luxury scent", "long lasting parfum"],
    "meta_description": "Discover Midnight Noir - a sophisticated woody oriental fragrance with notes of black pepper, iris, and vanilla. Perfect for evening wear. Free shipping available."
  }
}
```

**Product Creation Template Document:**
Create `docs/product-template.md` with fillable form for content creator:

```markdown
# Product Creation Template

Product Name: [ ]
Handle/Slug: [ ]
Short Description: [150 characters max]
Full Description: [ ]
Brand: [ ]

Categories: [Checkboxes: Parfum, EDT, EDC, Men's, Women's, Unisex, etc.]
Collections: [Checkboxes: New Arrivals, Best Sellers, Sale, etc.]
Tags: [Free text, comma-separated]

Images Needed:
- [ ] Hero shot
- [ ] Lifestyle shot  
- [ ] Detail shot
- [ ] Packaging shot
- [ ] Size comparison

Variant 1: [10ml] - Price: [ ] - Inventory: [ ]
Variant 2: [30ml] - Price: [ ] - Inventory: [ ]
Variant 3: [50ml] - Price: [ ] - Inventory: [ ]
Variant 4: [100ml] - Price: [ ] - Inventory: [ ]

Top Notes: [ ]
Heart Notes: [ ]
Base Notes: [ ]

Longevity: [ ]
Projection: [ ]
Season: [ ]
Occasion: [ ]
```

**Sample Product Collection (Create 20 Products):**

Create a diverse mix:
- **5 Parfum products** (high concentration, $150-$250)
- **8 EDT products** (Eau de Toilette, $80-$180)
- **4 EDC products** (Eau de Cologne, $40-$120)
- **3 Limited Editions** (higher price point, $200-$300)

Include variety in:
- Scents: Woody, Fresh, Floral, Spicy, Oriental
- Audience: Men's, Women's, Unisex
- Price ranges: Budget ($40-$80), Mid ($80-$150), Premium ($150+)

**Validation Test:**
- ✅ Product schema documented in `docs/data-schemas.md`
- ✅ Product template document created
- ✅ Content creator trained on template
- ✅ First 3 complete sample products created using template
- ✅ All product fields populate correctly in Medusa Admin
- ✅ Images uploaded and linked to products
- ✅ Variants created with correct pricing
- ✅ Metadata stored in proper format
- ✅ Products fetchable via Medusa API
- ✅ Designer approves product data structure

### Step 1.8: Configure Regions and Currencies

**Instructions:**
- Create regions in Medusa Admin: North America (USD), Europe (EUR), Asia (JPY)
- Configure tax rates for each region (e.g., 22% VAT for EU)
- Set up default region as North America
- Configure currency formatting and symbol positions
- Enable multi-currency support in Medusa configuration
- Set up automatic currency conversion rates (or use fixed rates)

**Validation Test:**
- Check Settings > Regions in Medusa Admin
- Verify all regions are configured with correct currencies
- Create test orders in different regions and verify currency displays correctly
- Check that tax calculations are accurate for each region
- View store configuration through API and confirm regions are exposed

### Step 1.9: Set Up Medusa API Documentation

**Instructions:**
- Review Medusa's built-in Swagger/OpenAPI documentation
- Access API documentation at Medusa's docs endpoint
- Test all critical API endpoints using Postman or similar tool
- Document custom endpoints you plan to add
- Create a `docs/api-endpoints.md` file listing all available endpoints

**Validation Test:**
- Navigate to Medusa API docs in browser
- Test GET request to `/store/products` and verify response
- Test POST request to `/store/carts` and create a test cart
- Test authenticated endpoints with admin token
- Verify error responses for invalid requests

### Step 1.10: Configure Medusa Admin Customization

**Instructions:**
- Customize Medusa Admin branding (logo, colors, name)
- Set up admin user roles (Admin, Manager, Support)
- Configure admin permissions for each role
- Add custom fields to product admin view (scent notes, season)
- Set up admin dashboard widgets for key metrics

**Validation Test:**
- Log into Medusa Admin and verify custom branding appears
- Create users with different roles
- Test permissions by logging in with different roles
- Verify custom fields appear in product edit form
- Check dashboard displays relevant e-commerce metrics

---

## Phase 2: CMS - Strapi Setup

### Step 2.1: Initialize Strapi Project

**Instructions:**
- Navigate to the `cms/` directory
- Install Strapi using the quickstart command with TypeScript template
- Configure Strapi to use the same PostgreSQL database (different schema or database)
- Set Strapi admin port to 1337
- Complete the admin user setup process

**Validation Test:**
- Run `pnpm run develop` in the cms directory
- Access Strapi Admin at `http://localhost:1337/admin`
- Log in with admin credentials
- Verify database connection in Strapi logs
- Check PostgreSQL for Strapi-specific tables

### Step 2.2: Create Content Types - Blog

**Instructions:**
- Create a "Blog Post" collection type in Strapi Content-Type Builder
- Add fields: title (text), slug (UID), content (rich text), excerpt (text), author (relation to author), published_at (datetime), featured_image (media), tags (relation to tags), seo_title (text), seo_description (text)
- Create "Author" collection type with fields: name, bio, avatar, social_links
- Create "Tag" collection type with fields: name, slug, description
- Enable draft/publish system for blog posts

**Validation Test:**
- Verify all content types appear in Strapi Content Manager
- Create a test blog post with all fields filled
- Create an author and assign to the blog post
- Create tags and assign to the blog post
- Publish the blog post and verify status changes

### Step 2.3: Create Content Types - Static Pages

**Instructions:**
- Create a "Page" collection type for static pages (About, Contact, Help Center)
- Add fields: title, slug, content (rich text with components), seo_title, seo_description, published_at
- Create reusable components: Hero Section, Feature Grid, Image+Text Block, CTA Section, FAQ Item
- Allow dynamic zones for flexible page layouts
- Set up page templates for common layouts

**Validation Test:**
- Create test pages for About, Contact, and Help
- Use different components in each page's dynamic zone
- Preview pages to verify component rendering
- Verify slug generation is working correctly
- Check that SEO fields are saved properly

### Step 2.4: Configure Media Library

**Instructions:**
- Configure Strapi media library settings
- Set up image optimization settings (responsive formats, quality)
- Create media folders: Blog Images, Product Lifestyle, Brand Assets
- Set upload size limits and allowed file types
- Configure CDN provider (local storage initially, move to S3-compatible later)

**Validation Test:**
- Upload test images to media library
- Verify images are stored in the correct location
- Check that different sizes/formats are generated automatically
- View image URLs and confirm they're accessible
- Test uploading various file types (images, PDFs)

### Step 2.5: Set Up Internationalization (i18n)

**Instructions:**
- Install and enable Strapi i18n plugin
- Configure supported locales: English (default), Italian, Japanese
- Enable i18n for Blog Post and Page content types
- Set up locale-specific content for test pages
- Configure default locale fallback behavior

**Validation Test:**
- Create a blog post in English
- Add Italian and Japanese translations for the same post
- Verify each locale shows appropriate content
- Test API endpoints with locale parameter: `?locale=it`
- Verify fallback to default locale when translation doesn't exist

### Step 2.6: Configure Strapi API Permissions

**Instructions:**
- Navigate to Settings > Users & Permissions Plugin > Roles
- Configure Public role to allow: find/findOne for blog posts, pages, authors, tags (published only)
- Configure Authenticated role with additional permissions
- Disable create/update/delete for public role
- Set up API token authentication for server-to-server communication

**Validation Test:**
- Make an unauthenticated API call to `/api/blog-posts` and verify it returns published posts
- Try to access draft posts without authentication and verify it's denied
- Create an API token and test authenticated requests
- Attempt unauthorized actions and confirm they're blocked
- Check that unpublished content is not accessible publicly

### Step 2.7: Create Newsletter Subscription Type

**Instructions:**
- Create "Newsletter Subscription" collection type
- Add fields: email (email, unique), subscribed_at (datetime), source (text), tags (array), active (boolean)
- Set up email validation
- Create API endpoint for newsletter signup
- Configure double opt-in workflow (optional for MVP)

**Validation Test:**
- Create a test subscription through Strapi Admin
- Verify email uniqueness constraint works
- Test API endpoint: POST to `/api/newsletter-subscriptions`
- Attempt duplicate subscription and verify error handling
- Check that subscription date is auto-populated

### Step 2.8: Set Up Strapi Webhooks

**Instructions:**
- Configure webhooks in Strapi Settings > Webhooks
- Create webhook for blog post publish event (to clear cache)
- Create webhook for content update events (to trigger revalidation)
- Set webhook URLs pointing to Nuxt.js API routes (placeholder for now)
- Configure retry logic and timeout settings

**Validation Test:**
- Publish a blog post and verify webhook fires
- Check webhook logs in Strapi admin
- Verify webhook payload contains expected data
- Test webhook failure handling
- Confirm webhook triggers only on intended actions

### Step 2.9: Customize Strapi Admin UI

**Instructions:**
- Customize Strapi admin panel branding (logo, favicon, colors)
- Configure default views and filters for content types
- Set up custom admin dashboard
- Add helpful descriptions to fields in Content-Type Builder
- Configure WYSIWYG editor settings for rich text fields

**Validation Test:**
- Log into Strapi admin and verify custom branding
- Check that default views show most useful columns
- Verify dashboard displays relevant CMS metrics
- Test rich text editor functionality
- Confirm field descriptions are helpful

### Step 2.10: Generate API Documentation

**Instructions:**
- Enable Strapi Documentation plugin
- Configure documentation settings
- Generate API documentation for all content types
- Add example requests and responses
- Document any custom endpoints

**Validation Test:**
- Access Strapi API documentation at `/documentation`
- Verify all content types are documented
- Test example requests from documentation
- Check that authentication requirements are clear
- Confirm response schemas are accurate

---

## Phase 3: Frontend - Nuxt.js Foundation

### Step 3.1: Initialize Nuxt.js Project

**Instructions:**
- Navigate to the `frontend/` directory
- Use `npx nuxi init` to create a new Nuxt 3 project with TypeScript
- Install required Nuxt modules: `@nuxtjs/tailwindcss`, `@pinia/nuxt`, `@vueuse/nuxt`, `@nuxt/image`
- Configure `nuxt.config.ts` with SSR enabled
- Set up proper TypeScript configuration
- Install core dependencies: axios, zod for validation

**Validation Test:**
- Run `pnpm run dev` in frontend directory
- Access the development server at `http://localhost:3000`
- Verify the default Nuxt welcome page loads
- Check that hot module replacement works by editing a component
- Verify TypeScript compilation has no errors

### Step 3.1.5: Import Design System from Designer

**Instructions:**
- Request complete design files from designer (Figma/Sketch/Adobe XD preferred)
- Extract design tokens from design files:

**Design Tokens to Extract:**

**Colors:**
- Primary colors with full palette (50-900 shades if applicable)
- Secondary/accent colors
- Neutral colors (grays, black, white)
- Semantic colors (success, error, warning, info)
- Brand-specific colors (for perfume packaging, gradients)

**Typography:**
- Font families: Inter (system), Outfit (display), JetBrains Mono (code)
- Font sizes for each text style:
  - Heading 1, 2, 3, 4, 5, 6
  - Body text (default, large, small)
  - Caption text
  - Overline/labels
- Font weights (100-900)
- Line heights for each style
- Letter spacing if specified

**Spacing Scale:**
- Document spacing values (typically 4px base):
  - 4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80, 96, 128, 160, 192, 256
- Map to Tailwind spacing (space-1 = 4px, space-2 = 8px, etc.)

**Border Radius:**
- Small radius (buttons, inputs)
- Medium radius (cards)
- Large radius (modals, containers)
- Custom radius values

**Shadows:**
- Elevation levels (0-5 or more):
  - sm: subtle shadow for cards
  - md: standard card shadow
  - lg: elevated elements
  - xl: modals, dropdowns
  - 2xl: mobile bottom sheets

**Breakpoints:**
- Mobile: 375px, 640px
- Tablet: 768px, 1024px
- Desktop: 1280px, 1536px

**Component Specifications:**
Document exact styles for each UI component:
- Button: padding, border-radius, font-weight, line-height, states (default, hover, active, disabled)
- Input: height, padding, border, focus states
- Card: padding, border-radius, shadow, hover effects
- Modal: overlay opacity, animation duration/easing
- Badge: padding, border-radius, font-size

**Create Design System Documentation:**
Create `docs/design-system.md`:

```markdown
# Design System Documentation

## Colors

### Primary Palette
- Electric Blue: #00F0FF
  - Light variants: #33F5FF, #66F8FF, #99FAFF
  - Dark variants: #00BFCC, #00999A

### Secondary Palette
- Deep Purple: #6B2DD8
  - Light: #8D57DF
  - Dark: #4F21A7

[Continue for all colors]

## Typography

### Headings
- h1: Inter, 48px, Bold, 1.2 line-height
- h2: Inter, 36px, Semibold, 1.3
[Continue for all heading styles]

### Body Text
- Body: Inter, 16px, Regular, 1.6 line-height
- Large: Inter, 18px, Regular, 1.6
- Small: Inter, 14px, Regular, 1.5

### Display Text
- Display 1: Outfit, 72px, Bold, 1.1
[Continue for display styles]

## Components

### Button Primary
- Background: Electric Blue (#00F0FF)
- Text: Black (#000000)
- Padding: 12px 24px
- Border Radius: 8px
- Hover: Background lightens to #33F5FF
- Disabled: Opacity 0.5

[Continue for all components]
```

**Create Figma Export:**
- Export design assets (icons, logos)
- Export color palette as JSON
- Export typography as CSS variables
- Export spacing scale as values

**Validation Test:**
- ✅ Design files received from designer
- ✅ Design tokens extracted and documented
- ✅ `docs/design-system.md` created with complete specs
- ✅ Design assets exported and organized in `assets/design/`
- ✅ Color palette verified with designer
- ✅ Typography samples match design mockups
- ✅ Spacing scale matches design measurements
- ✅ All component specifications documented

### Step 3.2: Configure Tailwind CSS

**Instructions:**
- Initialize Tailwind CSS configuration file
- Set up custom color palette matching the design system (Electric Blue, Deep Purple, Neon Green, Dark Gray, Light Gray)
- Configure font families: Inter (body), Outfit (display), JetBrains Mono (code)
- Set up spacing scale and breakpoints for responsive design
- Add custom utilities for animations and effects
- Configure dark mode support (class-based strategy)

**Validation Test:**
- Create a test component using custom Tailwind colors
- Verify custom fonts are loading correctly
- Test responsive breakpoints by resizing browser
- Toggle dark mode and verify colors change appropriately
- Check that custom utilities are available in components

### Step 3.3: Set Up Project Directory Structure

**Instructions:**
- Create directory structure following Nuxt conventions:
  - `components/` (common, product, cart, checkout, layout)
  - `composables/` (API helpers, utilities, animations)
  - `layouts/` (default, checkout, account)
  - `pages/` (following sitemap structure)
  - `stores/` (Pinia stores)
  - `types/` (TypeScript interfaces)
  - `assets/` (styles, images, icons)
  - `public/` (static files)
- Create index files in component subdirectories for easy imports
- Set up path aliases in `nuxt.config.ts`

**Validation Test:**
- Import a component using path alias (e.g., `@/components/common/Button`)
- Verify auto-imports work for components and composables
- Check that file-based routing works for pages
- Confirm directory structure follows documented conventions
- Test that assets are properly accessible

### Step 3.4: Create Base Layout Components

**Instructions:**
- Create `layouts/default.vue` with header, main content area, and footer slots
- Build `TheHeader.vue` component with logo, navigation, search, account, and cart icons
- Build `TheFooter.vue` component with navigation links, newsletter signup, social links, and payment badges
- Implement sticky header behavior on scroll
- Add mobile hamburger menu structure (functionality in later step)
- Set up basic CSS for layout using Tailwind

**Validation Test:**
- Navigate to any page and verify header and footer render
- Test header sticky behavior by scrolling
- Check responsive layout on mobile screen sizes
- Verify all header/footer links are present (even if not functional yet)
- Confirm logo and icons display correctly

### Step 3.5: Create Common UI Components

**Instructions:**
- Create base components in `components/common/`:
  - `Button.vue` (with variants: primary, secondary, ghost, danger)
  - `Input.vue` (with validation states)
  - `Select.vue` (custom styled dropdown)
  - `Modal.vue` (with overlay and transitions)
  - `Notification.vue` (toast notifications)
  - `Loading.vue` (spinner and skeleton loaders)
  - `Breadcrumbs.vue`
  - `Pagination.vue`
- Implement proper TypeScript props and emits
- Add accessibility attributes (ARIA labels, keyboard navigation)

**Validation Test:**
- Create a test page showcasing all common components
- Test each component's variants and states
- Verify keyboard navigation works (Tab, Enter, Escape)
- Check screen reader compatibility
- Test component responsiveness on different screen sizes

### Step 3.6: Set Up Global Styles and CSS Variables

**Instructions:**
- Create `assets/css/main.css` with Tailwind directives
- Define CSS custom properties for colors, spacing, and transitions
- Set up global typography styles
- Add base styles for common HTML elements
- Configure animation keyframes for reusable animations
- Import Google Fonts (Inter, Outfit)

**Validation Test:**
- Verify global styles apply to all pages
- Check that CSS variables are accessible in components
- Test typography hierarchy (h1-h6, p, etc.)
- Verify fonts load correctly
- Confirm animations are smooth and performant

### Step 3.6.5: Implement Design System as Tailwind Theme

**Instructions:**
- Update `tailwind.config.ts` to extend design system from Step 3.1.5:

```typescript
// tailwind.config.ts
import type { Config } from 'tailwindcss'

export default <Partial<Config>>{
  theme: {
    extend: {
      // Colors from design system
      colors: {
        primary: {
          50: '#E6FCFF',
          100: '#CCF9FF',
          200: '#99F3FF',
          300: '#66EDFF',
          400: '#33E7FF',
          500: '#00F0FF',  // Electric Blue (main)
          600: '#00BFCC',
          700: '#008F99',
          800: '#006066',
          900: '#003033',
        },
        secondary: {
          50: '#F5EBFF',
          100: '#EBD7FF',
          200: '#D7AFFF',
          300: '#C387FF',
          400: '#AF5FFF',
          500: '#6B2DD8',  // Deep Purple (main)
          600: '#5621A7',
          700: '#421976',
          800: '#2D1044',
          900: '#1D0832',
        },
        accent: {
          50: '#F0FFF4',
          100: '#E1FFE9',
          200: '#C3FFD3',
          300: '#A5FFBD',
          400: '#87FFA7',
          500: '#39FF6C',  // Neon Green
          600: '#2ECC55',
          700: '#229940',
          800: '#17662C',
          900: '#0C3317',
        },
        neutral: {
          white: '#FFFFFF',
          gray50: '#FAFAFA',
          gray100: '#F5F5F5',
          gray200: '#E5E5E5',
          gray300: '#D4D4D4',
          gray400: '#A3A3A3',
          gray500: '#737373',
          gray600: '#525252',
          gray700: '#404040',
          gray800: '#262626',
          gray900: '#171717',
          black: '#000000',
        },
        semantic: {
          success: '#10B981',
          error: '#EF4444',
          warning: '#F59E0B',
          info: '#3B82F6',
        }
      },
      
      // Typography from design system
      fontFamily: {
        sans: ['Inter Variable', 'Inter', 'system-ui', 'sans-serif'],
        display: ['Outfit Variable', 'Outfit', 'system-ui', 'sans-serif'],
        mono: ['JetBrains Mono', 'Courier New', 'monospace'],
      },
      
      fontSize: {
        xs: ['12px', { lineHeight: '1.5', letterSpacing: '0.01em' }],
        sm: ['14px', { lineHeight: '1.5', letterSpacing: '0.01em' }],
        base: ['16px', { lineHeight: '1.6', letterSpacing: '0' }],
        lg: ['18px', { lineHeight: '1.6', letterSpacing: '0' }],
        xl: ['20px', { lineHeight: '1.5', letterSpacing: '0' }],
        '2xl': ['24px', { lineHeight: '1.5', letterSpacing: '0' }],
        '3xl': ['30px', { lineHeight: '1.4', letterSpacing: '-0.02em' }],
        '4xl': ['36px', { lineHeight: '1.3', letterSpacing: '-0.02em' }],
        '5xl': ['48px', { lineHeight: '1.2', letterSpacing: '-0.02em' }],
        '6xl': ['72px', { lineHeight: '1.1', letterSpacing: '-0.03em' }],
      },
      
      // Spacing scale from design system (4px base)
      spacing: {
        '0': '0',
        '1': '4px',
        '2': '8px',
        '3': '12px',
        '4': '16px',
        '5': '20px',
        '6': '24px',
        '8': '32px',
        '10': '40px',
        '12': '48px',
        '16': '64px',
        '20': '80px',
        '24': '96px',
        '32': '128px',
        '40': '160px',
        '48': '192px',
        '64': '256px',
      },
      
      // Border radius from design system
      borderRadius: {
        none: '0',
        sm: '4px',
        md: '8px',
        lg: '12px',
        xl: '16px',
        '2xl': '24px',
        full: '9999px',
      },
      
      // Shadows from design system
      boxShadow: {
        sm: '0 1px 2px 0 rgba(0, 0, 0, 0.05)',
        md: '0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06)',
        lg: '0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05)',
        xl: '0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04)',
        '2xl': '0 25px 50px -12px rgba(0, 0, 0, 0.25)',
        'glow': '0 0 20px rgba(0, 240, 255, 0.5)',
        'glow-lg': '0 0 40px rgba(0, 240, 255, 0.6)',
      },
      
      // Animations from design system
      transitionDuration: {
        'fast': '150ms',
        'base': '250ms',
        'slow': '300ms',
        'slower': '500ms',
      },
      
      // Custom breakpoints from design system
      screens: {
        'xs': '375px',
        'sm': '640px',
        'md': '768px',
        'lg': '1024px',
        'xl': '1280px',
        '2xl': '1536px',
      },
    },
  },
  
  plugins: [
    // Add custom utilities
    function({ addUtilities, addComponents }) {
      addUtilities({
        '.text-shadow': {
          'text-shadow': '0 2px 4px rgba(0, 0, 0, 0.1)',
        },
        '.text-shadow-lg': {
          'text-shadow': '0 4px 8px rgba(0, 0, 0, 0.2)',
        },
      })
      
      addComponents({
        '.btn-primary': {
          '@apply bg-primary-500 text-black font-semibold py-3 px-6 rounded-lg transition-all duration-base hover:bg-primary-400 focus:ring-2 focus:ring-primary-500 focus:ring-offset-2 disabled:opacity-50 disabled:cursor-not-allowed': {},
        },
        '.btn-secondary': {
          '@apply bg-secondary-500 text-white font-semibold py-3 px-6 rounded-lg transition-all duration-base hover:bg-secondary-400 focus:ring-2 focus:ring-secondary-500 focus:ring-offset-2': {},
        },
        '.card': {
          '@apply bg-white rounded-lg shadow-md p-6 transition-shadow duration-base hover:shadow-lg': {},
        },
        '.input-field': {
          '@apply w-full px-4 py-3 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-primary-500 focus:border-transparent transition-all duration-base': {},
        },
      })
    },
  ],
}
```

- Create component style guide documenting all utility classes
- Test that custom utilities work in components
- Verify design system compliance (no hardcoded colors)

**Validation Test:**
- ✅ Tailwind config includes all design tokens
- ✅ Custom utility classes (btn-primary, card, etc.) work correctly
- ✅ Color palette matches design mockups exactly
- ✅ Typography scales correctly
- ✅ Spacing used consistently (no hardcoded values like `px-5.5`)
- ✅ Shadows match elevation levels from design
- ✅ Responsive breakpoints tested on all screen sizes
- ✅ Dark mode colors defined (if implemented)
- ✅ Designer approves Tailwind theme implementation

### Step 3.7: Create Error Pages

**Instructions:**
- Create `error.vue` in the root for global error handling
- Design custom 404 page with helpful navigation
- Design 500 page for server errors
- Add error tracking integration point (for Sentry later)
- Include "Go Home" and "Contact Support" CTAs
- Make error pages match brand design

**Validation Test:**
- Navigate to a non-existent route and verify 404 page displays
- Trigger a server error and verify 500 page displays
- Check that error pages are styled correctly
- Test CTA buttons functionality
- Verify error pages work in both light and dark modes

### Step 3.8: Configure App Metadata

**Instructions:**
- Set up default app metadata in `nuxt.config.ts`:
  - Title template
  - Default meta description
  - Viewport settings
  - Theme color
  - Favicon and app icons
- Configure charset and language attributes
- Set up Open Graph default tags
- Configure Twitter Card defaults

**Validation Test:**
- View page source and verify meta tags are present
- Check that favicon appears in browser tab
- Use a meta tag checker tool to validate tags
- Share a link on social media and verify preview
- Test on mobile to confirm viewport settings work

### Step 3.9: Set Up Environment Configuration

**Instructions:**
- Create `.env` file in frontend directory
- Define environment variables:
  - `NUXT_PUBLIC_API_URL` (Medusa API)
  - `NUXT_PUBLIC_CMS_URL` (Strapi API)
  - `NUXT_PUBLIC_SEARCH_URL` (MeiliSearch)
  - `NUXT_PUBLIC_SITE_URL`
  - `NUXT_PUBLIC_STRIPE_KEY` (public key)
- Use `useRuntimeConfig()` in Nuxt config
- Document all environment variables

**Validation Test:**
- Access environment variables in a component using `useRuntimeConfig()`
- Verify public variables are accessible on client
- Verify server-only variables are not exposed to client
- Change an env var and confirm it updates on restart
- Check that build process includes correct values

### Step 3.10: Set Up Development Tools

**Instructions:**
- Install Vue DevTools browser extension
- Configure ESLint with Vue and TypeScript rules
- Set up Prettier for code formatting
- Add pre-commit hooks with Husky (lint and format on commit)
- Create `.vscode/settings.json` for consistent editor setup
- Document development workflow in `docs/DEVELOPMENT.md`

**Validation Test:**
- Open Vue DevTools and inspect a component
- Commit code with linting errors and verify commit is blocked
- Run `pnpm run lint` and verify it catches issues
- Run `pnpm run format` and verify code is formatted
- Check that ESLint and Prettier don't conflict

---

## Phase 4: State Management & API Integration

### Step 4.1: Create Type Definitions

**Instructions:**
- Create TypeScript interfaces in `types/` directory for:
  - `Product.ts` (Product, ProductVariant, ProductOption)
  - `Cart.ts` (Cart, LineItem, CartTotals)
  - `Order.ts` (Order, OrderItem, Fulfillment)
  - `Customer.ts` (Customer, Address)
  - `Region.ts` (Region, Currency, PaymentProvider)
  - `Blog.ts` (BlogPost, Author, Tag)
- Ensure types match Medusa and Strapi API responses
- Export all types from a central `index.ts`

**Validation Test:**
- Import types in a component and verify TypeScript autocomplete works
- Create test data objects matching the interfaces
- Verify type checking catches mismatched data structures
- Check that all required fields are marked correctly
- Test optional field handling

### Step 4.2: Create API Service Layer

**Instructions:**
- Create `composables/useApi.ts` for API client setup
- Configure axios instance with base URLs for Medusa, Strapi, MeiliSearch
- Add request/response interceptors for error handling
- Implement automatic retry logic for failed requests
- Add loading state management
- Create typed API methods for common operations

**Validation Test:**
- Make a test API call to Medusa products endpoint
- Verify request interceptor adds correct headers
- Trigger an error and verify response interceptor catches it
- Test retry logic by simulating network failure
- Check that TypeScript types are enforced for API responses

### Step 4.3: Create Medusa API Composables

**Instructions:**
- Create `composables/useMedusa.ts` with methods:
  - `getProducts()` - fetch products with filters
  - `getProduct(id)` - fetch single product
  - `getCategories()` - fetch categories
  - `getCollections()` - fetch collections
  - `getRegions()` - fetch available regions
- Add proper error handling and type safety
- Implement caching for frequently accessed data
- Add loading states for each method

**Validation Test:**
- Call `getProducts()` and verify it returns typed product data
- Call `getProduct()` with a test ID and verify single product response
- Test error handling by requesting non-existent product
- Verify loading states toggle correctly
- Check that cached data is reused appropriately

### Step 4.4: Create Pinia Store - Cart

**Instructions:**
- Create `stores/cart.ts` with Pinia
- Define state: cart object, loading status, error message
- Create getters: itemCount, subtotal, total, hasItems
- Create actions:
  - `initCart()` - initialize or retrieve cart
  - `addItem(productId, variantId, quantity)`
  - `updateItem(itemId, quantity)`
  - `removeItem(itemId)`
  - `applyDiscount(code)`
  - `clear()`
- Implement local storage persistence for cart ID
- Add optimistic updates for better UX

**Validation Test:**
- Initialize cart store and verify cart is created/retrieved
- Add an item to cart and verify state updates
- Check itemCount and total getters calculate correctly
- Update quantity and verify recalculation
- Remove item and verify cart updates
- Refresh page and verify cart persists

### Step 4.5: Create Pinia Store - Auth

**Instructions:**
- Create `stores/auth.ts` with Pinia
- Define state: customer object, authentication token, loading status
- Create getters: isAuthenticated, customerName, customerEmail
- Create actions:
  - `login(email, password)`
  - `logout()`
  - `register(userData)`
  - `updateProfile(data)`
  - `resetPassword(email)`
- Implement token storage in cookies (httpOnly)
- Add automatic token refresh logic

**Validation Test:**
- Register a test user through the store action
- Log in with test credentials and verify token is stored
- Check isAuthenticated getter returns true when logged in
- Refresh page and verify session persists
- Log out and verify token is cleared
- Test token expiration handling

### Step 4.6: Create Pinia Store - Products

**Instructions:**
- Create `stores/products.ts` with Pinia
- Define state: products array, filters object, sort option, pagination, loading status
- Create getters: filteredProducts, sortedProducts, totalPages
- Create actions:
  - `fetchProducts(filters)` - fetch with filtering/sorting
  - `setFilters(filters)` - update filter state
  - `setSort(option)` - update sort state
  - `loadMore()` - pagination
  - `resetFilters()`
- Implement client-side filtering for fast UI updates
- Add debouncing for filter changes

**Validation Test:**
- Fetch products and verify they populate state
- Apply filters and verify products are filtered correctly
- Change sort option and verify products reorder
- Load more products and verify pagination works
- Reset filters and verify state clears
- Test filter debouncing by rapidly changing filters

### Step 4.7: Create Pinia Store - Wishlist

**Instructions:**
- Create `stores/wishlist.ts` with Pinia
- Define state: wishlist items array (product IDs), loading status
- Create getters: wishlistCount, hasItem(productId)
- Create actions:
  - `addItem(productId)`
  - `removeItem(productId)`
  - `clearWishlist()`
  - `fetchWishlist()` - get full product details for wishlist items
- Implement local storage persistence for guest users
- Sync with backend for authenticated users

**Validation Test:**
- Add item to wishlist and verify it's stored
- Check wishlistCount getter
- Remove item and verify it's deleted
- Refresh page and verify wishlist persists
- Log in and verify wishlist syncs to server
- Test hasItem getter with various product IDs

### Step 4.8: Create Checkout Composable

**Instructions:**
- Create `composables/useCheckout.ts`
- Implement multi-step checkout flow management
- Methods:
  - `initCheckout(cartId)` - start checkout
  - `setShippingAddress(address)`
  - `setShippingMethod(methodId)`
  - `setBillingAddress(address)`
  - `completeCheckout()` - finalize order
- Add validation for each step
- Implement step progression tracking

**Validation Test:**
- Initialize checkout with a test cart
- Complete each step and verify data is saved
- Attempt to skip steps and verify validation blocks it
- Complete full checkout flow and verify order is created
- Test error handling at each step
- Verify step progression UI updates correctly

### Step 4.9: Create Notification System

**Instructions:**
- Create `stores/notifications.ts` with Pinia
- Define notification types: success, error, warning, info
- Create actions:
  - `show(message, type, duration)` - display notification
  - `dismiss(id)` - remove notification
  - `clear()` - clear all notifications
- Implement auto-dismiss with configurable timeout
- Add animation transitions for show/hide

**Validation Test:**
- Show a test notification and verify it appears
- Verify notification auto-dismisses after timeout
- Show multiple notifications and verify stacking
- Manually dismiss a notification
- Test all notification types (success, error, warning, info)
- Verify animations are smooth

### Step 4.10: Create Global Loading State

**Instructions:**
- Create `composables/useLoading.ts`
- Implement global loading indicator
- Methods:
  - `startLoading(key)` - start loading for specific operation
  - `stopLoading(key)` - stop loading for operation
  - `isLoading(key)` - check if specific operation is loading
- Integrate with API composables
- Add loading bar component for page transitions

**Validation Test:**
- Start loading and verify loading indicator shows
- Stop loading and verify indicator hides
- Test multiple concurrent loading operations
- Verify page transition loading bar works
- Check that loading states don't conflict

---

## Phase 5: Search Implementation

### Step 5.1: Create MeiliSearch Composable

**Instructions:**
- Create `composables/useSearch.ts`
- Implement connection to MeiliSearch instance
- Create methods:
  - `search(query, options)` - perform search
  - `getSearchSuggestions(query)` - autocomplete suggestions
  - `getFilters()` - available filter options
- Add proper error handling and loading states
- Implement debouncing for search input (300ms)

**Validation Test:**
- Perform a search query and verify results are returned
- Test typo tolerance by misspelling product names
- Get search suggestions and verify autocomplete data
- Verify debouncing prevents excessive API calls
- Test search with filters applied

### Step 5.2: Create Search Bar Component

**Instructions:**
- Create `components/common/SearchBar.vue`
- Implement search input with icon
- Add real-time search suggestions dropdown
- Show recent searches (from local storage)
- Display "trending searches" when input is empty
- Add keyboard navigation (up/down arrows, enter, escape)
- Include loading indicator during search

**Validation Test:**
- Type in search bar and verify suggestions appear
- Use arrow keys to navigate suggestions
- Press Enter and verify search is executed
- Press Escape and verify dropdown closes
- Check that recent searches are saved and displayed
- Test on mobile with touch interactions

### Step 5.3: Create Search Results Page

**Instructions:**
- Create `pages/search.vue`
- Display search results grid (similar to product listing)
- Show search query and result count
- Implement filters sidebar for refining results
- Add sort options for search results
- Show "no results" state with suggestions
- Highlight search terms in results

**Validation Test:**
- Navigate to search page with a query parameter
- Verify search results display correctly
- Apply filters and verify results update
- Test "no results" state with invalid query
- Check that search term highlighting works
- Test pagination of search results

### Step 5.4: Implement Search Analytics

**Instructions:**
- Track search queries (what users search for)
- Track search result counts
- Track clicked search results (which results users click)
- Store data in local state (will integrate with analytics later)
- Create method to export search data
- Implement privacy-friendly tracking (no PII)

**Validation Test:**
- Perform several searches and verify they're tracked
- Check that result counts are logged
- Click a search result and verify click is tracked
- Export search data and verify format
- Confirm no personal information is tracked

### Step 5.5: Create Faceted Search Filters

**Instructions:**
- Implement faceted filters for search results:
  - Category (from product categories)
  - Price range (with slider)
  - Brand (checkboxes)
  - Rating (star filter)
  - Scent notes (multi-select)
  - Volume (buttons)
- Connect filters to MeiliSearch facets
- Update URL query parameters with active filters
- Show active filters with remove option

**Validation Test:**
- Apply category filter and verify results update
- Use price slider and verify filtering works
- Select multiple brands and verify AND/OR logic
- Apply rating filter and verify results
- Check that URL updates with filter parameters
- Remove a filter and verify URL and results update

### Step 5.6: Implement Search Result Highlighting

**Instructions:**
- Highlight matching search terms in product titles
- Highlight matches in product descriptions
- Highlight matches in category names
- Use yellow background or colored text for highlights
- Ensure highlighting doesn't break HTML
- Make highlights accessible (screen reader friendly)

**Validation Test:**
- Search for a product name and verify title is highlighted
- Search for a description word and verify it's highlighted
- Test with multiple word search queries
- Verify HTML structure remains intact
- Check screen reader compatibility

### Step 5.7: Add Search Keyboard Shortcuts

**Instructions:**
- Implement global keyboard shortcut (Cmd/Ctrl + K) to open search
- Add "/" key to focus search input
- Implement Escape to close search
- Add up/down arrows for suggestion navigation
- Add Enter to select suggestion or perform search
- Show keyboard shortcut hints in UI

**Validation Test:**
- Press Cmd+K and verify search opens
- Press "/" and verify search input focuses
- Press Escape and verify search closes
- Use arrows to navigate suggestions
- Press Enter and verify selection works
- Verify shortcuts don't conflict with browser defaults

### Step 5.8: Implement Search History

**Instructions:**
- Store recent search queries in local storage
- Limit to last 10 searches
- Show recent searches in search dropdown
- Add "clear history" option
- Implement privacy mode (don't save sensitive searches)
- Allow removing individual history items

**Validation Test:**
- Perform several searches and verify they're saved
- Check that only 10 most recent searches are kept
- Clear history and verify it's deleted
- Remove individual history item
- Verify searches persist across page reloads

### Step 5.9: Add Search Result Metadata

**Instructions:**
- Display result count: "Found 42 results for 'lavender'"
- Show search time: "Results in 0.023 seconds"
- Add "Did you mean?" suggestions for typos
- Show related searches/suggestions
- Implement "Search instead for" exact match option
- Add breadcrumb trail for search context

**Validation Test:**
- Perform search and verify result count displays
- Check that search time is shown
- Intentionally misspell a query and verify "Did you mean?" appears
- View related search suggestions
- Test exact match search option

### Step 5.10: Optimize Search Performance

**Instructions:**
- Implement search result caching (5 minute TTL)
- Add request deduplication (prevent duplicate concurrent requests)
- Implement infinite scroll or pagination for results
- Optimize MeiliSearch index settings for performance
- Add search result prefetching on hover
- Lazy load images in search results

**Validation Test:**
- Perform same search twice and verify cache is used
- Rapidly type search query and verify only one request is sent
- Scroll through results and verify performance
- Hover over result and verify prefetching
- Check network tab for optimized requests
- Measure and verify search response time < 100ms

---

## Phase 5.5: Cross-System Integration

**Duration:** 3 days | **Prerequisites:** Phases 1 (Medusa), 2 (Strapi), 5 (Search) must be complete

This phase defines how the systems communicate and sync data with each other. These integrations are critical for data consistency across the platform.

---

### Step 5.5.1: Medusa ↔ MeiliSearch Sync Configuration

**Instructions:**
- Configure Medusa MeiliSearch plugin to automatically sync product changes
- Document the sync flow:

**Sync Flow Diagram:**
```
Product Created/Updated in Medusa Admin
    │
    ▼
Medusa fires event: product.created or product.updated
    │
    ▼
MeiliSearch Plugin Listener (Event Subscriber)
    │
    ├─→ Transform Medusa product data to search document format
    │   - Map fields: title, description, price, variants, metadata
    │   - Extract scent notes from metadata
    │   - Calculate average price from variants
    │   - Combine category names into array
    │
    ▼
Index document in MeiliSearch products index
    │
    ▼
Update faceted search attributes (if changed)
    │
    ▼
Confirmation logged
```

**Sync Configuration in Medusa:**
```typescript
// medusa-config.js
module.exports = {
  // ... existing config
  plugins: [
    {
      resolve: '@medusajs/medusa-plugin-meilisearch',
      options: {
        config: {
          host: process.env.MEILISEARCH_URL || 'http://localhost:7700',
          apiKey: process.env.MEILISEARCH_MASTER_KEY,
        },
        settings: {
          // Index settings
          products: {
            indexName: 'products',
            primaryKey: 'id',
            // Indexed fields
            indexedFields: [
              'title',
              'description',
              'handle',
              'metadata.scent_notes.top',
              'metadata.scent_notes.heart',
              'metadata.scent_notes.base',
              'metadata.performance.longevity',
            ],
            // Faceted search attributes
            filterableAttributes: [
              'categories.handle',
              'variants.price',
              'metadata.performance.season_suitability',
            ],
            // Sortable attributes
            sortableAttributes: [
              'created_at',
              'variants.price',
            ],
            // Searchable attributes (ranking order)
            searchableAttributes: [
              'title',
              'description',
              'handle',
              'categories.handle',
            ],
            // Typo tolerance
            typoTolerance: true,
            // Synonyms
            synonyms: {
              'perfume': ['parfum', 'fragrance', 'scent'],
              'woody': ['wood', 'sandalwood', 'cedar'],
            },
          },
        },
      },
    },
  ],
}
```

**Error Handling:**
- Implement retry logic for failed syncs (3 attempts with exponential backoff)
- Log persistent failures to Sentry
- Alert admin if sync queue backs up (> 100 pending)
- Manual sync command: `medusa db:seed -f meilisearch-reindex`

**Validation Test:**
- ✅ Create product in Medusa Admin and verify appears in MeiliSearch within 5 seconds
- ✅ Update product (change price, description) and verify changes reflected in search within 5s
- ✅ Delete product and verify removed from search index
- ✅ Trigger sync error (disconnect MeiliSearch) and verify retry logic kicks in
- ✅ Run manual bulk sync command successfully
- ✅ Search for product and verify all indexed fields are searchable
- ✅ Apply faceted filters and verify results are accurate

---

### Step 5.5.2: Strapi ↔ Nuxt Content Sync (Webhooks)

**Instructions:**
- Configure Strapi webhooks to trigger Nuxt content revalidation when content changes
- Set up webhook handlers in Nuxt server routes

**Webhook Endpoints to Create:**

1. **Blog Post Published** (`server/api/webhooks/strapi/blog-published.post.ts`):
```typescript
// server/api/webhooks/strapi/blog-published.post.ts
import { defineEventHandler, readBody } from 'h3'
import crypto from 'crypto'

export default defineEventHandler(async (event) => {
  // Verify webhook signature for security
  const signature = getHeader(event, 'x-strapi-signature')
  const rawBody = await readRawBody(event)
  
  const expectedSignature = crypto
    .createHmac('sha256', process.env.STRAPI_WEBHOOK_SECRET)
    .update(rawBody)
    .digest('hex')
  
  if (signature !== expectedSignature) {
    throw createError({ statusCode: 401, message: 'Invalid signature' })
  }
  
  const payload = await readBody(event)
  const { slug } = payload.data
  
  // Revalidate blog listing page and specific blog post
  await event.context.$fetch('/api/revalidate', {
    method: 'POST',
    body: { 
      paths: ['/blog', `/blog/${slug}`],
      tags: [`blog-post-${slug}`]
    }
  })
  
  // Clear any cached blog data
  await event.context.$fetch('/api/cache/purge', {
    method: 'POST',
    body: { tags: ['blog'] }
  })
  
  return { success: true, message: 'Blog post revalidated' }
})
```

2. **Page Updated** (`server/api/webhooks/strapi/page-updated.post.ts`):
- Similar to blog post, but revalidates page URLs
- Clear cache for specific page path

3. **Media Uploaded** (`server/api/webhooks/strapi/media-uploaded.post.ts`):
- Optional: trigger image optimization refresh

**Strapi Webhook Configuration:**
- In Strapi Admin: Settings → Webhooks
- Add webhook for each event:
  - **Name**: Blog Post Published
  - **URL**: `https://your-domain.com/api/webhooks/strapi/blog-published`
  - **Events**: `Entry publish`, `Entry update`
  - **Headers**: `x-strapi-signature: [secret]`
- Configure retry: 3 attempts, 5 second interval

**Payload Format:**
Document expected Strapi webhook payload structure:

```json
{
  "event": "entry.publish",
  "createdAt": "2025-01-27T10:00:00.000Z",
  "model": "api::blog-post.blog-post",
  "entry": {
    "id": 1,
    "title": "How to Choose a Perfume",
    "slug": "how-to-choose-perfume",
    "publishedAt": "2025-01-27T10:00:00.000Z",
    // ... other fields
  }
}
```

**Validation Test:**
- ✅ Publish blog post in Strapi and verify webhook received in Nuxt
- ✅ Check Nuxt pages regenerate within 30 seconds
- ✅ Verify updated content appears on frontend
- ✅ Test webhook signature verification rejects invalid requests
- ✅ Simulate webhook failure and verify Strapi retries
- ✅ Update blog post and verify webhook triggers regeneration

---

### Step 5.5.3: Product Image Management Strategy

**Instructions:**
- Define image handling strategy and implementation

**Recommended Strategy: Single Source of Truth**

**Option A: Strapi as Image Repository (Recommended)**
1. Upload all product images to Strapi Media Library
2. Product shoots organized in folders: "Product Hero", "Product Lifestyle", "Product Detail", "Product Packaging"
3. Each image has:
   - Descriptive filename: `midnight-noir-edp-hero-01.jpg`
   - Alt text for accessibility
   - Caption/description
   - Tags for organization
4. Get image URLs from Strapi (`http://localhost:1337/uploads/filename.jpg`)
5. Store image URLs in Medusa product media array
6. Configure Nuxt Image to handle Strapi URLs

**Implementation:**
```typescript
// In Medusa Admin, when creating product:
// Upload images to Strapi first
const images = [
  'https://cms.domain.com/uploads/midnight-noir-edp-hero-01.jpg',
  'https://cms.domain.com/uploads/midnight-noir-edp-lifestyle-01.jpg',
  // ... etc
]

// Then add to Medusa product
await medusa.admin.products.create({
  title: "Midnight Noir EDP",
  images: images,
  // ... other fields
})
```

**Nuxt Image Configuration for Strapi:**
```typescript
// nuxt.config.ts
export default defineNuxtConfig({
  modules: ['@nuxt/image'],
  image: {
    domains: ['localhost:1337', 'cms.yourdomain.com'],
    providers: {
      strapi: {
        baseURL: 'https://cms.yourdomain.com',
      }
    }
  }
})
```

**Image Optimization:**
- Use Strapi image resizing API: `https://cms.domain.com/uploads/image.jpg?width=800`
- Generate multiple sizes automatically
- Implement lazy loading with blurred placeholders
- Serve WebP/AVIF with fallback

**Alternative: Option B (Medusa Only)**
- Upload directly to Medusa file storage
- Use Medusa's built-in image handling
- Simpler but less flexible for multi-use images (blog, etc.)

**Validation Test:**
- ✅ Upload product images to Strapi Media Library
- ✅ Link images to Medusa product (URLs stored)
- ✅ Verify images display on product page
- ✅ Check image optimization works (WebP conversion)
- ✅ Test lazy loading of images
- ✅ Verify images have proper alt text
- ✅ Test image loading on slow 3G network
- ✅ Verify image CDN caching headers

---

## Phase 6: Homepage & Product Listing

### Step 6.1: Create Homepage Hero Section

**Instructions:**
- Create `components/home/HeroSection.vue`
- Implement hero with large background image or video
- Add overlay text with main heading and subheading
- Include primary CTA button ("Shop Now")
- Add subtle scroll indicator animation
- Implement parallax effect on scroll (optional for MVP)
- Make fully responsive for mobile

**Validation Test:**
- Navigate to homepage and verify hero section renders
- Check that CTA button links to correct page
- Test responsiveness on mobile and tablet
- Verify scroll indicator animates
- Check that background image loads and looks good
- Test CTA hover effects

### Step 6.2: Create Featured Collections Section

**Instructions:**
- Create `components/home/FeaturedCollections.vue`
- Fetch featured collections from Medusa API
- Display 3-4 collections in a grid
- Each collection card shows: image, name, product count, "View Collection" link
- Add hover effects (scale, shadow)
- Implement lazy loading for images
- Add skeleton loading state

**Validation Test:**
- Verify collections are fetched and displayed
- Hover over collection card and verify effects
- Click "View Collection" and verify navigation works
- Test on mobile layout (should show 2 columns or carousel)
- Verify images lazy load as you scroll
- Check skeleton loading state before data loads

### Step 6.3: Create New Arrivals Section

**Instructions:**
- Create `components/home/NewArrivals.vue`
- Fetch newest products (8-12 items) from Medusa
- Display in responsive grid (4 columns desktop, 2 mobile)
- Reuse ProductCard component (create in next step)
- Add "View All New Arrivals" link
- Implement horizontal scroll on mobile
- Add animation on scroll into view

**Validation Test:**
- Verify newest products are displayed
- Check that product cards render correctly
- Test grid responsiveness
- Scroll horizontally on mobile
- Click "View All" and verify navigation
- Test scroll-triggered animations

### Step 6.4: Create Product Card Component

**Instructions:**
- Create `components/product/ProductCard.vue`
- Display product with: image, title, price, rating, "Add to Cart" button
- Implement image hover effect (show second image if available)
- Add wishlist heart icon (top right)
- Show "New" or "Sale" badge when applicable
- Add "Quick View" button on hover
- Make fully responsive

**Validation Test:**
- Render product card with test data
- Hover over image and verify second image shows
- Click wishlist icon and verify it toggles
- Click "Quick View" and verify modal opens (will implement modal later)
- Test "Add to Cart" button functionality
- Verify badges display correctly

### Step 6.5: Create Brand Story Section

**Instructions:**
- Create `components/home/BrandStory.vue`
- Design split layout: image on left, text on right (swap on mobile)
- Fetch content from Strapi (About excerpt)
- Include "Read More" link to full About page
- Add subtle parallax effect on scroll
- Implement fade-in animation

**Validation Test:**
- Verify brand story section renders on homepage
- Check content is fetched from Strapi
- Click "Read More" and verify navigation to About page
- Test layout on mobile (should stack vertically)
- Verify parallax and fade-in animations work
- Check that images load properly

### Step 6.6: Create Newsletter Signup Section

**Instructions:**
- Create `components/home/NewsletterSignup.vue`
- Add email input field with validation
- Include subscribe button
- Implement form submission to Strapi newsletter collection
- Show success message after subscription
- Handle duplicate email error gracefully
- Add privacy policy link

**Validation Test:**
- Enter email and submit form
- Verify email validation works (invalid emails are rejected)
- Check that subscription is saved in Strapi
- Attempt duplicate subscription and verify error message
- Verify success message displays after successful submission
- Test form responsiveness

### Step 6.7: Create Product Listing Page

**Instructions:**
- Create `pages/shop/index.vue`
- Display breadcrumbs (Home > Shop)
- Show filter sidebar (desktop) or modal (mobile)
- Display product grid with pagination or infinite scroll
- Show active filters with remove option
- Add sort dropdown (Price, Name, Newest, etc.)
- Implement view toggle (grid/list)
- Add result count display

**Validation Test:**
- Navigate to /shop and verify products display
- Apply filters and verify products update
- Change sort option and verify reordering
- Toggle between grid and list view
- Test pagination or infinite scroll
- Verify active filters display and can be removed
- Check mobile filter modal functionality

### Step 6.8: Create Category Pages

**Instructions:**
- Create `pages/shop/[category]/index.vue`
- Fetch category data from Medusa
- Display category banner with title and description
- Show products filtered by category
- Include all filtering/sorting from main shop page
- Add breadcrumbs (Home > Shop > Category)
- Show subcategories if they exist

**Validation Test:**
- Navigate to a category page (e.g., /shop/perfume)
- Verify category banner and description display
- Check that only category products show
- Test breadcrumbs navigation
- Verify subcategories are listed (if applicable)
- Apply filters and verify they work within category
- Test dynamic route with different categories

### Step 6.9: Create Collection Pages

**Instructions:**
- Create `pages/collections/[slug].vue`
- Fetch collection data from Medusa
- Display collection hero image and description
- Show products in the collection
- Include filtering and sorting
- Add "Share Collection" functionality
- Show collection metadata (number of items, last updated)

**Validation Test:**
- Navigate to a collection page (e.g., /collections/summer-2025)
- Verify collection hero displays correctly
- Check that collection products show
- Test share functionality
- Verify metadata displays
- Apply filters within collection
- Test with different collection slugs

### Step 6.10: Implement Product Filters

**Instructions:**
- Create `components/shop/FilterSidebar.vue`
- Implement filter groups:
  - Categories (tree structure with checkboxes)
  - Price range (dual handle slider)
  - Brand (multi-select)
  - Rating (star buttons)
  - Color (color swatches)
  - Size/Volume (button group)
- Add "Apply Filters" button
- Show filter count in groups
- Add "Reset All" option
- Make collapsible on mobile

**Validation Test:**
- Open filter sidebar and verify all groups display
- Select filters from different groups
- Click "Apply" and verify products filter
- Check that filter counts update correctly
- Test "Reset All" functionality
- Verify mobile collapsible behavior
- Test price range slider

---

## Phase 7: Product Detail Page

### Step 7.1: Create Product Page Layout

**Instructions:**
- Create `pages/products/[slug].vue`
- Design two-column layout: images (left 60%), info (right 40%)
- Add breadcrumbs (Home > Shop > Category > Product)
- Fetch product data from Medusa using slug
- Handle 404 for non-existent products
- Implement SEO metadata (title, description, OG tags)
- Add structured data (Product schema)

**Validation Test:**
- Navigate to a product page
- Verify layout displays correctly
- Check breadcrumbs navigation works
- Request non-existent product and verify 404
- View page source and verify meta tags
- Test structured data with Google Rich Results Test

### Step 7.2: Create Product Image Gallery

**Instructions:**
- Create `components/product/ProductGallery.vue`
- Display main product image (large)
- Show thumbnail strip below (4-6 images)
- Implement click on thumbnail to change main image
- Add zoom on hover functionality
- Include fullscreen lightbox view
- Add image carousel for mobile swipe
- Lazy load images

**Validation Test:**
- Click thumbnails and verify main image changes
- Hover over main image and verify zoom works
- Click fullscreen icon and verify lightbox opens
- Swipe through images on mobile
- Check that images lazy load
- Test with products having different numbers of images

### Step 7.3: Create Product Information Panel

**Instructions:**
- Create `components/product/ProductInfo.vue`
- Display product title, price, and rating
- Show availability status (In Stock / Out of Stock / Low Stock)
- Display short description
- Add variant selector (size/volume, color, concentration)
- Include quantity picker (-/+/input)
- Add "Add to Cart" button with loading state
- Include "Add to Wishlist" button
- Show product badges (New, Sale, Limited)

**Validation Test:**
- Verify all product information displays correctly
- Test variant selector (changing variant updates price/stock)
- Use quantity picker and verify limits work
- Click "Add to Cart" and verify product is added
- Test "Add to Wishlist" functionality
- Check that badges show when appropriate
- Verify out of stock products can't be added to cart

### Step 7.4: Create Product Description Tabs

**Instructions:**
- Create `components/product/ProductTabs.vue`
- Implement tab navigation: Description, Specifications, Size Guide, Reviews
- Description tab: full product description from Medusa
- Specifications tab: technical details (concentration, longevity, sillage)
- Size Guide tab: volume information and usage tips
- Reviews tab: customer reviews (implement in next step)
- Add smooth tab switching animation

**Validation Test:**
- Click each tab and verify content displays
- Verify active tab is highlighted
- Check that tab switching is smooth
- Test keyboard navigation (arrow keys)
- Verify content for each tab is correct
- Check mobile responsive behavior

### Step 7.5: Create Product Reviews Section

**Instructions:**
- Create `components/product/ProductReviews.vue`
- Display average rating and total review count
- Show rating distribution (5 stars: 70%, 4 stars: 20%, etc.)
- List individual reviews with: rating, text, author, date, helpful votes
- Implement review sorting (Most Recent, Most Helpful, Highest/Lowest Rating)
- Add "Write a Review" button
- Show "Verified Purchase" badge
- Implement review pagination

**Validation Test:**
- Verify reviews display correctly
- Check rating distribution calculates correctly
- Test review sorting options
- Click "Write a Review" (modal will be implemented later)
- Verify "Verified Purchase" badges show
- Test review pagination
- Check that reviews load from backend

### Step 7.6: Create Write Review Modal

**Instructions:**
- Create `components/product/WriteReviewModal.vue`
- Add star rating selector (click to rate 1-5 stars)
- Include review title input
- Add review text textarea (minimum 50 characters)
- Include photo upload option (optional)
- Add name and email fields
- Implement form validation
- Submit review to backend
- Show success message after submission

**Validation Test:**
- Open write review modal
- Select star rating and verify it updates
- Fill out all fields with valid data
- Submit review and verify it's saved
- Test validation (empty fields, short review)
- Upload photo and verify it's included
- Check success message displays
- Verify modal closes after submission

### Step 7.7: Create Related Products Section

**Instructions:**
- Create `components/product/RelatedProducts.vue`
- Fetch related products based on category or tags
- Display 4-6 products in a horizontal scrollable row
- Reuse ProductCard component
- Add "View All" link to category
- Implement carousel navigation arrows
- Show "You May Also Like" heading

**Validation Test:**
- Verify related products are fetched and displayed
- Check that products are relevant to current product
- Test horizontal scroll/swipe
- Click navigation arrows and verify carousel moves
- Click "View All" and verify navigation
- Test on mobile with touch swipe

### Step 7.8: Create Frequently Bought Together Section

**Instructions:**
- Create `components/product/FrequentlyBoughtTogether.vue`
- Display 2-3 complementary products
- Show total price for bundle
- Add "Add All to Cart" button
- Allow individual product selection/deselection with checkboxes
- Update total as selections change
- Show savings amount (if applicable)

**Validation Test:**
- Verify complementary products display
- Check total price calculates correctly
- Select/deselect products and verify total updates
- Click "Add All to Cart" and verify all selected products are added
- Check that savings amount displays when applicable
- Test with products that don't have frequently bought together data

### Step 7.9: Implement Product Quick View

**Instructions:**
- Create `components/product/QuickViewModal.vue`
- Show product essentials: image, title, price, rating, variants
- Include "Add to Cart" functionality
- Add "View Full Details" link to product page
- Implement with modal overlay
- Add close button and Escape key functionality
Make modal accessible (focus trap, ARIA labels)

**Validation Test:**
- Click "Quick View" on a product card and verify modal opens
- Check that product information displays correctly
- Test variant selection in quick view
- Add product to cart from quick view and verify it works
- Click "View Full Details" and verify navigation
- Press Escape and verify modal closes
- Test keyboard accessibility (Tab navigation, Enter to add to cart)

### Step 7.10: Implement Product Sharing

**Instructions:**
- Create `components/product/ShareProduct.vue`
- Add share button in product info panel
- Implement share options:
  - Copy link (with clipboard API)
  - Facebook share
  - Twitter share
  - Pinterest share
  - Email share
  - WhatsApp share (mobile)
- Show success message after sharing
- Track share events for analytics

**Validation Test:**
- Click share button and verify options appear
- Test "Copy link" and verify URL is copied to clipboard
- Click social media share buttons and verify correct URLs
- Test email share opens mail client
- Verify WhatsApp share works on mobile
- Check that success message displays
- Confirm share events are tracked

---

## Phase 8: Cart & Checkout Flow

### Step 8.1: Create Cart Page Layout

**Instructions:**
- Create `pages/cart.vue`
- Design two-column layout: cart items (left), order summary (right)
- Add "Continue Shopping" link
- Show empty cart state with CTA to shop
- Display breadcrumbs (Home > Cart)
- Make fully responsive (stack columns on mobile)

**Validation Test:**
- Navigate to /cart with items in cart
- Verify layout displays correctly
- Check empty cart state when cart is empty
- Test responsive behavior on mobile
- Verify "Continue Shopping" link works
- Check breadcrumbs navigation

### Step 8.2: Create Cart Item Component

**Instructions:**
- Create `components/cart/CartItem.vue`
- Display item with: thumbnail image, title, variant details, unit price, quantity selector, line total
- Add remove button (trash icon)
- Implement "Save for Later" functionality (move to wishlist)
- Show out of stock warning if applicable
- Add low stock indicator
- Update cart through store on quantity change

**Validation Test:**
- Verify cart items display with all information
- Change quantity and verify cart updates
- Click remove button and verify item is deleted
- Test "Save for Later" functionality
- Check out of stock warning displays
- Verify low stock indicator shows when appropriate
- Test quantity limits (min: 1, max: available stock)

### Step 8.3: Create Cart Summary Component

**Instructions:**
- Create `components/cart/CartSummary.vue`
- Display line items breakdown: Subtotal, Shipping, Tax, Discount, Total
- Add promo code input with "Apply" button
- Show free shipping progress bar if applicable
- Display estimated delivery date
- Add prominent "Checkout" button
- Show accepted payment methods icons
- Include security badge (SSL, secure checkout)

**Validation Test:**
- Verify all price calculations are correct
- Enter valid promo code and verify discount applies
- Enter invalid code and verify error message
- Check free shipping progress bar updates correctly
- Verify estimated delivery displays
- Click "Checkout" button and verify navigation
- Test on mobile layout

### Step 8.4: Implement Cart Animations

**Instructions:**
- Add "Add to Cart" animation (product flies to cart icon)
- Implement cart icon badge bounce when item is added
- Add slide-out animation when removing items
- Create smooth transitions for quantity changes
- Add loading spinner during cart updates
- Implement success notification toast
- Use GSAP or CSS animations

**Validation Test:**
- Add product to cart and verify fly-to-cart animation
- Check cart badge bounces and updates count
- Remove item and verify slide-out animation
- Change quantity and verify smooth transition
- Observe loading spinner during API calls
- Verify success notifications appear
- Test animation performance on slower devices

### Step 8.5: Create Checkout Page Layout

**Instructions:**
- Create `pages/checkout/index.vue`
- Implement multi-step layout with progress indicator
- Steps: Shipping → Payment → Review → Complete
- Show step numbers and labels
- Highlight current step
- Allow navigation to previous steps
- Display order summary sidebar (sticky on desktop)
- Add Medusa logo and "Secure Checkout" badge

**Validation Test:**
- Navigate to /checkout with items in cart
- Verify progress indicator displays all steps
- Check that current step is highlighted
- Click previous step and verify navigation
- Verify order summary is visible and sticky
- Test layout on mobile (summary at top or collapsible)
- Confirm checkout requires cart with items

### Step 8.6: Create Shipping Information Step

**Instructions:**
- Create `components/checkout/ShippingForm.vue`
- Add form fields: email, first name, last name, address line 1, address line 2, city, country/region (dropdown), postal code, phone
- Implement real-time validation for each field
- Add address autocomplete (using Google Places API or similar)
- Include "Save this address" checkbox for logged-in users
- Add "Use saved address" option for returning customers
- Implement "Continue to Payment" button
- Store data in checkout store

**Validation Test:**
- Fill out shipping form with valid data
- Test field validation (empty fields, invalid email, invalid postal code)
- Test address autocomplete functionality
- Select saved address for logged-in user and verify fields populate
- Check "Save address" and verify it's stored after checkout
- Click "Continue" and verify navigation to payment step
- Verify form data persists when navigating back

### Step 8.7: Create Shipping Method Selection

**Instructions:**
- Create `components/checkout/ShippingMethod.vue`
- Fetch available shipping methods from Medusa
- Display shipping options as radio buttons with: name, delivery time estimate, price
- Show selected method with visual indicator
- Update order total when method changes
- Display estimated delivery date for selected method
- Show "Free Shipping" badge when applicable

**Validation Test:**
- Verify shipping methods load from Medusa
- Select a shipping method and verify it's highlighted
- Check that order total updates when method changes
- Verify delivery estimate displays correctly
- Test with different shipping addresses (different regions)
- Confirm free shipping option shows when qualified
- Test radio button keyboard navigation

### Step 8.8: Create Payment Information Step

**Instructions:**
- Create `components/checkout/PaymentForm.vue`
- Add payment method selection: Credit Card, PayPal, Apple Pay, Google Pay
- Integrate Stripe Elements for card input (use Stripe.js)
- Add billing address section with "Same as shipping" option
- Include CVV field with security icon
- Display credit card type icons (Visa, Mastercard, Amex, etc.)
- Show "Secure Payment" badges
- Implement form validation

**Validation Test:**
- Display payment form and verify Stripe Elements load
- Enter test credit card number and verify card type is detected
- Toggle "Same as shipping" and verify billing address updates
- Test form validation (invalid card, missing CVV)
- Verify security badges display
- Test with different payment methods (card, PayPal)
- Check that payment info is securely handled (not stored in state)

### Step 8.9: Create Order Review Step

**Instructions:**
- Create `components/checkout/OrderReview.vue`
- Display complete order summary:
  - Shipping address (with "Edit" link)
  - Shipping method (with "Edit" link)
  - Payment method (masked card number or payment type)
  - Order items with images and details
  - Price breakdown (subtotal, shipping, tax, total)
- Add terms and conditions checkbox
- Add newsletter opt-in checkbox (optional)
- Include "Place Order" button with loading state
- Show order processing animation during submission

**Validation Test:**
- Navigate to review step and verify all information displays
- Click "Edit" links and verify navigation to previous steps
- Verify payment information is masked appropriately
- Uncheck terms checkbox and verify "Place Order" is disabled
- Click "Place Order" and verify order is submitted to Medusa
- Check loading animation displays during processing
- Verify error handling if order submission fails

### Step 8.10: Create Order Confirmation Page

**Instructions:**
- Create `pages/checkout/success/[orderId].vue`
- Display success message with confetti animation
- Show order number and confirmation
- Display order summary with all details
- Include estimated delivery date
- Add CTAs: "Track Order", "Continue Shopping", "View Order Details"
- Send order confirmation email (Medusa handles this)
- Show "Create Account" prompt for guest checkouts
- Clear cart after successful order

**Validation Test:**
- Complete an order and verify redirect to success page
- Check confetti animation plays
- Verify order number displays correctly
- Test "Track Order" button navigation
- Test "Continue Shopping" returns to shop
- Confirm cart is cleared
- Verify order confirmation email is sent
- Test "Create Account" flow for guest users

---

## Phase 9: User Authentication & Account

### Step 9.1: Create Login Page

**Instructions:**
- Create `pages/auth/login.vue`
- Add form fields: email, password
- Include "Remember me" checkbox
- Add "Forgot password?" link
- Include "Sign in with Google/GitHub" OAuth buttons (optional)
- Show validation errors
- Implement login through auth store
- Redirect to previous page or account dashboard after login
- Add "Don't have an account? Sign up" link

**Validation Test:**
- Navigate to /auth/login
- Submit form with valid credentials and verify login
- Test field validation (empty email, invalid format)
- Test incorrect credentials and verify error message
- Check "Remember me" functionality
- Test OAuth login buttons (if implemented)
- Verify redirect after successful login
- Test "Sign up" link navigation

### Step 9.2: Create Registration Page

**Instructions:**
- Create `pages/auth/register.vue`
- Add form fields: first name, last name, email, password, confirm password
- Implement password strength indicator
- Add terms and conditions checkbox
- Include newsletter opt-in checkbox
- Show validation errors in real-time
- Implement registration through auth store
- Auto-login after successful registration
- Add "Already have an account? Log in" link

**Validation Test:**
- Navigate to /auth/register
- Fill form and submit
- Test password strength indicator
- Verify password confirmation matching
- Test email uniqueness validation
- Check terms checkbox is required
- Verify successful registration and auto-login
- Check user is created in Medusa database
- Test "Log in" link navigation

### Step 9.3: Create Forgot Password Flow

**Instructions:**
- Create `pages/auth/forgot-password.vue`
- Add email input field
- Implement "Send Reset Link" functionality
- Show success message after submission
- Create `pages/auth/reset-password/[token].vue` for reset
- Add new password and confirm password fields
- Implement password reset through Medusa API
- Show success message and redirect to login
- Handle invalid/expired tokens

**Validation Test:**
- Navigate to forgot password page
- Enter email and request reset link
- Check email is received with reset link
- Click reset link and verify token page loads
- Enter new password and submit
- Verify password is updated in database
- Try logging in with new password
- Test with expired token and verify error handling

### Step 9.4: Create Account Dashboard

**Instructions:**
- Create `pages/account/index.vue`
- Use account layout with sidebar navigation
- Display welcome message with customer name
- Show account statistics: total orders, pending orders, wishlist items
- Display recent orders (last 3) with quick view
- Add quick action buttons: "View Orders", "Update Profile", "Manage Addresses"
- Show recommended products based on order history

**Validation Test:**
- Log in and navigate to /account
- Verify dashboard displays customer information
- Check statistics are accurate
- Verify recent orders display correctly
- Test quick action buttons
- Check recommended products appear
- Test layout with sidebar on desktop
- Verify mobile responsive layout

### Step 9.5: Create Orders History Page

**Instructions:**
- Create `pages/account/orders/index.vue`
- Display orders list with: order number, date, status, total, items count
- Add filter dropdown: All, Processing, Shipped, Delivered, Cancelled
- Implement sort options: Recent first, Oldest first
- Show order status badges with colors
- Add "View Details" button for each order
- Implement pagination
- Show empty state if no orders

**Validation Test:**
- Navigate to /account/orders
- Verify orders list displays
- Test filter by status
- Test sort options
- Click "View Details" and verify navigation
- Check order status badges display correctly
- Test pagination
- Verify empty state for new accounts

### Step 9.6: Create Order Detail Page

**Instructions:**
- Create `pages/account/orders/[id].vue`
- Display complete order information:
  - Order number and date
  - Order status with timeline/progress bar
  - Items list with images
  - Shipping address
  - Billing information (masked)
  - Payment method
  - Price breakdown
  - Tracking number (if available)
- Add "Track Shipment" button
- Include "Download Invoice" button
- Add "Request Return" button (if eligible)
- Show "Contact Support" link

**Validation Test:**
- Navigate to order detail page
- Verify all order information displays correctly
- Check order timeline shows progress
- Test "Track Shipment" button (opens carrier site)
- Click "Download Invoice" and verify PDF generation
- Test "Request Return" button (if applicable)
- Verify "Contact Support" link works
- Test with orders in different statuses

### Step 9.7: Create Address Management Page

**Instructions:**
- Create `pages/account/addresses.vue`
- Display saved addresses list
- Mark default shipping and billing addresses
- Add "Add New Address" button
- Implement "Edit" and "Delete" for each address
- Create address form modal for add/edit
- Implement address validation
- Allow setting default addresses

**Validation Test:**
- Navigate to /account/addresses
- Verify saved addresses display
- Check default addresses are marked
- Click "Add New Address" and verify modal opens
- Fill form and save new address
- Edit existing address and verify changes
- Delete address and verify removal
- Set an address as default and verify update

### Step 9.8: Create Wishlist Page

**Instructions:**
- Create `pages/account/wishlists.vue`
- Display wishlist items in grid
- Show product image, title, price, availability
- Add "Add to Cart" button for each item
- Add "Remove from Wishlist" button
- Implement "Add All to Cart" functionality
- Show empty wishlist state with CTA
- Add "Share Wishlist" functionality (generate public URL)

**Validation Test:**
- Navigate to /account/wishlists
- Verify wishlist items display
- Add item to cart from wishlist
- Remove item from wishlist
- Test "Add All to Cart" functionality
- Check empty state when wishlist is empty
- Test "Share Wishlist" and verify public URL works
- Test on mobile layout

### Step 9.9: Create Profile Settings Page

**Instructions:**
- Create `pages/account/settings.vue`
- Add sections:
  - Personal Information (name, email, phone)
  - Change Password
  - Email Preferences (order updates, promotions, newsletter)
  - Privacy Settings
  - Delete Account
- Implement form validation for each section
- Show success/error messages
- Add confirmation modal for delete account
- Update customer data through Medusa API

**Validation Test:**
- Navigate to /account/settings
- Update personal information and verify changes
- Change password and verify new password works
- Update email preferences and verify they're saved
- Toggle privacy settings
- Test "Delete Account" with confirmation modal
- Verify all changes persist after page refresh
- Test form validation

### Step 9.10: Implement Protected Routes

**Instructions:**
- Create `middleware/auth.ts` for route protection
- Protect all `/account/*` routes
- Protect `/checkout/*` routes (or allow guest checkout)
- Redirect to login page if not authenticated
- Store intended destination for redirect after login
- Show loading state during auth check
- Handle expired sessions gracefully

**Validation Test:**
- Log out and try accessing /account routes
- Verify redirect to login page
- Log in and verify redirect to intended page
- Test guest checkout flow (if enabled)
- Let session expire and verify handling
- Test auth check on page load
- Verify loading state doesn't flicker

---

## Phase 10: Payment Integration

### Step 10.1: Configure Stripe Integration

**Instructions:**
- Set up Stripe account and get API keys (test mode)
- Install Stripe.js and Stripe Elements packages
- Configure Stripe keys in environment variables (public and secret)
- Set up webhook endpoint for Stripe events
- Configure webhook secret for verification
- Add Stripe payment method to Medusa configuration
- Test connection between Medusa and Stripe

**Validation Test:**
- Verify Stripe is configured in Medusa settings
- Check Stripe dashboard shows test mode active
- Make test API call to Stripe and verify authentication
- Trigger a test webhook and verify it's received
- Check webhook signature verification works
- Verify Stripe appears as payment option in checkout

### Step 10.2: Implement Stripe Card Element

**Instructions:**
- Create `components/checkout/StripeCardElement.vue`
- Initialize Stripe.js with public key
- Mount Stripe Card Element in component
- Style Card Element to match site design
- Add real-time validation (card number, expiry, CVC)
- Display card type icon (Visa, Mastercard, etc.)
- Show error messages from Stripe
- Implement card save option for future use

**Validation Test:**
- Load checkout page and verify Card Element renders
- Enter test card number and verify styling matches site
- Test real-time validation (invalid card, expired date)
- Verify card type icon displays correctly
- Enter invalid data and check error messages
- Test different test cards from Stripe documentation
- Verify mobile keyboard displays correctly

### Step 10.3: Implement Payment Intent Creation

**Instructions:**
- Create API route `/api/checkout/create-payment-intent`
- Accept cart ID and calculate total amount
- Create Stripe Payment Intent with amount and currency
- Return client secret to frontend
- Implement proper error handling
- Add idempotency key to prevent duplicate charges
- Store Payment Intent ID in order metadata

**Validation Test:**
- Create Payment Intent from checkout flow
- Verify correct amount is sent to Stripe
- Check client secret is returned
- Verify Payment Intent appears in Stripe dashboard
- Test error handling (invalid amount, network error)
- Test idempotency (duplicate requests don't create multiple intents)
- Verify Payment Intent ID is stored

### Step 10.4: Implement Payment Confirmation

**Instructions:**
- Use Stripe's `confirmCardPayment` method
- Pass Payment Intent client secret and card details
- Handle 3D Secure authentication flow (if required)
- Display authentication modal for 3DS
- Handle successful payment confirmation
- Handle payment errors (insufficient funds, card declined)
- Create order in Medusa after successful payment
- Show loading state during payment processing

**Validation Test:**
- Complete checkout with test card (no 3DS)
- Verify payment is successful
- Test with 3DS required card and complete authentication
- Test with declined card and verify error handling
- Check order is created in Medusa after payment
- Verify loading state displays during processing
- Test network interruption during payment
- Confirm payment appears in Stripe dashboard

### Step 10.5: Implement Webhook Handlers

**Instructions:**
- Create API route `/api/webhooks/stripe`
- Verify webhook signature for security
- Handle webhook events:
  - `payment_intent.succeeded` - mark order as paid
  - `payment_intent.failed` - update order status
  - `charge.refunded` - process refund
  - `payment_intent.canceled` - handle cancellation
- Update order status in Medusa
- Send customer notifications for events
- Log webhook events for debugging

**Validation Test:**
- Trigger test webhooks from Stripe dashboard
- Verify webhook signature validation works
- Check order status updates correctly for each event
- Verify customer receives appropriate notifications
- Test with invalid signature and verify rejection
- Check webhook event logs
- Test webhook retry mechanism
- Verify idempotent handling of duplicate webhooks

### Step 10.6: Add PayPal Integration (Optional)

**Instructions:**
- Set up PayPal Business account
- Get PayPal API credentials (sandbox mode)
- Install PayPal SDK
- Add PayPal button to payment step
- Implement PayPal payment flow
- Handle PayPal return and cancel URLs
- Store PayPal transaction ID in order
- Add webhook handler for PayPal events

**Validation Test:**
- Click PayPal button and verify redirect to PayPal
- Complete payment in PayPal sandbox
- Verify return to site after payment
- Check order is created with PayPal details
- Test payment cancellation flow
- Verify webhook events are received
- Check transaction appears in PayPal dashboard
- Test refund through PayPal

### Step 10.7: Implement Save Card Functionality

**Instructions:**
- Add checkbox to save card for future use
- Create Stripe Customer for authenticated users
- Attach Payment Method to Customer
- Store customer ID in Medusa customer record
- List saved payment methods in account settings
- Allow deletion of saved cards
- Implement one-click checkout with saved card
- Ensure PCI compliance (never store card details)

**Validation Test:**
- Check "Save card" during checkout
- Verify Stripe Customer is created
- Check Payment Method is attached to Customer
- View saved cards in account settings
- Delete a saved card and verify removal
- Use saved card for next purchase (one-click)
- Verify card details are never stored locally
- Test with multiple saved cards

### Step 10.8: Implement Refund Processing

**Instructions:**
- Create admin function to process refunds
- Use Stripe API to create refund
- Support partial and full refunds
- Update order status in Medusa
- Send refund confirmation email to customer
- Handle refund webhooks
- Display refund status in order history
- Add refund reason tracking

**Validation Test:**
- Process a full refund from admin
- Verify refund appears in Stripe dashboard
- Check order status updates to "Refunded"
- Verify customer receives refund email
- Test partial refund
- Check refund shows in customer order details
- Test webhook processing for refunds
- Verify refund reasons are recorded

### Step 10.9: Add Payment Security Measures

**Instructions:**
- Implement rate limiting on payment endpoints
- Add CAPTCHA to checkout form (optional)
- Implement fraud detection rules in Stripe Radar
- Add address verification (AVS)
- Implement CVV verification
- Add 3D Secure requirement for high-value orders
- Log all payment attempts for audit
- Implement IP geolocation checks

**Validation Test:**
- Attempt rapid payment submissions and verify rate limiting
- Test CAPTCHA functionality (if implemented)
- Make payment with mismatched address and verify AVS check
- Test with incorrect CVV
- Trigger 3D Secure with high-value order
- Review payment attempt logs
- Test with VPN/different locations
- Verify Stripe Radar flags suspicious activity

### Step 10.10: Create Payment Error Handling

**Instructions:**
- Create user-friendly error messages for common Stripe errors
- Map Stripe error codes to custom messages
- Display payment errors prominently in UI
- Add retry functionality for failed payments
- Implement fallback payment methods
- Log payment errors for debugging
- Add contact support link for payment issues
- Handle network timeouts gracefully

**Validation Test:**
- Trigger various Stripe errors (insufficient funds, expired card)
- Verify error messages are clear and helpful
- Test retry functionality after error
- Check that errors are logged properly
- Test network timeout scenario
- Verify "Contact Support" link is present
- Test multiple payment method fallback
- Ensure sensitive error details aren't exposed to user

---

## Phase 11: Content Pages & Blog

### Step 11.1: Create About Page

**Instructions:**
- Create `pages/about.vue`
- Fetch content from Strapi "About" page
- Design sections:
  - Hero with brand story
  - Mission and values
  - Team section (optional)
  - Timeline/milestones
  - Sustainability commitment
  - Awards and certifications
- Implement scroll animations (fade in, slide up)
- Add social proof section
- Make fully responsive

**Validation Test:**
- Navigate to /about
- Verify content loads from Strapi
- Check all sections display correctly
- Test scroll animations
- Verify images load properly
- Test responsive layout on mobile
- Check that content is editable in Strapi
- Test with missing/incomplete data

### Step 11.2: Create Contact Page

**Instructions:**
- Create `pages/contact.vue`
- Design layout with contact form and information side-by-side
- Add form fields: name, email, subject, message
- Implement form validation
- Submit form to Strapi or email service
- Display contact information: email, phone, address, hours
- Add embedded map (Google Maps or Mapbox)
- Include FAQ links
- Show success message after submission

**Validation Test:**
- Navigate to /contact
- Fill and submit contact form
- Verify form validation works
- Check form submission is received (Strapi or email)
- Verify success message displays
- Test map embed functionality
- Check contact information displays correctly
- Test on mobile layout

### Step 11.3: Create Blog Listing Page

**Instructions:**
- Create `pages/blog/index.vue`
- Fetch blog posts from Strapi
- Display featured post as hero (latest or pinned)
- Show posts grid (3 columns on desktop)
- Each post shows: image, title, excerpt, author, date, read time
- Implement category filter
- Add pagination or infinite scroll
- Include search within blog
- Show post count per category

**Validation Test:**
- Navigate to /blog
- Verify blog posts load from Strapi
- Check featured post displays correctly
- Test post grid layout
- Filter by category and verify results
- Test pagination/infinite scroll
- Search for posts and verify results
- Test on mobile (2 columns or single)

### Step 11.4: Create Blog Post Page

**Instructions:**
- Create `pages/blog/[slug].vue`
- Fetch blog post by slug from Strapi
- Display hero image
- Show title, author, date, read time
- Render rich text content with proper styling
- Add social share buttons
- Implement "Related Posts" section (same category/tags)
- Add comments section (optional)
- Include "Back to Blog" link
- Show "Next Post" and "Previous Post" navigation

**Validation Test:**
- Navigate to a blog post
- Verify content renders correctly (headings, lists, images, links)
- Test social share buttons
- Check related posts are relevant
- Test navigation to next/previous posts
- Verify "Back to Blog" link works
- Check meta tags for SEO
- Test with posts containing various content types

### Step 11.5: Create Help Center Page

**Instructions:**
- Create `pages/help/index.vue`
- Fetch FAQs from Strapi
- Organize FAQs into categories (Shipping, Returns, Payments, etc.)
- Implement accordion/expandable sections
- Add search functionality for FAQs
- Show popular/most viewed FAQs
- Include "Contact Support" CTA if question not found
- Add breadcrumbs

**Validation Test:**
- Navigate to /help
- Verify FAQs load and display by category
- Click FAQ and verify it expands
- Search for keyword and verify relevant FAQs show
- Check popular FAQs section
- Test "Contact Support" CTA
- Verify breadcrumbs work
- Test on mobile with collapsible categories

### Step 11.6: Create Individual FAQ Pages

**Instructions:**
- Create `pages/help/[slug].vue`
- Display full FAQ content
- Add breadcrumbs (Home > Help > Category > FAQ)
- Show "Was this helpful?" feedback buttons
- Display related FAQs
- Include "Still need help? Contact us" CTA
- Add structured data for FAQ schema
- Implement next/previous FAQ navigation

**Validation Test:**
- Navigate to individual FAQ page
- Verify content displays correctly
- Test "Was this helpful?" buttons
- Check related FAQs are relevant
- Test breadcrumbs navigation
- Verify structured data with testing tool
- Test next/previous navigation
- Check "Contact us" CTA works

### Step 11.7: Create Static Pages (Policies)

**Instructions:**
- Create pages:
  - `/legal/privacy` - Privacy Policy
  - `/legal/terms` - Terms & Conditions
  - `/legal/cookies` - Cookie Policy
  - `/shipping` - Shipping & Delivery
  - `/returns` - Returns & Refunds
  - `/sustainability` - Sustainability
- Fetch content from Strapi
- Use consistent page template
- Add table of contents for long pages
- Implement smooth scroll to sections
- Make content easily updatable via CMS
- Add last updated date

**Validation Test:**
- Navigate to each policy page
- Verify content loads from Strapi
- Test table of contents navigation
- Verify smooth scrolling to sections
- Check last updated date displays
- Test that content is editable in Strapi
- Verify legal pages are linked in footer
- Test mobile readability

### Step 11.8: Implement Newsletter Signup

**Instructions:**
- Ensure newsletter component exists in footer
- Add newsletter section on homepage
- Implement email validation
- Submit to Strapi newsletter collection
- Show success message after signup
- Handle duplicate email error
- Add privacy policy agreement
- Implement double opt-in (optional)
- Track newsletter signups in analytics

**Validation Test:**
- Enter email in footer newsletter form
- Verify email validation works
- Submit and check subscription is saved in Strapi
- Test duplicate email submission
- Verify success message displays
- Check privacy policy link works
- Test newsletter signup from homepage
- Verify analytics tracking fires

### Step 11.9: Create Size Guide Page

**Instructions:**
- Create `pages/size-guide.vue`
- Fetch content from Strapi
- Display size charts (for perfume volumes)
- Add usage guidelines (sprays per ml)
- Include interactive calculator (optional)
- Show "How to Choose" guide
- Add volume comparison images
- Make charts mobile-friendly (horizontal scroll if needed)

**Validation Test:**
- Navigate to /size-guide
- Verify size charts display correctly
- Test interactive calculator (if implemented)
- Check images load and display properly
- Test horizontal scroll on mobile
- Verify content is editable in Strapi
- Test linking from product pages
- Check accessibility of tables

### Step 11.10: Implement Dynamic Sitemap

**Instructions:**
- Install `@nuxtjs/sitemap` module
- Configure sitemap to include:
  - Static pages
  - Dynamic product pages
  - Blog posts
  - Category/collection pages
- Set priority and change frequency for different page types
- Exclude pages (cart, checkout, account)
- Generate sitemap.xml on build
- Submit sitemap to Google Search Console

**Validation Test:**
- Build site and verify sitemap.xml is generated
- Check sitemap includes all page types
- Verify URLs are correct and absolute
- Test that dynamic pages (products, posts) are included
- Check excluded pages are not in sitemap
- Validate sitemap with Google Search Console
- Verify change frequencies are set correctly
- Test that sitemap updates when content changes

---

## Phase 12: Advanced Features

### Step 12.1: Implement Product Comparison

**Instructions:**
- Create comparison store in Pinia
- Add "Add to Compare" button on product cards
- Limit comparison to 4 products maximum
- Create floating compare bar at bottom of screen
- Create `pages/compare.vue` for comparison view
- Display products side-by-side with all specifications
- Highlight differences between products
- Allow removing products from comparison
- Make comparison persist across sessions

**Validation Test:**
- Add products to comparison
- Verify floating bar appears with product count
- Navigate to compare page
- Check products display side-by-side
- Verify specifications are aligned
- Remove product from comparison
- Refresh page and verify comparison persists
- Test with maximum 4 products

### Step 12.2: Implement Recently Viewed Products

**Instructions:**
- Create composable to track viewed products
- Store product IDs in local storage (limit to 10)
- Display "Recently Viewed" section on homepage and product pages
- Show as horizontal scrollable row
- Update in real-time as user views products
- Don't track admin or bot views
- Respect user privacy settings
- Allow clearing history

**Validation Test:**
- View several product pages
- Check "Recently Viewed" section appears
- Verify correct products are shown
- View more products and confirm oldest are removed
- Clear browsing data and verify history clears
- Test across multiple sessions
- Verify doesn't track duplicates
- Test on mobile with horizontal scroll

### Step 12.3: Implement Product Filters with URL Sync

**Instructions:**
- Update product filters to sync with URL query parameters
- Format: `/shop?category=perfume&price_min=50&price_max=200&brand=nike`
- Update URL without page reload (using `useRouter`)
- Parse URL parameters on page load
- Allow bookmarking filtered results
- Implement browser back/forward support
- Update page title based on filters
- Clear URL parameters when filters are reset

**Validation Test:**
- Apply filters and verify URL updates
- Bookmark filtered page and return to it
- Use browser back button and verify filters update
- Share filtered URL with someone and verify it works
- Clear filters and verify URL resets
- Test with multiple filter combinations
- Verify page title reflects filters
- Test URL with invalid parameters

### Step 12.4: Implement Product Reviews & Ratings

**Instructions:**
- Extend review functionality from product page
- Store reviews in Medusa (or separate collection)
- Implement review moderation (admin approval)
- Add photo upload to reviews
- Calculate average rating and update product
- Allow helpful/not helpful voting on reviews
- Implement review sorting (newest, highest rated, most helpful)
- Add "Verified Purchase" badge
- Allow review editing/deletion by author

**Validation Test:**
- Submit a product review
- Verify review needs approval (if moderation enabled)
- Upload photo with review
- Check average rating updates
- Vote review as helpful
- Sort reviews by different criteria
- Edit own review
- Verify "Verified Purchase" badge shows correctly
- Test review display on product page

### Step 12.5: Implement Live Chat Support (Optional)

**Instructions:**
- Choose live chat solution (Tawk.to, Crisp, or custom)
- Install chat widget on all pages
- Configure chat availability hours
- Set up automated responses for common questions
- Integrate with help center (suggest FAQs)
- Allow sending cart/order info to support
- Add chat trigger on checkout abandonment
- Make chat widget accessible and mobile-friendly

**Validation Test:**
- Verify chat widget appears on pages
- Test chat during business hours
- Test automated responses
- Send a test message to support
- Share cart info through chat
- Test chat widget on mobile
- Verify accessibility (keyboard navigation)
- Test chat minimization and persistence

### Step 12.6: Implement Abandoned Cart Recovery

**Instructions:**
- Track when users add items to cart but don't checkout
- Store cart ID and customer email (if available)
- Create scheduled job to check for abandoned carts (>1 hour old)
- Send reminder email after 2 hours
- Send follow-up email after 24 hours with discount code
- Include cart items in email
- Add "Continue Shopping" link to email
- Track email open and click rates
- Respect email preferences and unsubscribe

**Validation Test:**
- Add items to cart and abandon
- Wait 2 hours and verify reminder email sent
- Check email content includes cart items
- Click link in email and verify cart restores
- Wait 24 hours and verify follow-up email
- Test discount code from follow-up email
- Unsubscribe and verify no more emails
- Track that recovery emails are logged

### Step 12.7: Implement Loyalty Points System (Optional)

**Instructions:**
- Create points schema in database
- Award points for: purchase (1 point per $1), review (50 points), referral (100 points), social share (10 points)
- Display points balance in account dashboard
- Create redemption system (100 points = $1 off)
- Add points history page
- Show points earned on order confirmation
- Display next reward milestone
- Add points expiration (optional, e.g., 1 year)

**Validation Test:**
- Create account and verify starting points
- Make purchase and verify points awarded
- Write review and verify points awarded
- Redeem points for discount
- Check points history shows transactions
- Verify points balance updates correctly
- Test points expiration (if implemented)
- Check points display on order confirmation

### Step 12.8: Implement Gift Cards

**Instructions:**
- Create gift card product type in Medusa
- Allow purchase of gift cards with custom amounts
- Generate unique gift card codes
- Send gift card via email to recipient
- Add gift card field in checkout
- Validate and apply gift card balance
- Allow checking gift card balance
- Support partial gift card use (remaining balance saved)
- Track gift card usage

**Validation Test:**
- Purchase a gift card
- Verify unique code is generated
- Check recipient receives email with code
- Apply gift card in checkout and verify discount
- Use gift card partially and verify balance remains
- Check gift card balance through account or dedicated page
- Try invalid gift card code
- Verify used/expired gift cards are rejected
- Test gifting to self and others

### Step 12.9: Implement Multi-Currency Support

**Instructions:**
- Configure available currencies in Medusa (USD, EUR, GBP, JPY)
- Add currency selector in header
- Store selected currency in cookies
- Fetch exchange rates from API (e.g., exchangerate-api.io)
- Convert prices in real-time
- Display currency symbol correctly
- Update cart totals when currency changes
- Show original currency in order confirmation
- Charge in customer's selected currency

**Validation Test:**
- Switch currency and verify prices update
- Add item to cart and change currency
- Verify cart total converts correctly
- Complete checkout in non-default currency
- Check order confirmation shows correct currency
- Refresh page and verify currency persists
- Test with all supported currencies
- Verify exchange rates are up-to-date

### Step 12.10: Implement Product Recommendations

**Instructions:**
- Create recommendation algorithm:
  - "You May Also Like" - same category products
  - "Frequently Bought Together" - based on order history
  - "Similar Products" - based on tags/attributes
  - "Because You Viewed" - based on viewing history
- Display recommendations on:
  - Product pages
  - Cart page
  - Homepage
  - Order confirmation
- Implement click tracking for recommendations
- A/B test different recommendation strategies
- Update recommendations based on user behavior

**Validation Test:**
- View product and check "You May Also Like" recommendations
- Add to cart and verify "Frequently Bought Together" suggestions
- Check homepage shows "Recommended for You"
- Complete order and verify recommendations on confirmation page
- Test recommendations for new users (popular products)
- Verify recommendations update based on behavior
- Test click tracking on recommendation clicks
- Check recommendations are relevant

---

## Phase 13: Performance Optimization

### Step 13.1: Implement Image Optimization

**Instructions:**
- Configure Nuxt Image module with default settings
- Use `<NuxtImg>` for product images with lazy loading
- Generate multiple image sizes (thumbnail, small, medium, large)
- Convert images to WebP and AVIF formats
- Implement blur placeholder while loading
- Set proper width/height attributes to prevent layout shift
- Use CDN for image delivery
- Optimize alt text for accessibility and SEO

**Validation Test:**
- Check network tab for image loading
- Verify images are served in WebP/AVIF
- Test lazy loading by scrolling page
- Measure Largest Contentful Paint (LCP) with Lighthouse
- Check layout doesn't shift when images load
- Verify blur placeholders display
- Test on slow 3G network
- Check image quality on retina displays

### Step 13.2: Implement Code Splitting

**Instructions:**
- Configure Nuxt for automatic code splitting
- Use dynamic imports for heavy components (`defineAsyncComponent`)
- Split vendor bundles (separate Vue, third-party libraries)
- Lazy load routes (built-in with Nuxt)
- Prefetch critical routes
- Defer non-critical JavaScript
- Tree-shake unused code
- Analyze bundle size with `nuxt analyze`

**Validation Test:**
- Build production bundle and check chunk sizes
- Verify separate chunks for each page
- Test that components load on demand
- Check network tab for chunk loading
- Measure Total Blocking Time (TBT)
- Run Lighthouse performance audit
- Compare before/after bundle sizes
- Test on slow devices

### Step 13.3: Implement Caching Strategies

**Instructions:**
- Set up caching headers for static assets (1 year)
- Configure cache headers for API responses
- Implement service worker for offline support (PWA)
- Cache product data with TTL (5 minutes)
- Use stale-while-revalidate for API calls
- Implement Redis caching for Medusa API
- Cache Strapi content (10 minutes)
- Add cache invalidation on content updates

**Validation Test:**
- Check response headers for cache-control
- Verify static assets use long cache
- Test offline functionality with service worker
- Make API call and verify cache hit on second call
- Update content in CMS and verify cache invalidation
- Check Redis for cached data
- Measure Time to Interactive (TTI)
- Test cache with browser dev tools

### Step 13.4: Optimize Critical Rendering Path

**Instructions:**
- Inline critical CSS for above-the-fold content
- Defer non-critical CSS
- Minimize render-blocking resources
- Optimize web font loading (font-display: swap)
- Preload critical resources (fonts, images)
- Use resource hints (preconnect, dns-prefetch)
- Remove unused CSS with PurgeCSS
- Minimize and compress CSS

**Validation Test:**
- View page source and check for inlined CSS
- Measure First Contentful Paint (FCP)
- Test font loading behavior
- Check for render-blocking resources in Lighthouse
- Verify preload/preconnect tags in HTML
- Run Coverage tool in Chrome DevTools
- Test on 3G network speed
- Compare before/after Lighthouse scores

### Step 13.5: Implement Database Query Optimization

**Instructions:**
- Add database indexes for frequently queried fields (product slug, category ID)
- Optimize Medusa API queries (select only needed fields)
- Implement pagination for large datasets
- Use database connection pooling
- Add query result caching in Redis
- Optimize N+1 query problems
- Use database query logging to identify slow queries
- Set up database read replicas for scaling (optional)

**Validation Test:**
- Monitor database query execution time
- Check for missing indexes with EXPLAIN
- Verify Redis caching reduces database load
- Test pagination on large product lists
- Use database profiling tools
- Check connection pool usage
- Measure API response times
- Test under load with multiple concurrent users

### Step 13.6: Implement API Response Optimization

**Instructions:**
- Enable Gzip/Brotli compression for API responses
- Implement API response caching with ETags
- Paginate list endpoints (products, orders)
- Add field filtering (only return requested fields)
- Implement batch API requests where possible
- Reduce payload size (remove unnecessary nested data)
- Add API rate limiting to prevent abuse
- Monitor API performance with metrics

**Validation Test:**
- Check response headers for compression
- Verify ETag headers are present
- Test pagination with different page sizes
- Request specific fields and verify response size
- Batch multiple requests and compare performance
- Measure API response time
- Trigger rate limiting and verify handling
- Monitor API metrics dashboard

### Step 13.7: Optimize Build Process

**Instructions:**
- Configure Nuxt for production optimization
- Enable minification for JavaScript and CSS
- Remove console logs from production
- Optimize Tailwind CSS (purge unused classes)
- Use production-optimized Vue build
- Enable compression in build output
- Set up incremental static regeneration (ISR)
- Configure build caching for faster rebuilds

**Validation Test:**
- Run production build and check output size
- Verify console logs are removed
- Check Tailwind CSS is purged (inspect final CSS size)
- Compare development vs production bundle sizes
- Test ISR by updating product and verifying regeneration
- Measure build time before/after optimizations
- Check build cache is used on subsequent builds
- Verify no sourcemaps in production

### Step 13.8: Implement SEO Performance Optimizations

**Instructions:**
- Add meta tags for social media (Open Graph, Twitter Cards)
- Implement structured data (JSON-LD) for products, reviews, breadcrumbs
- Generate dynamic meta descriptions from content
- Add canonical URLs to prevent duplicate content
- Implement proper heading hierarchy (h1, h2, h3)
- Add alt text to all images
- Optimize URL structure (short, descriptive, keyword-rich)
- Create XML sitemap and robots.txt

**Validation Test:**
- Use Facebook Debugger to test Open Graph tags
- Test Twitter Card with Twitter Card Validator
- Validate structured data with Google Rich Results Test
- Check canonical tags are present
- Run accessibility audit for heading structure
- Verify all images have alt text
- Test URLs in Google Search Console
- Submit sitemap and verify indexing

### Step 13.9: Implement Lazy Loading Strategies

**Instructions:**
- Lazy load below-the-fold images
- Defer loading of non-critical components
- Implement infinite scroll with intersection observer
- Lazy load videos (only load when in viewport)
- Defer third-party scripts (analytics, chat)
- Load product images on hover for quick view
- Prefetch next page on pagination
- Use native lazy loading where supported

**Validation Test:**
- Scroll page and verify images load as they enter viewport
- Check network tab for deferred component loading
- Test infinite scroll triggers correctly
- Verify videos don't autoload
- Check third-party scripts load after page interactive
- Test hover prefetch on product cards
- Verify native lazy loading with `loading="lazy"`
- Measure page load time with lazy loading

### Step 13.10: Set Up Performance Monitoring

**Instructions:**
- Integrate Google Analytics 4 or privacy-friendly alternative (Plausible)
- Set up Core Web Vitals monitoring
- Implement error tracking with Sentry
- Add custom performance marks for key interactions
- Monitor API response times
- Track JavaScript errors
- Set up alerts for performance degradation
- Create performance dashboard

**Validation Test:**
- Verify analytics tracking fires on page views
- Check Core Web Vitals in Google Search Console
- Trigger an error and verify it appears in Sentry
- View custom performance marks in DevTools
- Check API response time metrics
- Trigger JavaScript error and verify it's tracked
- Test performance alerts (manual trigger)
- View performance dashboard with real data

---

## Phase 14: SEO & Analytics

### Step 14.1: Configure Google Search Console

**Instructions:**
- Verify site ownership in Google Search Console
- Submit XML sitemap
- Check for indexing issues
- Set up URL inspection for key pages
- Monitor Core Web Vitals
- Check mobile usability
- Set up enhanced reports for e-commerce
- Monitor search performance and impressions

**Validation Test:**
- Verify site ownership is confirmed
- Check sitemap is submitted and indexed
- Inspect homepage and product pages for issues
- View Core Web Vitals report
- Check mobile usability report
- Verify no critical errors in coverage report
- View search analytics data
- Test rich results (product markup)

### Step 14.2: Implement Google Analytics 4

**Instructions:**
- Create GA4 property
- Install GA4 tracking code via Google Tag Manager or direct
- Set up e-commerce tracking:
  - View item
  - Add to cart
  - Begin checkout
  - Purchase
  - Refund
- Configure conversion events
- Set up custom dimensions (customer type, product category)
- Add user ID tracking (for logged-in users)
- Respect GDPR and cookie consent

**Validation Test:**
- Verify GA4 tag fires on page load
- Test e-commerce events in GA4 DebugView
- Complete purchase and verify transaction data
- Check conversion events are tracked
- View custom dimensions in reports
- Test user ID tracking for logged-in users
- Verify cookie consent is respected
- Check real-time reports show activity

### Step 14.3: Implement Privacy-Friendly Analytics (Alternative)

**Instructions:**
- Set up Plausible Analytics or Umami as GA alternative
- Install tracking script
- Configure goals for key actions (checkout, purchase, signup)
- Set up custom events
- Track outbound links
- Monitor page views and bounce rate
- Set up email reports
- Respect Do Not Track (DNT) header

**Validation Test:**
- Verify analytics script loads
- Check dashboard shows page views
- Trigger goal events and verify tracking
- Test custom event tracking
- Click outbound link and verify tracking
- View analytics dashboard
- Test DNT compliance
- Verify no cookies are set

### Step 14.4: Set Up Meta Pixel (Facebook)

**Instructions:**
- Create Meta Pixel in Facebook Business Manager
- Install pixel code on site
- Set up standard events:
  - ViewContent (product views)
  - AddToCart
  - InitiateCheckout
  - Purchase
- Implement conversion tracking
- Set up custom conversions
- Add product catalog integration
- Test with Meta Pixel Helper extension

**Validation Test:**
- Verify Pixel fires on page load (using Pixel Helper)
- View product and verify ViewContent event
- Add to cart and verify AddToCart event
- Complete purchase and verify Purchase event with value
- Check Events Manager for tracked events
- Set up test conversion and verify tracking
- Test catalog integration
- Verify dynamic product ads can use data

### Step 14.5: Configure Structured Data

**Instructions:**
- Implement JSON-LD structured data for:
  - Product (name, image, price, availability, review)
  - BreadcrumbList
  - Organization
  - LocalBusiness (if applicable)
  - BlogPosting (for blog)
  - FAQPage (for help center)
- Use Vue composable for generating structured data
- Add structured data to appropriate pages
- Validate with Google Rich Results Test

**Validation Test:**
- View page source and verify JSON-LD is present
- Test product pages with Rich Results Test
- Check breadcrumbs are valid
- Test blog posts for Article markup
- Verify FAQ markup on help pages
- Check for errors in Search Console Enhancement reports
- Test that rich results appear in search (may take time)
- Validate all structured data with validator

### Step 14.6: Implement Conversion Tracking

**Instructions:**
- Set up conversion goals in analytics:
  - Account creation
  - Newsletter signup
  - Product purchase
  - Add to wishlist
  - Review submission
- Track conversion funnels (browse → cart → checkout → purchase)
- Implement enhanced e-commerce tracking
- Set up goal values
- Track assisted conversions
- Monitor abandonment rates
- Create conversion dashboards

**Validation Test:**
- Complete each conversion goal and verify tracking
- View conversion funnel in analytics
- Check enhanced e-commerce data
- Verify goal values are correct
- Test multi-channel conversions
- View abandonment rates at each funnel step
- Access conversion dashboard
- Test goal completion alerts

### Step 14.7: Set Up Heatmap Tracking (Optional)

**Instructions:**
- Choose heatmap tool (Hotjar, Microsoft Clarity, or self-hosted)
- Install tracking script
- Set up heatmaps for key pages:
  - Homepage
  - Product listing
  - Product detail
  - Checkout pages
- Configure scroll maps
- Set up click maps
- Record user sessions (optional, with consent)
- Analyze user behavior patterns

**Validation Test:**
- Verify heatmap script loads
- Generate heatmap data by browsing site
- View heatmap for homepage
- Check click map shows accurate clicks
- View scroll map to see scroll depth
- Watch recorded session (if enabled)
- Verify user privacy is protected
- Check insights from heatmap data

### Step 14.8: Implement A/B Testing Framework

**Instructions:**
- Choose A/B testing solution (Google Optimize, VWO, or custom)
- Install testing script
- Set up test framework in Nuxt
- Create test for key pages (e.g., CTA button color)
- Define test variants
- Set test duration and traffic split
- Track test results in analytics
- Document winning variants

**Validation Test:**
- Create simple A/B test (button color)
- Verify variants are served correctly (50/50 split)
- Check that variant is consistent for returning users
- Track conversions for each variant
- View test results in testing tool
- Stop test and implement winner
- Verify no flickering on page load
- Test with multiple concurrent experiments

### Step 14.9: Create SEO Audit Checklist

**Instructions:**
- Document SEO checklist:
  - Title tags (unique, under 60 chars)
  - Meta descriptions (unique, under 160 chars)
  - H1 tags (one per page, descriptive)
  - Image alt text (descriptive, keyword-rich)
  - Internal linking strategy
  - Mobile-friendliness
  - Page speed (Core Web Vitals)
  - HTTPS enabled
  - XML sitemap
  - Robots.txt
- Run automated SEO audit
- Fix identified issues
- Schedule regular audits (monthly)

**Validation Test:**
- Run SEO audit with Screaming Frog or similar tool
- Check all pages have unique title tags
- Verify meta descriptions are present and unique
- Check H1 tags on all pages
Verify all images have alt text
- Test mobile-friendliness with Google tool
- Run Lighthouse audit for SEO score
- Check sitemap is accessible and valid
- Review robots.txt for correctness
- Document and prioritize fixes

### Step 14.10: Implement Email Marketing Integration

**Instructions:**
- Choose email marketing platform (Mailchimp, SendGrid, or self-hosted Listmonk)
- Integrate API with Nuxt backend
- Sync newsletter subscribers from Strapi
- Create email templates for:
  - Welcome email
  - Order confirmation
  - Shipping notification
  - Abandoned cart reminder
  - Product recommendations
  - Win-back campaigns
- Set up automated email workflows
- Implement UTM tracking for email links
- Add unsubscribe functionality

**Validation Test:**
- Subscribe to newsletter and verify welcome email
- Complete order and verify confirmation email
- Test abandoned cart email workflow
- Click email links and verify UTM parameters
- Unsubscribe and verify no more emails sent
- Check email templates render correctly in various clients
- Verify subscriber sync from Strapi
- Test automated workflow triggers

---

## Phase 15: Testing & Quality Assurance

### Step 15.1: Set Up Unit Testing

**Instructions:**
- Configure Vitest for Nuxt project
- Create test setup file with global mocks
- Write unit tests for:
  - Pinia stores (cart, auth, products)
  - Composables (API helpers, utilities)
  - Utility functions (price formatting, date formatting)
  - Form validation logic
- Aim for 80%+ code coverage on business logic
- Set up test scripts in package.json
- Configure CI to run tests on every commit

**Configure Coverage Thresholds:**

Create `vitest.config.ts` with coverage requirements:

```typescript
import { defineConfig } from 'vitest/config'
import nuxt from './.nuxt'

export default defineConfig({
  test: {
    globals: true,
    environment: 'nuxt',
    setupFiles: ['test/setup.ts'],
    coverage: {
      provider: 'v8',
      reporter: ['text', 'json', 'html', 'lcov'],
      
      // Global thresholds (must meet minimum)
      thresholds: {
        lines: 80,
        functions: 80,
        branches: 75,
        statements: 80,
      },
      
      // Component-specific targets
      custom: {
        'stores/**': {
          statements: 90,  // Critical business logic
          branches: 85,
          functions: 90,
          lines: 90,
        },
        'composables/**': {
          statements: 85,  // API and utility logic
          branches: 80,
          functions: 85,
          lines: 85,
        },
        'utils/**': {
          statements: 80,
          branches: 75,
          functions: 80,
          lines: 80,
        },
        'components/common/**': {
          statements: 70,  // UI components
          branches: 65,
          functions: 70,
          lines: 70,
        },
        'components/product/**': {
          statements: 75,
          branches: 70,
          functions: 75,
          lines: 75,
        },
      },
      
      exclude: [
        '**/*.config.ts',
        '**/*.config.js',
        '**/types/**',
        '**/*.d.ts',
        '**/test/**',
        '**/*.spec.ts',
        '**/*.test.ts',
        '**/node_modules/**',
        '**/.nuxt/**',
        '**/dist/**',
        '**/.output/**',
      ],
    },
  },
})
```

**Coverage Targets by File Type:**

- **Critical Path (90%+ coverage required)**:
  - Cart store: 95%+ (payment flow dependencies)
  - Auth store: 95%+ (security-critical)
  - Checkout composables: 90%+
  - Payment utilities: 95%+
  
- **Business Logic (85%+ coverage)**:
  - Product store: 85%+
  - API composables (useMedusa, useStrapi): 85%+
  - Search composables: 85%+
  - Filter logic: 85%+
  
- **UI Components (70%+ coverage)**:
  - Button, Input, Select: 75%+
  - Product cards: 75%+
  - Cart components: 75%+
  - Common UI: 70%+

- **Pages (60%+ coverage or integration tests)**:
  - Integration tests preferred over unit tests for pages
  - Focus on critical user flows

**Coverage Monitoring:**
- Add coverage badges to README.md
- Configure CI to fail if coverage drops below thresholds
- Set up coverage reporting in PR comments
- Track coverage trends over time

**Validation Test:**
- Run `pnpm test:coverage` and verify all thresholds are met
- Check coverage report highlights uncovered lines
- Verify CI rejects PRs that drop coverage
- Test that mocks work correctly
- Verify async tests handle promises properly
- Run tests in watch mode during development
- Check test execution speed (< 30 seconds for unit tests)
- Verify tests are isolated (no shared state)
- Review coverage HTML report to identify gaps
- Ensure critical paths (cart, auth, payments) have near 100% coverage

### Step 15.2: Set Up Component Testing

**Instructions:**
- Install @nuxt/test-utils for component testing
- Create component test files for:
  - ProductCard component
  - Button component
  - Cart component
  - Search bar
  - Form components (input, select)
- Test component rendering
- Test user interactions (click, type, submit)
- Test prop variations
- Test emitted events
- Test conditional rendering

**Validation Test:**
- Run component tests and verify all pass
- Test ProductCard with various product data
- Simulate button clicks and verify events
- Test form validation in components
- Verify conditional rendering (loading states, errors)
- Test responsive behavior (viewport changes)
- Check component accessibility in tests
- Verify snapshot tests detect changes

### Step 15.3: Set Up End-to-End Testing

**Instructions:**
- Install Playwright for e2e testing
- Configure test browsers (Chromium, Firefox, WebKit)
- Write e2e test scenarios:
  - User registration and login flow
  - Product browsing and filtering
  - Add to cart and checkout flow
  - Order completion with test payment
  - Account management
  - Search functionality
- Set up test data fixtures
- Configure parallel test execution
- Add video recording for failed tests

**Validation Test:**
- Run e2e test suite and verify all pass
- Check test runs in all configured browsers
- Verify test data is properly set up
- Review video recordings of test runs
- Test failure detection and reporting
- Check test execution time (should be < 10 minutes)
- Verify tests clean up after themselves
- Test in CI environment

### Step 15.4: Perform Cross-Browser Testing

**Instructions:**
- Test site in major browsers:
  - Chrome (latest 2 versions)
  - Firefox (latest 2 versions)
  - Safari (latest 2 versions)
  - Edge (latest version)
- Test mobile browsers:
  - Safari iOS (latest)
  - Chrome Android (latest)
- Check for browser-specific issues:
  - CSS rendering differences
  - JavaScript compatibility
  - Form input behavior
  - Payment flow
- Use BrowserStack or similar for testing
- Document browser support matrix

**Validation Test:**
- Complete full user journey in each browser
- Test checkout flow end-to-end
- Verify animations work smoothly
- Check responsive layouts
- Test form submissions
- Verify payment integration works
- Test CSS grid and flexbox layouts
- Check web fonts render correctly

### Step 15.5: Perform Accessibility Testing

**Instructions:**
- Run automated accessibility audit with axe DevTools
- Test keyboard navigation on all pages
- Verify screen reader compatibility (NVDA, JAWS, VoiceOver)
- Check color contrast ratios (WCAG AA standard)
- Test with browser zoom at 200%
- Verify focus indicators are visible
- Test form error announcements
- Check ARIA labels are correct
- Test skip links and landmarks

**Validation Test:**
- Run axe audit and fix all critical issues
- Navigate site using only keyboard (no mouse)
- Use screen reader and verify content is readable
- Check contrast with color contrast analyzer
- Zoom to 200% and verify layout doesn't break
- Tab through forms and verify focus order
- Trigger form errors and verify screen reader announces
- Verify all interactive elements are accessible
- Test with Windows High Contrast mode

### Step 15.6: Perform Security Testing

**Instructions:**
- Run security audit with npm audit
- Test for common vulnerabilities:
  - SQL injection (try malicious inputs)
  - XSS (cross-site scripting)
  - CSRF (cross-site request forgery)
  - Broken authentication
  - Sensitive data exposure
- Test payment security (PCI compliance)
- Verify HTTPS is enforced
- Test session management
- Check for exposed API keys
- Verify file upload security
- Test rate limiting

**Validation Test:**
- Run `npm audit` and fix vulnerabilities
- Attempt SQL injection in search/forms
- Try XSS payloads in user inputs
- Verify CSRF tokens on forms
- Test password storage (bcrypt hashing)
- Check payment data never touches server (Stripe handles)
- Verify HTTP redirects to HTTPS
- Test session timeout and renewal
- Scan environment variables for exposed secrets
- Test file upload with malicious files

### Step 15.7: Perform Load Testing

**Instructions:**
- Choose load testing tool (k6, Artillery, or Apache JMeter)
- Create load test scenarios:
  - Homepage browsing (100 concurrent users)
  - Product searching (50 concurrent users)
  - Checkout flow (25 concurrent users)
  - API endpoints stress test
- Set performance targets:
  - Response time < 500ms for 95th percentile
  - Error rate < 1%
  - Throughput > 100 requests/second
- Run tests against staging environment
- Identify bottlenecks
- Optimize slow endpoints

**Validation Test:**
- Run load test with 100 concurrent users
- Verify response times meet targets
- Check error rate stays below 1%
- Monitor server resources (CPU, memory, network)
- Identify slowest endpoints
- Test database connection pool limits
- Verify caching reduces database load
- Test auto-scaling triggers (if using cloud)

### Step 15.8: Perform Mobile Testing

**Instructions:**
- Test on real devices:
  - iPhone (latest 2 models)
  - Android (Samsung, Pixel)
  - iPad/tablets
- Test mobile-specific features:
  - Touch interactions (tap, swipe, pinch-zoom)
  - Mobile keyboards
  - Orientation changes (portrait/landscape)
  - Mobile payment methods (Apple Pay, Google Pay)
  - PWA installation
  - Offline functionality
- Test on different screen sizes
- Check mobile performance (3G/4G)

**Validation Test:**
- Complete checkout on mobile device
- Test touch gestures (swipe gallery, pinch zoom)
- Rotate device and verify layout adapts
- Test Apple Pay/Google Pay integration
- Install PWA and verify offline mode
- Test on slow network (3G throttling)
- Check mobile-specific CSS
- Verify viewport meta tag is correct

### Step 15.9: Create QA Checklist

**Instructions:**
- Document comprehensive QA checklist:
  - Functionality: All features work as expected
  - Usability: Clear navigation, intuitive interface
  - Content: No typos, correct information
  - Compatibility: Works in all supported browsers
  - Performance: Fast load times, smooth animations
  - Security: No vulnerabilities, secure data handling
  - Accessibility: Keyboard navigation, screen reader support
  - SEO: Meta tags, structured data, sitemap
  - Responsive: Works on all screen sizes
  - Error handling: Graceful error messages
- Assign testing responsibilities
- Schedule regular QA cycles

**Validation Test:**
- Complete full QA checklist
- Document all found issues
- Prioritize issues (critical, high, medium, low)
- Create tickets for each issue
- Retest after fixes
- Verify no regressions introduced
- Sign off on completed testing
- Archive QA reports

### Step 15.10: Set Up Continuous Integration

**Instructions:**
- Configure GitHub Actions (or similar CI)
- Create CI pipeline:
  - Install dependencies
  - Run linter (ESLint)
  - Run type checker (TypeScript)
  - Run unit tests
  - Run component tests
  - Build production bundle
  - Run Lighthouse CI
  - Deploy to staging (on main branch)
- Set up branch protection (require CI pass)
- Add status badges to README
- Configure notifications for failures

**Validation Test:**
- Push code and verify CI runs
- Break a test and verify CI fails
- Fix test and verify CI passes
- Check that failed CI blocks merge
- Verify Lighthouse scores meet thresholds
- Test staging deployment after merge
- Check notification for CI failure
- Verify CI runs in reasonable time (< 10 minutes)

---

## Phase 16: Deployment & DevOps

### Step 16.1: Set Up Production Environment

**Instructions:**
- Choose hosting provider (DigitalOcean, AWS, GCP, or Hetzner)
- Provision servers or containers:
  - Web server for Nuxt.js (Node.js)
  - Application server for Medusa.js
  - CMS server for Strapi
  - PostgreSQL database server
  - Redis cache server
  - MeiliSearch server
- Configure firewalls and security groups
- Set up SSL certificates (Let's Encrypt)
- Configure domain DNS records
- Set up server monitoring

**Validation Test:**
- SSH into servers and verify access
- Check firewall rules are configured
- Verify SSL certificates are installed
- Test domain resolution
- Check all services are running
- Verify inter-service communication
- Test database connections
- Check server monitoring is active

### Step 16.2: Configure Docker Production Setup

**Instructions:**
- Create production `docker-compose.yml`
- Configure services with production settings:
  - Environment variables from secrets
  - Resource limits (CPU, memory)
  - Health checks
  - Restart policies
  - Volume mounts for persistence
  - Network isolation
- Set up Docker Swarm or Kubernetes (optional)
- Configure logging drivers
- Set up container orchestration

**Validation Test:**
- Deploy with production docker-compose
- Verify all containers start successfully
- Check health checks pass
- Test automatic restart after failure
- Verify resource limits are enforced
- Check logs are being collected
- Test container networking
- Verify volumes persist data

### Step 16.3: Set Up Database Backups

**Instructions:**
- Configure automated PostgreSQL backups
- Set backup schedule (daily at 2 AM)
- Store backups in secure location (S3-compatible storage)
- Implement backup retention policy (30 days)
- Encrypt backups
- Document restore procedure
- Set up backup monitoring and alerts
- Test backup restoration regularly

**Validation Test:**
- Run manual backup and verify file creation
- Check backup file is encrypted
- Upload backup to storage location
- Perform test database restoration
- Verify restored data integrity
- Test automated backup schedule
- Check backup alerts are working
- Verify old backups are deleted per retention policy

### Step 16.4: Configure CDN

**Instructions:**
- Set up Cloudflare CDN (or alternative)
- Configure DNS to route through CDN
- Set up caching rules:
  - Static assets: cache for 1 year
  - Images: cache for 1 month
  - API responses: cache per endpoint
  - HTML: cache for 1 hour with revalidation
- Enable image optimization
- Configure security rules (WAF, DDoS protection)
- Set up SSL/TLS (Full Strict mode)
- Enable HTTP/2 and Brotli compression

**Validation Test:**
- Access site through CDN and verify it works
- Check response headers for cache status
- Verify images are served from CDN
- Test image optimization (WebP conversion)
- Trigger security rule and verify blocking
- Check SSL/TLS is configured correctly
- Verify Brotli compression is active
- Test CDN cache purge functionality

### Step 16.5: Set Up Environment Variables

**Instructions:**
- Create production `.env` files for each service
- Use secure secrets management (never commit to Git)
- Configure environment variables:
  - Database credentials
  - API keys (Stripe, Medusa, etc.)
  - JWT secrets
  - CDN URLs
  - Email service credentials
  - Analytics IDs
- Use environment variable management tool (Doppler, AWS Secrets Manager)
- Document all required environment variables
- Rotate secrets regularly

**Validation Test:**
- Deploy with production environment variables
- Verify services connect to correct resources
- Check API keys are valid and working
- Test that secrets are not exposed in logs
- Verify environment variables are loaded correctly
- Test secret rotation procedure
- Check that development secrets don't leak to production
- Verify documentation is complete

### Step 16.5.5: Environment Configuration Matrix

**Instructions:**
- Create environment configuration documentation showing differences between dev/staging/prod

**Configuration Matrix:**

Create `docs/environment-configuration.md`:

```markdown
# Environment Configuration Matrix

## Service Configuration Comparison

| Feature | Development | Staging | Production |
|---------|-------------|---------|------------|
| **Database** | Local PostgreSQL | Managed DB (Cloud) | Managed DB (High Availability) |
| **Redis** | Local Docker | ElastiCache (t2.micro) | ElastiCache (cache.r6g.large) |
| **MeiliSearch** | Local Docker | Managed Instance | Managed Instance (XL) |
| **Stripe** | Test Mode | Test Mode | Live Mode |
| **Email** | MailHog/Console | SendGrid Dev | SendGrid Production |
| **CDN** | Disabled | Cloudflare | Cloudflare (Pro) |
| **SSL** | Self-signed | Let's Encrypt | Let's Encrypt + HSTS |
| **Analytics** | Disabled | Plausible | Plausible + GA4 |
| **Error Tracking** | Console logs | Sentry (dev project) | Sentry (prod project) |
| **Logging Level** | Debug | Info | Warning |
| **Cache TTL** | 0 (disabled) | 5 minutes | 1 hour |
| **Rate Limiting** | Disabled | Permissive (high limits) | Strict (lower limits) |
| **API Caching** | Disabled | Enabled | Aggressive caching |
| **Image Optimization** | Local Sharp | Cloudflare Images | Cloudflare Images |
| **Monitoring** | None | Basic | Advanced (dashboards) |
| **Backups** | Manual | Daily automated | Continuous + daily full |
```

**Environment-Specific `.env` Files:**

**`.env.development.example`:**
```bash
# Database
DATABASE_URL=postgresql://medusa_user:password@localhost:5432/ecommerce_db_dev

# Medusa
MEDUSA_BACKEND_URL=http://localhost:9000
MEDUSA_ADMIN_URL=http://localhost:7001

# Strapi
STRAPI_URL=http://localhost:1337
STRAPI_API_KEY=dev_api_key

# MeiliSearch
MEILISEARCH_URL=http://localhost:7700

# Stripe (Test Mode)
STRIPE_PUBLISHABLE_KEY=pk_test_...
STRIPE_SECRET_KEY=sk_test_...

# Email (Console)
EMAIL_FROM=noreply@localhost
EMAIL_PROVIDER=console

# Logging
LOG_LEVEL=debug

# Features
ENABLE_CACHE=false
ENABLE_RATE_LIMIT=false
```

**`.env.staging.example`:**
```bash
# Database (Managed)
DATABASE_URL=postgresql://user:pass@staging-db.example.com:5432/ecommerce_staging

# Medusa
MEDUSA_BACKEND_URL=https://api-staging.example.com
MEDUSA_ADMIN_URL=https://admin-staging.example.com

# Strapi
STRAPI_URL=https://cms-staging.example.com
STRAPI_API_KEY=staging_api_key

# MeiliSearch (Managed)
MEILISEARCH_URL=https://search-staging.example.com
MEILISEARCH_API_KEY=staging_key

# Stripe (Test Mode - still testing)
STRIPE_PUBLISHABLE_KEY=pk_test_...
STRIPE_SECRET_KEY=sk_test_...

# Email (SendGrid)
EMAIL_FROM=orders@example.com
EMAIL_PROVIDER=sendgrid
SENDGRID_API_KEY=sg_...

# CDN
CDN_URL=https://cdn.example.com

# Logging
LOG_LEVEL=info

# Monitoring
SENTRY_DSN=https://xxx@xxx.ingest.sentry.io/xxx

# Features
ENABLE_CACHE=true
ENABLE_RATE_LIMIT=true
RATE_LIMIT_MAX=1000
```

**`.env.production.example`:**
```bash
# Database (High Availability)
DATABASE_URL=postgresql://user:pass@prod-db-01.example.com:5432/ecommerce_prod

# Medusa (with load balancer)
MEDUSA_BACKEND_URL=https://api.example.com
MEDUSA_ADMIN_URL=https://admin.example.com

# Strapi
STRAPI_URL=https://cms.example.com
STRAPI_API_KEY=prod_api_key

# MeiliSearch (Managed XL)
MEILISEARCH_URL=https://search.example.com
MEILISEARCH_API_KEY=prod_key

# Stripe (LIVE Mode)
STRIPE_PUBLISHABLE_KEY=pk_live_...
STRIPE_SECRET_KEY=sk_live_...

# Email (SendGrid Production)
EMAIL_FROM=orders@example.com
EMAIL_PROVIDER=sendgrid
SENDGRID_API_KEY=sg_...

# CDN
CDN_URL=https://cdn.example.com

# SSL
SSL_CERT_PATH=/etc/letsencrypt/live/example.com/fullchain.pem

# Logging
LOG_LEVEL=warn

# Monitoring
SENTRY_DSN=https://xxx@xxx.ingest.sentry.io/xxx
SENTRY_ENVIRONMENT=production

# Analytics
PLAUSIBLE_DOMAIN=example.com
GA4_MEASUREMENT_ID=G-XXXXXXXXXX

# Features
ENABLE_CACHE=true
CACHE_TTL=3600
ENABLE_RATE_LIMIT=true
RATE_LIMIT_MAX=100
```

**Validation Test:**
- ✅ Each environment has separate `.env.example` file
- ✅ Switching between environments works correctly
- ✅ No production credentials in non-prod environments
- ✅ Rate limiting configured appropriately per environment
- ✅ Logging levels match environment (dev: debug, prod: warn)
- ✅ Cache settings appropriate for each environment
- ✅ SSL configured differently (dev: self-signed, prod: Let's Encrypt)
- ✅ Monitoring active in staging and production

### Step 16.6: Configure Logging and Monitoring

**Instructions:**
- Set up centralized logging (Loki, ELK stack, or cloud provider)
- Configure application logging:
  - Error logs (with stack traces)
  - Access logs (requests, response times)
  - Security logs (failed logins, suspicious activity)
  - Performance logs (slow queries, API latency)
- Set up monitoring dashboards (Grafana)
- Configure metrics collection (Prometheus)
- Set up alerts for:
  - High error rates
  - Slow response times
  - High CPU/memory usage
  - Failed health checks
  - Low disk space
- Create on-call rotation

**Validation Test:**
- Generate test logs and verify they're collected
- View logs in centralized logging system
- Check monitoring dashboard displays metrics
- Trigger an alert condition and verify notification
- Review error logs for sensitive data exposure
- Test log retention policy
- Verify metrics are accurate
- Test alert escalation

### Step 16.7: Set Up Uptime Monitoring

**Instructions:**
- Configure uptime monitoring service (UptimeRobot, Pingdom, or self-hosted Uptime Kuma)
- Monitor critical endpoints:
  - Homepage
  - Product API
  - Checkout API
  - Admin panel
  - Payment webhook
- Set check interval (1-5 minutes)
- Configure multi-location monitoring
- Set up status page (public or internal)
- Configure incident alerts (email, SMS, Slack)
- Document incident response procedures

**Validation Test:**
- Verify all endpoints are being monitored
- Check monitoring frequency is correct
- Simulate downtime and verify alert is sent
- Check status page shows correct status
- Test multi-location monitoring
- Verify alert notifications are received
- Test incident response workflow
- Check historical uptime data

### Step 16.8: Implement Blue-Green Deployment

**Instructions:**
- Set up two identical production environments (Blue and Green)
- Configure load balancer to route traffic
- Create deployment script:
  - Deploy new version to inactive environment
  - Run smoke tests on inactive environment
  - Switch traffic to new environment
  - Keep old environment running for rollback
- Implement automated rollback on failure
- Set up deployment notifications
- Document deployment procedure
- Schedule zero-downtime deployment windows

**Validation Test:**
- Deploy to blue environment while green is active
- Verify blue environment is not receiving traffic
- Run smoke tests on blue environment
- Switch traffic to blue environment
- Verify traffic is now on blue
- Test rollback to green environment
- Verify zero downtime during switch
- Check deployment notifications sent

### Step 16.9: Set Up Staging Environment

**Instructions:**
- Create staging environment matching production
- Use separate database with test data
- Configure staging domain (staging.domain.com)
- Use test API keys (Stripe test mode, etc.)
- Set up CI/CD to auto-deploy to staging
- Implement staging authentication (basic auth or IP whitelist)
- Sync production data to staging periodically (sanitized)
- Document staging access procedures

**Validation Test:**
- Access staging environment
- Verify it matches production configuration
- Test with staging database
- Complete checkout with test credit card
- Verify staging uses test API keys
- Check CI auto-deploys to staging on commits
- Test authentication requirement
- Verify production data is not mixed with staging

### Step 16.10: Create Deployment Checklist

**Instructions:**
- Document comprehensive deployment checklist:
  - Pre-deployment:
    - Run full test suite
    - Review and merge all PRs
    - Update changelog
    - Notify team of deployment
    - Back up production database
  - Deployment:
    - Deploy to staging first
    - Run smoke tests
    - Deploy to production
    - Verify health checks
    - Monitor error rates
  - Post-deployment:
    - Run post-deployment tests
    - Check monitoring dashboards
    - Verify critical flows work
    - Update documentation
    - Send deployment notification
  - Rollback (if needed):
    - Switch to previous environment
    - Restore database backup
    - Notify team
    - Document issues
- Assign roles and responsibilities
- Create deployment schedule (off-peak hours)

**Validation Test:**
- Follow deployment checklist completely
- Verify each step is completed
- Document any skipped steps
- Check all stakeholders are notified
- Verify smoke tests pass
- Monitor for 1 hour post-deployment
- Review deployment metrics
- Update checklist based on lessons learned

---

## Final Steps & Launch

### Step 17.1: Perform Pre-Launch Security Audit

**Instructions:**
- Run full security scan with tools (OWASP ZAP, Burp Suite)
- Review all authentication flows
- Check for exposed sensitive data
- Verify all inputs are validated and sanitized
- Test for common vulnerabilities (OWASP Top 10)
- Review third-party dependencies for vulnerabilities
- Check SSL/TLS configuration
- Verify GDPR compliance measures
- Review data retention policies
- Document security measures

**Validation Test:**
- Complete security scan and fix all high/critical issues
- Test authentication bypass attempts
- Verify no API keys or secrets in client code
- Test all form inputs with malicious payloads
- Check dependency vulnerability report
- Test SSL configuration with SSL Labs
- Verify cookie consent implementation
- Test data export/deletion features
- Review security documentation

### Step 17.2: Perform Pre-Launch Performance Audit

**Instructions:**
- Run Lighthouse audits on all key pages
- Verify Core Web Vitals meet targets:
  - LCP < 2.5s
  - FID < 100ms
  - CLS < 0.1
- Test on slow 3G network
- Run load tests with expected traffic
- Check database query performance
- Verify CDN caching is working
- Test image optimization
- Check JavaScript bundle sizes
- Monitor server resource usage
- Document performance baselines

**Validation Test:**
- Achieve Lighthouse score > 90 on all metrics
- Verify Core Web Vitals are in "Good" range
- Complete checkout flow on 3G successfully
- Run load test with 500 concurrent users
- Check no slow database queries (> 100ms)
- Verify 90%+ cache hit rate on CDN
- Test images load in WebP/AVIF format
- Verify main bundle < 200KB
- Check server resources under 70% usage
- Document all performance metrics

### Step 17.3: Complete Content Review

**Instructions:**
- Review all site copy for typos and grammar
- Verify product descriptions are complete
- Check all images have proper alt text
- Review legal pages (terms, privacy, cookies)
- Verify contact information is correct
- Check all links work (no 404s)
- Review email templates
- Verify social media links
- Check translation quality (if multi-language)
- Get stakeholder sign-off on content

**Validation Test:**
- Run spell checker on all pages
- Verify at least 20 products with complete data
- Check every image has descriptive alt text
- Have legal review terms and privacy policy
- Test contact form and verify emails received
- Run broken link checker
- Send test emails from all templates
- Test social media links open correctly
- Review translations with native speakers
- Document content approval

### Step 17.4: Set Up Customer Support

**Instructions:**
- Create customer support email (support@domain.com)
- Set up ticketing system (Zendesk, Freshdesk, or osTicket)
- Document support procedures
- Create FAQs from common questions
- Set up live chat hours (if applicable)
- Train support team on:
  - Product information
  - Order management
  - Return procedures
  - Common technical issues
- Create support response templates
- Set up support metrics tracking
- Define SLAs (response time, resolution time)

**Validation Test:**
- Send test support email and verify receipt
- Create test ticket and verify workflow
- Review support documentation completeness
- Test FAQ search functionality
- Verify live chat hours are displayed
- Test support team's product knowledge
- Use support templates for common scenarios
- Check support metrics dashboard
- Verify SLAs are documented and understood

### Step 17.5: Create User Documentation

**Instructions:**
- Write user guides:
  - How to create an account
  - How to place an order
  - How to track an order
  - How to return a product
  - How to use gift cards
  - How to manage wishlist
- Create video tutorials (optional)
- Document common issues and solutions
- Add help sections throughout site (tooltips, info icons)
- Create printable guides (PDF)
- Make documentation searchable
- Translate documentation if multi-language

**Validation Test:**
- Follow each user guide step-by-step
- Verify all screenshots are current
- Test video tutorials play correctly
- Search documentation and verify results
- Download PDFs and verify formatting
- Have non-technical user test guides
- Check translations are accurate
- Verify help sections are contextual

### Step 17.6: Plan Launch Communication

**Instructions:**
- Create launch announcement:
  - Email to newsletter subscribers
  - Social media posts (teaser campaign)
  - Press release (if applicable)
  - Blog post announcement
- Prepare marketing materials
- Set up launch day promotions (discount codes)
- Schedule social media posts
- Notify partners/affiliates
- Create launch day monitoring plan
- Prepare customer service for increased volume
- Document launch timeline

**Validation Test:**
- Review all launch communications for accuracy
- Schedule email sends with correct segments
- Verify social media posts are scheduled
- Test discount codes work correctly
- Confirm partner notifications sent
- Review launch day monitoring checklist
- Verify support team is briefed and staffed
- Confirm all stakeholders have timeline

### Step 17.7: Perform Soft Launch

**Instructions:**
- Release site to limited audience (beta users, employees, friends)
- Collect feedback on:
  - User experience
  - Performance
  - Bugs or issues
  - Unclear instructions
  - Missing features
- Monitor analytics and error logs closely
- Make minor adjustments based on feedback
- Test high-traffic scenarios
- Verify payment processing works flawlessly
- Check email delivery rates
- Prepare for full launch

**Validation Test:**
- Send soft launch invitations to beta group
- Collect feedback from at least 20 users
- Review and prioritize feedback
- Fix any critical issues found
- Process test orders end-to-end
- Verify analytics tracking is accurate
- Check error logs for unusual issues
- Confirm payment processing works correctly
- Verify all emails delivered successfully

### Step 17.8: Execute Full Launch

**Instructions:**
- Remove staging authentication
- Update DNS to point to production
- Enable CDN globally
- Send launch announcement emails
- Post on social media
- Monitor site performance closely
- Watch for traffic spikes
- Monitor error rates and fix issues quickly
- Respond to customer inquiries promptly
- Track launch metrics:
  - Traffic
  - Conversions
  - Revenue
  - Support tickets
- Celebrate with team!

**Validation Test:**
- Verify site is accessible to everyone
- Check DNS propagation worldwide
- Monitor server resources in real-time
- Review error logs every hour
- Check conversion funnel completion rates
- Verify payment processing works under load
- Monitor support ticket volume
- Track key metrics on dashboard
- Check social media engagement
- Verify launch objectives are met

### Step 17.9: Post-Launch Monitoring (First 48 Hours)

**Instructions:**
- Assign team members to monitor shifts
- Watch key metrics:
  - Site uptime (should be 99.9%+)
  - Response times
  - Error rates
  - Conversion rates
  - Cart abandonment
  - Support tickets
- Fix critical issues immediately
- Respond to all support inquiries < 2 hours
- Monitor social media for feedback
- Check payment processing success rate
- Review analytics for user behavior
- Document all issues and resolutions

**Validation Test:**
- Maintain uptime > 99.9%
- Keep response times < 1s for 95th percentile
- Error rate < 1%
- Process at least 10 successful orders
- Respond to all support inquiries within SLA
- No critical bugs reported
- Payment success rate > 98%
- Positive sentiment on social media
- Document all issues encountered

### Step 17.10: Conduct Post-Launch Review

**Instructions:**
- Schedule team retrospective meeting
- Review launch metrics vs. objectives
- Identify what went well
- Identify areas for improvement
- Document lessons learned
- Update deployment procedures based on learnings
- Plan for immediate iterations (bug fixes)
- Prioritize feature enhancements for next sprint
- Thank and recognize team contributions
- Plan ongoing maintenance and optimization

**Validation Test:**
- Conduct retrospective with all team members
- Document meeting outcomes
- Create action items from feedback
- Update documentation with lessons learned
- Create prioritized backlog for improvements
- Schedule follow-up meetings
- Verify team morale is positive
- Plan celebration of launch success

---

## Ongoing Maintenance & Optimization

### Post-Launch Activities

**Weekly Tasks:**
- Review analytics and conversion rates
- Check for new errors in logs
- Monitor site performance metrics
- Review customer feedback and support tickets
- Update product inventory
- Check for security vulnerabilities
- Test new products added
- Review and respond to reviews

**Monthly Tasks:**
- Run full SEO audit
- Review and optimize slow pages
- Update content (blog posts, promotions)
- Review and adjust marketing campaigns
- Analyze user behavior patterns
- Test and optimize conversion funnels
- Review and optimize ad spend
- Plan new features based on user feedback

**Quarterly Tasks:**
- Major dependency updates
- Comprehensive security audit
- Performance optimization sprint
- UX/UI improvements based on data
- A/B test new features
- Review and update legal documents
- Plan seasonal campaigns
- Team training and knowledge sharing

---

## Success Criteria

The implementation is considered successful when:

1. **Functionality**: All features from the sitemap work correctly
2. **Performance**: Lighthouse score > 90, Core Web Vitals in "Good" range
3. **Security**: No critical vulnerabilities, PCI compliant
4. **Accessibility**: WCAG 2.1 AA compliant
5. **SEO**: All pages indexed, rich results showing in search
6. **Conversion**: Checkout completion rate > 60%
7. **Stability**: Uptime > 99.9%, error rate < 1%
8. **User Satisfaction**: Positive feedback, low bounce rate
9. **Business Goals**: Meeting sales/revenue targets
10. **Team Readiness**: Team can maintain and enhance the platform

---

## Documentation Deliverables

Ensure the following documentation exists:

- [ ] Architecture documentation (this file)
- [ ] API documentation (all endpoints)
- [ ] Deployment procedures
- [ ] Troubleshooting guide
- [ ] User guides (customer-facing)
- [ ] Admin guides (internal)
- [ ] Security procedures
- [ ] Incident response plan
- [ ] Backup and recovery procedures
- [ ] Monitoring and alerting setup
- [ ] Performance optimization guide
- [ ] SEO checklist
- [ ] Testing procedures
- [ ] Code style guide
- [ ] Git workflow documentation

---

## Project Timeline & Dependencies

### Executive Summary

**Total Estimated Timeline:** 16-24 weeks with a team of 3-4 developers  
**MVP Launch:** 16-20 weeks  
**Full Feature Set:** 20-24 weeks  
**Critical Path Length:** 24 weeks (sequential phases)

### Sprint Breakdown

**Sprint 1-2 (Weeks 1-4): Foundation & Setup**
- Phase -1: Project Kickoff (Week 1)
- Phase 0: Infrastructure & Tools (Week 2)
- Phase 1: Medusa Backend (Weeks 2-3)
- Phase 2: Strapi CMS (Weeks 2-3) 
- Phase 3: Nuxt Foundation (Weeks 3-4)

**Deliverable:** Basic site running, all services connected, design system implemented

**Sprint 3-5 (Weeks 5-10): Core Frontend**
- Phase 4: State Management & API (Weeks 5-6)
- Phase 5: Search Implementation (Week 6)
- Phase 5.5: System Integration (Week 7)
- Phase 6: Homepage & Product Listing (Weeks 7-8)

**Deliverable:** Browseable catalog with search and filtering

**Sprint 6-8 (Weeks 11-16): Commerce Features**
- Phase 7: Product Detail Pages (Weeks 11-12)
- Phase 8: Cart & Checkout (Weeks 12-13)
- Phase 9: User Auth & Account (Weeks 13-14)
- Phase 10: Payment Integration (Weeks 14-15)

**Deliverable:** Complete e-commerce flow end-to-end

**Sprint 9-10 (Weeks 17-20): Content & Advanced**
- Phase 10: Payment Testing (Week 16)
- Phase 11: Content Pages & Blog (Weeks 16-17)
- Phase 12: Advanced Features (Weeks 17-18)

**Deliverable:** Enhanced features and content

**Sprint 11-12 (Weeks 21-24): Polish & Launch**
- Phase 13: Performance Optimization (Weeks 19-20)
- Phase 14: SEO & Analytics (Week 20-21)
- Phase 15: Testing & QA (Weeks 21-22)
- Phase 16: Deployment (Weeks 22-23)
- Soft Launch (Week 24)
- Full Launch (Week 25+)

**Deliverable:** Production-ready, high-performing, tested e-commerce platform

### Critical Success Factors

**Week 1-4: Foundation Must Be Solid**
- ✅ All three services (Medusa, Strapi, Nuxt) running locally
- ✅ Database schemas created and tested
- ✅ Design system implemented in Tailwind
- ✅ Team communication protocols established
- ✅ Sample data (20 products) created

**Week 5-10: Core Functionality Must Work**
- ✅ Products display and are searchable
- ✅ Filters and sorting functional
- ✅ Cart state management working
- ✅ API integration stable

**Week 11-16: Commerce Must Function**
- ✅ Users can register and login
- ✅ Products can be added to cart
- ✅ Checkout flow completes (with test payment)
- ✅ Orders appear in admin panel

**Week 17-24: Quality Must Be High**
- ✅ Lighthouse scores > 90
- ✅ All critical paths tested
- ✅ Security audit passed
- ✅ Performance benchmarks met

### Risk Mitigation

**High-Risk Areas & Contingencies:**

1. **Payment Integration Complexity**
   - Risk: Stripe integration delays
   - Mitigation: Start early (Week 14), use Stripe test mode extensively
   - Contingency: Simplify to single payment method initially

2. **Performance Below Targets**
   - Risk: Complex animations causing slowdowns
   - Mitigation: Profile early, optimize incrementally
   - Contingency: Disable non-critical animations for MVP

3. **Data Sync Issues**
   - Risk: MeiliSearch not updating on product changes
   - Mitigation: Test sync flow thoroughly, implement retry logic
   - Contingency: Manual reindex command as backup

4. **Scope Creep**
   - Risk: Adding features beyond MVP
   - Mitigation: Strict phase gates, feature freeze at Week 18
   - Contingency: Prioritize launch blockers only

5. **Deployment Issues**
   - Risk: Production deployment failures
   - Mitigation: Practice deployments weekly in staging
   - Contingency: Rollback procedure documented and tested

### Key Milestones

- **Week 4:** All services running, design system live
- **Week 8:** Product catalog and search functional
- **Week 12:** Product pages and cart working
- **Week 16:** Checkout and payments working
- **Week 20:** Content pages and blog live
- **Week 22:** Performance optimized, SEO configured
- **Week 24:** Testing complete, staging ready
- **Week 25:** Launch

### Resource Requirements

**Minimum Team:**
- 1 Backend Developer (Medusa + Strapi)
- 1 Frontend Developer (Nuxt + Components)
- 1 DevOps/Full Stack (Infrastructure + Integration)
- 0.5 Designer (Design System + Mockups)
- 0.5 QA (Testing + Validation)

**Recommended Team:**
- 2 Backend Developers
- 2 Frontend Developers
- 1 DevOps Engineer
- 1 UI/UX Designer
- 1 QA/Tester
- 0.5 Content Creator

### Technology Lock-In

**Why These Specific Versions?**
- **Nuxt 3.10.0**: Stable API, excellent SSR support
- **Medusa 2.0.0**: Most mature opensource e-commerce, actively maintained
- **Strapi 4.17.0**: Best headless CMS for this use case
- **MeiliSearch 1.6.0**: Fastest search, excellent DX
- **PostgreSQL 15.5**: ACID compliance, JSON support, proven reliability

**What NOT to Do:**
- ❌ Don't use `:latest` tags in production
- ❌ Don't upgrade major versions mid-development
- ❌ Don't skip security patches (apply immediately)
- ❌ Don't mix package managers (pnpm only)
- ❌ Don't commit `.env` files

---

**End of Implementation Plan**

This plan provides a comprehensive, step-by-step guide for building a modern e-commerce platform. Each step includes specific instructions and validation tests to ensure correct implementation. Follow the phases sequentially, completing all validation tests before moving to the next phase.

**Quick Start Checklist:**
1. ✅ Review Phase -1 and establish project foundation
2. ✅ Set up all third-party services (Phase 0.7)
3. ✅ Lock in exact technology versions (Phase 0.1)
4. ✅ Extract and implement design system (Phase 3.1.5)
5. ✅ Define product data schema (Phase 1.7.5)
6. ✅ Configure system integrations (Phase 5.5)
7. ✅ Set testing coverage targets (Phase 15.1)
8. ✅ Plan environment configurations (Phase 16.5.5)

**Estimated Timeline**: 16-24 weeks with a team of 3-4 developers

**Good luck with your implementation! 🚀**
