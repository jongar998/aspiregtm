# AspireGTM Website - Deployment Guide

## 🚀 Cloudflare Pages Deployment (Recommended)

### Prerequisites
- Cloudflare account (free tier works)
- Domain `aspiregtm.com` registered and managed through any registrar
- Git repository (GitHub, GitLab, or Bitbucket)

### Step 1: Prepare Repository
1. Create a new Git repository (public or private)
2. Upload all files from this directory to the repository root
3. Commit and push to main/master branch

### Step 2: Connect to Cloudflare Pages
1. Log into Cloudflare Dashboard
2. Navigate to **Workers & Pages** > **Pages**
3. Click **Create application** > **Connect to Git**
4. Select your repository
5. Configure build settings:
   ```
   Project name: aspiregtm
   Production branch: main (or master)
   Build command: (leave empty - static HTML site)
   Build output directory: / (root)
   ```
6. Click **Save and Deploy**

### Step 3: Configure Custom Domain
1. In Cloudflare Pages project settings, go to **Custom domains**
2. Click **Set up a custom domain**
3. Enter `aspiregtm.com`
4. Add DNS records:
   - For Cloudflare-managed DNS: Records will be auto-configured
   - For external DNS: Add the CNAME record shown
   ```
   Type: CNAME
   Name: @ (or aspiregtm.com)
   Content: [your-project].pages.dev
   ```
5. Add `www` subdomain (optional):
   ```
   Type: CNAME
   Name: www
   Content: [your-project].pages.dev
   ```

### Step 4: Configure Formspree (Contact Form)
The contact form uses Formspree. To activate:

