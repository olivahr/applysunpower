# Warehouse Hiring — Single Page (ES/EN) — GitHub Pages (/docs)

Single-page website (HTML/CSS/JS) to collect applications for **Warehouse Associate / Warehouse Worker** in **Nashville, TN**.

✅ No frameworks  
✅ No external libraries  
✅ No backend (but supports **auto-submit via external endpoint**)  
✅ Language switch in header (ES/EN)

---

## How applications are sent (MVP)

This page submits the form automatically to an external endpoint (e.g., Formspree / webhook / EmailJS handler).

1) Open `script.js`  
2) Set `APPLICATION_ENDPOINT` to your endpoint URL  
3) (Optional) Set `HOUSING_PAYMENT_URL` for the next step page

If `APPLICATION_ENDPOINT` is empty, the page will show a configuration error on submit.

---

## Folder structure (required for GitHub Pages /docs)

Place these files inside `/docs`:
- `index.html`
- `styles.css`
- `script.js`
