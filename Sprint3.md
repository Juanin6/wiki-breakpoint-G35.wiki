## Sprint 3 – App Kotlin (Jetpack Compose) + Backend NestJS

### Objetivos del sprint
- Implementar una estrategia de caching en la app para la lista de espacios y exponer orden por precio.
- Incorporar concurrencia (coroutines) para cargar en paralelo espacios y recomendaciones.
- Agregar recomendaciones personalizadas en base al historial del usuario (backend + app).
- Mejorar UX: ocultar lat/long en tarjetas, mostrar precio formateado y botón de filtro de precio.
- Robustez: fallback offline a caché local y unificación de carga con retry/refresh.

---

### Entregables clave

1) Caching en memoria (LruCache) con TTL 5 min
- Implementado en `SpaceRepository` (nivel proceso mediante `companion object`).
- Cachea la respuesta de `GET /space` y expone `getSpacesSortedByPriceCached(forceRefresh: Boolean = false)`.
- TTL 5 minutos; el botón "Actualizar" fuerza red (omitiendo caché).

2) Orden por precio y UI de filtro
- Carga inicial ya llega ordenada por precio ascendente.
- Botón "Precio" (entre "Actualizar" y "Ver mapa") con dos opciones: menor→mayor y mayor→menor (orden local, sin llamadas de red).
- Tarjetas actualizadas: no se muestra geo con lat/long; se muestra precio como `$99 COP` (o "Gratis").

3) Concurrencia con Kotlin Coroutines
- En `ExploreScreen` se ejecutan en paralelo:
  - Carga de espacios (con caché)
  - Carga de perfil (`/auth/profile`) para obtener `user.id`
- Tras obtener el perfil, se solicitan en segundo plano las recomendaciones personalizadas.

4) Recomendaciones personalizadas (backend + app)
- Backend: endpoint `GET /space/recommendations/{userId}` que:
  - Usa el historial reciente de reservas del usuario.
  - Calcula coincidencias por amenities; desempata por mejor `rating_avg` y luego menor `price`.
  - Excluye espacios ya reservados por el usuario.
- App: sección "Recomendados" (LazyRow) con chips que muestran título y precio; navega al detalle.

5) Robustez y offline-first
- Se integró `CacheManager` (caché local simple) como fallback cuando falla la red: si hay datos cacheados previos, se muestran en modo offline.
- Un único método `loadSpaces(forceRefresh)` unifica: caché en memoria, fetch, cacheo local, recomendaciones y retry.

---

### Cambios técnicos (referencia)
- App (Kotlin):
  - `SpaceRepository`: LruCache de `List<SpaceDto>` con TTL y métodos cacheados; `getRecommendations(userId)`.
  - `MainActivity.kt` (Explore):
    - Carga en paralelo con `coroutineScope { async { ... } }`.
    - Sección "Recomendados" (LazyRow) y botón "Precio".
    - `loadSpaces(forceRefresh)` con fallback a `CacheManager` si falla la red.
  - `Api.kt`: `SpaceApi.recommendations(userId)` agregado.
- Backend (NestJS):
  - `space.controller.ts`: rutas `GET /space/sorted`, `GET /space/recommendations/:userId`.
  - `space.service.ts`: lógica de orden por precio y recomendación por amenities + rating.

---

### Cómo correr y probar (dev local)
1) Backend
   - Exportar variables: `JWT_SECRET`, `PORT` (opcional). Por defecto corre en `3000`.
   - `npm run start:dev`

2) App Android
   - En `App/local.properties` definir `BACKEND_BASE_URL`:
     - Emulador AVD: `http://10.0.2.2:3000/`
     - Dispositivo físico: `http://<IP_PC>:3000/`
   - Confirmar `network_security_config.xml` permite esa IP/puerto.
   - Instalar: `./gradlew installDebug`

3) Validaciones
   - Caching: entrar a Explore → ver 1 GET `/space`; volver antes de 5 min → no hay nuevo GET.
   - Filtro de precio: usar botón "Precio" (no dispara red).
   - Concurrencia: al abrir Explore verás en backend casi simultáneos `/space` y `/auth/profile`; luego `/space/recommendations/{userId}`.
   - Offline: tras una carga exitosa, apaga backend y entra a Explore → lista desde caché local; "Actualizar" fallará.

---

### Criterios de aceptación
- La lista principal se muestra ordenada por precio ascendente en la carga inicial.
- Volver a Explore dentro de 5 min no ejecuta un nuevo `GET /space` salvo que se use "Actualizar".
- El botón "Precio" ordena localmente; las tarjetas muestran `$<monto> COP` sin lat/long.
- Recomendaciones aparecen cuando el usuario tiene historial; la sección no rompe la UI si está vacía.
- En ausencia de red, si hubo una carga previa exitosa, se muestran datos offline.

---

### Próximos pasos (propuestos)
- Cachear recomendaciones por `userId` con TTL (evitar llamadas repetidas).
- Memorizar `userId` en memoria para evitar `/auth/profile` en cada entrada a Explore.
- Manejo automático de 401: limpiar token y navegar a Login (UX más clara).
- Documentar en README: matrices de IP/puerto por entorno y troubleshooting de AVD/dispositivo.

## 1. General Sprint Description

