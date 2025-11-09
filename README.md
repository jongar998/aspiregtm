# AspireGTM Website

**Product Marketing as Product**  
Powered by The Clarity Collective

---

## 📁 Project Structure

```
aspiregtm-site/
├── index.html          # Homepage
├── modules.html        # GTM Modules & Systems
├── plays.html          # GTM Plays & Strategies
├── cases.html          # Case Studies
├── insights.html       # Thought Leadership
├── approach.html       # Process & Philosophy
├── about.html          # About AspireGTM
├── contact.html        # Contact Form
├── 404.html            # Error Page
├── robots.txt          # SEO Crawler Instructions
├── sitemap.xml         # SEO Sitemap
├── _redirects          # URL Redirects Config
├── css/
│   └── main.css        # Master Stylesheet
├── js/
│   └── main.js         # Site Interactions
└── images/
    ├── logo.png        # Main Logo
    ├── favicon.ico     # Browser Icon
    └── favicon.png     # PNG Favicon
```

---

## 🎨 Design System

### Brand Colors
- **Primary:** `#0B0D17` (Deep navy/graphite)
- **White:** `#FFFFFF`
- **Slate:** `#F5F6FA` (Light background)
- **Accent:** `#00C2FF` (Electric blue/cyan)
- **Gray:** `#6B7280` (Body text)

### Typography
- **Headings:** Inter (700/800 weight)
- **Body:** IBM Plex Sans (400/500/600 weight)

### Spacing Scale
- XS: 0.5rem
- SM: 1rem
- MD: 1.5rem
- LG: 2rem
- XL: 3rem
- 2XL: 4rem
- 3XL: 6rem

---

## 🚀 Quick Start

### Local Development
```bash
# No build process needed - it's static HTML!
# Just open index.html in a browser, or use a local server:

# Python 3
python3 -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000

# Node.js (if you have http-server installed)
npx http-server

# Visit: http://localhost:8000
```

### Deploy to Cloudflare Pages
See [DEPLOYMENT.md](DEPLOYMENT.md) for full instructions.

Quick version:
1. Push code to GitHub
2. Connect repository to Cloudflare Pages
3. Deploy (no build command needed)
4. Add custom domain: `aspiregtm.com`

---

## 📧 Contact Form Setup

The contact form uses **Formspree**. To activate:

1. Sign up at [formspree.io](https://formspree.io)
2. Create a new form
3. Update `contact.html` line 54 with your form endpoint:
   ```html
   <form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
   ```

**Current placeholder:** `xyzgpqrl` (needs replacement)  
**Sends to:** jg@jongarside.com

---

## 🔧 Customization

### Update Content
Edit HTML files directly. Key sections:

- **Hero text:** Look for `<section class="hero">`
- **Navigation:** Update `<nav class="nav">` in all files
- **Footer:** Edit `<footer class="footer">`

### Change Colors
Edit `css/main.css` in the `:root` section:
```css
:root {
  --color-primary: #0B0D17;
  --color-accent: #00C2FF;
  /* etc */
}
```

### Add New Page
1. Copy an existing HTML file (e.g., `about.html`)
2. Update content
3. Add link to navigation in all pages
4. Update `sitemap.xml`

---

## ✅ Pre-Launch Checklist

- [ ] Update Formspree form ID in `contact.html`
- [ ] Test contact form submissions
- [ ] Verify all links work
- [ ] Check mobile responsive design
- [ ] Test in Chrome, Firefox, Safari, Edge
- [ ] Optimize images if needed
- [ ] Update meta descriptions if needed
- [ ] Set up Google Analytics (optional)
- [ ] Submit sitemap to Google Search Console (optional)

---

## 📊 Performance

Current metrics (target):
- **Load Time:** < 2 seconds
- **Lighthouse Score:** 95+
- **Mobile Friendly:** Yes
- **HTTPS:** Auto-enabled on Cloudflare

### Optimization Tips
- Images are already optimized
- CSS is minimal and concatenated
- No external dependencies except fonts
- Lazy loading not needed (small site)

---

## 🛠️ Tech Stack

- **HTML5** - Semantic markup
- **CSS3** - Custom properties, Grid, Flexbox
- **Vanilla JavaScript** - No frameworks
- **Google Fonts** - Inter & IBM Plex Sans
- **Formspree** - Contact form backend

**No build process required** - it's just HTML, CSS, and JS!

---

## 📱 Browser Support

- Chrome/Edge (last 2 versions)
- Firefox (last 2 versions)
- Safari (last 2 versions)
- iOS Safari (last 2 versions)
- Chrome Mobile (last 2 versions)

---

## 🔒 Security

- HTTPS enforced via Cloudflare
- No sensitive data stored
- Form submissions via secure Formspree endpoint
- No cookies or tracking (unless analytics added)

---

## 📝 License & Usage

This website is for AspireGTM / The Clarity Collective.  
All rights reserved.

---

## 🆘 Need Help?

### Common Issues

**Site not loading?**
- Clear browser cache
- Check DNS propagation (can take 1-48 hours)
- Verify Cloudflare deployment status

**Form not working?**
- Confirm Formspree endpoint is correct
- Check spam folder
- Try different email address

**Mobile layout broken?**
- Clear mobile browser cache
- Test in Chrome DevTools device mode
- Check CSS media queries in `main.css`

### Support
- **Email:** jg@jongarside.com
- **Deployment Guide:** [DEPLOYMENT.md](DEPLOYMENT.md)

---

## 🚀 Deployment Status

- [x] Static HTML site built
- [x] All pages created
- [x] Responsive design implemented
- [x] Contact form integrated
- [x] SEO optimized
- [ ] **Action Required:** Update Formspree form ID
- [ ] **Action Required:** Deploy to Cloudflare Pages
- [ ] **Action Required:** Configure custom domain

---

**Built for AspireGTM**  
*Clarity from complexity. Strategy that ships.*
