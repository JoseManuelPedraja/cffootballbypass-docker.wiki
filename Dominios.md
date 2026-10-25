# Dominios

## Añadir dominios

### Importar desde Cloudflare (recomendado)

1. Ve a **Dominios**
2. Haz clic en **"Importar DNS"** junto a la credencial correspondiente
3. Selecciona los registros A, AAAA o CNAME que quieras monitorizar
4. Haz clic en **"Importar seleccionados"**

### Añadir manualmente

1. Haz clic en **"Añadir dominio"**
2. Rellena:
   - **Dominio**: ejemplo.com
   - **Registro**: `@` para el dominio raíz, o un subdominio como `www`
   - **Tipo**: A, AAAA o CNAME
   - **Credencial**: la cuenta de Cloudflare asociada
3. Guarda

## Gestionar dominios

Cada dominio tiene un toggle de **habilitado/deshabilitado**:

- **Habilitado**: el bypass engine gestiona el proxy de este dominio
- **Deshabilitado**: el dominio se ignora en las comprobaciones

## Eliminar dominios

Haz clic en **"Eliminar"** en la fila del dominio. Se elimina de la base de datos (no afecta a los registros DNS en Cloudflare).

## ¿Qué pasa al eliminar una credencial de Cloudflare?

Al eliminar una credencial, **todos los dominios asociados se eliminan también**. Si era la última credencial, se eliminan todos los dominios restantes (incluidos los que pudieran haber quedado sin credencial asignada).

## Configuración del bypass

Debajo de la tabla de dominios están los ajustes del comportamiento del bypass:

- **Intervalo de comprobación**: cada cuánto se consulta el feed (mín. 30s)
- **Mínimo ISPs bloqueando**: cuántos ISPs tienen que bloquear para activar el bypass
- **Cooldown**: tiempo de espera tras un bypass antes de reactivar el proxy
- **Feed obsoleto**: antigüedad máxima del feed antes de considerarlo inválido
- **URL del feed**: por defecto `https://hayahora.futbol/estado/data.json`
