# trackd.one Analytics — Google Tag Manager template

Custom tag template for [trackd.one](https://trackd.one): privacy-friendly, cookieless web analytics hosted in
the EU (no cookies, no local storage, no fingerprinting; Global Privacy Control and Do Not Track are respected).

| Tag type | Fire on | What it does |
|---|---|---|
| **Load tracking script** | All Pages | Loads `https://trackd.one/t.js` for your Website ID (optional Web Vitals and heatmaps) — page views incl. single-page apps |
| **Send custom event** | your trigger | `trackd.track(name, data)` |
| **Send purchase / revenue** | purchase event | `trackd.revenue(amount, currency, orderId)` |

Event and revenue tags need the tracking script: fire them after the load tag (Tag Sequencing → setup tag).

## Setup

1. Create a website at [trackd.one](https://trackd.one/en/) and copy its **Website ID** (Settings → Install).
2. GTM → **Tags → New** → *trackd.one Analytics* → **Load tracking script**, enter the Website ID, trigger
   **All Pages** → Save → Submit.

Documentation: <https://trackd.one/en/docs/gtm/> · Support: trackdone@mignuti.com · License: Apache-2.0
