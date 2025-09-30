# Christopher Mejo Ph.D. - Personal Website

A professional personal website built with Jekyll and the online-cv theme, hosted on GitHub Pages. This site showcases Christopher's extensive background as an AI researcher and theoretical computer scientist, presenting his resume information in an attractive, professional format.

## 🌐 Live Site

Visit the live website at: [https://cmejo.github.io](https://cmejo.github.io)

## 🚀 Features

- **Professional Layout**: Clean, modern design using the online-cv Jekyll theme
- **Responsive Design**: Optimized for desktop, tablet, and mobile devices  
- **Easy Content Management**: All content managed through YAML configuration files
- **GitHub Pages Integration**: Automatic deployment on every push to main branch
- **SEO Optimized**: Built-in SEO tags and sitemap generation
- **Mobile-First Design**: Touch-friendly navigation and interactions
- **Professional Assets**: Integrated resume PDF download and profile imagery
- **Social Integration**: Direct links to GitHub, LinkedIn, and personal website

## 📁 Project Structure

```
├── _config.yml              # Main Jekyll configuration
├── _data/
│   └── data.yml            # Personal and professional information
├── _includes/              # Theme template partials
├── _layouts/               # Page layouts
├── _sass/                  # Stylesheet source files
├── assets/
│   ├── css/               # Compiled stylesheets
│   ├── images/            # Profile images and graphics
│   ├── files/             # Resume PDF and documents
│   └── plugins/           # Font Awesome and Bootstrap
├── index.html             # Main page template
├── Gemfile                # Ruby dependencies
└── README.md              # This file
```

## 🛠️ Local Development

### Prerequisites

- **Ruby**: Version 2.7 or higher (recommended: 3.0+)
- **Bundler gem**: `gem install bundler`
- **Git**: For version control
- **Text Editor**: VS Code, Sublime Text, or similar

### Initial Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/cmejo/cmejo.github.io.git
   cd cmejo.github.io
   ```

2. **Install Ruby dependencies:**
   ```bash
   bundle install
   ```
   
   If you encounter permission issues, try:
   ```bash
   bundle install --path vendor/bundle
   ```

3. **Build the site:**
   ```bash
   bundle exec jekyll build
   ```

4. **Serve locally with live reload:**
   ```bash
   bundle exec jekyll serve --livereload
   ```
   
   Alternative options:
   ```bash
   # Serve on different port
   bundle exec jekyll serve --port 4001
   
   # Serve with drafts
   bundle exec jekyll serve --drafts
   
   # Force regeneration
   bundle exec jekyll serve --force_polling
   ```

5. **Open your browser to `http://localhost:4000`**

### Development Workflow

1. Make changes to `_data/data.yml` or other files
2. Save the file (live reload will automatically refresh the browser)
3. Test changes locally before committing
4. Commit and push to deploy to GitHub Pages

## ✏️ Content Management

All website content is managed through YAML configuration files, making updates simple and version-controlled.

### Main Data File Structure

The primary content is stored in `_data/data.yml` with the following sections:

#### Sidebar Section
```yaml
sidebar:
  name: Christopher Mejo Ph.D.
  tagline: AI Researcher & Theoretical Computer Scientist
  avatar: profile.png  # Image file in assets/images/
  email: work@cmejo.com
  phone: (917) 747-8865
  website: https://cmejo.com
  linkedin: cmejolinkedin
  github: cmejo
  pdf: assets/files/christopher-mejo-resume.pdf
```

#### Career Profile Section
```yaml
career-profile:
  title: Executive Summary
  summary: |
    Your professional summary here...
    Use pipe (|) for multi-line text.
```

#### Education Section
```yaml
education:
  title: Education
  info:
  - degree: Ph.D. in Physics
    university: Harvard University
    time: 2007-2010
    details: |
      Detailed description of the degree...
```

#### Professional Experience Section
```yaml
experiences:
  title: Professional Experience
  info:
  - role: Senior Data Scientist
    time: 2021-Present
    company: Braverock LLC
    details: |
      Job description and achievements...
      - Use bullet points for key accomplishments
      - Include quantifiable results when possible
```

#### Skills Section
```yaml
skills:
  title: Skills & Proficiency
  toolset:
  - name: Quantum Computing
    level: 98%  # Percentage for skill bar
    details: "Specific technologies and tools"
```

### Content Update Procedures

#### 1. Updating Professional Information

**To update contact information:**
1. Edit the `sidebar` section in `_data/data.yml`
2. Update email, phone, social links as needed
3. Test locally with `bundle exec jekyll serve`
4. Commit and push changes

**To update work experience:**
1. Add new entries to the `experiences.info` array
2. Follow the existing format with role, time, company, and details
3. Use bullet points in the details section for achievements
4. Include quantifiable metrics when possible

**To update education:**
1. Modify entries in the `education.info` array
2. Include degree, university, time period, and detailed description

#### 2. Adding New Sections

To add new sections (projects, publications, etc.):
1. Add the new section to `_data/data.yml`
2. Create corresponding include file in `_includes/` if needed
3. Update the main layout to include the new section

#### 3. Updating Assets

**Profile Image:**
1. Replace `assets/images/profile.png` with new image
2. Recommended size: 300x300px, PNG or JPG format
3. Optimize image size for web (< 100KB recommended)

**Resume PDF:**
1. Replace `assets/files/christopher-mejo-resume.pdf`
2. Ensure filename matches the path in `sidebar.pdf`
3. Keep file size reasonable (< 5MB)

**Other Images:**
- Place additional images in `assets/images/`
- Reference them in YAML using relative paths

#### 4. Deployment Process

**Automatic Deployment:**
1. Make changes to any file
2. Commit changes:
   ```bash
   git add .
   git commit -m "Descriptive commit message"
   git push origin main
   ```
3. GitHub Pages automatically rebuilds (usually takes 1-2 minutes)
4. Check the Actions tab for build status

**Manual Verification:**
1. Visit the live site to verify changes
2. Test on mobile devices
3. Check all links and downloads work correctly

## 🎨 Theme Customization

The site uses the online-cv theme with customizable styling options.

### Color Schemes

Available color schemes (set in `_config.yml`):
- `blue` (default)
- `turquoise`
- `green`
- `berry`
- `orange`
- `ceramic`

```yaml
# In _config.yml
theme_skin: blue
```

### Custom Styling

**SASS Files Structure:**
```
_sass/
├── _base.scss           # Base styles and typography
├── _default.scss        # Main theme styles
├── _mixins.scss         # SASS mixins and functions
├── _responsive.scss     # Mobile responsive styles
├── _print.scss          # Print stylesheet
├── _utilities.scss      # Utility classes
└── skins/
    ├── _blue.scss       # Blue color scheme
    ├── _turquoise.scss  # Turquoise color scheme
    └── ...              # Other color schemes
```

**To customize styles:**
1. Edit existing SASS files in `_sass/`
2. Create custom CSS in `assets/css/main.scss`
3. Override specific variables or add new styles

**Example customizations:**
```scss
// In assets/css/main.scss
---
---
@import "main";

// Custom overrides
.sidebar-wrapper {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

.main-wrapper .section-title {
  color: #2c3e50;
  font-weight: 600;
}
```

### Layout Modifications

**Template Files:**
- `_layouts/default.html` - Main page layout
- `_includes/sidebar.html` - Sidebar content
- `_includes/about.html` - About section
- `_includes/career-profile.html` - Career profile section
- `_includes/experiences.html` - Work experience section
- `_includes/education.html` - Education section
- `_includes/skills.html` - Skills section

**To modify layouts:**
1. Edit the appropriate include file
2. Test changes locally
3. Commit and deploy

## 🔄 Maintenance Guide

### Regular Maintenance Tasks

#### Monthly Tasks
- [ ] Update professional experience if new roles/achievements
- [ ] Review and update skills section with new technologies
- [ ] Check all external links for validity
- [ ] Update resume PDF if significant changes
- [ ] Review site analytics (if enabled)

#### Quarterly Tasks  
- [ ] Update Ruby gems: `bundle update`
- [ ] Review and update contact information
- [ ] Check mobile responsiveness on new devices
- [ ] Backup site data and configuration
- [ ] Review site performance and loading times

#### Annual Tasks
- [ ] Major content review and refresh
- [ ] Update professional headshot if needed
- [ ] Review theme for updates or alternatives
- [ ] Audit and update all sections for accuracy
- [ ] Consider adding new sections (publications, projects, etc.)

### Content Update Workflow

#### For Regular Updates
1. **Create a branch for changes:**
   ```bash
   git checkout -b update-experience
   ```

2. **Make changes to `_data/data.yml`**

3. **Test locally:**
   ```bash
   bundle exec jekyll serve
   ```

4. **Commit and push:**
   ```bash
   git add _data/data.yml
   git commit -m "Update: Add new position at Company X"
   git push origin update-experience
   ```

5. **Create pull request and merge to main**

#### For Major Updates
1. **Backup current data:**
   ```bash
   cp _data/data.yml _data/data.yml.backup
   ```

2. **Make extensive changes**

3. **Test thoroughly:**
   ```bash
   bundle exec jekyll build
   bundle exec jekyll serve
   ```

4. **Deploy to staging branch first (if available)**

5. **Merge to main after verification**

### Dependency Management

#### Keeping Jekyll Updated
```bash
# Check current versions
bundle list

# Update all gems
bundle update

# Update specific gem
bundle update jekyll

# Check for security vulnerabilities
bundle audit
```

#### Ruby Version Management
```bash
# Check current Ruby version
ruby --version

# Update Ruby (using rbenv)
rbenv install 3.1.0
rbenv global 3.1.0

# Reinstall gems for new Ruby version
bundle install
```

### Backup and Recovery

#### What to Backup
- `_data/data.yml` (most important)
- `_config.yml`
- Custom SASS files in `_sass/`
- Assets in `assets/` directory
- Any custom layouts or includes

#### Backup Methods
1. **Git repository** (primary backup)
2. **Local copies** of important files
3. **Cloud storage** for assets (images, PDFs)

#### Recovery Procedures
```bash
# Restore from git history
git checkout HEAD~1 -- _data/data.yml

# Restore entire repository state
git reset --hard <commit-hash>

# Restore specific file from backup
cp _data/data.yml.backup _data/data.yml
```

### Performance Monitoring

#### Key Metrics to Monitor
- Page load time (target: < 3 seconds)
- Mobile performance scores
- Image optimization ratios
- Build time (target: < 30 seconds)

#### Tools for Monitoring
- Google PageSpeed Insights
- GTmetrix
- Lighthouse (built into Chrome DevTools)
- GitHub Actions build times

### Security Considerations

#### Best Practices
- Keep dependencies updated
- Don't commit sensitive information
- Use HTTPS for all external links
- Regularly audit third-party resources
- Monitor for broken links or compromised resources

#### Security Checklist
- [ ] No API keys or passwords in repository
- [ ] All external links use HTTPS
- [ ] Dependencies are up to date
- [ ] No executable files in assets
- [ ] Contact information is professional-only

## 🚀 Deployment

### Automatic Deployment (GitHub Pages)

The site is automatically deployed when changes are pushed to the main branch:

1. **Trigger**: Push to main branch or merge pull request
2. **Build Process**: GitHub Actions runs Jekyll build
3. **Deployment**: Built site is served at `https://cmejo.github.io`
4. **Timeline**: Usually completes within 1-2 minutes

### Deployment Verification

**Check build status:**
1. Go to repository "Actions" tab
2. Look for green checkmark (success) or red X (failure)
3. Click on workflow run for detailed logs

**Verify live site:**
1. Visit `https://cmejo.github.io`
2. Check that changes are reflected
3. Test functionality (links, downloads, mobile view)

### Advanced Deployment Options

#### Custom Domain Setup
1. **Add CNAME file:**
   ```bash
   echo "yourdomain.com" > CNAME
   git add CNAME
   git commit -m "Add custom domain"
   git push origin main
   ```

2. **Configure DNS:**
   - Add CNAME record pointing to `username.github.io`
   - Or A records pointing to GitHub Pages IPs

3. **Enable HTTPS:**
   - GitHub Pages automatically provides SSL certificates
   - May take up to 24 hours to activate

#### Branch-based Deployment
```bash
# Deploy from different branch
# Set in repository Settings > Pages > Source
# Choose branch: gh-pages, main, or docs folder
```

#### Manual Build and Deploy
```bash
# Build site locally
bundle exec jekyll build

# The _site directory contains the built site
# Can be deployed to any static hosting service
```

## ⚙️ Advanced Configuration

### Jekyll Configuration (_config.yml)

```yaml
# Site settings
title: Christopher Mejo Ph.D.
description: AI Researcher & Theoretical Computer Scientist
url: "https://cmejo.github.io"
baseurl: ""

# Theme settings
theme_skin: blue
chrome_mobile_color: "#313131"

# Build settings
markdown: kramdown
highlighter: rouge
permalink: pretty

# Plugins
plugins:
  - jekyll-feed
  - jekyll-sitemap
  - jekyll-seo-tag

# Exclude from processing
exclude:
  - Gemfile
  - Gemfile.lock
  - node_modules
  - vendor/bundle/
  - vendor/cache/
  - vendor/gems/
  - vendor/ruby/
  - README.md
  - LICENSE

# SEO settings
author: Christopher Mejo
twitter:
  username: # Add if you have Twitter
  card: summary

# Analytics (optional)
google_analytics: # Add GA tracking ID if desired
```

### Environment-Specific Settings

**Development (_config_dev.yml):**
```yaml
# Override settings for local development
url: "http://localhost:4000"
baseurl: ""
show_drafts: true
```

**Usage:**
```bash
bundle exec jekyll serve --config _config.yml,_config_dev.yml
```

### Custom Plugins and Extensions

**Gemfile additions:**
```ruby
# Add custom gems
gem "jekyll-redirect-from"
gem "jekyll-archives"
gem "jekyll-paginate"
```

**Plugin configuration:**
```yaml
# In _config.yml
plugins:
  - jekyll-redirect-from
  - jekyll-archives

# Plugin-specific settings
archives:
  enabled: true
  layout: archive
  permalinks:
    year: '/:year/'
    month: '/:year/:month/'
```

### Content Collections

**For additional content types:**
```yaml
# In _config.yml
collections:
  projects:
    output: true
    permalink: /:collection/:name/
  publications:
    output: true
    permalink: /:collection/:name/
```

**Directory structure:**
```
_projects/
├── project-1.md
└── project-2.md
_publications/
├── paper-1.md
└── paper-2.md
```

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Android Chrome)

