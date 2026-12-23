# Kishore Mummaneni — Interactive 3D Portfolio

A responsive, recruiter-ready personal portfolio featuring interactive **Three.js 3D scenes** (hero core + starfield and contact globe), a **Dark / Light theme toggle**, **3D-tilt project cards** with case-study modals, an **Experience & Education timeline**, and a direct **Resume PDF download**.

## Folder Structure

```text
kishore-portfolio/
├── index.html                           # Complete self-contained 3D portfolio app
├── public/
│   └── Mummaneni_Kishore_Resume.pdf     # Downloadable resume PDF
├── assets/
│   ├── cyberpulse-ai.png                # CyberPulse AI cover illustration
│   ├── ai-browser-agent.png             # AI Browser Agent cover illustration
│   └── college-website.png              # College Website cover illustration
├── vercel.json                          # Vercel static hosting config
└── README.md                            # Setup & deployment guide
```

## Run Locally

Because `index.html` is self-contained (with images already inlined), you don't need `npm install` or a build step:

1. **Quickest way:** Double-click `index.html` to open it in any browser.
2. **With a local server (recommended):**
   ```bash
   npx serve .
   ```
   Then open the URL shown in your terminal.

## Deploy to Vercel (Free & Fastest)

1. Create a new repository on GitHub (e.g., `kishore-portfolio`).
2. Upload all files inside this `kishore-portfolio/` folder to the repository:
   ```bash
   git init
   git add .
   git commit -m "Initial 3D portfolio"
   git branch -M main
   git remote add origin https://github.com/Kishore-07git/kishore-portfolio.git
   git push -u origin main
   ```
3. Go to [vercel.com](https://vercel.com), click **Add New → Project**, select your GitHub repository, and click **Deploy** (no build settings needed).

## Deploy to GitHub Pages

1. Push the folder contents to your GitHub repo.
2. Open **Settings → Pages**.
3. Under **Source**, choose **Deploy from a branch** → select `main` and `/ (root)` → click **Save**.

## Connecting a Live Contact Form (Optional)

The contact form currently validates locally and links to `mailto:kishore.mummaneni25@gmail.com`. To receive form submissions directly in your inbox without a backend, sign up for a free [EmailJS](https://www.emailjs.com/) account (same setup as the reference Three.js repo) and add your `SERVICE_ID`, `TEMPLATE_ID`, and `PUBLIC_KEY` inside the `#contact-form` submit handler in `index.html`.
