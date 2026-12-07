# 2. Plataforma y canales de distribución

La distribución **no se hace por tiendas** (Google Play / App Store), sino por
**GitHub Releases**: se publica el APK ligado a una versión del repositorio y se
descarga por un enlace directo.

## Plataforma: GitHub Releases
- Gratuita y ligada al control de versiones.
- Permite repositorios **públicos** (app Cliente) y **privados** (app Conductor).
- Cada versión queda con su etiqueta (tag) y su changelog.

### Requisitos
- Cuenta/organización en GitHub y un repositorio por app.
- El APK firmado listo para adjuntar al release.
- Una etiqueta de versión (por ejemplo `v1.0`).

## Canales por aplicación
| App | Repositorio | Canal | Visibilidad |
|-----|-------------|-------|-------------|
| LogiRuta Cliente | público | GitHub Releases (APK) + TestFlight (iOS) | Pública |
| LogiRuta Conductor | privado | GitHub Releases (APK) / Firebase App Distribution | Interna |

## Consideraciones
- En Android el usuario debe permitir "orígenes desconocidos" para instalar el APK.
- En iOS no se instala el IPA desde un enlace web; se usa TestFlight.
