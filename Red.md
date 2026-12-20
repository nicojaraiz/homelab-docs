# Red

[← Volver al inicio](./README.md)

## Direccionamiento IP

La red local utiliza el rango **192.168.1.0/24**.

El DHCP del router asigna las IPs de forma automática a todos los dispositivos, excepto a los siguientes, que tienen IP fija:

| Dispositivo / Servicio | IP | Asignación |
|---|---|---|
| Raspberry Pi | 192.168.1.5 | Fija |
| NAS (UNAS-4) | 192.168.1.6 | Fija |
| Pi-hole + NPM (LXC 100) | 192.168.1.100 | Fija |
| Immich (LXC 101) | 192.168.1.101 | Fija |
| Nextcloud (LXC 102) | 192.168.1.102 | Fija |
| Apps (LXC 103) | 192.168.1.103 | Fija |
| PC de sobremesa | 192.168.1.47 | Fija |

> [!NOTE]
> **DNS de la red:** En la configuración del DHCP del router, el primer servidor DNS que se asigna a los dispositivos es el **192.168.1.100 (Pi-hole)**. De esta forma, todo el tráfico de resolución de nombres de la red pasa primero por Pi-hole, permitiendo tanto el filtrado de anuncios como la resolución de mis dominios HTTPS locales.

---

## HTTPS privado en red local (Pi-hole + Nginx Proxy Manager + DuckDNS)

Para poder usar **Vaultwarden**, **Actual Budget** y el resto de servicios con **candado HTTPS válido** sin abrir ningún puerto del router a internet, monté un esquema de **HTTPS privado** con certificado wildcard:

- **Dominio DuckDNS** (ejemplo ilustrativo: `ejemplo.duckdns.org`) apuntando directamente a la IP privada de NPM (`192.168.1.100`).
- **Registros DNS locales en Pi-hole v6** (`dns.hosts`) redirigiendo cada subdominio a `192.168.1.100`.
- **Certificado wildcard Let's Encrypt (`DNS-01`)** gestionado por **Nginx Proxy Manager** en el LXC `100`, con renovación automática.
  - Se emite únicamente para **`*.ejemplo.duckdns.org`** (sin incluir el dominio raíz en la misma orden) para evitar la limitación de DuckDNS de un único registro TXT simultáneo en `_acme-challenge`.
- **Proxy Hosts en NPM:** HTTPS forzado (`ssl_forced`), HTTP/2 y WebSockets activos, y `block_exploits` desactivado para evitar falsos positivos en WebDAV (Nextcloud), subidas grandes (Immich) o la API de Proxmox.

| Subdominio (ejemplo) | Backend interno | Notas |
|---|---|---|
| `https://vault.ejemplo.duckdns.org` | `http://192.168.1.103:8222` | Vaultwarden |
| `https://actual.ejemplo.duckdns.org` | `http://192.168.1.103:5006` | Actual Budget |
| `https://kuma.ejemplo.duckdns.org` | `http://192.168.1.103:3001` | Uptime Kuma |
| `https://immich.ejemplo.duckdns.org` | `http://192.168.1.101:2283` | `client_max_body_size 50000M`, timeouts `600s` |
| `https://nextcloud.ejemplo.duckdns.org` | `http://192.168.1.102:8080` | `client_max_body_size 10G`, `trusted_proxies` configurado |
| `https://pihole.ejemplo.duckdns.org/admin/` | `http://192.168.1.100:8080` | Panel admin de Pi-hole v6 |
| `https://npm.ejemplo.duckdns.org` | `http://192.168.1.100:81` | Panel de Nginx Proxy Manager |
| `https://proxmox.ejemplo.duckdns.org` | `https://192.168.1.5:8006` | `proxy_ssl_verify off;` |

---

## Puertos y accesos habituales

| Servicio / Equipo | Puerto / Acceso interno | Uso |
|---|---|---|
| Proxmox VE (Raspberry Pi) | `8006` (`https://192.168.1.5:8006`) | Interfaz web de gestión de LXC y recursos |
| SSH (Raspberry Pi / UNAS-4) | `22` | Administración remota y apagado automático del UNAS-4 |
| Nginx Proxy Manager (LXC 100) | `80` / `443` / `81` | Proxy inverso HTTPS privado y panel de administración |
| Pi-hole (LXC 100) | `53` / `8080` | Filtrado/resolución DNS y panel web |
| Immich (LXC 101) | `2283` | Interfaz web y sincronización móvil |
| Nextcloud (LXC 102) | `8080` | Nube personal de archivos y notas |
| Vaultwarden (LXC 103) | `8222` | Gestor de contraseñas |
| Actual Budget (LXC 103) | `5006` | Finanzas personales |
| Uptime Kuma (LXC 103) | `3001` | Monitorización de disponibilidad |

---

## Conceptos relacionados

- [Dirección IP / rango de red (notación CIDR)](./Conceptos.md#dirección-ip--rango-de-red-notación-cidr)
- [DHCP](./Conceptos.md#dhcp)
- [Servidor DNS](./Conceptos.md#servidor-dns)
- [VPN](./Conceptos.md#vpn)
- [SSH (Secure Shell)](./Conceptos.md#ssh-secure-shell)
