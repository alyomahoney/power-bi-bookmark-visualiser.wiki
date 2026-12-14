# Deployment, Security and Privacy

## Hosting

Static hosting on Vercel: https://power-bi-bookmark-visualiser.vercel.app

- The Vercel project's **Root Directory is `app`**. `vercel.json` must stay in `app/`: when it sat at the repo root it was ignored, and refreshing `/audit` returned 404.
- `vercel.json` rewrites all paths to `index.html` and sets the CSP header.
- **Pushing to `main` deploys to production** automatically. Vercel reports the result as a status check on the commit.
- Deployment settings (environment variables, domains) live in the Vercel dashboard, not in the repo. Ask the owner for access.
- There is no CI pipeline; nothing runs tests before a deploy unless Vercel is configured to.

### Public URL

The Open Graph tags in `index.html`, `public/sitemap.xml` and `public/robots.txt` all use `https://power-bi-bookmark-visualiser.vercel.app`. They previously pointed at `pbibookmark.app`, which did not resolve. If a custom domain is registered later, update those three files.

## Content Security Policy

```
default-src 'self'; script-src 'self' 'unsafe-inline' https://plausible.io; worker-src 'self';
connect-src 'self' https://plausible.io; style-src 'self' 'unsafe-inline'; img-src 'self' data:;
font-src 'self'; base-uri 'self'; frame-ancestors 'none'; object-src 'none'
```

`unsafe-inline` for scripts covers the theme script in `index.html`; hashing that script would allow removing it. The CSP is **not** applied by `npm run dev` or `npm run preview`, so verify CSP-sensitive changes on a deployment.

## Privacy

Report files are read in the browser and never transmitted. The parsed report is kept in `sessionStorage` until the tab closes. It includes bookmark names and captured filter state, which can contain real data values.

## Telemetry

`initTelemetry()` injects Plausible's script only when `VITE_PLAUSIBLE_DOMAIN` is set at build time.

| Event | When | Properties |
|---|---|---|
| page view | automatic | Plausible defaults |
| `file_uploaded` | parse succeeds | none |

Never add report content, names or sizes to an event. If you change what is collected, update the README and `TelemetryDisclosure`.
