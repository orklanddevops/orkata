# Orkland Kataloger

Orkland Kataloger is built with [Docusaurus 3](https://docusaurus.io/).

### Installation

```sh
npm ci
```

Use Node.js 22, matching the publishing workflow.

### Local development

```sh
npm start
```

### Build

```sh
npm run build
```

The generated site is written to `build/`.

### Deployment

The `documentation` GitHub Actions workflow checks every pull request and
publishes the site to https://orklanddevops.github.io/orkata/ after a successful
build on every push to `main`, including merged pull requests.

You can also run the workflow manually from the Actions tab, selecting `main`.
Manual runs on other branches only build the site.

In the repository's **Settings > Pages**, the publishing source must be
**GitHub Actions**. Publishing uses the built-in `GITHUB_TOKEN`; no personal
access token or separate deployment branch is needed. Deployments use the
`github-pages` environment, which must allow the `main` branch.

If a build fails, the existing published site stays available. Check the
workflow run in the Actions tab for details.
The Behandlingskatalog application is hosted separately at
https://digikatalogen.orkland.kommune.no/.
