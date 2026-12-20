# Raspberry Pi

[← Volver al inicio](./README.md)

La Raspberry tiene varias funciones esenciales dentro del proyecto: acceso remoto mediante VPN, virtualización ligera con Proxmox VE, gestión energética con NUT, refrigeración controlada y copias de seguridad automáticas.

## VPN con PiVPN

La primera de ellas es una VPN, la cual gestiono con PiVPN, que según he visto es la más adaptada a una Raspberry y la más fácil de configurar. No me he complicado mucho la vida, así que tengo esto montado de forma sencilla.

¿Qué uso le doy? Básicamente tener mi móvil conectado a casa cuando lo necesito y poder acceder a la red del homelab estando fuera. Nada súper especial, pero cumple su función.

| Campo | Detalle |
|---|---|
| Herramienta | PiVPN (WireGuard) |
| Función | Acceso remoto a la red local |
| Uso principal | Acceso seguro desde móvil u otros dispositivos fuera de casa |

---

## Proxmox VE

Y aquí viene la parte que más me gusta de la Raspberry.

La Raspberry es un nodo de Proxmox VE. Sí, la Raspberry aloja un servidor Proxmox, y la verdad es que está muy chulo. De esta manera puedo tener monitorización de recursos y un control mediante contenedores. Con Proxmox, de una manera muy visual, puedo asignar los recursos que quiera a cada contenedor de forma sencilla, además de poder gestionarlo todo desde una misma interfaz, lo cual a nivel de gestión lo facilita todo.

> [!NOTE]
> **Proxmox VE en Raspberry Pi: no es la versión oficial.** Proxmox VE está pensado oficialmente para procesadores x86 (Intel/AMD), no para ARM. Lo que corre en la Raspberry es un **port no oficial mantenido por la comunidad** (compilado para ARM64), que replica la funcionalidad de Proxmox sobre Debian / Raspberry Pi OS.
>
> Funciona muy bien para el uso que le voy a dar (contenedores LXC ligeros), pero conviene tenerlo presente: las plantillas de contenedores tienen que ser de arquitectura ARM64 (no sirven las x86), y no todas las máquinas virtuales van a funcionar igual de bien que en una instalación oficial.

| Campo | Detalle |
|---|---|
| Software | Proxmox VE (port comunitario para ARM64) |
| Versión | 8.3.2+port |
| Corre sobre | Debian 12 (bookworm) / kernel Raspberry Pi |
| Nodo | raspberrypi |
| IP de acceso | `192.168.1.5` (`https://192.168.1.5:8006` o `https://proxmox.ejemplo.duckdns.org`) |
| Función | Hipervisor / gestión de contenedores LXC |
| Workloads principales | Contenedores LXC (`100`–`103`) |
| Acceso | Interfaz web de Proxmox |

### Contenedores LXC actuales

| ID | Nombre | Memoria | Swap | Cores | Disco | Punto de montaje |
|---|---|---|---|---|---|---|
| 100 | pinet (Pi-hole + NPM) | 1.00 GiB | 1.00 GiB | 1 | 12G | — |
| 101 | immich | 3.00 GiB | 1.49 GiB | 2 | 20G | `/mnt/unifi_immich` → `/mnt/photos` |
| 102 | nextcloud | 2.00 GiB | 512 MiB | 2 | 20G | `/mnt/nas-nextcloud` → `/mnt/nextcloud-data` |
| 103 | apps | 1.00 GiB | 512 MiB | 2 | 12G | — |

> [!NOTE]
> **Conexión con el NAS:** El UNAS-4 está conectado a la Raspberry mediante NFS. Los detalles de configuración (exports, permisos, etc.) están documentados en [NAS](./NAS.md).

---

## Refrigeración activa y Modo Noche (`00:00–08:00`)

Como tengo la Raspberry cerca, el ruido del ventilador al máximo por la noche molestaba un poco. La solución que dejé funcionando combina hardware y automatización ligera:

