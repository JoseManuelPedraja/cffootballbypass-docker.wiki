# CF Football Bypass — Wiki

Bienvenido a la documentación de **CF Football Bypass Panel v3.0**.

Panel web para evitar automáticamente los bloqueos por IP de Cloudflare durante las retransmisiones de fútbol en España.

## Índice

### Primeros pasos
- [[Instalación]] — Docker, Docker Compose, sin Docker
- [[Configurar Cloudflare]] — Crear API Token, Zone ID, tipos de autenticación

### Uso del panel
- [[Dashboard]] — Estado del bypass, modos de operación, estadísticas
- [[Dominios]] — Añadir, importar desde Cloudflare, gestionar
- [[Notificaciones]] — Telegram, Discord, Slack, email y más
- [[Seguridad]] — 2FA, contraseñas, API Keys, audit log

### Despliegue en producción
- [[Exposición segura]] — Cloudflare Tunnel, Traefik, nginx
- [[Cloudflare Tunnel integrado]] — Configurar cloudflared desde el panel
- [[Variables de entorno]] — Referencia completa
- [[Base de datos]] — SQLite, MySQL/MariaDB, PostgreSQL

### API y monitorización
- [[API Keys]] — Crear claves, permisos, ejemplos
- [[Métricas Prometheus]] — Endpoint /metrics, Grafana
- [[WebSocket]] — Eventos en tiempo real

### Mantenimiento
- [[Backups]] — Copia de seguridad de la base de datos
- [[Actualización]] — Actualizar la imagen Docker
- [[CI/CD]] — Dependabot, Trivy, npm audit
- [[FAQ]] — Preguntas frecuentes