## 🔧 Troubleshooting Guide

### Common Build Issues

#### 1. YAML Syntax Errors
**Problem**: Site fails to build due to YAML formatting issues
**Symptoms**: 
- Build fails in GitHub Actions
- Local Jekyll serve shows parsing errors
- Missing or malformed content sections

**Solutions:**
```bash
# Validate YAML syntax online or with tools
# Check for common issues:
# - Incorrect indentation (use spaces, not tabs)
# - Missing quotes around special characters
# - Unescaped colons in text content
# - Missing pipe (|) for multi-line text

# Example of correct YAML formatting:
career-profile:
  title: Executive Summary
  summary: |
    This is a multi-line summary.
    Each line should be properly indented.
    Special characters like : should be in quotes if needed.
```

#### 2. Missing Images or Files
**Problem**: Images don't display or PDF downloads fail
**Symptoms**:
- Broken image placeholders
- 404 errors for resume download
- Missing profile picture

**Solutions:**
```bash
# Check file paths and names
ls assets/images/profile.png
ls assets/files/christopher-mejo-resume.pdf

# Ensure correct file references in _data/data.yml
# File paths are case-sensitive
# Use forward slashes (/) not backslashes (\)
```

#### 3. GitHub Pages Build Failures
**Problem**: Site builds locally but fails on GitHub Pages
**Symptoms**:
- Green checkmark locally, red X in GitHub Actions
- Site not updating after push
- Email notifications about failed builds

