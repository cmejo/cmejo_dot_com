# GitHub Pages Setup Instructions

## Step 1: Create GitHub Repository

1. Go to GitHub.com and log in to your account
2. Click the "+" icon in the top right corner and select "New repository"
3. Name the repository: `cmejo.github.io` (this is the special naming convention for GitHub Pages user sites)
4. Make sure it's set to **Public** (required for GitHub Pages on free accounts)
5. Do NOT initialize with README, .gitignore, or license (we already have these files)
6. Click "Create repository"

## Step 2: Connect Local Repository to GitHub

Run these commands in your terminal:

```bash
git remote add origin https://github.com/cmejo/cmejo.github.io.git
git branch -M main
git push -u origin main
```

## Step 3: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click on "Settings" tab
3. Scroll down to "Pages" in the left sidebar
4. Under "Source", select "Deploy from a branch"
5. Select "main" branch and "/ (root)" folder
6. Click "Save"

## Step 4: Verify Deployment

- GitHub Pages will automatically build and deploy your site
- It may take a few minutes for the first deployment
- Your site will be available at: https://cmejo.github.io
- You can check the deployment status in the "Actions" tab of your repository

## Notes

- The site uses Jekyll, which is natively supported by GitHub Pages
- Any push to the main branch will automatically trigger a new deployment
- The Gemfile is configured specifically for GitHub Pages compatibility