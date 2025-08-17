# 🚀 Deployment Guide

## Deploy to Vercel (Recommended)

### Option 1: Using Vercel CLI

1. Install Vercel CLI globally:
```bash
npm i -g vercel
```

2. Navigate to your project directory:
```bash
cd /home/termixd/My_Portfolio
```

3. Login to Vercel:
```bash
vercel login
```

4. Deploy:
```bash
vercel
```

5. Follow the prompts:
   - Set up and deploy? **Y**
   - Which scope? Choose your account
   - Link to existing project? **N**
   - Project name: **my-portfolio** (or your preferred name)
   - Directory: **./** (current directory)
   - Override settings? **N**

6. Your portfolio will be deployed! 🎉

### Option 2: Using Vercel Dashboard (GitHub Integration)

1. Push your code to GitHub:
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```

2. Go to [vercel.com](https://vercel.com)
3. Click "New Project"
4. Import your GitHub repository
5. Vercel will automatically detect it's a Vite project
6. Click "Deploy"

## Alternative Deployment Options

### Netlify
1. Build the project: `npm run build`
2. Drag and drop the `dist` folder to [netlify.com/drop](https://netlify.com/drop)

### GitHub Pages
1. Install gh-pages: `npm install --save-dev gh-pages`
2. Add to package.json scripts: `"deploy": "gh-pages -d dist"`
3. Run: `npm run build && npm run deploy`

### Firebase Hosting
1. Install Firebase CLI: `npm install -g firebase-tools`
2. Run: `firebase login`
3. Run: `firebase init hosting`
4. Set public directory to `dist`
5. Run: `npm run build && firebase deploy`

## 🎯 Custom Domain (Vercel)

1. Go to your project dashboard on Vercel
2. Click "Settings" → "Domains"
3. Add your custom domain
4. Update your domain's DNS settings as instructed

## 📝 Environment Variables

If you need environment variables:
1. Create `.env.local` file (already in .gitignore)
2. Add variables with `VITE_` prefix:
```
VITE_API_URL=https://your-api.com
```
3. In Vercel dashboard, go to Settings → Environment Variables
4. Add the same variables

## 🔧 Troubleshooting

### Build Issues
- Ensure all dependencies are installed: `npm install`
- Check Node.js version: `node --version` (should be 18+)
- Clear cache: `npm run build -- --force`

### Deployment Issues
- Check build logs in Vercel dashboard
- Verify all files are committed to git
- Ensure package.json scripts are correct

## ✅ Pre-deployment Checklist

- [ ] Update personal information in `SITE_CONFIG`
- [ ] Replace placeholder images with actual photos
- [ ] Add your actual resume PDF to `public/resume.pdf`
- [ ] Update social media links
- [ ] Test responsive design on different devices
- [ ] Verify all animations work smoothly
- [ ] Check dark/light mode toggle
- [ ] Test contact form functionality
- [ ] Optimize images for web
- [ ] Update meta tags in `index.html`

Your portfolio is now ready to launch! 🚀
