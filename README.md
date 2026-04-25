# tools.tdiam.me

Redirect rules for [tools.tdiam.me](https://tools.tdiam.me), hosted on [Netlify](https://www.netlify.com/).

## What it does

All traffic to `tools.tdiam.me` is redirected to [lab.tdiam.me](https://lab.tdiam.me) using a 302 (temporary) redirect.

This is handled by the [`_redirects`](./_redirects) file, which Netlify processes automatically on deploy.

## Redirects

| From | To | Status |
|------|----|--------|
| `tools.tdiam.me/*` | `https://lab.tdiam.me/:splat` | 302 |

## Deployment

Push to the `main` branch to trigger an automatic deploy via Netlify.
