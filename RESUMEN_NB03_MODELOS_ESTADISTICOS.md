# Actualización de la tesis con los modelos estadísticos (NB03)

Este documento resume la ronda de actualización de `main.tex` con la ejecución de NB03 del 8 de diciembre de 2026. El procedimiento es el de `docs/plans/thesis-update.md` del repositorio `CFO_Copilot` (paso 11 de `docs/plans/nb03-statistical-models.md`), cuya bitácora de rondas registra la misma lista de cambios. Las explicaciones completas de cada resultado están en `docs/notes/nb03-results-and-model-comparison.md`.

Casi todo está en el commit `53e3a4f` del repositorio de la tesis (9 de diciembre de 2026). Quedan sin commitear este resumen y, en `main.tex`, las dos fechas de estado de StatsForecast, que pasan del 8 al 9 de diciembre tras volver a consultar GitHub.

## 1. Qué se ejecutó

No es una ronda de datos: NB03 usa el mismo congelamiento del 30 de octubre (`thesis_2026-10-30`), así que ningún número de NB00, NB01, NB01b o NB02 cambia.

| Dato | Valor |
|---|---|
| Ejecución | `run-d1f95425707e453584aaae0c96ce01d0`, terminada el 8 de diciembre de 2026 |
| Código | `CFO_Copilot` en el commit `f6280f8`, arnés `nb02-v1.1.0` sin cambios |
| Modelos | ETS, Theta, ARIMA automático, SARIMAX y dos modelos de control (SARIMAX de orden univariado, ARIMA de orden congelado) |
| Registros | 1 651 968 (por modelo: 45 888 del Protocolo A y 229 440 del Protocolo B) |
| Reproducibilidad (A4) | dos ejecuciones completas, registros idénticos valor a valor; los de las referencias de NB02 no cambiaron (A7) |
| Duración | unas 3 h 45 min por ejecución; el ARIMA automático, 80 min; el ETS, 12; el Theta, 8 |
| W&B | ocho corridas `nb03-statistical-{variable}-{A,B}`, del 8 de diciembre entre las 02:47 y las 02:56 |

## 2. Qué cambió en `main.tex`

**Diseño experimental**
- Tabla de notebooks: NB03 lista ETS, Theta, ARIMA/SARIMA automático y SARIMAX (faltaba el Theta).
- El criterio de salida de NB03 admite una razón documentada en lugar de la victoria.

**Contribuciones y trabajos presentados**
- *Contribuciones principales*: un párrafo nuevo sobre los dos defectos de StatsForecast 2.1.1. El del ARIMA automático con ventanas de 12 trimestres no estaba informado: lo informaste vos (issue #1371) y la corrección la propuso otro colaborador (PR #1372, en revisión). El del control de estacionariedad de CSS-ML ya estaba corregido en la rama principal por otro colaborador (PR #1212): la tesis solo identifica su causa en estos datos, mide su efecto y lo evita. Ninguna corrección está publicada todavía.
- *Trabajos presentados*: el issue #1371, abierto, con la corrección en revisión.
- El texto fecha ambos estados ("al 9 de diciembre de 2026"), porque pueden cambiar antes de la defensa.

**Metodología**
- Dos correcciones de afirmaciones que NB03 volvió falsas: los modelos estadísticos no predicen un cambio transformado (ajustan el logaritmo de los ingresos y los niveles de las variables con signo), y sí eligen su especificación, dentro de la muestra, por el AICc.
- Sección nueva, *Modelos estadísticos (NB03)*:
  - un modelo por empresa, en la escala del error, y los huecos completados por interpolación solo para ajustar;
  - los cuatro modelos y por qué pronostican de forma iterada y no directa;
  - el SARIMAX: las tres variables macroeconómicas, el rezago h que evita usar el futuro, y el orden elegido una vez hasta 2017-Q4;
  - los dos modelos de control, agregados para aislar lo que aportan las variables, sin reemplazar al SARIMAX registrado;
  - los desvíos de StatsForecast: una diferencia como máximo con H = 12, reestimación por máxima verosimilitud, y el límite del AICc en ventanas cortas;
  - pronósticos faltantes, historia mínima viable y criterio de salida.

**Resultados, sección NB03**
- La sección ya estaba escrita en el árbol de trabajo cuando la ronda llegó a este paso (tus ediciones). Se verificó contra los registros y se cambiaron tres líneas: la oración sobre las unidades (las tablas en la escala común × 100, el texto en la escala común, como en NB02) y el espaciado de dos tablas que desbordaban el margen.

**Otros**
- Siglas nuevas: AICc, CSS, ETS y SARIMAX.

## 3. Bibliografía y figuras

- `references.bib`, nueve entradas:
  - fuentes de los modelos: `garza2022statsforecast`, `hyndman2008automatic`, `hyndman2002state`, `assimakopoulos2000theta`, `fiorucci2016models` y `marcellino2006comparison`, verificadas en los registros de las revistas. El DOI de `hyndman2002state` se construyó a partir de su identificador de ScienceDirect: conviene abrirlo una vez en doi.org.
  - trabajo con StatsForecast: `heis2026issue1371`, `beehtrix2026pr1372` y `morales2026pr1212`, con los títulos tal como figuran en GitHub.
- `figuras/nb03/`: `nb03_mae_por_sector_ingresos.png` y `nb03_error_por_historia_ingresos.png`, idénticas byte a byte a las imágenes de W&B de esta ejecución (corridas `zj2t33zy` y `dlezywiz`).

## 4. Verificación

- Compilación con `latexmk`: 114 páginas, sin referencias ni citas indefinidas; los tres cuadros desbordados son las URL de la bibliografía, como antes.
- Recalculado desde los registros y los modelos guardados, y coincidente con el texto:
  - los MAE agregados;
  - la tabla de órdenes elegidos y los órdenes de General Electric;
  - un mismo orden en los cuatro horizontes;
  - "el ETS o el Theta tienen el menor error en 7 de 9 sectores";
  - los MAE del Protocolo B citados;
  - el ancho de los intervalos del 80 %.
- Estado de GitHub leído el 9 de diciembre de 2026: issue #1371 y PR #1372 abiertos; última versión publicada, 2.1.1 (16 de julio de 2026).

## 5. Qué implica para el modelado

- El ETS es el modelo estadístico que pasa a NB08; el Theta y el ARIMA automático no se distinguen de él en la mayoría de las variables.
- NB04 a NB08 siguen frente a las mismas referencias: el ingenuo estacional con crecimiento en los ingresos a corto plazo, y el ingenuo estacional a un año, que ningún modelo estadístico superó.
- Con estas tres variables, los datos macroeconómicos no mejoran a un ARIMA univariado. Que un modelo directo pronostique mejor a un año es la pregunta de NB04.
- Desde NB04, una log-verosimilitud indefinida cuenta como pronóstico faltante, una regla fijada antes de evaluar.

## 6. Pendiente

- *Puntos fuertes y limitaciones* sigue sin resultados. Cuando se complete, debe incluir:
  - que las variables macroeconómicas son valores revisados, por lo que el SARIMAX es una cota superior;
  - que los 16 orígenes de prueba cubren un solo régimen (2022 a 2026);
  - los tres ajustes fallidos con pronóstico absurdo.
- Cuando se publique una versión de StatsForecast con las correcciones, actualizar juntos el párrafo de contribuciones, el ítem de trabajos presentados y el párrafo de desvíos de la metodología.
- La causa del exceso de cobertura de los intervalos de los ingresos con h = 4 no está verificada (hipótesis: 2020 entre los orígenes de calibración).
- La conclusión sigue sin resultados de modelos: se completa después de NB08.
