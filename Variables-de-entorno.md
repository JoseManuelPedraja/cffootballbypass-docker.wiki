# Variables de entorno

## Panel

| Variable | Default | Descripción |
|----------|---------|-------------|
| `CFB_PORT` | `3001` | Puerto HTTP del panel |
| `CFB_HOST` | `0.0.0.0` | Dirección de escucha |
| `CFB_DATA_DIR` | `/app/data` | Directorio de datos persistentes (SQLite, etc.) |
| `CFB_SESSION_SECRET` | Auto-generado | Clave para cifrar sesiones. **Configúralo en producción** — si no, se regenera en cada reinicio y las sesiones se pierden |
| `CFB_TRUST_PROXY` | `false` | `true` si usas proxy inverso (Traefik, nginx, Caddy, cloudflared). Necesario para cookies secure y para que `req.ip` refleje la IP real |
| `NODE_ENV` | `production` | Entorno de Node.js |
| `ADMIN_PASSWORD` | — | Si se establece, crea automáticamente un usuario `admin` con esta contraseña en la primera ejecución |

## Base de datos

| Variable | Default | Descripción |
|----------|---------|-------------|
| `CFB_DB_TYPE` | `sqlite` | Motor: `sqlite`, `mysql`, `mariadb`, `postgres` |
| `CFB_DB_URL` | — | URL de conexión completa (alternativa a las variables individuales). Ej: `mysql://user:pass@host:3306/dbname` |
| `CFB_DB_HOST` | `localhost` | Host de la base de datos |
| `CFB_DB_PORT` | `3306` / `5432` | Puerto (auto-detectado según tipo) |
| `CFB_DB_USER` | `cfb` | Usuario |
| `CFB_DB_PASS` | — | Contraseña |
| `CFB_DB_NAME` | `cfb_panel` | Nombre de la base de datos |

## Ejemplo completo

```yaml
environment:
  - CFB_PORT=3001
  - CFB_SESSION_SECRET=mi-clave-secreta-muy-larga-y-aleatoria
  - CFB_TRUST_PROXY=true
  - CFB_DB_TYPE=mysql
  - CFB_DB_HOST=db
  - CFB_DB_USER=cfb
  - CFB_DB_PASS=password_seguro
  - CFB_DB_NAME=cfb_panel
```
