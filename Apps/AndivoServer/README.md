# Andivo Server

[English](#english) · [Español](#español)

## English

Andivo Server makes your own movies and series available to Andivo clients. This package uses the same official GHCR image on ARM64 and AMD64. You need an Andivo account, Docker Compose v2 and one-time terminal access to the host.

1. **Choose your library.** Save the [Compose file](docker-compose.yml) in a working directory. In the file and in the app installer, set the host path for `/media` to the existing library, including its Studio metadata. The default is `/DATA/Media`. Keep it read-only. Make sure the disk is mounted and readable by UID and GID 1000. Do not put the private configuration inside the library. On removable or network disks, arrange for the mount to be ready before starting the app.
2. **Pair a new server once.** Run the [shared commands](#setup) from the working directory using an unprivileged shell account with UID and GID 1000, Docker access and permission to create a directory under `/DATA/AppData`. Change the source paths in both places if needed. Use a private terminal without tracing. The prompts create temporary credential files. Only the setup container sees them. Check that pairing succeeds before installing. If you already have a linked configuration, skip pairing.
3. **Install from your app manager.** Check that the host folder `/DATA/AppData/andivo-server` maps to writable `/config`, with its existing hidden files, and that `/media` stays read-only. Retain the image tag **and** its SHA-256 digest. Stop if the importer strips the digest or changes the mount permissions. Use the manager as the only service launcher. On CasaOS check the legacy import settings. On ZimaOS look for the app identified by `tv.andivo.server`. If the app is not listed, use a custom Compose import with the same checks.
4. **Connect.** Reserve TCP 7070 on a trusted LAN. Restrict access in the host firewall. Never forward this port to the Internet or expose 7071. Set `ANDIVO_LAN_IP` to the host's private IPv4 address if needed for discovery. **Open** leads to the local JSON health report at `/health`. Visit [Andivo Web](https://www.andivo.tv/dashboard?s=servidor) with the same account to manage the server. Verify storage, library contents and playback from a client.
5. **Update.** Stop the app and back up the entire private directory, including permissions and dotfiles. Protect it like a password. In the manager select the new verified image and digest, keep both mounts, user and network settings, then recreate the container. Check health, identity and playback again. If storage or identity is missing, stop and check the mounts. To roll back, use the previous digest and an independent restoration of the corresponding backup. Never start two servers with the same identity.

## Español

Andivo Server permite reproducir tus películas y series en los clientes de Andivo. El paquete utiliza la misma imagen oficial de GHCR en ARM64 y AMD64. Necesitas una cuenta de Andivo, Docker Compose v2 y acceso inicial a la terminal del equipo.

1. **Elige la biblioteca.** Guarda el [archivo Compose](docker-compose.yml) en un directorio de trabajo. Tanto en el archivo como en el instalador, selecciona para `/media` la carpeta existente con los medios y metadatos de Studio. La ruta predeterminada es `/DATA/Media`. Conserva la opción de solo lectura. Comprueba que el disco esté montado y que UID y GID 1000 puedan leerlo. Mantén la configuración privada fuera de la biblioteca. Si utilizas un disco extraíble o de red, espera a que esté montado para iniciar la aplicación.
2. **Vincula una sola vez cada servidor nuevo.** Ejecuta los [comandos comunes](#setup) en el directorio de trabajo con un usuario sin privilegios con UID y GID 1000, acceso a Docker y permiso de creación en `/DATA/AppData`. Si cambias las rutas, ajústalas en ambos sitios. Usa una terminal privada sin trazas. Solo el contenedor de vinculación recibe los archivos temporales de credenciales. Comprueba que la vinculación haya terminado correctamente antes de instalar. Omite este paso si ya tienes una configuración vinculada.
3. **Instala desde el gestor.** Comprueba que `/DATA/AppData/andivo-server` se monte en `/config` con escritura y sus archivos ocultos, y que `/media` esté en solo lectura. Conserva la etiqueta **y** el digest SHA-256 de la imagen. Detente si el importador elimina el digest o cambia los permisos. Usa únicamente el gestor para iniciar el servicio. En CasaOS revisa las opciones del importador clásico. En ZimaOS la aplicación tiene el identificador `tv.andivo.server`. Si aún no aparece en la tienda, utiliza la importación personalizada del Compose con las mismas comprobaciones.
4. **Conecta los clientes.** Reserva TCP 7070 en una LAN de confianza y limita el acceso en el cortafuegos del equipo. Evita redirigirlo desde Internet y mantén 7071 sin publicar. Si es necesario, indica en `ANDIVO_LAN_IP` la IPv4 privada del equipo. **Abrir** muestra el diagnóstico local en JSON de `/health`. Entra en [Andivo Web](https://www.andivo.tv/dashboard?s=servidor) con la misma cuenta para gestionar el servidor. Comprueba el almacenamiento, el contenido de la biblioteca y la reproducción desde un cliente.
5. **Actualiza.** Detén la aplicación y respalda toda la carpeta privada, con sus permisos y archivos ocultos. Protege la copia como una contraseña. En el gestor elige la nueva imagen verificada con su digest, conserva ambos montajes, usuario y red y recrea el contenedor. Vuelve a comprobar salud, identidad y reproducción. Ante una identidad o disco ausente, detén el servicio y revisa los montajes. Para volver atrás, usa el digest previo y una restauración independiente de la copia correspondiente. Evita iniciar dos servidores con la misma identidad.

## Setup

Bash · New installations only / Solo instalaciones nuevas

```bash
(
  set -eu
  set +x
  umask 077
  test "$(id -u):$(id -g)" = 1000:1000
  config=/DATA/AppData/andivo-server
  docker compose -f docker-compose.yml config -q
  docker compose -f docker-compose.yml pull andivo-server
  mkdir -m 0700 "$config"
  touch "$config/.andivo-server"
  pair=$(mktemp -d)
  trap 'rm -f "$pair/email" "$pair/password"; rmdir "$pair"' EXIT
  read -r -p "Andivo email: " account
  IFS= read -rs -p "Password / Contraseña: " password
  printf '\n'
  printf '%s\n' "$account" > "$pair/email"
  printf '%s\n' "$password" > "$pair/password"
  unset account password
  docker compose -f docker-compose.yml run --rm -T --no-deps \
    -v "$pair/email:/run/andivo-email:ro" \
    -v "$pair/password:/run/andivo-password:ro" \
    -e ANDIVO_EMAIL_FILE=/run/andivo-email \
    -e ANDIVO_PASSWORD_FILE=/run/andivo-password \
    andivo-server --setup-only
)
```

If pairing fails, check the mount and the error before retrying. Reuse the directory and marker you just created. Skip `mkdir` and `touch` on retries. Never recreate a missing marker on an existing installation.

Si la vinculación falla, revisa el montaje y el error antes de reintentar. Reutiliza la carpeta y la marca recién creadas. Omite `mkdir` y `touch` en los reintentos. Nunca regeneres una marca ausente en una instalación existente.