**Solutions:**
1. Check the Actions tab in GitHub repository
2. Look for specific error messages in build logs
3. Common causes:
   - Unsupported Jekyll plugins
   - File size limits exceeded
   - Invalid _config.yml settings

```bash
# Test with GitHub Pages environment locally
bundle exec jekyll build --safe
```

### Local Development Issues

#### 1. Ruby/Bundler Installation Problems
**Problem**: Cannot install dependencies or run Jekyll
**Symptoms**:
- `bundle install` fails
- Ruby version conflicts
- Permission denied errors

**Solutions:**
```bash
# Check Ruby version
ruby --version  # Should be 2.7+

# Install bundler if missing
gem install bundler

# Install with local path if permissions issue
bundle install --path vendor/bundle

# Update bundler if needed
gem update bundler

# For macOS with Homebrew
brew install ruby
echo 'export PATH="/usr/local/opt/ruby/bin:$PATH"' >> ~/.zshrc
```

#### 2. Port Conflicts
**Problem**: Cannot serve on default port 4000
**Solutions:**
```bash
# Use alternative port
bundle exec jekyll serve --port 4001

# Check what's using port 4000
lsof -i :4000

# Kill process using port (if safe to do so)
kill -9 <PID>
```

#### 3. Live Reload Not Working
**Problem**: Changes don't automatically refresh browser
**Solutions:**
```bash
# Enable live reload explicitly
bundle exec jekyll serve --livereload

# Force polling for file changes (useful on some systems)
bundle exec jekyll serve --force_polling

# Clear Jekyll cache
bundle exec jekyll clean
bundle exec jekyll serve
```

