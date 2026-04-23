# Fuentes de Datos
 
---
 
## Fuente 1 — Mortalidad Vial
 
**Entidad:** Secretaría Distrital de Movilidad (SDM) / Datos Abiertos Bogotá
**Enlace:** https://datosabiertos.bogota.gov.co/dataset/mortalidad-por-accidentes-de-transito
**Archivo usado:** `osb_evento_transporte.csv`
**Separador:** `;` · **Encoding:** `latin-1`
**Período disponible en el dataset:** 2015–2025
**Período usado en el análisis:** 2017–2022 (excluyendo 2019)
**Total de víctimas fatales analizadas:** 5.248
 
### Columnas del dataset
 
| Columna | Descripción | Ejemplo |
| --- | --- | --- |
| `CODIGO_LOCALIDAD` | Código numérico de la localidad | `3` |
| `ANO` | Año del hecho | `2017` |
| `casos` | Número de víctimas fatales en el registro | `1` |
| `Sexo` | Sexo de la víctima | `Hombre` |
| `MES_DEL_HECHO` | Mes en texto (minúsculas) | `diciembre` |
| `DIA_DEL_HECHO` | Día de la semana | `domingo` |
| `RANGO_DE_HORA_DEL_HECHO_XXX3_HORAS_` | Franja horaria de 3h | `18:00 a 20:59` |
| `CLASE_O_TIPO_DE_ACCIDENTE_DE_TRANSPORTE` | Tipo de accidente | `Choque con otro vehículo` |
| `CIRCUNSTANCIA_DEL_HECHO_DETALLADA` | Causa detallada | `Desobedecer señales de tránsito` |
| `CONDICION_DE_LA_VICTIMA_AT_` | Actor vial (rol de la víctima) | `Conductor`, `Peatón`, `Pasajero` |
| `MEDIO_DE_DESPLAZAMIENTO_O_TRANSPORTE` | Vehículo o medio | `Automóvil`, `Motocicleta` |
| `OBJETO_DE_COLISION` | Con qué colisionó | `Camioneta`, `Objeto fijo` |
| `LOCALIDAD` | Nombre de la localidad | `Kennedy` |
| `CICLO_VITAL` | Rango etario de la víctima | `(18 a 28) Juventud` |
| `PERTENENCIA_GRUPAL` | Grupo poblacional especial | `Ninguno` |
| `PERTENENCIA_ETNICA` / `ANCESTRO_RACIAL` | Datos demográficos adicionales | — |
 
### Limitaciones conocidas
 
* El campo `CIRCUNSTANCIA_DEL_HECHO_DETALLADA` contiene una categoría "Otras circunstancias no especificadas" que concentra una proporción alta de registros, lo que limita el análisis causal.
* El campo `LOCALIDAD` incluye entradas como `"Bogotá"` y `"Sin información"` que fueron excluidas del análisis zonal.
* El año 2019 fue excluido del análisis por inconsistencias identificadas en los datos de ese período.
---
 
## Fuente 2 — Precipitación IDEAM
 
**Entidad:** IDEAM — Instituto de Hidrología, Meteorología y Estudios Ambientales
**Enlace:** https://www.datos.gov.co/Ambiente-y-Desarrollo-Sostenible/PRECIPITACIONES-2017-/m84s-22dd
**Archivo generado:** `lluvia_mensual_bogota.csv`
**Período cubierto:** 2017–2022 (excluyendo 2019)
 
### Columnas del dataset original (API)
 
| Columna | Descripción | Ejemplo |
| --- | --- | --- |
| `CodigoEstacion` | ID de la estación meteorológica | `21205710` |
| `CodigoSensor` | Código del sensor | `240` |
| `FechaObservacion` | Fecha y hora de la medición (~cada 10 min) | `2022 Dec 30 05:00:00 PM` |
| `ValorObservado` | Precipitación registrada en el intervalo (mm) | `2,8` |
| `NombreEstacion` | Nombre de la estación | `JARDIN BOTANICO - AUT` |
| `Departamento` | Departamento de la estación | `BOGOTA` |
| `Municipio` | Municipio de la estación | `BOGOTA, D.C` |
| `Latitud` / `Longitud` | Coordenadas geográficas | `4,669` / `-74,102` |
| `DescripcionSensor` | Tipo de sensor | `Precipitacion` |
| `UnidadMedida` | Unidad | `mm` |
 
### Columnas del archivo procesado (`lluvia_mensual_bogota.csv`)
 
| Columna | Descripción |
| --- | --- |
| `anio` | Año |
| `mes` | Número de mes (1–12) |
| `precipitacion_mm` | Precipitación mensual calculada (mm) |
 
### Estrategia de descarga y agregación
 
El dataset original tiene ~200 millones de filas a nivel nacional, con lecturas cada ~10 minutos por estación. Para obtener datos mensuales de Bogotá se siguió este proceso:
 
1. Descarga año por año vía **API Socrata**, filtrando `departamento='BOGOTA D.C.'`, con páginas de 25.000 filas y reintentos automáticos ante cortes de conexión.
2. **Cada fila = mm caídos en ~10 minutos** (pluviómetro de cubeta basculante).
3. **Paso 1 — lecturas → día por estación:** suma de todos los intervalos del día para cada estación.
4. **Paso 2 — promedio entre estaciones por día:** evita inflar valores en días con más estaciones activas.
5. **Paso 3 — suma de días → mes:** precipitación mensual representativa de Bogotá D.C.
### Limitaciones conocidas
 
* Los datos están organizados por **estación meteorológica** (puntos geográficos), no por localidad. Se promedian las estaciones activas de Bogotá D.C. como valor representativo de la ciudad.
* La distribución espacial de las estaciones no es uniforme entre localidades.
---
 
## Navegación de la wiki
 
* [Home](https://github.com/Grupo-Bavaria/TrancitoBogoflop/wiki)
* [Bitácora procesos de exploración](https://github.com/Grupo-Bavaria/TrancitoBogoflop/wiki/Bit%C3%A1cora---procesos-de-exploraci%C3%B3n)
* [Metodología](https://github.com/Grupo-Bavaria/TrancitoBogoflop/wiki/Metodolog%C3%ADa)
* [Resultados](https://github.com/Grupo-Bavaria/TrancitoBogoflop/wiki/Resultados)