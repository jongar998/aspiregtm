# 🚀 Quick Start Guide (VS Code - Beginner Friendly)

## Get Your Site Live in 15 Minutes

✅ **Form already configured!** Your contact form is ready to go.

---

## Step 1: Open Project in VS Code (1 minute)

1. **Unzip** the `aspiregtm-website.zip` file you downloaded
2. You should see a folder called `aspiregtm-site`
3. **Open VS Code**
4. In VS Code menu: **File** → **Open Folder...**
5. Navigate to and select the `aspiregtm-site` folder
6. Click **Open**
7. You'll see all your website files in the left sidebar (Explorer panel)

💡 **Tip:** If you don't see the Explorer panel, click the file icon at the top of the left sidebar.

---

## Step 2: Install Git (If Needed) (2 minutes)

**Check if you have Git:**
1. In VS Code menu: **Terminal** → **New Terminal**
2. A terminal panel opens at the bottom
3. Type: `git --version` and press Enter
4. If you see a version number (like `git version 2.39.0`) → **Skip to Step 3**
5. If you see an error → [Download Git here](https://git-scm.com/downloads)

After installing Git, close and reopen VS Code.

---

## Step 3: Create GitHub Repository (3 minutes)

**In your web browser:**
1. Go to [github.com](https://github.com) and sign in
2. Click the **+** icon (top right corner) → **New repository**
3. Repository settings:
   - **Name:** `aspiregtm` (or whatever you prefer)
   - **Visibility:** Public (so Cloudflare can access it)
   - **Do NOT check** "Add a README file"
4. Click **Create repository**
5. **Keep this page open** - you'll need it in a moment!

---

## Step 4: Connect Your Project to GitHub (4 minutes)

**Back in VS Code:**

### Initialize Git
In the terminal at the bottom of VS Code, type these commands **one at a time** (press Enter after each):

```bash
git init
```
This starts Git tracking in your project.

```bash
git add .
```
This stages all your files (the dot means "everything").

```bash
git commit -m "Initial AspireGTM website"
```
This saves your files with a message.

```bash
git branch -M main
```
This renames your branch to "main".

### Connect to GitHub
Now go back to your **GitHub page** in your browser. You'll see a section titled "…or push an existing repository from the command line" with commands that look like:

```bash
git remote add origin https://github.com/YOUR_USERNAME/aspiregtm.git
git push -u origin main
```

**Copy the first command** (the one with `git remote add origin`) and:
1. Paste it into your VS Code terminal
2. Press Enter

**Copy the second command** (the one with `git push -u origin main`) and:
1. Paste it into your VS Code terminal
2. Press Enter

### Authentication
If prompted for credentials:
- **Username:** Your GitHub username
- **Password:** You need a Personal Access Token (PAT), not your regular password

**To create a PAT (if needed):**
1. Go to [github.com/settings/tokens](https://github.com/settings/tokens)
2. Click **Generate new token** → **Generate new token (classic)**
3. Name it: "AspireGTM deployment"
4. Check the box for **repo** (full control of private repositories)
5. Click **Generate token** at the bottom
6. **Copy the token** (you won't see it again!)
7. Paste it as your password in VS Code terminal

✅ **Success!** Your code is now on GitHub. Refresh your GitHub repository page to see all your files.

---

## Step 5: Deploy to Cloudflare Pages (5 minutes)

### Connect GitHub to Cloudflare
1. Go to [dash.cloudflare.com](https://dash.cloudflare.com) and sign in
2. In the left sidebar, click **Workers & Pages**
3. Click **Create application**
4. Click **Pages** tab at the top
5. Click **Connect to Git**

### Authorize Cloudflare
6. Click **Connect GitHub**
7. A popup asks for permission → Click **Authorize Cloudflare**
8. Select **Only select repositories**
9. Choose your `aspiregtm` repository from the dropdown
10. Click **Install & Authorize**

### Configure Your Site
11. Back in Cloudflare, select your `aspiregtm` repository
12. Click **Begin setup**
13. Configuration settings:
    - **Project name:** `aspiregtm` (or whatever you like)
    - **Production branch:** `main`
    - **Framework preset:** None
    - **Build command:** Leave blank (empty)
    - **Build output directory:** `/` (just a forward slash)
14. Click **Save and Deploy**

⏳ Wait 1-2 minutes while Cloudflare builds your site. You'll see a progress screen.

✅ **Success!** When it's done, you'll see "Success! Your site is live!"

---

## Step 6: Add Your Custom Domain (3 minutes)

### In Cloudflare Pages
1. You should see your project dashboard now
2. Click the **Custom domains** tab at the top
3. Click **Set up a custom domain**
4. Type: `aspiregtm.com`
5. Click **Continue**

### Configure DNS
If `aspiregtm.com` is already in your Cloudflare account:
- ✅ DNS records will be **automatically configured**
- Click **Activate domain**
- Wait 1-5 minutes for activation

If it's NOT in Cloudflare yet:
1. You'll see DNS instructions
2. Go to wherever your domain is registered (GoDaddy, Namecheap, etc.)
3. Add the CNAME record Cloudflare shows you
4. Wait 5-60 minutes for DNS to propagate

### Add www Subdomain (Optional)
1. Click **Set up a custom domain** again
2. Type: `www.aspiregtm.com`
3. Click **Continue** and **Activate**

---

## Step 7: Test Your Site (2 minutes)

### Visit Your Site
1. Go to `https://aspiregtm.com` in your browser
2. Wait a moment for DNS (may take 1-5 minutes)
3. If you see your site → **Success!** 🎉

### Test the Contact Form
1. Click **Contact** in the navigation
2. Fill out the form
3. Click **Send Message**
4. Check your email at `jg@jongarside.com`
5. You should receive the message!

### Test Everything Else
- ✅ Click through all navigation links
- ✅ Test on your phone
- ✅ Verify the logo appears correctly
- ✅ Check that the favicon shows in your browser tab

---

## 🎉 You're Live!

Your AspireGTM website is now live at **https://aspiregtm.com**

---

## 📝 Making Updates Later

### To Update Content:
1. **Open VS Code** with your aspiregtm-site folder
2. **Edit** any HTML file
3. **Save** the file (Cmd+S or Ctrl+S)
4. **In Terminal** (bottom of VS Code), type these commands:
   ```bash
   git add .
   ```
   ```bash
   git commit -m "Updated content"
   ```
   ```bash
   git push
   ```
5. **Wait 30-60 seconds** → Cloudflare auto-deploys your changes!

---

## 🆘 Troubleshooting

### Site Not Loading?
- **Wait 5-10 minutes** for DNS propagation
- **Clear browser cache:** Press Cmd+Shift+R (Mac) or Ctrl+Shift+R (Windows)
- **Check Cloudflare:** Go to your Pages dashboard, verify deployment succeeded

### Contact Form Not Working?
- Form is already configured with: `https://formspree.io/f/xovyalol`
- **Check spam folder** at jg@jongarside.com
- **Verify Formspree:** Log into formspree.io and check submissions

### Git Commands Not Working in VS Code Terminal?
- **Close and reopen VS Code** after installing Git
- **Check Git is installed:** Type `git --version` in terminal
- **Make sure you're in the right folder:** Terminal should show `aspiregtm-site`

### GitHub Authentication Issues?
- Don't use your regular password - you need a Personal Access Token (PAT)
- [Create a PAT here](https://github.com/settings/tokens)
- Save it somewhere safe (you'll need it every time you push)

### Can't Find Terminal in VS Code?
- **Menu:** Terminal → New Terminal
- **Keyboard:** Ctrl+` (backtick key, top left of keyboard)

---

## 🤔 Need More Help?

- **Detailed deployment guide:** See DEPLOYMENT.md
- **Project overview:** See README.md  
- **What's included:** See DELIVERY-SUMMARY.md
- **Email support:** jg@jongarside.com

---

## 🎓 VS Code Tips for Beginners

### Useful Shortcuts
- **Save file:** Cmd+S (Mac) or Ctrl+S (Windows)
- **Find in file:** Cmd+F (Mac) or Ctrl+F (Windows)
- **Open terminal:** Ctrl+` (backtick)
- **Close terminal:** Click X on terminal panel

### Useful Terminal Commands
- `ls` - List files in current folder (Mac/Linux)
- `dir` - List files in current folder (Windows)
- `pwd` - Show current folder path
- `git status` - Check what's changed in your project

### File Explorer (Left Sidebar)
- **Single click** - Preview file
- **Double click** - Open file for editing
- **Right click** - More options (rename, delete, etc.)

---

**That's it! Your site is live. Great work! 🚀**
