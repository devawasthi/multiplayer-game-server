# Deployment Guide

Complete guide to deploying your multiplayer game server to production.

## Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                         Users                           │
└──────────────────┬──────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────┐
│  Frontend (Vercel)                                      │
│  - React + Vite                                         │
│  - Static hosting                                       │
│  - https://your-app.vercel.app                         │
└──────────────────┬──────────────────────────────────────┘
                   │
                   ▼ WebSocket + HTTP
┌─────────────────────────────────────────────────────────┐
│  Backend (Render)                                       │
│  - Express + Socket.IO                                  │
│  - Node.js server                                       │
│  - https://your-app.onrender.com                       │
└──────────────────┬──────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────┐
│  Redis (Upstash)                                        │
│  - Managed Redis                                        │
│  - Game state + room data                              │
└─────────────────────────────────────────────────────────┘
```

## Part 1: Set Up Managed Redis (Upstash)

### Why Upstash?
- Free tier available
- Global replication
- Built for serverless
- REST API for HTTP/WebSocket compatibility

### Steps:

1. **Sign up for Upstash**
   - Go to https://upstash.com/
   - Sign up with GitHub

2. **Create a Redis Database**
   - Click "Create Database"
   - Name: `multiplayer-game-redis`
   - Region: Choose closest to your users
   - Type: Regional (free tier)
   - Click "Create"

3. **Get Connection URL**
   - After creation, click on your database
   - Copy the **Redis URL** (starts with `rediss://`)
   - It looks like: `rediss://default:xxxxx@us1-glad-mantis-12345.upstash.io:6379`

4. **Save for Later**
   ```
   REDIS_URL=rediss://default:YOUR_PASSWORD@YOUR_HOST.upstash.io:6379
   ```

---

## Part 2: Deploy Backend to Render

### Steps:

1. **Sign up for Render**
   - Go to https://render.com/
   - Sign up with GitHub

2. **Connect Your Repository**
   - Dashboard → "New +" → "Web Service"
   - Connect GitHub account
   - Select repository: `multiplayer-game-server`

3. **Configure Web Service**

   | Setting | Value |
   |---------|-------|
   | Name | `multiplayer-backend` |
   | Region | Oregon (US West) or closest to you |
   | Branch | `main` |
   | Root Directory | `multiplayer-backend` |
   | Runtime | Node |
   | Build Command | `npm install && npm run build` |
   | Start Command | `npm start` |
   | Instance Type | Free |

4. **Add Environment Variables**

   Click "Advanced" → "Add Environment Variable":

   | Key | Value |
   |-----|-------|
   | `PORT` | `4000` |
   | `REDIS_URL` | Your Upstash Redis URL (from Part 1) |
   | `CORS_ORIGIN` | Leave blank for now (will add after frontend deployment) |
   | `FIREBASE_PROJECT_ID` | `wiki-wild-web` |
   | `NODE_VERSION` | `18` |

5. **Add Firebase Service Account**

   For the service account JSON, you have two options:

   **Option A: Use Environment Variable (Recommended for Render)**

   First, modify `multiplayer-backend/src/config/firebase.ts`:

   ```typescript
   import admin from "firebase-admin";
   import dotenv from "dotenv";

   dotenv.config();

   let app: admin.app.App;

   try {
     if (process.env.FIREBASE_SERVICE_ACCOUNT_JSON) {
       // For production (Render) - use env variable
       const serviceAccount = JSON.parse(process.env.FIREBASE_SERVICE_ACCOUNT_JSON);
       app = admin.initializeApp({
         credential: admin.credential.cert(serviceAccount),
       });
     } else {
       // For local development - use file
       app = admin.initializeApp({
         credential: admin.credential.cert(
           process.env.GOOGLE_APPLICATION_CREDENTIALS || "./serviceAccountKey.json"
         ),
       });
     }
     console.log("✅ Firebase Admin initialized");
   } catch (error) {
     console.error("❌ Firebase Admin initialization failed:", error);
     throw error;
   }

   export { admin, app };
   ```

   Then in Render, add environment variable:
   - Key: `FIREBASE_SERVICE_ACCOUNT_JSON`
   - Value: Copy the ENTIRE contents of your `serviceAccountKey.json` file (including curly braces)

   **Option B: Use Secret Files (More Secure)**

   Render has a "Secret Files" feature:
   - In Render dashboard, go to your service
   - Click "Environment" → "Secret Files"
   - Add a file:
     - Filename: `/etc/secrets/serviceAccountKey.json`
     - Contents: Paste your service account JSON
   - Update environment variable:
     - `GOOGLE_APPLICATION_CREDENTIALS` = `/etc/secrets/serviceAccountKey.json`