1. Go to [https://formspree.io](https://formspree.io)
2. Sign up with jg@jongarside.com
3. Create a new form
4. Copy your form endpoint URL
5. Update `contact.html` line 54:
   ```html
   <form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
   ```
   Replace `YOUR_FORM_ID` with your actual Formspree form ID

**Note:** The current form endpoint `xyzgpqrl` is a placeholder. You need to create your own Formspree form.

### Step 5: Verify Deployment
1. Visit `https://aspiregtm.com` (may take 1-5 minutes for DNS propagation)
2. Test all pages:
   - [ ] Home page loads
   - [ ] Navigation works
   - [ ] All internal links work
   - [ ] Contact form submits successfully
   - [ ] Mobile responsive design works
   - [ ] Favicon displays correctly

### SSL/HTTPS
Cloudflare automatically provisions SSL certificates. Your site will be HTTPS by default.

---

## 🔄 Alternative: Netlify Deployment

### Quick Deploy
1. Log into [Netlify](https://netlify.com)
2. Click **Add new site** > **Import an existing project**
3. Connect to your Git repository
4. Configure:
   ```
   Build command: (leave empty)
   Publish directory: /
   ```
5. Click **Deploy site**

### Custom Domain on Netlify
1. Go to **Site settings** > **Domain management**
2. Click **Add custom domain**
3. Enter `aspiregtm.com`
4. Update DNS:
   ```
   Type: A
   Name: @
   Content: 75.2.60.5
   
   Type: CNAME
   Name: www
   Content: [your-site].netlify.app
   ```

### Netlify Forms (Alternative to Formspree)
If you prefer Netlify Forms instead of Formspree:

1. In `contact.html`, update the form tag:
   ```html
   <form name="contact" method="POST" data-netlify="true" netlify-honeypot="bot-field">
     <input type="hidden" name="form-name" value="contact">
     <!-- rest of form -->
   </form>
   ```
2. Redeploy the site
3. Forms will appear in **Site settings** > **Forms**

---

## 📧 Email Setup

### Contact Email: jg@jongarside.com
The contact form sends to this email via Formspree.

### Optional: Custom Email (contact@aspiregtm.com)
If you want to use `contact@aspiregtm.com`:

1. **Using Google Workspace:**
   - Sign up for Google Workspace
   - Verify domain ownership
   - Create `contact@aspiregtm.com` mailbox
   - Update Formspree to forward to this address

2. **Using Cloudflare Email Routing (Free):**
   - Go to Cloudflare Dashboard > Email > Email Routing
   - Click **Get started**
   - Add destination email: `jg@jongarside.com`
   - Create forwarding rule: `contact@aspiregtm.com` → `jg@jongarside.com`
   - Update DNS records as instructed

---

## 🔧 Configuration Files

### _redirects (Optional)
Create `_redirects` file in root for URL redirects:
```
# Redirect www to non-www
https://www.aspiregtm.com/* https://aspiregtm.com/:splat 301!

# Redirect old URLs (add as needed)
/old-page /new-page 301
```

### robots.txt (Included)
Already configured to allow all crawlers.

### sitemap.xml (Optional)
For better SEO, create `sitemap.xml`:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url><loc>https://aspiregtm.com/</loc><priority>1.0</priority></url>
  <url><loc>https://aspiregtm.com/modules.html</loc><priority>0.8</priority></url>
  <url><loc>https://aspiregtm.com/plays.html</loc><priority>0.8</priority></url>
  <url><loc>https://aspiregtm.com/cases.html</loc><priority>0.8</priority></url>
  <url><loc>https://aspiregtm.com/approach.html</loc><priority>0.8</priority></url>
  <url><loc>https://aspiregtm.com/about.html</loc><priority>0.8</priority></url>
  <url><loc>https://aspiregtm.com/insights.html</loc><priority>0.7</priority></url>
  <url><loc>https://aspiregtm.com/contact.html</loc><priority>0.9</priority></url>
</urlset>
```

---

## 📊 Analytics Setup (Optional)

### Google Analytics
Add before closing `</head>` tag in all HTML files:
```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

### Plausible Analytics (Privacy-Friendly Alternative)
```html
<script defer data-domain="aspiregtm.com" src="https://plausible.io/js/script.js"></script>
```

---

## ✅ Pre-Launch Checklist

### Content
- [ ] All placeholder content reviewed and approved
- [ ] Contact email verified (jg@jongarside.com)
- [ ] Logo displays correctly on all pages
- [ ] Favicon appears in browser tabs
- [ ] All navigation links work
- [ ] Footer information accurate

### Technical
- [ ] All pages load without errors
- [ ] Mobile responsive on all devices
- [ ] Contact form submits successfully
- [ ] No broken links (use [Broken Link Checker](https://www.brokenlinkcheck.com))
- [ ] SSL certificate active (HTTPS)
- [ ] Page load speed < 2 seconds ([PageSpeed Insights](https://pagespeed.web.dev))

### SEO
- [ ] Meta descriptions on all pages
- [ ] Open Graph tags for social sharing
- [ ] robots.txt allows crawling
- [ ] sitemap.xml submitted to Google Search Console (optional)
- [ ] Google Analytics installed (optional)

### Testing
- [ ] Test on Chrome, Firefox, Safari, Edge
- [ ] Test on mobile devices (iOS and Android)
- [ ] Test contact form from multiple browsers
- [ ] Verify Formspree email delivery

---

## 🛠️ Maintenance & Updates

### Content Updates
1. Edit HTML files locally
2. Commit changes to Git
3. Push to repository
4. Cloudflare Pages auto-deploys in ~30 seconds

### Adding New Pages
1. Create new HTML file (copy existing template)
2. Add to navigation in all pages
3. Update sitemap.xml
4. Commit and push

### Performance Monitoring
- Monitor via Cloudflare Analytics (free)
- Check Core Web Vitals monthly
- Review form submissions weekly

---

## 📞 Support Resources

### Cloudflare Pages
- Docs: https://developers.cloudflare.com/pages
- Community: https://community.cloudflare.com

### Formspree
- Docs: https://help.formspree.io
- Support: https://formspree.io/contact

### Web Performance
- PageSpeed Insights: https://pagespeed.web.dev
- GTmetrix: https://gtmetrix.com

---

## 🚨 Troubleshooting

### Site not loading after deployment
- Wait 5-10 minutes for DNS propagation
- Clear browser cache (Cmd/Ctrl + Shift + R)
- Check Cloudflare DNS settings

### Contact form not working
- Verify Formspree endpoint is correct
- Check spam folder for confirmation emails
- Test from different email addresses

### Mobile layout issues
- Clear mobile browser cache
- Test in Chrome DevTools mobile view
- Check CSS media queries

### Performance issues
- Optimize images (compress PNGs)
- Enable Cloudflare caching
- Check for render-blocking resources

---

## 📧 Questions?
Contact: jg@jongarside.com
