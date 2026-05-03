# Backend Deployment Guide for Render

Complete step-by-step guide to deploying your multiplayer game server (both frontend and backend) on Render.

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Architecture Overview](#architecture-overview)
3. [Part 1: Set Up Upstash Redis](#part-1-set-up-upstash-redis)
4. [Part 2: Deploy Backend to Render](#part-2-deploy-backend-to-render)
5. [Part 3: Deploy Frontend to Render](#part-3-deploy-frontend-to-render)
6. [Part 4: Update CORS Configuration](#part-4-update-cors-configuration)
7. [Part 5: Update Firebase Authorized Domains](#part-5-update-firebase-authorized-domains)
8. [Part 6: Testing Your Deployment](#part-6-testing-your-deployment)
9. [Troubleshooting](#troubleshooting)
10. [Monitoring & Logs](#monitoring--logs)
11. [Cost Breakdown](#cost-breakdown)
12. [Production Checklist](#production-checklist)
13. [Scaling & Optimization](#scaling--optimization)

---

## Prerequisites

Before you begin, make sure you have:

- ✅ **GitHub Account** - Your code must be pushed to GitHub
- ✅ **Render Account** - Sign up at https://render.com (free tier available)
- ✅ **Upstash Account** - Sign up at https://upstash.com (free tier available)
- ✅ **Firebase Project** - With service account JSON downloaded
- ✅ **Repository Pushed** - Your `multiplayer-game-server` repo is on GitHub

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                         Users                           │
└──────────────────┬──────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────┐
│  Frontend (Render Static Site)                          │
│  - React + Vite                                         │
│  - Static hosting                                       │
│  - https://your-frontend.onrender.com                  │
└──────────────────┬──────────────────────────────────────┘
                   │
                   ▼ WebSocket + HTTP
┌─────────────────────────────────────────────────────────┐
│  Backend (Render Web Service)                           │
│  - Express + Socket.IO                                  │
│  - Node.js server                                       │
│  - https://your-backend.onrender.com                   │
└──────────────────┬──────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────┐
│  Redis (Upstash)                                        │
│  - Managed Redis                                        │
│  - Game state + room data                              │
└─────────────────────────────────────────────────────────┘
```

---

## Part 1: Set Up Upstash Redis

### Why Upstash?

- Free tier: 10,000 requests/day
- Global replication
- REST API works perfectly with Render
- No persistent connections needed

### Steps:

#### 1.1 Sign Up for Upstash

1. Go to https://upstash.com/
2. Click "Sign Up"
3. Sign up with GitHub (easiest) or email

#### 1.2 Create a Redis Database

1. Once logged in, click **"Create Database"**
2. Fill in the details:
   - **Name**: `multiplayer-game-redis` (or any name you prefer)
   - **Type**: Regional (free tier)
   - **Region**: Choose the region closest to your users (e.g., `us-east-1`, `eu-west-1`)
   - **Primary Region**: Same as above
   - **Read Regions**: None (for free tier)
3. Click **"Create"**

#### 1.3 Get Your Connection Credentials

1. After creation, click on your database name
2. Scroll down to the **"REST API"** section
3. Copy the following:
   - **UPSTASH_REDIS_REST_URL**: `https://polished-iguana-111800.upstash.io`
   - **UPSTASH_REDIS_REST_TOKEN**: Your token (looks like `gQAAAAA...`)

**Important:** Save these values - you'll need them in Part 2.

#### 1.4 Test Your Redis (Optional)

You can test your Redis connection using the Upstash console:

1. Go to your database dashboard
2. Click on **"Data Browser"**
3. Run a test command like `SET test "hello"`
4. Run `GET test` - should return `"hello"`

---

## Part 2: Deploy Backend to Render

### 2.1 Sign Up for Render

1. Go to https://render.com/
2. Click **"Get Started"**
3. Sign up with GitHub (recommended for auto-deploy)

### 2.2 Create a New Web Service

1. From the Render dashboard, click **"New +"** → **"Web Service"**
2. Click **"Connect a repository"**
3. If prompted, authorize Render to access your GitHub account
4. Select your repository: `multiplayer-game-server`
5. Click **"Connect"**

### 2.3 Configure Web Service Settings

Fill in the following settings:

| Setting | Value |
|---------|-------|
| **Name** | `multiplayer-backend` (or your preferred name) |
| **Region** | `Oregon (US West)` or closest to your users |
| **Branch** | `main` |
| **Root Directory** | `multiplayer-backend` |
| **Runtime** | `Node` |
| **Build Command** | `npm install --include=dev && npm run build` |
| **Start Command** | `npm start` |
| **Instance Type** | `Free` |

**Note:** The `--include=dev` flag is required because TypeScript is in devDependencies and is needed for the build.

### 2.4 Add Environment Variables

Click **"Advanced"** to expand the environment variables section, then click **"Add Environment Variable"** for each of these:

| Key | Value | Notes |
|-----|-------|-------|
| `PORT` | `4000` | Port for the server |
| `NODE_ENV` | `production` | Sets production mode |
| `UPSTASH_REDIS_REST_URL` | `https://polished-iguana-111800.upstash.io` | From Part 1.3 |
| `UPSTASH_REDIS_REST_TOKEN` | `Your token from Part 1.3` | From Upstash dashboard |
| `CORS_ORIGIN` | Leave empty for now | Will update after frontend deployment |
| `FIREBASE_PROJECT_ID` | `wiki-wild-web` | Your Firebase project ID |
| `FIREBASE_SERVICE_ACCOUNT_JSON` | Paste entire JSON | See instructions below |

#### How to Add Firebase Service Account JSON:

1. Open your `serviceAccountKey.json` file (downloaded from Firebase)
2. Copy the **entire contents** of the file (including the outer curly braces `{}`)
3. Paste it as the value for `FIREBASE_SERVICE_ACCOUNT_JSON`
4. It should look like this (all on one line or multi-line is fine):

```json
{"type":"service_account","project_id":"wiki-wild-web","private_key_id":"...","private_key":"-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n","client_email":"...","client_id":"...","auth_uri":"...","token_uri":"...","auth_provider_x509_cert_url":"...","client_x509_cert_url":"..."}
```

### 2.5 Enable Auto-Deploy (Optional but Recommended)

1. Scroll down to **"Auto-Deploy"**
2. Make sure it's set to **"Yes"**
3. This will automatically redeploy whenever you push to your `main` branch

### 2.6 Create Web Service

1. Click **"Create Web Service"** at the bottom
2. Render will now:
   - Pull your code from GitHub
   - Install dependencies (`npm install`)
   - Build your TypeScript code (`npm run build`)
   - Start your server (`npm start`)

This will take 5-10 minutes for the first deploy.

### 2.7 Verify Backend Deployment

1. Once the deployment is complete, you'll see **"Live"** status
2. Copy your backend URL (e.g., `https://multiplayer-backend-abc123.onrender.com`)
3. Test it by visiting the URL in your browser
4. You should see: **"Hello from Multiplayer Game Backend!"**

**Save this URL** - you'll need it for the frontend deployment.

---

## Part 3: Deploy Frontend to Render

### 3.1 Create a New Static Site

1. From the Render dashboard, click **"New +"** → **"Static Site"**
2. Select your repository: `multiplayer-game-server`
3. Click **"Connect"**

### 3.2 Configure Static Site Settings

Fill in the following settings:

| Setting | Value |
|---------|-------|
| **Name** | `multiplayer-frontend` (or your preferred name) |
| **Branch** | `main` |
| **Root Directory** | `multiplayer-frontend` |
| **Build Command** | `npm install && npm run build` |
| **Publish Directory** | `dist` |

### 3.3 Add Environment Variables

Click **"Advanced"** and add these environment variables:

| Key | Value | Notes |
|-----|-------|-------|
| `VITE_BACKEND_URL` | Your backend URL from Part 2.7 | e.g., `https://multiplayer-backend-abc123.onrender.com` |
| `VITE_FIREBASE_API_KEY` | `AIzaSyCIwrbI1IpFBgJSyrv0-5IlvsaZuXIbTDw` | From Firebase console |
| `VITE_FIREBASE_AUTH_DOMAIN` | `wiki-wild-web.firebaseapp.com` | Your Firebase auth domain |
| `VITE_FIREBASE_PROJECT_ID` | `wiki-wild-web` | Your Firebase project ID |

### 3.4 Create Static Site

1. Click **"Create Static Site"**
2. Render will now:
   - Pull your code from GitHub
   - Install dependencies
   - Build your Vite app
   - Deploy to CDN

This will take 3-5 minutes.

### 3.5 Verify Frontend Deployment

1. Once deployed, you'll see **"Live"** status
2. Copy your frontend URL (e.g., `https://multiplayer-frontend.onrender.com`)
3. Visit the URL in your browser
4. You should see your game lobby

**Save this URL** - you'll need it for CORS configuration.

---

## Part 4: Update CORS Configuration

Now that you have your frontend URL, you need to update the backend to allow requests from it.

### Steps:

1. Go to your Render dashboard
2. Click on your **backend service** (`multiplayer-backend`)
3. Click **"Environment"** in the left sidebar
4. Find the `CORS_ORIGIN` variable
5. Click **"Edit"** (pencil icon)
6. Update the value to your frontend URL:
   ```
   https://multiplayer-frontend.onrender.com
   ```
   (Replace with your actual frontend URL)
7. Click **"Save Changes"**

**Note:** Render will automatically redeploy your backend after saving. This takes 2-3 minutes.

---

## Part 5: Update Firebase Authorized Domains

Firebase needs to know which domains are allowed to use your authentication.

### Steps:

1. Go to the [Firebase Console](https://console.firebase.google.com/)
2. Select your project: **wiki-wild-web**
3. Click **"Authentication"** in the left sidebar
4. Click the **"Settings"** tab
5. Scroll down to **"Authorized domains"**
6. Click **"Add domain"**
7. Add your frontend URL (without `https://`):
   ```
   multiplayer-frontend.onrender.com
   ```
8. If you want to test with the backend directly, also add:
   ```
   multiplayer-backend-abc123.onrender.com
   ```
9. Click **"Add"**

**Security Note:** Only add domains you control. Firebase will reject authentication requests from unauthorized domains.

---

## Part 6: Testing Your Deployment

Follow these steps to thoroughly test your deployment.

### 6.1 Test Backend Health

Open a terminal and run:

```bash
curl https://your-backend.onrender.com
```

Expected output:
```
Hello from Multiplayer Game Backend!
```

### 6.2 Test Frontend Loading

1. Visit your frontend URL in a browser
2. You should see the game lobby page
3. Open browser DevTools (F12) → Console
4. Check for any errors (especially Socket.IO connection errors)

### 6.3 Test Guest Login

1. On the lobby page, enter a username
2. Click **"Continue as Guest"**
3. You should be redirected to the home/room creation page
4. Check the console - you should see Socket.IO connected

### 6.4 Test Google Sign-In

1. Click **"Sign in with Google"**
2. You should be redirected to Google's login page
3. Sign in with your Google account
4. You should be redirected back to your app
5. Your profile name should appear in the UI

### 6.5 Test Room Creation

1. Click **"Create Room"**
2. Select a game (e.g., "Pig Game")
3. You should see a new room with a shareable link

### 6.6 Test Multiplayer

1. Copy the room link
2. Open a new **incognito/private browser window**
3. Paste the room link and press Enter
4. In the incognito window, sign in as a guest with a different name
5. You should see both players in the room
6. Both players should see each other in the player list

### 6.7 Test Chat

1. With both players in the room, send a chat message
2. Both players should see the message immediately

### 6.8 Test Game Functionality

1. Start a game (e.g., Pig Game)
2. Play a few turns
3. Verify that:
   - Turns alternate correctly
   - Scores update in real-time
   - Both players see the same game state

### 6.9 Test Reconnection

1. With both players in a game, refresh one player's page
2. The player should automatically reconnect
3. Game state should be preserved
4. Both players should still see each other

---

## Troubleshooting

### Issue 1: Frontend Can't Connect to Backend

**Symptoms:**
- Socket.IO connection errors in browser console
- "Connection failed" or "CORS error" messages

**Solutions:**

1. **Check CORS_ORIGIN:**
   - Go to Render → Backend Service → Environment
   - Verify `CORS_ORIGIN` matches your frontend URL exactly
   - No trailing slash: `https://your-frontend.onrender.com` ✅
   - Not: `https://your-frontend.onrender.com/` ❌

2. **Check VITE_BACKEND_URL:**
   - Go to Render → Frontend Site → Environment
   - Verify `VITE_BACKEND_URL` is correct
   - Should be: `https://your-backend.onrender.com`

3. **Verify Backend is Running:**
   - Visit your backend URL directly
   - Should show: "Hello from Multiplayer Game Backend!"
   - If not, check backend logs

4. **Clear Browser Cache:**
   - Old cached environment variables can cause issues
   - Hard refresh: `Ctrl + Shift + R` (Windows) or `Cmd + Shift + R` (Mac)

---

### Issue 2: Backend Can't Connect to Redis

**Symptoms:**
- Backend logs show Redis connection errors
- "ECONNREFUSED" or "Authentication failed" errors

**Solutions:**

1. **Check Redis URL:**
   - Go to Render → Backend Service → Environment
   - Verify `UPSTASH_REDIS_REST_URL` is correct
   - Should start with `https://` (not `redis://` or `rediss://`)

2. **Check Redis Token:**
   - Verify `UPSTASH_REDIS_REST_TOKEN` is correct
   - Get the latest token from Upstash dashboard

3. **Check NODE_ENV:**
   - Must be set to `production` for Upstash to be used
   - If set to `development`, it will try to connect to local Redis

4. **Test Redis Connection:**
   - Go to Upstash dashboard
   - Click on your database
   - Run a test command in the Data Browser
   - If this works, the issue is with your backend configuration

---

### Issue 3: Firebase Authentication Fails

**Symptoms:**
- "auth/unauthorized-domain" error
- "Firebase token verification failed" in backend logs
- Can't sign in with Google

**Solutions:**

1. **Check Authorized Domains:**
   - Go to Firebase Console → Authentication → Settings
   - Verify your Render domains are added:
     - `multiplayer-frontend.onrender.com`
     - `multiplayer-backend-abc123.onrender.com` (your actual URL)

2. **Check Service Account JSON:**
   - Go to Render → Backend Service → Environment
   - Verify `FIREBASE_SERVICE_ACCOUNT_JSON` contains the complete JSON
   - It should start with `{"type":"service_account"...`
   - It should end with `..."client_x509_cert_url":"..."}`

3. **Check Firebase Project ID:**
   - Verify `FIREBASE_PROJECT_ID` is `wiki-wild-web`
   - Should match in both backend and frontend

4. **Test Token Format:**
   - JSON must be valid - use a JSON validator if needed
   - Ensure no extra spaces or line breaks were added

---

### Issue 4: Render Free Tier Spin-Down

**Symptoms:**
- First request takes 30-60 seconds
- "Service Unavailable" initially, then works

**Explanation:**
- Render free tier spins down after 15 minutes of inactivity
- First request "wakes up" the service (cold start)
- This is expected behavior on the free tier

**Solutions:**

1. **Accept the delay** (free tier limitation)
2. **Upgrade to paid tier** ($7/month for always-on)
3. **Use a keep-alive service** (ping your backend every 10 minutes)
   - Example: https://uptimerobot.com/ (free tier available)
   - Not recommended if you want to stay within free tier limits

---

### Issue 5: Build Failures

**Symptoms:**
- Deployment fails during build phase
- "Command failed" or "Module not found" errors
- "Missing script: 'build'" error
- TypeScript compiler not found

**Solutions:**

1. **Missing Script Error or TypeScript Not Found:**
   - **Cause:** Render doesn't install devDependencies by default
   - **Fix:** Update Build Command to: `npm install --include=dev && npm run build`
   - This ensures TypeScript (in devDependencies) is installed
   - Go to: Render → Settings → Build & Deploy → Edit Build Command

2. **Check Node Version:**
   - Your project uses Node 18+ 
   - Render uses Node 14 by default
   - Add environment variable: `NODE_VERSION=18`

3. **Check Build Command:**
   - Correct: `npm install --include=dev && npm run build`
   - Not: `npm ci` (can cause issues with lockfile)
   - Not: `npm install && npm run build` (missing devDependencies)

4. **Check Root Directory:**
   - Backend: `multiplayer-backend`
   - Frontend: `multiplayer-frontend`
   - Must match exactly (case-sensitive)

5. **Check Package Dependencies:**
   - Make sure `package.json` and `package-lock.json` are committed
   - If still failing, try: Manual Deploy → "Clear build cache & deploy"

---

### Issue 6: Environment Variables Not Updating

**Symptoms:**
- Changed environment variables, but app still uses old values
- Code changes don't reflect in deployment

**Solutions:**

1. **Trigger Manual Redeploy:**
   - Render → Your Service → Manual Deploy → "Deploy latest commit"

2. **Check Auto-Deploy Setting:**
   - Render → Your Service → Settings
   - Verify "Auto-Deploy" is "Yes"

3. **For Frontend:**
   - Environment variables are baked into the build
   - Must redeploy after changing them
   - Can't change them without rebuilding

4. **Clear Browser Cache:**
   - Frontend environment variables are in the JS bundle
   - Hard refresh or clear cache

---

## Monitoring & Logs

### Accessing Render Logs

#### Backend Logs:

1. Go to Render dashboard
2. Click on your backend service
3. Click **"Logs"** in the left sidebar
4. You'll see real-time logs including:
   - Server startup messages
   - Socket.IO connections
   - Redis operations
   - Firebase authentication
   - Errors and warnings

#### Frontend Logs:

1. Frontend is static, so no server logs
2. Use browser DevTools console for client-side logs
3. Check "Deploy Logs" for build-time issues

### Upstash Metrics

1. Go to Upstash dashboard
2. Click on your database
3. Click **"Metrics"** tab
4. Monitor:
   - **Requests/sec**: Number of Redis operations
   - **Storage**: Amount of data stored
   - **Latency**: Response times
   - **Throughput**: Bandwidth usage

### Setting Up Alerts

#### Render Alerts:

1. Render → Your Service → Settings
2. Scroll to **"Notifications"**
3. Add email or Slack webhook
4. Get notified on:
   - Deploy failures
   - Service crashes
   - High memory/CPU usage

#### Upstash Alerts:

1. Upstash → Your Database → Settings
2. Set usage thresholds:
   - Request limit approaching
   - Storage limit approaching
3. Get email notifications

---

## Cost Breakdown

| Service | Free Tier | Paid Option | Notes |
|---------|-----------|-------------|-------|
| **Upstash Redis** | 10,000 requests/day | $0.20 per 100k requests | Free tier sufficient for small to medium apps |
| **Render Backend** | 750 hrs/month | $7/month (Starter) | Free tier spins down after 15 min inactivity |
| **Render Frontend** | 100 GB bandwidth/month | $1/month per additional 100GB | Free tier sufficient for most apps |
| **Firebase Auth** | 50,000 auths/month | Pay-as-you-go | Free tier very generous |

### Estimated Monthly Costs:

**Free Tier (with limitations):**
- Total: **$0/month**
- Limitations:
  - Backend spins down after 15 minutes
  - Limited requests and bandwidth
  - No custom domains (without paid plan)

**Paid Tier (always-on, no limitations):**
- Render Backend Starter: $7/month
- Upstash Pro: ~$5/month (for higher usage)
- Total: **~$12/month**

**Recommendations:**
- Start with free tier to test
- Upgrade backend to Starter ($7/month) if cold starts are problematic
- Monitor Upstash usage - free tier is usually sufficient

---

## Production Checklist

Before going live with real users:

### Infrastructure:
- [ ] Redis connected (Upstash dashboard shows activity)
- [ ] Backend deployed and accessible
- [ ] Frontend deployed and loading correctly
- [ ] All environment variables set correctly
- [ ] CORS configured with correct frontend URL
- [ ] Firebase authorized domains updated

### Security:
- [ ] `serviceAccountKey.json` NOT committed to Git
- [ ] Firebase API keys are correct
- [ ] Only authorized domains can use Firebase Auth
- [ ] CORS only allows your frontend domain (not `*`)

### Functionality:
- [ ] Guest login works
- [ ] Google sign-in works
- [ ] Room creation works
- [ ] Room joining via link works
- [ ] Chat functionality works
- [ ] All games work correctly
- [ ] Multiplayer (2+ players) works
- [ ] Reconnection works (refresh page while in game)
- [ ] Kick/ban functionality works (if implemented)

### Monitoring:
- [ ] Backend logs show no errors
- [ ] Frontend console shows no errors
- [ ] Upstash metrics show connections
- [ ] Set up alerts for service failures

### Performance:
- [ ] Frontend loads in <3 seconds
- [ ] Socket.IO connects immediately
- [ ] Game state updates in real-time
- [ ] No noticeable lag between players

### User Experience:
- [ ] UI is responsive on mobile
- [ ] Room links are shareable
- [ ] Error messages are user-friendly
- [ ] Loading states are clear

---

## Scaling & Optimization

As your app grows, consider these optimizations:

### 1. Upgrade Render Instance

**When to upgrade:**
- Backend frequently runs out of memory
- CPU usage consistently high
- More than 100 concurrent users

**How to upgrade:**
1. Render → Backend Service → Settings
2. Change instance type:
   - Free → Starter ($7/mo): 512 MB RAM, 0.5 CPU
   - Starter → Standard ($25/mo): 2 GB RAM, 1 CPU

### 2. Enable Redis Persistence

**When to enable:**
- You need backups
- Data loss is unacceptable
- Running production workloads

**How to enable:**
1. Upstash → Your Database → Settings
2. Upgrade to Pro plan
3. Enable "Eviction" policy
4. Set up daily backups

### 3. Add Custom Domain

**Frontend Custom Domain:**
1. Render → Frontend Site → Settings → Custom Domains
2. Add your domain (e.g., `mygame.com`)
3. Update DNS records (Render provides instructions)
4. Wait for DNS propagation (5-30 minutes)

**Backend Custom Domain:**
1. Render → Backend Service → Settings → Custom Domains
2. Add subdomain (e.g., `api.mygame.com`)
3. Update DNS records
4. Update `VITE_BACKEND_URL` in frontend
5. Update `CORS_ORIGIN` in backend
6. Redeploy both services

### 4. Enable CDN for Assets

**Render automatically uses CDN for static sites**, but you can optimize further:

1. **Optimize Images:**
   - Use WebP format
   - Compress images
   - Use lazy loading

2. **Code Splitting:**
   - Vite automatically does this
   - Verify by checking `dist/` folder after build

3. **Gzip Compression:**
   - Render automatically enables gzip
   - Reduces bandwidth usage

### 5. Implement Caching

**Backend Caching:**

Add Redis caching for frequently accessed data:

```typescript
// Example: Cache room data
const cacheKey = `cache:room:${roomId}`;
const cached = await pubClient.get(cacheKey);

if (cached) {
  return JSON.parse(cached);
}

// Fetch from database
const roomData = await fetchRoomData(roomId);

// Cache for 5 minutes
await pubClient.setex(cacheKey, 300, JSON.stringify(roomData));

return roomData;
```

### 6. Monitor Performance

**Add Application Monitoring:**

1. **Sentry** (Error Tracking):
   - Sign up at https://sentry.io
   - Install: `npm install @sentry/node @sentry/react`
   - Track errors and performance

2. **LogRocket** (Session Replay):
   - See exactly what users experience
   - Debug issues faster

3. **Google Analytics**:
   - Track user behavior
   - Understand user flow

### 7. Optimize Socket.IO

**Current Settings:**
- Reconnection attempts: 10
- Backoff: 1s to 5s

**For Production:**

```typescript
// Backend: Increase connection limits
io.engine.maxHttpBufferSize = 1e8; // 100 MB

// Frontend: Add compression
const socket = io(backendUrl, {
  transports: ['websocket', 'polling'],
  upgrade: true,
  rememberUpgrade: true,
  compression: true, // Enable compression
});
```

### 8. Rate Limiting

**Protect Against Abuse:**

Install rate limiter:

```bash
npm install express-rate-limit
```

Add to backend:

```typescript
import rateLimit from 'express-rate-limit';

const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100, // Limit each IP to 100 requests per window
});

app.use('/api/', limiter);
```

---

## Next Steps

After successful deployment:

1. **Share Your App:**
   - Send the link to friends for testing
   - Get feedback on user experience
   - Identify bugs and edge cases

2. **Monitor Usage:**
   - Check Upstash request counts
   - Monitor Render logs for errors
   - Track Firebase authentication usage

3. **Add More Games:**
   - Follow the pattern in `pigGameHandler.ts`
   - Register new handlers in `socketHandlers/index.ts`
   - Add UI components in frontend

4. **Implement Analytics:**
   - Google Analytics for user tracking
   - Custom events for game actions
   - Conversion tracking for goals

5. **Add More Features:**
   - User profiles
   - Game history
   - Leaderboards
   - Friend system
   - Private rooms with passwords

6. **Improve UX:**
   - Add loading skeletons
   - Improve error messages
   - Add animations
   - Mobile responsiveness

---

## Summary

You now have a fully deployed multiplayer game server on Render with:

- ✅ Backend Web Service with Socket.IO and Redis
- ✅ Frontend Static Site with React and Vite
- ✅ Managed Redis with Upstash
- ✅ Firebase Authentication
- ✅ Auto-deploy from GitHub
- ✅ Real-time multiplayer functionality

**Your URLs:**
- Frontend: `https://your-frontend.onrender.com`
- Backend: `https://your-backend.onrender.com`

**Need Help?**
- Render Docs: https://render.com/docs
- Upstash Docs: https://docs.upstash.com/
- Firebase Docs: https://firebase.google.com/docs

**Questions?**
- Check the [Troubleshooting](#troubleshooting) section
- Review Render logs for errors
- Test each component individually
