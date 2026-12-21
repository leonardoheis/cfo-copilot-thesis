# Actualización de la tesis con los modelos sobre atributos (NB04)

Este documento resume la ronda de actualización de `main.tex` con la corrida de NB04 que terminó el 21 de diciembre de 2026. El procedimiento es el de `docs/plans/thesis-update.md` del repositorio `CFO_Copilot`, cuya bitácora registra la misma lista de cambios. Las explicaciones completas están en `docs/notes/nb04-results-and-model-comparison.md`.

## 1. Qué se ejecutó

No es una ronda de datos: NB04 usa el congelamiento `thesis_2026-10-30`, así que ningún número de NB00 a NB03 cambia.

| Dato | Valor |
|---|---|
| Ejecución | `run-5a974f3077d44be4b470fc4f7446a8f7` |
| Código | `CFO_Copilot` en el commit `81b7e7e`, *harness* `nb02-v1.3.0` sin cambios |
| Modelos | LightGBM, Ridge y ElasticNet, cada uno ajustado con las 60 empresas |
| Registros por modelo | 45 888 del Protocolo A y 229 440 del Protocolo B, sin faltantes |
| Reproducibilidad | segunda ejecución: 1 786 800 registros idénticos |
| W&B | ocho corridas `nb04-tabular-{variable}-{A,B}` |

## 2. Qué dice el resultado

- **Un modelo para las 60 empresas es mejor que uno por empresa** en las cuatro variables (hipótesis registrada T1).
- **La macroeconomía no mejora el pronóstico** en ninguna (hipótesis registrada T2).
- **LightGBM empata con el ETS con la historia completa**, y tiene menor error cuando la empresa tiene 12 trimestres o menos.
- **Los ingresos a un año siguen sin resolverse.**

## 3. Qué cambió en `main.tex`

Los cambios de contenido están en el commit `0badf32`; los de terminología, en `a7e2254`. Ningún resultado de NB00 a NB03 cambió.

### 3.1 Secciones nuevas

| Sección | Contenido |
|---|---|
| 2.7, *Modelos sobre atributos (NB04)* (Metodología) | un modelo global para las 60 empresas, los atributos y el Naive anchor, los valores faltantes, la configuración y sus razones, la comprobación con Optuna, las dos hipótesis registradas y las variantes |
| 3.7, *NB04: modelos sobre atributos* (Resultados) | cuatro tablas (MAE, hipótesis, aporte de cada grupo de atributos, historia disponible), dos figuras (SHAP y error por sector), los intervalos, los límites y las implicaciones |
| 3.7.7, *CatBoost: por qué no se usa* | tres razones; aclara que no se ejecutó y que no se afirma que sea peor |

### 3.2 Cambios puntuales en el texto anterior

| Lugar | Antes | Ahora |
|---|---|---|
| Diseño experimental, criterios de salida | llegaban hasta NB03 | incluyen el de NB04 |
| Diseño experimental, alcance del capítulo | NB00 a NB02 | NB00 a NB04 |
| *Sin conjunto de validación* | la regresión lineal no tenía nada que elegir; solo se ajustaban LightGBM y LSTM | Ridge y ElasticNet pasan a los modelos que se ajustan, porque eligen una penalización |
| Introducción de Resultados | llegaba hasta NB03 | menciona la corrida de NB04, terminada el 21 de diciembre |
| NB02, ingresos de Technology | los atributos de NB04 «pondrán a prueba» el cambio de régimen | «ponen a prueba», con la referencia a la respuesta (ayudan, pero no lo resuelven) |
| NB02, escala de los intervalos | «queda una decisión abierta para NB04» | se conserva la historia completa, y se explica por qué |
| NB03, pronóstico a un año | el modelo directo «es la pregunta de NB04» | «es una de las preguntas de NB04», con la referencia a los resultados |
| Anexo, *Atributos del modelo* | no mencionaba a NB04 | NB04 no usa el régimen de estacionalidad y agrega el Naive anchor |
| Acrónimos | — | SHAP |
| `\graphicspath` | hasta `figuras/nb03/` | agrega `figuras/nb04/` y `figuras/comparacion/` |

