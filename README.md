# Kontrakta Field Ops Website

Marketing site for **Kontrakta Field Ops** — forward-deployed business and systems contracting.

Live at [kontraktagh.com](https://kontraktagh.com).

## Stack

- Single-page static site: `public/index.html`
- Tailwind CSS via CDN
- Google Fonts: Bricolage Grotesque, Google Sans Code, Instrument Serif, Plus Jakarta Sans
- Hosted on Cloudflare Pages

## Local preview

Open `public/index.html` directly in a browser, or serve it locally:

```bash
python3 -m http.server 8788 --directory public
```

Then visit <http://localhost:8788>.

## Deploy

The Cloudflare Pages project `kontrakta-website` is connected to this GitHub repository. Pushing to `main` triggers a production deployment automatically, and other branches/PRs get preview deployments.

Manual deployment from this directory:

```bash
wrangler login
wrangler pages deploy
```

The `wrangler.jsonc` file sets the Pages project name (`kontrakta-website`) and output directory (`./public`).

## Structure

```text
.
├── public/
│   └── index.html      # Complete single-page website
├── wrangler.jsonc      # Cloudflare Pages configuration
├── .gitignore
└── README.md
```
