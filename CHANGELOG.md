# Changelog

Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/). Versiones según [SemVer](https://semver.org/lang/es/).

## [Sin publicar]

### Añadido
- **Agentes IA** (categoría "Agentic Browsing" de PageSpeed / Lighthouse 13.3+, experimental):
  - Se pide a la API junto con las otras 4 categorías y se muestra como aprobados/total ("4/6"), igual que PageSpeed. Internamente se guarda el % aprobado para ordenar, colorear y graficar.
  - Revisiones: árbol de accesibilidad para agentes, `llms.txt`, manifiesto ARD (`/.well-known/ard.json`), esquemas WebMCP y CLS. Los formularios sin anotaciones WebMCP se muestran como aviso (no cuentan).
  - Columna en la tabla, pestaña en el detalle, tarjeta en el Resumen, filtro en Problemas globales, columna en el Excel y sección en el skill, con correcciones en español.
  - No entra en el puntaje general, que sigue siendo el promedio de las 4 categorías de Lighthouse.
  - Los análisis guardados antes de este cambio muestran "—" en Agentes IA hasta que se vuelvan a analizar.

## [1.0.0] - 2026-10-03

Primera versión.

### Añadido
- **Análisis:**
  - Todas las páginas de un sitio con la API oficial de Google PageSpeed Insights v5, en mobile y desktop, con las 4 categorías.
  - Entrada por URL (sitemap y `robots.txt`), por `.txt` o pegando la lista.
  - Muestreo de páginas repetitivas (misma plantilla): 3 por grupo cuando las URLs vienen del sitemap.
  - Cola en el navegador con concurrencia 4, reintentos, cancelar, continuar lo pendiente y reintentar una prueba.
- **Resultados:**
  - Pestañas Resumen, Problemas globales y Páginas, y panel de detalle por página.
  - Origen de cada archivo según su ruta: proyecto, plugin/caché, núcleo de WordPress o tercero.
  - Las URLs que responden con error HTTP (404/500) se reportan como error y no entran en los promedios.
- **Exportación:** Excel (Resultados, Resumen, Problemas globales, Recomendaciones y Errores) y skill de Claude Code (`.claude/skills/pagespeed-fixes/`) orientado a proyectos de código propio.
- **Persistencia:** el último análisis se guarda en IndexedDB.
- **Límite de peticiones** por IP configurable con variables de entorno (`RATE_LIMIT_*`), con `Retry-After`.
