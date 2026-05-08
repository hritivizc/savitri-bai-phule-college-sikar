# Savitri Bai Phule Mahila Mahavidyalaya (Sikar) — QR Landing Page

This repository hosts a single-page QR landing website for **Savitri Bai Phule Mahila Mahavidyalaya, Sikar**.

## Live site (GitHub Pages)

- https://hritivizc.github.io/savitri-bai-phule-college-sikar/

## What this page does

- **Step 1:** Collects visitor **Name** + **Phone**.
- **Step 2:** Asks the visitor to:
  - Follow on **Instagram**
  - Review on **Google Maps**
- **Step 3:** Confirms the visitor’s details were saved and shows an **admission offer** plus a **WhatsApp group** join link.

## Data capture (Google Apps Script)

The page sends the submitted name/phone to a Google Apps Script endpoint via a simple image-beacon request:

- Update the endpoint here: `index.html` → `SCRIPT_URL`

## Quick customization

Edit `index.html` to change:

- College name / title text
- Instagram, Google Maps, WhatsApp links
- Offer text and rules
- Colors and styling (CSS is embedded in the same file)

## Local preview

Because this is a static site, you can open it directly or run a local server:

```bash
python3 -m http.server 5173
```

Then open:

- http://localhost:5173/

## Repository contents

- `index.html` — the complete website (HTML + CSS + JS)
