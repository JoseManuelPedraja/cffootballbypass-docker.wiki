# Configurar Cloudflare

El panel necesita credenciales de la API de Cloudflare para gestionar los registros DNS de tus dominios.

## Opción 1: API Token (recomendado)

Los API Tokens tienen permisos limitados — son más seguros que la Global API Key.

### Paso a paso

1. Ve a [dash.cloudflare.com/profile/api-tokens](https://dash.cloudflare.com/profile/api-tokens)
2. Haz clic en **"Create Token"**
3. Usa la plantilla **"Edit zone DNS"** o crea uno personalizado con estos permisos:

| Permiso | Tipo | Obligatorio |
|---------|------|:-----------:|
| Zone → DNS → Edit | Para cambiar el proxy on/off | ✅ |
| Zone → Zone → Read | Para listar dominios | Recomendado |

4. En **Zone Resources**, selecciona la zona específica o "All zones"
5. Clic en **"Continue to summary"** → **"Create Token"**
6. **Copia el token** — solo se muestra una vez

### En el panel

1. Ve a **Dominios** → **Cloudflare** → **Añadir credencial**
2. Selecciona **"Bearer Token"**
3. Pega el token
4. Introduce el **Zone ID** (ver abajo)
5. Guarda

## Opción 2: Global API Key + Email

1. Ve a [dash.cloudflare.com/profile/api-tokens](https://dash.cloudflare.com/profile/api-tokens)
2. En **"Global API Key"** → **"View"**
3. Copia la clave

### En el panel

1. Ve a **Dominios** → **Cloudflare** → **Añadir credencial**
2. Selecciona **"API Key + Email"**
3. Introduce tu email de Cloudflare, la API Key y el Zone ID

> ⚠️ La Global API Key tiene acceso total a tu cuenta. **Usa API Token siempre que sea posible.**

## ¿Dónde está el Zone ID?

1. En el [Dashboard de Cloudflare](https://dash.cloudflare.com), selecciona tu dominio
2. En la barra lateral derecha, sección **"API"**
3. Copia el **Zone ID**

![Zone ID location](https://developers.cloudflare.com/assets/images/fundamentals/get-started/zone-id-21d32de4e6.png)

## Múltiples cuentas

El panel soporta **múltiples credenciales de Cloudflare**. Puedes tener dominios en diferentes cuentas/zonas y gestionarlos todos desde el mismo panel.

Para cada credencial, haz clic en **"Añadir credencial"** y repite el proceso.

## Importar dominios

Una vez añadida la credencial:

1. Haz clic en **"Importar DNS"**
2. El panel carga los registros A, AAAA y CNAME de tu zona
3. Selecciona los que quieres monitorizar
4. Haz clic en **"Importar seleccionados"**

## Probar conexión

Antes de guardar, puedes hacer clic en **"Probar conexión"** para verificar que las credenciales son válidas y que tienes acceso a la zona.

## Siguiente paso

→ [[Dashboard]]
