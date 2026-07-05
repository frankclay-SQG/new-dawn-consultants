# New Dawn Consulting — Site Punchlist

_Last updated: 2026-07-05_

## Before form goes live
- [ ] **HubSpot form wiring** — replace `YOUR_PORTAL_ID` and `YOUR_FORM_GUID` in `index.html` (~line 2010). Until then the form runs in dev mode: visitors see success but no lead is sent.

## Assets
- [ ] **logo.png** — drop into `assets/` (currently hidden via onerror fallback)
- [ ] **og-image.jpg** — referenced in Open Graph meta; social share previews have no image until added

## Pages
- [ ] **/privacy-policy** — footer link currently 404s
- [ ] **/terms** — footer link currently 404s

## Post-launch
- [ ] Point `newdawnconsulting.com` domain at the deployment (canonical + OG URLs already reference it)
- [ ] Test form submission end-to-end once HubSpot IDs are in
