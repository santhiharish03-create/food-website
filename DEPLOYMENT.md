# 🚀 Deployment Guide - Food Maker

> **Maintained by**: [Mallele Kranthi Kiran](https://github.com/mallele-kranthi-kiran)

This guide provides comprehensive instructions for deploying the Food Maker application to various hosting platforms.

## 📋 Table of Contents

- [Prerequisites](#prerequisites)
- [GitHub Pages Deployment](#github-pages-deployment)
- [Netlify Deployment](#netlify-deployment)
- [Vercel Deployment](#vercel-deployment)
- [Custom Server Deployment](#custom-server-deployment)
- [CI/CD Pipeline](#cicd-pipeline)
- [Environment Configuration](#environment-configuration)
- [Troubleshooting](#troubleshooting)

## ✅ Prerequisites

- Git repository with your Food Maker code
- GitHub account (for GitHub Pages)
- Node.js (optional, for build tools)
- Basic understanding of web hosting

## 🐙 GitHub Pages Deployment

### Automatic Deployment (Recommended)

1. **Enable GitHub Pages**
   ```bash
   # Navigate to your repository on GitHub
   # Go to Settings > Pages
   # Select "GitHub Actions" as source
   ```

2. **GitHub Actions Workflow**
   The project includes `.github/workflows/deploy.yml`:
   ```yaml
   name: Deploy to GitHub Pages
   
   on:
     push:
       branches: [ main ]
     pull_request:
       branches: [ main ]
   
   jobs:
     deploy:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v3
         - name: Deploy to GitHub Pages
           uses: peaceiris/actions-gh-pages@v3
           with:
             github_token: ${{ secrets.GITHUB_TOKEN }}
             publish_dir: ./
   ```

3. **Custom Domain (Optional)**
   ```bash
   # Add CNAME file to root directory
   echo "your-domain.com" > CNAME
   ```

### Manual Deployment

1. **Create gh-pages branch**
   ```bash
   git checkout --orphan gh-pages
   git rm -rf .
   git add .
   git commit -m "Initial GitHub Pages commit"
   git push origin gh-pages
   ```

2. **Configure repository settings**
   - Go to Settings > Pages
   - Select `gh-pages` branch as source
   - Save configuration

## 🌐 Netlify Deployment

### Method 1: Git Integration (Recommended)

1. **Connect Repository**
   - Login to [Netlify](https://netlify.com)
   - Click "New site from Git"
   - Connect your GitHub repository

2. **Build Settings**
   ```yaml
   # netlify.toml (already included)
   [build]
     publish = "."
     command = "echo 'No build required for static site'"
   
   [[headers]]
     for = "/*"
     [headers.values]
       X-Frame-Options = "DENY"
       X-XSS-Protection = "1; mode=block"
       X-Content-Type-Options = "nosniff"
   
   [[redirects]]
     from = "/api/*"
     to = "/.netlify/functions/:splat"
     status = 200
   ```

3. **Deploy**
   - Click "Deploy site"
   - Netlify will automatically deploy on every push

### Method 2: Manual Upload

1. **Prepare files**
   ```bash
   # Create deployment package
   zip -r food-maker-deploy.zip . -x "*.git*" "node_modules/*"
   ```

2. **Upload to Netlify**
   - Go to Netlify dashboard
   - Drag and drop the zip file

## ⚡ Vercel Deployment

### CLI Deployment

1. **Install Vercel CLI**
   ```bash
   npm i -g vercel
   ```

2. **Deploy**
   ```bash
   cd food-maker
   vercel --prod
   ```

### Git Integration

1. **Connect Repository**
   - Login to [Vercel](https://vercel.com)
   - Import your GitHub repository

2. **Configuration**
   ```json
   {
     "version": 2,
     "builds": [
       {
         "src": "**/*",
         "use": "@vercel/static"
       }
     ],
     "routes": [
       {
         "src": "/(.*)",
         "dest": "/$1"
       }
     ]
   }
   ```

## 🖥️ Custom Server Deployment

### Apache Configuration

1. **Upload files**
   ```bash
   # Upload via FTP/SFTP to web root
   scp -r . user@server:/var/www/html/food-maker/
   ```

2. **Configure .htaccess**
   ```apache
   # .htaccess
   RewriteEngine On
   
   # Force HTTPS
   RewriteCond %{HTTPS} off
   RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
   
   # Cache static assets
   <IfModule mod_expires.c>
     ExpiresActive On
     ExpiresByType image/jpg "access plus 1 month"
     ExpiresByType image/jpeg "access plus 1 month"
     ExpiresByType image/gif "access plus 1 month"
     ExpiresByType image/png "access plus 1 month"
     ExpiresByType text/css "access plus 1 month"
     ExpiresByType application/pdf "access plus 1 month"
     ExpiresByType text/javascript "access plus 1 month"
     ExpiresByType application/javascript "access plus 1 month"
   </IfModule>
   ```

### Nginx Configuration

```nginx
server {
    listen 80;
    server_name your-domain.com;
    root /var/www/food-maker;
    index index.html;

    # Gzip compression
    gzip on;
    gzip_types text/css application/javascript image/svg+xml;

    # Cache static assets
    location ~* \.(jpg|jpeg|png|gif|ico|css|js)$ {
        expires 1M;
        add_header Cache-Control "public, immutable";
    }

    # Handle SPA routing
    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

## 🔄 CI/CD Pipeline

### GitHub Actions Workflow

```yaml
name: Deploy Food Maker

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Validate HTML
        run: |
          sudo apt-get install -y tidy
          find . -name "*.html" -exec tidy -q -e {} \;
      
      - name: Validate CSS
        run: |
          npm install -g css-validator
          find . -name "*.css" -exec css-validator {} \;

  deploy:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Deploy to GitHub Pages
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./
          
      - name: Deploy to Netlify
        uses: nwtgck/actions-netlify@v1.2
        with:
          publish-dir: './.'
          production-branch: main
          github-token: ${{ secrets.GITHUB_TOKEN }}
          deploy-message: "Deploy from GitHub Actions"
        env:
          NETLIFY_AUTH_TOKEN: ${{ secrets.NETLIFY_AUTH_TOKEN }}
          NETLIFY_SITE_ID: ${{ secrets.NETLIFY_SITE_ID }}
```

## ⚙️ Environment Configuration

### Development Environment

```javascript
// config/development.js
const config = {
  environment: 'development',
  debug: true,
  apiUrl: 'http://localhost:3000',
  enableMockData: true,
  analytics: {
    enabled: false
  }
};
```

### Production Environment

```javascript
// config/production.js
const config = {
  environment: 'production',
  debug: false,
  apiUrl: 'https://api.foodmaker.com',
  enableMockData: false,
  analytics: {
    enabled: true,
    googleAnalyticsId: 'GA_MEASUREMENT_ID'
  }
};
```

### Environment Variables

```bash
# .env (for build tools)
NODE_ENV=production
SITE_URL=https://your-domain.com
GOOGLE_ANALYTICS_ID=GA_MEASUREMENT_ID
CONTACT_EMAIL=contact@foodmaker.com
```

## 🔧 Build Optimization

### Image Optimization

```bash
# Install imagemin for optimization
npm install -g imagemin-cli imagemin-webp imagemin-mozjpeg

# Optimize images
imagemin images/*.jpg --out-dir=images/optimized --plugin=mozjpeg
imagemin images/*.png --out-dir=images/optimized --plugin=pngquant
```

### CSS/JS Minification

```bash
# Install minification tools
npm install -g clean-css-cli uglify-js

# Minify CSS
cleancss -o styles.min.css styles.css

# Minify JavaScript
uglifyjs script.js -o script.min.js -c -m
```

## 📊 Performance Monitoring

### Lighthouse CI

```yaml
# .github/workflows/lighthouse.yml
name: Lighthouse CI
on: [push]
jobs:
  lighthouse:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Run Lighthouse CI
        run: |
          npm install -g @lhci/cli@0.8.x
          lhci autorun
        env:
          LHCI_GITHUB_APP_TOKEN: ${{ secrets.LHCI_GITHUB_APP_TOKEN }}
```

### Web Vitals Monitoring

```javascript
// Add to script.js
import {getCLS, getFID, getFCP, getLCP, getTTFB} from 'web-vitals';

function sendToAnalytics(metric) {
  gtag('event', metric.name, {
    event_category: 'Web Vitals',
    value: Math.round(metric.value),
    event_label: metric.id,
  });
}

getCLS(sendToAnalytics);
getFID(sendToAnalytics);
getFCP(sendToAnalytics);
getLCP(sendToAnalytics);
getTTFB(sendToAnalytics);
```

## 🐛 Troubleshooting

### Common Issues

#### 1. GitHub Pages 404 Error
```bash
# Ensure .nojekyll file exists
touch .nojekyll
git add .nojekyll
git commit -m "Add .nojekyll for GitHub Pages"
```

#### 2. Netlify Build Failures
```bash
# Check netlify.toml configuration
# Ensure all file paths are correct
# Verify no build command conflicts
```

#### 3. HTTPS Certificate Issues
```bash
# For custom domains, ensure DNS is properly configured
# Check CNAME/A records point to hosting provider
```

#### 4. Asset Loading Issues
```javascript
// Use relative paths for assets
// Avoid hardcoded domain names
const imagePath = './images/logo.jpg'; // ✅ Good
const imagePath = 'https://mydomain.com/images/logo.jpg'; // ❌ Avoid
```

### Debug Commands

```bash
# Test local server
python -m http.server 8000
# or
npx serve .

# Check HTML validation
tidy -q -e *.html

# Check broken links
npm install -g broken-link-checker
blc http://localhost:8000 -r
```

## 📞 Support

For deployment issues:

- **GitHub Pages**: [GitHub Pages Documentation](https://docs.github.com/en/pages)
- **Netlify**: [Netlify Support](https://docs.netlify.com/)
- **Vercel**: [Vercel Documentation](https://vercel.com/docs)
- **Project Issues**: [GitHub Issues](https://github.com/mallele-kranthi-kiran/food-maker/issues)

## 📄 Deployment Checklist

- [ ] Code is committed to main branch
- [ ] All tests pass
- [ ] Images are optimized
- [ ] CSS/JS is minified (if applicable)
- [ ] Environment variables are configured
- [ ] Custom domain is configured (if applicable)
- [ ] SSL certificate is active
- [ ] Analytics tracking is set up
- [ ] Error monitoring is configured
- [ ] Performance monitoring is active

---

**Deployment Guide maintained by**: [Mallele Kranthi Kiran](https://github.com/mallele-kranthi-kiran)

*Last updated: January 2024*