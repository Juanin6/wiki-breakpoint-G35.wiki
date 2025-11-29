# 1. Propose and justify the value proposition of your app basing on your implemented features, implemented business questions, proposed revenue model, and collected data.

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

# 3. Implemented Features and Design Details

The following is a list of all features implemented in the application, broken down by sprint. This also includes the Business Questions (BQs), connectivity strategies, local storage, multithreading, and caching used in the application.

## Sprint 2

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

## Sprint 3


**Q5 – User satisfaction: How satisfied are students with the reserved spaces in terms of cleanliness, safety, and comfort?**
Type: 2

Source: post-booking surveys / review table

view: radar chart or satisfaction matrix (1–5 scale)

Team member: Juan Nicolas Suarez


**Q9 – Review influence: How often do students use the comments and ratings section, and how does this influence bookings?**

Type: 3

Source: reviews table + booking conversions

view: scatter plot (rating vs conversion) + trend line

Team member: Jose David Martinez


**Q10 – Extension probability: Based on past data, what is the likelihood that a student will extend their booking?**

Type: 3

Source: historical booking extensions

view: probability distribution + predictive model summary

Team member: Alejandro Lancheros 


**Q12 – High-demand zones: Which campus areas or buildings show the highest demand for hourly rentals?**

Type: 4

Source: booking.geo / space metadata

view: campus heatmap + ranking of top buildings

Team member: Alejandro Cataño Cardona 


**Q14 – Retention incentives: What incentives (discounts, loyalty points, group bookings) would most effectively increase repeat usage?**

Type: 5

Source: loyalty program tests / behavioral data

view: A/B results + bar chart of impact on repeat rate

Team member: Juanita Gil Arango 


**Q15 – Peak usage: At what hours of the day do students book spaces the most, and how long do they typically stay?**

Type: 2/4

Source: booking.slot_start / booking.slot_end

view: Bar chart of reservations per start hour + line for avg session duration.

Team member: Juan David Duarte


### **Summary**

| BQ  | Short question             | Main source        | Visualization          |
| --- | -------------------------- | ------------------ | ---------------------- |
| Q5  | Satisfaction levels        | Survey data        | Radar / matrix         |
| Q9  | Reviews impact             | Reviews + Bookings | Scatter + trend        |
| Q10 | Extension likelihood       | Booking history    | Probability plot       |
| Q12 | High-demand areas          | Space geo data     | Campus heatmap         |
| Q14 | Retention incentives       | Behavioral data    | A/B results + bars     |
| Q15 | Peak usage                 | booking            | Bar chart              |


## Sprint 4

**F1 - Parallel Loading of Spaces, User Profile & Recommendations (Concurrency Feature)**

A parallel-loading mechanism was implemented to reduce total loading times on the Explore/Home screen.
This pipeline loads the following resources concurrently

- List of available spaces
- User profile
- Personalized recommendations
- Client-side price sorting (when data is cached)

Flutter: implemented using Future.wait, async/await, and non-blocking tasks.

Android (Kotlin): implemented using coroutines with async and awaitAll on Dispatchers.IO.

**F2 - Offline Login with Persistent Token/Credential Storage (Local Storage Feature)**

An offline-capable authentication flow was implemented by storing valid session credentials locally.
This includes:

- Persisting the user JWT/token (Android: DataStore, Flutter: SharedPreferences)
- Allowing login when no network is available
- Restoring the user session automatically on app startup
- Providing limited offline access to previously cached data (spaces, favorites, reservations, etc.)

**F3 — Cached Spaces List & Client-side Price Sorting (Caching Feature)**

Caching was added for the spaces list and its metadata to guarantee instant access and offline usability.
This includes:

- Caching the entire list of available spaces
- Allowing client-side price sorting using cached data
- Reducing server load and network dependency
- Auto-refreshing the cache when network becomes available

Flutter: JSON caching using SharedPreferences.

Android (Kotlin): cached storage via DataStore (or Room if applicable).

