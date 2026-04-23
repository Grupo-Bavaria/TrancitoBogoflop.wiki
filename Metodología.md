# Metodología
 
---
 
## Delimitación del análisis
 
| Dimensión | Alcance |
| --- | --- |
| **Territorial** | Localidades de Bogotá D.C. con énfasis en las de mayor siniestralidad |
| **Poblacional** | Víctimas fatales de accidentes de tránsito desagregadas por actor vial |
| **Temporal** | 2017–2022, con agregación mensual. Se excluye 2019 por datos erróneos |
| **Llave de cruce** | `año` + `mes` presente en ambas fuentes |
 
---
 
## Paso 1 — Limpieza de datos
 
### Mortalidad vial (`osb_evento_transporte.csv`)
 
* Filtro por años: `ANO >= 2017 AND ANO <= 2022 AND ANO != 2019`
* Normalización de `MES_DEL_HECHO` a minúsculas sin espacios (`.str.lower().str.strip()`)
* Limpieza de `RANGO_DE_HORA_DEL_HECHO_XXX3_HORAS_`: remoción de paréntesis y estandarización de `"Sin información"` a `"No Disponible"`
* Exclusión de localidades no georreferenciables: `"Bogotá"`, `"Sin información"`, `"SIN INFORMACION"` para el análisis zonal
### Precipitación (`lluvia_mensual_bogota.csv`)
 
* Descarga año por año desde la API IDEAM con reintentos automáticos (ver [Fuentes de Datos](https://github.com/Grupo-Bavaria/TrancitoBogoflop/wiki/Fuentes-de-Datos))
* Filtro por años: `anio >= 2017 AND anio <= 2022 AND anio != 2019`
* Agregación en 3 pasos: lecturas de 10 min → suma diaria por estación → promedio entre estaciones por día → suma mensual
* Mapeo de número de mes a nombre: `{1: 'enero', 2: 'febrero', ..., 12: 'diciembre'}`
---
 
## Paso 2 — Análisis exploratorio de mortalidad
 
Script: `tasa_mortalidad.py`
Output: `dashboard_mortalidad.png`
 
Se generaron 4 visualizaciones:
 
**1. Mortalidad total por mes (2017–2022)**
Línea temporal agrupando `casos` por `MES_DEL_HECHO`. Diciembre es el mes pico con mayor acumulado.
 
**2. Top 10 localidades con mayor mortalidad**
Barras horizontales agrupando `casos` por `LOCALIDAD`, excluyendo valores no georeferenciados.
 
| Localidad | Casos |
| --- | --- |
| Kennedy | ~350 |
| Engativá | ~230 |
| Suba | ~195 |
| Ciudad Bolívar | ~185 |
| Fontibón | ~185 |
| Usaquén | ~175 |
| Puente Aranda | ~170 |
| Bosa | ~140 |
| Usme | ~120 |
| Tunjuelito | ~115 |
 
**3. Distribución por actor vial**
Gráfico de dona sobre `CONDICION_DE_LA_VICTIMA_AT_`.
 
| Actor vial | % |
| --- | --- |
| Conductor | 48.2% |
| Peatón | 41.8% |
| Pasajero | 8.46% |
| Sin información | ~1.5% |
 
**4. Franjas horarias más peligrosas**
Barras sobre `RANGO_DE_HORA_DEL_HECHO_XXX3_HORAS_`, excluyendo `"No Disponible"`.
 
| Franja | Muertes aprox. |
| --- | --- |
| 18:00 a 20:59 | ~585 |
| 06:00 a 08:59 | ~515 |
| 21:00 a 23:59 | ~510 |
| 15:00 a 17:59 | ~435 |
| 12:00 a 14:59 | ~425 |
 
---
 
## Paso 3 — Análisis de precipitación
 
Script: `datos_lluvia.py`
Output: `dashboard_lluvia.png`
 
Se generaron 2 visualizaciones:
 
**1. Precipitación promedio por mes**
Barras con el promedio mensual de `precipitacion_mm` para 2017–2022 (excluyendo 2019).
 
**2. Precipitación en octubre por año**
Línea temporal de `precipitacion_mm` en octubre para cada año del período analizado.
 
---
 
## Paso 4 — Correlación precipitación vs. mortalidad
 
Script: `correlacion_lluvia_muertes.py`
Output: `correlacion_lluvia_muertes.png`
 
### Metodología de cruce
 
Ambas fuentes se agruparon por nombre de mes y se alinearon con el mismo orden calendario. El cruce produce 12 puntos de datos — uno por mes — con:
 
* `x`: precipitación promedio mensual (mm) de 2017–2022
* `y`: total de muertes acumuladas por mes en el mismo período
### Análisis estadístico
 
Se aplicó **regresión lineal simple** (`scipy.stats.linregress`) sobre los 12 pares:
 
* **r = -0.018** (correlación de Pearson): correlación negativa prácticamente nula
* **R² = 0.0%**: la lluvia no explica la varianza en la mortalidad mensual
* **p-value**: no significativo estadísticamente
### Visualizaciones generadas
 
1. **Diagrama de dispersión con recta de regresión** — cada punto es un mes
2. **Comparación de tendencias normalizadas** — lluvia y muertes en escala 0–1 para comparar patrones estacionales
---
 
## Archivos del repositorio
 
| Archivo | Descripción |
| --- | --- |
| `osb_evento_transporte.csv` | Dataset original de mortalidad vial |
| `lluvia_mensual_bogota.csv` | Precipitación mensual calculada vía API IDEAM |
| `Informe_Final_Combinado.xlsx` | Tablas resumen (4 hojas: Mortalidad\_por\_Mes, Lluvia\_por\_Mes, Localidades, Actor\_Vial) |
| `tasa_mortalidad.py` | Script análisis exploratorio de mortalidad |
| `datos_lluvia.py` | Script descarga y agregación de lluvia |
| `correlacion_lluvia_muertes.py` | Script correlación entre ambas fuentes |
| `dashboard_mortalidad.png` | Output visual del análisis de mortalidad |
| `dashboard_lluvia.png` | Output visual del análisis de lluvia |
| `correlacion_lluvia_muertes.png` | Output visual de la correlación |
 
---
 
## Limitaciones metodológicas
 
1. La lluvia se representa como promedio de estaciones en Bogotá D.C., no por localidad — introduce error espacial en el cruce territorial.
2. La exclusión de 2019 reduce la serie temporal a 5 años.
3. La categoría "Otras circunstancias no especificadas" en `CIRCUNSTANCIA_DEL_HECHO_DETALLADA` limita el análisis causal.
4. La correlación es a nivel mensual agregado — no controla variables de confusión como volumen de tráfico, feriados u operativos policiales.
5. Con solo 12 puntos (meses) en la regresión, el poder estadístico es limitado; los resultados son indicativos, no concluyentes.
---
 
## Navegación de la wiki
 
* [Home](https://github.com/Grupo-Bavaria/TrancitoBogoflop/wiki)
* [Bitácora procesos de exploración](https://github.com/Grupo-Bavaria/TrancitoBogoflop/wiki/Bit%C3%A1cora---procesos-de-exploraci%C3%B3n)
* [Fuentes de Datos](https://github.com/Grupo-Bavaria/TrancitoBogoflop/wiki/Fuentes-de-Datos)
* [Resultados](https://github.com/Grupo-Bavaria/TrancitoBogoflop/wiki/Resultados)