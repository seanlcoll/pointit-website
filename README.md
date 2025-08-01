# Point It! - Static Website

This folder contains the static website for Point It! that can be deployed to GitHub Pages.

## Files Structure

```
docs/
├── index.html          # Main landing page
├── privacy.html        # Privacy Policy page
├── terms.html          # Terms of Service page
├── assets/            # Static assets
│   ├── logo.png       # App logo
│   └── (other images) # Screenshots, icons, etc.
└── README.md          # This file
```

## Deployment to GitHub Pages

### Option 1: GitHub Pages Settings (Recommended)

1. Go to your GitHub repository settings
2. Scroll down to "Pages" section
3. Under "Source", select "Deploy from a branch"
4. Choose "main" branch and "/docs" folder
5. Click "Save"
6. Your site will be available at: `https://yourusername.github.io/pointit/`

### Option 2: GitHub Actions (Advanced)

Create `.github/workflows/deploy.yml` in your repository root:

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [ main ]
    paths: [ 'docs/**' ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Deploy to GitHub Pages
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./docs
```

## Adding Assets

To add screenshots, icons, or other assets:

1. Place files in the `docs/assets/` folder
2. Update the HTML files to reference them:
   ```html
   <img src="assets/your-image.png" alt="Description">
   ```

## Customization

### Adding Screenshots

1. Take screenshots of your app
2. Optimize them for web (recommended: PNG format, max width 400px)
3. Save them as:
   - `assets/screenshot-home.png`
   - `assets/screenshot-compass.png`
   - `assets/screenshot-result.png`

### Adding Favicons

1. Generate favicons from your app icon using a tool like [favicon.io](https://favicon.io)
2. Add the files to `assets/` folder:
   - `favicon-16x16.png`
   - `favicon-32x32.png`
   - `apple-touch-icon.png`

### Social Media Images

For better social media sharing, add:
- `assets/og-image.png` (1200x630px for Open Graph)

## SEO Optimization

The website includes:
- ✅ Meta descriptions
- ✅ Open Graph tags for social media
- ✅ Twitter Card tags
- ✅ Structured navigation
- ✅ Mobile-responsive design
- ✅ Fast loading times

## Browser Support

The website supports:
- ✅ Modern browsers (Chrome, Firefox, Safari, Edge)
- ✅ Mobile devices (iOS Safari, Chrome Mobile)
- ✅ Tablets and desktop computers

## Performance

The website is optimized for:
- ✅ Fast loading (minimal dependencies)
- ✅ Mobile-first design
- ✅ Accessibility (ARIA labels, semantic HTML)
- ✅ SEO (proper meta tags, structured content)

## Legal Pages

- **Privacy Policy**: Explains data handling (local-only processing)
- **Terms of Service**: User agreement and app usage terms

Both pages are compliant with:
- ✅ GDPR requirements
- ✅ COPPA (children's privacy)
- ✅ App Store guidelines
- ✅ General legal best practices

## Contact Information

Update the contact emails in the HTML files:
- `support@pointitgame.com` - General support
- `privacy@pointitgame.com` - Privacy inquiries
- `legal@pointitgame.com` - Legal matters

## Analytics (Optional)

To add Google Analytics, insert this code before `</head>` in all HTML files:

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

Replace `GA_MEASUREMENT_ID` with your actual Google Analytics ID.

---

**Ready to deploy!** 🚀

Your Point It! website is ready for GitHub Pages deployment. The site will showcase your app's features, provide legal compliance, and help users discover your geography game.
