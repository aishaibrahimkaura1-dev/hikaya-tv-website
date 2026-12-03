# HIKAYA TV — Website files

A responsive static website for Hikaya TV, built with HTML, CSS and vanilla JavaScript. It supports Hausa and English, has story sample dialogs, Islamic learning content, YouTube links, and contact details.

## Preview on Android
1. Download and extract `hikaya-tv-website.zip`.
2. Open the extracted folder and tap `index.html` using Chrome or another browser.
3. Keep `index.html`, `styles.css`, and `script.js` together in the same folder.

## Publish free with Cloudflare Pages (Direct Upload)
1. Create/sign in to a free Cloudflare account: https://dash.cloudflare.com/sign-up
2. Open Workers & Pages: https://dash.cloudflare.com/
3. Choose **Workers & Pages** → **Create application** → **Pages** → **Upload assets** (wording may vary).
4. Give the project a name, e.g. `hikaya-tv`.
5. Upload the extracted website folder contents (the `index.html`, `styles.css`, `script.js`, and `README.md` files; include the `assets` folder if you add assets).
6. Deploy. Cloudflare will provide a `*.pages.dev` public address.

## Important notes
- This is a static front-end website. The contact email link opens the visitor's email app; it does not store submissions on a server.
- The YouTube section links directly to the Hikaya TV Official channel and videos page. Automatically fetching channel uploads requires a YouTube Data API key or a supported feed service; this starter does not claim live automatic syncing.
- The story cards contain sample excerpts, not the full manuscript. Replace or extend them with your approved full story text.
- Images in the hero and film sections are loaded from Unsplash, so those two background images need an internet connection. The design remains usable if they do not load.
- Hausa and English labels can be switched using the EN/HA button in the header.
