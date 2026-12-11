
**Curso:** Cálculo Diferencial 2026-II  
**Universidad Nacional de Colombia — Sede Manizales**  
**Equipo:** Andres Silva, Mateo Henao, Geronimo Ramirez, Warner Valencia

## Pregunta

**¿Con qué rapidez se vacían los embalses hidroelectricos del país y cuándo cruzarían un nivel de alerta?**

Se concreta en el porcentaje promedio mensual del volumen útil agregado del Sistema Interconectado Nacional (SIN) durante El Niño 2023–2024. La ventana modelada es julio de 2023–abril de 2024 (diez observaciones mensuales consecutivas). El 40 % se usa como referencia de **nivel bajo** según el IDEAM, no como alerta oficial del agregado nacional.

## Datos

El CSV contiene 60 observaciones mensuales de enero de 2020 a diciembre de 2024, transcritas de la tabla “Evolución del volumen útil diario” del *Boletín Estadístico 2020–2024 S1* de la UPME. La tabla indica que los porcentajes son promedios mensuales del nivel diario y señala a XM como fuente (marzo de 2025).

- Archivo congelado: `datos/embalses_nivel_util_2020_2024.csv`
- Unidad: porcentaje (%) del volumen útil agregado.
- Ventana de modelación: julio de 2023–abril de 2024 (diez observaciones).
- Fuente y regla de limpieza: `datos/FUENTES.md`.

## Resultados del notebook

- El porcentaje promedio mensual baja de **77,7 % en julio de 2023** a **30,7 % en abril de 2024**.
- Disminución neta: **47,0 puntos porcentuales** en nueve intervalos.
- Tasa promedio neta: **−5,22 puntos porcentuales por mes**.
- Diferencia febrero–marzo de 2024: **−13,4 puntos porcentuales por mes**; la mayor caída mensual de la ventana fue enero–febrero (**−13,5**).
- Derivada del modelo cuadrático alrededor de marzo de 2024: aproximadamente **−11,76 puntos porcentuales por mes**.
- Cruce estimado del 40 %: alrededor del **17 de marzo de 2024** con el modelo cuadrático; el modelo lineal alternativo da aproximadamente el **10 de abril**.

La fuente es mensual, por lo que no permite confirmar el día exacto. El primer promedio mensual inferior al 40 % aparece en marzo de 2024. El modelo solo se usa en julio de 2023–abril de 2024.

## Estructura del repositorio

- `proyecto.ipynb`: cuaderno de laboratorio, organizado en celdas alternadas de explicación, código y preguntas de interpretación, siguiendo el estilo del cuaderno de referencia. Incluye P1–P6.
- `datos/embalses_nivel_util_2020_2024.csv`: datos congelados.
- `datos/FUENTES.md`: fuente, procedencia, umbral y método de limpieza.
- `datos/CHECKSUM_SHA256.txt`: huella SHA-256 del CSV.
- `bitacora_decisiones.md`: borrador de decisiones para que el equipo lo revise y defienda.
- `predicciones/LEEME.md`: indicaciones para agregar evidencias manuscritas auténticas.

## Ejecución

Abrir `proyecto.ipynb` desde esta carpeta raíz en Jupyter Notebook o JupyterLab. En Google Colab, cargar la carpeta completa del proyecto o descomprimir el ZIP para que el notebook tenga acceso a `datos/embalses_nivel_util_2020_2024.csv`.

Bibliotecas utilizadas: `pandas`, `numpy`, `matplotlib` y `sympy`.