6. **Deploy**
   - Click "Create Web Service"
   - Wait for build to complete (5-10 minutes first time)

7. **Get Backend URL**
   - After deployment, copy your URL
   - Example: `https://multiplayer-backend-abc123.onrender.com`
   - Test it: Visit the URL, should show "Hello from Multiplayer Game Backend!"

8. **Get Deploy Hook URL**
   - Settings → "Deploy Hook"
   - Copy the hook URL (for GitHub Actions later)

---

## Part 3: Deploy Frontend to Vercel

### Steps:

1. **Install Vercel CLI**
   ```bash
   npm install -g vercel
   ```

2. **Login to Vercel**
   ```bash
   vercel login
   ```

3. **Link Your Project**
   ```bash
   cd /Users/anshumansingh/Desktop/multiplayer-game-server/multiplayer-frontend
   vercel link
   ```

   - Choose "Link to existing project" or "Create new project"
   - Project name: `multiplayer-game-frontend`

4. **Add Environment Variables in Vercel Dashboard**

   Go to https://vercel.com → Your Project → Settings → Environment Variables

   Add these for **Production, Preview, and Development**:

   | Key | Value |
   |-----|-------|
   | `VITE_BACKEND_URL` | Your Render backend URL (from Part 2) |
   | `VITE_FIREBASE_API_KEY` | `AIzaSyCIwrbI1IpFBgJSyrv0-5IlvsaZuXIbTDw` |
   | `VITE_FIREBASE_AUTH_DOMAIN` | `wiki-wild-web.firebaseapp.com` |
   | `VITE_FIREBASE_PROJECT_ID` | `wiki-wild-web` |

5. **Deploy**
   ```bash
   vercel --prod
   ```

   Or push to GitHub and Vercel will auto-deploy.

6. **Get Frontend URL**
   - Example: `https://multiplayer-game-frontend.vercel.app`

---

## Part 4: Update Backend CORS

Now that you have the frontend URL, update the backend:

1. **Go to Render Dashboard**
   - Your backend service → Environment

2. **Update CORS_ORIGIN**
   - Key: `CORS_ORIGIN`
   - Value: Your Vercel frontend URL (e.g., `https://multiplayer-game-frontend.vercel.app`)
   - Save changes (will trigger redeploy)

---

## Part 5: Update Firebase Authorized Domains

1. **Firebase Console**
   - Go to https://console.firebase.google.com/project/wiki-wild-web/authentication/settings

2. **Add Authorized Domains**
   - Under "Authorized domains"
   - Click "Add domain"
   - Add your Vercel domain: `multiplayer-game-frontend.vercel.app`
   - Click "Add"

---

## Part 6: Set Up GitHub Actions (Optional)

This enables automatic deployments when you push to GitHub.

### Add GitHub Secrets

Go to your GitHub repo → Settings → Secrets and variables → Actions

Add these secrets:

| Secret Name | Value | Where to Get It |
|-------------|-------|-----------------|
| `VERCEL_TOKEN` | Your Vercel token | Vercel → Settings → Tokens → Create Token |
| `RENDER_DEPLOY_HOOK_URL` | Deploy hook URL | Render → Settings → Deploy Hook |
| `BACKEND_URL` | Your backend URL | From Render (for health checks) |

### How It Works

The workflow in `.github/workflows/deploy.yml` will:
1. On push to `main` branch
2. Deploy frontend to Vercel
3. Trigger Render backend deployment
4. Run health checks

---

## Part 7: Test Your Deployment

### 1. Test Backend
```bash
curl https://your-backend.onrender.com
# Should return: "Hello from Multiplayer Game Backend!"
```

### 2. Test Frontend
- Visit your Vercel URL
- Try guest login
- Create a room
- Check browser console for errors

### 3. Test Google Sign-In
- Click "Sign in with Google"
- Should redirect to Google
- Should successfully authenticate

### 4. Test Multiplayer
- Open your app in Chrome
- Create a room
- Copy the room link
- Open in incognito/private window
- Join the room
- Both players should see each other
- Try playing a game

---

## Troubleshooting

### Frontend Can't Connect to Backend

