## [MS7](https://github.com/Juanin6/wiki-breakpoint-G35/wiki/MS7)

## General Architecture
<img width="1025" height="497" alt="General Architecture" src="https://github.com/user-attachments/assets/60fc9976-24ab-4f42-b334-c8f3c70804ec" />

## UML Diagram
![UML Diagram](https://github.com/Juanin6/wiki-breakpoint-G35/blob/main/diagrama.png)

## Architectural design rationale

Las decisiones de arquitectura buscan un balance entre rapidez de desarrollo, mantenibilidad y escalabilidad para una plataforma de reservas por horas.

- **Front-end móvil (Kotlin + Jetpack Compose)**: Permite iteración rápida de UI, navegación declarativa y manejo de estado sencillo. Compose facilita componentes reutilizables (tarjetas de espacios, formularios de auth) y animaciones con menos código imperativo.
- **Back-end (NestJS + TypeORM + PostgreSQL)**: Nest promueve modularidad y patrones claros (controllers, services, guards). TypeORM simplifica relaciones ricas (User ↔ Booking ↔ Space) y consultas como disponibilidad por rangos [start, end]. PostgreSQL aporta integridad y tipos fuertes (decimal, enum) para precios/estados.
- **Autenticación (JWT + Passport)**: Tokens firmados, stateless. Interceptor en el cliente para manejar 401 de forma centralizada (redirigir a Login) y DataStore para persistir la sesión.
- **Modelo de dominio orientado a reservas**: `Booking` con `slot_start/slot_end`, `status` y vínculos hacia `Space`/`User`. Esto habilita lógica de solapamiento, cálculo de totales, métricas de demanda por hora y auditoría (EventLog).
- **Disponibilidad y búsqueda**: Endpoint `/space/available` hace join con `bookings` para excluir solapes. El cliente filtra localmente por texto y puede ordenar (precio/relevancia).
- **Integración Maps/Geocoding (Google Maps)**: Render del mapa y marcadores en cliente; geocodificación/rutas se pueden hacer vía APIs de Google o a través de un proxy backend para control de cuotas.
- **Observabilidad y DX**: Logs estructurados en servicios críticos (Auth/Booking) y manejo explícito de errores (409, 400, 401). `.env` para secretos (JWT, DB) y `network_security_config` en Android para desarrollo local.
- **Trade-offs clave**:
  - Se prioriza velocidad de entrega (calculo de “horas populares” en cliente a partir de `bookings` de `/space/:id`). A futuro puede moverse al backend como agregado/materialized view para eficiencia.
  - Geodatos opcionales (`geo`) en Space; si faltan coordenadas exactas, el cliente degrada funcionalidad (sin marcador) sin romper la UX.

## Business Questions (BQ)

Las BQ guían la evolución del producto y la priorización de features. Se muestran con formato amigable y propuesta de visualización.

### Lista priorizada

- **Q3 – Uso de filtros**: ¿Qué filtros (silencio, precio, proximidad, Wi‑Fi, limpieza) se usan más al buscar?  
  - **Tipo**: 2/4/*  
  - **Fuente**: eventos de búsqueda/telemetría en app  
  - **Vista sugerida**: barras horizontales por filtro + tendencia semanal

- **Q2 – Volumen y duración**: ¿Cuántas reservas por semana y duración promedio?  
  - **Tipo**: 2/4/*  
  - **Fuente**: `booking.slot_start/slot_end` confirmadas  
  - **Vista**: serie temporal semanal + boxplot de duración

- **Q4 – Cancelaciones por franja**: ¿En qué momento del día (mañana/medio día/tarde/noche) se cancelan más?  
  - **Tipo**: 2/4/*  
  - **Fuente**: `booking.status = CANCELLED`  
  - **Vista**: barras apiladas por franja horaria

- **Q7 – Funcionalidades menos usadas**: ¿Qué features (extender, compartir, reviews, chat) deben simplificarse o retirarse?  
  - **Tipo**: 2/3/*  
  - **Fuente**: eventos de uso por feature  
  - **Vista**: ranking con umbral de decisión y nota de impacto

- **Q11 – Patrones de demanda**: ¿Qué patrones existen por día de semana y franja (picos de uso)?  
  - **Tipo**: 2/4/*  
  - **Fuente**: `booking` confirmadas  
  - **Vista**: heatmap día × hora y top‑hours (mini‑barras)

- **Q13 – Segmentos que más reservan**: ¿Qué segmentos (carrera, semestre, edad) reservan más y sus preferencias?  
  - **Tipo**: 2  
  - **Fuente**: perfil de usuario + reservas  
  - **Vista**: barras agrupadas por segmento + atributos preferidos

### Resumen tabular

| BQ | Pregunta corta | Fuente principal | Visualización |
|---|---|---|---|
| Q3 | Uso de filtros | Telemetría de búsqueda | Barras + tendencia |
| Q2 | Reservas/semana y duración | Booking | Serie temporal + boxplot |
| Q4 | Cancelaciones por franja | Booking (status) | Barras apiladas |
| Q7 | Features menos usadas | Telemetría de features | Ranking con umbral |
| Q11 | Picos día×hora | Booking | Heatmap + top‑hours |
| Q13 | Segmentos top | User + Booking | Barras agrupadas |

> Nota: En el cliente ya se muestra “Horas más reservadas” por espacio (mini‑barras), calculadas a partir de `bookings` de `/space/:id`. Este mismo agregado puede exponerse en backend para dashboards.

### Pipeline to answer business questions

To address the business questions, we designed a data pipeline that follows these steps:

Data source: The process begins with the databases, which store the raw operational data.

Data transformation: The data is then processed and transformed in BigQuery, where it is periodically refreshed through direct connections to the database. In BigQuery, we execute SQL queries to clean, transform, and prepare the data needed to answer each business question. The results are stored in dedicated views or tables.

Data visualization: Finally, these tables are consumed in Power BI, where visual reports and dashboards are created to display insights and effectively answer the business questions.

Transfer data from database to BigQuery
<img width="1200" height="250" alt="Transfer data" src="https://github.com/user-attachments/assets/b5369335-c2d7-49cd-9279-37d5e53b3005" />
Transformation of data
<img width="1200" height="300" alt="Transformation process" src="https://github.com/user-attachments/assets/c92dc7bb-5a3b-4ad7-9da9-de9c8681e624" />
Transformed data
<img width="1000" height="270" alt="Transformed data" src="https://github.com/user-attachments/assets/65a3a5e3-672a-4ee4-83b0-cfd1ddec6f62" />
Data visualization in Power BI


#### Some transformations (Shorter transformations)

- For business question 2
```
CREATE OR REPLACE VIEW `breakpoints.supabase_data.vw_q2` AS
SELECT
  FORMAT_DATE('%G-W%V', DATE(DATETIME(TIMESTAMP(slot_start), "America/Bogota"))) AS iso_week,
  COUNT(*) AS reservations,
  AVG(TIMESTAMP_DIFF(TIMESTAMP(DATETIME(TIMESTAMP(slot_end),   "America/Bogota")), TIMESTAMP(DATETIME(TIMESTAMP(slot_start), "America/Bogota")), MINUTE)) AS avg_duration_min
FROM `breakpoints.supabase_data.booking`
GROUP BY iso_week
ORDER BY iso_week;
```

- For business question 4
```
CREATE OR REPLACE VIEW `breakpoints.supabase_data.vw_q4` AS
WITH c AS (
  SELECT DATETIME(TIMESTAMP(timestamp), "America/Bogota") AS cancel_dt
  FROM `breakpoints.supabase_data.event_log`
  WHERE LOWER(event_type) IN ('booking_canceled','reservation_canceled')
)
SELECT
  CASE
    WHEN EXTRACT(HOUR FROM cancel_dt) BETWEEN 5  AND 11 THEN 'morning'
    WHEN EXTRACT(HOUR FROM cancel_dt) BETWEEN 12 AND 13 THEN 'midday'
    WHEN EXTRACT(HOUR FROM cancel_dt) BETWEEN 14 AND 18 THEN 'afternoon'
    ELSE 'night'
  END AS daypart,
  COUNT(*) AS cancellations
FROM c
GROUP BY daypart
ORDER BY cancellations DESC;
```

- For business question 7
```
CREATE OR REPLACE VIEW `breakpoints.supabase_data.vw_q7` AS
WITH e AS (
  SELECT
    LOWER(event_type) AS et,
    LOWER(JSON_VALUE(payload, '$.action')) AS action
  FROM `breakpoints.supabase_data.event_log`
),
mapped AS (
  SELECT
    CASE
      WHEN et IN ('extend_booking','extend-booking') OR action IN ('extend booking','extend_booking') THEN 'extend booking'
      WHEN et IN ('share_link','share-link')         OR action IN ('share link','share_link')         THEN 'share link'
      WHEN et IN ('review_created','review','reviews','review_submitted') OR action IN ('reviews','review') THEN 'reviews'
      WHEN et IN ('chat_with_host','chat','message_sent') OR action IN ('chat with host','chat')      THEN 'chat with host'
    END AS feature_name
  FROM e
)
SELECT feature_name, COUNT(*) AS uses
FROM mapped
WHERE feature_name IS NOT NULL
GROUP BY feature_name
ORDER BY uses ASC;
```

- For business question 11
```
CREATE OR REPLACE VIEW `breakpoints.supabase_data.vw_q11` AS
WITH rr AS (
  SELECT DATETIME(TIMESTAMP(slot_start), "America/Bogota") AS start_dt
  FROM `breakpoints.supabase_data.booking`
  WHERE slot_start IS NOT NULL
)
SELECT
  FORMAT_DATE('%A', DATE(start_dt)) AS weekday,
  CASE
    WHEN EXTRACT(HOUR FROM start_dt) BETWEEN 5  AND 11 THEN 'morning'
    WHEN EXTRACT(HOUR FROM start_dt) BETWEEN 12 AND 13 THEN 'midday'
    WHEN EXTRACT(HOUR FROM start_dt) BETWEEN 14 AND 18 THEN 'afternoon'
    ELSE 'night'
  END AS daypart,
  COUNT(*) AS reservations
FROM rr
GROUP BY weekday, daypart
ORDER BY reservations DESC;
```

- For business question 13
```
CREATE OR REPLACE VIEW `breakpoints.supabase_data.vw_q13` AS
WITH prof AS (
  SELECT
    el.userId,
    ANY_VALUE(JSON_VALUE(COALESCE(JSON_EXTRACT_SCALAR(el.payload,'$'), el.payload), '$.profile.major')) AS major,
    ANY_VALUE(SAFE_CAST(JSON_VALUE(COALESCE(JSON_EXTRACT_SCALAR(el.payload,'$'), el.payload), '$.profile.semester') AS INT64)) AS semester,
    ANY_VALUE(SAFE_CAST(JSON_VALUE(COALESCE(JSON_EXTRACT_SCALAR(el.payload,'$'), el.payload), '$.profile.age') AS INT64)) AS age,
    AVG(SAFE_CAST(JSON_VALUE(COALESCE(JSON_EXTRACT_SCALAR(el.payload,'$'), el.payload), '$.satisfaction') AS FLOAT64)) AS avg_sat
  FROM `breakpoints.supabase_data.event_log` el
  WHERE LOWER(el.event_type) IN ('survey_submitted','profile_updated','user_profile')
    AND COALESCE(JSON_EXTRACT_SCALAR(el.payload,'$'), el.payload) IS NOT NULL
  GROUP BY el.userId
),

b AS (
  SELECT userId
  FROM `breakpoints.supabase_data.booking`
),

filt_cnt_user AS (
  WITH filt_raw AS (
    SELECT
      el.userId,
      LOWER(COALESCE(JSON_VALUE(f,'$'), LOWER(REPLACE(f, '"', '')))) AS filter_name
    FROM `breakpoints.supabase_data.event_log` el,
         UNNEST(IFNULL(JSON_EXTRACT_ARRAY(COALESCE(JSON_EXTRACT_SCALAR(el.payload,'$'), el.payload), '$.filters'), [])) AS f
    WHERE LOWER(el.event_type) IN ('search','search_filters','search_applied')
      AND COALESCE(JSON_EXTRACT_SCALAR(el.payload,'$'), el.payload) IS NOT NULL
      AND el.userId IS NOT NULL
  )
  SELECT
    userId,
    CASE WHEN filter_name IN ('wi-fi','wi fi','wifi') THEN 'wifi' ELSE filter_name END AS filter_name,
    COUNT(*) AS cnt
  FROM filt_raw
  WHERE filter_name IS NOT NULL AND filter_name <> ''
  GROUP BY userId, filter_name
),

seg AS (
  SELECT
    p.userId,
    p.major,
    p.semester,
    CAST(FLOOR(p.age/5)*5 AS INT64) AS age_bin_start
  FROM prof p
),

seg_bookers AS (
  SELECT s.major, s.semester, s.age_bin_start, COUNT(*) AS reservations
  FROM b
  JOIN seg s USING (userId)
  GROUP BY s.major, s.semester, s.age_bin_start
),

seg_filter_totals AS (
  SELECT
    s.major, s.semester, s.age_bin_start,
    f.filter_name,
    SUM(f.cnt) AS total_uses
  FROM seg s
  JOIN filt_cnt_user f USING (userId)
  GROUP BY s.major, s.semester, s.age_bin_start, f.filter_name
),

seg_top AS (
  SELECT
    major, semester, age_bin_start, filter_name, total_uses,
    ROW_NUMBER() OVER (PARTITION BY major, semester, age_bin_start ORDER BY total_uses DESC) AS rn
  FROM seg_filter_totals
)

SELECT
  sb.major,
  sb.semester,
  sb.age_bin_start,
  sb.reservations,
  AVG(p.avg_sat) AS avg_satisfaction,
  MAX(IF(st.rn = 1, st.filter_name, NULL)) AS top_filter_1,
  MAX(IF(st.rn = 2, st.filter_name, NULL)) AS top_filter_2,
  MAX(IF(st.rn = 3, st.filter_name, NULL)) AS top_filter_3
FROM seg_bookers sb
LEFT JOIN prof p
  ON p.major = sb.major
  AND p.semester = sb.semester
  AND CAST(FLOOR(p.age/5)*5 AS INT64) = sb.age_bin_start
LEFT JOIN seg_top st
  ON st.major = sb.major
  AND st.semester = sb.semester
  AND st.age_bin_start = sb.age_bin_start
  AND st.rn <= 3
GROUP BY sb.major, sb.semester, sb.age_bin_start, sb.reservations
ORDER BY sb.reservations DESC
LIMIT 100;
```
#### Dashboard in power bi
[View Power BI dashboard](https://uniandes-my.sharepoint.com/:u:/g/personal/j_duartey_uniandes_edu_co/Eahd_ew9TQROhm5-AFo3VBUBbSRAA0-foQ-w7se796-7Ug?e=3egn9C)
