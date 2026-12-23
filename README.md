# Mabit PRO-GE · Descargas

Versiones oficiales de **Mabit PRO-GE**, el Sistema Profesional de Gestión Empresarial: ventas, compras, stock,
caja, RRHH, facturación electrónica SIFEN y tienda online.

Este repositorio solo publica las versiones listas para instalar. El código fuente no está acá.

## Descarga

| Archivo | Para qué sirve | Enlace |
|---|---|---|
| `instalar-mabit.cmd` | Instala, actualiza, publica en internet o desinstala Mabit en una PC con Windows, y permite tener más de un Mabit en la misma PC | <https://github.com/gabrielg13rojas/mabit-releases/releases/download/install/instalar-mabit.cmd> |

## Instalar en Windows

1. Instalá **Java 21** ([Eclipse Temurin](https://adoptium.net)) y **PostgreSQL**.
2. Descargá [`instalar-mabit.cmd`](https://github.com/gabrielg13rojas/mabit-releases/releases/download/install/instalar-mabit.cmd)
   y hacé doble clic (pide permiso de administrador).
3. Cargá los datos de la base: el instalador descarga la última versión, crea el servicio de Windows y abre
   Mabit en el navegador.

Mabit arranca solo con Windows. Cuando hay una versión nueva, avisa en la barra superior y se actualiza con un
clic; si la versión nueva no arranca, vuelve sola a la anterior.

## El menú del instalador

Con Mabit ya instalado, volvé a abrir `instalar-mabit.cmd` para:

- Actualizar.
- Cambiar credenciales: base de datos, Google Maps, `/dev-tools`, puerto y memoria.
- Reiniciar Mabit.
- Desinstalar (la base de datos no se toca).
- Publicar en internet.
- Instalar otra instancia.

## Publicar en internet

Elegí «Publicar en internet» en el menú. Instala Cloudflare Tunnel, te pide iniciar sesión en Cloudflare una sola vez (en
el navegador) y deja Mabit publicado con https en la dirección que elijas, como servicio de Windows y sin abrir puertos del
router. Hace falta un dominio en Cloudflare; sin dominio hay una prueba rápida temporal.

## Dos negocios en la misma PC

Cada **instancia** es un Mabit completo y separado: su base de datos, sus usuarios, su caja, su stock, su puerto, sus copias de
seguridad y su dirección en internet. Nada se mezcla.

1. Hacé una copia de seguridad de la base que ya está en uso.
2. Creá en PostgreSQL una base **vacía** para el otro negocio (pgAdmin › *Databases › Create*).
3. Abrí `instalar-mabit.cmd`, elegí «Instalar otra instancia» y escribí un nombre corto, por ejemplo `Peluqueria`.
4. Cargá los datos de esa base. El instalador propone un puerto libre (normalmente 12001) y deja un acceso en el escritorio.

La instalación que ya tenías sigue igual. Cada instancia se actualiza y se reinicia por su cuenta. Se recomiendan 12 GB de
memoria o más; con menos, la instancia nueva se instala con un límite de 1 GB.

## Versiones

Cada versión está en [Releases](../../releases), con sus notas de cambios.

## Soporte

- 🌐 [mabit.com.py](https://mabit.com.py)
- 💬 WhatsApp: [+595 986 709035](https://wa.me/595986709035)

© Gabriel González Rojas · Mabit
