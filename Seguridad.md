# Seguridad

## Autenticación

### Contraseña

- Mínimo 8 caracteres
- Almacenada con **bcrypt** (hash + salt)
- Protección contra fuerza bruta: **10 intentos cada 15 minutos**

### 2FA (TOTP)

Autenticación de dos factores compatible con:
- Google Authenticator
- Authy
- Microsoft Authenticator
- Cualquier app TOTP estándar

**Activar**: Seguridad → Autenticación de dos factores → Activar → Escanear QR → Verificar código

**Desactivar**: Seguridad → Desactivar 2FA → Confirmar con contraseña

## Medidas de seguridad incluidas

| Medida | Detalle |
|--------|---------|
| **Helmet** | CSP restrictiva: solo scripts de `self` y cdnjs.cloudflare.com |
| **Rate limiting** | Login: 10/15min, API: 120/min |
| **Sesiones** | httpOnly, sameSite=lax, secure (con proxy), cookie `cfb.sid` |
| **Cifrado** | Credenciales de Cloudflare cifradas con AES-256-GCM |
| **Auditoría** | Todas las acciones con IP y timestamp |
| **Docker** | Ejecuta como usuario `node` (no root), imagen Alpine mínima |
| **CORS** | Desactivado (solo same-origin) |
| **WebSocket** | Requiere sesión autenticada |

## API Keys

Ver [[API Keys]] para detalles sobre la creación y uso de claves API.

## Audit Log

Cada acción queda registrada:
- Login/logout
- Cambios en credenciales de Cloudflare
- Añadir/eliminar dominios
- Cambios de configuración
- Creación/revocación de API keys
- Cambios de modo de bypass
- Comprobaciones manuales

Se accede desde **Seguridad** → **Log de auditoría**.

## Cloudflare Tunnel

Ver [[Cloudflare Tunnel integrado]] para exponer el panel de forma segura.

## Recomendaciones para producción

1. **`CFB_SESSION_SECRET`** — Configúralo; si no, se regenera en cada reinicio
2. **HTTPS** — Usa cloudflared, Traefik o nginx con Let's Encrypt
3. **`CFB_TRUST_PROXY=true`** — Necesario detrás de cualquier proxy inverso
4. **2FA** — Actívalo siempre
5. **No exponer puerto 3001** directamente a Internet
6. **Backups** — Ver [[Backups]]
