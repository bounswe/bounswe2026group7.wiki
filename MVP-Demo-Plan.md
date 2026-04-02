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

The demo is split into two back-to-back scenarios. Scenario 1 (web) shows the mentor reviewing and acting on requests, while Scenario 2 (mobile) shows the mentee sending a request and tracking its status.

| # | Scenario | Platform | Perspective | Duration | Key Features Covered |
|---|----------|----------|-------------|----------|----------------------|
| 1 | Mentor Dashboard & Request Management | Web | Mentor | 4:00 | Mentor profile editing, availability scheduling, incoming request list, candidate review with privacy controls, accept request, reject request, active mentorship list, capacity tracking |
| 2 | Mentee Profile & Mentor Discovery | Mobile | Mentee | 4:00 | Registration page (brief), mentee profile viewing and editing, mentor discovery browsing, mentor profile detail, sending mentorship request, request status tracking |

**Why this split?** The web scenario covers the mentor's management workflow and ends with the active mentorship list and capacity update. The mobile scenario covers the mentee's discovery journey and ends with request status tracking. Both scenarios start pre-authenticated to maximize time on core features. This follows the lab tip: *"Don't show 50 ways of logging into the system."*

---

## User Scenarios

### Scenario 1: Mentor Dashboard & Request Management (Web)

**Persona:** Dr. Ahmet Bulut -- 52-year-old retired Data Scientist, living in Besiktas, Istanbul. He has joined the platform to mentor university students in data science and machine learning. He has set a maximum capacity of 3 mentees and currently has 1 active mentee.

**Story:** Dr. Bulut opens his dashboard and updates his mentor profile to refine his expertise tags. He then checks his availability calendar and adjusts his free slots for the upcoming week. He navigates to his incoming mentorship requests and finds two new candidates. He reviews their profiles -- noting that candidate surnames and photos are hidden for privacy -- accepts one whose goals align well with his expertise, and rejects another who is looking for a field he does not cover. Finally, he views his updated active mentorships list to confirm the new mentee has been added and his mentee count has correctly increased from 1 to 2 out of 3.

**Features Demonstrated:**
1. Mentor profile viewing and editing (bio, expertise, interests, max capacity)
2. Availability calendar management
3. Incoming mentorship request list
4. Mentee candidate profile review with privacy controls (only first name visible at matching stage)
5. Accept mentorship request
6. Reject mentorship request
7. Active mentorship list with updated state
8. Capacity tracking (mentee count update after accept)

---

### Scenario 2: Mentee Profile & Mentor Discovery (Mobile)

**Persona:** Elif Yilmaz -- 2nd-year Computer Engineering student at Bogazici University. She is interested in data science and wants to find an experienced mentor to guide her career path.

**Story:** Elif opens the mobile app and briefly views the registration page to showcase the sign-up form and role selection. She then continues as an already logged-in user and reviews her profile. She updates her career interests and skills to better reflect her current goals. She navigates to the mentor discovery screen, browses the list of available mentors, and views Dr. Ahmet Bulut's detailed profile including his bio, expertise, and availability. She sends him a mentorship request with a personalized motivation message. After sending, she navigates to her "My Requests" page to see the request listed as "Pending," demonstrating request status tracking.

**Features Demonstrated:**
1. Registration page overview (form fields, role selection -- shown briefly)
2. Mentee profile viewing and editing (major, skills, interests, career goals, meeting frequency preference)
3. Mentor discovery screen (browsing available mentors)
4. Mentor profile detail view (bio, expertise, interests, availability)
5. Sending a mentorship request with a motivation message
6. Request status tracking (My Requests page showing "Pending" status)

---

## Demo Script

### Scenario 1: Mentor Dashboard & Request Management (Web) -- 4:00

**Setup:** Browser is already open and authenticated as "Dr. Ahmet Bulut" (Mentor) on the deployed web application. A second browser tab is pre-loaded on the mentor's active mentorships page for quick navigation later.

