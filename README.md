# BLITZ Agency Website

A professional, fast Astro-based website for BLITZ Agency - Amazon FBA Growth Partners.

## 🚀 Quick Start

### Prerequisites
- Node.js 18+
- npm or yarn

### Installation

```bash
npm install
```

### Development Server

```bash
npm run dev
```

The site will be available at `http://localhost:3000`

### Build for Production

```bash
npm run build
npm run preview
```

## 📁 Project Structure

```
blitz-site/
├── src/
│   ├── pages/
│   │   ├── index.astro (Home)
│   │   ├── about.astro
│   │   ├── services.astro
│   │   ├── case-studies.astro
│   │   └── contact.astro
│   └── layouts/
│       └── Layout.astro (Main layout with nav/footer)
├── public/
│   ├── blitz-logo.png (Main logo)
│   ├── fonts/ (BLITZ brand fonts)
│   │   ├── Poppins-Regular.otf
│   │   ├── Poppins-Medium.otf
│   │   ├── Poppins-SemiBold.otf
│   │   ├── Poppins-Bold.otf
│   │   ├── MazzardL-Bold.otf
│   │   └── ... (other fonts)
│   └── icons/ (Brand iconography)
│       ├── icon-06.png
│       ├── icon-09.png
│       ├── icon-12.png
│       ├── icon-15.png
│       ├── icon-18.png
│       ├── icon-20.png
│       └── ... (other icons)
├── package.json
├── astro.config.mjs
└── README.md
```

## 🎨 Brand Assets

Your BLITZ brand assets need to be copied to the `public/` folder:

### Logos
Copy `Blitz Agency_LOGO A3.png` to `public/blitz-logo.png`

### Fonts
Copy these font files from your brand guidelines to `public/fonts/`:
- Poppins-Regular.otf
- Poppins-Medium.otf
- Poppins-SemiBold.otf
- Poppins-Bold.otf
- MazzardL-Bold.otf

### Icons
Copy these icon files from your brand guidelines to `public/icons/`:
- iconography-06.png → icon-06.png
- iconography-09.png → icon-09.png
- iconography-12.png → icon-12.png
- iconography-15.png → icon-15.png
- iconography-18.png → icon-18.png
- iconography-20.png → icon-20.png

## 🌐 Deploy to Vercel

### Option 1: GitHub + Vercel (Recommended)

1. **Create a GitHub repository** for this project
2. **Push the code** to GitHub
3. **Connect to Vercel**:
   - Go to https://vercel.com
   - Click "New Project"
   - Import your GitHub repository
   - Vercel will auto-detect Astro and deploy
4. **Done!** Your site is live at `yourdomain.vercel.app`

### Option 2: Direct Deploy with Vercel CLI

```bash
npm install -g vercel
vercel
```

Follow the prompts to deploy.

## 📝 Content Updates

### Adding Kiaura Case Study
Edit `src/pages/case-studies.astro` and replace the placeholders with actual metrics:
- ACOS improvement (before/after)
- Revenue impact
- Specific wins
- Timeline

### Updating Contact Form
The contact form uses Formspree for free email handling:
1. Go to https://formspree.io
2. Create a new form
3. Replace `YOUR_FORM_ID` in `src/pages/contact.astro` with your Formspree ID

### Custom Domain
To use your own domain (e.g., blitzagency.com):
1. In Vercel dashboard, go to your project settings
2. Click "Domains"
3. Add your domain and follow DNS setup instructions

## 🛠️ Technology Stack

- **Astro** - Static site generation
- **Poppins & MazzardL** - Custom brand fonts
- **CSS** - Responsive design (no framework needed)
- **Vercel** - Deployment

## 📞 Support

For questions about the site structure or deployment, refer to:
- [Astro Documentation](https://docs.astro.build)
- [Vercel Documentation](https://vercel.com/docs)

---

**Ready to deploy?** Follow the "Deploy to Vercel" section above!
