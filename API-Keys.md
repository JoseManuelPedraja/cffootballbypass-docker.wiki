# API Keys

Las API Keys permiten integrar el panel con herramientas externas sin usar sesiones de navegador.

## Crear una API Key

1. Ve a **Seguridad** → **Claves API** → **Crear clave**
2. Introduce un nombre descriptivo
3. Selecciona los permisos

## Permisos

| Permiso | Acceso |
|---------|--------|
| `read` | `GET /api/status` — estado del bypass |
| `write` | Endpoints de escritura (dominios, settings, etc.) |
| `metrics` | `GET /metrics` — métricas Prometheus |
| `admin` | Acceso completo a toda la API |

## Uso

### Header Authorization (recomendado)

```bash
curl -H "Authorization: Bearer TU_API_KEY" http://tu-servidor:3001/api/status
```

### Query parameter (solo para métricas)

```bash
curl http://tu-servidor:3001/metrics?token=TU_API_KEY
```

## Ejemplo: estado del bypass

```bash
curl -s -H "Authorization: Bearer abc123..." http://tu-servidor:3001/api/status | jq
```

```json
{
  "bypassActive": false,
  "mode": "auto",
  "lastCheck": "2024-10-25T20:30:00.000Z",
  "stats": {
    "blockedIps": 0,
    "blockedIsps": 0,
    "generalBlocked": false,
    "feedStale": false
  },
  "domainResults": [],
  "running": true,
  "hasCfCredentials": true
}
```

## Revocar

En **Seguridad** → junto a la clave → **Revocar**. La clave deja de funcionar inmediatamente.
