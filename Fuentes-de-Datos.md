# Fuentes de Datos
 
---
 
## Fuente 1 — Mortalidad Vial
 
**Entidad:** Secretaría Distrital de Movilidad (SDM) / Datos Abiertos Bogotá
**Enlace:** https://datosabiertos.bogota.gov.co/dataset/mortalidad-por-accidentes-de-transito
**Archivo usado:** `osb_evento_transporte.csv`
**Separador:** `;` · **Encoding:** `latin-1`
**Período disponible en el dataset:** 2015–2025
**Período usado en el análisis:** 2017–2022 (excluyendo 2019)
**Total de registros analizados:** 12.386 filas · 12.400 víctimas fatales
 
### Columnas del dataset
 
| Columna | Descripción | Ejemplo |
|---------|-------------|---------|
| `CODIGO_LOCALIDAD` | Código numérico de la localidad | `3` |
| `ANO` | Año del hecho | `2017` |
| `casos` | Número de víctimas fatales en el registro | `1` |
| `Sexo` | Sexo de la víctima | `Hombre` |
| `MES_DEL_HECHO` | Mes en texto (minúsculas) | `octubre` |
| `DIA_DEL_HECHO` | Día de la semana | `domingo` |
| `RANGO_DE_HORA_DEL_HECHO_XXX3_HORAS_` | Franja horaria de 3h | `18:00 a 20:59` |
| `CLASE_O_TIPO_DE_ACCIDENTE_DE_TRANSPORTE` | Tipo de accidente | `Choque con otro vehículo` |
| `CIRCUNSTANCIA_DEL_HECHO_DETALLADA` | Causa detallada | `Embriaguez (Alcohólica y no alcohólica)` |
| `CONDICION_DE_LA_VICTIMA_AT_` | Actor vial (rol de la víctima) | `Conductor`, `Peatón`, `Pasajero` |
| `MEDIO_DE_DESPLAZAMIENTO_O_TRANSPORTE` | Vehículo o medio | `Automóvil`, `Motocicleta` |
| `OBJETO_DE_COLISION` | Con qué colisionó | `Camioneta`, `Objeto fijo` |
| `LOCALIDAD` | Nombre de la localidad | `Kennedy` |
| `CICLO_VITAL` | Rango etario de la víctima | `(18 a 28) Juventud` |
| `PERTENENCIA_GRUPAL` | Grupo poblacional especial | `Ninguno` |
| `PERTENENCIA_ETNICA` / `ANCESTRO_RACIAL` | Datos demográficos adicionales | — |
 
### Limitaciones conocidas
- El campo `CIRCUNSTANCIA_DEL_HECHO_DETALLADA` contiene una categoría "Otras circunstancias no especificadas" que concentra una proporción alta de registros, lo que limita el análisis causal.
- El campo `LOCALIDAD` incluye entradas como `"Bogotá"` y `"Sin información"` que fueron excluidas del análisis zonal.
- El año 2019 fue excluido del análisis por inconsistencias identificadas en los datos de ese período.
---
 
## Fuente 2 — Precipitación IDEAM
 
**Entidad:** IDEAM — Instituto de Hidrología, Meteorología y Estudios Ambientales
**Enlace:** https://www.datos.gov.co/Ambiente-y-Desarrollo-Sostenible/PRECIPITACIONES-2017-/m84s-22dd
**Archivo generado:** `lluvia_mensual_bogota.csv`
**Período cubierto:** 2017–2022 (excluyendo 2019)
 
### Columnas del dataset original (API)
 
| Columna | Descripción | Ejemplo |
|---------|-------------|---------|
| `codigoestacion` | ID de la estación meteorológica | `21205502` |
| `nombreestacion` | Nombre de la estación | `MISIONES - AUT` |
| `fechaobservacion` | Fecha y hora de la medición | `2019-01-16T21:15:00.000` |
| `valorobservado` | Precipitación registrada (mm) | `0.80` |
| `departamento` | Departamento de la estación | `BOGOTA D.C.` |
| `municipio` | Municipio de la estación | `BOGOTA` |
| `latitud` / `longitud` | Coordenadas geográficas | `4.54` / `-74.44` |
| `descripcionsensor` | Tipo de sensor | `Precipitacion` |
| `unidadmedida` | Unidad | `mm` |
 
### Columnas del archivo procesado (`lluvia_mensual_bogota.csv`)
 
| Columna | Descripción |
|---------|-------------|
| `mes_anio` | Fecha del mes (primer día) |
| `precipitacion_mm` | Suma de mm registrados ese mes en Bogotá D.C. |
| `num_registros` | Cantidad de mediciones en ese mes |
| `anio` | Año extraído |
| `mes` | Número de mes (1–12) |
 
### Estrategia de descarga
 
El dataset original tiene ~200 millones de filas a nivel nacional. Para evitar descargar todo el archivo, se usó la **API Socrata con agregación SoQL**, filtrando solo `BOGOTA D.C.` y agrupando por mes, resultando en ~60 filas (12 meses × 5 años analizados).
 
```python
params = {
    "$select": "date_trunc_ym(fechaobservacion) AS mes_anio, SUM(valorobservado) AS precipitacion_mm, COUNT(*) AS num_registros",
    "$where": "departamento='BOGOTA D.C.' AND fechaobservacion >= '2017-01-01T00:00:00' AND fechaobservacion <= '2025-12-31T23:59:59'",
    "$group": "date_trunc_ym(fechaobservacion)",
    "$order": "date_trunc_ym(fechaobservacion)",
    "$limit": 200
}
```
 
### Limitaciones conocidas
- Los datos están organizados por **estación meteorológica** (puntos geográficos), no por localidad. Se usó el promedio de todas las estaciones de Bogotá D.C. como valor representativo de la ciudad.
- La distribución espacial de las estaciones no es uniforme en todas las localidades.

---

## Navegación de la wiki

- [Home](https://github.com/Grupo-Bavaria/TrancitoBogoflop/wiki)
- [Bitácora procesos de exploración](https://github.com/Grupo-Bavaria/TrancitoBogoflop/wiki/Bit%C3%A1cora---procesos-de-exploraci%C3%B3n)
- [Metodología](https://github.com/Grupo-Bavaria/TrancitoBogoflop/wiki/Metodolog%C3%ADa)
- [Resultados](https://github.com/Grupo-Bavaria/TrancitoBogoflop/wiki/Resultados)