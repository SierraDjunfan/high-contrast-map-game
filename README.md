# World Map Learner

A no-build static web app for accessible country-location practice. It uses browser speech synthesis, generated audio feedback, and a high-contrast SVG world map.

## Run locally

Open `dist/index.html` through a static web server (for example, `npx serve dist`). All map geometry is bundled with the app, so it works without runtime data requests.

## Deploy

For GitHub Pages, this repository includes a deployment workflow. Push it to a GitHub repository, then open **Settings → Pages** and select **GitHub Actions** as the source. Every push to `main` will publish `dist/`.

For Heroku, use any static-site buildpack and set the published directory to `dist`.
