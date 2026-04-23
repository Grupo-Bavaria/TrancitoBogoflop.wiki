# Equipo Bavaria — Bogotá Datajam 2026

## Propuesta

Este proyecto analiza la relación entre la **mortalidad por accidentes de tránsito en Bogotá** 
y la **temporada de lluvias**, buscando entender si la lluvia actúa como factor agravante del 
riesgo vial y cómo ese riesgo se distribuye según la localidad, el tipo de actor vial y el 
momento del día.

**Pregunta de análisis:**
> ¿Existe una asociación entre la temporada de lluvias y el incremento de la mortalidad vial 
> en Bogotá entre 2017 y 2022, y qué localidades, actores viales y franjas horarias concentran ese riesgo?

**Hipótesis preliminar:**
Las localidades con mayor actividad vial nocturna y de fin de semana presentan mortalidad más 
alta en octubre, sugiriendo que la lluvia actúa como factor agravante sobre condiciones de riesgo 
preexistentes (alta circulación, velocidad excesiva e infraestructura deteriorada), generando una 
interacción que eleva la siniestralidad fatal de forma diferencial por territorio, actor vial y franja horaria.

---

## Fuentes de datos

| Fuente | Descripción | Enlace |
|--------|-------------|--------|
| SDM / Datos Abiertos Bogotá | Mortalidad vial 2017–2022 | [Dataset](https://datosabiertos.bogota.gov.co/dataset/mortalidad-por-accidentes-de-transito) |
| IDEAM / Datos Abiertos Colombia | Precipitaciones históricas por estación | [Dataset](https://www.datos.gov.co/Ambiente-y-Desarrollo-Sostenible/PRECIPITACIONES-2017-/m84s-22dd) |

---

## Metodología

1. **Limpieza y estandarización** de fechas, variables y zonas en ambas fuentes
2. **Análisis exploratorio** de horarios, distribución zonal y frecuencia de muertes por mes
3. **Integración de datos** — cruce de mortalidad y precipitaciones usando `año-mes` como llave
4. **Visualización** — tendencias, distribución territorial y análisis por temporada de lluvias

---

## Herramientas

`Python` · `Excel` · `GitHub`