# 4. Cuentas y validación

## Gestión de cuentas (GitHub)
Se usa una **organización** en GitHub (no una cuenta personal) con equipos y roles
de permiso mínimo, para no concentrar el control en una sola persona.

| Rol | Permisos |
|-----|----------|
| Owner | Administra la organización, miembros y facturación. |
| Maintainer / Write | Sube código y publica los releases. |
| Read | Solo consulta y descarga (ej. el repartidor que instala la app interna). |

Costos: **GitHub Free** cubre repos públicos y privados con releases y Actions;
**GitHub Team** (de pago) da más control de accesos y minutos de CI/CD.

## Validación previa a publicar un release (checklist)
- [ ] La app compila y el APK se firma sin errores.
- [ ] Permisos justificados y política de privacidad disponible.
- [ ] Pruebas de compatibilidad en varios dispositivos y versiones.
- [ ] Diseño adaptativo y rendimiento aceptable.
- [ ] El APK se instala correctamente desde el enlace del release.
- [ ] El release tiene la etiqueta de versión y el archivo correcto adjunto.
