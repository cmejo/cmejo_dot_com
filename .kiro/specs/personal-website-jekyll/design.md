# Design Document

## Overview

The personal website for Christopher Mejo Ph.D. will be built using Jekyll and the online-cv theme (https://github.com/sharu725/online-cv), hosted on GitHub Pages. This theme provides a clean, professional single-page layout optimized for academic and technical professionals. The site will be configured through YAML data files and Markdown content, making it easy to maintain and update.

## Architecture

### Site Structure
```
personal-website/
├── _config.yml              # Main Jekyll configuration
├── _data/
│   └── data.yml            # All personal/professional data
├── _includes/              # Theme partials (from online-cv)
├── _layouts/               # Theme layouts (from online-cv)
├── _sass/                  # Theme styles (from online-cv)
├── assets/
│   ├── images/
│   │   └── profile.jpg     # Professional headshot from cmejo.com
│   ├── files/
│   │   └── christopher-mejo-resume.pdf  # Resume PDF download
│   └── css/               # Compiled styles
├── index.html             # Main page template
├── Gemfile                # Ruby dependencies
└── README.md              # Documentation
```

### Technology Stack
- **Static Site Generator**: Jekyll 4.x
- **Theme**: online-cv by Sharu725
- **Hosting**: GitHub Pages
- **Styling**: SASS/SCSS with responsive design
- **Font**: Professional web fonts (likely Roboto/Open Sans)
- **Icons**: Font Awesome for social links and section icons

## Components and Interfaces

### Header Section
- **Profile Image**: Professional headshot sourced from cmejo.com (300x300px recommended)
- **Name & Title**: "Christopher Mejo Ph.D." with subtitle "AI Researcher & Theoretical Computer Scientist"
- **Contact Information**: Email, phone, address, website links
- **Social Links**: GitHub, LinkedIn with Font Awesome icons
- **Resume Download**: PDF download link with download icon

### Main Content Sections

#### 1. Executive Summary
- Condensed version of the professional summary
- Key expertise areas: Quantum Computing, AI Research, Machine Learning
- Notable achievements: Harvard PhD at 22, TS/SCI clearance, Google Summer of Code

#### 2. Education Section
- Harvard University entries (B.S. and Ph.D.)
- MIT Postdoctoral Fellowship
- Dates, degrees, and notable details (advisor information)

#### 3. Professional Experience
- Chronological work history (most recent first)
- Company names, positions, dates
- Bullet points for key achievements and technologies
- Emphasis on quantifiable results (23% Sharpe ratio improvement, 93% accuracy, etc.)

#### 4. Skills Section
- Technical skills organized by category:
  - Quantum Computing: Qiskit, Cirq, VQE, Error Correction
  - Machine Learning: TensorFlow, PyTorch, Transformers, RL
  - Programming: Python, R, C++, JavaScript
  - Infrastructure: MLOps, Kubernetes, Apache Airflow

#### 5. Projects/Research Highlights
- Google Summer of Code Fellowship details
- Sandia National Labs quantum research
- Key publications or notable work

### Responsive Design
- Mobile-first approach with breakpoints at 768px and 1024px
- Collapsible navigation for mobile devices
- Optimized typography and spacing for readability
- Touch-friendly interactive elements

## Data Models

### Main Configuration (_config.yml)
```yaml
title: Christopher Mejo Ph.D.
description: AI Researcher & Theoretical Computer Scientist
url: "https://cmejo.github.io"
baseurl: ""
theme: online-cv
```

### Personal Data Structure (_data/data.yml)
```yaml
sidebar:
  name: Christopher Mejo
  tagline: AI Researcher & Theoretical Computer Scientist
  avatar: profile.jpg
  email: work@cmejo.com
  phone: (917) 747-8865
  website: cmejo.com
  linkedin: cmejolinkedin
  github: cmejo
  pdf: assets/files/christopher-mejo-resume.pdf
  
career-profile:
  title: Executive Summary
  summary: |
    Theoretical computer scientist and AI researcher bridging quantum computing 
    and production-scale machine learning systems...

education:
  - degree: Ph.D. in Physics
    university: Harvard University
    time: 2007-2010
    details: |
      Completed at age 22. Advanced research in theoretical physics...

experiences:
  - role: Senior Data Scientist
    time: 2021-Ongoing
    company: Braverock LLC
    details: |
      Architected cutting-edge reinforcement learning trading systems...
```

## Error Handling

### Build Errors
- Jekyll build validation for YAML syntax
- Image optimization and fallbacks for missing assets
- Graceful degradation for missing social links

### Content Validation
- YAML schema validation for data structure
- Markdown linting for content sections
- Link checking for external URLs

### Performance Optimization
- Image compression and WebP format support
- CSS/JS minification in production
- CDN integration for Font Awesome and web fonts

## Testing Strategy

### Local Development
- Jekyll serve with live reload for development
- Cross-browser testing (Chrome, Firefox, Safari, Edge)
- Mobile device testing using browser dev tools

### Content Testing
- Spell check and grammar validation
- Link validation for all external URLs
- Professional review of content accuracy

### Deployment Testing
- GitHub Pages build validation
- Performance testing with Lighthouse
- Accessibility testing (WCAG 2.1 compliance)
- SEO optimization validation

### Responsive Testing
- Mobile device testing (iOS Safari, Android Chrome)
- Tablet layout validation
- Desktop browser compatibility
- Print stylesheet testing

## Deployment Pipeline

### GitHub Pages Integration
1. Repository setup with GitHub Pages enabled
2. Automatic builds on push to main branch
3. Custom domain configuration (optional)
4. SSL certificate through GitHub Pages

### Content Management
- Direct YAML editing for quick updates
- Git workflow for version control
- Branch protection for production stability
- Documentation for future maintenance

## Security Considerations

### Data Privacy
- No sensitive information in public repository
- Contact information limited to professional details
- No tracking scripts or analytics (unless explicitly requested)

### Content Security
- Static site generation eliminates server-side vulnerabilities
- HTTPS enforcement through GitHub Pages
- Regular dependency updates for Jekyll and theme