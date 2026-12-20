# Servicios

[← Volver al inicio](./README.md)

Aquí tienes el listado de todos los servicios que tengo desplegados en el homelab. Cada uno cuenta con su propia página, donde explico qué es, para qué lo uso y cómo está configurado.

| Servicio | Qué es (resumen) | Dónde corre | Estado |
|---|---|---|---|
| [Pi-hole](./Pi-hole.md) | Bloqueador de publicidad/rastreadores y DNS local de la red | LXC 100 (Proxmox) | En uso |
| Nginx Proxy Manager | Proxy inverso y gestión de certificados HTTPS wildcard (Let's Encrypt DNS-01) | LXC 100 (Proxmox) | En uso |
| [Immich](./Immich.md) | Gestor y backup de fotos y vídeos, alternativa a Google Fotos | LXC 101 (Proxmox) | En uso |
| [Nextcloud](./Nextcloud.md) | Nube personal para archivos, alternativa a Google Drive/Dropbox | LXC 102 (Proxmox) | En uso |
| [Apps (Vaultwarden, Actual Budget, Uptime Kuma)](./Apps.md) | Gestor de contraseñas, finanzas personales y monitor de disponibilidad | LXC 103 (Proxmox) | En uso |

## Infraestructura y soporte en la Raspberry Pi

| Componente | Funktion | Enlace |
|---|---|---|
| PiVPN | Acceso remoto seguro a la red local mediante VPN | [Raspberry Pi](./RaspberryPi.md) |
| NUT (`nutdrv_qx` + `upsmon`) | Monitorización del SAI Salicru y apagado automático del UNAS-4 y la Pi | [SAI / UPS](./SAI-UPS.md) |
| Bot de Telegram + alertas + resumen semanal | Comandos en vivo (`/estado`, `/temp`, `/sai`, `/discos`, `/backups`), monitor cada 5 min y reporte dominical | [Monitorización y automatización](./Automatizacion.md) |
| `docs-sync` | Sincronización automática Nextcloud → GitHub con filtros de seguridad | [Monitorización y automatización](./Automatizacion.md) |

---

## Notas generales

- Todos los servicios de usuario corren como contenedores LXC dentro de Proxmox (`100`–`103`), en la Raspberry Pi.
- Los servicios web principales se acceden en red local mediante HTTPS privado con certificado wildcard de Let's Encrypt (sin abrir puertos en el router).
