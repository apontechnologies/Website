# Apon Technologies website

A responsive multi-page static website for GitHub Pages. Built with plain HTML, CSS and JavaScript. No build tools or paid hosting are required.

## Files

- `index.html` — Home
- `about.html` — About
- `services.html` — Services
- `products.html` — Products
- `contact.html` — Contact
- `assets/css/style.css` — Complete design system and responsive styles
- `assets/js/main.js` — Navigation, theme switch, reveal animations, loader and contact form
- `assets/images/favicon.svg` — Site icon
- `robots.txt` and `sitemap.xml` — Search engine basics

## Before publishing

1. Replace `YOUR-USERNAME` in each page's canonical URL, `robots.txt` and `sitemap.xml` with your GitHub username or custom domain.
2. In `assets/js/main.js`, replace `YOUR-EMAIL@example.com` with the official email address that should receive enquiries.
3. Add the confirmed Instagram, Facebook and phone details when available. The current contact page intentionally displays placeholders.
4. Replace the sample product descriptions with confirmed product information before launch.

## Publish with GitHub Pages

1. Create a GitHub repository named `apon-technologies` (or another name you prefer).
2. Upload the contents of this folder to the repository root. `index.html` must be at the root, not inside another nested folder.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. Wait for GitHub Pages to publish. Your URL will normally be `https://YOUR-USERNAME.github.io/apon-technologies/`.

## Contact form note

GitHub Pages serves static files and does not run a server-side form handler. This starter form uses `mailto:` after you add your inbox address. For a form that submits without opening the visitor's email app, connect a form service or your own backend later.
