# VitaLazo 2.0

Salud conectada para todas las etapas de la vida. Prototipo educativo de seguimiento domiciliario para personas, cuidadores y equipos de salud. Usa solo perfiles y actividades ficticios; no es una plataforma clínica ni un sistema de prescripción.

## Publicación en GitHub Pages

1. Conserva una copia del `index.html` anterior. Extrae el ZIP y sube **su contenido**, no la carpeta ZIP ni una carpeta que contenga todo, a la raíz de `castr-60/VitalLazo` en la rama `main`. Reemplaza `index.html` cuando corresponda. Conserva la carpeta `assets` y el archivo `.nojekyll` (puede estar oculto; no es indispensable para los archivos actuales).
2. En Settings → Pages, selecciona Deploy from a branch, `main` y `/ (root)`; guarda si es necesario.
3. Verifica Actions y el enlace que muestra Pages después de un despliegue exitoso. Activa Enforce HTTPS si está disponible.
4. URL prevista: https://castr-60.github.io/VitalLazo/ . Los enlaces y recursos están configurados para esa ruta exacta. Si cambia el repositorio o dominio, actualiza las rutas `/VitalLazo/`, las URL canónicas, Open Graph y el sitemap.
5. Comprueba una URL inexistente dentro de `/VitalLazo/` para confirmar el código HTTP 404 y su diseño. El robots.txt incluido se publica en `/VitalLazo/robots.txt`; los buscadores normalmente consultan `/robots.txt` en la raíz del dominio, que requiere configurar el sitio raíz o un dominio propio. Puedes enviar el sitemap directamente mediante Search Console, tras verificar la propiedad.

## Prueba local

Renombra la carpeta extraída a `VitalLazo`. Desde su carpeta superior ejecuta `python -m http.server 8000` y abre `http://localhost:8000/VitalLazo/`. Este servidor local no reproduce automáticamente el comportamiento 404 de GitHub Pages.

## Alcance y privacidad

- Registros y recordatorios se guardan en localStorage del navegador; los registros válidos de la primera versión se migran si existen. Los recordatorios no envían alertas ni notificaciones.
- La analítica es un contador local opcional, no un servicio centralizado; no envía datos. El banner explica el almacenamiento y permite aceptar, rechazar o retirar la preferencia. No se crean cookies propias.
- Las vistas de persona/cuidador y equipo de salud son simuladas; no implementan inicio de sesión, autorización, base de datos, sincronización ni cifrado en reposo. No introducir datos reales. Una versión clínica requiere un backend seguro, evaluación profesional y cumplimiento de privacidad aplicable.
- La ilustración visible está en WebP. La imagen para compartir es PNG por compatibilidad social; el favicon es SVG. No hay librerías externas ni scripts de terceros.
- Consulta PRUEBAS.md para resultados y límites de verificación. No se afirma certificación de accesibilidad, indexación ni publicación efectiva.
