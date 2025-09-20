# 1. [Max 5 points] How do the smart features help me to generate value? How do the CAS features help me to generate value?

Our value proposition arises from a common problem in the university community: the difficulty of finding private, safe, and comfortable spaces to study, rest, meet, or carry out personal activities during short breaks between classes. Current informal methods —such as WhatsApp groups or walking around campus looking for free rooms— are inefficient, unreliable, and stressful.  
The application we propose centralizes the search, booking, payment, and secure access to private spaces, authenticating users with their institutional accounts and ensuring a reliable and convenient experience for both students and hosts

***


## Smart features

- **Faster, better matches:** Personalized ranking and search cut time-to-book and raise conversion.  
- **Higher availability & utilization:** Demand/availability prediction and calendar-sync reduce dead time and failed searches.  
- **More host revenue, healthier marketplace:** Pricing coach (elasticity & seasonality) improves occupancy and revenue per hour without a race to the bottom.  
- **Lower operational friction:** No-show/late-checkout risk scores, automated reminders, and dispute triage shrink cancellations and ticket volume.  
- **Stronger trust:** Booking anomaly detection and listing-quality checks (tags, photo validation) increase confidence and satisfaction.  
- **Simple ratings and reviews:** each user leaves a short score and comment after using the space, which strengthens trust in the platform.

---

## CAS features (Context-Aware System)

- **Relevance in the moment:** Location + time context (campus geofencing, class periods/exam weeks) surfaces nearby, reachable options you can use now, boosting conversion.  
- **Punctuality & reliability:** ETA nudges and proximity-based check-in reduce late arrivals and access failures.  
- **NFC for check-in and check-out:** allows access and exit from the space to be faster, safer, and directly linked to the active reservation.
- **Resilience on constrained devices:** Low-data/offline fallbacks (codes, cached passes) prevent session failures, protecting revenue.  
- **Proof via metrics:** ↑ conversion in “last-minute” searches, ↓ late check-ins, ↓ access failures, ↑ safety CSAT, ↓ chargebacks/disputes, ↑ average rating.  
- **Real-time availability:** only spaces that are free at the time of the search are shown.  

***

# 2. [Max 20 points] UI/UX aspects applied to the native prototype

## Design decisions
Here we summarize the design decisions already defined and show how they were applied in the native prototype:

- **Colour palette:** ![Colour Palette](link-to-image)  
  *Rationale:* short explanation.  

- **Fonts:** ![Font Example](link-to-image)  
  *Rationale:* short explanation.  

- **Icons:** ![Icons Example](link-to-image)  
  *Rationale:* short explanation.  

- **Images and illustrations:** ![Image Example](link-to-image)  
  *Rationale:* short explanation.  

- **Navigational patterns:** ![Navigation Diagram](link-to-image)  
  *Rationale:* short explanation (e.g., bottom navigation, stack navigation).  

---

## Implemented views (12 views)
Below are the implemented views with screenshots.


### Flutter views

#### View 1 – Login
![Flutter Login](https://github.com/Juanin6/wiki-breakpoint-G35/blob/main/views_screenshots/Flutter/login.jpg)  
**Description:** User login screen with the credentials.

#### View 2 – List of spaces
![Flutter List Spaces](https://github.com/Juanin6/wiki-breakpoint-G35/blob/main/views_screenshots/Flutter/list_spaces.jpg)  
**Description:** Displays the available spaces with basic information.

#### View 3 – Detailed space
**Description:** Detailed view of a selected space, shown in multiple screenshots because of the scroll length (features, amenities, host info, and price).  

![Flutter Detailed Space 1](https://github.com/Juanin6/wiki-breakpoint-G35/blob/main/views_screenshots/Flutter/detailed_space_1.jpg)  
![Flutter Detailed Space 2](https://github.com/Juanin6/wiki-breakpoint-G35/blob/main/views_screenshots/Flutter/detailed_space_2.jpg)  
![Flutter Detailed Space 3](https://github.com/Juanin6/wiki-breakpoint-G35/blob/main/views_screenshots/Flutter/detailed_space_3.jpg)  

#### View 4 – Filter by date
![Flutter Filter Date](https://github.com/Juanin6/wiki-breakpoint-G35/blob/main/views_screenshots/Flutter/filter_date.jpg)  
**Description:** Allows filtering spaces by date and time of reservation.

#### View 5 – List of reservations
![Flutter List Reservations](https://github.com/Juanin6/wiki-breakpoint-G35/blob/main/views_screenshots/Flutter/list_reservations.jpg)  
**Description:** Shows the reservations previously made by the user.

#### View 6 – Reserve room
![Flutter Reserve Room](https://github.com/Juanin6/wiki-breakpoint-G35/blob/main/views_screenshots/Flutter/reserve_room.jpg)  
**Description:** Screen for confirming and booking a selected room.

---

### Kotlin views

#### View 7 – Login
![Kotlin Login](https://github.com/Juanin6/wiki-breakpoint-G35/blob/main/views_screenshots/Kotlin/login.jpg)  
**Description:** User login screen with the credentials.

#### View 8 – List of spaces
![Kotlin List Spaces](https://github.com/Juanin6/wiki-breakpoint-G35/blob/main/views_screenshots/Kotlin/list_spaces.jpg)  
**Description:** Displays the available spaces with filters and details.

#### View 9 – Detailed space
**Description:** Detailed view of a selected space, shown in multiple screenshots because of the scroll length (features, amenities, host info, and price).  

![Kotlin Detailed Space 1](https://github.com/Juanin6/wiki-breakpoint-G35/blob/main/views_screenshots/Kotlin/detailed_space_1.jpg)  
![Kotlin Detailed Space 2](https://github.com/Juanin6/wiki-breakpoint-G35/blob/main/views_screenshots/Kotlin/detailed_space_2.jpg)  

#### View 10 – Filter by date
![Kotlin Filter Date](https://github.com/Juanin6/wiki-breakpoint-G35/blob/main/views_screenshots/Kotlin/filter_date.jpg)  
**Description:** Allows filtering spaces by specific date and time.

#### View 11 – List of reservations
![Kotlin List Reservations](https://github.com/Juanin6/wiki-breakpoint-G35/blob/main/views_screenshots/Kotlin/list_reservations.jpg)  
**Description:** Shows the user’s current and past reservations.

#### View 12 – Reserve room
**Description:** Screen to confirm room details before booking, shown in multiple screenshots because of the scroll length.  

![Kotlin Reserve Room 1](https://github.com/Juanin6/wiki-breakpoint-G35/blob/main/views_screenshots/Kotlin/reserve_room_1.jpg)  
![Kotlin Reserve Room 2](https://github.com/Juanin6/wiki-breakpoint-G35/blob/main/views_screenshots/Kotlin/reserve_room_2.jpg)  



