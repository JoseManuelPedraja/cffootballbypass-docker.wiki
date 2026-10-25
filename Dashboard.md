# Dashboard

El dashboard muestra el estado del bypass en tiempo real vía WebSocket.

## Estado del bypass

La tarjeta principal muestra:

| Estado | Color | Significado |
|--------|-------|-------------|
| **Funcionando** | 🟢 Verde | Proxy de Cloudflare activo, sin bloqueos detectados |
| **Bypass activo** | 🟠 Ámbar | Bloqueos detectados, proxy desactivado temporalmente |
| **Sin configurar** | ⚪ Gris | No hay credenciales de Cloudflare configuradas |

## Estadísticas

- **IPs bloqueadas**: Cantidad de IPs de Cloudflare bloqueadas según el feed
- **ISPs bloqueando**: Proveedores de Internet que están realizando bloqueos
- **Edad del feed**: Antigüedad de los datos del feed en horas
- **Última comprobación**: Timestamp del último ciclo de verificación

## Modos de operación

| Modo | Comportamiento |
|------|-------------|
| **Automático** | Detecta bloqueos del feed y actúa automáticamente |
| **Forzar OFF** | Proxy siempre desactivado (bypass permanente) |
| **Forzar ON** | Proxy siempre activado (ignora bloqueos) |
| **Pausado** | No realiza comprobaciones |

## Tabla de registros DNS

Muestra cada dominio monitorizado con:

- **Dominio completo** (record.domain)
- **Tipo** (A, AAAA, CNAME)
- **Estado del proxy** (ON/OFF)
- **IPs resueltas** (parcialmente enmascaradas por seguridad)
- **Razón** del estado actual (auto, blocked, cooldown, force)
- **Estado API** (ok o error)

## Forzar comprobación

El botón **"Comprobar ahora"** ejecuta un ciclo de verificación inmediato sin esperar al intervalo configurado.

## Configuración del bypass

| Ajuste | Default | Descripción |
|--------|---------|-------------|
| Intervalo | `300s` | Frecuencia de consulta al feed |
| Mín. ISPs | `2` | ISPs mínimos para activar bypass |
| Cooldown | `60min` | Espera antes de reactivar proxy |
| Feed obsoleto | `6h` | Ignorar datos antiguos |
| Override | Off | Desactivar proxy si hay bloqueo general |

Estos ajustes se configuran en **Dominios** → **Configuración del bypass**.
