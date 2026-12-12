# Resultados de pruebas de VitaLazo 2.0

## Comprobaciones realizadas

- Sintaxis de `script.js` y `privacy.js`: aprobada con Node.js.
- HTML de inicio, privacidad y 404: enlaces y recursos internos existentes, anclas válidas, un `main` y un `h1` por página, IDs únicos, títulos, meta descriptions, asociación de etiquetas y atributos alt: aprobados por inspección automatizada.
- Sitemap XML: parseo correcto.
- Chromium/Playwright con HTML y scripts cargados directamente, almacenamiento simulado en memoria: formulario de seguimiento (campo obligatorio, fecha futura, guardado válido, duplicado), filtro y revisión profesional, formulario de recordatorios (campo obligatorio, guardado, duplicado, eliminación), consentimiento de analítica (rechazo, aceptación, revocación), eliminación y cancelación de datos: aprobados.
- Chromium/Playwright: sin desbordamiento horizontal en 320, 390, 768 y 1440 px; sin excepciones JS durante los escenarios ejecutados.

## Pendiente de verificar tras publicar

El navegador del entorno bloqueó la navegación HTTP/HTTPS de prueba. Las pruebas anteriores no equivalen a un test completo del sitio servido, ni verifican persistencia real tras recargar, migración de datos existentes, errores de almacenamiento real, navegación del 404 con estado HTTP, funcionamiento en otros navegadores o auditoría WCAG completa. Verificar además HTTPS, indexación, robots del dominio raíz y vista previa social. La analítica centralizada no forma parte de este prototipo.