El cambio más importante es el de *Sin conjunto de validación*: el texto anterior habría contradicho a NB04.

### 3.3 Comparación acumulada (3.8)

| Lugar | Antes | Ahora |
|---|---|---|
| *Clasificación de modelos* y *Comparaciones y selección de modelos* | 3.6.6 y 3.6.6.1, dentro de NB03, con diez modelos | sección 3.8, *Comparación acumulada de modelos*, al final de Resultados, con trece |
| Figuras | dibujadas a mano, en `figuras/nb03/` | generadas desde los registros guardados, en `figuras/comparacion/` |

NB05, NB06 y NB07 agregarán sus modelos a esta sección, y NB08 la cerrará con la comparación completa y las conclusiones. Con los diez modelos anteriores, las figuras nuevas reproducen los valores publicados.

Los rangos medios cambian al agregar modelos: el ETS pasa de 1,25 a 2,19 con los mismos pronósticos. Este cambio todavía no tiene *commit*.

### 3.4 Límite nuevo: cifras reexpresadas (3.7.8)

El panel toma cada trimestre de la última presentación ante la SEC, así que parte de la historia incluye correcciones posteriores al origen del pronóstico (IBM 2021, AT&T 2022, pensiones de 2017). El párrafo nuevo dice cuánto ocurre (cerca del 5 % de los trimestres, 14 empresas, 13 % de las filas de prueba) y qué cambia al excluirlo:

- De uno a tres trimestres, ninguna conclusión cambia.
- A un año, LightGBM conserva la ventaja en el resultado operativo, la pierde en el EBITDA y la gana en el flujo de caja libre. La frase sobre el «avance parcial» de 3.7.1 ahora lo advierte.

### 3.5 Terminología

Se unificaron estos términos, también en las secciones de NB02 y NB03:

| Antes | Ahora |
|---|---|
| modelo conjunto | modelo global |
| ancla ingenua | Naive anchor |
| arnés de evaluación, arnés | *evaluation harness*, *harness* |
| dejando uno fuera | *leave-one-out* |
| origen móvil | *rolling origin* |
| conjunto de confianza de modelos | Model Confidence Set |
| parada temprana | *early stopping* |
| Momento (atributo) | *Momentum* |

## 4. Bibliografía y figuras

- `references.bib`, diez entradas: `friedman2001greedy`, `hastie2009elements`, `hoerl1970ridge`, `zou2005elasticnet`, `friedman2010glmnet`, `bates1969combination`, `clark2009combining`, `akiba2019optuna`, `holm1979simple` y `prokhorenkova2018catboost`. Se verificaron en su DOI o en la página de la editorial; la de Holm, en el manual de R.
- `figuras/nb04/`: `nb04_shap_por_atributo_ingresos.png` y `nb04_mae_por_sector_ingresos.png`, idénticas byte a byte a las de la corrida `oarn2qyt` de W&B. Sus rótulos están en inglés.

## 5. Verificación

- Recalculado desde los registros guardados y coincidente con el texto: los MAE, T1 y T2, las ablaciones, la comparación con el ETS por historia, y la cobertura y el ancho de los intervalos del 80 %. Los demás números provienen de la nota de resultados.
- Compilación: 128 páginas, sin referencias ni citas indefinidas. Los tres cuadros desbordados son URL de la bibliografía, como antes.

## 6. Para revisar

- **Las tres razones de CatBoost.** La decisión es tuya, pero las razones las redacté yo: conviene que las leas y confirmes que son las tuyas.
- Cómo hablar del empate con el ETS: «LightGBM iguala al mejor modelo estadístico», no «el aprendizaje automático supera a los modelos clásicos».
- La ventaja con poca historia es evidencia descriptiva: no era una hipótesis registrada.

## 7. Pendiente

- *Puntos fuertes y limitaciones* y la conclusión siguen sin resultados. Los límites de NB04 están, por ahora, en su sección de resultados.
