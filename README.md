# Anytime Reset & Resilience Toolkit (Split Version)

This directory contains your original single-file site split into separate assets:
- `index.html` — HTML markup
- `styles.css` — extracted CSS (from your <style> tag)
- `app.js` — extracted JS (from your <script type="module"> block)
- `firebase-config.js` — **fill with your Firebase config** (values are placeholders)
- `netlify.toml` — optional Netlify config

## How to run locally
Just open `index.html` in a modern browser (or serve with a simple static server).
Firebase will only work after you put real values in `firebase-config.js`.

## Deploy on Netlify
1) Zip this folder and drag-drop on https://app.netlify.com/drop
2) Or push to GitHub and connect the repo in Netlify.
3) If you use client-side routing, enable the redirect in `netlify.toml`.

No other code was modified — only moved into separate files.
