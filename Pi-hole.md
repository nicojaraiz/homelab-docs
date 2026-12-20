# Pi-hole

[← Volver al inicio](./README.md)

## Qué es

Pi-hole es un servicio que actúa como filtro de publicidad y rastreadores para toda la red, en lugar de tener que instalar un bloqueador en cada dispositivo por separado. Funciona como un servidor DNS: cuando cualquier dispositivo de la red (móvil, ordenador, smart TV...) intenta cargar una página, esa petición pasa primero por Pi-hole, que comprueba si el dominio solicitado pertenece a una lista de anuncios, rastreadores o dominios maliciosos conocidos. Si es así, la bloquea antes de que llegue a cargarse.

La ventaja frente a un bloqueador de anuncios tradicional (como una extensión de navegador) es que protege **toda la red de una vez**: móviles, tablets, smart TVs, consolas... cualquier dispositivo conectado, sin tener que configurar nada en cada uno de ellos. Además, al bloquear estas peticiones antes de que se descarguen, también se reduce el tráfico de red.

## Por qué lo uso

Empecé a usarlo principalmente para no tener anuncios en casa y para aliviar bastante tráfico de red, al evitar que se carguen todos esos elementos de publicidad y rastreo de forma constante.

## Listas de bloqueo

Estuve unos meses usando la lista por defecto de Pi-hole, pero más adelante me pasé a una lista de la comunidad.

| Campo | Detalle |
|---|---|
| Lista | HaGeZi's Pro DNS Blocklist |
| Tipo | Adblock Plus (sintaxis AdBlock) |
| Qué bloquea | Anuncios, afiliados, rastreo, métricas, telemetría, phishing, malware, scam, contenido fake, cryptojacking, entre otros |
| Repositorio | https://github.com/hagezi/dns-blocklists |
| Entradas (a fecha de consulta) | 228.709 |

## DNS local y actualización a Pi-hole v6

Además de bloquear publicidad, ahora **Pi-hole v6** se encarga también de resolver mis **registros DNS locales** en `/etc/pihole/pihole.toml` (sección `dns.hosts`):

- Todos los subdominios internos `*.ejemplo.duckdns.org` (`vault`, `actual`, `kuma`, `immich`, `nextcloud`, `pihole`, `npm`, `proxmox`) apuntan a **`192.168.1.100`**, donde corre Nginx Proxy Manager.
- Esto me permite abrir cualquier servicio con **HTTPS válido de Let's Encrypt** dentro de la red local (ver [Red](./Red.md)), sin recordar puertos ni exponer nada a internet.
- El panel web de Pi-hole escucha en el puerto `8080` para dejar libres los puertos `80/443` a Nginx Proxy Manager.

> [!NOTE]
> **Doble función:** Pi-hole combina ahora el filtrado DNS de anuncios/rastreadores con la resolución de nombres locales del homelab para el proxy inverso.

## Resumen

| Campo | Detalle |
|---|---|
| Servicio | Pi-hole v6 |
| Función | Bloqueo de anuncios/rastreadores y resolución DNS local |
| Dónde corre | LXC 100 (`pinet`) en Proxmox |
| Configurado como DNS de la red | Sí |
| Registros locales (`dns.hosts`) | `*.ejemplo.duckdns.org` → `192.168.1.100` |
| Panel web interno | Puerto `8080` (proxy HTTPS en `https://pihole.ejemplo.duckdns.org/admin/`) |
| Lista de bloqueo activa | HaGeZi's Pro DNS Blocklist |
| Estado | En uso |

---

## Conceptos relacionados

- [Servidor DNS](./Conceptos.md#servidor-dns)
- [Contenedor (LXC)](./Conceptos.md#contenedor-lxc)
- [DHCP](./Conceptos.md#dhcp)
