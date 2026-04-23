# Fuentes de Datos

## Fuente 1 — Mortalidad Vial

**Entidad:** Secretaría Distrital de Movilidad (SDM) / Datos Abiertos Bogotá  
**Enlace:** https://datosabiertos.bogota.gov.co/dataset/mortalidad-por-accidentes-de-transito  
**Período cubierto:** 2017–2022 (se excluye 2019 por datos erróneos identificados en el período)  
**Formato:** CSV

### Variables clave

| Variable | Descripción |
|----------|-------------|
| `localidad` | Localidad de Bogotá donde ocurrió el accidente |
| `fecha` | Fecha exacta del evento |
| `franja_horaria` | Franja del día (madrugada, mañana, tarde, noche) |
| `actor_vial` | Peatón, ciclista, motociclista o conductor |
| `circunstancia` | Causa o circunstancia del accidente |
| `victimas_fatales` | Número de fallecidos por evento |

### Limitaciones conocidas
- Categorías abiertas como "otras circunstancias" concentran una proporción alta de registros, 
  lo que dificulta el análisis por causa.
- Año 2019 excluido por inconsistencias identificadas en los datos.

---

## Fuente 2 — Precipitación IDEAM

**Entidad:** IDEAM — Instituto de Hidrología, Meteorología y Estudios Ambientales  
**Enlace:** https://www.datos.gov.co/Ambiente-y-Desarrollo-Sostenible/PRECIPITACIONES-2017-/m84s-22dd  
**Período cubierto:** 2017 en adelante  
**Formato:** CSV vía API Socrata

### Variables clave

| Variable | Descripción |
|----------|-------------|
| `codigoestacion` | Identificador de estación meteorológica |
| `nombreestacion` | Nombre de la estación |
| `fechaobservacion` | Fecha y hora de la medición |
| `valorobservado` | Precipitación registrada (mm) |
| `departamento` | Departamento donde se ubica la estación |
| `municipio` | Municipio donde se ubica la estación |
| `latitud` / `longitud` | Coordenadas geográficas de la estación |

### Estrategia de descarga
Dado el volumen del dataset (~200 millones de filas a nivel nacional), se utilizó la 
**API Socrata con filtros SoQL** para descargar únicamente registros de `BOGOTA D.C.` 
y agregarlos mensualmente, evitando la descarga completa.

```python
# Consulta usada para extracción
params = {
    "$select": "date_trunc_ym(fechaobservacion) AS mes_anio, SUM(valorobservado) AS precipitacion_mm",
    "$where": "departamento='BOGOTA D.C.' AND fechaobservacion >= '2017-01-01T00:00:00'",
    "$group": "date_trunc_ym(fechaobservacion)",
    "$order": "date_trunc_ym(fechaobservacion)"
}
```

### Limitaciones conocidas
- Los datos están organizados por **estación** (puntos geográficos), no por localidad. 
  Se asignó a cada localidad la estación IDEAM más cercana según coordenadas.
- La distancia entre estaciones y centroides de localidad varía; se documenta como limitación metodológica.