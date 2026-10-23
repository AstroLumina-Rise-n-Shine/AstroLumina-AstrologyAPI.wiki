# Deployment

## Docker

```bash
# Build and start the service (repo docker-compose.yml, single service)
docker compose up -d
docker compose logs -f astrology-api
docker compose down

# Manual build and run
docker build -t astrolumina-api:latest .
docker run -p <PORT>:<PORT> --env-file .env astrolumina-api:latest
```

The full-stack orchestration (Traefik, blue-green, three environments) lives in the [DockerCompose wiki](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-DockerCompose/wiki).

## Images

Automatically built and pushed to GitHub Container Registry (substituting the semver tag pattern):

```
ghcr.io/astrolumina-rise-n-shine/astrolumina-astrologyapi:latest
ghcr.io/astrolumina-rise-n-shine/astrolumina-astrologyapi:v2.0.0   # future patch tags follow {{version}}
ghcr.io/astrolumina-rise-n-shine/astrolumina-astrologyapi:v2.0    # {{major}}.{{minor}}
ghcr.io/astrolumina-rise-n-shine/astrolumina-astrologyapi:v2      # {{major}}
```

The `docker/deploy` pipeline derives versions from `VERSION.json` — currently `major: 2`, `minor: 0` — so tags are `v2.<minor>.<patch+1>`.

## CI/CD pipeline

Triggered by a **PR merged to `main`** (or a manual `workflow_dispatch`):

1. **Auto-version** — reads `VERSION.json` for major/minor, increments the patch from the latest tag, creates and pushes a git tag. Manual dispatch always forces a new version; docs/infra-only merges (tests, Dockerfile/Compose, `.github/*`, `*.md`) reuse the latest tag and cut no new image.
2. **Docker build** — builds from the new tag and pushes to GHCR.

```mermaid
flowchart LR
    PR["PR merged to main"] --> CD["change detection<br/>(app code only)"]
    CD -->|"code changed"| TAG["git tag v2.0.N<br/>(from VERSION.json)"]
    CD -->|"docs/infra only"| SKIP["reuse latest tag, no image"]
    TAG --> IMG["Build & push image<br/>ghcr.io/...astrolumina-astrologyapi"]
    IMG --> PROMO["Promote Staging workflow<br/>(after build succeeds)"]
    PROMO -->|"staging idle-color bump + live flip"| PRS["PRs to Kubernetes / Helm / DockerCompose repos"]
    PRS -->|"human merges"| APPLY["Apply on the staging host"]
```

The `Promote Staging` workflow runs only after a successful `Build and Deploy` of a real merge into `main`. It resolves the version from the git tag on the merge commit, then opens one PR per orchestration repo (`AstroLumina-Kubernetes`, `AstroLumina-Helm`, `AstroLumina-DockerCompose`) that bumps the **idle color** image and flips the live selector for staging. Merge stays manual: a human merges each promotion PR (see [DockerCompose Blue-Green](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-DockerCompose/wiki/Blue-Green)).

## Render option

```text
Build Command:  npm run render-build
Start Command:  npm start
Node Version:    22.x
```

At runtime, Render sets `NODE_ENV=production` automatically.
