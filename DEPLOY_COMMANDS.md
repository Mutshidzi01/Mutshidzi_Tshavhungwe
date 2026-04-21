# 🚀 Quick Deploy Commands

Copy and paste these commands to deploy your portfolio to Vercel.

---

## 📋 Before You Start

Make sure you have:
- Git installed
- A GitHub account
- A Vercel account (free at vercel.com)

---

## 🔧 Local Testing (Optional but Recommended)

### Test Development Build
```bash
npm install
npm run dev
```
Visit: http://localhost:5173

### Test Production Build
```bash
npm run build
npm run preview
```
Visit: http://localhost:4173

---

## 🌐 Deploy via GitHub + Vercel

### Step 1: Initialize Git (if not already done)
```bash
git init
```

### Step 2: Add All Files
```bash
git add .
```

### Step 3: Commit
```bash
git commit -m "Portfolio ready for deployment"
```

### Step 4: Create GitHub Repository
Go to: https://github.com/new

### Step 5: Add Remote & Push
```bash
# Replace YOUR_USERNAME and YOUR_REPO with your info
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git branch -M main
git push -u origin main
```

### Step 6: Deploy on Vercel
1. Go to: https://vercel.com
2. Click "Add New Project"
3. Click "Import" next to your repository
4. Click "Deploy" (no configuration needed!)

---

## ⚡ Deploy via Vercel CLI

### One-Time Setup
```bash
# Install Vercel CLI globally
npm install -g vercel

# Login to Vercel
vercel login
```

### Deploy Commands
```bash
# Deploy to production
vercel --prod

# Or just deploy (creates preview)
vercel
```

---

## 🔄 Update Deployed Site

After making changes:

### Via GitHub (Auto-Deploy)
```bash
git add .
git commit -m "Updated portfolio"
git push origin main
```
Vercel automatically redeploys! ✨

### Via Vercel CLI
```bash
vercel --prod
```

---

## 🛠️ Useful Commands

### Check Build Status
```bash
npm run build
```

### Clean Build
```bash
rm -rf dist
npm run build
```

### View Deployment Logs
```bash
vercel logs YOUR_DEPLOYMENT_URL
```

### List All Deployments
```bash
vercel ls
```

### Remove Deployment
```bash
vercel rm YOUR_DEPLOYMENT_NAME
```

---

## 📊 Environment Variables (If Needed)

### Add via Vercel Dashboard
1. Go to project settings
2. Navigate to "Environment Variables"
3. Add variables
4. Redeploy

### Add via CLI
```bash
vercel env add VARIABLE_NAME
```

---

## 🔗 Custom Domain (Optional)

### Via Vercel Dashboard
1. Go to project settings
2. Navigate to "Domains"
3. Add your domain
4. Follow DNS instructions

### Via CLI
```bash
vercel domains add yourdomain.com
```

---

## ⚠️ Troubleshooting

### Build Fails
```bash
# Check build locally first
npm run build

# Check for errors
npm run dev
```

### Git Push Rejected
```bash
# Pull latest changes first
git pull origin main

# Then push
git push origin main
```

### Vercel CLI Not Found
```bash
# Install globally
npm install -g vercel

# Or use with npx
npx vercel --prod
```

---

## 📝 Quick Reference

| Command | What It Does |
|---------|-------------|
| `npm install` | Install dependencies |
| `npm run dev` | Start dev server |
| `npm run build` | Build for production |
| `npm run preview` | Preview production build |
| `git add .` | Stage all changes |
| `git commit -m "..."` | Commit changes |
| `git push origin main` | Push to GitHub |
| `vercel --prod` | Deploy to production |
| `vercel` | Create preview deployment |

---

## 🎯 Fastest Deploy Path

```bash
# 1. Test build
npm run build

# 2. Git workflow
git add .
git commit -m "Ready for deployment"
git push origin main

# 3. Go to vercel.com
# - Import repository
# - Click Deploy
# - Done! 🎉
```

---

## ✅ Success Indicators

After deploying, you should see:

- ✅ Build completed successfully
- ✅ Deployment URL provided
- ✅ All routes work correctly
- ✅ Images and styles load
- ✅ Mobile responsive
- ✅ Fast page loads

---

## 🆘 Need Help?

- **Vercel Support:** https://vercel.com/support
- **Check Build Logs:** In Vercel dashboard
- **Local Test First:** `npm run build`
- **Documentation:** See `DEPLOYMENT.md`

---

**Your Portfolio URL:** `https://your-project.vercel.app` 🌐

Happy deploying! 🚀
