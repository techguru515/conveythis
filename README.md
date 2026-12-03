# Versalo landing page

Static landing page for **Versalo**, a fictional product that translates Shopify stores into 30 languages in one click.

- `index.html`: the whole page. CSS and JS are inline, with no external requests, so it loads fast on mobile.
- `og-image.png`: 1200×630 Open Graph image.

On a valid signup the page runs `window.dataLayer.push({event: "generate_lead", plan: "starter"})` and shows a success message without reloading.

## Deploy
Any static host works (Netlify, Vercel, GitHub Pages, Cloudflare Pages). Live at https://conveythis.vercel.app/. If the live URL changes from
`https://conveythis.vercel.app/`, change the canonical, `og:url` and `og:image` URLs in `index.html`.
