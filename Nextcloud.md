# Nextcloud

[← Volver al inicio](./README.md)

## Qué es

Nextcloud es una plataforma de nube personal, pensada como alternativa autoalojada a servicios como Google Drive o Dropbox. Permite guardar archivos, sincronizarlos entre dispositivos y acceder a ellos desde cualquier lugar, pero almacenando todo en tu propia infraestructura. Además de archivos, Nextcloud funciona como un ecosistema ampliable mediante aplicaciones (plugins), que añaden funciones como notas, calendario, contactos, gestión de tareas y muchas más.

## Por qué lo uso

Mi misión con este servicio es reemplazar completamente a Google Drive. Es el servicio en el que estoy trabajando actualmente dentro del homelab.

Como servidor de ficheros ya funciona correctamente. Todavía tengo que darle un buen vistazo a todas las posibilidades que ofrece Nextcloud, ya que es una plataforma con muchísimas funciones más allá del simple almacenamiento de archivos.

## Estado actual

> [!NOTE]
> **Servicio en construcción:** Nextcloud sigue creciendo poco a poco. La parte de almacenamiento de ficheros y la automatización de documentación ya están operativas, pero quedan aplicaciones y usuarios familiares por añadir.

### Funciones activas

- **Almacenamiento de ficheros**: operativo, funcionando como servidor de archivos principal.
- **Notas**: plugin instalado para apuntar tareas y pendientes desde el móvil.
- **Separación privado / público para documentación:**
  - `/antigravity/`: documentación técnica interna, operativa, scripts y reportes semanales (privada; **nunca** se sube a GitHub).
  - `/github-docs/<repo>/`: documentación pública vigilada por **`docs-sync`** para publicarse automáticamente en GitHub mediante Pull Request (ver [Monitorización y automatización](./Automatizacion.md)).

### Mejoras de operación y seguridad

- **Tareas en segundo plano dedicadas:** añadido el contenedor `nextcloud-cron-1` y configurado `occ background:cron` para no depender de visitas web.
- **Secretos fuera del compose:** migradas las contraseñas literales de `docker-compose.yml` a un fichero `.env` protegido (`chmod 600`).
- **Acceso HTTPS vía proxy inverso:** configurados `trusted_domains` y `trusted_proxies` (`192.168.1.100`) para acceder tanto por `https://nextcloud.ejemplo.duckdns.org` (vía Nginx Proxy Manager) como por IP local en el puerto `8080`.

### Próximos pasos

- Crear un usuario individual para cada miembro de la familia, igual que en Immich.
- Explorar el resto de aplicaciones/plugins disponibles en el ecosistema Nextcloud.

| Campo | Detalle |
|---|---|
| Servicio | Nextcloud |
| Función | Nube personal de archivos (sustituto de Google Drive) |
| Dónde corre | LXC 102 (Proxmox) |
| Almacenamiento | NAS (UNAS-4), vía NFS |
| Tareas cron | Contenedor dedicado (`nextcloud-cron-1`, `background:cron`) |
| Seguridad | Credenciales en `.env` (`chmod 600`), `trusted_proxies` hacia NPM |
| Plugins instalados | Notas |
| Usuarios | Uno (yo), con previsión de añadir uno por miembro de la familia |
| Estado | En uso activo / en desarrollo |

---

## Conceptos relacionados

- [Self-hosting](./Conceptos.md#self-hosting)
- [Contenedor (LXC)](./Conceptos.md#contenedor-lxc)
- [NFS](./Conceptos.md#nfs)
- [NAS](./Conceptos.md#nas)
