# Deployment Guide 🚀

This guide covers different deployment options for the Food Maker website.

## 📋 Table of Contents

- [GitHub Pages Deployment](#github-pages-deployment)
- [Netlify Deployment](#netlify-deployment)
- [Local Development](#local-development)
- [Custom Domain Setup](#custom-domain-setup)
- [Environment Configuration](#environment-configuration)
- [Troubleshooting](#troubleshooting)

## 🐙 GitHub Pages Deployment

### Automatic Deployment (Recommended)

The project includes a GitHub Actions workflow that automatically deploys to GitHub Pages.

1. **Enable GitHub Pages**:
   - Go to repository Settings → Pages
   - Source: "Deploy from a branch"
   - Branch: `gh-pages`
   - Folder: `/ (root)`

2. **Automatic Deployment**:
   - Push changes to `main` branch
   - GitHub Actions will automatically build and deploy
   - Site will be available at: `https://username.github.io/food-maker`

### Manual Deployment

If you prefer manual deployment:

```bash
# Clone the repository
git clone https://github.com/username/food-maker.git
cd food-maker

# Create gh-pages branch
git checkout --orphan gh-pages
git add .
git commit -m "Deploy to GitHub Pages"
git push origin gh-pages
```

## 🌐 Netlify Deployment

### Method 1: Git Integration (Recommended)

1. **Connect Repository**:
   - Login to [Netlify](https://netlify.com)
   - Click "New site from Git"
   - Choose GitHub and select your repository

2. **Build Settings**:
   - Build command: (leave empty)
   - Publish directory: `.` (root)
   - Click "Deploy site"

3. **Custom Domain** (Optional):
   - Go to Site settings → Domain management
   - Add custom domain
   - Configure DNS records

### Method 2: Manual Upload

1. **Prepare Files**:
   ```bash
   # Create a zip file of your project
   zip -r food-maker.zip . -x "*.git*" "node_modules/*"
   ```

2. **Upload to Netlify**:
   - Go to [Netlify](https://netlify.com)
   - Drag and drop the zip file
   - Site will be deployed automatically

### Netlify Configuration

The project includes `netlify.toml` with optimal settings:

```toml
[build]
  publish = "."
  command = ""

[dev]
  command = ""
  port = 8888

[[headers]]
  for = "/*"
  [headers.values]
    X-Frame-Options = "DENY"
    X-XSS-Protection = "1; mode=block"
    X-Content-Type-Options = "nosniff"
```

## 💻 Local Development

### Simple HTTP Server

```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000

# Node.js (if you have it installed)
npx http-server

# PHP
php -S localhost:8000
```

### Live Server (VS Code Extension)

1. Install "Live Server" extension
2. Right-click on `index.html`
3. Select "Open with Live Server"

## 🌍 Custom Domain Setup

### GitHub Pages with Custom Domain

1. **Add CNAME file**:
   ```bash
   echo "yourdomain.com" > CNAME
   git add CNAME
   git commit -m "Add custom domain"
   git push
   ```

2. **Configure DNS**:
   - Add CNAME record: `www` → `username.github.io`
   - Add A records for apex domain:
     ```
     185.199.108.153
     185.199.109.153
     185.199.110.153
     185.199.111.153
     ```

### Netlify with Custom Domain

1. **Add Domain in Netlify**:
   - Site settings → Domain management
   - Add custom domain

2. **Configure DNS**:
   - Add CNAME record: `www` → `your-site.netlify.app`
   - Add A record for apex domain → Netlify's IP

## ⚙️ Environment Configuration

### GitHub Actions Secrets

For advanced deployments, you might need:

```yaml
# .github/workflows/deploy.yml
env:
  GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
  # Add other secrets as needed
```

### Environment Variables

For dynamic content (future enhancements):

```javascript
// config.js
const config = {
  apiUrl: process.env.API_URL || 'https://api.example.com',
  environment: process.env.NODE_ENV || 'production'
};
```

## 🔧 Performance Optimization

### Image Optimization

```bash
# Optimize images before deployment
# Using imagemin (if you have Node.js)
npx imagemin images/*.jpg --out-dir=images/optimized
```

### Minification

For production deployment:

```bash
# Minify CSS
npx clean-css-cli styles.css -o styles.min.css

# Minify JavaScript
npx terser script.js -o script.min.js
```

## 🐛 Troubleshooting

### Common Issues

1. **404 Error on GitHub Pages**:
   - Check if `index.html` is in the root directory
   - Verify branch settings in repository settings

2. **CSS/JS Not Loading**:
   - Check file paths (use relative paths)
   - Ensure files are committed to the repository

3. **Images Not Displaying**:
   - Verify image file names and extensions
   - Check case sensitivity (important on Linux servers)

4. **Netlify Build Fails**:
   - Check `netlify.toml` configuration
   - Verify all files are included in the repository

### Debug Commands

```bash
# Check file structure
ls -la

# Verify git status
git status

# Check remote URLs
git remote -v

# Test local server
curl http://localhost:8000
```

## 📊 Monitoring and Analytics

### GitHub Pages Analytics

- Use Google Analytics
- Add tracking code to all HTML files
- Monitor via Google Analytics dashboard

### Netlify Analytics

- Built-in analytics available
- Access via Netlify dashboard
- Real-time visitor tracking

## 🔄 Continuous Deployment

### Workflow Triggers

The GitHub Actions workflow triggers on:
- Push to `main` branch
- Pull request merges
- Manual workflow dispatch

### Deployment Status

Check deployment status:
- GitHub: Actions tab in repository
- Netlify: Deploys section in dashboard

## 📞 Support

If you encounter deployment issues:

1. Check the [troubleshooting section](#troubleshooting)
2. Review GitHub Actions logs
3. Check Netlify deploy logs
4. Create an issue in the repository

---

Happy deploying! 🎉