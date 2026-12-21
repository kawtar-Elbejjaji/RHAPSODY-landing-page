# Rhapsody website

Static site (HTML, CSS and vanilla JavaScript). No build step.

## Files
- `index.html` Home
- `platform.html` Platform
- `partners.html` Partners
- `cities.html` Cities and institutions
- `assets/` logo, favicon, social share image
- `vercel.json` clean URLs (`/platform`), security headers, asset caching

## Deploy on Vercel
1. Dashboard: Add New > Project > upload this folder (or push it to a Git repo and import it).
   Framework preset: **Other**. Build command: none. Output directory: leave empty (root).
2. Or with the CLI: `npm i -g vercel`, then run `vercel` inside this folder.
3. Add your domain in Project > Settings > Domains.

## Preview locally
Run `npx serve .` (or `python3 -m http.server`) inside this folder and open the address shown.

## Things to update later
- **Contact form:** every page has `var CFG={email:"contact@streetrhapsody.net",endpoint:""};` in its last `<script>`.
  The form opens the visitor's email app. To receive messages directly, create a form service
  (Formspree, Basin, Netlify Forms alternative, etc.) and put its URL in `endpoint`.
- **Social links and WhatsApp:** search for `linkedin.com`, `instagram.com` and `wa.me` and edit them (in the footer and the contact section of each page).
- **App Store / Google Play (Platform page):** the two store bars have `data-store` and `href="#app"`. Put the real links there and replace the placeholder QR codes
  (elements with class `qr`) with real QR images.
- **Social share image and meta tags:** `assets/og.jpg` is used with a relative path. After you have a domain, change the `og:image` content to the full URL, e.g. `https://yourdomain.com/assets/og.jpg`.
- **Legal:** add your privacy notice and any required company details (RC, ICE, registered address) to the footer.