**Symptom**: Socket.IO connection errors in browser console

**Solutions**:
1. Check `VITE_BACKEND_URL` in Vercel environment variables
2. Check `CORS_ORIGIN` in Render environment variables
3. Make sure backend is running: visit backend URL
4. Check Render logs for errors

### Backend Can't Connect to Redis

**Symptom**: Backend logs show Redis connection errors

**Solutions**:
1. Check `REDIS_URL` in Render environment variables
2. Test Redis connection with Upstash dashboard
3. Make sure URL starts with `rediss://` (with SSL)

### Firebase Authentication Fails

**Symptom**: "auth/unauthorized-domain" error

**Solutions**:
1. Add your Vercel domain to Firebase Authorized Domains
2. Check Firebase API key in Vercel environment variables
3. Verify Firebase project ID matches

### Render Free Tier Limitations

⚠️ **Important**: Render free tier:
- Spins down after 15 minutes of inactivity
- First request after spin-down takes 30-60 seconds
- 750 hours/month free

**Solutions**:
- Upgrade to paid tier ($7/month) for always-on
- Or accept the cold start delay

### Environment Variables Not Updating

After changing environment variables:
1. Render: Automatically redeploys
2. Vercel: Need to redeploy or push new commit

---

## Cost Breakdown

| Service | Free Tier | Paid Option |
|---------|-----------|-------------|
| **Upstash Redis** | 10,000 requests/day | $0.20/100k requests |
| **Render** | 750 hrs/month | $7/month (always-on) |
| **Vercel** | 100 GB bandwidth | $20/month (Pro) |
| **Firebase** | 50k auth/month | Pay-as-you-go |

**Estimated Cost**:
- **Free**: $0/month (with limitations)
- **Paid**: ~$10-15/month (no limitations)

---

## Production Checklist

Before going live:

- [ ] Redis connected (Upstash)
- [ ] Backend deployed (Render)
- [ ] Frontend deployed (Vercel)
- [ ] Environment variables set in all services
- [ ] CORS configured correctly
- [ ] Firebase authorized domains updated
- [ ] Service account JSON secured (not in Git!)
- [ ] Test guest mode
- [ ] Test Google sign-in
- [ ] Test room creation
- [ ] Test multiplayer (2+ browsers)
- [ ] Test reconnection (refresh page)
- [ ] Test chat functionality
- [ ] Monitor Render logs for errors
- [ ] Check Firebase usage/quotas

---

## Monitoring & Maintenance

### Check Render Logs
```bash
# Via dashboard or CLI
render logs
```

### Check Upstash Metrics
- Upstash Dashboard → Your Database → Metrics
- Monitor: Requests/sec, Storage, Connections

### Check Vercel Analytics
- Vercel Dashboard → Your Project → Analytics
- Monitor: Page views, Response times

### Set Up Alerts

**Render**:
- Settings → Notifications → Add Slack/Email

**Upstash**:
- Dashboard → Alerts → Set usage thresholds

**Firebase**:
- Console → Usage → Set budget alerts

---

## Scaling Tips

When your app grows:

1. **Upgrade Render Instance**
   - Free → Starter ($7/mo) → Standard ($25/mo)
   - More memory and CPU

2. **Enable Redis Persistence**
   - Upstash: Upgrade to Pro for automatic backups

3. **Use CDN for Static Assets**
   - Vercel automatically uses CDN
   - For images: Use Cloudinary or Vercel Blob

4. **Add Load Balancer**
   - For multiple backend instances
   - Render load balancer or CloudFlare

5. **Implement Rate Limiting**
   - Prevent abuse
   - Use express-rate-limit

---

## Next Steps

After deployment:
1. Share your app URL with friends to test
2. Monitor logs for errors
3. Set up custom domain (optional)
4. Add more games
5. Implement analytics (Google Analytics, PostHog)
6. Add error tracking (Sentry, LogRocket)

---

## Custom Domain (Optional)

### For Vercel (Frontend)
1. Vercel → Project → Settings → Domains
2. Add your domain (e.g., `mygame.com`)
3. Follow DNS instructions

### For Render (Backend)
1. Render → Service → Settings → Custom Domains
2. Add subdomain (e.g., `api.mygame.com`)
3. Update DNS records

### Update After Custom Domain
- Update `VITE_BACKEND_URL` in Vercel
- Update `CORS_ORIGIN` in Render
- Update Firebase Authorized Domains
