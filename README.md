# Shellkit

Shellkit is a fast, offline friendly, client side reverse shell and payload reference generator. No server, analytics, telemetry, runtime API calls, or remote assets are used. Its compact interface, local hash state, transforms, and offline single file build make common tasks available without sending configuration to a third party.

Use only on systems you own or have explicit permission to assess. Educational and authorized CTF use only.

Live demo: https://shellkit.pages.dev · Source: https://github.com/eternullsec/shellkit

## Use offline

Download `release/shellkit.html` from a release and open it locally. All code and styles are embedded. The Cloudflare Pages build also caches the app for offline use.

## Develop

Requires Node.js 20+.

```sh
npm install
npm run dev
npm run validate
npm test
npm run build
npm run build:single
```

Cloudflare Pages settings: Build command `npm run build`; output directory `dist`; root `/`. No environment variables required.

Payload entries live in `src/data/payloads.json`; see [CONTRIBUTING.md](CONTRIBUTING.md) for schema and validation.
