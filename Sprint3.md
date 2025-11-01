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



## 3. Business Questions (BQ)
The BQs guide product evolution and feature prioritization. They are displayed with a friendly format and suggested visualization.

### **list**

**Q1 – App performance: What is the average time it takes for the app to load and display available spaces?**
Type: 1
Source: app telemetry / load events
Suggested view: line chart (load time trend) + histogram (distribution)

---
**Q5 – User satisfaction: How satisfied are students with the reserved spaces in terms of cleanliness, safety, and comfort?**
Type: 2
Source: post-booking surveys / review table
Suggested view: radar chart or satisfaction matrix (1–5 scale)

---

**Q6 – Drop-off analysis: What percentage of users abandon the booking flow before completing payment, and at which step does it happen most often?**
Type: 2
Source: funnel telemetry / checkout events
Suggested view: funnel diagram + bar chart per step

---

**Q7 – Least used features: Which features (extend, share, reviews, chat) should be simplified or removed?**
Type: 2/3/*
Source: usage events per feature
Suggested view: ranking with threshold and impact note

---

**Q8 – Feature suggestions: What new features do users suggest to improve the experience (e.g., snacks, lockers, recurring bookings)?**
Type: 3
Source: feedback forms / app survey responses
Suggested view: word cloud + frequency table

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

**Q11 – Demand patterns: What usage patterns exist by day of the week and time slot (peak usage)?**
Type: 2/4/*
Source: confirmed booking
Suggested view: day × hour heatmap + top-hours (mini-bars)

---

**Q12 – High-demand zones: Which campus areas or buildings show the highest demand for hourly rentals?**
Type: 4
Source: booking.geo / space metadata
Suggested view: campus heatmap + ranking of top buildings

---

**Q13 – Top booking segments: Which segments (major, semester, age) book the most and what are their preferences?**
Type: 5
Source: user profile + bookings
Suggested view: grouped bars by segment + preferred attributes

---

**Q14 – Retention incentives: What incentives (discounts, loyalty points, group bookings) would most effectively increase repeat usage?**
Type: 5
Source: loyalty program tests / behavioral data
Suggested view: A/B results + bar chart of impact on repeat rate

---

### **Summary**

| BQ  | Short question             | Main source        | Visualization          |
| --- | -------------------------- | ------------------ | ---------------------- |
| Q1  | App load time              | App telemetry      | Line + histogram       |
| Q2  | Bookings/week and duration | Booking            | Time series + boxplot  |
| Q3  | Filter usage               | Search telemetry   | Bars + trend           |
| Q4  | Cancellations by slot      | Booking (status)   | Stacked bars           |
| Q5  | Satisfaction levels        | Survey data        | Radar / matrix         |
| Q6  | Booking drop-off           | Funnel telemetry   | Funnel + bars          |
| Q7  | Least used features        | Feature telemetry  | Ranking with threshold |
| Q8  | Suggested features         | Feedback           | Word cloud + table     |
| Q9  | Reviews impact             | Reviews + Bookings | Scatter + trend        |
| Q10 | Extension likelihood       | Booking history    | Probability plot       |
| Q11 | Day×hour peaks             | Booking            | Heatmap + top-hours    |
| Q12 | High-demand areas          | Space geo data     | Campus heatmap         |
| Q13 | Top user segments          | User + Booking     | Grouped bars           |
| Q14 | Retention incentives       | Behavioral data    | A/B results + bars     |

---

### **Pipeline to answer business questions**

To address the business questions, the data pipeline follows these steps:

1. **Data source:** Raw operational data is collected from the app’s databases and telemetry systems.
2. **Data transformation:** Data is processed and transformed in **BigQuery**, refreshed periodically through direct connections to the operational DB. SQL queries clean, aggregate, and prepare data for each business question.
3. **Data visualization:** Prepared views are connected to **Power BI**, where reports and dashboards display insights that directly answer the BQs.

**Transfer data from database to BigQuery** <img width="1200" height="250" alt="Transfer data" src="https://github.com/user-attachments/assets/b5369335-c2d7-49cd-9279-37d5e53b3005" />

**Transformation of data** <img width="1200" height="300" alt="Transformation process" src="https://github.com/user-attachments/assets/c92dc7bb-5a3b-4ad7-9da9-de9c8681e624" />

**Transformed data** <img width="1000" height="270" alt="Transformed data" src="https://github.com/user-attachments/assets/65a3a5e3-672a-4ee4-83b0-cfd1ddec6f62" />

**Data visualization in Power BI**
*(Dashboard cards and visual KPIs per BQ)*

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