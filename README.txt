# MySphere Website

A mobile-friendly personal tracker starter website.

## Files
- `index.html` — pages and interface
- `style.css` — responsive styling
- `app.js` — tracker features and browser storage
- `manifest.json`, `icon.svg` — installable PWA metadata

## Publish free with GitHub Pages
1. Create a new public GitHub repository named `mysphere`.
2. Upload all files from this folder to the repository root (not the ZIP itself).
3. Open repository **Settings → Pages**.
4. Under Build and deployment choose **Deploy from a branch**.
5. Select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish and open the URL it provides.

## Important limitations
- GPS requires HTTPS and browser permission.
- Browser-based tracking works while the page is open and may stop when the screen locks or the browser is suspended. It is not a reliable background tracker.
- Friend sharing here is a one-time, voluntary location link. Real-time friend tracking needs a secure backend, accounts, authentication, and explicit consent.
- Nearby search uses OpenStreetMap's public Overpass service. It may be rate-limited and its data can be incomplete.
- This starter includes ad placeholders only. Do not paste random ad code. Add your own AdSense publisher/ad-unit code only after site approval and follow Google's current policies. Do not click your own ads.
- Add a real privacy policy before applying for ads. Explain local storage, location permissions, third-party map tiles/search, cookies and advertising.
- The app does not upload activity logs to a server. Map tiles and nearby searches contact third-party services when those features are used.
