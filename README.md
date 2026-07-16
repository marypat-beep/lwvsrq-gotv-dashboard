# LWVSRQ GOTV Dashboard

Operational dashboard for the **League of Women Voters of Sarasota County** Get Out The Vote campaign — covering the window **May 15 to November 3, 2026**.

## What's in this folder

- **index.html** — The dashboard. Self-contained HTML with all data embedded, Chart.js loaded from CDN. Open directly in any browser to view.
- **README.md** — This file.
- **FOR MARY Pat.md** — Walkthrough of how this dashboard was built, the design choices, and the reasoning. Not for the public site.

## Live countdown

The countdown bar at the top of the dashboard is **live** — it recalculates every time someone opens the page. "Campaign Day X of 173," days to the General Election, days to the Florida Primary, and days to the next Candidate Forum all reflect the visitor's current date.

The campaign window itself is fixed at May 15 – November 3, 2026. Activity data inside the dashboard (events, forums, presentations) is a snapshot from when the file was generated and only updates when a new `index.html` is pushed.

## Deploy to GitHub Pages

1. Sign in at github.com → **+ → New repository**
2. Name it `lwvsrq-gotv-dashboard`, set to **Public** (required for free GitHub Pages), check **"Add a README file"**, click **Create repository**
3. In the new repo: **Add file → Upload files** → drag `index.html` from this folder → commit with message "Initial GOTV dashboard"
4. **Settings → Pages** → Source: **Deploy from a branch** → Branch: **main** → Folder: **/ (root)** → **Save**
5. Wait about 1 minute. The live URL will be `https://marypat-beep.github.io/lwvsrq-gotv-dashboard/`

## Embed in ClubExpress

In ClubExpress admin, add an HTML Widget or Media Widget with:

```html
<iframe src="https://marypat-beep.github.io/lwvsrq-gotv-dashboard/"
        width="100%" height="900"
        frameborder="0"
        style="border: none;"></iframe>
```

Save the page. The dashboard now lives inside ClubExpress.

## Updating the dashboard later

Whenever a new `index.html` is generated (after a fresh data pull):

1. Go to the GitHub repo
2. Click on `index.html`
3. Click the pencil icon (Edit this file)
4. Select all content (`Cmd+A`), delete, paste the new content
5. Scroll down and **Commit changes**

GitHub Pages rebuilds within 1–2 minutes. The ClubExpress iframe will show the new version on next visitor refresh.

Alternative: **Add file → Upload files** and drop a replacement `index.html` over the old one.

## Brand & conventions

- LWV 2024 Brand Standards Refresh (secondary palette): Light Purple `#820263`, Dark Purple `#521c50`, Gold `#eca400`
- Typography: Lato (headlines) + Merriweather (body), loaded from Google Fonts
- **N/R** = Not Reported. Displayed in italic gray. Intentionally distinct from a confirmed zero.
- **VBM Forms Collected** is suppressed everywhere; Florida law no longer permits LWVSRQ to collect Vote by Mail forms. VBM Forms *Provided* is tracked.
- **Pre-campaign baseline** = Jan 1 – May 14, 2026 activity shown for context inside collapsible sections.

## Data source

LWVSRQ GOTV rollup Google Sheet, with cross-references to individual response sheets (Candidate Forums, Rallies, Vote 411, etc.). Test submissions ("Crash Test Dummy", "Peter Pan", "Test Response") are filtered out.

## Browser compatibility

Works in all modern browsers (Chrome, Safari, Firefox, Edge). Requires JavaScript enabled and an internet connection to load Chart.js and Google Fonts from CDN.

---

Generated for the League of Women Voters of Sarasota County, June 2026.
