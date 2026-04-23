# Metodología
 
---
 
## Delimitación del análisis
 
| Dimensión | Alcance |
|-----------|---------|
| **Territorial** | Localidades de Bogotá D.C. con énfasis en las de mayor siniestralidad |
| **Poblacional** | Víctimas fatales de accidentes de tránsito desagregadas por actor vial |
| **Temporal** | 2017–2022, con agregación mensual. Se excluye 2019 por datos erróneos |
| **Llave de cruce** | `año` + `mes` presente en ambas fuentes |
 
---
 
## Paso 1 — Limpieza de datos
 
### Mortalidad vial (`osb_evento_transporte.csv`)
- Filtro por años: `ANO >= 2017 AND ANO <= 2022 AND ANO != 2019`
- Normalización de `MES_DEL_HECHO` a minúsculas sin espacios (`.str.lower().str.strip()`)
- Limpieza de `RANGO_DE_HORA_DEL_HECHO_XXX3_HORAS_`: remoción de paréntesis y estandarización de `"Sin información"` a `"No Disponible"`
- Exclusión de localidades no georreferenciables: `"Bogotá"`, `"Sin información"`, `"SIN INFORMACION"` para el análisis zonal
### Precipitación (`lluvia_mensual_bogota.csv`)
- Descarga ya agregada por mes/año desde la API (ver [Fuentes de Datos](https://github.com/Grupo-Bavaria/TrancitoBogoflop/wiki/Fuentes-de-Datos))
- Filtro por años: `anio >= 2017 AND anio <= 2022 AND anio != 2019`
- Mapeo de número de mes a nombre: `{1: 'enero', 2: 'febrero', ..., 12: 'diciembre'}`
---
 
## Paso 2 — Análisis exploratorio de mortalidad
 
Script: `tasa_mortalidad.py`
Output: `dashboard_mortalidad.png`
 
Se generaron 4 visualizaciones:
 
**1. Mortalidad total por mes (2017–2022)**
Línea temporal agrupando `casos` por `MES_DEL_HECHO`. Permite identificar picos estacionales.
 
**2. Top 10 localidades con mayor mortalidad**
Barras horizontales agrupando `casos` por `LOCALIDAD`, excluyendo valores no georeferenciados.
Las 5 localidades con más casos:
 
| Localidad | Casos totales |
|-----------|--------------|
| Kennedy | 813 |
| Engativá | 564 |
| Suba | 459 |
| Ciudad Bolívar | 430 |
| Fontibón | 399 |
 
**3. Distribución por actor vial**
Gráfico de torta sobre `CONDICION_DE_LA_VICTIMA_AT_`.
 
| Actor vial | Casos |
|------------|-------|
| Conductor | 5.890 |
| Peatón | 5.310 |
| Pasajero | 1.112 |
| Sin información | 88 |
 
**4. Franjas horarias más peligrosas (Top 8)**
Barras sobre `RANGO_DE_HORA_DEL_HECHO_XXX3_HORAS_`, excluyendo `"No Disponible"`.
 
---
 
## Paso 3 — Análisis de precipitación
 
Script: `datos_lluvia.py`
Output: `dashboard_lluvia.png`
 
Se generaron 2 visualizaciones:
 
**1. Precipitación promedio por mes**
Barras con el promedio mensual de `precipitacion_mm` para 2017–2022. Octubre se resalta en naranja por ser el pico hipotético de siniestralidad.
 
Precipitación promedio mensual observada:
 
| Mes | mm promedio |
|-----|------------|
| enero | 135.5 |
| febrero | 273.1 |
| marzo | 300.8 |
| abril | 447.4 |
| mayo | 380.1 |
| junio | 232.2 |
| julio | 150.8 |
| agosto | 147.4 |
| septiembre | 265.0 |
| octubre | 356.5 |
| noviembre | 570.3 |
| diciembre | 120.6 |
 
**2. Precipitación en octubre por año**
Línea temporal de `precipitacion_mm` en octubre para cada año del período analizado.
 
---
 
## Paso 4 — Correlación precipitación vs. mortalidad
 
Script: `correlacion_lluvia_muertes.py`
Output: `correlacion_lluvia_muertes.png`
 
### Metodología de cruce
 
Ambas fuentes se agruparon por nombre de mes (`MES_DEL_HECHO` / `nombre_mes`) y se alinearon con el mismo orden calendario. El cruce produce 12 puntos de datos — uno por mes — con:
- `x`: precipitación promedio mensual (mm) de 2017–2022
- `y`: total de muertes acumuladas por mes en el mismo período
### Análisis estadístico
 
Se aplicó **regresión lineal simple** (`scipy.stats.linregress`) sobre los 12 pares (mes, lluvia, muertes):
 
- **r** (correlación de Pearson): indica la fuerza y dirección de la asociación lineal
- **R²**: proporción de la varianza en muertes explicada por la lluvia
- **p-value**: significancia estadística de la correlación
- Ecuación de la recta: `muertes = slope × lluvia_mm + intercept`
### Visualizaciones generadas
 
1. **Diagrama de dispersión con recta de regresión** — cada punto es un mes, etiquetado con sus 3 primeras letras
2. **Comparación de tendencias normalizadas** — lluvia y muertes normalizadas a escala 0–1 para comparar sus patrones estacionales en el mismo eje
---
 
## Archivos del repositorio
 
| Archivo | Descripción |
|---------|-------------|
| `osb_evento_transporte.csv` | Dataset original de mortalidad vial |
| `lluvia_mensual_bogota.csv` | Precipitación mensual descargada vía API IDEAM |
| `Informe_Final_Combinado.xlsx` | Tablas resumen (4 hojas: Mortalidad_por_Mes, Lluvia_por_Mes, Localidades, Actor_Vial) |
| `tasa_mortalidad.py` | Script análisis exploratorio de mortalidad |
| `datos_lluvia.py` | Script análisis y visualización de lluvia |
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

- [Home](https://github.com/Grupo-Bavaria/TrancitoBogoflop/wiki)
- [Bitácora procesos de exploración](https://github.com/Grupo-Bavaria/TrancitoBogoflop/wiki/Bit%C3%A1cora---procesos-de-exploraci%C3%B3n)
- [Fuentes de Datos](https://github.com/Grupo-Bavaria/TrancitoBogoflop/wiki/Fuentes-de-Datos)
- [Resultados](https://github.com/Grupo-Bavaria/TrancitoBogoflop/wiki/Resultados)