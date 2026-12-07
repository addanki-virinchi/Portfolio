# Virinchi Addanki — portfolio

Static site: `index.html`, `style.css` and `assets/`. No build step.

## Moving to a custom domain

1. Buy the domain (for example `virinchiaddanki.com`) at any registrar: Cloudflare, Namecheap or Porkbun.
2. Host the site:
   - **Netlify** (recommended): Add new site → Import from GitHub → pick this repo. `netlify.toml` already tells it to publish the repo root. Then Domain management → Add a domain, and follow the DNS records it shows.
   - **Staying on Render**: Settings → Custom Domains → Add, then add the CNAME record it gives you at the registrar.
3. Replace `https://virinchi-addanki.onrender.com` with the new domain everywhere in `index.html` (canonical, Open Graph and Twitter tags, the JSON-LD block), `robots.txt` and `sitemap.xml`. Then add the new domain as a property in Google Search Console and resubmit `sitemap.xml`.
4. Update the link on LinkedIn, GitHub, Upwork and the resume.
5. Check the link preview: paste the URL into https://www.linkedin.com/post-inspector/ and click Inspect, so LinkedIn refreshes its cache.

## Assets

- `assets/profile.webp`: headshot with the background removed. The site's brand gradient shows behind it. The original is kept as `profile.png`.
- `assets/og-image.jpg`: 1200×630 link-preview card.
- `assets/favicon.svg`, `favicon-32.png`, `apple-touch-icon.png`: browser and home-screen icons.
