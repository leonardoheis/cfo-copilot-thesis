# Actualización de la tesis con la red neuronal (NB05)

Este documento resume los cambios de `main.tex` con la corrida de NB05 que terminó el 29 de diciembre de 2026. Las explicaciones completas están en `docs/notes/nb05-results.md` del repositorio `CFO_Copilot`, y la lista de cambios, en la bitácora de `docs/plans/thesis-update.md`.

## 1. Qué se ejecutó

No es una ronda de datos: NB05 usa el congelamiento `thesis_2026-10-30`, así que ningún número de NB00 a NB04 cambia.

| Dato | Valor |
|---|---|
| Ejecución | `run-8f0f8b139ae549a8b15cc4805229e570` |
| Código | `CFO_Copilot` en el commit `52ae788`, *harness* `nb02-v1.3.0` sin cambios |
| Modelo | una LSTM ajustada con todas las empresas, un ajuste por horizonte |
| Protocolo B | 10 grupos (*groups*) de 6 empresas; LightGBM se repitió con los mismos grupos |
| Medición agregada el 30 de diciembre | memoria y tiempos del ETS en el servidor simulado |

## 2. Qué dice el resultado

- **La LSTM pronostica peor que LightGBM** en las cuatro variables (entre un 12 y un 22 % más de error en h = 1, con significancia).
- **No depende de la *seed***: la mejor de cinco también pierde.
- **No es la mejor opción para una empresa nueva**: con 8 o 12 trimestres pierde frente al ETS en 24 de 32 combinaciones, y LightGBM le gana en todas.
- **Sus intervalos son confiables pero menos útiles** que los del ETS y LightGBM.
- **Cuesta más usarla**: 614 MB de memoria, frente a 281 de LightGBM y 217 del ETS. Los tres caben en 2 GB.

## 3. Qué cambió en `main.tex`

### 3.1 Secciones nuevas

| Sección | Contenido |
|---|---|
| 2.8, *Redes neuronales (NB05)* (Metodología) | qué lee la LSTM, la configuración elegida una sola vez, la comprobación con Optuna, los 10 grupos, la prueba registrada, las cinco *seeds* y por qué no NHITS ni TFT |
| 3.8, *NB05: redes neuronales* (Resultados) | cinco tablas (prueba, MAE, LSTM y LightGBM con los mismos grupos, intervalos, costo), dos figuras de ingresos (*seeds* e historia), los límites, la falla con 8 trimestres y h = 4, y el contraste con la literatura |

### 3.2 Cambios puntuales en el texto anterior

| Lugar | Antes | Ahora |
|---|---|---|
| Introducción, LSTM | «Es ideal para proyecciones…» | se propuso para comprobar si mejora el pronóstico, con la referencia al resultado |
| Tabla de notebooks, NB05 | «LSTM; opcionalmente NHITS y TFT» | «LSTM»; la razón está en 2.8 |
| Criterios de salida y alcance del capítulo | hasta NB04 | hasta NB05 |
| *Sin conjunto de validación* | la LSTM elegía su configuración en cada origen, como LightGBM | la elige una sola vez, con datos hasta 2015 |
| Introducción de Resultados | hasta NB04 | menciona la corrida de NB05 |

El cambio más importante es el de *Sin conjunto de validación*: el texto anterior era incorrecto para la LSTM.

### 3.3 Comparación acumulada (3.9)

- Pasa de trece a catorce modelos. La LSTM queda décima con la historia completa.
- En el Protocolo B, el texto, el pie de figura y los dos gráficos advierten que la LSTM aprendió de 54 empresas y los modelos de NB04, de 59.
- El tiempo de la LSTM aparece como «no comparable», porque usó una GPU y 10 rondas de entrenamiento en lugar de 60. La sección 3.8.5 lo explica.

## 4. Bibliografía y figuras

- `references.bib`, cinco entradas: `choi2021boosting`, `makridakis2018statistical`, `greff2017lstm`, `kohavi1995crossvalidation` y `olivares2022neuralforecast`. `choi2021boosting` es un trabajo de *workshop*, no de revista.
- `figuras/nb05/`: `nb05_seeds_ingresos.png` y `nb05_error_por_historia_ingresos.png`, copias de las corridas `t1tcym48` y `7u5v5ohe` de W&B. Sus rótulos están en inglés.
- `figuras/comparacion/`: los dos gráficos, generados de nuevo.

## 5. Qué queda pendiente

- **NB08:** la elección final del modelo, los intervalos de confianza de los finalistas y la discusión completa con la literatura.
- **«Puntos fuertes y limitaciones»** y la conclusión siguen sin escribir; los límites de NB05 están en 3.8.6.
