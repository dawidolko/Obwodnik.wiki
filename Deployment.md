# Deployment

The site runs on GitHub Pages at https://obwodnik.dawidolko.pl/.

[`deploy.yml`](https://github.com/dawidolko/Obwodnik/blob/main/.github/workflows/deploy.yml) runs on every push to `main` that changes more than Markdown or `docs/`, and by hand. It scans for secrets, checks types, style and formatting, runs the unit tests, builds, crawls every link, then drives the bench and checks accessibility in a browser. Only a green run is published.

## Another host

Run `npm ci && npm run build` and serve `dist/` over HTTPS from the root of a domain. No environment variables or secrets are needed. The Content-Security-Policy is a meta tag in the pages, so the host needs no extra headers for it.
