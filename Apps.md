# Apps (LXC 103)

[← Volver al inicio](./README.md)

Para no mezclar servicios nuevos con Pi-hole, Immich o Nextcloud, creé un contenedor LXC dedicado (`103`, sin privilegios) que ejecuta Docker Compose en `/opt/apps/`. Aquí viven las aplicaciones ligeras del día a día y el agente autónomo de documentación.

---

## Servicios desplegados en `/opt/apps/`

### Vaultwarden

Alternativa ligera y autoalojada a Bitwarden para gestionar contraseñas en familia. Necesita HTTPS válido para funcionar en navegadores y apps móviles, así que se expone únicamente en red local mediante `https://vault.ejemplo.duckdns.org` (certificado wildcard Let's Encrypt en Nginx Proxy Manager).

- **Puerto interno:** `8222` → `80`
- **Dominio:** `DOMAIN=https://vault.ejemplo.duckdns.org` (en `/opt/apps/.env`, `chmod 600`)
- **Backup:** copia diaria de la base de datos SQLite integrada en `homelab-backup.sh` (`03:30`).

### Actual Budget

Herramienta de finanzas personales y presupuesto mensual, accesible de forma privada en `https://actual.ejemplo.duckdns.org`.

- **Puerto interno:** `5006`
- **Backup:** copia diaria de los datos en `/mnt/nas-nextcloud/.homelab-backups/`.

### Uptime Kuma

Monitor visual de disponibilidad para comprobar de un vistazo que los servicios web del homelab responden correctamente (`https://kuma.ejemplo.duckdns.org`).

- **Puerto interno:** `3001`

*(Además, en `/opt/apps/docs-sync/` corre el contenedor **`docs-sync`**, documentado en detalle en [Monitorización y automatización](./Automatizacion.md)).*

---

## Resumen

| Campo | Detalle |
|---|---|
| Contenedor | LXC `103` (`apps`, unprivileged) |
| IP fija | `192.168.1.103/24` |
| Recursos | 2 cores, 1.00 GiB RAM, 512 MiB swap, 12 GiB disco |
| Stack principal | Docker Compose (`/opt/apps/`): Vaultwarden, Actual Budget, Uptime Kuma |
| Automatización extra | `docs-sync` (`/opt/apps/docs-sync/`) |
| Backups | Diarios a las `03:30` hacia el NAS (`homelab-backup.sh`) |
| Estado | En uso |

---

## Conceptos relacionados

- [Self-hosting](./Conceptos.md#self-hosting)
- [Contenedor (LXC)](./Conceptos.md#contenedor-lxc)
- [Servidor DNS](./Conceptos.md#servidor-dns)
