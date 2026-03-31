# trudenboy.github.io

Personal portfolio website for Mikhail Nevskiy — SRE/DevOps Engineer and System Architect.

**Live URL:** https://trudenboy.github.io/

## 🚀 Quick Start

This is a static HTML site hosted on GitHub Pages. No build process required.

### Local Development

```bash
# Clone the repository
git clone https://github.com/trudenboy/trudenboy.github.io.git
cd trudenboy.github.io

# Open index.html in your browser
open index.html

# Or use a local server
python -m http.server 8000
# Visit http://localhost:8000
```

## 📁 Structure

```
trudenboy.github.io/
├── index.html          # Main portfolio page
├── README.md           # This file
└── .github/
    └── workflows/
        └── pages.yml   # GitHub Pages deployment
```

## 🛠️ Deployment

The site is automatically deployed to GitHub Pages when you push to the `main` branch.

### Manual Setup (if needed)

1. Go to **Settings** → **Pages** in your GitHub repository
2. Under **Source**, select:
   - **Deploy from a branch**
   - Branch: `main` / `/ (root)`
3. Click **Save**

Your site will be live at `https://trudenboy.github.io/` within a few minutes.

## 🎨 Customization

### Update Personal Info

Edit `index.html` to modify:
- **Hero section**: Name, title, bio, social links
- **About section**: Professional details
- **Projects section**: Add/remove project cards
- **Skills section**: Update skills grid

### Add New Project

Copy an existing project card and update:

```html
<div class="project-card">
    <div class="project-header">
        <a href="YOUR_GITHUB_URL" class="project-name" target="_blank" rel="noopener">
            Project Name
        </a>
        <div class="project-stats">
            <span>⭐ XX</span>
            <span>🍴 X</span>
        </div>
    </div>
    <p class="project-description">
        Project description here...
    </p>
    <div class="project-tags">
        <span class="tag python">Python</span>
        <span class="tag">Tag2</span>
    </div>
</div>
```

### Color Scheme

Modify CSS variables in `<style>` section:

```css
:root {
    --bg-primary: #0d1117;      /* Main background */
    --bg-secondary: #161b22;    /* Secondary background */
    --bg-card: #21262d;         /* Card background */
    --text-primary: #f0f6fc;    /* Primary text */
    --text-secondary: #8b949e;  /* Secondary text */
    --accent: #58a6ff;          /* Accent color */
    --border: #30363d;          /* Border color */
}
```

## 📱 Features

- ✅ Responsive design (mobile, tablet, desktop)
- ✅ Dark theme (GitHub-inspired)
- ✅ Smooth scroll navigation
- ✅ Hover animations on cards
- ✅ SEO meta tags
- ✅ No external dependencies
- ✅ Fast loading (< 100KB)

## 🔗 Social Links

- **GitHub:** https://github.com/trudenboy
- **LinkedIn:** https://linkedin.com/in/mikhail-nevskiy-b37a2035
- **PyPI:** https://pypi.org/user/trudenboy/

## 📄 License

MIT License — feel free to use this template for your own portfolio.
