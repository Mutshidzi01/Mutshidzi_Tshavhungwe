# Deployment Guide - Vercel

This guide will help you deploy your portfolio website to Vercel.

## Prerequisites

- A GitHub, GitLab, or Bitbucket account
- A Vercel account (free tier available at [vercel.com](https://vercel.com))

## Method 1: Deploy via Vercel Dashboard (Recommended)

### Step 1: Push to Git Repository

1. Initialize a Git repository (if not already done):
   ```bash
   git init
   git add .
   git commit -m "Initial commit - Portfolio ready for deployment"
   ```

2. Create a new repository on GitHub/GitLab/Bitbucket

3. Push your code:
   ```bash
   git remote add origin YOUR_REPOSITORY_URL
   git branch -M main
   git push -u origin main
   ```

### Step 2: Import to Vercel

1. Go to [vercel.com](https://vercel.com) and sign in
2. Click "Add New Project"
3. Import your Git repository
4. Vercel will automatically detect:
   - **Framework Preset:** Vite
   - **Build Command:** `npm run build`
   - **Output Directory:** `dist`
   - **Install Command:** `npm install`

5. Click "Deploy"

### Step 3: Wait for Deployment

- Vercel will build and deploy your site
- You'll receive a production URL (e.g., `your-portfolio.vercel.app`)
- Every push to the main branch will trigger automatic redeployment

## Method 2: Deploy via Vercel CLI

### Step 1: Install Vercel CLI

```bash
npm install -g vercel
```

### Step 2: Login to Vercel

```bash
vercel login
```

### Step 3: Deploy

```bash
# For production deployment
vercel --prod

# Or just run vercel for preview deployment
vercel
```

## Configuration Files

Your project is already configured with:

### 1. `vercel.json`
```json
{
  "rewrites": [
    {
      "source": "/(.*)",
      "destination": "/index.html"
    }
  ],
  "buildCommand": "npm run build",
  "outputDirectory": "dist",
  "framework": "vite"
}
```

This ensures:
- All routes redirect to `index.html` (SPA support)
- React Router works correctly
- Direct URL access to routes works

### 2. `index.html`
Entry point for your application

### 3. `src/main.tsx`
React application entry point

## Environment Variables (Optional)

If you need to add environment variables:

1. Go to your Vercel project dashboard
2. Navigate to "Settings" → "Environment Variables"
3. Add your variables (e.g., API keys)
4. Redeploy

## Custom Domain (Optional)

1. Go to your Vercel project
2. Navigate to "Settings" → "Domains"
3. Add your custom domain
4. Follow DNS configuration instructions

## Troubleshooting

### Build Fails

1. Check that all dependencies are in `package.json`
2. Ensure `npm run build` works locally
3. Check Vercel build logs for specific errors

### Routes Not Working

- The `vercel.json` configuration should handle this
- Make sure all routes use React Router's `BrowserRouter`

### Styles Not Loading

- Verify CSS imports in `src/main.tsx`
- Check that Tailwind CSS is properly configured

## Post-Deployment Checklist

✅ All pages load correctly  
✅ Navigation works between pages  
✅ Project detail pages load  
✅ Images and assets load properly  
✅ Mobile responsive design works  
✅ Links to external resources (Figma, LinkedIn) work  
✅ Contact information is correct  

## Continuous Deployment

Once connected to Git:
- Commits to `main` → Production deployment
- Commits to other branches → Preview deployments
- Pull requests → Automatic preview URLs

## Support

- Vercel Documentation: [vercel.com/docs](https://vercel.com/docs)
- Vite Documentation: [vitejs.dev](https://vitejs.dev)
- React Router Documentation: [reactrouter.com](https://reactrouter.com)

---

**Your portfolio is ready to deploy! 🚀**
