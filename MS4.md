## 1. Short Descriptions
### Problem statement
Students at the university frequently struggle to find safe, quiet, and available private spaces during short breaks between classes. Existing informal methods (e.g., WhatsApp groups) are unreliable, time-consuming, and provide little transparency about availability, quality, or safety. As a result, students waste time, experience stress, and miss opportunities to study, rest, or collaborate effectively.

### Proposed solution
We propose a mobile application for the hourly rental of private spaces tailored to the university community. It connects students who need quiet, safe places to study, rest, or work with nearby hosts, centralizing search, booking, payment, and secure access; discovery occurs via a campus-area map with filters, rich listings, host details, and student reviews. Authentication via institutional accounts ensures safety and exclusivity, while a small service fee on each successful transaction sustains the ecosystem for all participants.

## 2. Analytics Persona
![Analytics Persona](https://github.com/Juanin6/wiki-breakpoint-G35/blob/main/personas/AnalyticsPersona.drawio.png)


## 3 PAS (Problem-Alternative-Solution)
| **#** | **Problem**                                                                                 | **Alternatives**                                                                                                                                          | **Solution**                                                                                                                                           |
|-------|---------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1     | "I want to go to a private room with my partner to have intimacy in a safe space."           | "I search in WhatsApp groups like MotelAndes, hoping someone will lend a safe place."                                                                    | An app that lists private spaces available for specific moments, with ratings from previous users to ensure safety and quality.                     |
| 2     | "I need a quiet and private space to study between classes, but I never know where to go or if there’s availability." | "I either end up in a noisy library or a crowded café, which makes it hard to focus." <br> "Sometimes I walk around campus looking for a free room but end up wasting time." | An app that shows available rooms on campus in real-time, with options to book them instantly. You can filter rooms by amenities and even book them for specific time slots between classes. |
| 3     | "I want to study in peace, but I always end up being late to find a free space between my classes." | "I rush to the library or other common areas, only to find they’re full."                                                                                 | An app that syncs with your class schedule and automatically suggests nearby rooms with available slots between your classes. You can book the space instantly to ensure you don’t waste time looking for a study spot. |
| 4     | "I want to listen to music loudly or play music with friends for study sessions or meetings, but I can’t find a place where it’s okay to do that without bothering others." | "I sometimes try using headphones, but it’s uncomfortable for long hours, and I miss the experience of listening to music with friends." <br> "I book common spaces on campus, but they’re often too quiet, and I’m worried about disturbing other students who are studying." | An app that lets you book rooms designed for meetings or group activities where you and your friends can enjoy music without disturbing others. The rooms come with amenities like speakers to enhance the music experience. |
| 5     | "I need a quiet, private space with reliable Wi-Fi to take a video interview between classes." | "I try the library but rooms require early booking and are often full. Plus, I need to be quiet.” <br> “I use a café/hallway; noise and Wi-Fi drops ruin the call." | An app that shows interview-ready rooms in real time (noise-score, bandwidth test, ring-light/background kit). Instant 30–60 min slots, calendar sync, and QR check-in. Ratings ensure consistent audio/video quality. |
| 6     | “My team (4 people) needs a room near the Engineering building at 2 pm with a whiteboard and wi-fi.” | “We spam WhatsApp groups and wander buildings hoping to find an empty room.” <br> “We book far away and lose time walking.” | An app with a live room map by proximity, equipment filters (whiteboard/wi-fi), capacity labels, and a waitlist with notifications. A clear no-show policy, and specific equipment reviews. |
| 7     | "I want to take a nap or rest between classes, but I can't find a comfortable and safe place." | "I try to sleep in the library or on the grass, but it's not comfortable or safe." <br> "Sometimes I look for a free couch in a building, but they're usually taken." | An app that shows private, quiet spaces available for short naps, with quick booking options and reviews about comfort and safety. |
| 8     | "I need a private place to meet with my group and record a video for an assignment, but there are no suitable spaces." | "We try to record in hallways or cafeterias, but there's too much noise and distraction." <br> "We borrow a classroom, but sometimes we get kicked out before finishing." | An app that allows you to book rooms ensuring availability and privacy for the required time. |
| 9     | "I want to practice a presentation or speech out loud, but I don’t want to disturb anyone in public spaces." | "I try whispering in the library, but it doesn’t feel real." | An app that shows rooms available for quick reservations, ideal for rehearsals, with available space to practice a presentation without matter scream. |
| 10    | "I want to host a small celebration with my classmates (birthday or project delivery), but there’s no place that allows food, music, and group gathering without restrictions." | "We risk staying in classrooms, but we get asked to leave by security." | An app that lists multipurpose rooms available for social events, with permissions for food and music. Includes amenities like tables, speakers, and flexible booking. |
| 11    | "My class got canceled and I need a nearby space to join a meeting/tutoring session for 45 minutes right away." | "I walk around looking for cafés with noise and unstable Wi-Fi." <br> "I ask favors to use an empty office; almost never works on time." | A real-time map with **instant availability by proximity** (includes **walking time**), **short slots (30–60 min)**, bandwidth test, and **QR check-in** to access immediately. |
| 12    | "I want to offer my room/study as a host when I’m not there, but I’m worried about keys, no-shows, and safety." | "I post in WhatsApp, coordinate key handoffs, and collect cash; it’s slow and insecure." | A **hosting module** with **institutional verification**, **digital access** (QR/NFC/smart lock), **optional deposit**, clear **cancellation policy**, and **two-way ratings**; in-app availability calendar and payments. |

## 4. Context Canvas
<img width="1280" height="720" alt="Diapositiva1" src="https://github.com/user-attachments/assets/4decd8d6-7081-40cb-b15f-1db5854970a7" />


## 5. Business Questions

To guide the development and decision-making of the Hourly Room Rental App, 10 key business questions were defined, classified into the required types:



### 🟦 Type 1 – Descriptive (1 question)
- **Q1:** What is the average time it takes for the app to load and show the available spaces?



### 🟩 Type 2 – Diagnostic (4 questions)
- **Q2:** Which filters (silence, price, proximity, Wi-Fi, cleanliness) are most used by students when searching for spaces?
- **Q3:** At what time of day (morning, midday, afternoon, night) do most reservation cancellations occur?  
- **Q4:** How satisfied are students with the reserved spaces in terms of cleanliness, safety, and comfort?  
- **Q5:** What percentage of users abandon the booking flow before completing payment, and at which step does it happen most often?



### 🟨 Type 3 – Predictive (3 questions)
- **Q6:** Which app features (extend booking, share link, reviews, chat with host) are the least used and should be removed or redesigned?  
- **Q7:** What new features do users suggest to improve the experience (e.g., snacks, lockers, recurring bookings)?  
- **Q8:** How often do students use the comments and ratings section, and how does this influence the decision to book a space?



### 🟧 Type 4 – Descriptive Diagnostic (1 question)
- **Q9:** What patterns exist in space demand by day of the week and time slot (usage peaks)?



### 🟥 Type 5 – Prescriptive (1 question)
- **Q10:** Which user segments (by major, semester, or age) book the most spaces, and what are their main preferences (booking telemetry + satisfaction surveys)?


## 6. VD Map (Value–Data Map)
- [PNG link](https://github.com/Juanin6/wiki-breakpoint-G35/blob/main/MS4/VD-map%20MS4%20english.drawio.png)
- [Draw.io link](https://drive.google.com/file/d/1aOwlegCurLw1bMDUcAHQckWzShzVvzcc/view?usp=sharing)
- [PDF link](https://github.com/Juanin6/wiki-breakpoint-G35/blob/main/MS4/VD-map%20MS4%20english.drawio.pdf)

<img width="1281" height="1400" alt="VD-map MS4 english drawio" src="https://github.com/user-attachments/assets/7a6c4dd2-deab-4b97-8aa1-c8bf88004fdc" />
