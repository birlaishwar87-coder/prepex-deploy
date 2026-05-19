# Prepex Landing Page

Static landing page for [Prepex](https://prepex.io) — the execution layer for JEE aspirants.

## Tech

- Pure HTML + CSS + vanilla JS (single file: `index.html`)
- No build step — deploys to any static host
- Tally form embed for email capture
- WhatsApp community CTA

## Deploy to Vercel

1. Push this folder to a GitHub repo
2. Import the repo on [vercel.com/new](https://vercel.com/new)
3. Framework preset: **Other** (it's static HTML)
4. Click Deploy

The default URL will be `prepex-landing.vercel.app` (or similar). Add a custom domain in Vercel settings if desired.

## TODOs before public launch

- Upload the Prepex explainer video (`Prepex Ad-1.mp4`) to YouTube as Unlisted, then replace `YOUR_VIDEO_ID` in `index.html` with the YouTube video ID
- Optional: swap the founder photo placeholder for a real photo (`.founder-photo` div)
- Update the `100` signup count weekly as the WhatsApp group grows
- When the Founding 100 is full, hide or update the WhatsApp CTAs

## Where emails go

Submissions to the Tally form (`https://tally.so/r/A78bZB`) appear in the Tally dashboard at [tally.so](https://tally.so) under your forms. Export as CSV anytime.
