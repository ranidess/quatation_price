# Website Development Quotation Website

A professional, interactive quotation website for your static website development services. This website can be shared as a link and deployed on Netlify.

## 🚀 Quick Deploy to Netlify

### Option 1: Deploy via Netlify Dashboard (Easiest)

1. **Go to [Netlify](https://www.netlify.com)** and sign up/login
2. Click **"Add new site"** → **"Deploy manually"**
3. Drag and drop this entire folder to the deploy area
4. Your site will be live in seconds! 🎉

### Option 2: Deploy via Git (Recommended)

1. **Push to GitHub:**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin [your-github-repo-url]
   git push -u origin main
   ```

2. **Connect to Netlify:**
   - Go to [Netlify](https://www.netlify.com)
   - Click **"Add new site"** → **"Import an existing project"**
   - Connect your GitHub account
   - Select your repository
   - Netlify will auto-detect settings (no build command needed)
   - Click **"Deploy site"**

3. **Your site is live!** Netlify will give you a URL like: `https://your-site-name.netlify.app`

### Option 3: Deploy via Netlify CLI

```bash
# Install Netlify CLI
npm install -g netlify-cli

# Login to Netlify
netlify login

# Deploy
netlify deploy --prod
```

## 📝 Customization Before Deploying

Before deploying, make sure to update these in `index.html`:

1. **Contact Information** (around line 350):
   - Replace `[Your Email]` with your email
   - Replace `[Your Phone]` with your phone number
   - Replace `[Your Website]` with your website URL

2. **Package Prices** (if needed):
   - All prices are in both INR (₹) and USD ($)
   - Adjust prices in the package sections if needed

## 📁 Files Included

- **index.html** - Main quotation website (interactive)
- **netlify.toml** - Netlify configuration file
- **QUOTATION.md** - Markdown version of quotation
- **quotation.html** - Static HTML version
- **PRICING_COMPARISON.md** - Quick comparison table

## ✨ Features

- ✅ Fully responsive design
- ✅ Interactive package selection
- ✅ Modern, professional UI
- ✅ Mobile-friendly
- ✅ Ready for Netlify deployment
- ✅ No build process required

## 🎨 Customization Tips

- **Colors**: Edit the CSS gradient in the `<style>` section (line ~10)
- **Logo**: Add your logo in the header section
- **Domain**: After deployment, you can add a custom domain in Netlify settings

## 📱 Sharing Your Quotation

Once deployed, you'll get a URL like:
- `https://your-site-name.netlify.app`

Share this link with your clients! They can:
- View all packages
- Select a package
- See pricing and features
- Contact you directly

## 🔧 Netlify Settings

The `netlify.toml` file includes:
- Basic redirect rules
- Security headers
- No build command (static site)

## 💡 Tips

1. **Custom Domain**: Add your own domain in Netlify dashboard → Domain settings
2. **Analytics**: Enable Netlify Analytics to see visitor stats
3. **Forms**: Add Netlify Forms if you want a contact form
4. **HTTPS**: Automatically enabled by Netlify (free SSL)

---

**Need Help?** Check out [Netlify Documentation](https://docs.netlify.com/)

---

**Good luck with your deployment!** 🚀
