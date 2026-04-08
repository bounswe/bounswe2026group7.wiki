# MVP Demo Plan

## Demo Overview

| Property | Detail |
|----------|--------|
| **Total Duration** | 8 minutes |
| **Scenarios** | 2 (Web + Mobile) |
| **Deployment** | Live on public HTTPS URL |
| **Platforms** | React web app + React Native mobile app |

---

## Demo Structure

The demo is split into two back-to-back scenarios that form a **continuous workflow**. Scenario 1 (Web) follows the Mentee discovering a mentor and sending a request. Scenario 2 (Mobile) switches to the Mentor receiving that live request, reviewing it, and managing their mentorships.

| # | Scenario | Platform | Perspective | Duration | Key Features Covered |
|---|----------|----------|-------------|----------|----------------------|
| 1 | Mentee Profile & Mentor Discovery | Web | Mentee | 4:00 | Registration page (brief), mentee profile viewing and editing, mentor discovery browsing, mentor profile detail, sending mentorship request, request status tracking |
| 2 | Mentor Dashboard & Request Management | Mobile | Mentor | 4:00 | Mentor profile editing, availability scheduling, incoming request list, candidate review with privacy controls, accept request, reject request, active mentorship list, capacity tracking |

**Why this flow?** This order demonstrates the logical, chronological lifecycle of a mentorship request. Starting with the mentee allows us to generate a *live* request on the Web platform, which is then immediately processed by the mentor on the Mobile app, proving the real-time connectivity and full-stack integration of the system. Both scenarios start pre-authenticated to maximize time on core features.

---

## User Scenarios

### Scenario 1: Mentee Profile & Mentor Discovery (Web)

**Persona:** Elif Yilmaz -- 2nd-year Computer Engineering student at Bogazici University. She is interested in data science and wants to find an experienced mentor to guide her career path.

**Story:** Elif opens the web app and briefly views the registration page to showcase the sign-up form and role selection. She then continues as an already logged-in user and reviews her profile. She updates her career interests and skills to better reflect her current goals. She navigates to the mentor discovery screen, browses the list of available mentors, and views Dr. Ahmet Bulut's detailed profile including his bio, expertise, and availability. She sends him a mentorship request with a personalized motivation message. 
**Features Demonstrated:**
1. Registration page overview (form fields, role selection -- shown briefly)
2. Mentee profile viewing and editing (major, skills, interests, career goals, meeting frequency preference)
3. Mentor discovery screen (browsing available mentors)
4. Mentor profile detail view (bio, expertise, interests, availability)
5. Sending a mentorship request with a motivation message

---

### Scenario 2: Mentor Dashboard & Request Management (Mobile)

**Persona:** Dr. Ahmet Bulut -- 52-year-old retired Data Scientist, living in Besiktas, Istanbul. He has joined the platform to mentor university students in data science and machine learning. He has set a maximum capacity of 3 mentees and currently has 1 active mentee.

**Story:** Dr. Bulut opens his mobile app. He updates his mentor profile to refine his expertise tags. He then checks his availability calendar and adjusts his free slots for the upcoming week. He navigates to his incoming mentorship requests and finds two candidates: a pre-existing request, and the **live request** just sent by Elif. He reviews their profiles -- noting that candidate surnames and photos are hidden for privacy -- accepts Elif whose goals align well with his expertise, and rejects the other candidate who is looking for a field he does not cover. Finally, he views his updated active mentorships list to confirm Elif has been added and his mentee count has correctly increased from 1 to 2 out of 3.

**Features Demonstrated:**
1. Mentor profile viewing and editing (bio, expertise, interests, max capacity)
2. Availability calendar management
3. Incoming mentorship request list
4. Mentee candidate profile review with privacy controls (only first name visible at matching stage)
5. Accept mentorship request (processing the live request from Scenario 1)
6. Reject mentorship request
7. Active mentorship list with updated state
8. Capacity tracking (mentee count update after accept)

---

## Demo Script

### Scenario 1: Mentee Profile & Mentor Discovery (Web) -- 4:00

**Setup:** Browser is open on the deployed web application. A pre-authenticated session as "Elif Yilmaz" (Mentee) is ready to switch to after briefly showing the registration page.

