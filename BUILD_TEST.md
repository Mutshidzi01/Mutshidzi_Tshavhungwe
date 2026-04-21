# Build Test Instructions

Before deploying to Vercel, it's recommended to test the build locally.

## 🧪 Local Build Test

Run these commands in order:

### 1. Install Dependencies

```bash
npm install
```

**Expected:** All packages install without errors

### 2. Development Build Test

```bash
npm run dev
```

**Expected:** 
- Server starts at `http://localhost:5173`
- No console errors
- All pages load correctly
- Navigation works

**Test these routes:**
- http://localhost:5173/
- http://localhost:5173/about
- http://localhost:5173/projects
- http://localhost:5173/services
- http://localhost:5173/certifications
- http://localhost:5173/contact

Press `Ctrl+C` to stop the dev server.

### 3. Production Build Test

```bash
npm run build
```

**Expected:**
- Build completes successfully
- Creates `/dist` folder
- Shows build statistics
- No errors or warnings

**Look for output like:**
```
✓ built in [time]
dist/index.html                [size]
dist/assets/index-[hash].css   [size]
dist/assets/index-[hash].js    [size]
```

### 4. Preview Production Build

```bash
npm run preview
```

**Expected:**
- Preview server starts (usually on port 4173)
- All routes work
- No console errors
- Everything looks correct

**Test the same routes again:**
- http://localhost:4173/
- http://localhost:4173/about
- http://localhost:4173/projects
- etc.

Press `Ctrl+C` to stop the preview server.

## ✅ Success Criteria

Your build is ready for Vercel if:

- [x] `npm install` completes without errors
- [x] `npm run dev` starts successfully
- [x] All routes load in development
- [x] `npm run build` creates `dist/` folder
- [x] No build errors or warnings
- [x] `npm run preview` serves the built site
- [x] All routes work in preview
- [x] Images and styles load correctly

## 🚨 Common Issues & Solutions

### Issue: "Cannot find module"
**Solution:** Run `npm install` again

### Issue: Build fails with CSS errors
**Solution:** Check `/src/styles/index.css` imports

### Issue: Routes don't work in preview
**Solution:** This is normal - Vercel's rewrites will handle it

### Issue: Large bundle size warning
**Solution:** This is normal for first build with all dependencies

## 📊 Build Performance

Expected build times:
- **First build:** 30-60 seconds
- **Subsequent builds:** 10-30 seconds

Expected bundle sizes:
- **JS bundle:** ~500KB - 1.5MB (gzipped: ~200-500KB)
- **CSS bundle:** ~50-150KB (gzipped: ~10-30KB)

## 🎯 Ready for Vercel?

If all tests pass, you're ready to deploy! 🚀

See `QUICKSTART.md` for deployment instructions.

---

**Note:** Some warnings during build are normal. Only worry about errors that stop the build.
