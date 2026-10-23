# Security

## Runtime protections

| Feature | Implementation |
|---|---|
| HTTP headers | Helmet (CSP, HSTS, X-Frame-Options, etc.) |
| Rate limiting | 30 requests/minute per IP |
| CORS | Dynamic whitelist built from `*_SERVER_DC_PORT` / `*_SERVER_DC_DNS` and `*_SERVER_K8S_PORT` / `*_SERVER_K8S_DNS` variables (Astrology, Booking, Payment, Frontend services) over HTTP + HTTPS on `localhost`, `192.168.122.10-12` and each service DNS, plus Cloudflare Pages domains (`astrolumina.pages.dev`, `develop.astrolumina.pages.dev`, `astrolumina.com`, `astrolumina.ro`). Override with `CORS_ORIGINS`. |
| Request size | Max 1MB body — `413` when exceeded |
| PII scrubbing | Sentry automatically redacts API keys from error reports |
| Input validation | Zod schemas on all endpoint inputs |
| Environment validation | Zod-validated `env.ts` — the app refuses to start with missing required variables |

Errors include the stack trace only in non-production modes (`development`, `staging`).

## CI security scan

The `security-scan.yml` workflow runs on every push/PR to `main` and weekly (Monday 06:00 UTC), and is **blocking** — every scan enforces its findings:

1. **Static (SAST + SCA)** — Semgrep (`semgrep/semgrep:1.182.0`, ruleset `p/default`, `--error`) sourced; `npm audit --audit-level=moderate` blocks on moderate or worse; Trivy repo scan (`fs` mode: vuln, secret, misconfig) fails on CRITICAL/HIGH. CodeQL itself runs through GitHub's default setup, so the workflow contains no CodeQL init/analyze job.
2. **Docker** — the production image is built locally (no push) and scanned with Trivy (`exit-code: 1` on CRITICAL/HIGH).
3. **Dynamic (DAST)** — the API is booted with dummy (non-secret) env values and scanned with an OWASP ZAP baseline scan; failures block, warnings stay visible in the report.

All SARIF results are uploaded to GitHub code scanning. On private repos without GitHub Advanced Security, SARIF uploads are skipped by GitHub while the scan logs and artifacts still work. To soft-gate a scan temporarily, add `continue-on-error: true` to that single step and document why — never silently lower a threshold.

Unit tests ([Development](Development)) run with the same trigger set so tests gate PRs.