| Time | Speaker | Operator | Action & Narration |
|------|---------|----------|--------------------|
| **0:00 - 0:20** | Amin | Muhammet Sami | **Introduction & Registration.** Amin introduces the team, the project, and explains we will start with the mentee's journey on the Web. Muhammet briefly shows the registration screen (name, email, role selection) then switches to the authenticated Elif session. |
| **0:20 - 1:05** | Amin | Muhammet Sami | **Mentee Profile Update.** Muhammet navigates to the profile page. Amin narrates: "Elif is a CS student looking to focus on Data Science." Muhammet updates the Career Interest to "Data Science", adds "Statistics" to skills, sets Meeting Frequency to "Twice per month", and saves. |
| **1:05 - 1:45** | Amin | Muhammet Sami | **Mentor Discovery.** Muhammet navigates to the mentor discovery screen. Amin narrates: "Elif browses the platform to find the right mentor." Muhammet scrolls through a clean list of available mentors from different fields. |
| **1:45 - 2:30** | Amin | Muhammet Sami | **Mentor Profile Detail.** Muhammet clicks on "Dr. Ahmet Bulut". The full profile is displayed. Amin narrates: "She reviews Dr. Bulut's professional background, expertise, and availability calendar to ensure he is a good fit." |
| **2:30 - 3:15** | Amin | Muhammet Sami | **Send Mentorship Request.** Amin narrates: "Elif decides to reach out." Muhammet clicks "Request Mentorship," types: "I am passionate about data science and would love to learn from your industry experience," and clicks "Send." A success message appears. |
| **3:15 - 3:45** | Amin | Muhammet Sami |  |
| **3:45 - 4:00** | Amin | Muhammet Sami | **Wrap-up & Transition.** Amin summarizes: "Elif has sent her request. Now, let's switch over to the mentor's perspective on our mobile app to see how Dr. Bulut handles this incoming request in real-time." |

---

### Scenario 2: Mentor Dashboard & Request Management (Mobile) -- 4:00

**Setup:** The mobile app is running on a physical device (or emulator projected on screen). The app is pre-authenticated as "Dr. Ahmet Bulut" (Mentor).

| Time | Speaker | Operator | Action & Narration |
|------|---------|----------|--------------------|
| **4:00 - 4:15** | Burak | Ovgu Su | **Introduction.** Burak introduces the mobile scenario: "We are now logged in as Dr. Bulut on the mobile app. Let's start by managing his profile and schedule before checking his messages." |
| **4:15 - 4:55** | Burak | Ovgu Su | **Mentor Profile & Availability.** Ovgu navigates to the profile, adds "Deep Learning" to expertise tags, and saves. She then opens the availability calendar, selects Tuesday/Thursday afternoon slots, and saves. |
| **4:55 - 5:40** | Burak | Ovgu Su | **Incoming Requests & Live Review.** Ovgu navigates to the incoming requests page. Burak narrates: "Dr. Bulut checks his pending requests. Notice the request from Elif Y. that we just submitted on the web platform is here instantly." Burak points out that candidate surnames and photos are hidden for privacy. |
| **5:40 - 6:20** | Burak | Ovgu Su | **Accept Candidate.** Ovgu taps on Elif's profile. Burak narrates: "Dr. Bulut reviews Elif's goals and sees the perfect alignment with Data Science." Ovgu taps "Accept". The system shows a confirmation message. |
| **6:20 - 7:00** | Burak | Ovgu Su | **Reject Candidate.** Ovgu taps on the second candidate, "Can D." Burak narrates: "This candidate is looking for Graphic Design, outside Dr. Bulut's scope." Ovgu taps "Reject". The request is removed from the pending list. |
| **7:00 - 7:45** | Burak | Ovgu Su | **Active Mentorships & Capacity.** Ovgu navigates to the Active Mentorships list. Burak narrates: "Elif is now listed as an active mentee. At the top, we can see Dr. Bulut's capacity has dynamically updated from 1 to 2 out of 3." |
| **7:45 - 8:00** | Burak | -- | **Closing.** Burak summarizes: "That concludes our demo. We successfully demonstrated a real-time, cross-platform journey from a mentee's initial search on the web to the mentor's acceptance and management on mobile. Thank you!" |

---

## Demo-Data Strategy

### User Accounts

- **Elif Yilmaz (Mentee):** Pre-registered mentee. Profile pre-filled with Major: Computer Engineering, Career Interest: Software Engineering (updated to Data Science during demo), Skills: Python (Beginner). Sends a mentorship request to Dr. Bulut live during the demo. Used for the web demo.
- **Dr. Ahmet Bulut (Mentor):** Retired data scientist. Bio filled with professional background. Expertise: Data Science, Machine Learning. Interests: AI, Teaching, Chess. Max mentee capacity: 3. Current mentee count: 1. Used for the mobile demo.
- **Zeynep Arslan (Mentor):** Professor of Sociology. Expertise: Social Research. Max mentee capacity: 3. Current mentee count: 0. Appears in the mentor discovery list to provide variety.
- **Mehmet Yilmaz (Mentor):** Software engineer. Expertise: Backend Development. Max mentee capacity: 3. Current mentee count: 3 (at full capacity). Appears in mentor discovery list.
- **Abdulmecid Kaya (Mentee):** Pre-existing mentee. Has one ACTIVE mentorship with Dr. Bulut. Appears in Dr. Bulut's active mentorship list on mobile.
- **Can Demir (Mentee):** Pre-existing mentee interested in Graphic Design. Has a PENDING mentorship request to Dr. Bulut. Used as the rejected request in the mobile demo.

