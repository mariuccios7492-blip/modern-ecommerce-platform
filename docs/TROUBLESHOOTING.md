# Medusa Admin Panel Access

## Issue Resolved ✅

**Problem:** Admin panel not accessible at http://localhost:7001

**Root Cause:** Medusa v2 architecture and port conflicts:
1. Port 9000 was in use by Saleor Dashboard
2. Medusa v2 uses unified server (not separate admin process)
3. Admin panel is a Next.js app served at `/app` endpoint

## Solution

### Current Configuration
- **Server Port:** 9001 (changed from 9000 due to conflict)
- **Admin Panel:** http://localhost:9001/app
- **Storefront API:** http://localhost:9001/store
- **Health Check:** http://localhost:9001/health

### Accessing the Admin Panel

1. **Open your browser to:**
   ```
   http://localhost:9001/app
   ```

2. **Expected behavior:**
   - Admin login page will load
   - You need to create an admin user first (Step 1.2)

3. **API Endpoints Available:**
   - Store API: http://localhost:9001/store/*
   - Admin API: http://localhost:9001/admin/*
   - Health: http://localhost:9001/health

## Medusa v2 Architecture

Unlike v1, Medusa v2 has:
- **Single server process** (not separate admin/backend)
- **Unified API** on one port
- **Next.js admin panel** served from `/app` route
- **REST + GraphQL** APIs available

## Common Issues

### 1. "Connection refused" Error
**Solution:** Wait 15-20 seconds for server to fully start

### 2. Admin Login Page Not Showing
**Solution:** You need to create an admin user first (Step 1.2)

### 3. Port Already in Use
**Solution:** Medusa now uses port 9001 to avoid conflicts

## Commands

### Start Medusa Server
```bash
cd backend
pnpm run dev
```

### Check Server Status
```bash
curl http://localhost:9001/health
# Should return: OK
```

### View Server Logs
```bash
tail -f /tmp/medusa.log
```

## Next Steps

To complete Step 1.1 validation and proceed to Step 1.2:

1. **Verify server is running:**
   ```bash
   curl http://localhost:9001/health
   ```

2. **Access admin panel:**
   ```
   http://localhost:9001/app
   ```
   Note: Will prompt for login (admin user creation is Step 1.2)

3. **Test API endpoints:**
   ```bash
   # Storefront products (requires API key)
   curl http://localhost:9001/store/products
   
   # Health check
   curl http://localhost:9001/health
   ```

## Status: Ready ✅

Server is running and ready for Step 1.2!

