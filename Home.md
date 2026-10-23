# AstroLumina Astrology API Wiki

Production-grade Node.js/TypeScript API wrapping the Astrologer API (RapidAPI) for natal chart calculations, astrological data filtering, and lunar phase information. It is one of the three AstroLumina backends, next to the [Booking API](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-BookingAPI/wiki) and the [Payment API](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-PaymentAPI/wiki), served to the [Frontend](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Frontend/wiki) and deployed as a single container from `ghcr.io/astrolumina-rise-n-shine/astrolumina-astrologyapi`.

## Pages

| Page | Purpose |
|---|---|
| [Architecture](Architecture) | Service role, request flow, structure, endpoints |
| [Development](Development) | Local setup, scripts, environment variables |
| [Security](Security) | Runtime protections and the CI security-scan pipeline |
| [Deployment](Deployment) | Docker, GHCR images, CI/CD release and staging promotion |

## Related repositories

- [AstroLumina-Frontend](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Frontend/wiki) — consumer of the API
- [AstroLumina-BookingAPI](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-BookingAPI/wiki) / [AstroLumina-PaymentAPI](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-PaymentAPI/wiki) — sibling backends
- [AstroLumina-DockerCompose wiki](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-DockerCompose/wiki) — Compose orchestration (Traefik, blue-green)
- [AstroLumina-Kubernetes](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Kubernetes) / [AstroLumina-Helm](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Helm) — cluster manifests consumed by the staging promotion flow
- [AstroLumina-Monitoring](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Monitoring/wiki) — Prometheus ServiceMonitors scraping `GET /metrics`
