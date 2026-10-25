# WebSocket

El panel usa Socket.io para actualizaciones en tiempo real.

## Conexión

El WebSocket requiere una sesión autenticada (cookie `cfb.sid`). Se conecta automáticamente al cargar el panel.

## Eventos del servidor → cliente

| Evento | Datos | Cuándo |
|--------|-------|--------|
| `status` | Objeto completo de estado | Cada vez que cambia el estado del bypass |
| `newLog` | Entrada de log | Cuando se genera un nuevo log |

## Eventos del cliente → servidor

| Evento | Datos | Acción |
|--------|-------|--------|
| `requestStatus` | — | Solicita el estado actual |
| `forceCheck` | — | Fuerza una comprobación inmediata |

## Ejemplo con Socket.io client

```javascript
const socket = io('http://tu-servidor:3001', {
  withCredentials: true
});

socket.on('status', (data) => {
  console.log('Bypass activo:', data.bypassActive);
  console.log('Dominios:', data.domainResults);
});

socket.emit('requestStatus');
```

## Proxy inverso

Si usas nginx o Traefik, asegúrate de soportar WebSocket:

**nginx:**
```nginx
proxy_http_version 1.1;
proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection "upgrade";
```

**Traefik**: soporta WebSocket automáticamente.

**Cloudflare Tunnel**: soporta WebSocket automáticamente.
