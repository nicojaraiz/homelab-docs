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

## Sincronización automática de documentación (`docs-sync` en LXC 103)

En `/opt/apps/docs-sync/` corre un servicio ligero en Python + Docker (`DRY_RUN=false`, memoria limitada a `256 MiB`) que mantiene este repositorio de GitHub sincronizado desde Nextcloud con **doble revisión de seguridad con la API de Gemini (`gemini-2.5-flash`)**:

1. **Separación estricta:**
   - `/antigravity/` en Nextcloud es **privada** (notas internas, scripts, reportes semanales; nunca se sube).
   - `/github-docs/homelab-docs/` es **pública** (la única carpeta vigilada por WebDAV).
2. **Sondeo sin coste (cada 5 min):** compara el hash SHA-256 de los `.md` en WebDAV; si no hay cambios, no llama a la IA ni gasta tokens.
3. **Guardarraíles locales deterministas:** frena borrados masivos (`> 50%` de los archivos o carpeta vacía) y escanea con regex claves privadas, tokens y contraseñas reales **antes** de subir nada.
4. **Pasada 1 (Gemini Editor + Auditor pre-push):** revisa seguridad, pule formato/enlaces Markdown, actualiza `README.md` si procede y abre una rama + **Pull Request** en GitHub.
5. **Pasada 2 (Gemini Revisor independiente):** inspecciona el *diff* real del PR desde la API de GitHub y publica su veredicto:
   - **`ok`:** hace *squash merge* automático, borra la rama, devuelve las mejoras a Nextcloud y avisa por Telegram.
   - **`warning`:** deja el PR abierto para revisión manual y manda el enlace por Telegram.
   - **`block`:** cierra el PR, borra la rama y envía una alerta por Telegram.

---

## Resumen

| Componente | Dónde corre | Frecuencia / Disparador | Función |
|---|---|---|---|
| `homelab-bot.service` | Host Proxmox | Permanente | Comandos interactivos en Telegram |
| `homelab-monitor.timer` | Host Proxmox | Cada 5 min | Alertas de temperatura, SAI, discos y LXC |
| `homelab-weekly-report.timer` | Host Proxmox | Domingos `10:00` | Resumen semanal por Telegram + archivo privado |
| `docs-sync` | LXC `103` (`apps`) | Cada 5 min | Nextcloud WebDAV → Gemini (2 pasadas + PR) → GitHub |

---

## Conceptos relacionados

- [Self-hosting](./Conceptos.md#self-hosting)
- [Contenedor (LXC)](./Conceptos.md#contenedor-lxc)
- [SAI / UPS](./Conceptos.md#sai--ups)
