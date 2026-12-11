# Ficha de fuentes y procedencia de datos

## Serie de almacenamiento

- **Documento:** Unidad de Planeación Minero Energética (UPME), *Boletín Estadístico de Minas y Energía 2020–2024 S1* (abril de 2025).
- **Tabla:** “Evolución del volumen útil diario”, página impresa 12.
- **Fuente estadística declarada por la UPME:** XM, marzo de 2025.
- **Qué mide:** porcentaje promedio mensual del nivel diario de volumen útil de los embalses del Sistema Interconectado Nacional (SIN).
- **Periodo:** enero de 2020 a diciembre de 2024.
- **Número de observaciones:** 60, una por mes.
- **Unidad:** porcentaje (%).
- **Archivo de trabajo:** `embalses_nivel_util_2020_2024.csv`.
- **Procedencia:** el CSV es una transcripción de la tabla publicada en el boletín, organizada en formato largo para el análisis. No es el archivo crudo descargado directamente del portal de XM.
- **Enlace:** https://docs.upme.gov.co/SIMEC/Boletin-estadistico/Boletin_Estadistico_2020-2024_S1VF_Abril_VFD-07abr25.pdf

## Regla de limpieza

1. Convertir `fecha` a fecha calendario y `nivel_util_pct` a dato numérico.
2. Ordenar cronológicamente.
3. Verificar que no existan fechas inválidas, meses duplicados, valores faltantes o porcentajes fuera del rango físico [0, 100].
4. Verificar que estén presentes los 60 meses consecutivos.
5. No interpolar, suavizar ni eliminar observaciones válidas.

El notebook realiza estas comprobaciones con `assert`. En esta versión se obtienen 60 registros, sin fechas inválidas, valores faltantes, duplicados ni porcentajes fuera del rango.

## Contexto de El Niño

- **Documento:** IDEAM, *Informe del Estado del Ambiente y los Recursos Naturales Renovables 2024*, sección dedicada a El Niño 2023–2024.
- **Enlace:** https://www.ideam.gov.co/file-download/download/public/16929

## Referencia de nivel bajo

- **Documento:** IDEAM, *Boletín de Seguimiento a las Condiciones Hidrológicas* (octubre de 2026), página impresa 10.
- **Uso en el proyecto:** el valor inferior al 40 % se utiliza como referencia de “nivel bajo”. Se aplica al promedio agregado del SIN únicamente como criterio analítico del proyecto; no se presenta como una alerta oficial automática del sistema nacional.
- **Enlace:** https://www.ideam.gov.co/file-download/download/public/24090

## Fecha de preparación

La ficha describe la procedencia y el tratamiento del CSV incluido en esta carpeta. La fecha de preparación de esta versión del proyecto es 19 de noviembre de 2026.
