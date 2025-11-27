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

### Sprint 2

| ID  | Funcionality                                         | Short description                                                                 | Platform       |
|-----|---------------------------------------------------------|-----------------------------------------------------------------------------------|---------------------|
| F1  | Registration and login with institutional account  | Student authentication using institutional email and basic validation      | Android / iOS       |
| F2  | List of available spaces      | List of available spaces    | Android / iOS       |
| F3  | Space detail                                      | View with photos, description, space rules and booking button             | Android / iOS       |
| F4  | Basic reservation creation                              | Flowchart to choose date, time range and confirm reservation                  | Android / iOS       |
| F5  | Order per day and price | Order spaces by price or day                                      | Android / iOS       |
| F6  | Spaces map                                        | Visualization of spaces on a map around the campus with interactive pins | Android / iOS       |
| F7  | Ratings and reviews                               | Students can rate a space and leave a comment               | Android / iOS       |
| F8  | User booking management                       | Screen with future and past reservations (view, cancel)                          | Android / iOS       |
| F9  | Favoritos / Espacios guardados                          | El usuario puede marcar espacios como favoritos para acceso rápido               | Android / iOS       |
| F10 | Booking                            | Create reservations      | Android / iOS       |
| F11 | Reservation history             | Booking history stored locally for offline viewing                | Android / iOS       |

Bussiness Questions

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

**Summary**

| BQ | Short question | Main source | Visualization |
|----|----------------|--------------|----------------|
| Q3 | Filter usage | Search telemetry | Bars + trend |
| Q2 | Bookings/week and duration | Booking | Time series + boxplot |
| Q4 | Cancellations by slot | Booking (status) | Stacked bars |
| Q7 | Least used features | Feature telemetry | Ranking with threshold |
| Q11 | Day×hour peaks | Booking | Heatmap + top-hours |
| Q13 | Top segments | User + Booking | Grouped bars |

### Sprint 3




