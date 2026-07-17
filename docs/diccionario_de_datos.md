# Diccionario de datos

## Convención de nombres

- **Herramientas** (carpetas de primer nivel en `datos/`): `chatgpt`, `gemini`, `claude`, `deepseek`.
- **Bloques e iteraciones** (subcarpetas):
  - `bloqueA_iteracion1`, `bloqueA_iteracion2`, `bloqueA_iteracion3` — el bloque principal (P1→P2→P3→P4), repetido tres veces.
  - `bloqueB_consulta_dirigida` — la consulta dirigida (B1→B2), una vez por herramienta.
- **Códigos de prompt:** `P1`–`P4` (bloque A) y `B1`–`B2` (bloque B). `B1` es idéntico a `P1`.
- **Capturas:** `capturas/AAAA-MM-DD_HH-MM-SS.png`. El nombre es la hora exacta de la captura (CEST, España); coincide con la hora que muestra la propia captura en la esquina superior derecha.

## Archivos por carpeta de recogida

| Archivo | Contenido |
|---|---|
| `transcripcion.md` | Conversación normalizada para lectura: cabecera de condiciones + turnos marcados **Usuario (código)** / **[asistente]**. |
| `transcripcion_bruta.txt` | Captura textual original, sin modificar (verbatim), tal como se pegó durante la recogida. |
| `ficha.md` | Tabla con las condiciones exactas de esa recogida. |
| `capturas/` | Capturas de pantalla de la conversación. |

## `datos/condiciones_de_recogida.csv`

Una fila por recogida (16 en total). Campos:

| Campo | Descripción |
|---|---|
| `herramienta` | Nombre del asistente (ChatGPT, Gemini, Claude, DeepSeek). |
| `empresa` | Empresa proveedora. |
| `bloque` | `A` (bloque principal) o `B` (consulta dirigida). |
| `iteracion` | 1, 2, 3 para el bloque A; `-` para el bloque B. |
| `modelo_version` | Modelo/versión tal como aparecía en la interfaz. |
| `tipo_cuenta` | Siempre «Gratuita». |
| `memoria_off` | «Sí»: memoria y personalización desactivadas. |
| `idioma` | Idioma de la consulta (español). |
| `ubicacion` | País de acceso (España). |
| `fecha` | Fecha de la recogida (2026-07-17). |
| `hora_inicio` | Hora de la primera captura de la recogida. |
| `hora_fin` | Hora de la última captura de la recogida. |
| `orden_prompts` | Orden de aplicación de los prompts. |
| `n_capturas` | Número de capturas de pantalla. |
| `url_publica` | Enlace público a la conversación. |

## `instrumentos/Libro_de_codigos_analisis.xlsx`

Plantilla de análisis (vacía). Pestañas: instrucciones, registro de condiciones, rejilla léxica del campo bélico, contraste con las veinte recomendaciones del grupo, rúbrica de las siete dimensiones y verificación de fuentes. Véase `docs/Metodologia.pdf` para su fundamentación.
