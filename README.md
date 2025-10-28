# Modern E-Commerce Platform

A full-stack, immersive e-commerce platform built with Nuxt.js 3, Medusa.js, and Strapi.

## Tech Stack

- **Frontend**: Nuxt.js 3 + Vue 3 + TypeScript + Tailwind CSS
- **Backend**: Medusa.js (E-commerce Engine)
- **CMS**: Strapi (Content Management)
- **Search**: MeiliSearch
- **Database**: PostgreSQL 15
- **Cache**: Redis 7
- **Payments**: Stripe

## Project Structure

```
.
├── frontend/       # Nuxt.js application
├── backend/        # Medusa.js e-commerce backend
├── cms/           # Strapi CMS
├── docs/          # Documentation
└── memory-bank/   # Project documentation and architecture
```

## Prerequisites

- Node.js 20.11.0 LTS
- pnpm 8.15.0
- Docker Desktop 24.0.7
- Git

## Quick Start

### 1. Start Infrastructure Services

```bash
docker-compose up -d
```

This starts PostgreSQL, Redis, and MeiliSearch containers.

### 2. Initialize Backend (Medusa.js)

```bash
cd backend
pnpm install
pnpm run dev
```

Access Medusa Admin at `http://localhost:7001`

### 3. Initialize CMS (Strapi)

```bash
cd cms
pnpm install
pnpm run dev
```

Access Strapi Admin at `http://localhost:1337`

### 4. Initialize Frontend (Nuxt.js)

```bash
cd frontend
pnpm install
pnpm run dev
```

Access the application at `http://localhost:3000`

## Environment Variables

Copy `.env.example` to `.env` in each service directory and configure:

- Database credentials
- API keys
- Service URLs

## Development

Run all services concurrently:

```bash
# Terminal 1: Backend
cd backend && pnpm run dev

# Terminal 2: CMS
cd cms && pnpm run dev

# Terminal 3: Frontend
cd frontend && pnpm run dev
```

## Documentation

- [Architecture](./memory-bank/ecommerce_architecture.md)
- [Implementation Plan](./memory-bank/implementation-plan.md)
- [Tech Stack](./memory-bank/ecommerce_tech_stack.json)
- [Final Vision](./memory-bank/ecommerce_final_vision.md)

## License

MIT

