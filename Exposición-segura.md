# Exposición segura

El panel escucha en HTTP por defecto. **Nunca lo expongas directamente a Internet sin cifrado.**

## Opciones

| Método | Dificultad | Necesita IP pública | SSL automático |
|--------|:----------:|:-------------------:|:--------------:|
| [[Cloudflare Tunnel integrado]] | Fácil | No | Sí |
| Cloudflare Tunnel (Docker) | Fácil | No | Sí |
| Traefik | Media | Sí | Sí |
| nginx + Let's Encrypt | Media | Sí | Sí |
| Caddy | Fácil | Sí | Sí |

> **Importante**: Con cualquier proxy inverso, establece `CFB_TRUST_PROXY=true`.

## Cloudflare Tunnel (sidecar Docker)

Si prefieres configurar cloudflared como contenedor separado en vez de desde el panel:

```yaml
services:
  cfb-panel:
    image: ghcr.io/josemanuelpedraja/cffootballbypass-docker:latest
    container_name: cfb-panel
    restart: unless-stopped
    volumes:
      - cfb-data:/app/data
    environment:
      - CFB_TRUST_PROXY=true
      - CFB_SESSION_SECRET=cambia-esto-por-algo-seguro

  cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: cfb-tunnel
    restart: unless-stopped
    command: tunnel run
    environment:
      - TUNNEL_TOKEN=tu-token-de-tunnel

volumes:
  cfb-data:
```

> No necesitas exponer el puerto 3001. El tunnel se conecta a Cloudflare de forma saliente.

## Traefik

```yaml
services:
  cfb-panel:
    image: ghcr.io/josemanuelpedraja/cffootballbypass-docker:latest
    container_name: cfb-panel
    restart: unless-stopped
    volumes:
      - cfb-data:/app/data
    environment:
      - CFB_TRUST_PROXY=true
      - CFB_SESSION_SECRET=cambia-esto-por-algo-seguro
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.cfb.rule=Host(`cfb.tudominio.com`)"
      - "traefik.http.routers.cfb.entrypoints=websecure"
      - "traefik.http.routers.cfb.tls.certresolver=letsencrypt"
      - "traefik.http.services.cfb.loadbalancer.server.port=3001"

volumes:
  cfb-data:
```

Asegúrate de que Traefik está en la misma red Docker.

## nginx

```nginx
server {
    listen 443 ssl http2;
    server_name cfb.tudominio.com;

    ssl_certificate     /etc/letsencrypt/live/cfb.tudominio.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/cfb.tudominio.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:3001;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # WebSocket
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

> No olvides la sección de WebSocket — sin ella, el dashboard no se actualiza en tiempo real.

## Caddy

```
cfb.tudominio.com {
    reverse_proxy cfb-panel:3001
}
```

Caddy gestiona SSL automáticamente con Let's Encrypt.
