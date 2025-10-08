## [MS7](https://github.com/Juanin6/wiki-breakpoint-G35/wiki/MS7)

## General Architecture
<img width="1025" height="497" alt="General Architecture" src="https://github.com/user-attachments/assets/60fc9976-24ab-4f42-b334-c8f3c70804ec" />

## UML Diagram
![UML Diagram](https://github.com/Juanin6/wiki-breakpoint-G35/blob/main/diagrama.png)

## Architectural design rationale

1. Mobile App Architecture (MVVM + Repository)
![Mermaid Chart - Create complex, visual diagrams with text  A smarter way of creating diagrams -2025-10-05-031110](https://github.com/user-attachments/assets/dba0073d-f0da-4795-b85a-8c7864ae1652)
**Rationale:**
- Separates UI, state, and data access so screens stay dumb and testable.

- ViewModels expose reactive state; Repositories hide API/cache changes.

- Enables offline-first later (local cache) without touching UI.

2. Backend Architecture (NestJS, REST API + Patterns)
![Mermaid Chart - Create complex, visual diagrams with text  A smarter way of creating diagrams -2025-10-05-032420](https://github.com/user-attachments/assets/55f853f2-736b-47ff-a390-4e45f5d7be8a)

**Rationale:**
- Modules isolate domains (Users, Spaces, Booking) and scale independently.

- Adapters + Circuit Breakers shield flaky SSO/geo, keeping core stable.

- Outbox/CQRS/Saga ensure consistent bookings under load and failures.

3.State Pattern – Booking State Model

<img width="490" height="615" alt="image" src="https://github.com/user-attachments/assets/0e58c088-e20e-4172-91c7-dcabadf91a6a" />

**Rationale:** 
- Encodes valid transitions (PENDING→CONFIRMED→CANCELLED/REFUNDED).

- Prevents illegal operations (e.g., issuing access before confirm).

- Simplifies audits and recovery by making status a single source of truth.


4.Credentials Model (Factory Pattern – Access)
![Mermaid Chart - Create complex, visual diagrams with text  A smarter way of creating diagrams -2025-10-05-033020](https://github.com/user-attachments/assets/b26e5973-5627-4dea-86d5-6e1872d86132)

**Rationale:** 
- Centralizes NFC/PIN creation with uniform validation/expiry rules.

- Swaps implementations (e.g., different lock vendors) without touching callers.

- Improves security by standardizing hashing, TTLs, and revocation.


5. Repository Model (Repository Pattern)

![Mermaid Chart - Create complex, visual diagrams with text  A smarter way of creating diagrams -2025-10-05-033117](https://github.com/user-attachments/assets/31c43ca2-e8eb-41bf-a8d6-58686604807a)

**Rationale:**

- Abstracts persistence (Postgres/API) behind interfaces.

- Enables unit tests with in-memory fakes and easy migrations later.

- Keeps business logic independent from transport/storage details.

Architectural decisions look for a balance between fast development , mantenability for the app.

Mobile front-end (Kotlin + Jetpack Compose): Enables fast UI iteration, declarative navigation, and simple state handling. Compose allows reusable components (space cards, auth forms) and smooth animations with less imperative code.

Back-end (NestJS + TypeORM + PostgreSQL): Nest promotes modularity and clear patterns (controllers, services, guards). TypeORM simplifies rich relationships (User ↔ Booking ↔ Space) and queries like availability by ranges [start, end]. PostgreSQL provides integrity and strong types (decimal, enum) for prices and statuses.

Authentication (JWT + Passport): Signed, stateless tokens. Client interceptor handles 401s centrally (redirects to Login), and DataStore persists the session locally.

Domain model oriented to bookings: Booking includes slot_start/slot_end, status, and links to Space/User. This enables overlap logic, total calculations, demand metrics by hour, and auditing via EventLog.

Availability and search: The /space/available endpoint joins with bookings to exclude overlaps. The client performs local text filtering and allows sorting (price/relevance).

Maps/Geocoding integration (Google Maps): Renders map and markers on the client; geocoding/routes can be done via Google APIs or through a backend proxy for quota control.

Observability and DX: Structured logs in critical services (Auth/Booking) and explicit error handling (409, 400, 401). .env stores secrets (JWT, DB), and network_security_config in Android enables local development.

Key trade-offs:

Delivery speed is prioritized (calculation of “popular hours” on the client based on bookings from /space/:id). In the future, this can move to the backend as an aggregate/materialized view for efficiency.

Optional geodata (geo) in Space; if exact coordinates are missing, the client gracefully degrades (no marker) without breaking UX.

## Business Questions (BQ)

The BQs guide product evolution and feature prioritization. They are displayed with a friendly format and suggested visualization.

## **Prioritized list**

**Q3 – Filter usage: Which filters (silence, price, proximity, Wi-Fi, cleanliness) are used the most when searching?**

Type: 2/4/*

Source: search events / app telemetry

Suggested view: horizontal bars per filter + weekly trend

**Q2 – Volume and duration: How many bookings per week and what is the average duration?**

Type: 2/4/*

Source: confirmed booking.slot_start/slot_end

View: weekly time series + duration boxplot

**Q4 – Cancellations by time slot: At what time of day (morning / noon / afternoon / night) do cancellations occur most frequently?**

Type: 2/4/*

Source: booking.status = CANCELLED

View: stacked bars by time slot

**Q7 – Least used features: Which features (extend, share, reviews, chat) should be simplified or removed?**

Type: 2/3/*

Source: usage events per feature

View: ranking with decision threshold and impact note

**Q11 – Demand patterns: What usage patterns exist by day of the week and time slot (peak usage)?**

Type: 2/4/*

Source: confirmed booking

View: day × hour heatmap and top-hours (mini-bars)

**Q13 – Top booking segments: Which segments (major, semester, age) book the most and what are their preferences?**

Type: 2

Source: user profile + bookings

View: grouped bars by segment + preferred attributes

### Summary

| BQ | Short question | Main source | Visualization |
|----|----------------|--------------|----------------|
| Q3 | Filter usage | Search telemetry | Bars + trend |
| Q2 | Bookings/week and duration | Booking | Time series + boxplot |
| Q4 | Cancellations by slot | Booking (status) | Stacked bars |
| Q7 | Least used features | Feature telemetry | Ranking with threshold |
| Q11 | Day×hour peaks | Booking | Heatmap + top-hours |
| Q13 | Top segments | User + Booking | Grouped bars |


> Note: The client already displays “Most booked hours” per space (mini-bars), calculated from bookings of /space/:id. This same aggregate can be exposed in the backend for dashboards.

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


#### Dashboard in power bi
[View Power BI dashboard](https://uniandes-my.sharepoint.com/:u:/g/personal/j_duartey_uniandes_edu_co/Eahd_ew9TQROhm5-AFo3VBUBbSRAA0-foQ-w7se796-7Ug?e=3egn9C)


## Ethic video:
https://drive.google.com/drive/folders/1F2A7uUh9AE_pIOp4QuvS0CcdxVMoxsHi?usp=sharing
