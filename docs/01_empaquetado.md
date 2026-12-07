# 1. Tipo de empaquetado

Como la distribución se hará por **GitHub Releases** (descarga directa), el formato
principal es el **APK**, porque se instala directamente en el dispositivo.

| App | Plataforma | Formato | Herramienta |
|-----|-----------|---------|-------------|
| LogiRuta Cliente | Android | APK (.apk) | Android Studio + Gradle |
| LogiRuta Cliente | iOS | IPA (.ipa) | Xcode (se reparte por TestFlight) |
| LogiRuta Conductor | Android (interna) | APK (.apk) | Android Studio + Gradle |

## Justificación
- **APK**: es un archivo instalable; el usuario lo descarga del enlace del release
  y lo instala en su teléfono Android. Es el formato ideal para GitHub Releases.
- **IPA**: es el paquete de iOS; no se instala desde un enlace web, por eso la app
  de iOS se reparte con TestFlight.
- El APK de la app Conductor se publica en un **repositorio privado**, para que
  solo el personal con acceso pueda descargarlo.

Todos los paquetes se **firman digitalmente** (keystore en Android), lo que
garantiza que el archivo no fue modificado.
