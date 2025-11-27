## 1. Propose and justify the value proposition of your app basing on your implemented features, implemented business questions, proposed revenue model, and collected data.

**Value proposition**

Our app creates value for university students by turning the chaotic, informal search for private spaces (WhatsApp groups, personal favors, guesswork) into a reliable, data-driven marketplace for safe, quiet, and available rooms. Students get a fast way to find and book spaces that truly match their needs; hosts get a simple channel to monetize under-used spaces on campus and nearby areas.

On the product side, the app already implements several key features that directly address the pain points of the problem.

* Campus map with filters (silence, price, proximity, Wi-Fi, cleanliness) lets students discover nearby spaces that actually fit their constraints instead of wasting time walking around.

* Reviews and ratings (create and view) build transparency about cleanliness, safety, and comfort, which informal methods don’t provide.

* Personalized recommendations and nearest-space suggestions use previous bookings and current location to reduce the effort of searching, especially during short breaks.

* Offline-ready experience (local credential storage, cached lists of spaces, sorting by price, eventual connectivity management) makes the service usable even with unstable campus Wi-Fi: users can log in and access saved spaces and recommendations without needing a perfect connection.

On the data and analytics side, the app is designed from the start to learn from usage and continuously improve:

Questions like Q2, Q3, Q11, Q12, Q15 (volume and duration of bookings, filter usage, demand by time slot and zone, peak hours, high-demand buildings) use booking and search telemetry to understand when, where, and how the app is used. This helps us allocate promotions, improve recommendations, and support hosts in adjusting prices or availability.

Questions like Q4, Q7, Q10 (cancellations by time, least-used features, extension probability) show us what isn’t working: time slots with many cancellations, features that should be simplified or removed, and how likely users are to extend a booking so we can design smarter “extend stay” prompts.

Questions like Q5, Q9, Q13, Q14 (satisfaction, review influence, top booking segments, retention incentives) use surveys, reviews, user profiles, and A/B tests to understand who gets the most value and what incentives actually increase trust and repeat usage.

All of this supports a transaction-based revenue model that is simple and aligned with user value:
we charge a small commission on each successful booking. The more value we create (better matches, safer and cleaner spaces, fewer cancellations, higher satisfaction), the more bookings happen — and the more sustainable the platform becomes. The collected data and defined business questions are precisely what allow us to tune pricing, design loyalty programs, and optimize the product so that students are happy to keep using it and hosts are motivated to keep offering spaces.

## 3. Implemented Features and Design Details

The following is a list of all features implemented in the application, broken down by sprint. This also includes the Business Questions (BQs), connectivity strategies, local storage, multithreading, and caching used in the application.

**Sprint 1**

| ID  | Funcionalidad                                           | Descripción breve                                                                 | Plataforma(s)       | Sprint |
|-----|---------------------------------------------------------|-----------------------------------------------------------------------------------|---------------------|--------|
| F1  | Registro y login con cuenta institucional               | Autenticación de estudiantes usando correo institucional y validación básica      | Android / iOS       | S2     |
| F2  | Listado de espacios disponibles                         | Lista básica de espacios con nombre, precio por hora y foto principal            | Android / iOS       | S2     |
| F3  | Detalle de espacio                                      | Vista con fotos, descripción, reglas del espacio y botón de reservar             | Android / iOS       | S2     |
| F4  | Creación de reserva básica                              | Flujo para escoger fecha, rango de horas y confirmar la reserva                   | Android / iOS       | S2     |
| F5  | Filtros de búsqueda (precio, proximidad, silencio, Wi-Fi)| Filtros aplicados sobre la lista de espacios                                      | Android / iOS       | S3     |
| F6  | Mapa de espacios                                        | Visualización de espacios en un mapa alrededor del campus con pines interactivos | Android / iOS       | S3     |
| F7  | Calificaciones y reseñas                                | Los estudiantes pueden calificar un espacio y dejar un comentario                 | Android / iOS       | S3     |
| F8  | Gestión de reservas del usuario                         | Pantalla con reservas futuras y pasadas (ver, cancelar)                           | Android / iOS       | S3     |
| F9  | Favoritos / Espacios guardados                          | El usuario puede marcar espacios como favoritos para acceso rápido                | Android / iOS       | S4     |
| F10 | Reserva con soporte offline                             | Crear reservas cuando no hay internet y sincronizarlas cuando vuelve la red      | Android / iOS       | S4     |
| F11 | Historial local de reservas                             | Historial de reservas almacenado localmente para consulta offline                 | Android / iOS       | S4     |
| F12 | Carga optimizada del listado/mapa (caché)               | La app reutiliza datos cacheados para abrir más rápido el listado y el mapa       | Android / iOS       | S4     |

