# TZ·UAV — Team Business Card Generator

Standalone single-file tool for generating 90 × 50 mm business cards for the
Tanzanian UAV Technology & Engineering Initiative founding team.

## Features
- Select founder (Ndomele, Salmin, Clarence, Lucia)
- Upload a photo, drag to reposition, zoom 1×–4×, reset, or remove
- Circular photo frame on the Front card (falls back to initials if no photo)
- Contact choice: Team contact or My own contact
- Live Front (English) + Back (Russian + QR) preview
- Print / Save PDF at exact 90 × 50 mm (2 pages: Front + Back)
- Download PNG (Front / Back / Both) at 1063 × 591 px (~300 DPI)
- QR code points to the live site URL

## Files
- index.html — the whole app (no build step)

## Local use
Double-click index.html in Chrome / Edge / Safari.

## Optional: publish to GitHub Pages
1. Create public repo: tz-uav-cards
2. Upload index.html + README.md
3. Settings → Pages → Deploy from a branch → main → / (root) → Save
4. URL: https://<username>.github.io/tz-uav-cards/
The page has <meta name="robots" content="noindex"> so search engines skip it.

## Print shop settings
- Size: 90 × 50 mm
- Scale: 100% / Actual size
- Margins: None
- Enable Background graphics
- Duplex: Flip on short edge (or give Front/Back PNGs separately)

## Rules
- Keep the disclaimer: "Exploratory initiative · Not an authorized partner"
- Do not add company logos or partner claims
