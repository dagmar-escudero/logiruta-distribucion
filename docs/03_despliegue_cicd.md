# 3. Herramientas de despliegue (CI/CD con GitHub)

Con un equipo reducido conviene **automatizar** el despliegue.

## Herramientas
- **Android Studio + Gradle**: compila y empaqueta el APK.
- **keytool / apksigner**: crea el keystore y firma el APK.
- **GitHub Actions**: compila, firma y **crea el release** automáticamente.
- **GitHub Releases**: publica la versión y adjunta el APK para descargarlo.

## Proceso paso a paso
1. Definir la versión (versionCode y versionName) y subir el código a GitHub.
2. Compilar y firmar el APK.
3. Probar el APK generado.
4. Crear la etiqueta de versión (tag `v1.0`).
5. Publicar un GitHub Release con esa etiqueta y adjuntar el APK.
6. Compartir el enlace del release (público para Cliente, privado para Conductor).

## Automatización
Al crear una etiqueta `v*`, GitHub Actions compila, firma y crea el release con
el APK adjunto (ver `.github/workflows/deploy.yml`).

## Seguridad y control de versiones
- Las claves de firma se guardan como **secretos** del repositorio, no en el código.
- Cada versión queda como un **release** con su etiqueta, lo que permite volver a
  una versión anterior.