#### 4. Slow Build Times
**Problem**: Jekyll takes too long to build/rebuild
**Solutions:**
```bash
# Enable incremental builds
bundle exec jekyll serve --incremental

# Exclude unnecessary files in _config.yml
exclude:
  - vendor/
  - node_modules/
  - .git/
  - .github/

# Use --profile to identify slow components
bundle exec jekyll build --profile
```

### Content Issues

#### 1. Text Formatting Problems
**Problem**: Text doesn't display correctly
**Solutions:**
- Use `|` for multi-line text blocks
- Escape special characters: `"text with: colons"`
- Check indentation (use spaces, not tabs)
- Validate HTML entities: `&amp;` for `&`

#### 2. Social Links Not Working
**Problem**: LinkedIn, GitHub links broken
**Solutions:**
```yaml
# Correct format in _data/data.yml
sidebar:
  linkedin: username  # Just username, not full URL
  github: username    # Just username, not full URL
  website: https://full-url.com  # Full URL for website
```

#### 3. Skills Bar Not Displaying
**Problem**: Skill percentage bars don't show
**Solutions:**
```yaml
# Ensure level is numeric with % sign
skills:
  toolset:
  - name: Python
    level: 95%  # Must include % symbol
    details: "Description here"
```

### Performance Issues

#### 1. Slow Page Loading
**Solutions:**
- Optimize images (compress, use WebP format)
- Minimize CSS/JS files
- Use CDN for external resources
- Check image file sizes (keep under 100KB for profile images)

