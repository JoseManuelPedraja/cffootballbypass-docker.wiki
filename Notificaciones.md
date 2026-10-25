# Notificaciones

El panel puede enviar notificaciones cuando ocurren eventos importantes.

## Eventos disponibles

| Evento | Cuándo se dispara |
|--------|-------------------|
| **Bypass activado** | Se detectan bloqueos y se desactiva el proxy |
| **Bypass desactivado** | Los bloqueos cesan y se reactiva el proxy |
| **Error** | Fallo en la API de Cloudflare o en el feed |
| **Feed obsoleto** | Los datos del feed superan el umbral de antigüedad |

## Proveedores soportados

| Proveedor | Configuración necesaria |
|-----------|------------------------|
| **Telegram** | Bot Token + Chat ID |
| **Discord** | Webhook URL |
| **Slack** | Webhook URL |
| **Email (SMTP)** | Host, puerto, usuario, contraseña, destinatario |
| **Webhook** | URL (envía JSON POST) |
| **Pushover** | User Key + App Token |
| **Gotify** | Server URL + App Token |
| **ntfy** | Topic (y opcionalmente servidor propio) |
| **Microsoft Teams** | Webhook URL |
| **Signal** | Vía signal-cli REST API |
| **PagerDuty** | Integration Key |
| **Twilio SMS** | Account SID, Auth Token, From, To |
| **Matrix** | Homeserver, Token, Room ID |
| **Google Chat** | Webhook URL |
| **Apprise** | URL de Apprise |

## Configurar una notificación

1. Ve a **Notificaciones** → **Añadir**
2. Elige el proveedor
3. Rellena los campos de configuración
4. Selecciona los eventos que quieres recibir
5. Guarda

## Probar notificación

Haz clic en **"Probar"** para enviar un mensaje de prueba al proveedor configurado.

## Ejemplo: Telegram

1. Crea un bot con [@BotFather](https://t.me/BotFather) → copia el **Bot Token**
2. Envía un mensaje al bot y obtén tu **Chat ID** desde `https://api.telegram.org/bot<TOKEN>/getUpdates`
3. En el panel: Notificaciones → Añadir → Telegram
4. Pega el Bot Token y Chat ID
5. Selecciona eventos → Guardar

## Ejemplo: Discord

1. En tu servidor de Discord: Ajustes del canal → Integraciones → Webhooks → Crear
2. Copia la **Webhook URL**
3. En el panel: Notificaciones → Añadir → Discord
4. Pega la URL → Selecciona eventos → Guardar
