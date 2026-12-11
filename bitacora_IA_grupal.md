# Bitácora individual de uso de inteligencia artificial

**Proyecto:** Los embalses en tiempo de Niño  
**Asignatura:** Cálculo Diferencial 2026-II  
**Institución:** Universidad Nacional de Colombia, Sede Manizales  
**Integrante:** Andrés Silva  
**Equipo:** Andrés Silva, Gerónimo Ramírez, Mateo Henao y Warner Valencia

> **Nota de transparencia:** Esta bitácora recoge los momentos de uso de IA que aparecen en el registro grupal del proyecto. La cronología de interacciones puede coincidir entre integrantes porque corresponde al trabajo del equipo. La reflexión individual del final debe ser revisada y completada por cada estudiante según su participación real; no se atribuyen tareas individuales que no estén documentadas.

## 1. Registro de uso

| Momento | Trabajo realizado por el equipo | Apoyo de la IA | Decisión o verificación del equipo |
|---|---|---|---|
| 1. Arranque | Se compartieron el enunciado, la guía y el cuaderno L2 para solicitar orientación. | La IA organizó un mapa de las cuatro semanas y los pasos de la primera semana, e indicó la pista de XM como posible fuente. | El equipo utilizó la orientación para organizar el inicio del proyecto. |
| 2. Alcance | Se delimitó el estudio a embalses de generación de energía: primero se consideró un embalse y después el agregado del SIN. | La IA cuestionó que la homogeneización de datos fuera, por sí sola, una justificación suficiente y propuso criterios de comparación. | El equipo precisó el alcance y la forma de comparar los datos. |
| 3. Pregunta | El equipo formuló y fue ajustando la pregunta de investigación. | La IA señaló que era necesario precisar el episodio estudiado, el umbral y si la fecha de cruce correspondía a un dato observado o a una estimación del modelo. | La pregunta se delimitó a julio de 2023–abril de 2024, el umbral del 40 % y una fecha aproximada estimada. |
| 4. Fuente y umbral | Se compartieron el CSV de 60 filas y el boletín del IDEAM que contiene la referencia del 40 % (p. 10). | La IA manifestó dudas sobre el conteo y no encontró inicialmente la clasificación del IDEAM. | El equipo revisó la fuente y corrigió esa parte. El 40 % se presenta como referencia analítica de nivel bajo, no como alerta oficial automática del agregado nacional. |
| 5. Modelos y error | El equipo propuso comparar un modelo lineal y uno cuadrático mediante RMSE y MAE. | La IA planteó tres objeciones y revisó las cifras para la ventana julio de 2023–abril de 2024. | Se mantuvo la comparación de ambos modelos y se revisaron los resultados dentro de la ventana seleccionada. |
| 6. Elección del cuadrático | El equipo redactó la justificación para escoger el modelo cuadrático. | La IA advirtió que un RMSE menor era esperable en parte porque el modelo cuadrático tiene un parámetro adicional, y señaló que debían considerarse los meses en los que el nivel aumenta. | La elección se justificó también por la forma de la trayectoria, sin afirmar que el modelo fuera una ley física. |
| 7. Derivada y explicación | El equipo compartió el cálculo manual de la derivada y una frase que utilizaba la analogía del velocímetro. | La IA revisó la interpretación y pidió dejar claros el valor, las unidades y el mes al que correspondía. | Se precisó que la derivada se interpreta en puntos porcentuales por mes y alrededor de marzo de 2024. |
| 8. Punto t = 8 | El equipo justificó `t = 8` como el momento del cruce. | La IA señaló que, según los datos observados, el nivel pasa de 50,2 % en febrero a 36,8 % en marzo, mientras que el modelo estima el cruce entre marzo y abril según la parametrización temporal usada. | Se revisó la interpretación para distinguir el primer promedio mensual observado bajo 40 % de la fecha aproximada calculada por el modelo. |
| 9. Evaluación | El equipo solicitó una evaluación del cuaderno completo. | La IA recorrió los criterios de la rúbrica y propuso siete mejoras. | Las recomendaciones se tomaron como observaciones para revisar el cuaderno, no como sustituto de la revisión del equipo. |
| 10. Bitácora de decisiones | El equipo compartió un borrador de la bitácora. | La IA señaló cinco decisiones mejorables y dos aspectos que faltaban. | Se utilizó la revisión para identificar decisiones que debían explicitarse y documentarse mejor. |
| 11. Cambios al cuaderno | El equipo pidió agregar el punto `t₀` y usar el día 15 como ancla para convertir el tiempo decimal en fecha. | La IA incorporó tres celdas y comprobó la ejecución completa del cuaderno. | El equipo debe revisar el contenido y las salidas finales para confirmar que representan sus decisiones y cálculos. |

## 2. Uso responsable y verificación

La IA se utilizó como apoyo para organizar el trabajo, cuestionar supuestos, revisar cálculos e interpretaciones y proponer mejoras al cuaderno. Sus respuestas no se tomaron automáticamente como correctas. El equipo contrastó la información con los datos, el boletín del IDEAM, la documentación del proyecto y los resultados del notebook.

Entre las verificaciones importantes estuvieron:

- Diferenciar los promedios mensuales observados de las fechas estimadas por los modelos.
- Presentar el 40 % como referencia analítica de nivel bajo y no como una alerta oficial para el agregado del SIN.
- Explicar que la derivada es una tasa instantánea estimada por el modelo, mientras que las diferencias entre meses son tasas promedio.
- Limitar la interpretación del modelo cuadrático al intervalo de julio de 2023 a abril de 2024.
- Revisar las celdas, los cálculos y las gráficas del notebook antes de entregar el proyecto.

## 3. Reflexión individual del integrante

**Esta sección debe completarla y aprobarla el estudiante cuyo nombre aparece en la portada.** No debe dejarse como una afirmación automática ni atribuirse actividades que no realizó.

- **Mi participación concreta en el proyecto:** [Describe qué datos, cálculos, código, gráficas, redacción o revisión realizaste.]
- **Una sugerencia de IA que me resultó útil y por qué:** [Explica una sugerencia específica.]
- **Una respuesta o sugerencia de IA que revisé, corregí o no acepté:** [Describe qué verificaste y cómo lo resolviste.]
- **Qué aprendí sobre el uso responsable de IA:** [Explica cómo contrastaste las respuestas y qué decisiones quedaron bajo responsabilidad del equipo.]
- **Qué haría diferente en un próximo proyecto:** [Escribe una mejora concreta.]

## 4. Declaración

Declaro que revisaré esta bitácora para asegurar que la descripción de las interacciones grupales y mi reflexión individual correspondan al proceso en el que participé. La IA fue una herramienta de apoyo; la selección de datos, las decisiones metodológicas, la validación de resultados y la responsabilidad sobre el trabajo entregado corresponden al equipo y a sus integrantes.