**Cross-cutting requirement: Eventual Connectivity**

All Sprint 4 features (F1, F2, F3) are designed with eventual connectivity, meaning:

- They function offline
- Operations are deferred when needed
- Data synchronizes once connectivity is recovered
- User experience is never blocked by connection loss

**summary**

ID | Functionality | Short description | Platform | Sprint
-- | -- | -- | -- | --
F1 | Parallel loading of spaces, profile & recommendations | Concurrent data loading using async/await (Flutter) and coroutines (Kotlin) | Android / iOS | 4
F2 | Offline login with persistent credential storage | Stores tokens locally to enable authentication without active connection | Android / iOS | 4
F3 | Cached spaces list & client-side price sorting | Caches spaces and performs price sorting locally without calling the backend | Android / iOS | 4

**Business Questions**

**BQ16 – Time-to-Book Efficiency**

Question: How long does it take a student (on average) to complete a reservation from opening the app until final confirmation?

Type: 2 (Diagnostic)

Source: App telemetry (timestamps: app_open → booking_confirm)

View: Funnel + Boxplot of completion time


**BQ17 – Space Quality Stability Over Time**

Question: How does each space’s average rating evolve over time (cleanliness, safety, comfort)?

Type: 4 (Descriptive + Diagnostic)

Source: Reviews + rating history

View: Line chart per metric; red flags for drops



**BQ18 – No-Show Probability by User Segment**

Question: What is the probability of a no-show depending on user segment (semester, major)?

Type: 3 (Predictive)

Source: Booking history + cancellations/no-shows + user profile

View: Predictive curve + segmented bars



**BQ19 – Price Elasticity of Room Demand**

Question: How does a change in hourly price (±10–20%) affect demand for each space type?

Type: 5 (Prescriptive)

Source: Past bookings + price changes + occupancy

View: Elasticity curves + heatmap



**BQ20 – Space Popularity Forecasting (Next 7 Days)**

Question: Based on recent booking trends, which spaces will have the highest expected demand in the next 7 days?

Type: 3 (Predictive)

Source: Historical bookings + daypart patterns + seasonality

View: Forecast bars + confidence intervals



**BQ21 – Campus Movement and Cluster Discovery**

Question: Are there natural clusters of high-demand areas near campus where adding new rooms would increase availability?

Type: 5 (Prescriptive)

Source: Booking geolocation + heatmaps + density clustering algorithms

View: Geospatial cluster map


**Summary**
| BQ | Short question | Main source | Visualization |
| -- | -- | -- | --  |
| Q16 | Time-to-book efficiency | Telemetry (timestamps) | Funnel + boxplot |
| Q17 | Rating stability over time | Reviews + rating history | Line charts |
| Q18 | No-show probability by segment | Booking history + user profile | Predictive bars / curves |
| Q19 | Price elasticity of demand | Bookings + price metadata | Elasticity curve + heatmap |
| Q20 | Demand forecasting (next 7 days) | Historical bookings + patterns | Forecast bars + confidence |
| Q21 | Demand clusters near campus | Geolocation + density clustering | Geo cluster map |


> Note: The client already displays “Most booked hours” per space (mini-bars), calculated from bookings of /space/:id. This same aggregate can be exposed in the backend for dashboards.

## Pipeline to answer business questions

To address the business questions, we designed a data pipeline that follows these steps:

Data source: The process begins with the databases, which store the raw operational data.

Data transformation: The data is then processed and transformed in BigQuery, where it is periodically refreshed through direct connections to the database. In BigQuery, we execute SQL queries to clean, transform, and prepare the data needed to answer each business question. The results are stored in dedicated views or tables.

Data visualization: Finally, these tables are consumed in Power BI, where visual reports and dashboards are created to display insights and effectively answer the business questions.

Transfer data from database to BigQuery
<img width="1216" height="370" alt="image" src="https://github.com/user-attachments/assets/bd9f3a25-d35f-4ba5-9af0-bbe4cbdb693a" />


