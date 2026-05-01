# 🚨 Security Incident: Exposed Credentials

## What Happened

The `.env` files containing Firebase credentials were accidentally committed and pushed to GitHub, making them publicly visible.

## Immediate Actions Required

### 1. Revoke Compromised Credentials ⚠️ URGENT

#### Firebase Web API Key
1. Go to [Firebase Console](https://console.firebase.google.com/project/wiki-wild-web/settings/general)
2. Under "Web API Key", click the key
3. **Option A**: Restrict the key
   - Add application restrictions (HTTP referrers)
   - Add API restrictions (only allow Firebase services)
   
**Option B**: Generate a new key (safer)
   - Contact Firebase support or use Firebase CLI
   - Update `VITE_FIREBASE_API_KEY` in `.env`

#### Firebase Admin Service Account Key
1. Go to [Firebase Service Accounts](https://console.firebase.google.com/project/wiki-wild-web/settings/serviceaccounts/adminsdk)
2. Click **"Generate new private key"**
3. Download the new JSON file
4. Replace `multiplayer-backend/serviceAccountKey.json`
5. Update `multiplayer-backend/.env` with new credentials

#### Google Cloud API Keys (if any)
1. Go to [Google Cloud Console](https://console.cloud.google.com/apis/credentials?project=wiki-wild-web)
2. Find any exposed keys
3. Click "Delete" or "Regenerate"

### 2. Remove .env from Git History

**Method A: Using BFG Repo-Cleaner (Recommended)**

```bash
# Install BFG (Mac)
brew install bfg

# Clone a fresh copy
cd ~/Desktop
git clone --mirror https://github.com/f20180039/multiplayer-game-server.git temp-repo.git
cd temp-repo.git

# Remove .env files from history
bfg --delete-files .env

# Clean up
git reflog expire --expire=now --all
git gc --prune=now --aggressive

# Force push
git push --force

# Delete temp repo
cd ..
rm -rf temp-repo.git
```

**Method B: Using git filter-branch**

```bash
cd /Users/anshumansingh/Desktop/multiplayer-game-server

# Remove .env files from entire Git history
git filter-branch --force --index-filter \
  "git rm --cached --ignore-unmatch multiplayer-backend/.env multiplayer-frontend/.env" \
  --prune-empty --tag-name-filter cat -- --all
```

Then force push:

```bash
git push origin --force --all
git push origin --force --tags
```

**Method C: Nuclear Option (Start Fresh)**

If the repo was just created, you can delete it and start over:

1. Delete the GitHub repository
2. Create a new empty repository
3. Remove local `.git` folder: `rm -rf .git`
4. Initialize fresh: `git init`
5. Ensure `.gitignore` includes `.env`
6. Make new initial commit (without .env files)
7. Push to new repo

### 3. Update .gitignore

Verify these lines are in `.gitignore`:

```
# Environment variables
.env
.env.local
.env.*.local
*.env

# Firebase credentials
*serviceAccountKey*.json
```

Check if .env is being ignored:

```bash
git check-ignore -v multiplayer-backend/.env
git check-ignore -v multiplayer-frontend/.env
```

Should show: `.gitignore:X:.env    multiplayer-backend/.env`

### 4. Verify Secrets Are Not Tracked

```bash
# Should return nothing
git ls-files | grep -E '\.env$|serviceAccountKey'

# If it returns files, they're still tracked. Untrack them:
git rm --cached multiplayer-backend/.env
git rm --cached multiplayer-frontend/.env
git rm --cached multiplayer-backend/serviceAccountKey.json
git commit -m "Remove tracked secrets"
```

### 5. Monitor for Abuse

After revoking keys, monitor your Firebase project for:
- Unusual authentication attempts
- Unexpected database reads/writes
- Spike in Firebase usage/billing
- New users created that you don't recognize

Check Firebase Console:
- [Authentication](https://console.firebase.google.com/project/wiki-wild-web/authentication/users)
- [Usage & Billing](https://console.firebase.google.com/project/wiki-wild-web/usage)

## Prevention for Future

### Use Git Hooks to Prevent Commits

We already have `.gitignore` set up, but add a pre-commit hook:

```bash
# Create pre-commit hook
cat > .git/hooks/pre-commit << 'EOF'
#!/bin/bash

# Check if .env files are being committed
if git diff --cached --name-only | grep -E '\.env$|serviceAccountKey'; then
    echo "❌ ERROR: Attempting to commit secret files!"
    echo "Files detected:"
    git diff --cached --name-only | grep -E '\.env$|serviceAccountKey'
    echo ""
    echo "These files should never be committed."
    echo "Add them to .gitignore and run: git rm --cached <file>"
    exit 1
fi
EOF

chmod +x .git/hooks/pre-commit
```

### Use GitHub Secret Scanning

GitHub automatically scans for secrets. Enable it:
1. Go to repo **Settings** → **Security** → **Code security and analysis**
2. Enable **"Secret scanning"** and **"Push protection"**

### Use Environment Variables in CI/CD

For GitHub Actions, use **GitHub Secrets**:
1. Repo Settings → Secrets and variables → Actions
2. Add secrets: `FIREBASE_API_KEY`, `FIREBASE_PROJECT_ID`, etc.
3. Reference in workflows: `${{ secrets.FIREBASE_API_KEY }}`

### Alternative: Use .env.example

Keep a template file in Git:

```bash
# multiplayer-backend/.env.example
PORT=4000
REDIS_URL=redis://localhost:6379
CORS_ORIGIN=http://localhost:5173
FIREBASE_PROJECT_ID=your-project-id
GOOGLE_APPLICATION_CREDENTIALS=./serviceAccountKey.json
```

Then in README, tell users to:
```bash
cp multiplayer-backend/.env.example multiplayer-backend/.env
# Then fill in real values
```

## Checklist

- [ ] Revoked Firebase Web API key
- [ ] Generated new Firebase Admin service account key
- [ ] Removed .env from Git history
- [ ] Force pushed cleaned history to GitHub
- [ ] Verified .env files are in .gitignore
- [ ] Verified .env files are not tracked: `git ls-files | grep .env`
- [ ] Updated local .env files with new credentials
- [ ] Tested app still works with new credentials
- [ ] Added pre-commit hook to prevent future accidents
- [ ] Enabled GitHub secret scanning
- [ ] Monitored Firebase for unusual activity for 24-48 hours

## Long-Term Security Best Practices

1. **Never commit secrets** - Use .gitignore religiously
2. **Rotate keys regularly** - Change credentials every 3-6 months
3. **Use Firebase App Check** - Prevent unauthorized API usage
4. **Set up Firebase Security Rules** - Restrict database/storage access
5. **Enable Firebase API restrictions** - Only allow your domain
6. **Use environment-specific projects** - Separate dev/staging/prod Firebase projects
7. **Monitor Firebase quotas** - Set up billing alerts
8. **Use secret management tools** - For production, consider AWS Secrets Manager, Google Secret Manager, or HashiCorp Vault

## Resources

- [GitHub: Removing sensitive data](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)
- [Firebase: Security best practices](https://firebase.google.com/docs/projects/api-keys)
- [BFG Repo-Cleaner](https://rtyley.github.io/bfg-repo-cleaner/)
- [Git Filter-Branch](https://git-scm.com/docs/git-filter-branch)

## When in Doubt

If you're unsure whether credentials were compromised or if cleanup was successful:
1. **Assume they were compromised** - Rotate all credentials
2. **Contact Firebase support** - They can help assess the situation
3. **Consider starting with a new Firebase project** - If very concerned
