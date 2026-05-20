# GitHub Pages Deployment Guide

This guide will help you deploy your portfolio to GitHub Pages so it's accessible online.

## Prerequisites

- GitHub account (free at github.com)
- Git installed on your computer
- VS Code or any text editor
- The portfolio files from this folder

## Step-by-Step Deployment

### Step 1: Create a GitHub Repository

1. Go to [github.com](https://github.com) and sign in
2. Click the **+** icon in the top right → **New repository**
3. Name it `your-username.github.io` (replace "your-username" with your actual GitHub username)
4. Make it **Public** (required for GitHub Pages)
5. Click **Create repository**

### Step 2: Initialize Git in Your Portfolio Folder

1. Open terminal/command prompt
2. Navigate to your PORTFOLIO folder:
   ```bash
   cd /Users/vinayv/Desktop/PORTFOLIO
   ```

3. Initialize git:
   ```bash
   git init
   ```

4. Add all files:
   ```bash
   git add .
   ```

5. Create initial commit:
   ```bash
   git commit -m "Initial portfolio upload"
   ```

### Step 3: Connect to GitHub Repository

1. Add the remote repository (from your new GitHub repo):
   ```bash
   git remote add origin https://github.com/your-username/your-username.github.io.git
   ```

2. Rename branch to main (if needed):
   ```bash
   git branch -M main
   ```

3. Push to GitHub:
   ```bash
   git push -u origin main
   ```

### Step 4: Verify Deployment

1. Wait 1-2 minutes for GitHub to build your site
2. Visit `https://your-username.github.io` in your browser
3. Your portfolio should now be live!

## Making Updates

To update your portfolio after making changes:

```bash
cd /Users/vinayv/Desktop/PORTFOLIO
git add .
git commit -m "Update portfolio with new content"
git push origin main
```

## Troubleshooting

### Site not showing?
- Wait a few minutes for GitHub to rebuild
- Check repository settings → Pages → ensure main branch is selected
- Verify repository is public

### Images not loading?
- Check image paths in HTML files
- Ensure images are in the `images/` folder
- Use relative paths like `images/filename.png`

### Links not working?
- Use relative paths, not absolute paths
- Example: `about.html` instead of `/Users/vinayv/Desktop/PORTFOLIO/about.html`

## Custom Domain (Optional)

To use a custom domain (yourdomain.com):

1. In GitHub repository settings → Pages
2. Add your domain under "Custom domain"
3. Update your domain registrar's DNS records to point to GitHub Pages

---

**Your portfolio is now ready to be submitted!** 
Visit your live site and verify all pages work correctly before submitting the URL to your assignment.
