# Backups

## SQLite

La base de datos es un único archivo: `cfb.sqlite3` dentro del volumen Docker (`/app/data`).

### Copiar desde Docker

```bash
docker cp cfb-panel:/app/data/cfb.sqlite3 ./backup-$(date +%Y%m%d).sqlite3
```

### Backup automático con cron

```bash
# Cada día a las 3 AM
0 3 * * * docker cp cfb-panel:/app/data/cfb.sqlite3 /backups/cfb-$(date +\%Y\%m\%d).sqlite3
```

### Restaurar

```bash
docker stop cfb-panel
docker cp ./backup.sqlite3 cfb-panel:/app/data/cfb.sqlite3
docker start cfb-panel
```

## MySQL / MariaDB

```bash
# Backup
docker exec cfb-db mysqldump -u cfb -psecret cfb_panel > backup.sql

# Restaurar
docker exec -i cfb-db mysql -u cfb -psecret cfb_panel < backup.sql
```

## PostgreSQL

```bash
# Backup
docker exec cfb-db pg_dump -U cfb cfb_panel > backup.sql

# Restaurar
docker exec -i cfb-db psql -U cfb cfb_panel < backup.sql
```

## ¿Qué se guarda?

- Cuentas de usuario y contraseñas (hash)
- Credenciales de Cloudflare (cifradas con AES-256-GCM)
- Dominios y configuración
- Proveedores de notificaciones
- API Keys
- Historial de bypass y comprobaciones
- Logs y auditoría
- Sesiones activas
