# Midnight Bar POS

Open `index.html` in a web browser to start. Nothing needs to be installed.

## Structure
- `index.html` — page layout (HTML only)
- `css/` — styles split by page, loaded in the order listed in `index.html`. The order matters for overrides, so do not swap the files.
- `js/i18n.js` — bilingual system (Lao / English)
- `js/logo.js` — default logo (base64)
- `js/core.js` — helper functions, defaults, permissions, dialog boxes
- `js/auth.js` — login / lock, navigation menu
- `js/menu.js` — prices, menu page, order tickets
- `js/bill.js` — bills, bill splitting, small bills, shift-close summary slip
- `js/payment.js` — payment
- `js/summary.js` — sales totals, shift close
- `js/bottles.js` — bottle deposits
- `js/access.js` — access and permissions page
- `js/settings.js` — back-office settings
- `js/sheets.js` — sends shift-close totals to Google Sheets
- `js/main.js` — main rendering, language switching
- `js/motion.js`, `js/login-ghost.js` — visual effects

All JS files share variables, so they must be loaded in the order given in `index.html`.

## Saved bills (new)
The bar does not have a printer yet, so the system **saves bills on the device** instead of printing them.
- "Saved bills" page in the menu bar: search, filter by day or status, export CSV
- Bills are saved in two ways: pressing "Save bill" on the bill page, and automatically every time a payment is received
- For each bill you can copy it as text (to send to the customer), download it as a file, print it (if a printer is connected), or delete it (owner only)
- Stored in localStorage (`midnight-bar-pos-saved-v1`), up to 600 bills. The oldest bills are removed first.
- If a printer is bought later: Settings › Printer & Receipts › "When closing a bill", change the option to "Print bill"

## Theme: Holst (Sage & Cream), current
`css/theme-holst.css` loads last. Sage green `#4F7568` sits on a cream background (`#F7F0E7` to `#CBBEAD`), text is dark green `#35534A`, cards and panels are white with rounded corners, category tabs are pill-shaped, and headings use Cormorant Garamond. This file changes only colours and rounding. It does not touch the back-office logic.

To change the theme, edit the last line in the `<head>` of `index.html`:
- Sage green theme (current): `<link rel="stylesheet" href="css/theme-holst.css">`
- Gold-brown A2 theme: change it to `css/theme-a2.css` (the file is still included)
- Original theme: delete that line

## Latest updates
- **Lao text**: headings use font weight 500 and line-height 1.5, so stacked Lao vowels and tone marks no longer merge into one block
- **Login page**: two-layer rounded frame, a line and dot under the shop name, staff cards in capsules, and round PIN keys sized for phones
- **Menu page**: the left bar is a white-cream panel with 30px corners. Product cards have 26px corners with green-cream gradient images. The right bill panel has a light green header and a cream bottom.
- **Bills**: plain white with a soft edge shadow and a torn-paper edge at the bottom, like real receipts
- Other pages (bill, payment, saved, summary, bottles, access, settings) use the same code as before, and their structure has not changed

## Colour rule: "cream is background only" (round v3)
- Cream is used only as a background. All status boxes and panels are **white**.
- Cards that are selected (table, product, payment method, staff) are white with a **green border**, not cream
- Toggles, pills, segments and active options are **solid dark green** with white text
- Bills are white with a soft edge shadow
- Check every page with a script that looks for cream boxes. No stray cream boxes should remain.

## Install as a home-screen icon (PWA)
- Related files: `manifest.webmanifest` (name, colour, icon), `sw.js` (caches app files for offline use), `icons/` (icons made from the logo)
- Must be opened over **HTTPS** (or localhost). If the file is opened directly, the system will not install.
- **iPhone / iPad (Safari)**: open the link, tap Share, then "Add to Home Screen"
- **Android (Chrome)**: open the link, tap the ⋮ menu, then "Install app" or "Add to Home screen"
- **Computer (Chrome / Edge)**: click the install icon in the address bar
- After changing the code and uploading it again, bump the version number in `sw.js` (for example `const VERSION = 'mbpos-v2'`) so devices fetch the new files
- Bill and sales data are stored on the device (localStorage). Installing or updating the app does not delete it.