#### 2. Mobile Display Issues
**Solutions:**
- Test responsive design with browser dev tools
- Check viewport meta tag in `_includes/head.html`
- Validate CSS media queries
- Test on actual mobile devices

### Emergency Recovery

#### 1. Site Completely Broken
**Steps:**
1. Revert to last working commit:
   ```bash
   git log --oneline  # Find last working commit
   git revert <commit-hash>
   git push origin main
   ```

2. Or reset to previous state:
   ```bash
   git reset --hard <commit-hash>
   git push --force origin main  # Use with caution
   ```

#### 2. Lost Content
**Recovery:**
1. Check git history: `git log --follow _data/data.yml`
2. Restore from previous commit: `git checkout <commit> -- _data/data.yml`
3. Use GitHub's file history feature in web interface

### Getting Help

#### 1. Debug Information to Collect
When seeking help, provide:
- Jekyll version: `bundle exec jekyll --version`
- Ruby version: `ruby --version`
- Error messages (full text)
- Recent changes made
- Browser and OS information

#### 2. Useful Resources
- [Jekyll Documentation](https://jekyllrb.com/docs/)
- [GitHub Pages Documentation](https://docs.github.com/en/pages)
- [YAML Validator](https://yamlchecker.com/)
- [Online-CV Theme Documentation](https://github.com/sharu725/online-cv)

#### 3. Testing Checklist
Before deploying changes:
- [ ] YAML syntax is valid
- [ ] Site builds locally without errors
- [ ] All images display correctly
- [ ] All links work (internal and external)
- [ ] Resume PDF downloads successfully
- [ ] Mobile layout looks correct
- [ ] Contact information is accurate

## 📋 Quick Reference

### Essential Commands
```bash
# Start local development
bundle exec jekyll serve --livereload

# Build for production
bundle exec jekyll build

# Update dependencies
bundle update

# Clean build cache
bundle exec jekyll clean

# Validate YAML
ruby -e "require 'yaml'; YAML.load_file('_data/data.yml')"
```

### Key Files to Remember
- `_data/data.yml` - All content and personal information
- `_config.yml` - Site configuration and settings
- `assets/images/profile.png` - Profile picture
- `assets/files/christopher-mejo-resume.pdf` - Resume download
- `Gemfile` - Ruby dependencies

### Common YAML Patterns
```yaml
# Multi-line text
summary: |
  First line of text.
  Second line of text.

# List items
experiences:
  info:
  - role: Position Title
    company: Company Name
    time: 2021-Present
    details: |
      Description here...

# Conditional content
sidebar:
  about: True  # Show/hide sections
  education: True
```

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

This is a personal website, but suggestions and improvements are welcome:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Make your changes
4. Test locally (`bundle exec jekyll serve`)
5. Commit changes (`git commit -am 'Add improvement'`)
6. Push to branch (`git push origin feature/improvement`)
7. Submit a pull request

### Contribution Guidelines
- Test all changes locally before submitting
- Follow existing code style and formatting
- Update documentation if adding new features
- Ensure mobile responsiveness for any layout changes

## 📞 Contact & Support

### Primary Contact
- **Email**: work@cmejo.com
- **LinkedIn**: [cmejolinkedin](https://linkedin.com/in/cmejolinkedin)
- **GitHub**: [cmejo](https://github.com/cmejo)
- **Website**: [cmejo.com](https://cmejo.com)

### Technical Support
For technical issues with this website:
1. Check the troubleshooting guide above
2. Search existing GitHub issues
3. Create a new issue with detailed description
4. Include error messages and system information

### Content Updates
For content corrections or updates:
1. Create an issue describing the change needed
2. Or submit a pull request with the correction
3. Include source/verification for factual changes

---

## 📚 Additional Resources

- [Jekyll Documentation](https://jekyllrb.com/docs/)
- [GitHub Pages Documentation](https://docs.github.com/en/pages)
- [Online-CV Theme Repository](https://github.com/sharu725/online-cv)
- [YAML Syntax Guide](https://docs.ansible.com/ansible/latest/reference_appendices/YAMLSyntax.html)
- [Markdown Guide](https://www.markdownguide.org/)

---

Built with ❤️ using Jekyll and GitHub Pages | Last updated: 2024