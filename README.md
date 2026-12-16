# TZ·UAV — Team Business Card Generator

Standalone single-file tool for generating 90 × 50 mm business cards for the
Tanzanian UAV Technology & Engineering Initiative founding team.

## Features
- Select founder (Ndomele, Salmin, Clarence, Lucia)
- Select event/card role from dropdown (auto-fills member's default role)
- Upload a photo, drag to reposition, zoom 1×–4×, reset, or remove
- Circular photo frame on the Front card (falls back to initials if no photo)
- Contact choice: Team contact or My own contact
- Live Front (English) + Back (Russian + QR) preview
- Print / Save PDF at exact 90 × 50 mm (2 pages: Front + Back)
- Download PNG (Front / Back / Both)
- QR code points to the live site URL
- Separate private/noindex tool (not linked from public website)

## Roles included
- Initiative Coordinator / Координатор инициативы
- Technical & Engineering Lead / Руководитель технического и инженерного направления
- Business Development & Market Research Lead / Руководитель развития бизнеса и исследования рынка
- External Relations & Company Liaison / Руководитель внешних связей и взаимодействия с компаниями
- Events & Company Contact / Мероприятия и контакты с компаниями
- UAV Systems & Technical Research / Исследования БАС и технические исследования
- Training & Capacity Development / Обучение и развитие компетенций
- Technical Support & Maintenance / Техническая поддержка и обслуживание
- Strategic Partnerships & Market Development / Стратегическое партнёрство и развитие рынка
- Founding Team Member / Участник команды-основателя

## Files
- index.html — the whole app (no build step)

## Local use
Double-click index.html in Chrome / Edge / Safari.

## Publish to separate GitHub repo (tz-uav-cards)
1. Create public repo: tz-uav-cards
2. Upload index.html + README.md
3. Settings → Pages → Deploy from a branch → main → / (root) → Save
4. URL: https://<username>.github.io/tz-uav-cards/
Page includes <meta name="robots" content="noindex, nofollow">.

## Print shop settings
- Size: 90 × 50 mm
- Scale: 100% / Actual size
- Margins: None
- Enable Background graphics
- Duplex: Flip on short edge (or give Front/Back PNGs separately)

## Rules
- Keep the disclaimer: "Exploratory initiative · Not an authorized partner"
- Do not add company logos or partner claims
