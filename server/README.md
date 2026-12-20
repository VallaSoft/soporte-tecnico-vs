# Servidor de Soporte Remoto VS

El servidor OSS usa `hbbs` para registrar equipos y facilitar el inicio de conexiones directas. `hbbr` retransmite una sesión cuando la conexión directa entre equipos no funciona.

## Preparar el servidor

1. Crea un registro DNS para `RUSTDESK_DOMAIN` que apunte a la IP pública del VPS.
2. Copia `.env.example` a `.env` y escribe el dominio que configuraste.
3. En el firewall del VPS, permite TCP `21115`, `21116` y `21117`, y UDP `21116`.
4. Inicia los servicios desde esta carpeta con `docker compose up -d`.
5. Obtén la clave pública del servidor con `cat data/id_ed25519.pub`.

El servidor conserva sus claves en `data`. Guarda `data/id_ed25519` como secreto privado del servidor y no lo publiques. El cliente debe fijar la clave pública `id_ed25519.pub` para validar el servidor.

La red usa modo host en Docker para que los puertos de señalización, perforación NAT y retransmisión queden disponibles directamente en el VPS. El servicio web de VallaSoft puede seguir usando HTTPS en el puerto 443.

## Requisitos para P2P

Los dos equipos necesitan poder llegar al servidor `hbbs` para descubrirse y negociar la conexión. Después intentan comunicarse directamente mediante NAT traversal. El tráfico de pantalla no pasa por el VPS cuando la conexión directa funciona. `hbbr` transporta el tráfico solo cuando la ruta directa falla.

Esta configuración necesita un VPS con Docker, una IP pública y acceso de firewall a los puertos anteriores. Un hosting web compartido no puede ejecutar estos servicios.
