# Larpy — marketing website

Static marketing site for **Larpy**, a prop app that renders a convincing but entirely
fictional mobile-banking interface for films, theater, LARP, and content creation.

Nothing in Larpy is real money. It does not connect to any real bank, account, or
financial service, and it must never be used to deceive anyone.

## Live URLs

The site is served from Cloudflare Workers at **https://startlarpy.com**, which is
canonical. These are the URLs submitted to App Store Connect:

| Purpose | URL |
| --- | --- |
| Marketing URL | https://startlarpy.com/ |
| Privacy Policy URL | https://startlarpy.com/privacy.html |

The Worker also answers on `larpy-website.etabbak.workers.dev`, and a copy is
published to GitHub Pages. Both are mirrors — every page carries a `canonical`
tag pointing at `startlarpy.com`, so search engines credit the custom domain.

## Contents

| File | Purpose |
| --- | --- |
| `index.html` | Landing page |
| `privacy.html` | Privacy policy |
| `terms.html` | Terms of service |
| `support.html` | Support and FAQ |
| `screenshots/` | Real iPhone 16 Pro captures of the app |

Each page is self-contained — inline CSS and JS, with Google Fonts as the only
external resource. Scroll animations respect `prefers-reduced-motion`, and every
page stays fully readable with JavaScript disabled.

The screenshots are genuine simulator captures, not mockups, sized at roughly 2x
their display width so they stay sharp on high-DPI screens.

## Local preview

```sh
python3 -m http.server 8080
```

Then open http://localhost:8080. Serve over HTTP rather than opening the files
directly — the scroll reveals and the balance count-up don't run from `file://`.

## Deployment

Cloudflare builds from `main` and runs `npx wrangler deploy`, which reads
`wrangler.jsonc` and uploads `public/` as static assets. There is no build step.

The site lives in `public/` rather than the repo root specifically so that
`wrangler` never uploads `.git` to the public edge.

Pushing to `main` also triggers `.github/workflows/pages.yml`, which mirrors
`public/` to GitHub Pages.