In this sprint, key functionalities of the mobile application were developed and improved, integrating advanced eventual connectivity, local storage, multi-threading, and caching strategies.

The main goal was to optimize app performance under real network conditions and enhance user experience, ensuring that critical operations (such as authentication, loading spaces, and recommendations) function properly even without an internet connection.

## 2. Implemented Functionalities 

### 1. Flutter

User authentication with local credential storage (for offline login).

Parallel data loading, including:

- List of available spaces.

- Personalized recommendations.

- Sorting (by price) of spaces using cached data.

- Eventual connectivity management, allowing login and access to saved spaces even without connection.

---

## 3. Business Questions (BQ)
The BQs guide product evolution and feature prioritization. They are displayed with a friendly format and suggested visualization.

### **list**

**Q5 – User satisfaction: How satisfied are students with the reserved spaces in terms of cleanliness, safety, and comfort?**
Type: 2
Source: post-booking surveys / review table
Suggested view: radar chart or satisfaction matrix (1–5 scale)

---

**Q9 – Review influence: How often do students use the comments and ratings section, and how does this influence bookings?**
Type: 3
Source: reviews table + booking conversions
Suggested view: scatter plot (rating vs conversion) + trend line

---

**Q10 – Extension probability: Based on past data, what is the likelihood that a student will extend their booking?**
Type: 3
Source: historical booking extensions
Suggested view: probability distribution + predictive model summary

---

**Q12 – High-demand zones: Which campus areas or buildings show the highest demand for hourly rentals?**
Type: 4
Source: booking.geo / space metadata
Suggested view: campus heatmap + ranking of top buildings


---

**Q14 – Retention incentives: What incentives (discounts, loyalty points, group bookings) would most effectively increase repeat usage?**
Type: 5
Source: loyalty program tests / behavioral data
Suggested view: A/B results + bar chart of impact on repeat rate

---

**Q15 – Peak usage: At what hours of the day do students book spaces the most, and how long do they typically stay?
Type: 2/4/*
Source: booking.slot_start / booking.slot_end
Suggested view: Bar chart of reservations per start hour + line for avg session duration.

---

### **Summary**

| BQ  | Short question             | Main source        | Visualization          |
| --- | -------------------------- | ------------------ | ---------------------- |
| Q5  | Satisfaction levels        | Survey data        | Radar / matrix         |
| Q9  | Reviews impact             | Reviews + Bookings | Scatter + trend        |
| Q10 | Extension likelihood       | Booking history    | Probability plot       |
| Q12 | High-demand areas          | Space geo data     | Campus heatmap         |
| Q14 | Retention incentives       | Behavioral data    | A/B results + bars     |
| Q15 | Peak usage                 | booking            | Bar chart              |

---

### **Pipeline to answer business questions**

To address the business questions, the data pipeline follows these steps:

1. **Data source:** Raw operational data is collected from the app’s databases and telemetry systems.
2. **Data transformation:** Data is processed and transformed in **BigQuery**, refreshed periodically through direct connections to the operational DB. SQL queries clean, aggregate, and prepare data for each business question.
3. **Data visualization:** Prepared views are connected to **Power BI**, where reports and dashboards display insights that directly answer the BQs.

**Transfer data from database to BigQuery** <img width="1836" height="406" alt="image" src="https://github.com/user-attachments/assets/e0ed3c43-ac76-4dcc-bb88-7600f73889c5" />

**Transformation of data** <img width="1198" height="408" alt="image" src="https://github.com/user-attachments/assets/c17da4c1-6bf3-4917-a243-9b72f758ca66" />

**Transformed data** <img width="1296" height="464" alt="image" src="https://github.com/user-attachments/assets/2f29ca78-4a38-4c37-88c3-eb1fd8c905c2" />


### Dashboard in power bi
[View Power BI dashboard](https://uniandes-my.sharepoint.com/:u:/g/personal/j_duartey_uniandes_edu_co/Eahd_ew9TQROhm5-AFo3VBUBbSRAA0-foQ-w7se796-7Ug?e=3egn9C)

---




## 4. Eventual Connectivity Strategy

### 1. Flutter

Scenarios Managed

- Offline Authentication:
If the user has already logged in and their id exists in local storage, the app allows access even without an internet connection.

- Persistence of Previous Spaces:
Previously loaded spaces are stored locally; when there is no connection, the cached data is displayed.

- Viewing Active Reservations Offline:
When there is no connection, the user can view their active reservations regardless of network availability.

1. Reservations remain synchronized locally when connected.

2. In offline mode, the app shows the last available version.

3. Once the connection is restored, the app revalidates and updates the reservation statuses automatically.




## 5. Local Storage Strategy

### 1. Flutter

Local storage is used for login authentication, saving:

- User id.

- Session token or basic credentials.

This enables access to the app without requiring an immediate connection, effectively supporting an offline mode.



## 6. Multi-threading / Concurrency Strategy

### 1. Flutter


To optimize loading performance:

- The app performs parallel loading of the spaces list and personalized recommendations.

- This significantly reduces waiting time and improves the overall user experience.



## 7. Caching Strategy

### 1. Flutter

The app caches space information to allow local operations, such as:

Sorting spaces by price without requiring a new server query.