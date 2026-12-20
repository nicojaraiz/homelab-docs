# Monitorización y Automatización

[← Volver al inicio](./README.md)

A medida que el homelab iba creciendo, quería enterarme rápido si algo se calentaba, fallaba un disco o se iba la luz —sin tener que abrir Proxmox cada dos por tres— y además olvidarme de hacer `git push` manuales para mantener esta documentación al día.

---

## Bot de Telegram y alertas (host Proxmox)

Desplegué un bot privado de Telegram gestionado por `systemd` en `/opt/homelab-bot/` (con credenciales aisladas en `/etc/homelab-bot/bot.env`, `chmod 600` y restringido a un único `chat_id` autorizado):

- **`homelab-bot.service` (comandos bajo demanda):**
  - `/estado`: resumen visual de carga, temperatura, RAM, discos y contenedores LXC.
  - `/temp`: temperatura de CPU y NVMe.
  - `/sai`: estado del SAI Salicru vía NUT.
  - `/discos`: espacio libre en root y montajes NFS del NAS.
  - `/backups`: estado de las últimas copias diarias y del clonado semanal.
- **`homelab-monitor.timer` (cada 5 minutos):** vigila CPU `> 80 °C`, *throttling* activo, eventos del SAI, presencia de `nvme1n1`, discos `> 80%` y que los LXC `100`–`103` sigan arrancados. Si algo falla, manda una alerta corta y visual.
- **`homelab-weekly-report.timer` (domingos `10:00`):** genera un resumen semanal en HTML, lo envía por Telegram y archiva una copia en la carpeta privada `/antigravity/reports/` de Nextcloud.

---

## Sincronización de documentación (`docs-sync` en LXC 103)

En `/opt/apps/docs-sync/` corre un servicio ligero en Python + Docker (memoria limitada a `256 MiB`) que mantiene este repositorio de GitHub sincronizado directamente desde mis notas en Nextcloud:

1. **Separación estricta:**
   - `/antigravity/` en Nextcloud es **privada** (notas internas, scripts, reportes semanales; nunca se sube).
   - `/github-docs/homelab-docs/` es **pública** (la única carpeta sincronizada por WebDAV).
2. **Sondeo ligero (cada 5 min):** compara el hash SHA-256 de los `.md` en WebDAV; si no hay cambios, no hace nada.
3. **Filtros de seguridad locales:** bloquea borrados masivos (`> 50%` de los archivos o carpeta vacía) y escanea los `.md` con expresiones regulares para evitar subir claves privadas, tokens o contraseñas por accidente.
4. **Publicación limpia y avisos:** cuando detecta cambios, prepara la rama y el Pull Request en GitHub, actualiza `main` si todo está limpio y me manda el resumen por Telegram.

---

## Resumen

| Componente | Dónde corre | Frecuencia / Disparador | Función |
|---|---|---|---|
| `homelab-bot.service` | Host Proxmox | Permanente | Comandos interactivos en Telegram |
| `homelab-monitor.timer` | Host Proxmox | Cada 5 min | Alertas de temperatura, SAI, discos y LXC |
| `homelab-weekly-report.timer` | Host Proxmox | Domingos `10:00` | Resumen semanal por Telegram + archivo privado |
| `docs-sync` | LXC `103` (`apps`) | Cada 5 min | Sincronización Nextcloud WebDAV → GitHub |

---

## Conceptos relacionados

- [Self-hosting](./Conceptos.md#self-hosting)
- [Contenedor (LXC)](./Conceptos.md#contenedor-lxc)
- [SAI / UPS](./Conceptos.md#sai--ups)
