# Bitácora de decisiones del equipo — borrador para validar

> Este archivo propone decisiones coherentes con los datos y el análisis del cuaderno. Los integrantes deben revisar si realmente las adoptan, incorporar las alternativas que discutieron y corregir las razones para que reflejen su propio proceso. No se debe presentar como acta de acuerdos que no ocurrieron.

## Decisión 1. Cobertura geográfica

- **Alternativas:** estudiar un embalse individual o el agregado nacional del SIN.
- **Decisión propuesta:** estudiar el porcentaje agregado del SIN.
- **Razón:** coincide con la pregunta sobre “los embalses del país” y evita generalizar a partir de una sola represa.
- **Consecuencia:** no describe diferencias regionales ni el nivel de cada embalse.

## Decisión 2. Fuente estadística

- **Alternativas:** usar registros periodísticos, informes resumidos o una fuente institucional con XM como fuente declarada.
- **Decisión propuesta:** transcribir la tabla de UPME cuya fuente estadística declarada es XM.
- **Razón:** presenta una serie mensual de cinco años con unidad y periodo definidos.
- **Consecuencia:** el CSV es una transcripción estructurada del boletín, no un archivo crudo descargado directamente de XM.

## Decisión 3. Resolución temporal

- **Alternativas:** usar la serie diaria de XM o la serie mensual del boletín UPME.
- **Decisión propuesta:** usar la serie mensual congelada con 60 observaciones.
- **Razón:** permite reproducir los mismos datos y cumple el mínimo de diez observaciones reales.
- **Consecuencia:** la fecha de cruce solo puede estimarse; no se puede certificar el día exacto.

## Decisión 4. Periodo de modelación

- **Alternativas:** ajustar los 60 meses, todo el año 2024 o una ventana local del descenso asociado a El Niño.
- **Decisión propuesta:** modelar julio de 2023 a abril de 2024.
- **Razón:** la ventana incluye dos meses de contexto previos a la fase fuerte documentada por el IDEAM y continúa durante esa fase y sus meses finales; la serie muestra un descenso neto de 77,7 % a 30,7 %.
- **Consecuencia:** diez observaciones locales; los parámetros no se extrapolan fuera del tramo.

## Decisión 5. Limpieza

- **Alternativas:** imputar faltantes o conservar valores válidos sin transformación.
- **Decisión propuesta:** validar duplicados, faltantes y el rango físico 0–100 %, sin imputar ni suavizar.
- **Razón:** el CSV contiene 60 observaciones sin faltantes, duplicados ni porcentajes fuera de rango.
- **Consecuencia:** se conserva la información transcrita sin modificar los porcentajes.

## Decisión 6. Umbral de nivel bajo

- **Alternativas:** usar 30 %, 35 %, 40 % u otro umbral.
- **Decisión propuesta:** usar 40 % como referencia de “nivel bajo” según la clasificación publicada por IDEAM.
- **Razón:** el IDEAM indica que valores inferiores al 40 % del volumen útil corresponden a niveles bajos y requieren seguimiento especial.
- **Consecuencia:** no se denomina alerta oficial del agregado nacional; se aplica como referencia comparativa al SIN.

## Decisión 7. Familias de funciones

- **Alternativas:** lineal (tasa constante) y cuadrática (tasa variable).
- **Decisión propuesta:** ajustar ambas funciones a los mismos diez datos.
- **Razón:** las diferencias observadas varían entre meses; la función cuadrática permite una pendiente no constante.
- **Consecuencia:** el modelo cuadrático tiene un parámetro adicional, así que se debe vigilar el sobreajuste y no basar la decisión exclusivamente en el error.

## Decisión 8. Modelo elegido

- **Alternativas:** conservar el lineal por simplicidad o usar el cuadrático por su pendiente variable y menor error.
- **Decisión propuesta:** elegir provisionalmente el cuadrático como modelo local.
- **Razón:** su RMSE (aprox. 2,90 pp) es menor que el lineal (aprox. 7,14 pp) y permite representar una tasa que cambia con el tiempo.
- **Consecuencia:** el parámetro adicional y el residuo del dato de marzo requieren cautela. La elección es descriptiva y debe defenderse con cautela.

## Decisión 9. Cálculo de la tasa

- **Alternativas:** reportar solo la tasa total media o combinar diferencias consecutivas con la derivada.
- **Decisión propuesta:** reportar la tasa promedio neta del intervalo y la derivada del modelo alrededor de marzo.
- **Razón:** la tasa promedio resume el descenso total, mientras que la derivada interpreta la rapidez local.
- **Consecuencia:** son magnitudes relacionadas, pero no idénticas; ambas llevan unidades de puntos porcentuales por mes.

## Decisión 10. Fecha del cruce

- **Alternativas:** reportar una fecha puntual como observación o comunicar una estimación interpolada.
- **Decisión propuesta:** comunicar marzo de 2024 como el mes en que el promedio mensual observado cae bajo 40 %, y mostrar por separado las fechas interpoladas por ambos modelos.
- **Razón:** marzo registra 36,8 % frente a 50,2 % en febrero; los modelos dan fechas distintas (aprox. 17 de marzo y 10 de abril).
- **Consecuencia:** no se asegura el día exacto por la diferencia entre modelos y la resolución mensual. La serie diaria de XM podría cambiar o precisar esta conclusión.

## Decisión 11. Dominio del modelo

- **Alternativas:** extrapolar más allá de abril o limitar el modelo al tramo con datos usado en el ajuste.
- **Decisión propuesta:** declarar el intervalo de validez entre julio de 2023 y abril de 2024.
- **Razón:** fuera del tramo el polinomio puede producir porcentajes imposibles y el comportamiento hidrológico puede cambiar.
- **Consecuencia:** el límite cuando t crece sin cota se analiza como una limitación, no como un pronóstico real.
