# Deploying to GitHub Pages

The [live app](https://ferminfm.github.io/ideal-momentum-jet-explorer/) runs
entirely in the browser. [Vite](vite.config.ts) sets the base path to
`/ideal-momentum-jet-explorer/` so that scripts, styles, and other assets load
under the project URL.

## Preview the production build

Use Node.js 24 to match the [Pages workflow](.github/workflows/deploy.yml).
From the repository root, run

```bash
npm ci
npm test
npm run lint
npm run build
npm run preview -- --host 127.0.0.1
```

Open the project path on the local server, usually
<http://127.0.0.1:4173/ideal-momentum-jet-explorer/>. The CSV import guide
links to the [synthetic calibration examples](public/examples/calibration-overlays/)
under the same base path.

## Publishing

In the repository's **Settings → Pages**, select **GitHub Actions** as the
deployment source. The workflow runs on pushes to `main` and can also be
started manually from the Actions tab. It installs locked dependencies, runs
the tests, builds the app, and publishes `dist/` as the Pages artifact.

Vite copies files from `public/` into the build. Include only assets and
datasets that may be redistributed publicly. The generated `dist/` directory
stays out of version control.
