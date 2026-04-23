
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
> Las localidades con mayor actividad vial nocturna y de fin de semana presentan mortalidad más
> alta en octubre, sugiriendo que la lluvia actúa como factor agravante sobre condiciones de riesgo
> preexistentes (alta circulación, velocidad excesiva e infraestructura deteriorada), generando una
> interacción que eleva la siniestralidad fatal de forma diferencial por territorio, actor vial y franja horaria.

---


## Fuentes de datos

| # | Fuente | Descripción | Enlace |
|---|--------|-------------|--------|
| 1 | SDM / Datos Abiertos Bogotá | Mortalidad vial 2015–2025 | [[Dataset](https://datosabiertos.bogota.gov.co/dataset/mortalidad-por-accidentes-de-transito)](https://datosabiertos.bogota.gov.co/dataset/mortalidad-por-accidentes-de-transito) |
| 2 | IDEAM / Datos Abiertos Colombia | Precipitaciones históricas por estación en Bogotá D.C. | [[Dataset](https://www.datos.gov.co/Ambiente-y-Desarrollo-Sostenible/PRECIPITACIONES-2017-/m84s-22dd)](https://www.datos.gov.co/Ambiente-y-Desarrollo-Sostenible/PRECIPITACIONES-2017-/m84s-22dd) |

---

## Metodología (resumen)

1. **Limpieza y estandarización** de fechas, variables y zonas en ambas fuentes
2. **Análisis exploratorio** de distribución mensual, zonal y por actor vial de la mortalidad
3. **Integración de datos** — cruce de mortalidad y precipitación usando `año-mes` como llave
4. **Análisis de correlación** — precipitación vs. muertes por mes
5. **Visualización** — tendencias, distribución territorial y análisis por temporada de lluvias

> Para el detalle completo ver las páginas [Fuentes de Datos](https://github.com/Grupo-Bavaria/TrancitoBogoflop/wiki/Fuentes-de-Datos) y [Metodología](https://github.com/Grupo-Bavaria/TrancitoBogoflop/wiki/Metodolog%C3%ADa).

---

## Herramientas

`Python` · `Excel` · `GitHub`

---

## Navegación de la wiki

- [Bitácora procesos de exploración] (https://github.com/Grupo-Bavaria/TrancitoBogoflop/wiki/Bit%C3%A1cora---procesos-de-exploraci%C3%B3n)
- [Fuentes de Datos](https://github.com/Grupo-Bavaria/TrancitoBogoflop/wiki/Fuentes-de-Datos)
- [Metodología](https://github.com/Grupo-Bavaria/TrancitoBogoflop/wiki/Metodolog%C3%ADa)
- [Resultados](https://github.com/Grupo-Bavaria/TrancitoBogoflop/wiki/Resultados)