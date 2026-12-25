# CLAUDE.md

Cloudflare Worker written in Rust that runs on the `emeditor.com/*` route. All of the code is in `src/lib.rs`.

## Behavior

- `/robots.txt` and `/sitemap_index.xml` are served from `assets/`.
- Other requests to `emeditor.com` get a 302 redirect to the same path and query string on `www.emeditor.com`.
- Anything else is passed through to the origin.

## Commands

- Install dependencies: `bun install`
- Run locally: `bun run wrangler dev`
- Lint: `cargo clippy --all-targets --all-features`

## Deployment

Pushing to `main` deploys the Worker through `.github/workflows/deploy.yml`.