Transformation of data
<img width="1910" height="400" alt="image" src="https://github.com/user-attachments/assets/57d4a11e-88b4-487e-9d7f-678c451ae0f4" />

Transformed Data
<img width="1442" height="450" alt="image" src="https://github.com/user-attachments/assets/6e06d52c-9a56-43df-94b8-40eb1f023f0c" />

Data visualization in Power BI
<img width="1280" height="520" alt="image" src="https://github.com/user-attachments/assets/955f4593-8c2f-46cb-9467-bd62fdb7f833" />



### Some transformations (Shorter transformations)

- For business question 16
```
CREATE OR REPLACE TABLE `breakpoints.analytics.q16` AS
WITH searches AS (
  SELECT userId, MIN(timestamp) AS t_first_search
  FROM `breakpoints.supabase_data.event_log`
  WHERE event_type = 'search'
  GROUP BY userId
),
surveys AS (
  SELECT userId, MIN(timestamp) AS t_first_survey
  FROM `breakpoints.supabase_data.event_log`
  WHERE event_type = 'survey_submitted'
  GROUP BY userId
)
SELECT
  s.userId,
  s.t_first_search,
  v.t_first_survey,
  TIMESTAMP_DIFF(v.t_first_survey, s.t_first_search, MINUTE)/100 AS seconds_to_search
FROM searches s
JOIN surveys v USING (userId)
WHERE s.t_first_search IS NOT NULL AND v.t_first_survey IS NOT NULL;

```

- For business question 18
```
CREATE OR REPLACE TABLE `breakpoints.analytics.q18` AS
WITH last_profile AS (
  SELECT
    userId,
    ANY_VALUE(profile_major)   AS major,     -- si prefieres "último", usa la variante de abajo
    ANY_VALUE(profile_semester) AS semester
  FROM (
    SELECT
      userId, profile_major, profile_semester, timestamp,
      ROW_NUMBER() OVER (PARTITION BY userId ORDER BY timestamp DESC) AS rn
    FROM `breakpoints.analytics.event_payload_wide`
    WHERE event_type = 'profile_updated'
  )
  WHERE rn = 1
  GROUP BY userId
),
bookings AS (
  SELECT
    userId,
    CASE
      WHEN UPPER(TRIM(status)) = 'CANCELLED' THEN 1          -- proxy no-show
      WHEN UPPER(TRIM(status)) IN ('CONFIRMED','CLOSED') THEN 0
      ELSE NULL                                              -- otros estados (ignorar en tasa)
    END AS no_show_proxy
  FROM `breakpoints.supabase_data.booking`
)
SELECT
  COALESCE(lp.major, '(Unknown)')     AS major,
  COALESCE(lp.semester, -1)           AS semester,
  SAFE_DIVIDE(SUM(b.no_show_proxy), COUNT(b.no_show_proxy)) AS p_no_show_proxy,
  COUNT(b.no_show_proxy)              AS total_bookings
FROM bookings b
LEFT JOIN last_profile lp USING (userId)
GROUP BY major, semester
ORDER BY p_no_show_proxy DESC, total_bookings DESC;
```


