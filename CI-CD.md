# CI/CD

## GitHub Actions

### Docker Publish

**`.github/workflows/docker-publish.yml`**

Se ejecuta en cada push a `main`. Construye la imagen Docker para `linux/amd64` y `linux/arm64` y la publica en GitHub Container Registry (GHCR).

### Security Scan

**`.github/workflows/security-scan.yml`**

Se ejecuta en:
- Push a `main`
- Pull requests a `main`
- Semanalmente (domingo 2 AM UTC)

Incluye:
- **Trivy**: escaneo de vulnerabilidades de la imagen Docker (SARIF → GitHub Security)
- **npm audit**: auditoría de dependencias Node.js

## Dependabot

**`.github/dependabot.yml`**

Comprueba actualizaciones cada lunes (Europe/Madrid):

| Ecosistema | Qué actualiza |
|------------|---------------|
| npm | Dependencias de Node.js (express, knex, bcrypt, etc.) |
| Docker | Imagen base (node:20-alpine) |
| GitHub Actions | Actions usadas en workflows |

Las PRs se crean automáticamente con labels `dependencies` + el ecosistema.

## Renovate (alternativo)

**`.github/renovate.json`**

Configurado como alternativa a Dependabot con reglas de auto-merge:
- Patches de dependencias npm: auto-merge
- Minor/major: requiere revisión
- GitHub Actions minor/patch: auto-merge
- Docker patches: auto-merge

## Releases

Las releases se crean manualmente en GitHub con:
- Tag de versión semántica (e.g., `v3.0.1`)
- La imagen Docker se tagea automáticamente con el número de versión y `latest`
