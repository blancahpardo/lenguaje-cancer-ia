# Registro de cambios

Este proyecto sigue un versionado de tipo [Versionado Semántico](https://semver.org/lang/es/).

## [Sin publicar] — 2026-12-22
### Corregido
- README: la cita APA recoge el título vigente del conjunto de datos, la versión 1.1.1 y su DOI de versión; se añade el DOI de versión junto al de concepto.
- README: el apartado de análisis remite al libro de códigos codificado, publicado desde la v1.1.0.

## [1.1.1] — 2026-07-22
### Cambiado
- La codificación de `analisis/Libro_de_codigos_codificado.xlsx` queda **revisada y validada por las tres autoras** (Hernández Pardo, Cedillo Corrochano y Soler Bonafont). Se retira la advertencia de «primera pasada pendiente de validación» del README, la pestaña Léame del Excel y los metadatos.

## [1.1.0] — 2026-07-22
### Cambiado
- Título del repositorio y de los metadatos (README, CITATION.cff, .zenodo.json) diferenciado del título del artículo asociado, para que ambas salidas (artículo y conjunto de datos) se identifiquen como aportaciones distintas.
### Añadido
- `analisis/Libro_de_codigos_codificado.xlsx`: el libro de códigos con la codificación completa de las 16 conversaciones (lenguaje bélico, adherencia a las 20 recomendaciones, dimensiones de análisis y verificación de fuentes). Se mantiene `instrumentos/Libro_de_codigos_analisis.xlsx` vacío como instrumento reutilizable.
  **Nota:** primera pasada de codificación, pendiente de revisión y validación por las tres autoras.

## [1.0.0] — 2026-07-17
### Añadido
- Recogida inicial: 16 conversaciones (4 asistentes × 3 iteraciones del bloque A + 1 consulta dirigida).
- Transcripciones normalizadas (`transcripcion.md`) y verbatim (`transcripcion_bruta.txt`).
- Capturas de pantalla con fecha y hora, fichas de condiciones y tabla-resumen (`condiciones_de_recogida.csv`).
- Metodología, protocolo de recogida y plantilla de análisis (vacía).
