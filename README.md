# CR Krishna Arts

A lightweight, responsive artist landing page built with plain HTML, CSS, and JavaScript. No build tools or paid hosting are required.

## Preview locally

Open `index.html` in a browser, or run a local static server from the repository root:

```sh
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish for free with GitHub Pages

1. In the repository on GitHub, open **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **GitHub Actions**.
3. Push changes to `main`, or run **Deploy static site to GitHub Pages** from the **Actions** tab.

The workflow in `.github/workflows/deploy.yml` publishes the repository as a static site. For this repository, the expected URL is `https://rathishcr89.github.io/crkrishnaarts/`. The first deployment may take a few minutes.

### Troubleshooting: "Get Pages site failed" (404)

The Pages site must be enabled once before the workflow can deploy. Open **Settings → Pages** and select **GitHub Actions** as the source, then re-run the failed workflow from the **Actions** tab. You may need repository admin access to change this setting.

The workflow intentionally does not set `enablement: true` on `actions/configure-pages`: that option requires a separate token with repository administration and Pages permissions, not the default `GITHUB_TOKEN`.

## Personalize the site

- Replace the sample illustrations in `index.html` with the artist's own artwork and update their descriptions.
- Update the artist introduction and add confirmed contact details or social links.
- The **Find us on Google** button currently points to the shared Google listing.
