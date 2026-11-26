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
6 líneas estratégicas (acordeón con metas corto/mediano/largo) →
**Poblados** (radar 0-10 + DAFO unificados por poblado y por año, edición con
clave) → **tablas dinámicas** (buscar, filtrar por chips, ordenar por columna,
exportar CSV) → **gráficas Chart.js** (radar verdeazul con toggle por poblado,
doughnut DAFO, barras de metas, Gantt de ruta 24 meses) → Gobernanza →
Galerías → Firmas → **Aliados** (25 logos en tarjetas blancas pequeñas).

## Aliados

- Sección final `11 · Aliados e instituciones` con los 25 logos extraídos
  de la imagen compuesta (`src/img/aliados/*.png`): recorte al ras, fondo
  transparente (solo el blanco exterior) y reescalado 3x para nitidez.
- Tarjetas blancas pequeñas (logo a 44 px de alto) en cuadrícula fluida
  de ~7 columnas en escritorio. Se mantiene la tarjeta blanca porque varios
  logos tienen texto oscuro ilegible sobre el fondo oscuro del sitio.
  Compatible con el modo edición global (clic en un logo para reemplazarlo).

## Poblados (nuevo)

- 4 fichas unificadas con el mismo formato y colores: Playa Girón (25
  indicadores, DAFO 9/3/6/1), La Ceiba (25, 6/2/5/1), Guasasa (24, 8/4/7/3),
  Cayo Ramona (23, 10/3/4/5).
- Colores únicos: Económico #fb923c · Gobernanza #22d3ee · Social #f472b6 ·
  Ambiental #34d399 · DAFO D #f87171, A #fbbf24, F #34d399, O #22d3ee.
- Pestañas idénticas por poblado: Vista completa / Radar / DAFO. Años
  2026-2030: solo 2026 trae datos; 2027-2030 empiezan vacíos y se crean con
  "Copiar base 2026" o "Empezar vacío".
- Edición protegida con usuario + contraseña (`ADMIN` en index.html;
  por defecto `admin` / `cienaga2026`, sesión por pestaña). Sin sesión:
  modo lectura.
- Guardado en `localStorage` (`cz_poblados_v1`), por navegador. Exportar
  reporte `.txt` e importar/exportar `.json` por poblado.

## Edición global del sitio

- Botón **✏️ Editar** arriba a la derecha (en la barra de navegación).
  Pide usuario + contraseña (`ADMIN` en index.html; por defecto
  `admin` / `cienaga2026`, sesión por pestaña) y activa el modo edición
  en **toda la página**, incluida la sección Poblados.
- Con la sesión iniciada: los títulos, párrafos, tarjetas, timeline, citas
  y pies quedan editables (clic y escribe, guardado automático), excepto
  las secciones de Poblados (tiene su propio editor) y Gráficas modernas,
  que quedan como estaban;
  clic en cualquier imagen (incluido el fondo del hero con "🖼️ Cambiar
  fondo") para reemplazarla (máx. 2.5 MB por imagen).
- Botón **＋ Añadir bloque** bajo cada cuadrícula, timeline, galería, fila
  de píldoras, cronograma, insignias y tarjetas del hero: duplica un bloque
  que luego editas; los bloques añadidos traen ✕ para eliminarlos.
- **Tablas de metas y proyectos**: en modo edición las celdas se editan
  directo, hay columna ✕ para borrar filas, botón ＋ Añadir y el estado del
  proyecto se cambia tocándolo. Todo persiste (`cz_tablas_v1`).
- **Líneas estratégicas**: botón ＋ Añadir línea y ✕ por línea
  (`cz_lineas_v1`). **DAFO municipal**: formulario para añadir factores por
  cuadrante y ✕ por factor (`cz_dafo_v1`).
- Barra flotante abajo a la derecha con **↺ Restablecer** (borra todos los
  cambios) y **Salir**. Todo se guarda en `localStorage` (`cz_site_edits_v1`),
  por navegador.

## Datos

Poblados del radar (Playa Girón, La Ceiba, Guasa, Cayo Ramona) con 8
indicadores síntesis 1-5, derivados cualitativamente del anexo verdeazul del
documento. Metas y proyectos transcritos de las 6 políticas locales.
