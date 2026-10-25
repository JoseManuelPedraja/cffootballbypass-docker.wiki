# Cloudflare Tunnel integrado

A partir de v3.0, el panel incluye **cloudflared** integrado, similar a como lo hace [Uptime Kuma](https://github.com/louislam/uptime-kuma). Puedes configurar y gestionar el tunnel directamente desde la interfaz web.

## Requisitos

- Usar la **imagen Docker oficial** (incluye el binario cloudflared para amd64 y arm64)
- Una cuenta de Cloudflare con un dominio añadido

## Crear un tunnel en Cloudflare

1. Ve a [one.dash.cloudflare.com](https://one.dash.cloudflare.com)
2. **Networks** → **Tunnels** → **Create a tunnel**
3. Nombre: por ejemplo `cfb-panel`
4. Selecciona **Cloudflared** como conector
5. **Copia el token** del tunnel (es una cadena larga que empieza con `eyJ...`)

## Configurar el hostname público

En la configuración del tunnel en Cloudflare:

1. Ve a **Public Hostnames** → **Add a public hostname**
2. Configura:
   - **Subdomain**: `cfb` (o lo que quieras)
   - **Domain**: selecciona tu dominio
   - **Service Type**: HTTP
   - **URL**: `localhost:3001`
3. Guarda

## Activar en el panel

1. Ve a **Seguridad** → **Cloudflare Tunnel**
2. Pega el **Tunnel Token**
3. Haz clic en **"Iniciar tunnel"**
4. El estado cambiará a **"Tunnel conectado"**

## Acceder

Una vez conectado, accede al panel desde:

```
https://cfb.tudominio.com
```

## Detener

Haz clic en **"Detener tunnel"** en Seguridad para parar cloudflared.

## Persistencia

Si el tunnel estaba activo, se reinicia automáticamente cuando el panel arranca. El token se almacena cifrado en la base de datos.

## Ventajas sobre el sidecar Docker

| Característica | Integrado | Sidecar Docker |
|---------------|:---------:|:--------------:|
| Configuración desde GUI | ✅ | ❌ |
| Estado visible en el panel | ✅ | ❌ |
| Sin editar docker-compose | ✅ | ❌ |
| Restart automático | ✅ | ✅ |
| Menor consumo de recursos | ✅ | Similar |

## Troubleshooting

- **"cloudflared no está instalado"**: Estás ejecutando fuera de Docker o con una imagen personalizada. Usa la imagen oficial de GHCR.
- **"Too many restarts"**: El token es incorrecto o el tunnel fue eliminado en Cloudflare. Verifica en one.dash.cloudflare.com.
- **Tunnel conectado pero no accesible**: Verifica que el hostname público apunta a `localhost:3001` (no a `cfb-panel:3001` — dentro del mismo contenedor es localhost).
