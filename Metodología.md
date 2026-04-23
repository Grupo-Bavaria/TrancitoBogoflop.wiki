# Resultados
 
🔗 Dashboard interactivo: [datajampage.streamlit.app](https://datajampage.streamlit.app)
 
---
 
## Métricas clave
 
| Indicador | Valor |
| --- | --- |
| **Total muertes (2017–2022 sin 2019)** | 5.248 |
| **Mes pico de mortalidad** | Diciembre |
| **Correlación lluvia–mortalidad (r)** | -0.018 |
| **Impacto del clima (R²)** | 0.0% |
 
---
 
## Hallazgos principales
 
### 1. Relación clima — mortalidad
 
El análisis de regresión lineal entre precipitación promedio mensual y muertes mensuales muestra una **correlación de r = -0.018**, prácticamente nula e incluso ligeramente negativa. El coeficiente de determinación R² = 0.0% indica que **la lluvia no explica la varianza en la mortalidad vial** para el período analizado.
 
La sincronía de tendencias normalizadas confirma visualmente que los picos de lluvia y los picos de mortalidad **no coinciden** a lo largo del año: diciembre, el mes con mayor mortalidad, tiene precipitación baja; mientras que los meses de mayor lluvia (abril–mayo, octubre–noviembre) no presentan los máximos de muertes.
 
> **Conclusión:** la lluvia actúa como un factor contextual pero **no es el determinante principal** de la mortalidad vial en Bogotá. Las causas conductuales tienen mayor peso.
 
---
 
### 2. Distribución mensual de mortalidad
 
**Diciembre es el mes pico** de mortalidad vial. Enero es el mes con menos casos, coincidiendo con la menor precipitación del año.
 
---
 
### 3. Perfil geográfico — Top 10 localidades críticas
 
| Pos. | Localidad | Observación |
| --- | --- | --- |
| 1 | **Kennedy** | Localidad con mayor siniestralidad — extensión territorial y alta densidad vial |
| 2 | Engativá | |
| 3 | Suba | |
| 4 | Ciudad Bolívar | |
| 5 | Fontibón | |
| 6 | Usaquén | |
| 7 | Puente Aranda | |
| 8 | Bosa | |
| 9 | Usme | |
| 10 | Tunjuelito | |
 
---
 
### 4. Actor vial involucrado
 
| Actor vial | % |
| --- | --- |
| **Conductor** | **48.2%** |
| Peatón | 41.8% |
| Pasajero | 8.46% |
| Sin información | ~1.5% |
 
Conductores y peatones concentran el **90% de las víctimas fatales**.
 
---
 
### 5. Franjas horarias más peligrosas
 
La franja **18:00 a 20:59** concentra el mayor número de muertes (~585), seguida de **06:00 a 08:59** (~515) y **21:00 a 23:59** (~510). La noche y las horas pico de movilidad son los momentos de mayor riesgo.
 
| Franja horaria | Muertes aprox. |
| --- | --- |
| 18:00 a 20:59 | ~585 |
| 06:00 a 08:59 | ~515 |
| 21:00 a 23:59 | ~510 |
| 15:00 a 17:59 | ~435 |
| 12:00 a 14:59 | ~425 |
| 03:00 a 05:59 | ~395 |
| 09:00 a 11:59 | ~390 |
| 00:00 a 02:59 | ~290 |
 
---
 
### 6. Causas más comunes
 
| Causa | Posición |
| --- | --- |
| **Desobedecer señales de tránsito** | #1 |
| Exceso de velocidad | #2 |
| Embriaguez (alcohólica y no alcohólica) | #3 |
| Malas condiciones de la vía | #4 |
| Posibles fallas mecánicas | #5 |
| Pasar en semáforo en rojo | #6 |
| Contravía | #7 |
 
---
 
### 7. Distribución por tipo de siniestro
 
| Tipo | % |
| --- | --- |
| **Choque** | **46%** |
| Atropello | 41.9% |
| Volcamiento | 7.21% |
| Caída del ocupante | 1.3% |
| Sin información | 3.32% |
| Caída del vehículo a un precipicio | 0.229% |
 
---
 
## Conclusiones
 
1. **La lluvia no es el factor determinante** de la mortalidad vial en Bogotá: r = -0.018, R² = 0.0%. La hipótesis inicial no se confirma estadísticamente.
2. **Las causas conductuales dominan**: desobedecer señales de tránsito y el exceso de velocidad explican la mayoría de los siniestros fatales.
3. **Kennedy concentra el mayor riesgo territorial** y debería ser priorizada en intervenciones preventivas, junto con Engativá y Suba.
4. **Conductores y peatones** representan el 90% de las víctimas — ambos perfiles requieren estrategias diferenciadas de prevención.
5. **La franja 18:00–20:59** es la más peligrosa, seguida de las horas pico de la mañana — sugiere correlación con el volumen de tráfico más que con la oscuridad.
6. **Choque y atropello** suman el 88% de los tipos de siniestro — dos mecanismos con causas y soluciones distintas.
---
 
## Limitaciones y trabajo futuro
 
* Incorporar datos de volumen de tráfico por localidad para controlar por exposición
* Analizar el efecto de feriados y fines de semana como variable moderadora
* Cruzar precipitación a nivel de localidad con la estación IDEAM más cercana (no solo promedio ciudad)
* Ampliar el período a 2015–2025 una vez se resuelvan las inconsistencias de años específicos
---
 
## Navegación de la wiki
 
* [Home](https://github.com/Grupo-Bavaria/TrancitoBogoflop/wiki)
* [Bitácora procesos de exploración](https://github.com/Grupo-Bavaria/TrancitoBogoflop/wiki/Bit%C3%A1cora---procesos-de-exploraci%C3%B3n)
* [Fuentes de Datos](https://github.com/Grupo-Bavaria/TrancitoBogoflop/wiki/Fuentes-de-Datos)
* [Metodología](https://github.com/Grupo-Bavaria/TrancitoBogoflop/wiki/Metodolog%C3%ADa)