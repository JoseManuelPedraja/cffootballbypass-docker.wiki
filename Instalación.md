# Instalación

## Docker (recomendado)

```bash
docker run -d \
  --name cfb-panel \
  -p 3001:3001 \
  -v cfb-data:/app/data \
  ghcr.io/josemanuelpedraja/cffootballbypass-docker:latest
```

Accede a `http://tu-servidor:3001`. Al iniciar por primera vez, aparecerá un asistente para crear tu cuenta de administrador.

> La imagen se publica para `linux/amd64` y `linux/arm64` (Raspberry Pi 4/5).

## Docker Compose

```yaml
services:
  cfb-panel:
    image: ghcr.io/josemanuelpedraja/cffootballbypass-docker:latest
    container_name: cfb-panel
    restart: unless-stopped
    ports:
      - "3001:3001"
    volumes:
      - cfb-data:/app/data
    environment:
      - CFB_PORT=3001
      # - CFB_SESSION_SECRET=cambia-esto-en-produccion
      # - CFB_TRUST_PROXY=true

volumes:
  cfb-data:
```

## Con MySQL/MariaDB

```yaml
services:
  cfb-panel:
    image: ghcr.io/josemanuelpedraja/cffootballbypass-docker:latest
    container_name: cfb-panel
    restart: unless-stopped
    ports:
      - "3001:3001"
    volumes:
      - cfb-data:/app/data
    environment:
      - CFB_DB_TYPE=mysql
      - CFB_DB_HOST=db
      - CFB_DB_USER=cfb
      - CFB_DB_PASS=secret
      - CFB_DB_NAME=cfb_panel
    depends_on:
      - db

  db:
    image: mariadb:11
    container_name: cfb-db
    restart: unless-stopped
    environment:
      - MARIADB_ROOT_PASSWORD=root_secret
      - MARIADB_DATABASE=cfb_panel
      - MARIADB_USER=cfb
      - MARIADB_PASSWORD=secret
    volumes:
      - db-data:/var/lib/mysql

volumes:
  cfb-data:
  db-data:
```

## Sin Docker

Necesitas Node.js 20+:

```bash
git clone https://github.com/JoseManuelPedraja/cffootballbypass-docker.git
cd cffootballbypass-docker
npm ci --omit=dev
CFB_DATA_DIR=./data node server/server.js
```

## Siguiente paso

→ [[Configurar Cloudflare]]
