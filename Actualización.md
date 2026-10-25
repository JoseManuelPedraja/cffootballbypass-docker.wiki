# Actualización

## Docker

```bash
# Descargar última versión
docker pull ghcr.io/josemanuelpedraja/cffootballbypass-docker:latest

# Recrear contenedor
docker stop cfb-panel
docker rm cfb-panel
docker run -d \
  --name cfb-panel \
  -p 3001:3001 \
  -v cfb-data:/app/data \
  ghcr.io/josemanuelpedraja/cffootballbypass-docker:latest
```

## Docker Compose

```bash
docker compose pull
docker compose up -d
```

## Versiones específicas

Las imágenes se publican con tag `latest` y con el número de versión:

```bash
# Última versión
ghcr.io/josemanuelpedraja/cffootballbypass-docker:latest

# Versión específica
ghcr.io/josemanuelpedraja/cffootballbypass-docker:3.0.0
```

> `latest` siempre apunta a la última release publicada.

## Aviso de actualización

El panel comprueba automáticamente si hay nuevas versiones disponibles consultando la última release de GitHub. Si hay una versión más reciente, se muestra un aviso en la sección **Acerca de**.

Para activar/desactivar esta comprobación: **Dominios** → **Configuración** → **Comprobar actualizaciones**.

## Sin Docker

```bash
cd cffootballbypass-docker
git pull
npm ci --omit=dev
# Reiniciar el proceso de Node.js
```

## ¿Se pierden datos al actualizar?

No. Los datos están en el volumen Docker (`cfb-data`), que persiste entre actualizaciones. Las migraciones de base de datos se ejecutan automáticamente al iniciar.
