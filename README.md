# VIP Server

Deployment bundle for GitHub and Cloudflare Pages.

## Files

- `1master.lua` — served payload. Branding uses `VIP Server`.
- `BRPlayerCharacterBase.lua` — loader pinned to the payload byte length and SHA-256.
- `worker.js` — Cloudflare Worker/Pages advanced-mode handler; accepts the loader's `POST` request and serves the Lua payload at `/`.
- `wrangler.toml` — optional Wrangler project configuration.

## Release metadata

- Payload bytes: `346499`
- SHA-256: `7c1e37be189605303f6ef66fc9530888b350039721d9df64bdfeffd85a0bb561`

Production endpoint:

`https://vip-server-4cr.pages.dev/`

