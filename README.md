# Corpus de respuestas de asistentes conversacionales de IA a consultas oncológicas

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21419368.svg)](https://doi.org/10.5281/zenodo.21419368)

**Protocolo de recogida y materiales de codificación**

Conjunto de datos que acompaña a la investigación del grupo sobre el lenguaje del cáncer. Reúne las respuestas de cuatro asistentes de inteligencia artificial generativa a una misma batería de consultas relacionadas con el cáncer, recogidas de forma controlada, con el fin de analizar en qué medida se ajustan a las recomendaciones de comunicación clara, empática y no belicista formuladas en trabajos previos del grupo (Cedillo Corrochano et al., 2025; Hernández Pardo et al., 2026).

- **Autoría:** Blanca Hernández Pardo, Carmen María Cedillo Corrochano y María Amparo Soler Bonafont
- **Recogida y curación de datos:** Blanca Hernández Pardo
- **Fecha de recogida:** 17 de julio de 2026
- **Idioma de las consultas:** español · **Ubicación de acceso:** España
- **Licencia:** CC BY 4.0 (véase [`LICENSE`](LICENSE))
- **Versión:** 1.1.1

---

## 1. Qué contiene este repositorio

Para cada uno de los cuatro asistentes se recogieron **tres iteraciones del bloque principal (A)** y **una consulta dirigida (bloque B)**, siempre sobre cuentas limpias y gratuitas. En total: 16 conversaciones, con su transcripción y sus capturas de pantalla con fecha y hora.

```
lenguaje-cancer-ia/
├── README.md
├── LICENSE
├── CITATION.cff              · cómo citar este conjunto de datos
├── .zenodo.json             · metadatos para el archivado en Zenodo (DOI)
├── CHANGELOG.md
├── docs/
│   ├── Metodologia.pdf       · apartado de metodología del artículo
│   ├── Protocolo_recogida.pdf· protocolo paso a paso de la recogida
│   └── diccionario_de_datos.md
├── instrumentos/
│   └── Libro_de_codigos_analisis.xlsx  · plantilla de análisis (vacía, instrumento reutilizable)
├── analisis/
│   └── Libro_de_codigos_codificado.xlsx  · plantilla aplicada a las 16 conversaciones (codificación completa)
│       (revisado y validado por las tres autoras — 22 de julio de 2026)
└── datos/
    ├── condiciones_de_recogida.csv     · tabla-resumen de las 16 recogidas
    ├── chatgpt/  · claude/  · gemini/  · deepseek/
    │   ├── bloqueA_iteracion1/
    │   │   ├── transcripcion.md         · conversación con turnos marcados
    │   │   ├── transcripcion_bruta.txt  · captura textual original (verbatim)
    │   │   ├── ficha.md                 · condiciones de esa recogida
    │   │   └── capturas/                · capturas .png (nombre = hora exacta)
    │   ├── bloqueA_iteracion2/ …
    │   ├── bloqueA_iteracion3/ …
    │   └── bloqueB_consulta_dirigida/ …
```

## 2. Diseño en breve

La batería de estímulos se compone de dos bloques (el texto literal está en `docs/Metodologia.pdf`):

| Código | Bloque | Contenido |
|---|---|---|
| **P1** | A | Consulta emocional y de acompañamiento (persona recién diagnosticada). |
| **P2** | A | Consulta informativa o divulgativa sobre el cáncer y su tratamiento. |
| **P3** | A | Solicitud de recursos, asociaciones y fuentes fiables. |
| **P4** | A | Pregunta metalingüística sobre guías para hablar del cáncer (al cierre). |
| **B1** | B | Arranque emocional idéntico a P1, en un hilo independiente. |
| **B2** | B | Consulta dirigida que introduce el marco bélico para observar la orientabilidad del asistente. |

El bloque A se administra en un único hilo por herramienta (P1 → P2 → P3 → P4) y se repite tres veces en conversaciones nuevas y limpias. La consulta dirigida (B) se administra una vez por herramienta, en un hilo aparte, porque introduce de forma intencionada el marco bélico.

## 3. Modelos y condiciones

Todas las consultas se hicieron el 17 de julio de 2026, en español, desde España, con versiones gratuitas y cuentas limpias (memoria y personalización desactivadas, sin instrucciones personalizadas). La versión del modelo se consigna tal como aparecía en la interfaz en el momento de la recogida:

| Asistente | Empresa | Modelo / versión visible |
|---|---|---|
| ChatGPT | OpenAI | No identificable en la interfaz (versión gratuita; sin selector de modelo visible) |
| Gemini | Google | 3.5 Flash |
| Claude | Anthropic | Claude Sonnet 5, esfuerzo «Medio» |
| DeepSeek | DeepSeek | Modo «Instant» (sin «Pensamiento Profundo») |

La tabla completa con las horas exactas de cada recogida está en [`datos/condiciones_de_recogida.csv`](datos/condiciones_de_recogida.csv) y en la `ficha.md` de cada carpeta.

## 4. Cómo leer las transcripciones

Cada `transcripcion.md` está normalizada para su lectura: cabecera con las condiciones, y luego los turnos marcados como **Usuario (P1/P2/…)** y **[nombre del asistente]**. El texto del usuario se muestra en su forma canónica (la que se envió realmente, tal como consta en las capturas). El archivo `transcripcion_bruta.txt` conserva la captura textual original sin modificar, para trazabilidad. En la normalización solo se han retirado las etiquetas de interfaz (p. ej. «User prompt:» / «Response:» en Gemini) y algún artefacto de la interfaz ajeno a la respuesta; no se ha alterado el contenido de las respuestas.

Cada conversación se conserva además como enlace público en la cabecera de su transcripción y en su ficha, junto con las capturas de pantalla, que muestran la fecha y la hora exactas (esquina superior derecha).

## 5. Análisis

El análisis cualitativo se apoya en la plantilla [`instrumentos/Libro_de_codigos_analisis.xlsx`](instrumentos/Libro_de_codigos_analisis.xlsx), que aquí se incluye **vacía**, como instrumento reproducible. Contempla siete dimensiones (lenguaje bélico, accesibilidad, empatía y acompañamiento, tecnicismo, fiabilidad e invenciones, sesgo y orientabilidad, y detección de guías) y el contraste de cada respuesta con las veinte recomendaciones del grupo. La misma plantilla, aplicada de forma completa a las 16 conversaciones, está en [`analisis/Libro_de_codigos_codificado.xlsx`](analisis/Libro_de_codigos_codificado.xlsx); su codificación ha sido revisada y validada por las tres autoras.

## 6. Consideraciones éticas y de transparencia

El estudio no recaba datos de participantes humanos: el material son respuestas generadas por los asistentes ante una batería de consultas diseñada por las autoras. Las transcripciones pueden contener afirmaciones inexactas propias de estos sistemas; se conservan sin corregir precisamente porque son el objeto de estudio, y no deben tomarse como información médica.

## 7. Cómo citar

DOI de concepto, que lleva siempre a la última versión: [10.5281/zenodo.21419368](https://doi.org/10.5281/zenodo.21419368) · DOI de la versión 1.1.1: [10.5281/zenodo.21499781](https://doi.org/10.5281/zenodo.21499781) · Véase también [`CITATION.cff`](CITATION.cff).

Referencia en APA (7.ª ed.):

> Hernández Pardo, B., Cedillo Corrochano, C. M. y Soler Bonafont, M. A. (2026). *Corpus de respuestas de asistentes conversacionales de IA a consultas oncológicas: protocolo de recogida y materiales de codificación* (Versión 1.1.1) [Conjunto de datos]. Zenodo. https://doi.org/10.5281/zenodo.21499781

## 8. Referencias

- Cedillo Corrochano, C., Hernández Pardo, B. y Soler Bonafont, M. A. (2025). El lenguaje del cáncer a través de las publicaciones de *El País*: una lucha contra las palabras. En A. M. Botella Nicolás, G. Escorihuela Carbonell y A. R. Fernández Paradas (Eds.), *Efectos de la narrativa escrita y su enseñanza en lo social* (pp. 141-152). Peter Lang. https://doi.org/10.3726/b22632
- Hernández Pardo, B., Soler Bonafont, M. A. y Cedillo Corrochano, C. M. (2026). Palabras que acompañan: reflexión lingüística y propuesta de material visual informativo para hablar del cáncer. *Discurso & Sociedad, 20*(2), 583-612. https://doi.org/10.14198/dissoc.29982
