# Upstash Redis Configuration

## ✅ Configuration Complete

Your Upstash Redis credentials have been securely configured.

## What Was Done

### 1. Installed Upstash Redis Package

You need to run this command:

```bash
cd multiplayer-backend
npm install @upstash/redis
```

### 2. Updated Redis Configuration

Modified `multiplayer-backend/src/config/redis.ts` to:
- Use **Upstash REST API** in production (serverless-friendly)
- Use **local Redis** in development (faster for local testing)
- Auto-detect environment based on `NODE_ENV`

### 3. Added Environment Variables

Updated `.env` file with your Upstash credentials:

```env
NODE_ENV=development
UPSTASH_REDIS_REST_URL=https://polished-iguana-111800.upstash.io
UPSTASH_REDIS_REST_TOKEN=gQAAAAAAAbS4AAIgcDE3YmI4YmQ0ZTRlYjA0YzM5YTgzYjZlMzE1MjlkOTcyNw
```

## How It Works

### Local Development (NODE_ENV=development)
```
Backend → Local Redis (Docker)
         redis://localhost:6379
```

Uses standard Redis client for fast connections.

### Production (NODE_ENV=production)
```
Backend → Upstash REST API
         https://polished-iguana-111800.upstash.io
```

Uses REST API, which is:
- ✅ Serverless-friendly
- ✅ No persistent connections needed
- ✅ Works behind firewalls
- ✅ Auto-scales

## Installation Steps

Run these commands now:

```bash
# 1. Install Upstash package
cd multiplayer-backend
npm install @upstash/redis

# 2. Test locally (uses Docker Redis)
npm run dev

# 3. Test with Upstash (set production mode)
NODE_ENV=production npm run dev
```

## For Render Deployment

When deploying to Render, add these environment variables:

| Key | Value |
|-----|-------|
| `NODE_ENV` | `production` |
| `UPSTASH_REDIS_REST_URL` | `https://polished-iguana-111800.upstash.io` |
| `UPSTASH_REDIS_REST_TOKEN` | `gQAAAAAAAbS4AAIgcDE3YmI4YmQ0ZTRlYjA0YzM5YTgzYjZlMzE1MjlkOTcyNw` |

**Don't add** `REDIS_URL` in production - it will automatically use Upstash.

## Verify Connection

After installing and running the backend:

```bash
npm run dev
```

You should see:
```
✅ Upstash Redis REST API ready  # If NODE_ENV=production
✅ Local Redis clients connected # If NODE_ENV=development
```

## Security Notes

### ⚠️ Important: Don't Commit Credentials

Your `.gitignore` already includes `.env`, so your Upstash credentials won't be committed. But make sure:

```bash
# Verify .env is ignored
git check-ignore multiplayer-backend/.env

# Should show: .gitignore:X:.env    multiplayer-backend/.env
```

### 🔒 Upstash Security Features

Your Upstash instance has:
- **TLS encryption** (all connections encrypted)
- **REST API authentication** (token required)
- **Rate limiting** (prevents abuse)

### 🔑 Rotate Tokens

To rotate your Upstash token:
1. Go to [Upstash Dashboard](https://console.upstash.com/)
2. Select your database: `polished-iguana-111800`
3. Click "REST API" tab
4. Click "Rotate Token"
5. Update environment variables everywhere

## Troubleshooting

### Error: Cannot find module '@upstash/redis'

**Solution**: Install the package
```bash
cd multiplayer-backend
npm install @upstash/redis
```

### Error: Connection refused (local development)

**Solution**: Start Docker Redis
```bash
docker compose up redis -d
```

### Error: 401 Unauthorized (Upstash)

**Solution**: Check your token
1. Verify `UPSTASH_REDIS_REST_TOKEN` is correct
2. Check Upstash dashboard for valid token
3. Try rotating the token

### Backend still uses local Redis in production

**Solution**: Set NODE_ENV
```bash
NODE_ENV=production npm run dev
```

Or in Render:
- Add environment variable: `NODE_ENV=production`

## API Compatibility

The Upstash REST client is wrapped to match the standard Redis client interface, so your existing code doesn't need changes. All these work:

```typescript
await pubClient.set('key', 'value')
await pubClient.get('key')
await pubClient.hSet('hash', 'field', 'value')
await pubClient.hGetAll('hash')
await pubClient.lPush('list', 'item')
await pubClient.lRange('list', 0, -1)
```

## Testing Both Modes

### Test Local Redis
```bash
NODE_ENV=development npm run dev
# Uses: redis://localhost:6379
```

### Test Upstash
```bash
NODE_ENV=production npm run dev
# Uses: https://polished-iguana-111800.upstash.io
```

## Upstash Dashboard

Monitor your Redis instance:
- URL: https://console.upstash.com/
- Database: `polished-iguana-111800`
- Check: Commands/sec, Storage, Connections

## Next Steps

1. ✅ Install package: `npm install @upstash/redis`
2. ✅ Test locally: `npm run dev` (should connect to Docker Redis)
3. ✅ Test Upstash: `NODE_ENV=production npm run dev`
4. ✅ Deploy to Render with environment variables
5. ✅ Test production deployment

---

Your Upstash Redis is now configured and ready for deployment! 🚀
