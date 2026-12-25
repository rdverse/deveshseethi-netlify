[![Netlify Status](https://api.netlify.com/api/v1/badges/81aaa022-0136-49d4-86ee-fadc125fe830/deploy-status)](https://app.netlify.com/sites/fabulous-cuchufli-d4fe46/deploys)

# Devesh Seethi

Personal portfolio and blog for Devesh Seethi, built with [Eleventy (11ty)](https://www.11ty.dev/). Markdown posts and pages live under `content/`; Nunjucks templates, Tailwind CSS, and a small JavaScript bundle produce the static site.

Live site: <https://deveshseethi.world>

## Local development

```bash
yarn install
yarn dev
```

`yarn dev` watches CSS, JavaScript, and Eleventy, and serves the site locally (default: `http://localhost:8080`).

## Build and lint

```bash
yarn build
yarn lint
```

-   `yarn build` compiles CSS, bundles JavaScript, and generates the static site into `_site/`.
-   `yarn lint` runs markdownlint on `content/**/*.md` and ESLint on JavaScript.

CI also runs `yarn prettier:verify` before linting.

## Deployment

Netlify builds from this repository with `yarn build` and publishes `_site/`, as configured in `netlify.toml`. Pushes to `main` deploy the production site.
