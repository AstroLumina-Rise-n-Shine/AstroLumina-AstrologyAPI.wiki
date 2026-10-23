# Architecture

The AstrologyAPI is a **single-service deployment** acting as a proxy and transformer for the Astrologer RapidAPI: it receives chart requests from the frontend, validates them with Zod, calls Astrologer, then transforms and translates the result (`en`/`ro` labels, filtered subsets) before responding.

## Request flow

```mermaid
flowchart TD
    FE["Frontend (React)"] -->|"POST /api/v2/:lang/*"| API["AstrologyAPI (1 replica)"]
    subgraph APIBOX["AstrologyAPI"]
        MW["Security middleware<br/>(Helmet, CORS, rate limit)"] --> VAL["Routes (Zod validation)"]
        VAL --> OUT["Transform + Translate<br/>(en/ro labels, filter subsets)"]
    end
    VAL -->|"Astrologer API v5"| UP["Astrologer API (RapidAPI)"]
    OUT --> FE
```

- Healthcheck: `GET /health` every 30s.
- Container resources: 0.125–1 CPU, 128M–1G RAM.
- Monitoring: Sentry error tracking + profiling; Prometheus metrics on `GET /metrics` (scraped in-cluster by the ServiceMonitors in the [Monitoring wiki](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Monitoring/wiki), not exposed through Traefik).

## Project structure

```text
src/
├── server.ts            # Express entry point
├── instrument.ts        # Sentry initialization (imported first)
├── constants.ts         # Astrological constants
├── config/env.ts        # Zod-based environment validation
├── middleware/
│   ├── security.ts      # Helmet, CORS, rate limiter
│   └── error-handler.ts # Centralized error handling
├── routes/
│   ├── health.ts        # GET /health
│   └── astrology.ts     # Astrology API routes
├── translations/        # index.ts loader, en.ts, ro.ts
└── types/astrology.ts   # TypeScript interfaces
```

## Endpoints

All astrology endpoints use `POST` with a JSON body and accept a `:lang` parameter (`ro` or `en`). Birth-data fields: `longitude` [-180, 180], `latitude` [-90, 90], `year` [1, 3000], `month` [1, 12], `day` [1, 31], `hour` [0, 23], `minute` [0, 59], `city`, `nation` (ISO 3166-1 alpha-2), `name`; lunar data omits `city`/`nation`/`name`.

| Endpoint | Returns |
|---|---|
| `GET /health` | Status, uptime, memory usage, Node.js version |
| `GET /metrics` | Prometheus exposition (Node.js defaults + `http_requests_total`, `http_request_duration_seconds`) |
| `POST /api/v2/:lang/birth-data` | Complete Astrologer response (data + SVG) |
| `POST /api/v2/:lang/astral-data/:type?` | Filtered data with translated labels; `:type` omitted = all active elements, `natal` = Sun/Moon/Mars/Venus/Mercury, `karmic` = outer planets, nodes, Lilith, houses, Chiron |
| `POST /api/v2/:lang/astral-chart` | Only the SVG chart data |
| `POST /api/v2/:lang/lunar-data` | Phase name, illumination, zodiac signs, major phase |

Error responses: `400` invalid input, `404` route not found, `413` payload > 1 MB, `429` rate limit, `500` internal (upstream API failure). In `development`/`staging` the error body includes the stack trace; see [Security](Security).

## Runtime configuration

`src/config/env.ts` validates all environment variables with Zod and the app refuses to start with missing required variables (see [Development](Development) for the full list). The CORS whitelist is built dynamically from the `*_SERVER_DC_PORT` / `*_SERVER_DC_DNS` and `*_SERVER_K8S_PORT` / `*_SERVER_K8S_DNS` variables of all four services (Astrology, Booking, Payment, Frontend) plus the Cloudflare Pages domains; `CORS_ORIGINS` overrides it (see [Security](Security)).
