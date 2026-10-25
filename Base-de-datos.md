# Base de datos

## SQLite (por defecto)

No necesita configuración. La base de datos se crea automáticamente en `CFB_DATA_DIR/cfb.sqlite3`.

**Ventajas**: Sin dependencias, perfecto para Raspberry Pi y uso personal.

**Backup**: Copia el archivo `cfb.sqlite3` del volumen Docker. Ver [[Backups]].

## MySQL / MariaDB

```yaml
environment:
  - CFB_DB_TYPE=mysql    # o mariadb
  - CFB_DB_HOST=db
  - CFB_DB_PORT=3306
  - CFB_DB_USER=cfb
  - CFB_DB_PASS=secret
  - CFB_DB_NAME=cfb_panel
```

O con URL de conexión:

```yaml
environment:
  - CFB_DB_URL=mysql://cfb:secret@db:3306/cfb_panel
```

## PostgreSQL

```yaml
environment:
  - CFB_DB_TYPE=postgres
  - CFB_DB_HOST=db
  - CFB_DB_PORT=5432
  - CFB_DB_USER=cfb
  - CFB_DB_PASS=secret
  - CFB_DB_NAME=cfb_panel
```

## Migraciones

Las tablas se crean automáticamente al iniciar el panel. No necesitas ejecutar migraciones manualmente.

El esquema incluye:
- `users` — Cuentas de usuario
- `domains` — Dominios monitorizados
- `cf_credentials` — Credenciales de Cloudflare (cifradas)
- `settings` — Configuración del panel
- `logs` — Logs del sistema
- `audit_log` — Registro de auditoría
- `notifications` — Proveedores de notificaciones
- `api_keys` — Claves API
- `sessions` — Sesiones activas
- `check_history` — Historial de comprobaciones
- `bypass_history` — Historial de activaciones del bypass
