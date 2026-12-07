# LogiRuta — Plataformas y canales de distribución (AVS.04.02.01)

Caso práctico de **LogiRuta**, empresa de logística de última milla con dos
aplicaciones móviles que requieren estrategias de distribución distintas:

- **LogiRuta Cliente** — app pública (Android e iOS) para rastrear paquetes,
  recibir notificaciones y programar entregas.
- **LogiRuta Conductor** — app interna para los repartidores (rutas, evidencias y
  ubicación en tiempo real). No debe ser pública.

La distribución se realiza con **GitHub Releases** (no por tiendas): el APK se
publica como archivo de una versión del repositorio y se descarga por un enlace
directo. La app Cliente va en un repositorio público y la app Conductor en uno
privado.

## Estructura del repositorio
```
LogiRuta/
├── docs/
│   ├── 01_empaquetado.md
│   ├── 02_plataformas_canales.md
│   ├── 03_despliegue_cicd.md
│   └── 04_cuentas_validacion.md
├── releases/
│   ├── LogiRuta-Cliente-v1.0.apk    (Android - publica)
│   ├── LogiRuta-Cliente-v1.0.ipa    (iOS - TestFlight)
│   ├── LogiRuta-Conductor-v1.0.apk  (Android - interna)
│   └── NOTAS_DE_VERSION.md
├── .github/workflows/deploy.yml     (CI/CD: crea el Release con el APK)
├── .gitignore
└── README.md
```

## Distribución con GitHub Releases
1. Se crea una etiqueta de versión (tag `v1.0`).
2. Se publica un **Release** con esa etiqueta.
3. Se adjunta el APK como archivo de la versión.
4. Se comparte el enlace del release (público o privado según la app).

## Control de versiones
El proyecto se gestiona con **Git** en **GitHub**. Cada avance queda en un commit
y cada versión distribuida queda como un **release** con su etiqueta, lo que
permite un historial y regresar a una versión anterior. Las claves se manejan
como secretos del repositorio, no en el código.
