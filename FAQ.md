# FAQ — Preguntas frecuentes

## General

### ¿Qué hace exactamente CF Football Bypass?

Monitoriza un feed público ([hayahora.futbol](https://hayahora.futbol)) que detecta cuándo los ISPs españoles bloquean rangos de IP de Cloudflare durante retransmisiones de fútbol. Cuando detecta bloqueos, desactiva automáticamente el proxy de Cloudflare en tus dominios para que sigan accesibles directamente por IP.

### ¿Funciona en Raspberry Pi?

Sí. La imagen Docker se publica para `linux/arm64`. Probado en Raspberry Pi 4 y 5.

### ¿Necesito IP pública?

No si usas Cloudflare Tunnel. El tunnel se conecta de forma saliente desde tu servidor. Ver [[Cloudflare Tunnel integrado]].

### ¿Puedo usar varios dominios en distintas cuentas de Cloudflare?

Sí. El panel soporta múltiples credenciales de Cloudflare, cada una con su zona.

## Feed

### ¿Qué pasa si el feed no está disponible?

El panel usa una caché interna. Si el feed no responde, usa la última versión cacheada. Si la caché supera el umbral de antigüedad (6h por defecto), se marca como obsoleta y no se toman decisiones de bypass.

### ¿Puedo usar otro feed?

Sí. En **Dominios** → **Configuración** → **URL del feed**. El feed debe devolver JSON con la estructura de hayahora.futbol.

## Docker

### ¿Se pierden datos al actualizar?

No. Los datos están en el volumen Docker (`cfb-data`). Ver [[Actualización]].

### ¿Puedo usar SQLite en producción?

Sí. Para uso personal o con pocos dominios, SQLite funciona perfectamente. Solo necesitas MySQL/PostgreSQL si quieres alta disponibilidad o múltiples instancias.

### ¿Qué puerto usa?

Por defecto `3001`. Configurable con `CFB_PORT`.

## Seguridad

### ¿Es seguro exponer el panel a Internet?

Sí, **siempre que uses HTTPS** (via cloudflared, Traefik o nginx). El panel incluye Helmet CSP, rate limiting, bcrypt, 2FA y cifrado AES-256-GCM. Ver [[Seguridad]] y [[Exposición segura]].

### ¿Dónde se guardan las credenciales de Cloudflare?

En la base de datos, cifradas con AES-256-GCM. La clave de cifrado se deriva del session secret.

### ¿Puedo acceder a la API sin navegador?

Sí, con API Keys. Ver [[API Keys]].
