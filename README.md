# Software Price Calculator

Single-file PWA for preparing ERP quotes. No build step. Quotes are stored in the browser only.

## Deploy

Every push to `main` is deployed by Cloudflare Workers Builds.

| Setting | Value |
|---|---|
| Worker name | `software-price-calculator` |
| Production branch | `main` |
| Build command | (empty) |
| Deploy command | `npx wrangler deploy` |
| Root directory | `/` |

A new public file must also be added to `.assetsignore`.

## Run locally

```
npx wrangler dev
```