| Time | Speaker | Operator | Action & Narration |
|------|---------|----------|--------------------|
| **0:00 - 0:15** | Amin | Muhammet Sami | **Introduction.** Amin introduces the team and the project: "Campus-Neighborhood Mentorship Network -- a platform connecting students with experienced neighborhood professionals for structured mentorship." He explains that the first scenario demonstrates the mentor's experience on the web platform. The screen shows Dr. Bulut's dashboard, already authenticated. |
| **0:15 - 0:50** | Amin | Muhammet Sami | **Mentor Profile Management.** Muhammet Sami navigates to the profile page. Amin narrates: "Dr. Bulut is a retired data scientist who mentors students. Let's update his profile." Muhammet Sami edits the bio field to add a new sentence, updates the expertise tags (adds "Deep Learning"), and saves. The updated profile is shown with a success confirmation. |
| **0:50 - 1:25** | Amin | Muhammet Sami | **Availability Scheduling.** Muhammet Sami navigates to the availability management page. Amin narrates: "Mentors define their weekly availability so mentees know when they can meet." Muhammet Sami selects available time slots on the calendar interface for Tuesday and Thursday afternoons, then saves. The saved availability is displayed. |
| **1:25 - 2:00** | Amin | Muhammet Sami | **Incoming Mentorship Requests.** Muhammet Sami navigates to the incoming requests page. Amin narrates: "Dr. Bulut has two new mentorship requests. Let's review them." The screen shows a list of two pending requests with candidate names and brief summaries. Amin points out that candidate surnames and photos are hidden at this stage for privacy, per our requirements. |
| **2:00 - 2:40** | Amin | Muhammet Sami | **Review & Accept Candidate.** Muhammet Sami clicks on the first candidate, "Elif Y." (the mentee from Scenario 2). Amin narrates: "We can see Elif's goals, interests, skills, and academic background. Her interest in data science aligns perfectly with Dr. Bulut's expertise." Muhammet Sami clicks the "Accept" button. The system shows a confirmation message, and the request status changes to "ACTIVE". |
| **2:40 - 3:15** | Amin | Muhammet Sami | **Review & Reject Candidate.** Muhammet Sami clicks on the second candidate, "Can D." Amin narrates: "This candidate is interested in graphic design, which is outside Dr. Bulut's field. Let's reject this request." Muhammet Sami clicks the "Reject" button. The status changes to "REJECTED" and the request is removed from the pending list. |
| **3:15 - 3:45** | Amin | Muhammet Sami | **Active Mentorships & Capacity.** Muhammet Sami switches to the pre-loaded active mentorships tab and refreshes the page. Amin narrates: "Dr. Bulut now has 2 active mentees out of his maximum capacity of 3. The system correctly updated his mentee count after accepting Elif." The active mentorship list shows both relationships with their start dates and durations. |
| **3:45 - 4:00** | Amin | Muhammet Sami | **Wrap-up & Transition.** Amin summarizes: "That covers the mentor experience on web -- profile management, availability, and the full request review workflow. Now let's see the mentee side on mobile." Muhammet Sami keeps the web app visible while the mobile demo prepares. |

---

### Scenario 2: Mentee Profile & Mentor Discovery (Mobile) -- 4:00

**Setup:** The mobile app is running on a physical device (or emulator projected on screen). The app is on the registration screen. A pre-authenticated session as "Elif Yilmaz" (Mentee) is ready to switch to after briefly showing registration.

| Time | Speaker | Operator | Action & Narration |
|------|---------|----------|--------------------|
| **4:00 - 4:10** | Burak | Ovgu Su | **Introduction.** Burak introduces the mobile scenario: "Now we'll follow Elif, a student looking for a data science mentor, as she uses our mobile app." |
| **4:10 - 4:20** | Burak | Ovgu Su | **Registration Page (brief).** The screen shows the registration page. Burak narrates: "Here's our registration screen -- users enter their name, email, password, and select their role as Mentor or Mentee." Ovgu Su briefly scrolls through the form fields to show the layout and role selection toggle, then switches to the pre-authenticated Elif session. |
| **4:20 - 5:05** | Burak | Ovgu Su | **Mentee Profile View & Edit.** Ovgu Su navigates to the profile screen. Burak narrates: "Elif reviews her current profile and updates it to better reflect her goals." Ovgu Su updates the Career Interest field from "Software Engineering" to "Data Science," adds "Statistics (Intermediate)" to her skills, and changes Meeting Frequency to "Twice per month." Ovgu Su taps "Save." The updated profile is displayed with a success confirmation. |
| **5:05 - 5:45** | Burak | Ovgu Su | **Mentor Discovery.** Ovgu Su navigates to the mentor discovery screen. Burak narrates: "The system shows Elif a list of available mentors from different fields -- data science, sociology, and software engineering." A list of mentor cards is displayed with names, fields, and expertise summaries. |
| **5:45 - 6:25** | Burak | Ovgu Su | **Mentor Profile Detail.** Ovgu Su taps on "Dr. Ahmet Bulut" from the list. The full mentor profile is displayed with bio, expertise, interests, and availability. Burak narrates: "Elif can see Dr. Bulut's full profile -- his professional background, areas of expertise, interests, and when he's available for meetings. This helps mentees make an informed decision before requesting mentorship." |
| **6:25 - 7:10** | Burak | Ovgu Su | **Send Mentorship Request.** Burak narrates: "Elif decides to send Dr. Bulut a mentorship request." Ovgu Su taps "Request Mentorship," types a motivation message: "I am passionate about data science and would love to learn from your industry experience," and taps "Send." A confirmation appears. Burak adds: "On the mentor's side, this request would appear in the incoming requests list we saw in the web demo -- completing the two-sided workflow." |
| **7:10 - 7:45** | Burak | Ovgu Su | **Request Status Tracking.** Ovgu Su navigates to the "My Requests" page. Burak narrates: "After sending a request, Elif can track its status here. We can see her request to Dr. Bulut is listed as 'Pending.' Once the mentor accepts or rejects, the status updates accordingly." The screen shows the request list with Dr. Bulut's request marked as "PENDING." |
| **7:45 - 8:00** | Burak | -- | **Closing.** Burak summarizes: "That completes our MVP demo. We've shown the full mentorship workflow end-to-end: a mentee discovers mentors and sends a request on mobile, while the mentor reviews, accepts, and manages relationships on web. Thank you!" |

