# Actualización de la tesis con los modelos sobre atributos (NB04)

Este documento resume la ronda de actualización de `main.tex` con la corrida de NB04 que terminó el 21 de diciembre de 2026. El procedimiento es el de `docs/plans/thesis-update.md` del repositorio `CFO_Copilot`, cuya bitácora registra la misma lista de cambios. Las explicaciones completas están en `docs/notes/nb04-results-and-model-comparison.md`.

## 1. Qué se ejecutó

No es una ronda de datos: NB04 usa el congelamiento `thesis_2026-10-30`, así que ningún número de NB00 a NB03 cambia.

| Dato | Valor |
|---|---|
| Ejecución | `run-5a974f3077d44be4b470fc4f7446a8f7` |
| Código | `CFO_Copilot` en el commit `81b7e7e`, arnés `nb02-v1.3.0` sin cambios |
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

- Sección nueva en Metodología, *Modelos sobre atributos (NB04)*: el modelo conjunto, el ancla ingenua, los valores faltantes, la configuración y sus razones, la comprobación con Optuna, las dos hipótesis registradas y las variantes.
- Sección nueva en Resultados, *NB04: modelos sobre atributos*: cuatro tablas, dos figuras, los límites y las implicaciones.
- Subsección *CatBoost: por qué no se usa*, con tres razones. Aclara que no se ejecutó y que no se afirma que sea peor.
- *Sin conjunto de validación*: Ridge y ElasticNet pasan a los modelos que se ajustan, porque eligen una penalización.
- Resultados de NB02: las dos preguntas que quedaban para NB04 ya tienen respuesta (los ingresos de Technology y la ventana de la escala de los intervalos).
- Retoques: las introducciones de los dos capítulos, el criterio de salida de NB04, la pregunta sobre el modelo directo en NB03, el anexo de atributos y la sigla SHAP.

## 4. Bibliografía y figuras

- `references.bib`, diez entradas: `friedman2001greedy`, `hastie2009elements`, `hoerl1970ridge`, `zou2005elasticnet`, `friedman2010glmnet`, `bates1969combination`, `clark2009combining`, `akiba2019optuna`, `holm1979simple` y `prokhorenkova2018catboost`. Se verificaron en su DOI o en la página de la editorial; la de Holm, en el manual de R.
- `figuras/nb04/`: `nb04_shap_por_atributo_ingresos.png` y `nb04_mae_por_sector_ingresos.png`, idénticas byte a byte a las de la corrida `oarn2qyt` de W&B. Sus rótulos están en inglés.

## 5. Verificación

- Recalculado desde los registros guardados y coincidente con el texto: los MAE, T1 y T2, las ablaciones, la comparación con el ETS por historia, y la cobertura y el ancho de los intervalos del 80 %. Los demás números provienen de la nota de resultados.
- Compilación: 126 páginas, sin referencias ni citas indefinidas. Los tres cuadros desbordados son URL de la bibliografía, como antes.

## 6. Para revisar

- **Las tres razones de CatBoost.** La decisión es tuya, pero las razones las redacté yo: conviene que las leas y confirmes que son las tuyas.
- Cómo hablar del empate con el ETS: «LightGBM iguala al mejor modelo estadístico», no «el aprendizaje automático supera a los modelos clásicos».
- La ventaja con poca historia es evidencia descriptiva: no era una hipótesis registrada.

## 7. Pendiente

- *Puntos fuertes y limitaciones* y la conclusión siguen sin resultados. Los límites de NB04 están, por ahora, en su sección de resultados.
