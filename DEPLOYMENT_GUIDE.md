# Hostinger Deployment Guide for Reach Impex Website

## ✅ Pre-Deployment Checklist

Your website is **ready to deploy**! This is a static website with no build process required.

### Files to Upload:
- ✅ 6 HTML pages (index.html, about.html, products.html, global-reach.html, why-reach-impex.html, contact.html)
- ✅ CSS folder with styles.css
- ✅ JavaScript folder with script.js
- ✅ Images folder structure

---

## 📤 Method 1: Upload via Hostinger File Manager (Recommended)

### Step 1: Access Hostinger Panel
1. Go to [hpanel.hostinger.com](https://hpanel.hostinger.com)
2. Log in with your credentials
3. Navigate to **Websites** → Select your domain → **Manage**

### Step 2: Open File Manager
1. Click on **File Manager** in the dashboard
2. Navigate to the `public_html` folder (this is your website's root directory)
3. **Delete** any existing default files (like index.html, default-page.html)

### Step 3: Upload Files
1. Click **Upload** button in File Manager
2. Select and upload these files from your project:
   - `index.html`
   - `about.html`
   - `contact.html`
   - `global-reach.html`
   - `products.html`
   - `why-reach-impex.html`

3. **Upload folders** (create folders first, then upload contents):
   - Create `css` folder → Upload `styles.css` into it
   - Create `js` folder → Upload `script.js` into it
   - Create `images` folder → Upload all image subfolders

### Step 4: Verify Structure
Your `public_html` should look like this:
```
public_html/
├── index.html
├── about.html
├── products.html
├── global-reach.html
├── why-reach-impex.html
├── contact.html
├── css/
│   └── styles.css
├── js/
│   └── script.js
└── images/
    ├── About_Us/
    ├── Contact_Us/
    ├── Global_Reach/
    ├── Home_Bottom/
    ├── Products_Services/
    └── Why_Reach/
```

### Step 5: Test Your Website
1. Visit your domain (e.g., https://reachimpex.co)
2. Test all navigation links
3. Check all pages load correctly
4. Test the contact form
5. Verify mobile responsiveness

---

## 📤 Method 2: Upload via FTP (Alternative)

### Step 1: Get FTP Credentials
1. In Hostinger panel, go to **Files** → **FTP Accounts**
2. Note your FTP credentials:
   - **Host**: Usually `ftp.yourdomain.com`
   - **Username**: Provided by Hostinger
   - **Password**: Your FTP password
   - **Port**: 21

### Step 2: Use FTP Client
1. Download FileZilla (free FTP client) from [filezilla-project.org](https://filezilla-project.org)
2. Install and open FileZilla
3. Connect using your FTP credentials:
   - Host: Your FTP host
   - Username: Your FTP username
   - Password: Your FTP password
   - Port: 21

### Step 3: Upload Files
1. On the **left panel** (Local site): Navigate to your project folder:
   `D:\Backup\Documents\Vijai Balaiah\ReachImpex\reachimpex`
2. On the **right panel** (Remote site): Navigate to `/public_html/`
3. Select all files and folders (except .git, README.md, DEPLOYMENT_GUIDE.md)
4. Right-click and select **Upload**
5. Wait for all files to transfer

---

## 🚀 Post-Deployment Steps

### 1. Clear Browser Cache
- Press `Ctrl + Shift + Delete` to clear cache
- Or use incognito/private browsing mode

### 2. Verify All Pages
Test each page:
- ✅ [Home](https://reachimpex.co/index.html)
- ✅ [About Us](https://reachimpex.co/about.html)
- ✅ [Products & Services](https://reachimpex.co/products.html)
- ✅ [Global Reach](https://reachimpex.co/global-reach.html)
- ✅ [Why Reach Impex](https://reachimpex.co/why-reach-impex.html)
- ✅ [Contact](https://reachimpex.co/contact.html)

### 3. Check Mobile Responsiveness
- Open your website on mobile device
- Or use Chrome DevTools (F12) → Toggle device toolbar

### 4. Test Contact Form
- The contact form currently uses `mailto:` protocol
- For production, consider integrating:
  - **FormSpree**: Free email service for forms
  - **EmailJS**: Free tier available
  - **Hostinger Email**: Set up business email

### 5. Enable HTTPS (SSL Certificate)
1. In Hostinger panel, go to **SSL**
2. Click **Install SSL** (Hostinger provides free SSL)
3. Wait for activation (usually 10-15 minutes)
4. Your site will be accessible via `https://`

### 6. Setup SEO
- In Hostinger panel, verify your domain in Google Search Console
- Submit sitemap (you may want to create one)
- Set up Google Analytics

---

## 📋 Files NOT to Upload

Do NOT upload these files to your web server:
- `.git/` folder (version control)
- `README.md` (documentation)
- `DEPLOYMENT_GUIDE.md` (this file)
- Any `.gitignore` files

---

## 🔧 Troubleshooting

### Issue: Website shows default Hostinger page
**Solution**: Make sure `index.html` is in the root of `public_html` folder

### Issue: CSS/JS not loading
**Solution**: 
1. Check file paths are correct
2. Verify folder structure matches exactly
3. Clear browser cache

### Issue: Images not showing
**Solution**:
1. Upload images to the `images/` folder
2. Verify image file paths in HTML
3. Check image file extensions match (case-sensitive)

### Issue: Contact form not sending emails
**Solution**: 
- Current form uses `mailto:` which may not work on all browsers
- Implement server-side form handling or use FormSpree/EmailJS

---

## 📞 Support

- **Hostinger Support**: Available 24/7 via live chat
- **Email**: reachimpexglobal@gmail.com
- **Phone**: +91 87545 01406

---

## ✨ Next Steps After Deployment

1. ✅ Add company logo image
2. ✅ Add product/service images
3. ✅ Set up business email (e.g., info@reachimpex.co)
4. ✅ Configure contact form backend
5. ✅ Add Google Analytics tracking
6. ✅ Set up sitemap.xml
7. ✅ Add robots.txt
8. ✅ Optimize images for web
9. ✅ Add social media links
10. ✅ Consider adding testimonials

---

**Your website is production-ready! Just upload and go live! 🚀**

© 2026 Reach Impex. All rights reserved.
