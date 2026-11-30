# Salud en Casa

Primer prototipo web del piloto de anemia infantil. Abre `index.html` en un navegador. Si prefieres servirlo por HTTP, ejecuta `python3 -m http.server 8000` desde la raíz y abre `http://localhost:8000`.

## Flujo de demostración

1. En **Apoderado**, elige un paciente ficticio y la fecha de hoy.
2. Guarda un reporte e identifícalo en el historial.
3. En **Equipo de salud**, filtra por paciente y marca el reporte como revisado.
4. Regresa a la vista del apoderado para ver el estado. Recarga la página para comprobar la persistencia.

El registro admite un reporte por paciente y fecha. Las dos vistas comparten el almacenamiento local del navegador. Los botones que cambian de rol son controles de demostración. Usa exclusivamente datos ficticios.

El siguiente incremento requiere una API, autenticación y permisos por relación asistencial, persistencia en PostgreSQL y auditoría de registros y revisiones. El documento maestro también contempla una aplicación móvil, alertas y validación clínica.

## GitHub

Crea un repositorio vacío en tu cuenta. Desde esta carpeta, sustituye `TU_USUARIO` en estos comandos:

```bash
git remote add origin https://github.com/TU_USUARIO/salud-en-casa.git
git push -u origin main
```

Para abrir el prototipo desde un enlace, puedes activar GitHub Pages si tu repositorio y tu plan lo permiten. En **Settings → Pages**, elige **Deploy from a branch**, selecciona **main** y **/(root)**, y guarda. GitHub mostrará la URL cuando termine el despliegue. Comprueba la visibilidad de Pages antes de activarlo.

El repositorio incluye la demo y su documentación. Las pruebas usan exclusivamente pacientes ficticios.
