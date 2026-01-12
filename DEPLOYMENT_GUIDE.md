# Netlify Deployment Guide

Complete guide to deploy the Static Component/Dynamic Data Architecture to Netlify with automatic daily deployments.

## 🚀 Quick Deploy (5 minutes)

### Option A: Deploy via Netlify Dashboard (Easiest)

1. **Create GitHub Repository**
   ```bash
   # Extract the zip file
   unzip static-component-export.zip
   cd static-component-export
   
   # Initialize Git
   git init
   git add .
   git commit -m "Initial commit: Static Component/Dynamic Data Architecture"
   
   # Create GitHub repo (via GitHub.com or CLI)
   # Then push:
   git remote add origin https://github.com/YOUR_USERNAME/static-component-dynamic-data.git
   git branch -M main
   git push -u origin main
   ```

2. **Connect to Netlify**
   - Go to [app.netlify.com](https://app.netlify.com)
   - Click "Add new site" → "Import an existing project"
   - Choose "GitHub" and authorize Netlify
   - Select your `static-component-dynamic-data` repository
   - Build settings:
     - **Build command:** (leave empty)
     - **Publish directory:** `.` (root)
   - Click "Deploy site"

3. **Configure Daily Deployments**
   - In Netlify dashboard, go to "Site settings" → "Build & deploy" → "Build hooks"
   - Click "Add build hook"
   - Name: "Daily Deployment"
   - Branch: `main`
   - Copy the webhook URL
   
   **Set up GitHub Actions:**
   - The included `.github/workflows/daily-deploy.yml` will handle daily deployments
   - Go to your GitHub repo → Settings → Secrets and variables → Actions
   - Add two secrets:
     - `NETLIFY_AUTH_TOKEN`: Get from Netlify → User settings → Applications → Personal access tokens
     - `NETLIFY_SITE_ID`: Get from Netlify → Site settings → General → Site details → API ID
   
   ✅ Done! Your site will now deploy daily at 3 AM UTC automatically.

### Option B: Deploy via Netlify CLI (Faster)

1. **Install Netlify CLI**
   ```bash
   npm install -g netlify-cli
   ```

2. **Login to Netlify**
   ```bash
   netlify login
   ```
   This will open a browser window to authenticate.

3. **Deploy**
   ```bash
   cd static-component-export
   
   # First deployment (creates new site)
   netlify deploy --prod
   
   # Follow prompts:
   # - Create & configure a new site
   # - Team: Choose your team
   # - Site name: static-component-dynamic-data (or custom)
   # - Publish directory: . (current directory)
   ```

4. **Set up Daily Deployments**
   - Push to GitHub (see Option A step 1)
   - Add GitHub Actions secrets (see Option A step 3)
   - The workflow will handle daily deployments automatically

## 📋 Configuration Files Included

### `netlify.toml`
- Build configuration (no build step needed)
- Security headers (X-Frame-Options, CSP, etc.)
- CORS headers for UCP endpoint
- Cache control for assets (1 year) and HTML (1 hour)
- Redirect rules for SPA-style routing

### `.github/workflows/daily-deploy.yml`
- Scheduled deployment: Daily at 3 AM UTC
- Manual trigger: Run workflow anytime from GitHub Actions tab
- Auto-deploy on push to main branch
- Requires two GitHub secrets: `NETLIFY_AUTH_TOKEN` and `NETLIFY_SITE_ID`

## 🔧 Advanced Configuration

### Custom Domain

1. In Netlify dashboard → Domain settings → Add custom domain
2. Follow DNS configuration instructions
3. Enable HTTPS (automatic with Let's Encrypt)

### Environment Variables

If you need to add environment variables:
1. Netlify dashboard → Site settings → Environment variables
2. Add variables (e.g., `XANO_API_KEY`, `OPENAI_API_KEY`)
3. These will be available during build (though not needed for static sites)

### Edge Functions

To add Cloudflare-style Workers functionality:
1. Create `netlify/edge-functions/` directory
2. Add JavaScript/TypeScript files
3. Configure in `netlify.toml`:
   ```toml
   [[edge_functions]]
     function = "api-proxy"
     path = "/api/*"
   ```

### Deploy Previews

Netlify automatically creates deploy previews for pull requests:
- Every PR gets a unique URL
- Test changes before merging
- No configuration needed

## 🔒 Security Best Practices

The included `netlify.toml` already configures:
- ✅ X-Frame-Options: DENY (prevent clickjacking)
- ✅ X-Content-Type-Options: nosniff (prevent MIME sniffing)
- ✅ X-XSS-Protection: enabled
- ✅ Referrer-Policy: strict-origin-when-cross-origin
- ✅ CORS headers for UCP endpoint

Additional recommendations:
- Enable "Branch deploys" only for `main` branch
- Set up "Deploy notifications" in Netlify (Slack, email, etc.)
- Use "Password protection" for staging sites

## 📊 Monitoring & Analytics

### Built-in Netlify Analytics
- Enable in Netlify dashboard → Analytics
- $9/month per site
- Server-side tracking (no client-side scripts)

### Custom Analytics (Already Configured)
The site includes GTM/GA4 integration:
- Add your GA4 Measurement ID to GTM container
- Events: `consent_updated`, `purchase`, `page_view`, `add_to_cart`
- BigQuery export for SQL analysis

## 🐛 Troubleshooting

### Build fails with "command not found"
- ✅ This is expected! The build command is intentionally empty.
- Ensure "Publish directory" is set to `.` (root)

### 404 errors on page refresh
- Check `netlify.toml` redirect rules
- Ensure SPA fallback is configured (already included)

### Assets not loading
- Verify paths in HTML use absolute paths (`/css/main.css`, not `css/main.css`)
- Check browser console for 404 errors

### Daily deployments not working
- Verify GitHub Actions secrets are set correctly
- Check Actions tab in GitHub repo for error logs
- Ensure `NETLIFY_AUTH_TOKEN` has not expired

## 📞 Support

- Netlify Docs: https://docs.netlify.com
- GitHub Actions Docs: https://docs.github.com/actions
- Community Forum: https://answers.netlify.com

## 🎉 Success Checklist

- [ ] Site deployed to Netlify
- [ ] Custom domain configured (optional)
- [ ] HTTPS enabled
- [ ] GitHub Actions secrets added
- [ ] Daily deployment workflow tested
- [ ] GTM/GA4 tracking verified
- [ ] UCP endpoint accessible at `/.well-known/ucp`
- [ ] Performance tested (Lighthouse score > 95)

---

**Deployment URL:** Your site will be live at `https://[site-name].netlify.app`

**Estimated Time:** 5-10 minutes for initial setup, then fully automated daily deployments.