### Pre-Populated State

- The mentor discovery list on web shows 3 mentors (Bulut, Arslan, Yilmaz) with different specializations.
- Dr. Bulut's account is pre-seeded with **1 active mentorship** (Abdulmecid Kaya) and **1 pending request** (from Can Demir).
- **The Live Element:** Elif's request is *not* pre-seeded. It is generated live during Scenario 1 on the Web and processed live during Scenario 2 on Mobile.

### Edge Case Data

- **Can Demir's request** is for Graphic Design mentorship, which is outside Dr. Bulut's expertise. This motivates a realistic rejection rather than an arbitrary one.
- **Mehmet Yilmaz** is at full mentee capacity (3/3). If time allows, we can briefly show that a request to a full-capacity mentor is handled by the system.

---

## Role Assignments

| Role | Person | Responsibility |
|------|--------|----------------|
| **Web Narrator** | Amin Abu-Hilga | Narrates the web scenario, explains features and design decisions |
| **Web Operator** | Muhammet Sami Cakmak | Operates the web browser, performs clicks and navigation |
| **Mobile Narrator** | Burak Ogut | Narrates the mobile scenario, explains features and design decisions |
| **Mobile Operator** | Ovgu Su Afsar | Operates the mobile device/emulator, performs taps and input |
| **Backend Q&A** | Mehmet Bora Sarioglu | Answers questions about API design, authentication, data model |
| **Backend Q&A** | Ibrahim Kayan | Answers questions about business logic, matching, request flow |
| **DevOps/Infra Q&A** | Beratcan Dogan | Answers questions about deployment, CI/CD, Docker, database |
| **Note-taker** | Ibrahim Kayan | Records customer/evaluator feedback during and after the demo |

---

## Feature Coverage Matrix

Feature coverage across scenarios:

| # | MVP Feature | Web (Mentee) | Mobile (Mentor) |
|---|-------------|:---:|:---:|
| 1 | Registration Page (brief) | X | |
| 2 | Mentee Profile View & Edit | X | |
| 3 | Mentor Discovery / Browsing | X | |
| 4 | Mentor Profile Detail (mentee view) | X | |
| 5 | Send Mentorship Request | X | |
| 6 |  | X | |
| 7 | Mentor Profile View & Edit | | X |
| 8 | Availability Management | | X |
| 9 | Incoming Request List | | X |
| 10 | Candidate Review + Privacy Controls | | X |
| 11 | Accept Mentorship Request | | X |
| 12 | Reject Mentorship Request | | X |
| 13 | Active Mentorship List | | X |
| 14 | Capacity Tracking (mentee count) | | X |

*Elif sends the mentorship request on web (#5), and Dr. Bulut reviews and accepts it on mobile (#9-11).*

---

## Backup Plan

| Risk | Likelihood | Mitigation |
|------|-----------|------------|
| **Internet outage** | Low | Pre-record a complete video walkthrough of both scenarios on the day before. If the connection drops, play the video and narrate live over it. |
| **Backend cold start / slow response** | Medium | Send a health-check request (`/actuator/health`) to the deployed backend 5 minutes before the demo to warm it up. |
| **Mobile emulator crash** | Low | Have the app running on a second physical device as backup. Alternatively, use a pre-recorded screen capture for the mobile portion. |
| **Database data corruption** | Low | Maintain a seed SQL script that can repopulate all demo data in under 30 seconds. Run it as a pre-demo checklist item. |
| **A bug disrupts the demo** | Medium | Have pre-loaded browser tabs and app screens at each key state so we can skip past the broken step and continue the narrative. Acknowledge the issue honestly if asked. |

---

## Pre-Demo Checklist

1. Verify the deployed application is accessible via HTTPS public URL
2. Run the seed script to populate demo data
3. Warm up the backend with a health-check request
4. Pre-authenticate Elif Yilmaz's session in the browser (Web)
5. Pre-authenticate Dr. Bulut's session on the mobile app (Mobile)
6. Launch the mobile app and confirm it connects to the deployed backend
7. Test the full flow once end-to-end on the deployed environment
8. Confirm screen projection/sharing works for both web and mobile
9. Timekeeper sets up stopwatch with 2-min, 3-min, and 3:30-min alerts