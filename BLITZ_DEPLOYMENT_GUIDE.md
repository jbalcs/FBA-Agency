# 🚀 BLITZ Agency Website - Deployment Guide

This is your step-by-step guide to get your professional BLITZ website live on the internet. **No coding experience needed.**

---

## ✅ What You Have

A complete, professional Astro website with:
- Home page with your value proposition
- About page with your story
- Services page
- Case studies section (ready for Kiaura metrics)
- Contact form
- Your BLITZ branding (logo, fonts, colors)

**Location:** `/Users/justin/Downloads/Amazon Agency/blitz-site/`

---

## 🎯 The Plan (3 simple steps)

1. **Prepare your brand assets** (copy logo, fonts, icons)
2. **Set up GitHub** (free account, upload your code)
3. **Connect to Vercel** (click a button, site goes live)

**Total time:** ~15 minutes

---

## Step 1: Prepare Brand Assets

Your website code is ready, but it needs your actual BLITZ brand assets.

### What to copy:

**Logo:**
- From: `BLITZ/LOGO : Brand Guidelines/Logo Files/Blitz Agency_LOGO A3.png`
- To: `blitz-site/public/blitz-logo.png`
- (Just copy and rename the file)

**Fonts:**
- From: `BLITZ/LOGO : Brand Guidelines/font/`
- Copy these 5 files to: `blitz-site/public/fonts/`
  - `Poppins-Regular.otf`
  - `Poppins-Medium.otf`
  - `Poppins-SemiBold.otf`
  - `Poppins-Bold.otf`
  - `MazzardL-Bold.otf`

**Icons:**
- From: `BLITZ/LOGO : Brand Guidelines/Iconography/`
- Copy these 6 files to: `blitz-site/public/icons/` (rename without the "iconography-" prefix)
  - `iconography-06.png` → `icon-06.png`
  - `iconography-09.png` → `icon-09.png`
  - `iconography-12.png` → `icon-12.png`
  - `iconography-15.png` → `icon-15.png`
  - `iconography-18.png` → `icon-18.png`
  - `iconography-20.png` → `icon-20.png`

✅ **After this step:** Your `blitz-site` folder has all the brand assets embedded.

---

## Step 2: Set Up GitHub (Free)

**Why?** GitHub stores your code. Vercel automatically deploys whenever you make changes.

### 2a. Create a GitHub Account
- Go to https://github.com
- Click "Sign Up"
- Choose a username (e.g., `justin-blitz` or your name)
- Verify your email

### 2b. Create a New Repository
- In GitHub, click the **+** icon (top right) → **New repository**
- **Repository name:** `blitz-agency` (or whatever you like)
- **Description:** "BLITZ Agency website"
- **Private or Public?** → Public (Vercel works better with public repos)
- Click **Create repository**

### 2c. Upload Your Code
You have two options:

**Option A: GitHub Desktop (Easier)**
- Download GitHub Desktop: https://desktop.github.com
- Open it, sign in with your GitHub account
- Click **Add → Clone repository**
- Find your new `blitz-agency` repository and clone it
- Copy all files from `blitz-site/` into the cloned folder
- In GitHub Desktop, click **Publish branch**

**Option B: Command Line (Faster if comfortable)**
```bash
cd /Users/justin/Downloads/Amazon\ Agency/blitz-site
git init
git add .
git commit -m "Initial commit: BLITZ Agency website"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/blitz-agency.git
git push -u origin main
```

✅ **After this step:** Your code is on GitHub.

---

## Step 3: Deploy to Vercel (One Click!)

**Vercel is where your website actually lives on the internet.**

### 3a. Connect Vercel to GitHub
- Go to https://vercel.com
- Click **Sign up**
- Choose **Sign up with GitHub**
- Authorize Vercel to access your GitHub account

### 3b. Deploy Your Project
- After signing in, you'll see: **"Import Project"**
- Click **Import Project**
- Select **"From Git Repository"**
- Find and select your `blitz-agency` repository
- Click **Import**
- Vercel will detect Astro automatically
- Click **Deploy**

**That's it! Your site is live!** ✨

You'll get a URL like: `blitz-agency.vercel.app`

✅ **After this step:** Your website is LIVE on the internet!

---

## 🎁 Bonus: Use Your Own Domain

Want `blitzagency.com` instead of `blitz-agency.vercel.app`?

1. **Register a domain** (GoDaddy, Namecheap, Domain.com, etc.)
   - Cost: ~$10-15/year
2. **In Vercel dashboard:**
   - Click your project
   - Go to **Settings** → **Domains**
   - Add your domain
   - Follow DNS setup instructions (Vercel will show you exactly what to do)

---

## 📝 Making Changes Later

Once everything is deployed:

### To Update Your Website:
1. Edit files in `blitz-site/` on your computer
2. In GitHub Desktop, click **Commit to main**
3. Click **Push origin**
4. Vercel automatically redeploys (takes ~1 minute)
5. Your live site updates!

### To Add Kiaura Case Study:
1. Edit `blitz-site/src/pages/case-studies.astro`
2. Replace the placeholders with real metrics
3. Commit and push to GitHub
4. Site updates automatically

---

## ❓ Common Questions

**Q: Do I need to know how to code?**  
A: No. You just copy/paste files and click buttons.

**Q: Is it free?**  
A: Yes! GitHub and Vercel both have free tiers that are perfect for this site.

**Q: What if I mess something up?**  
A: No worries. GitHub keeps version history. You can revert changes. Vercel deployments are atomic (all-or-nothing).

**Q: How do I update the contact form?**  
A: The form uses Formspree (free). Visit https://formspree.io to set it up and get your form ID. Email me if you need help.

**Q: Can I share the link with clients?**  
A: Yes! Give them `blitz-agency.vercel.app` (or your custom domain). They can see everything—about, services, case studies, contact form.

---

## 🚦 Deployment Checklist

- [ ] Copy logo to `blitz-site/public/blitz-logo.png`
- [ ] Copy fonts to `blitz-site/public/fonts/`
- [ ] Copy icons to `blitz-site/public/icons/`
- [ ] Create GitHub account
- [ ] Create GitHub repository named `blitz-agency`
- [ ] Push code to GitHub
- [ ] Create Vercel account
- [ ] Import GitHub repository to Vercel
- [ ] Click Deploy
- [ ] **Site is LIVE!** 🎉

---

## 📞 Need Help?

If you get stuck at any step:
1. Check the error message (Vercel usually tells you exactly what's wrong)
2. GitHub and Vercel have excellent documentation
3. Reach out—I can help troubleshoot

---

**Ready? Start with Step 1: Prepare Brand Assets**

Once your site is live, you'll have a professional, fast, modern website ready to attract clients. Then we can add Kiaura metrics and refine from there!
