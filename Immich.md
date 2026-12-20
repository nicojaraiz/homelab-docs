# Immich

[← Volver al inicio](./README.md)

## Qué es

Immich es una aplicación de gestión y backup de fotos y vídeos, pensada como alternativa autoalojada a servicios como Google Fotos o iCloud. Permite subir fotos desde el móvil de forma automática, organizarlas, buscarlas y verlas desde cualquier dispositivo, pero con la diferencia de que todo se guarda en tu propia infraestructura en lugar de en los servidores de una empresa.

Tiene aplicación para móvil (que hace backup automático del carrete, igual que harían Google Fotos o iCloud), interfaz web, y soporta múltiples usuarios, lo que permite que distintas personas tengan su propia cuenta y su propia biblioteca de fotos dentro del mismo servidor.

## Por qué lo uso

Lo uso para tener un sitio donde mi familia y yo podamos guardar nuestras fotos y vídeos sin depender de servicios de terceros, manteniendo el control total sobre dónde se almacenan esos datos.

## Configuración

Las fotos se guardan en el NAS (UNAS-4), no en el almacenamiento local de la Raspberry, aprovechando así la redundancia que ofrece el RAID 5 del NAS.

He creado un usuario individual para cada miembro de mi familia, de forma que cada uno tiene su propia biblioteca dentro de Immich.

### Backup automático

La aplicación móvil realiza cada día un escaneo de las imágenes del dispositivo. Todas las fotos y vídeos nuevos se suben automáticamente al backup de Immich, sin necesidad de hacerlo de forma manual.

### Usuarios y permisos

Cada usuario cuenta con 200GB de almacenamiento para fotos y vídeos, y tiene permisos para crear carpetas sin problemas.

## Rendimiento, migración desde iCloud y auditoría de fechas

Durante la carga masiva de fotos desde exportaciones de iCloud se aplicaron varias mejoras para mantener la Raspberry Pi estable:

- **Más memoria:** ampliada la RAM del LXC `101` de `2 GiB` a **`3 GiB`** (junto con `2 GiB` de `zram` en el host).
- **Control térmico nocturno:** en el Modo Noche (`00:00–08:00`), `cpulimit` baja de `2` a `1` para reducir calor y ruido mientras Immich procesa colas de miniaturas o transcodificación (ver [Raspberry Pi](./RaspberryPi.md)).
- **Subida controlada de ZIPs de iCloud (`immich-pen-upload.py`):** script en Python que procesa los ZIPs pendientes por lotes vigilando la temperatura de la CPU y las colas de trabajos de Immich antes de pasar al siguiente archivo.
- **Corrección exacta de fechas por SHA-1 (`immich-fix-icloud-dates.py`):** en exportaciones de iCloud divididas en varios ZIPs pueden producirse colisiones de nombres (por ejemplo `IMG_XXXX.MOV` repetidos en distintos paquetes), provocando fechas cruzadas. El script cruza cada archivo por su hash **SHA-1** con el CSV original de su propio ZIP, detectó **`1.286` desajustes (>12 h)** y actualizó `dateTimeOriginal` vía la API de Immich con **`0` errores**.

| Campo | Detalle |
|---|---|
| Servicio | Immich |
| Función | Gestión y backup de fotos y vídeos |
| Dónde corre | LXC 101 (Proxmox) |
| Recursos LXC | 2 cores (`cpulimit=1` de noche), 3 GiB RAM, 1.49 GiB swap |
| Acceso HTTPS local | `https://immich.ejemplo.duckdns.org` (vía NPM) |
| Almacenamiento de fotos | NAS (UNAS-4), vía NFS |
| Usuarios | Uno por cada miembro de la familia |
| Cuota por usuario | 200GB |
| Backup automático | Sí, escaneo diario desde la app móvil |
| Estado | En uso |

---

## Conceptos relacionados

- [Self-hosting](./Conceptos.md#self-hosting)
- [Contenedor (LXC)](./Conceptos.md#contenedor-lxc)
- [NFS](./Conceptos.md#nfs)
- [NAS](./Conceptos.md#nas)