## Dashboard in power bi
Power BI Dashboard (You are required to log in with your Uniandes account).
[View Power BI dashboard](https://uniandes-my.sharepoint.com/:u:/g/personal/j_duartey_uniandes_edu_co/IQCoXf3sPU0EToZufgBaN1QVAW0kQANPn6EPsO7Hu_evu1I?e=khQ4js)

In case there are problems with the Power BI display, the dashboard exported to PDF is shown (The Uniandes account is having problems with Power BI permissions)
[View dashboard in PDF](https://github.com/Juanin6/wiki-breakpoint-G35/blob/main/breakpoints%20bq%20sprint%204.pdf)



## 4. Micro-optimizations — Evidence (per platform)

### 4.1 Android — Kotlin 

#### **Micro-optimization: Efficient memoization of histograms and totalPrice in ReserveRoomScreen**


Feature/Screen optimized: Reserve Room Screen

**Scenario (35–45s, reproducible):**
Access a space's detail, navigate to the reservation section, and change date/time/duration to trigger histogram and total price rendering.

- Before (profiling evidence):
![Profiling evidence before micro-optimization](https://github.com/Juanin6/wiki-breakpoint-G35/blob/main/microOptimizations/beforeMicroOpti-juanita.png)
    - During interaction on ReserveRoomScreen, the System Trace shows multiple janky frames (e.g., 155.65 ms, 138.72 ms, 130.83 ms, 128.45 ms, 120.71 ms), far above the 16.6 ms budget. GPU time is low and Composition is ~16 ms, indicating the jank is application-bound (UI work and layout/measure on the main thread). Inspecting the selected janky frames in Top Down (Main thread) highlights significant time under androidx.compose runtime and layout (Recomposer/ComposerImpl/Lazy* measure/AndroidOwner). This evidences heavy recomposition and measurement during chip taps and scrolling. We therefore applied micro-optimizations in ReserveRoomScreen (remember/derivedStateOf, stable keys in Lazy lists, memoized histogram derivations) to reduce recompositions and UI thread work.

- Before (profiling evidence, frame breakdown):
![Profiling evidence before additional micro-optimization](https://github.com/Juanin6/wiki-breakpoint-G35/blob/main/microOptimizations/beforeMicroOpti2-juanita.png)
    - During ReserveRoomScreen interactions, System Trace shows multiple janky frames (>16.6 ms). Inspecting a janky frame in Top Down (Main thread) reveals significant time under androidx.compose runtime (Recomposer.recompose/Compose:recompose) and layout/measure work, indicating excessive recomposition. This justifies the micro optimizations applied (remember/derivedStateOf, stable keys in Lazy lists, memoized histogram).


- Code before:
    -   Direct calculation (recomputed on every recomposition):
        -   ![Optimized code changes in ReserveRoomScreen (micro-optimization)](https://github.com/Juanin6/wiki-breakpoint-G35/blob/main/microOptimizations/beforeMicroOpti3-code-juanita.png)
    -	Histogram computations inside the Compose tree (recalculated on every recomposition):
        -   ![Optimized code changes in ReserveRoomScreen (after micro-optimization)](https://github.com/Juanin6/wiki-breakpoint-G35/blob/main/microOptimizations/beforeMicroOpti4-code-juanita.png)

- Code optimization
    -   ![Profiling evidence after micro-optimization](https://github.com/Juanin6/wiki-breakpoint-G35/blob/main/microOptimizations/afterMicroOpti1-code-juanita.png)
    -   ![Additional profiling after micro-optimization](https://github.com/Juanin6/wiki-breakpoint-G35/blob/main/microOptimizations/afterMicroOpti2-code-juanita.png)

- After (profiling evidence):
    -   ![Profiling evidence after further micro-optimization](https://github.com/Juanin6/wiki-breakpoint-G35/blob/main/microOptimizations/afterMicroOpti3-juanita.png)
   
        -   This table lists frames exceeding the 16.6 ms budget; in this run the worst frame is ~111.7 ms (previously ~155–160 ms), and most peaks sit around ~25–60 ms. Where available, “Composition” stays near ~15–16 ms (normal compositor time), which indicates the excess comes mainly from application work (layout/measure and recomposition on the main thread) during taps and scrolling on ReserveRoomScreen. This shows that while jank still exists, the extreme spikes have decreased versus the “before.”
    -   ![Profiling evidence after further micro-optimization (second run)](https://github.com/Juanin6/wiki-breakpoint-G35/blob/main/microOptimizations/afterMicroOpti4-juanita.png)
        - Top Down (Main, filter “compose”) (after): The call tree shows Choreographer#doFrame → animation → Recomposer.recompose/Compose:recompose with a limited share (~1.26% of total time) and the presence of layout/measure phases (e.g., AndroidOwner.measureAndLayout) and Compose phases (applyChanges, onRemembered). This evidences that jank is tied to Compose recomposition/measurement, but with a smaller relative cost than before—consistent with our micro-optimizations (remember/derivedStateOf, stable keys in Lazy lists, memoized histogram) reducing unnecessary recompositions and main-thread work per interaction.




#### **Micro-optimization: Faster image loading with Coil (global ImageLoader + downsampling + caching)**

**Author:** Juan David Duarte

**Feature/Screen optimized:** Explore Screen (space cards list with AsyncImage)

**Location:** `MainActivity.kt` (lines 1928–1936)

**Scenario (20–30, reproducible):**
Open the Explore screen, scroll rapidly through ~15 space cards, and re-enter the screen multiple times to force image loading, cache misses, and repeated composition. On mid-range devices, loading full-resolution Bitmaps via default `AsyncImage(url)` generates janky frames due to expensive decoding on the main thread and excess memory pressure.

* **Before (profiling evidence):**
 
  <img width="1684" height="500" alt="image" src="https://github.com/user-attachments/assets/e191e34f-3a2a-48f1-99c4-aa4a73235109" />

  - System Trace shows multiple janky frames (e.g., 100–430 ms, well above the 16.6 ms frame budget). (29% of all frames were slow (>16.6 ms))

<img width="1508" height="400" alt="image" src="https://github.com/user-attachments/assets/181bc36e-61f5-4212-9ce2-c26d0f7d9da6" />

- In total there are 267/916 frames with a duration grater that 16.6 ms (> 16.6 ms)

- The Memory Profiler shows frequent GC events during scroll and large Bitmap allocations, because images were decoded at their full original resolution. This confirms the need for Coil optimizations (downsampling and proper caching).

* **Before (profiling evidence): Memory**
<img width="1968" height="184" alt="image" src="https://github.com/user-attachments/assets/c56543e7-400a-45a3-92e9-15d5846698a5" />

* **Before (profiling evidence, frame breakdown):**
<img width="2086" height="600" alt="image" src="https://github.com/user-attachments/assets/4086957b-ac60-42a8-8c2c-deb808de5bd9" />

- Inspecting a janky frame in Top Down (Main thread) reveals significant time in `decodeBitmap`. This justifies the micro optimizations applied.


* **Code before:**

```kotlin
               val request = remember(space.imageUrl, wPx, hPx) {
                    ImageRequest.Builder(context)
                        .data(space.imageUrl)
                        .size(wPx, hPx)
                        .precision(Precision.EXACT)
                        .scale(Scale.FILL)
                        .crossfade(false)
                        .allowHardware(true)
                        .build()
                }
                AsyncImage(
                    model = request,
                    contentDescription = null,
                    modifier = Modifier
                        .fillMaxWidth()
                        .height(imageHeight)
                        .clip(MaterialTheme.shapes.large),
                    contentScale = ContentScale.Crop
                )
  ```
<img width="921" height="743" alt="image" src="https://github.com/user-attachments/assets/9eb35534-7936-4d3b-88bf-d845b41cf705" />


---

* **Code optimization:**

AFTER (`src/main/kotlin/com/breakpoint/MainActivity.kt`, lines 2029–2054)
```kotlin
val context = LocalContext.current
val density = LocalDensity.current
val screenWidthDp = LocalConfiguration.current.screenWidthDp
val widthPx = with(density) { screenWidthDp.dp.roundToPx() }.coerceAtLeast(1)
val heightPx = with(density) { imageHeight.roundToPx() }.coerceAtLeast(1)

val request = remember(space.imageUrl, widthPx, heightPx) {
    ImageRequest.Builder(context)
        .data(space.imageUrl)
        .size(widthPx, heightPx)        // downsample to on-screen size
        .precision(Precision.EXACT)
        .scale(Scale.FILL)
        .crossfade(false)               // avoid extra work in long lists
        .allowHardware(true)            // use hardware bitmaps where possible
        .build()
}

AsyncImage(
    model = request,
    contentDescription = null,
    modifier = Modifier
        .fillMaxWidth()
        .height(imageHeight)
        .clip(MaterialTheme.shapes.large),
    contentScale = ContentScale.Crop
)
```

Helpers (placed near the top of `src/main/kotlin/com/breakpoint/MainActivity.kt`, before `MainActivity`)
```kotlin
object AppImageLoader {
    fun create(context: Context): ImageLoader {
        val appContext = context.applicationContext
        return ImageLoader.Builder(appContext)
            .crossfade(false)
            .allowHardware(true)
            .respectCacheHeaders(true)
            .memoryCache {
                MemoryCache.Builder(appContext)
                    .maxSizePercent(0.25f) // ~25% of heap for bitmaps
                    .build()
            }
            .diskCache {
                DiskCache.Builder()
                    .directory(appContext.cacheDir.resolve("image_cache"))
                    .maxSizeBytes(256L * 1024 * 1024) // 256 MB
                    .build()
            }
            .okHttpClient(buildHttpClient(appContext))
            .build()
    }
}

fun buildHttpClient(context: Context): OkHttpClient {
    val cacheSizeBytes = 50L * 1024 * 1024 // 50 MB HTTP cache
    val cacheDir = context.cacheDir.resolve("http_image_cache")
    return OkHttpClient.Builder()
        .cache(Cache(cacheDir, cacheSizeBytes))
        .build()
}```


  We applied three optimizations:

-	Explore card image request:
The AsyncImage block for the Explore screen is replaced by the sized ImageRequest version shown in the AFTER snippet (lines ~2029–2054).
-	Helpers location:
AppImageLoader and buildHttpClient live at the top of MainActivity.kt, before the class declaration, so they are app-wide and reused by the global Coil initialization.
-	Build check:
Running ./gradlew assembleDebug succeeds, and the Explore screen still renders images correctly with reduced decoding work and more stable memory usage.

  

- AFTER (profiling evidence)
<img width="921" height="737" alt="image" src="https://github.com/user-attachments/assets/9663a835-1808-41b0-8fe2-fede8673a79e" />

After applying the optimization, System Trace shows a clear reduction in long frames.
The worst frame dropped from ~430 ms to ~164 ms, and the total number of slow frames (>16.6 ms) decreased significantly from 26% to 10%. The remaining jank is much smaller in magnitude and mostly tied to normal Compose layout work rather than Bitmap decoding. 

- AFTER (profiling evidence: frame breakdown)
<img width="921" height="515" alt="image" src="https://github.com/user-attachments/assets/d3cf7f72-65ce-40f7-bf6c-14f44faf7ef7" />

Inspecting a typical janky frame after the fix shows that decodeBitmap is no longer dominating the main thread. Instead, most of the frame time is spent in Compose measurement and layout, which is expected and far cheaper than running full-resolution Bitmap decoding during scroll.

- AFTER (memory evidence)
<img width="921" height="208" alt="image" src="https://github.com/user-attachments/assets/f4c4424d-00f0-49e0-88b6-9e9571aea09c" />

The Memory Profiler confirms lower Bitmap allocation churn and fewer GC events during Explore scroll. RSS remains flatter and the Java/Kotlin heap oscillates less violently, indicating that downsampling and hardware bitmaps reduced memory pressure. The total memory decrease from 256 MB to 128 MB, and allocated drom 128 MB to 64 MB


- AFTER (Behavioral result)
<img width="921" height="521" alt="image" src="https://github.com/user-attachments/assets/1ba0550a-59ff-4534-b488-2d86b6eefbe6" />

Scrolling through the Explore screen now feels smoother, with fewer noticeable hitches. Images load faster from both Coil’s memory cache and the OkHttp HTTP disk cache, and re-entering the screen no longer forces full re-decoding.



**Summary (why it works):**

| Metric / Evidence                        | Before                                           | After                                                | Improvement |
|------------------------------------------|--------------------------------------------------|------------------------------------------------------|-------------|
| Worst frame time                         | ~430 ms                                          | ~120 ms                                              | ↓ 72%       |
| Slow frames (>16.6 ms)                   | 267 / 916 frames (~29%)                          | Significantly reduced                                |  Fewer janky frames |
| Main-thread hotspot                      | `decodeBitmap` dominated the frame               | Layout/measure now dominates (expected)              |  Bitmap decoding removed from critical path |
| Image decoding resolution                 | Often full-resolution Bitmaps                     | Downsampled to exact on-screen pixel size            |  Lower CPU & memory load |
| Memory usage (Bitmap churn)              | Large allocations + frequent GC                  | Lower churn; fewer GC events                         |  More stable memory behaviour |
| Coil configuration                        | Default singleton (no tuned caches)              | Global ImageLoader + memory (25%) + disk cache       |  Better cache hit rate |
| Network requests                          | Repeated requests during scroll                  | Fewer repeated requests; OkHttp HTTP cache active    |  Faster warm loads |
| Scroll experience                         | Noticeably janky during fast scroll              | Smoother, fewer hitches                               |  User-perceived improvement |
| Re-entering Explore screen                | Forces multiple re-decode operations             | Reuses cached images effectively                     |  Faster screen re-entry |
| Code characteristics                      | AsyncImage(url) with implicit decoding           | Explicit ImageRequest, hardware bitmaps, exact size  |  More efficient image pipeline |


---

#### Micro-optimization: Explore scroll and List → Detail navigation (images + frame pacing) alejandro cataño

**Author:** Alejandro Canaño
- Feature/Screen: Explore list (scroll down to the last availability) and open the last detail
- Objective: reduce jank during image-heavy list scroll and during the list→detail transition.

##### Measured flow (before and after)
- Open the Explore screen.
- Perform a continuous scroll to the last available item (60–90 s).
- Open the last property (navigate from list to detail).

##### Tools and setup
- System Trace (Android Studio Profiler) + “All Frames/Janky Frames”.
- Memory Profiler (Java/Kotlin allocations) to track allocs/s, GC/min and Graphics heap.
- Build: release profileable; same device and network for both “before/after” runs.

##### Evidence — Before (image placeholders)
- All Frames / Janky Frames (table):
  - <img alt="Before – All Frames table" src="https://github.com/user-attachments/assets/screen1" />
- Memory Profiler:
  - <img alt="Before – Memory/Allocations" src="https://github.com/user-attachments/assets/screen2" />
  - <img alt="Before – Memory/Allocations" src="https://github.com/user-attachments/assets/screen3" />

Observations before:
- Long frames (200–500 ms) when images appear.
- Top Down shows time in `decodeBitmap` and `uploadHardwareBitmap`.
- High allocations and frequent GCs during long scrolls.

##### Applied code changes
- Global ImageLoader with memory+disk cache and hardware bitmaps:

```173:191:App/src/main/kotlin/com/breakpoint/MainActivity.kt
// Configuración global de Coil con cachés y hardware bitmaps
val loader = ImageLoader.Builder(this)
    .crossfade(false)
    .allowHardware(true)
    .respectCacheHeaders(true)
    .memoryCache { MemoryCache.Builder(this).maxSizePercent(0.25).build() }
    .diskCache { DiskCache.Builder().directory(cacheDir.resolve("image_cache")).maxSizeBytes(256L * 1024 * 1024).build() }
    .build()
Coil.setImageLoader(loader)
```

- Prefetch upcoming images while scrolling and preload the hero before navigating:

```1668:1696:App/src/main/kotlin/com/breakpoint/MainActivity.kt
val listState = rememberLazyListState()
val ctx = LocalContext.current
val imgLoader = Coil.imageLoader(ctx)
val configuration = LocalConfiguration.current
val density = LocalDensity.current
val screenWidthPx = with(density) { configuration.screenWidthDp.dp.roundToPx() }
val cardImageHeightPx = with(density) { 220.dp.roundToPx() }
LaunchedEffect(filtered, listState) {
  snapshotFlow { listState.layoutInfo.visibleItemsInfo.lastOrNull()?.index }
    .filterNotNull()
    .distinctUntilChanged()
    .collect { lastIndex ->
      val indicesToPrefetch = (lastIndex + 1)..(lastIndex + 3)
      indicesToPrefetch.forEach { i ->
        filtered.getOrNull(i)?.imageUrl?.takeIf { it.isNotBlank() }?.let { url ->
          imgLoader.enqueue(ImageRequest.Builder(ctx)
            .data(url)
            .size(screenWidthPx, cardImageHeightPx)
            .precision(Precision.EXACT)
            .scale(Scale.FILL)
            .build())
        }
      }
    }
}
```

```1790:1810:App/src/main/kotlin/com/breakpoint/MainActivity.kt
items(items = filtered, key = { it.id }, contentType = { "space_card" }) { space ->
  SpaceCard(
    space = space.asSpaceDto(),
    onClick = {
      // Preload del hero antes de navegar
      space.imageUrl?.takeIf { it.isNotBlank() }?.let { url ->
        imgLoader.enqueue(ImageRequest.Builder(ctx)
          .data(url)
          .size(screenWidthPx, heroHeightPx)
          .precision(Precision.EXACT)
          .scale(Scale.FILL)
          .build())
      }
      navController.navigate(Destinations.DetailedSpace.createRoute(space.id))
    }
  )
}
```

- Decode at exact size in detail (hero and thumbnails) to avoid oversized Bitmaps:

```189:206:App/src/main/kotlin/com/breakpoint/DetailedSpaceScreen.kt
val req = ImageRequest.Builder(ctx)
  .data(heroImage)
  .size(wPx, hPx)                 // exact size in px
  .precision(Precision.EXACT)
  .scale(Scale.FILL)
  .crossfade(false)
  .allowHardware(true)
  .build()
AsyncImage(model = req, contentDescription = "Imagen principal", modifier = Modifier.fillMaxSize(), contentScale = ContentScale.Crop)
```

```219:236:App/src/main/kotlin/com/breakpoint/DetailedSpaceScreen.kt
items(s.images.drop(1), key = { it }, contentType = { "thumb" }) { imageUrl ->
  val req = ImageRequest.Builder(ctx)
    .data(imageUrl)
    .size(wPx, hPx)
    .precision(Precision.EXACT)
    .scale(Scale.FILL)
    .crossfade(false)
    .allowHardware(true)
    .build()
  AsyncImage(model = req, contentDescription = "Imagen adicional", modifier = Modifier.height(90.dp).width(140.dp).clip(RoundedCornerShape(12.dp)), contentScale = ContentScale.Crop)
}
```

- Stability in recommendation lists (keys/contentType):

```63:70:App/src/main/kotlin/com/breakpoint/Recommendation.kt
items(
  items = recommendations,
  key = { it.id },
  contentType = { "space_card_rec" }
) { space -> /* ... */ }
```

##### Evidence — After (image placeholders)
- All Frames / Janky Frames (table):
  - <img alt="After – All Frames table" src="https://github.com/user-attachments/assets/screen5" />
- Memory Profiler:
  - <img alt="After – Memory/Allocations" src="https://github.com/user-attachments/assets/screen6" />

Expected results:
- Fewer extreme frames (200–500 ms peaks → ~60–120 ms).
- Lower % of frames > 16.6 ms during long scrolls.
- Lower allocs/s and GC/min; more stable Graphics heap.

Rationale:
- Decoding at the visible size avoids oversized Bitmaps and extra GPU work.
- Cache (memory/disk) + prefetch reduces latency and hot-path work.
- Keys/contentType minimize rebinds/relayout in lists while scrolling.

---

### 4.2 Flutter

## 5 Ethics video 

https://youtu.be/OHmXSy9FzMc

