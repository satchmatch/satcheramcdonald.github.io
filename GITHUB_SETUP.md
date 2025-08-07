# GitHub Pages Setup with Custom Domain

This guide will help you deploy your portfolio to GitHub Pages with the custom domain `satcheramcdonald.com`.

## 📋 Prerequisites

1. **Domain Purchase**: You need to own `satcheramcdonald.com`

   - Purchase from any domain registrar (GoDaddy, Namecheap, Google Domains, etc.)

2. **GitHub Account**: Make sure you have a GitHub account

## 🚀 Step-by-Step Setup

### 1. Create GitHub Repository

1. Go to [GitHub.com](https://github.com) and sign in
2. Click the "+" icon in the top right, then "New repository"
3. **Repository name**: `satcheramcdonald.github.io` (recommended for personal sites)
   - Alternative: Any name like `portfolio` or `website`
4. **Description**: "Professional portfolio website"
5. Make it **Public** (required for free GitHub Pages)
6. **DO NOT** initialize with README, .gitignore, or license (we already have files)
7. Click "Create repository"

### 2. Connect Local Repository to GitHub

Run these commands in your terminal (replace `YOUR_USERNAME` with your GitHub username):

```bash
# Set the main branch
git branch -M main

# Add GitHub remote (use the repository you just created)
git remote add origin https://github.com/YOUR_USERNAME/satcheramcdonald.github.io.git

# Push your code to GitHub
git push -u origin main
```

### 3. Configure GitHub Pages

1. Go to your repository on GitHub
2. Click "Settings" tab
3. Scroll down to "Pages" in the left sidebar
4. Under "Source":
   - Select "GitHub Actions" (recommended)
   - This will use our automated deployment workflow
5. The CNAME file will automatically configure your custom domain

### 4. Configure DNS Settings

**At your domain registrar** (where you bought satcheramcdonald.com):

#### Option A: Root Domain Setup (Recommended)

Add these A records for `satcheramcdonald.com`:

```
Type: A    Name: @    Value: 185.199.108.153
Type: A    Name: @    Value: 185.199.109.153
Type: A    Name: @    Value: 185.199.110.153
Type: A    Name: @    Value: 185.199.111.153
```

Add CNAME record for www subdomain:

```
Type: CNAME    Name: www    Value: YOUR_USERNAME.github.io
```

#### Option B: Subdomain Setup (Alternative)

If you prefer `www.satcheramcdonald.com`:

```
Type: CNAME    Name: www    Value: YOUR_USERNAME.github.io
```

### 5. Verify Custom Domain

1. In your GitHub repository settings → Pages
2. Under "Custom domain", enter: `satcheramcdonald.com`
3. Check "Enforce HTTPS" (wait for it to become available)
4. GitHub will verify your domain (may take a few minutes)

## 🔧 DNS Propagation

- DNS changes can take 24-48 hours to propagate globally
- You can check propagation status at: https://www.whatsmydns.net/
- Your site will be accessible at both:
  - `https://satcheramcdonald.com`
  - `https://YOUR_USERNAME.github.io` (backup)

## ✅ Final Steps

1. **Test your site**: Visit `https://satcheramcdonald.com` after DNS propagation
2. **Update social links**: Add your actual LinkedIn and GitHub URLs in the footer
3. **Add resume**: Upload your PDF resume to the `assets/` folder
4. **Monitor**: Check GitHub Actions tab for deployment status

## 🔍 Troubleshooting

### Common Issues:

1. **404 Error**: Check that your repository is public and GitHub Pages is enabled
2. **DNS Issues**: Verify DNS records with your domain registrar
3. **HTTPS Certificate**: May take up to 24 hours to provision
4. **Build Failures**: Check GitHub Actions tab for error details

### Useful Commands:

```bash
# Check current remote
git remote -v

# Add changes and push updates
git add .
git commit -m "Update website"
git push origin main
```

## 📞 Need Help?

If you encounter issues:

1. Check GitHub Pages documentation: https://docs.github.com/en/pages
2. Verify DNS settings with your domain registrar
3. Check GitHub repository settings → Pages section

---

**Your website will be live at:** `https://satcheramcdonald.com` 🎉