---

## Demo-Data Strategy

### User Accounts

- **Dr. Ahmet Bulut (Mentor):** Retired data scientist. Bio filled with professional background. Expertise: Data Science, Machine Learning, Deep Learning. Interests: AI, Teaching, Chess. Max mentee capacity: 3. Current mentee count: 1. Has pre-set weekly availability (Tuesday and Thursday afternoons). Used for the web demo -- pre-authenticated.

- **Zeynep Arslan (Mentor):** Professor of Sociology. Expertise: Social Research, Qualitative Methods. Interests: Literature, Hiking. Max mentee capacity: 3. Current mentee count: 0. Appears in the mentor discovery list on mobile to provide variety.

- **Mehmet Yilmaz (Mentor):** Software engineer. Expertise: Backend Development, System Design. Interests: Open Source, Gaming. Max mentee capacity: 3. Current mentee count: 3 (at full capacity). Appears in mentor discovery list; demonstrates capacity handling.

- **Elif Yilmaz (Mentee):** Pre-registered mentee. Profile pre-filled with Major: Computer Engineering, Career Interest: Software Engineering (updated to Data Science during demo), Skills: Python (Beginner). Sends a mentorship request to Dr. Bulut during the demo. Used for the mobile demo -- pre-authenticated.

- **Abdulmecid Kaya (Mentee):** Pre-existing mentee with a completed profile. Has one ACTIVE mentorship with Dr. Bulut (started 2 weeks ago, 3-month duration). Appears in Dr. Bulut's active mentorship list on web.

- **Can Demir (Mentee):** Pre-existing mentee interested in Graphic Design. Has a PENDING mentorship request to Dr. Bulut. Used as the rejected request in the web demo.

### Pre-Populated State

- Dr. Bulut's dashboard has **2 pending mentorship requests** (from Elif and from Can Demir), pre-seeded so we can demonstrate accept/reject without delay.
- Dr. Bulut has **1 active mentorship** with Abdulmecid Kaya, so accepting Elif brings his count from 1 to 2 (out of 3 max).
- The mentor discovery list on mobile shows 3 mentors (Bulut, Arslan, Yilmaz) with different specializations.
- **Note:** The two scenarios run as independent demonstrations on separate data states. The web demo uses pre-seeded requests for Dr. Bulut. The mobile demo sends a fresh request live and then shows request status tracking.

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

| # | MVP Feature | Web (Mentor) | Mobile (Mentee) |
|---|-------------|:---:|:---:|
| 1 | Registration Page (brief) | | X |
| 2 | Mentor Profile View & Edit | X | |
| 3 | Mentee Profile View & Edit | | X |
| 4 | Availability Management | X | |
| 5 | Mentor Discovery / Browsing | | X |
| 6 | Mentor Profile Detail (mentee view) | | X |
| 7 | Send Mentorship Request | | X |
| 8 | Incoming Request List | X | |
| 9 | Candidate Review + Privacy Controls | X | |
| 10 | Accept Mentorship Request | X | |
| 11 | Reject Mentorship Request | X | |
| 12 | Active Mentorship List | X | |
| 13 | Capacity Tracking (mentee count) | X | |
| 14 | Request Status Tracking (My Requests) | | X |

*Elif sends the mentorship request on mobile (#7), and Dr. Bulut reviews and accepts it on web (#8-11).*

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
4. Pre-authenticate Dr. Bulut's session in the browser
5. Pre-authenticate Elif Yilmaz's session on the mobile app
6. Launch the mobile app and confirm it connects to the deployed backend
7. Test the full flow once end-to-end on the deployed environment
8. Confirm screen projection/sharing works for both web and mobile
9. Timekeeper sets up stopwatch with 2-min, 3-min, and 3:30-min alerts
