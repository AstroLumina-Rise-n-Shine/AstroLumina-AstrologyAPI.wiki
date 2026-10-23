# Development

## Prerequisites

- Node.js 24 (the repo pins it in `.nvmrc` and the Dockerfile uses `node:24-alpine`).
- npm (lockfile-driven install).
- An Astrologer RapidAPI key. No production secret belongs in local files: `.env` is gitignored, `.env.example` is the template.

## Setup and commands

```bash
# Install dependencies
npm install

# Start in development mode (hot reload, tsx watch)
npm run dev
```

The server runs at `http://localhost:<PORT>`, where `<PORT>` is `ASTROLOGY_API_SERVER_PORT`.

```bash
# Type checking
npm run typecheck

# Unit tests (node:test via tsx)
npm test

# Production build and run
npm run build
npm start
```

`npm run render-build` performs a clean install (including devDependencies for the TypeScript compilation) and builds — used by the Render option described in [Deployment](Deployment).

## Environment variables

Copy `.env.example` to `.env` and fill in values; the app fails fast at startup when a required variable is missing.

| Variable | Required | Description |
|---|---|---|
| `NODE_ENV` | Yes | `development`, `staging` or `production` |
| `ASTROLOGER_API_KEY` | Yes | RapidAPI key for Astrologer |
| `ASTROLOGER_API_URL` | Yes | Astrologer API base URL |
| `ASTROLOGER_API_HOST` | Yes | RapidAPI host header |
| `ASTROLOGY_API_SERVER_PORT` | Yes | Listen port (local process and inside the container) |
| `ASTROLOGY_API_SERVER_DC_PORT` / `_DC_DNS` | Yes | Public port / DNS in Docker Compose |
| `ASTROLOGY_API_SERVER_K8S_PORT` / `_K8S_DNS` | Yes | Public port / DNS in Kubernetes |
| `BOOKING_API_SERVER_DC_PORT` / `_DC_DNS` / `_K8S_PORT` / `_K8S_DNS` | Yes | Booking service endpoints (for CORS defaults) |
| `PAYMENT_API_SERVER_DC_PORT` / `_DC_DNS` / `_K8S_PORT` / `_K8S_DNS` | Yes | Payment service endpoints (for CORS defaults) |
| `FRONTEND_SERVER_DC_PORT` / `_DC_DNS` / `_K8S_PORT` / `_K8S_DNS` | Yes | Frontend endpoints (for CORS defaults) |
| `ASTROLOGY_API_SENTRY_DSN` | Yes | Sentry DSN for error tracking |
| `CORS_ORIGINS` | No | Comma-separated origins; when omitted the whitelist is built from the `*_SERVER_*` endpoint pairs above plus the Cloudflare Pages domains |

## Translations and tests

- Labels are maintained in `src/translations/en.ts` and `src/translations/ro.ts`; the loader in `src/translations/index.ts` maps each supported language to its label set.
- Tests live in `test/` (`node:test` suites run via tsx): CORS behavior, translations, and shared setup in `test/setup-env.ts`.
