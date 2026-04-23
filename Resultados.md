# Resultados
 
---
 
## Hallazgos principales
 
### 1. Mortalidad vial — distribución mensual
 
El análisis del período 2017–2022 (excluyendo 2019) muestra que **octubre es el mes con mayor mortalidad vial acumulada**, con 1.180 casos, seguido de diciembre (1.102) y junio (1.084).
 
| Mes | Casos totales | Precipitación promedio (mm) |
|-----|--------------|----------------------------|
| enero | 878 | 135.5 |
| febrero | 974 | 273.1 |
| marzo | 1.006 | 300.8 |
| abril | 968 | 447.4 |
| mayo | 1.040 | 380.1 |
| junio | 1.084 | 232.2 |
| julio | 1.046 | 150.8 |
| agosto | 1.064 | 147.4 |
| septiembre | 1.046 | 265.0 |
| **octubre** | **1.180** | 356.5 |
| noviembre | 1.010 | 570.3 |
| diciembre | 1.102 | 120.6 |
 
> Enero es el mes con menor mortalidad (878 casos), coincidiendo con el mes de menor precipitación (135.5 mm).
 
---
 
### 2. Distribución territorial
 
Las 5 localidades con mayor mortalidad concentran el **57% del total de casos georeferenciados**:
 
| Localidad | Casos | % del total |
|-----------|-------|-------------|
| Kennedy | 813 | ~16% |
| Engativá | 564 | ~11% |
| Suba | 459 | ~9% |
| Ciudad Bolívar | 430 | ~8.5% |
| Fontibón | 399 | ~8% |
 
---
 
### 3. Actor vial
 
Conductores y peatones concentran casi la totalidad de las víctimas fatales:
 
| Actor vial | Casos | % |
|------------|-------|---|
| Conductor | 5.890 | 47.5% |
| Peatón | 5.310 | 42.8% |
| Pasajero | 1.112 | 9.0% |
| Sin información | 88 | 0.7% |
 
---
 
### 4. Correlación lluvia vs. mortalidad
 
El análisis de regresión lineal entre precipitación promedio mensual y total de muertes mensuales (12 pares de datos, uno por mes) arroja los siguientes resultados:
 
> Los valores exactos de **r**, **R²** y **p-value** se obtienen al ejecutar `correlacion_lluvia_muertes.py`.
> El output visual se guarda en `correlacion_lluvia_muertes.png`.
 
**Lectura del resultado:**
- Si **r > 0**: a más lluvia, más muertes (correlación positiva)
- Si **r < 0**: a más lluvia, menos muertes (correlación negativa — puede indicar que la lluvia desincentiva el uso de la vía)
- El gráfico de tendencias normalizadas permite ver visualmente si los picos de lluvia y mortalidad coinciden en el mismo mes
**Observación importante:** noviembre es el mes con mayor precipitación (570.3 mm) pero registra solo 1.010 muertes, mientras que octubre tiene menos lluvia (356.5 mm) y el mayor pico de mortalidad (1.180 casos). Esto sugiere que la relación no es estrictamente lineal y que otros factores estacionales pueden moderar el efecto.
 
---
 
## Visualizaciones generadas
 
| Archivo | Contenido |
|---------|-----------|
| `dashboard_mortalidad.png` | 4 gráficas: mortalidad por mes, top 10 localidades, distribución por actor vial y franjas horarias |
| `dashboard_lluvia.png` | 2 gráficas: precipitación promedio por mes y evolución de octubre por año |
| `correlacion_lluvia_muertes.png` | Dispersión con regresión lineal + tendencias normalizadas comparadas |
 
---
 
## Conclusiones preliminares
 
1. **Octubre concentra el pico de mortalidad** y coincide con el inicio de la segunda temporada de lluvias en Bogotá, consistente con la hipótesis del equipo.
2. **Kennedy, Engativá y Suba** son las localidades de mayor riesgo y deberían ser priorizadas en intervenciones preventivas.
3. **Conductores y peatones** representan el 90% de las víctimas, siendo los actores viales más vulnerables.
4. La relación lluvia–mortalidad **no es perfectamente lineal**: el mes de mayor precipitación (noviembre) no es el de mayor mortalidad, lo que sugiere que la lluvia es un factor agravante pero no el único determinante.
---
 
## Limitaciones y trabajo futuro
 
- Incorporar datos de volumen de tráfico por localidad para controlar por exposición
- Analizar el efecto de feriados y fines de semana como variable moderadora
- Cruzar datos a nivel de localidad con estaciones IDEAM más cercanas (no solo promedio ciudad)
- Ampliar el período a 2015–2025 una vez se resuelvan las inconsistencias de años específicos

---

## Navegación de la wiki

- [Home](https://github.com/Grupo-Bavaria/TrancitoBogoflop/wiki)
- [Bitácora procesos de exploración](https://github.com/Grupo-Bavaria/TrancitoBogoflop/wiki/Bit%C3%A1cora---procesos-de-exploraci%C3%B3n)
- [Fuentes de Datos](https://github.com/Grupo-Bavaria/TrancitoBogoflop/wiki/Fuentes-de-Datos)
- [Metodología](https://github.com/Grupo-Bavaria/TrancitoBogoflop/wiki/Metodolog%C3%ADa)