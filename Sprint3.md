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

### 2. Android (Kotlin)

- Authentication with JWT persisted locally (DataStore) enabling offline access when a valid token exists.
- Parallel loading on Explore: spaces (sorted by price) and user profile are fetched concurrently; recommendations load right after the profile resolves.
- Local caching of spaces (list) and user bookings to support read-only offline mode.
- Nearest spaces and recommendations endpoints integrated.
- Client-side price sort leveraging cached data to avoid extra server calls.

---

## 3. Business Questions (BQ)
The BQs guide product evolution and feature prioritization. They are displayed with a friendly format and suggested visualization.

### **list**

**Q5 – User satisfaction: How satisfied are students with the reserved spaces in terms of cleanliness, safety, and comfort?**
Type: 2
Source: post-booking surveys / review table
Suggested view: radar chart or satisfaction matrix (1–5 scale)
Team member: Juan Nicolas Suarez

---

**Q9 – Review influence: How often do students use the comments and ratings section, and how does this influence bookings?**
Type: 3
Source: reviews table + booking conversions
Suggested view: scatter plot (rating vs conversion) + trend line
Team member: Jose David Martinez

---

**Q10 – Extension probability: Based on past data, what is the likelihood that a student will extend their booking?**
Type: 3
Source: historical booking extensions
Suggested view: probability distribution + predictive model summary
Team member: Alejandro Lancheros 

---

**Q12 – High-demand zones: Which campus areas or buildings show the highest demand for hourly rentals?**
Type: 4
Source: booking.geo / space metadata
Suggested view: campus heatmap + ranking of top buildings
Team member: Alejandro Cataño Cardona 

---

**Q14 – Retention incentives: What incentives (discounts, loyalty points, group bookings) would most effectively increase repeat usage?**
Type: 5
Source: loyalty program tests / behavioral data
Suggested view: A/B results + bar chart of impact on repeat rate
Team member: Juanita Gil Arango 

---

**Q15 – Peak usage: At what hours of the day do students book spaces the most, and how long do they typically stay?**
Type: 2/4
Source: booking.slot_start / booking.slot_end
Suggested view: Bar chart of reservations per start hour + line for avg session duration.
Team member: JKuan David Duarte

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
Power BI Dashboard (You are required to log in with your Uniandes account).
[View Power BI dashboard](https://uniandes-my.sharepoint.com/:u:/g/personal/j_duartey_uniandes_edu_co/Eahd_ew9TQROhm5-AFo3VBUBbSRAA0-foQ-w7se796-7Ug?e=3egn9C)

In case there are problems with the Power BI display, the dashboard exported to PDF is shown (The Uniandes account is having problems with Power BI permissions)
[View dashboard in PDF](https://github.com/Juanin6/wiki-breakpoint-G35/blob/main/breakpoints%20bq%20sprint%203.pdf )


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




### 2. Android (Kotlin)

Scenarios Managed

- Offline Authentication:
If a JWT is present in local storage (DataStore), the app boots into the main flow and later validates the session with the backend. If the validation fails with 401, the token is cleared; otherwise, if validation fails due to connectivity, the app stays in offline mode with read-only capabilities.

- Spaces and Bookings Offline:
Explore loads the cached spaces list when the network fails; Reservations shows the last known bookings if a cache exists. Both screens clearly mark the offline state.

- Eventual Revalidation:
When the connection returns, new fetches update the cached entities and the UI.

## 5. Local Storage Strategy

### 1. Flutter

Local storage is used for login authentication, saving:

- User id.

- Session token or basic credentials.

This enables access to the app without requiring an immediate connection, effectively supporting an offline mode.



### 2. Android (Kotlin)

Local storage is used for authentication and app configuration:

- JWT token persisted via DataStore (`auth` preferences) to enable auto-login and offline entry.
- Server base URL persisted and observed at runtime to allow switching environments without rebuild.

Note: This is distinct from caching (below). Local storage here refers to durable credentials/configuration that the app requires to start in offline mode.

## 6. Multi-threading / Concurrency Strategy

### 1. Flutter


To optimize loading performance:

- The app performs parallel loading of the spaces list and personalized recommendations.

- This significantly reduces waiting time and improves the overall user experience.



### 2. Android (Kotlin)

- The Explore screen uses structured concurrency (coroutines + `async`) to fetch, in parallel, the spaces list (sorted-by-price cache) and the user profile. Once the profile is available, recommendations are requested without blocking the initial render.
- Repository calls run on `Dispatchers.IO`, isolating network and parsing work from the UI thread.

## 7. Caching Strategy

### 1. Flutter

The app caches space information to allow local operations, such as:

Sorting spaces by price without requiring a new server query.

### 2. Android (Kotlin)

- In-memory cache: LRU cache (process-wide) for the spaces list with a 5‑minute TTL. Client-side sorting by price happens on the cached dataset to avoid redundant network calls.
- Persistent cache (DataStore): last successful spaces list, last 5 space details, and the user’s bookings are saved as JSON. These are used to render Explore and Reservations in read-only offline mode.
- Cache invalidation: the LRU cache is refreshed on demand or upon TTL expiry; persistent entries are overwritten on successful fetches.


## 6. Ethics video 

https://youtu.be/jdvTUfMwlgY