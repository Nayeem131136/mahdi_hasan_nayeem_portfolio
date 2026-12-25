# Md. Mahdi Hasan Nayeem — Portfolio

Live: https://mahdi-hasan-nayeem-portfolio.vercel.app/

A static portfolio (plain HTML, CSS and JavaScript). There is no framework, no npm and no build step.

## Files

| Path | Purpose |
|---|---|
| `index.html` | The whole site (styles and scripts included) |
| `Md_Mahdi_Hasan_Nayeem_CV.pdf` | The CV used by every Download CV / View CV button |
| `images/` | Profile photo and the small nav avatar |
| `favicon.ico`, `apple-touch-icon.png`, `robots.txt`, `sitemap.xml` | Icons and SEO |
| `vercel.json` | Optional security and cache headers |

## Update the CV

Replace `Md_Mahdi_Hasan_Nayeem_CV.pdf` with the new file and keep the same file name. The download buttons and the View CV window both read this one file.

## Add or edit a project

Open `index.html`, find `var BUILT_IN=` and edit the project objects (title, role, description, features, stack, `live` and `code` links). Leave `live` or `code` empty (`""`) if there is no link.

## Deploy on Vercel

Import the repository and choose **Framework Preset: Other**. Leave Build Command and Output Directory empty. Every push to `main` redeploys.
