# Port Configuration

## Infrastructure Services

Due to existing services using default ports on your machine, we're using alternative ports for our e-commerce services:

### Database Services
| Service | Internal Port | External Port | Status |
|---------|--------------|---------------|--------|
| PostgreSQL | 5432 | **5434** | ✅ Running |
| Redis | 6379 | **6381** | ✅ Running |
| MeiliSearch | 7700 | **7702** | ✅ Running |

### Medusa Backend
| Service | Port | URL | Status |
|---------|------|-----|--------|
| Admin Panel | 7001 | http://localhost:7001 | Ready |
| Storefront API | 9000 | http://localhost:9000 | Ready |

### Why Different Ports?

Your machine already has these services running from another project (Saleor):
- PostgreSQL: Port 5433 (Saleor database)
- Redis: Port 6379 (Saleor cache)
- MeiliSearch: Port 7701 (Saleor search)

We're using alternative ports to avoid conflicts and allow both projects to run simultaneously.

## Connection Strings

### PostgreSQL
```
postgres://medusa_user:medusa_password@localhost:5434/ecommerce_db
```

### Redis
```
redis://localhost:6381
```

### MeiliSearch
```
http://localhost:7702
Master Key: S84TQP07YFJDBwGQ2O21KM-YshUhZRHOVF79SH3EnXQ
```

## Service Health Checks

All services are healthy and ready to use:
- ✅ PostgreSQL: Connected and queryable
- ✅ Redis: Responding to PING
- ✅ MeiliSearch: Status available

## Next Steps

Run the Medusa development server to proceed with Step 1.1 validation tests:

```bash
cd backend
pnpm run dev
```

Then verify:
1. Admin panel loads at http://localhost:7001
2. Storefront API available at http://localhost:9000
3. Database connection successful in logs
4. Redis connection successful in logs

