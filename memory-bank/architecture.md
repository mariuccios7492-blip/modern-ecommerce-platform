# Architecture Documentation

This document explains the function of each file and directory in the project.

## Project Structure

```
.
├── backend/              # Medusa.js e-commerce backend
├── frontend/            # Nuxt.js application (to be set up)
├── cms/                 # Strapi CMS (to be set up)
├── memory-bank/         # Project documentation and architecture
├── docs/                # Technical documentation
├── scripts/             # Utility scripts
├── docker-compose.yml   # Infrastructure services configuration
├── .gitignore          # Git ignore rules
└── README.md           # Project overview

```

## Files Created/Modified for Step 1.1

### Infrastructure Files

#### `docker-compose.yml`
**Function:** Defines infrastructure services for the e-commerce platform
- PostgreSQL database (port 5434) - data persistence
- Redis cache (port 6381) - session and cache management
- MeiliSearch (port 7702) - product search engine
- Health checks for all services
- Persistent volumes for data

#### `README.md`
**Function:** Main project documentation and quick start guide
- Project overview and tech stack
- Installation instructions
- Quick start commands
- Links to detailed documentation

#### `.gitignore`
**Function:** Prevents sensitive and generated files from being committed to Git
- Ignores node_modules, .env files
- Ignores build artifacts and logs
- Protects security-sensitive files

### Backend Files (Medusa.js)

#### `backend/medusa-config.ts`
**Function:** Main configuration file for Medusa server
- Database connection configuration
- Redis cache connection
- CORS settings for admin and storefront
- JWT and cookie secrets for authentication
- Project configuration settings

#### `backend/.env`
**Function:** Environment variables for development
- Database connection string (PostgreSQL)
- Redis connection URL
- CORS origins
- JWT secrets
- Port configuration (9001)
- MeiliSearch connection details
- API keys placeholders for Stripe

#### `backend/package.json`
**Function:** Node.js project dependencies and scripts
- Defines project name and version
- Lists dependencies (Medusa, TypeScript, etc.)
- Defines npm scripts (dev, build, start, test)
- Specifies Node.js version requirement

#### `backend/src/`
**Function:** Source code directory
- `src/admin/` - Admin panel customizations
- `src/api/` - API routes (admin and storefront)
- `src/jobs/` - Background job definitions
- `src/links/` - Module link definitions
- `src/modules/` - Custom module implementations
- `src/scripts/` - Utility scripts
- `src/subscribers/` - Event subscribers
- `src/workflows/` - Business workflow definitions

#### `backend/src/index.ts`
**Function:** Application entry point (empty in v2 - uses auto-detection)

#### `backend/tsconfig.json`
**Function:** TypeScript compiler configuration
- Defines TypeScript version and options
- Compiler settings for type checking
- Path aliases for imports

### Documentation Files

#### `docs/step-1.1-summary.md`
**Function:** Initial summary of Step 1.1 setup
- Lists completed tasks
- Configuration details
- Testing instructions
- Prerequisites and setup steps

#### `docs/step-1.1-complete.md`
**Function:** Completion report for Step 1.1
- Summary of all work completed
- Issues resolved
- Database migrations executed
- Validation test results

#### `docs/step-1.1-final-status.md`
**Function:** Final status and access information
- Service URLs and ports
- Configuration files explained
- Validation results
- Troubleshooting guide

#### `docs/ports-configuration.md`
**Function:** Port configuration documentation
- Port mapping table
- Why alternative ports are used
- Connection strings
- Service health information

#### `docs/TROUBLESHOOTING.md`
**Function:** Troubleshooting guide for common issues
- Issue resolution for port conflicts
- Medusa v2 architecture explanation
- Access instructions
- Common problems and solutions

### Memory Bank Files

#### `memory-bank/progress.md`
**Function:** Tracks project progress and completed steps
- Records each completed step
- Issues encountered and resolved
- Files modified/created
- Next steps to take

#### `memory-bank/architecture.md`
**Function:** This file - explains purpose of each file in the project

#### `memory-bank/implementation-plan.md`
**Function:** Detailed implementation plan with step-by-step instructions
- Phase breakdown
- Step-by-step instructions
- Validation tests
- Dependencies and timeline

#### `memory-bank/ecommerce_architecture.md`
**Function:** Technical architecture documentation
- System architecture
- Frontend architecture
- Backend architecture
- Data flow diagrams
- API architecture

#### `memory-bank/ecommerce_final_vision.md`
**Function:** User experience and design vision
- Complete user journey descriptions
- UI mockups and flows
- Interactive behaviors
- Design specifications

#### `memory-bank/ecommerce_sitemap.md`
**Function:** Site structure and routing
- All page routes
- URL patterns
- User flows
- SEO strategy per page

#### `memory-bank/ecommerce_tech_stack.json`
**Function:** Technology choices and versions
- Complete tech stack specification
- Version numbers for all dependencies
- Reasoning behind choices
- Development workflow

## Key Architecture Decisions

### Why These Ports?
- **Port 9001**: Medusa server (9000 used by Saleor)
- **Port 5434**: PostgreSQL (5432/5433 used by other projects)
- **Port 6381**: Redis (6379 used by other projects)
- **Port 7702**: MeiliSearch (7700/7701 used by other projects)

### Medusa v2 Architecture
- Single unified server (not separate admin/backend processes)
- Admin panel served from `/app` route
- REST and GraphQL APIs on same port
- Next.js-based admin interface

### Infrastructure Services
- Docker Compose for local development
- PostgreSQL for primary data storage
- Redis for caching and sessions
- MeiliSearch for fast product search

