# 🚀 Quick Start Guide for VS Code Users

## Get Your Site Live in 20 Minutes (No Coding Experience Required!)

### Before You Start
- Download and install [VS Code](https://code.visualstudio.com) if you haven't already
- Download and install [Git](https://git-scm.com/downloads) if you haven't already
- Create a free account at [GitHub.com](https://github.com/signup)

---

### Step 1: Open Your Website in VS Code (1 minute)
1. **Unzip** the `aspiregtm-website.zip` file you downloaded
2. **Open VS Code**
3. Click **File** > **Open Folder** (or **Open...** on Mac)
4. Navigate to and select the `aspiregtm-site` folder
5. Click **Select Folder** (or **Open** on Mac)

You should now see all your website files in the left sidebar!

---

### Step 2: Update Contact Form (3 minutes)
1. Go to [formspree.io](https://formspree.io) in your browser
2. Click **Sign Up** and use `jg@jongarside.com`
3. Verify your email
4. Click **+ New Form**
5. Name it "AspireGTM Contact"
6. Copy the form endpoint (looks like: `https://formspree.io/f/abc123xyz`)

**Now back in VS Code:**
7. In the left sidebar, click on `contact.html` to open it
8. Press **Ctrl+F** (Windows) or **Cmd+F** (Mac) to open Find
9. Type `xyzgpqrl` and press Enter
10. You'll see this line highlighted:
    ```html
    <form id="contact-form" action="https://formspree.io/f/xyzgpqrl" method="POST">
    ```
11. Replace `xyzgpqrl` with YOUR form ID from Formspree
12. Press **Ctrl+S** (Windows) or **Cmd+S** (Mac) to save

✅ Your contact form is now connected!

---

### Step 3: Create GitHub Repository (3 minutes)
1. Go to [github.com](https://github.com)
2. Click the **+** icon (top right) > **New repository**
3. Name it: `aspiregtm-website`
4. Keep it **Private** (or Public, your choice)
5. **DO NOT** check "Add a README file"
6. Click **Create repository**
7. **Keep this page open** - you'll need it in the next step

---

### Step 4: Upload to GitHub from VS Code (5 minutes)

**In VS Code:**

1. Open the Terminal:
   - Click **Terminal** in the top menu
   - Click **New Terminal**
   - A terminal window appears at the bottom

2. **Type these commands** (press Enter after each one):

```bash
# Tell Git who you are (replace with your info)
git config --global user.name "Your Name"
git config --global user.email "jg@jongarside.com"

# Initialize Git in this folder
git init

# Add all your files
git add .

# Save your changes
git commit -m "Initial AspireGTM website"
```

3. **Connect to GitHub:**
   - Go back to your GitHub repository page
   - Look for the section that says "…or push an existing repository"
   - Copy the two commands (they look like this):
     ```bash
     git remote add origin https://github.com/YOUR_USERNAME/aspiregtm-website.git
     git push -u origin main
     ```
   - Paste them into the VS Code terminal
   - Press Enter

4. **If asked for credentials:**
   - Enter your GitHub username
   - For password, use a **Personal Access Token** (not your regular password)
   - To create a token: GitHub.com > Settings > Developer settings > Personal access tokens > Tokens (classic) > Generate new token
   - Give it "repo" permissions

✅ Your code is now on GitHub!

---

### Step 5: Deploy to Cloudflare Pages (5 minutes)

**Create Cloudflare Account:**
1. Go to [dash.cloudflare.com](https://dash.cloudflare.com)
2. Click **Sign Up**
3. Use `jg@jongarside.com` and create a password
4. Verify your email

**Deploy Your Site:**
1. In Cloudflare Dashboard, click **Workers & Pages** in the left sidebar
2. Click the **Pages** tab at the top
3. Click **Create application** button
4. Click **Connect to Git**
5. Click **Connect GitHub**
6. When GitHub opens, click **Install & Authorize**
7. Select **Only select repositories**
8. Choose `aspiregtm-website` from the dropdown
9. Click **Install**

**Configure Your Deployment:**
1. You'll see your repository listed - click on it
2. Fill in these settings:
   - **Project name:** `aspiregtm` (lowercase, no spaces)
   - **Production branch:** `main` (it might say `master` - either works)
   - **Framework preset:** Leave as "None"
   - **Build command:** Leave empty
   - **Build output directory:** Type just `/` (a forward slash)
3. Click **Save and Deploy**
4. Wait 1-2 minutes while Cloudflare builds your site
5. You'll see "Success!" and a URL like `aspiregtm.pages.dev`
6. Click **Continue to project**

✅ Your site is now live! (But on a temporary URL - let's add your custom domain next)

---

### Step 6: Add Custom Domain aspiregtm.com (3 minutes)
1. In your Cloudflare Pages project, click **Custom domains**
2. Click **Set up a custom domain**
3. Enter: `aspiregtm.com`
4. Click **Continue**
5. If aspiregtm.com is already in your Cloudflare account:
   - DNS records are auto-configured ✅
   - Wait 1-5 minutes
6. If not in Cloudflare:
   - Add the CNAME record shown to your DNS provider
   - Wait for DNS propagation (5-60 minutes)

### Step 5: Test Everything (2 minutes)
1. Visit `https://aspiregtm.com`
2. Click through all navigation links
3. Test contact form:
   - Fill out form
   - Submit
   - Check jg@jongarside.com for email
4. Test on mobile device
5. Verify logo and favicon display

---

## ✅ Done!

Your site is now live at **https://aspiregtm.com**

---

## 🆘 Troubleshooting

**Site not loading?**
- Clear browser cache (Cmd/Ctrl + Shift + R)
- Wait 5-10 minutes for DNS
- Check Cloudflare deployment status

**Form not working?**
- Verify Formspree form ID is correct
- Check spam folder
- Ensure you confirmed your Formspree account

**Need more help?**
- See **DEPLOYMENT.md** for detailed instructions
- See **README.md** for customization help
- Email: jg@jongarside.com

---

## 📊 What's Next?

### Optional Enhancements
1. **Analytics** - Add Google Analytics or Plausible (see DEPLOYMENT.md)
2. **Email** - Set up contact@aspiregtm.com forwarding (see DEPLOYMENT.md)
3. **SEO** - Submit sitemap to Google Search Console
4. **Content** - Replace "Coming soon" insight placeholders with actual articles

### Updating Content
1. Edit HTML files in your local copy
2. Commit changes: `git commit -am "Updated content"`
3. Push: `git push`
4. Cloudflare auto-deploys in ~30 seconds

---

**That's it! You're live. 🎉**
