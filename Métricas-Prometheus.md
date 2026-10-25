# Métricas Prometheus

El panel expone un endpoint `/metrics` compatible con Prometheus para monitorización con Grafana u otras herramientas.

## Autenticación

El endpoint requiere autenticación:
- **Sesión** del panel (navegador)
- **API Key** con permiso `metrics` o `admin`

```bash
curl -H "Authorization: Bearer TU_API_KEY" http://tu-servidor:3001/metrics
```

O con query param:

```bash
curl http://tu-servidor:3001/metrics?token=TU_API_KEY
```

## Métricas disponibles

| Métrica | Tipo | Descripción |
|---------|------|-------------|
| `cfb_bypass_active` | Gauge | 1 si el bypass está activo, 0 si no |
| `cfb_blocked_ips` | Gauge | IPs bloqueadas en el feed |
| `cfb_blocked_isps` | Gauge | ISPs bloqueando activamente |
| `cfb_feed_stale` | Gauge | 1 si el feed está obsoleto |
| `cfb_feed_age_hours` | Gauge | Antigüedad del feed en horas |
| `cfb_domains_monitored` | Gauge | Dominios monitorizados |
| `cfb_checks_total` | Counter | Comprobaciones realizadas |
| `cfb_bypass_activations_total` | Counter | Activaciones de bypass |
| `cfb_notifications_sent_total` | Counter | Notificaciones enviadas (por tipo) |

## Configurar en Prometheus

```yaml
scrape_configs:
  - job_name: 'cfb-panel'
    scrape_interval: 60s
    bearer_token: 'TU_API_KEY'
    static_configs:
      - targets: ['tu-servidor:3001']
```

## Grafana

1. Añade Prometheus como data source
2. Importa o crea un dashboard con las métricas `cfb_*`
3. Paneles sugeridos:
   - **Gauge**: `cfb_bypass_active` (bypass activo sí/no)
   - **Stat**: `cfb_blocked_ips` (IPs bloqueadas)
   - **Graph**: `cfb_checks_total` (rate de comprobaciones)
   - **Alert**: `cfb_bypass_active == 1` (alerta cuando bypass se activa)
