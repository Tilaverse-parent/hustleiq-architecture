<p align="center">
  <img src="logo/logo_primary.png" alt="HustleIQ" width="440">
</p>

# HustleIQ Ultra Architecture
### The $10B Blueprint — Entrepreneurial Intelligence Platform

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/YOUR_USERNAME/hustleiq-architecture)

> A comprehensive, interactive architecture blueprint documenting the technical and business design of HustleIQ — the world's first Entrepreneurial Operating System targeting 1.1 billion gig workers globally.

**Live prototype:** [hustle-iq-prototype.vercel.app](https://hustle-iq-prototype.vercel.app/) — the built HustleIQ Terminal (7 panels) this architecture is specified against.

---

## 📖 What This Is

This repository contains the full architecture documentation for HustleIQ, presented as a responsive, interactive web application. It covers:

- **Business Overview** — market opportunity, thesis, and investment case
- **Market Analysis** — TAM/SAM/SOM breakdown, geographic markets, sizing model
- **Core Modules** — all 6 product modules with specifications
- **The Terminal** — the Bloomberg-style product surface: 7 panels (global hustle indices, venture monitor, HHS, watchlist, live intelligence tape, AI action queue, function launchpad), engine-room specs, and the 14-function command registry
- **System Architecture** — 7-layer production architecture diagram
- **AI Intelligence Stack** — model specifications, pipeline design, performance benchmarks
- **API Design** — full RESTful + WebSocket API specification with 20+ endpoints
- **Revenue Engine** — 6-stream revenue model, pricing tiers, Year 5 projections
- **$10B Moat Strategy** — 7 competitive advantages explained
- **Competitive Analysis** — feature comparison matrix across category competitors
- **Risk Framework** — identified risks with probability assessment and mitigations
- **60-Month Roadmap** — phased execution plan from $0 to $10B
- **Team & Hiring Plan** — founding team profiles and Phase 1–2 hiring blueprint

---

## 🛠 Tech Stack

This is a **zero-dependency static HTML application**. No frameworks, no build tools, no package installation required to run.

| Component | Technology |
|-----------|-----------|
| Frontend  | Vanilla HTML5 + CSS3 + JavaScript (ES6+) |
| Fonts     | Google Fonts (Syne, JetBrains Mono, Instrument Serif) |
| Hosting   | Vercel (static deployment) |
| Build     | None required |

---

## 🚀 Deployment Guide

### Option 1: Deploy to Vercel (Recommended — 3 minutes)

#### Prerequisites
- A [GitHub](https://github.com) account
- A [Vercel](https://vercel.com) account (free tier is sufficient)

#### Step 1: Fork or Clone This Repository

**Option A — Fork on GitHub:**
1. Visit this repository on GitHub
2. Click the **Fork** button in the top right
3. Choose your account/organization

**Option B — Create a new repository from scratch:**
```bash
# Clone this repo locally
git clone https://github.com/YOUR_USERNAME/hustleiq-architecture.git
cd hustleiq-architecture

# Or if starting fresh, initialize a new repo
git init
git add .
git commit -m "feat: initial HustleIQ architecture blueprint"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/hustleiq-architecture.git
git push -u origin main
```

#### Step 2: Deploy to Vercel

**Method A — Vercel Dashboard (No CLI required):**

1. Go to [vercel.com/new](https://vercel.com/new)
2. Click **"Import Git Repository"**
3. Connect your GitHub account if not already connected
4. Select the `hustleiq-architecture` repository
5. On the **Configure Project** screen:
   - **Framework Preset:** Other
   - **Root Directory:** `./` (leave as default)
   - **Build Command:** Leave empty (or type `echo 'static'`)
   - **Output Directory:** `.` (a single dot)
   - **Install Command:** Leave empty
6. Click **"Deploy"**
7. Wait ~30 seconds. Your site is live! 🎉

**Method B — Vercel CLI:**

```bash
# Install Vercel CLI globally
npm install -g vercel

# Navigate to project directory
cd hustleiq-architecture

# Deploy (follow the prompts)
vercel

# For production deployment
vercel --prod
```

When prompted:
- **Set up and deploy?** → `Y`
- **Which scope?** → Select your account
- **Link to existing project?** → `N`
- **Project name:** → `hustleiq-architecture` (or your choice)
- **In which directory is your code?** → `./`
- **Override build settings?** → `N`

#### Step 3: Configure Custom Domain (Optional)

1. In the Vercel dashboard, go to your project
2. Click **Settings** → **Domains**
3. Add your custom domain (e.g., `architecture.hustleiq.com`)
4. Follow the DNS configuration instructions for your registrar
5. Vercel automatically provisions an SSL certificate via Let's Encrypt

---

### Option 2: Deploy to GitHub Pages (Free)

1. Push your code to a GitHub repository
2. Go to **Settings** → **Pages**
3. Under **Source**, select **"Deploy from a branch"**
4. Select `main` branch, `/ (root)` folder
5. Click **Save**
6. Your site will be available at `https://YOUR_USERNAME.github.io/hustleiq-architecture`

---

### Option 3: Run Locally

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/hustleiq-architecture.git
cd hustleiq-architecture

# Option A — Python (no installation required)
python3 -m http.server 3000
# Visit: http://localhost:3000

# Option B — Node.js serve package
npx serve . -p 3000
# Visit: http://localhost:3000

# Option C — VS Code Live Server extension
# Install "Live Server" extension, right-click index.html → "Open with Live Server"
```

---

## 📁 Project Structure

```
hustleiq-architecture/
│
├── index.html          # Main application — complete single-file web app
├── logo/               # Brand assets
│   ├── logo_primary.png      # Original full lockup, dark background (social cards)
│   ├── logo_full.png         # Full lockup, transparent background (site hero)
│   ├── logo_horizontal.png   # Horizontal lockup (monogram + wordmark)
│   ├── logo_icon.png         # Transparent HQ monogram (UI + sidebar)
│   └── favicon.png           # Browser tab / touch icon
├── vercel.json         # Vercel deployment configuration + security headers
├── package.json        # Project metadata + local dev server script
├── .gitignore          # Standard Node/OS ignore patterns
└── README.md           # This file — setup and deployment guide
```

---

## 🔧 Configuration

### vercel.json Explained

```json
{
  "version": 2,
  "buildCommand": null,        // No build step — pure static
  "outputDirectory": ".",      // Serve from root directory
  "routes": [...],             // SPA-style routing (hash-based)
  "headers": [...]             // Security headers on all responses
}
```

The configuration applies the following security headers to all responses:

| Header | Value | Purpose |
|--------|-------|---------|
| `X-Content-Type-Options` | `nosniff` | Prevent MIME-type sniffing |
| `X-Frame-Options` | `DENY` | Prevent clickjacking |
| `X-XSS-Protection` | `1; mode=block` | Browser XSS filter |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | Limit referrer exposure |
| `Content-Security-Policy` | See vercel.json | Restrict resource loading |

---

## 🔄 Updating Content

All content lives in `index.html`. The sections are clearly marked with HTML comments:

```html
<!-- ═══════════════ SECTION NAME ═══════════════ -->
<section class="section" id="section-id">
  ...content...
</section>
```

To update any section:
1. Edit `index.html`
2. Commit and push to GitHub
3. Vercel auto-deploys on every push to `main` — live within ~30 seconds

### Adding a New Section

1. Add a `<section>` block in `index.html` with a unique `id="section-yourname"`
2. Add a nav link in the sidebar:
   ```html
   <a class="nav-link" onclick="showSection('yourname')" data-section="yourname">
     <span class="nav-icon">🔥</span>
     Section Title
   </a>
   ```
3. The JavaScript navigation system handles the rest automatically

---

## 🎨 Design System

The visual system uses CSS custom properties for consistent theming:

```css
:root {
  --bg:       #04060f;   /* Primary background */
  --bg2:      #080d1a;   /* Card background */
  --bg3:      #0c1225;   /* Elevated card background */
  --electric: #00e5ff;   /* Primary accent — cyan */
  --gold:     #f5c842;   /* Secondary accent — gold */
  --coral:    #ff5f57;   /* Danger / highlight */
  --green:    #00e676;   /* Success / positive */
  --purple:   #7c4dff;   /* AI / advanced features */
  --white:    #f0f4ff;   /* Primary text */
  --dim:      #8090b8;   /* Secondary text */
  --muted:    #4a5578;   /* Muted / label text */
}
```

---

## 📊 Sections Reference

| Section ID | Title | Nav Label |
|------------|-------|-----------|
| `overview` | What is HustleIQ | Overview |
| `market` | Market Opportunity | Market Opportunity |
| `product` | Core Modules | Core Modules |
| `terminal` | The Terminal | The Terminal |
| `architecture` | System Architecture | System Architecture |
| `aistack` | AI Intelligence Stack | AI Intelligence Stack |
| `api` | API Design | API Design |
| `revenue` | Revenue Engine | Revenue Engine |
| `moat` | $10B Moat Strategy | $10B Moat Strategy |
| `competition` | Competitive Analysis | Competitive Analysis |
| `risks` | Risk Framework | Risk Framework |
| `roadmap` | 60-Month Roadmap | 60-Month Roadmap |
| `team` | Team & Hiring | Team & Hiring |

Deep-linking works via URL hash: `https://your-site.vercel.app/#architecture`

---

## 📱 Responsive Breakpoints

| Breakpoint | Layout |
|-----------|--------|
| `>1024px` | Full sidebar + content |
| `768–1024px` | Collapsed sidebar + content |
| `<768px` | Mobile: hidden sidebar, hamburger menu |
| `<480px` | Compact mobile layout |

---

## ⚡ Performance

- **No JavaScript frameworks** — zero bundle overhead
- **No CSS frameworks** — pure custom CSS (~600 lines)
- **Fonts loaded from Google CDN** with `preconnect` hints
- **No external dependencies** beyond Google Fonts
- **Estimated Lighthouse scores:**
  - Performance: 95–100
  - Accessibility: 90–95
  - Best Practices: 95–100
  - SEO: 90–95

---

## 🔒 Security

- All requests served over HTTPS (enforced by Vercel)
- Content Security Policy blocks unauthorized resource loading
- No user data collected, no cookies, no tracking
- No server-side code — pure static delivery

---

## 📝 License

This project is **UNLICENSED** — proprietary and confidential. Not for redistribution without written permission from HustleIQ.

---

## 🤝 Contributing

This is a confidential business document. Contact the HustleIQ team for contribution guidelines.

---

## 📞 Contact

- **Website:** [hustleiq.com](https://hustleiq.com)
- **Email:** hello@hustleiq.com

---

*Built with zero dependencies. Deployed in under 3 minutes. Powers a $10B vision.*
