# Christopher Mejo Ph.D. - Personal Website

A professional personal website built with Jekyll and the online-cv theme, hosted on GitHub Pages.

## 🌐 Live Site

Visit the live website at: [https://cmejo.github.io](https://cmejo.github.io)

## 🚀 Features

- **Professional Layout**: Clean, modern design using the online-cv Jekyll theme
- **Responsive Design**: Optimized for desktop, tablet, and mobile devices
- **Easy Content Management**: All content managed through YAML configuration files
- **GitHub Pages Integration**: Automatic deployment on every push to main branch
- **SEO Optimized**: Built-in SEO tags and sitemap generation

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

- Ruby (version 2.7 or higher)
- Bundler gem
- Git

### Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/cmejo/cmejo.github.io.git
   cd cmejo.github.io
   ```

2. Install dependencies:
   ```bash
   bundle install
   ```

3. Build the site:
   ```bash
   bundle exec jekyll build
   ```

4. Serve locally (with live reload):
   ```bash
   bundle exec jekyll serve
   ```

5. Open your browser to `http://localhost:4000`

## ✏️ Content Management

### Updating Personal Information

All personal and professional information is stored in `_data/data.yml`. Key sections include:

- **Sidebar**: Contact information, social links, profile image
- **Career Profile**: Executive summary and key highlights
- **Education**: Academic background and degrees
- **Experiences**: Professional work history
- **Skills**: Technical skills and competencies

### Adding New Content

1. Edit the appropriate section in `_data/data.yml`
2. Commit your changes:
   ```bash
   git add _data/data.yml
   git commit -m "Update professional information"
   git push origin main
   ```
3. GitHub Pages will automatically rebuild and deploy the site

### Updating Resume PDF

1. Replace the file at `assets/files/christopher-mejo-resume.pdf`
2. Commit and push the changes

## 🎨 Theme Customization

The site uses the online-cv theme with the "blue" color scheme. To customize:

1. **Color Scheme**: Change `theme_skin` in `_config.yml`
2. **Styles**: Modify SASS files in `_sass/` directory
3. **Layout**: Edit template files in `_includes/` and `_layouts/`

## 🚀 Deployment

The site is automatically deployed to GitHub Pages when changes are pushed to the main branch. The deployment process:

1. GitHub detects changes to the main branch
2. Jekyll builds the site using the GitHub Pages environment
3. The built site is served at `https://cmejo.github.io`

### Manual Deployment Check

You can verify the build status in the "Actions" tab of the GitHub repository.

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Android Chrome)

## 🔧 Troubleshooting

### Common Issues

1. **Build Failures**: Check the Actions tab for detailed error messages
2. **Missing Images**: Ensure image files are in the correct `assets/images/` directory
3. **YAML Syntax Errors**: Validate YAML syntax in `_data/data.yml`

### Local Development Issues

1. **Bundle Install Errors**: Ensure Ruby and Bundler are properly installed
2. **Port Conflicts**: Use `bundle exec jekyll serve --port 4001` for alternative port
3. **Permission Issues**: Check file permissions for the project directory

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

This is a personal website, but suggestions and improvements are welcome:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## 📞 Contact

- **Email**: work@cmejo.com
- **LinkedIn**: [cmejolinkedin](https://linkedin.com/in/cmejolinkedin)
- **GitHub**: [cmejo](https://github.com/cmejo)
- **Website**: [cmejo.com](https://cmejo.com)

---

Built with ❤️ using Jekyll and GitHub Pages