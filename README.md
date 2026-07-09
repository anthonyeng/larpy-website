# Larpy — marketing website

Static marketing site for **Larpy**, a prop app that renders a convincing but entirely
fictional mobile-banking interface for films, theater, LARP, and content creation.

Nothing in Larpy is real money. It does not connect to any real bank, account, or
financial service, and it must never be used to deceive anyone.

## Live URLs

These are the URLs submitted to App Store Connect:

| Purpose | URL |
| --- | --- |
| Marketing URL | https://anthonyeng.github.io/larpy-website/ |
| Privacy Policy URL | https://anthonyeng.github.io/larpy-website/privacy.html |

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

Pushing to `main` triggers `.github/workflows/pages.yml`, which publishes the
repository root to GitHub Pages.
