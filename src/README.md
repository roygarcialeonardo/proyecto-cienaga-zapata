# Ciénaga de Zapata 2026-2030 · Portal informativo

Sitio de una sola página con la Estrategia de Desarrollo Municipal de la
Ciénaga de Zapata (Matanzas, Cuba) 2026-2030, construido a partir del
documento oficial `.docx` (texto extraído a `scratch/doc.txt`).

## Estructura

- `main.pjs` — solo `$meta` (título, descripción, tags) + datos base del territorio.
- `index.html` — todo el portal (estilos + HTML + JS, Chart.js por CDN).
- `src/img/` — activos que se publican con el generador:
  - `hero-humedal.jpg`, `flamencos.jpg`, `cocodrilo.jpg`, `playa-giron.jpg`
    (generados con IA para el portal).
  - `doc-0.jpg` … `doc-11.jpg` — láminas extraídas del documento oficial
    (portada, mapas, radares, cronograma). Se muestran en "Galería" con
    rótulos genéricos porque el orden de los `media/` del docx no es fiable.

## Secciones

Hero con partículas (cocuyos) → marquee → Territorio (contadores + tabs de
Consejos Populares) → Historia (timeline) → Biodiversidad → DAFO por tabs →
6 líneas estratégicas (acordeón con metas corto/mediano/largo) → **tablas
dinámicas** (buscar, filtrar por chips, ordenar por columna, exportar CSV) →
**gráficas Chart.js** (radar verdeazul con toggle por poblado, doughnut DAFO,
barras de metas, Gantt de ruta 24 meses) → Gobernanza → Galerías → Firmas.

## Datos

Poblados del radar (Playa Girón, La Ceiba, Guasa, Cayo Ramona) con 8
indicadores síntesis 1-5, derivados cualitativamente del anexo verdeazul del
documento. Metas y proyectos transcritos de las 6 políticas locales.
