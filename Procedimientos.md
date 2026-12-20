# Procedimientos

[← Volver al inicio](./README.md)

Esta página reúne procedimientos paso a paso para tareas de mantenimiento y gestión del homelab. La idea es no depender de la memoria ni tener que rebuscar en el historial cada vez que necesito comprobar algo.

---

## Refrigeración y Modo Noche

### Comprobar estado térmico y temporizador nocturno

- **Cuándo se usa:** para revisar la temperatura de la Raspberry Pi 5 o confirmar que el Modo Noche (`00:00–08:00`) está activo.
- **Requisitos previos:** acceso SSH al host Proxmox (`192.168.1.5`).
- **Pasos:**
  ```bash
  vcgencmd measure_temp
  systemctl status homelab-quiet-mode.timer --no-pager
  cat /sys/class/hwmon/hwmon*/pwm1 2>/dev/null || true
  ```
- **Verificación:** el timer debe estar `active (waiting)` y la CPU por debajo de `80 °C`.
- **Notas:** si la CPU alcanza `>= 80 °C` durante la noche, el script devuelve el ventilador a control automático hasta bajar a `<= 70 °C`.

---

## Documentación automática (`docs-sync`)

### Publicar cambios en `homelab-docs` desde Nextcloud

- **Cuándo se usa:** cada vez que añades o editas archivos `.md` en `/github-docs/homelab-docs/`.
- **Requisitos previos:** acceso al contenedor Nextcloud (`LXC 102`) y `docs-sync` activo en `LXC 103`.
- **Pasos:**
  1. Sube o edita los `.md` en la carpeta `/github-docs/homelab-docs/` (sin secretos ni datos privados).
  2. Si se copiaron directamente por NFS en el servidor, fuerza el re-escaneo en Nextcloud:
     ```bash
     sudo pct exec 102 -- docker exec -u www-data nextcloud-nextcloud-1 \
       php occ files:scan --path="/admin/files/github-docs"
     ```
  3. Espera al siguiente ciclo automático (5 min) o revisa los logs:
     ```bash
     sudo pct exec 103 -- docker logs --tail 30 docs-sync
     ```
- **Verificación:** en los logs aparecerá el PR creado/fusionado y recibirás el aviso en Telegram.

---

## Backups y clonado NVMe

### Verificar backups diarios y clonado semanal

- **Cuándo se usa:** en revisiones periódicas o tras añadir un nuevo servicio en LXC `103`.
- **Pasos:**
  ```bash
  sudo tail -n 20 /var/log/homelab-backup.log
  sudo ls -la /var/log/rpi-clone-cron.log
  sudo ls -lh /mnt/nas-nextcloud/.homelab-backups/ | tail -n 10
  ```
- **Verificación:** deben existir copias diarias recientes de `vaultwarden-db-*.sqlite3.gz` y `actual-data-*.tar.gz`, y el log de `rpi-clone` de la madrugada del domingo debe estar vacío o sin errores.

---

## HTTPS privado y DNS local

### Comprobar resolución DNS y certificado wildcard

- **Cuándo se usa:** si un servicio `https://*.ejemplo.duckdns.org` no abre o muestra aviso SSL.
- **Pasos:**
  ```bash
  sudo pct exec 100 -- pihole-FTL --config dns.hosts
  openssl s_client -servername vault.ejemplo.duckdns.org -connect 192.168.1.100:443 </dev/null 2>/dev/null \
    | openssl x509 -noout -subject -issuer -dates
  ```
- **Verificación:** el registro DNS debe apuntar a `192.168.1.100` y el certificado debe estar emitido por Let's Encrypt con fecha de caducidad futura.
- **Notas:** recuerda que DuckDNS solo admite un TXT simultáneo en `_acme-challenge`, por lo que el certificado se renueva únicamente para `*.ejemplo.duckdns.org`.

---

## SAI / NUT

- Comprobar estado y carga del SAI Salicru (`upsc salicru@localhost`)
- Verificar el servicio `nut-monitor` y la conexión SSH con el UNAS-4
- Probar el apagado ordenado del UNAS-4 y la Raspberry Pi

## Otros temas pendientes de redactar

- **Proxmox:** añadir/modificar contenedores LXC y restauración completa.
- **NAS:** qué hacer si falla un disco y comprobación del estado del RAID.
- **Immich / Nextcloud:** añadir nuevos usuarios y procedimientos de restauración paso a paso.