- **Active Cooler oficial** habilitado con `dtparam=cooling_fan=on` en `/boot/firmware/config.txt`.
- **Script `/usr/local/sbin/homelab-quiet-mode.sh`** ejecutado periódicamente mediante `homelab-quiet-mode.timer`:
  - Entre las **`00:00` y las `08:00`**, fija el ventilador al **50% (`pwm1=128`)** y limita el LXC `101` (`immich`) a `cpulimit=1` para reducir calor y ruido durante la noche.
  - Entre las **`08:00` y las `00:00`**, devuelve el ventilador a control automático y restaura `cpulimit=2` en Immich.
  - **Salvaguarda térmica:** si la CPU llega a **`>= 80 °C`** durante la noche, vuelve automáticamente al modo normal hasta bajar a **`<= 70 °C`**.

---

## Optimización de memoria y limpieza del sistema

- **Contabilidad de memoria en contenedores:** activado `cgroup_enable=memory cgroup_memory=1` en `/boot/firmware/cmdline.txt` para que `docker stats` y los límites de RAM funcionen correctamente.
- **Swap comprimido (`zram`):** configurado `zram-tools` con **`2 GiB` (algoritmo `lz4`)** y `vm.swappiness=15` para absorber picos de memoria sin castigar al NVMe.
- **Ampliación de Immich:** subí la RAM del LXC `101` de `2 GiB` a **`3 GiB`** para ir sobrado durante importaciones grandes y transcodificación.
- **Limpieza del host:** retirados `nginx` y `certbot` (snap) que ya no se usaban en el host Proxmox, dejando todo el proxy inverso centralizado en Nginx Proxy Manager dentro del LXC `100`.

---

## Backups automáticos

- **Backup diario (`03:30`):** `/usr/local/sbin/homelab-backup.sh` guarda copias ligeras en el NAS (`/mnt/nas-nextcloud/.homelab-backups/`) con configuraciones clave de Proxmox/host, la base de datos SQLite de Vaultwarden y los datos de Actual Budget.
- **Clonado semanal del sistema (`domingos 04:00`):** `rpi-clone` clona el disco principal (`nvme0n1`) al NVMe secundario (`nvme1n1`). Antes se ejecutaba a diario, pero al contar con snapshots constantes en el NAS para Nextcloud e Immich, pasarlo a semanal es mucho más equilibrado.

---

## Gestión energética y apagado automático (NUT)

La Raspberry Pi actúa como nodo maestro conectado por USB al SAI Salicru mediante **NUT (Network UPS Tools)**. Cuando hay un corte de luz y se alcanza batería baja (`LOWBATT`), ejecuta un script que envía `poweroff` por SSH al UNAS-4 (`192.168.1.6`), espera 30 segundos y apaga la propia Raspberry Pi. Todos los detalles están en [SAI / UPS](./SAI-UPS.md).

---

## Resumen

| Función | Herramienta | Para qué la uso |
|---|---|---|
| VPN | PiVPN (WireGuard) | Acceso remoto al homelab desde fuera de casa |
| Virtualización | Proxmox VE (ARM) | Alojar y gestionar los contenedores LXC `100`–`103` |
| Refrigeración y ruido | Active Cooler + `homelab-quiet-mode.timer` | Control térmico y Modo Noche `00:00–08:00` |
| Backups | `homelab-backup.sh` + `rpi-clone` | Copias diarias al NAS y clonado semanal del NVMe |
| Monitorización | Bot de Telegram + `systemd` timers | Alertas cada 5 min, comandos y resumen semanal |
| Continuidad eléctrica | NUT (`nutdrv_qx` + `upsmon`) | Supervisar el SAI Salicru y apagar UNAS-4 + Pi |

---

## Conceptos relacionados

- [Hipervisor](./Conceptos.md#hipervisor)
- [Contenedor (LXC)](./Conceptos.md#contenedor-lxc)
- [VPN](./Conceptos.md#vpn)
- [NFS](./Conceptos.md#nfs)
- [NUT (Network UPS Tools)](./Conceptos.md#nut-network-ups-tools)
- [SAI / UPS](./Conceptos.md#sai--ups)
