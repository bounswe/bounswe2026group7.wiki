# Final Demo Plan

## Demo Overview

| Property | Detail |
|----------|--------|
| **Total Duration** | 8 minutes |
| **Scenarios** | 2 (Web + Mobile) |
| **Deployment** | Live on public HTTPS URL |
| **Platforms** | React web app + React Native mobile app |

---

## Demo Structure

The demo is split into two back-to-back scenarios focusing on the advanced, post-onboarding features of the platform. Scenario 1 (Web) highlights the intelligent recommendation engine, community engagement (Social Feed), and direct communication. Scenario 2 (Mobile) seamlessly transitions into the operational phase of an active mentorship, showcasing scheduling, task assignments, and progress tracking.

| # | Scenario | Platform | Perspective | Duration | Key Features Covered |
|---|----------|----------|-------------|----------|----------------------|
| 1 | Recommendation, Social, Messaging | Web | Mentee | 4:00 | Recommendation system (scoring & explanations), keyword search, mentor detail view, social feed (For You vs Following), like & follow actions, messaging history, real-time message sending, notification badges. |
| 2 | Scheduling, Tasks, Progress | Mobile | Mentor | 4:00 | Availability management, meeting details with external links, reschedule request handling, task assignment with deadlines, task submission review & structured feedback, progress timeline & milestones. |

**Why this flow?** In the MVP, we showed how a connection is made. In the Final Demo, we are showing *how a mentorship thrives*. By skipping registration and jumping straight into a mature account, we maximize time spent on our most complex, high-value features. The cross-platform transition proves real-time state synchronization—a message sent and an action taken on the Web instantly impacts the Mobile environment.

---

## User Scenarios

### Scenario 1: Recommendation, Social, Messaging (Web)

**Persona:** Elif Yılmaz — Mentee. She has been on the platform for a while, is verified, and already has an active mentorship, but is looking to expand her network and engage with the community.

**Story:** Elif opens the web app and is immediately presented with her personalized Recommendation screen. She doesn't just see names; she sees *why* they are recommended, complete with compatibility scores and explanation text. She uses the keyword search bar to filter these suggestions, opens a mentor's detail page, and checks their current capacity and availability. Switching gears to community engagement, she opens the Social Feed, comparing the global "For You" content with her curated "Following" tab. She likes a post and follows a new mentor. Finally, she navigates to her Messaging inbox, checks her ongoing chat history with Dr. Bulut, and sends a new message to confirm their next session.

**Features Demonstrated:**
1. Recommendation system with explanations and scoring
2. Keyword-based mentor search filtering
3. Mentor detail view (validating expertise, availability, and capacity limits)
4. Social feed (algorithm-driven "For You" vs user-curated "Following")
5. Interactive community actions (Like + Follow)
6. Messaging inbox and real-time chat history
7. Notification badges for new platform activity

---

### Scenario 2: Scheduling, Tasks, Progress (Mobile)

**Persona:** Dr. Ahmet Bulut — Mentor. He has an active, ongoing mentorship with Elif and is managing his workflow on the go.

**Story:** Dr. Bulut opens the mobile app and starts by checking his schedule. He views his weekly availability slots and clicks on an upcoming meeting with Elif, viewing the external meeting link and its confirmed status. He notices a pending reschedule request from another mentee and accepts it with a tap. Next, he moves to the Tasks section to drive the mentorship forward. He creates a new weekly task with a strict deadline. He then opens a task Elif recently submitted and leaves structured, actionable feedback. Finally, he opens the Progress view, showcasing the overall mentorship timeline and completed milestones.

**Features Demonstrated:**
1. Availability calendar and schedule management
2. Upcoming meeting details, including external video link integration
3. Reschedule request approval workflow
4. Task creation and deadline assignment
5. Task submission review and structured feedback system
6. Progress timeline and milestone tracking for active mentorships

---

## Demo Script

### Scenario 1: Recommendation, Social, Messaging (Web) -- 4:00

**Setup:** Browser is open on the deployed React web application. Pre-authenticated session as "Elif Yilmaz" (Mentee). The dashboard is fully populated with real data.

| Time | Speaker | Operator | Action & Narration |
|------|---------|----------|--------------------|
| **0:00 - 0:20** | Amin | Muhammet Sami | **Introduction.** Amin: "In our MVP, we showed you how mentors and mentees connect. Today, we'll show you what happens next. We are skipping the onboarding and diving straight into the advanced tools that make this platform a complete ecosystem. We start with Elif, logged into the web app." |
| **0:20 - 1:30** | Amin | Muhammet Sami | **Recommendations & Scoring.** Muhammet navigates to the Recommendations page. Amin: "Finding a mentor shouldn't be a guessing game. Our engine doesn't just rank mentors; it explains its reasoning." Muhammet hovers over the compatibility scores. Amin: "You can see exactly *why* a mentor is suggested—matching specific skills and career goals. This transparency builds trust in the matching process immediately." |
| **1:30 - 2:10** | Amin | Muhammet Sami | **Search & Mentor Detail.** Muhammet types a specific keyword (e.g., "NLP") into the search bar. The list filters instantly. He clicks on a mentor card. Amin: "Even with AI, users want control. The keyword search instantly filters our recommendations. Opening the mentor's profile, Elif can verify their current active mentee capacity and real-time availability before making any decisions." |
| **2:10 - 3:10** | Amin | Muhammet Sami | **Social Feed.** Muhammet navigates to the Social Feed. Amin: "Mentorship doesn't happen in a vacuum. Our Social Feed brings the community to life." Muhammet clicks between 'For You' and 'Following'. Amin: "The 'For You' tab surfaces trending insights across the platform, while 'Following' keeps Elif updated on her specific network." Muhammet likes a post and clicks 'Follow' on a user. Amin: "Seamless interactions keep the community engaged without leaving the platform." |
| **3:10 - 3:50** | Amin | Muhammet Sami | **Messaging.** Muhammet clicks the notification badge and opens the Messaging inbox. He selects Dr. Bulut's chat. Amin: "Communication is built-in. Elif checks her history with Dr. Bulut and sends a quick message: *'Looking forward to our session tomorrow!'*" Muhammet types and sends the message. Amin: "The UI updates instantly—real-time communication handled directly on our infrastructure." |
| **3:50 - 4:00** | Amin | Muhammet Sami | **Transition.** Amin: "Elif has explored the community and reached out. Now, let's see how her mentor manages this relationship on the go. Over to the mobile app with Dr. Bulut." |

**Key Selling Points to Emphasize:**
*   **"Explainable AI:"** The recommendation engine isn't a black box; it tells users exactly why a match was made.
*   **"Fluid React UI:"** Note how fast the keyword search filters the list and how instantly the chat updates, showcasing a highly responsive frontend architecture.
*   **"Community-Driven Ecosystem:"** The Social Feed turns a simple matching directory into a daily-use networking platform.

---

### Scenario 2: Scheduling, Tasks, Progress (Mobile) -- 4:00

**Setup:** Mobile app is running on a physical device/emulator. Pre-authenticated as "Dr. Ahmet Bulut" (Mentor). 

| Time | Speaker | Operator | Action & Narration |
|------|---------|----------|--------------------|
| **4:00 - 4:20** | Burak | Ovgu Su | **Introduction.** Burak: "We are now logged in as Dr. Bulut on his mobile device. While the web app is great for discovery, the mobile app shines in daily operational management. Let's look at his schedule." |
| **4:20 - 5:10** | Burak | Ovgu Su | **Availability & Upcoming Meetings.** Ovgu opens the Schedule tab. Burak: "Dr. Bulut can see his weekly availability at a glance. He spots an upcoming meeting with Elif for tomorrow." |
| **5:10 - 5:40** | Burak | Ovgu Su | **Meeting Details.** Ovgu taps the meeting. Burak: "Tapping the meeting reveals all details, including the external video call link and the confirmed status. Everything he needs is right here." |
| **5:40 - 6:10** | Burak | Ovgu Su | **Reschedule Request.** Ovgu navigates back to the schedule, spotting a notification. Burak: "Life happens. Another mentee has requested a reschedule. Instead of a messy email thread, Dr. Bulut reviews the requested slot and taps 'Approve'. The system handles the calendar updates automatically." |
| **6:10 - 7:10** | Burak | Ovgu Su | **Task Assignment.** Ovgu navigates to Tasks. She taps '+' to create a new task. Burak: "A successful mentorship is action-oriented. Dr. Bulut assigns Elif a new task—'Review API Documentation'—and sets a strict deadline for Friday. This keeps both parties accountable." |
| **7:10 - 7:40** | Burak | Ovgu Su | **Task Feedback.** Ovgu opens a "Submitted" task from Elif. Burak: "Elif recently submitted her previous task. Dr. Bulut reviews it and uses our structured feedback system to leave comments. This closes the learning loop." |
| **7:40 - 8:00** | Burak | Ovgu Su | **Progress Timeline & Closing.** Ovgu opens the Progress tab. Burak: "Finally, all of these meetings and tasks feed into the Progress Timeline. Dr. Bulut can see all completed milestones, proving the tangible value of the mentorship. That concludes our demo, proving a complete, end-to-end mentorship lifecycle. Thank you!" |

---

## Demo-Data Strategy

To prove the robustness of our business logic and requirements, our database is seeded not with random mock data, but with a highly intentional, "in-progress" state that tests specific edge cases and algorithms.

### User Accounts & State
- **Elif Yilmaz (Mentee):** Verified and highly active. Profile explicitly configured with "Data Science" goals and an Istanbul location to test the recommendation engine's weighting logic.
- **Dr. Ahmet Bulut (Mentor):** Has an active, mature mentorship with Elif. His capacity is set to 2/3 to show he is still available but currently engaged.
- **Mehmet Yilmaz (Mentor - Edge Case):** Configured with maximum mentee capacity (3/3). He appears in the search, but his "Send Request" button is intentionally disabled to prove strict enforcement of capacity limit requirements.
- **Zeynep Arslan (Mentor - Edge Case):** A candidate mentor shown in the feed/search. Her surname and profile photo are dynamically hidden to strictly prove our privacy requirement (Rule 1.1.2.5) for non-connected users.

### Pre-Populated Ecosystem
- **Explainable AI Data:** The Recommendation list doesn't just show scores; it is seeded with diverse explanation texts (e.g., "95% Match: Shared interest in Machine Learning & proximity in Istanbul") to prove both skill-based and location-based matching requirements.
- **Social Feed Algorithm:** The database contains posts with specific hashtags (e.g., #DataScience). This allows us to instantly prove that Elif's "For You" tab successfully filters content based on her profile goals, compared to the raw chronological "Following" tab.
- **Mature Mentorship History:** Elif and Dr. Bulut’s connection is seeded with past completed tasks, resolved meetings, and older messages. This ensures the "Progress Timeline" actually looks like a journey with a start date, past milestones, and current status, rather than a blank slate.

### Dynamic Edge-Case Data
- **The Pending Reschedule:** An unresolved reschedule request from another mentee is pre-loaded in Dr. Bulut's calendar to demonstrate dynamic workflow approval without needing to create it live.
- **The Overdue Task:** One task is intentionally seeded with a past deadline. This triggers the red warning badges on the UI, proving our notification and tracking systems work exactly as specified.

---

## Role Assignments

| Role | Person | Responsibility |
|------|--------|----------------|
| **Web Narrator** | Amin Abu-Hilga | Narrates the web scenario, explains features and design decisions |
| **Web Operator** | Muhammet Sami Cakmak | Operates the web browser, performs clicks, types messages, and showcases UI fluidity |
| **Mobile Narrator** | Burak Ogut | Narrates the mobile scenario, explains operational features |
| **Mobile Operator** | Ovgu Su Afsar | Operates the mobile device/emulator, performs taps and input |
| **Backend Q&A** | Mehmet Bora Sarioglu | Answers questions about API design, authentication, data model |
| **Backend Q&A** | Ibrahim Kayan | Answers questions about business logic, AI recommendation logic, request flow |
| **DevOps/Infra Q&A** | Beratcan Dogan | Answers questions about deployment, CI/CD, database sync |
| **Note-taker** | Ibrahim Kayan | Records customer/evaluator feedback during and after the demo |

---

## Feature Coverage Matrix

| # | Final Demo Feature | Web (Mentee) | Mobile (Mentor) |
|---|--------------------|:---:|:---:|
| 1 | AI Recommendations & Explanations | X | |
| 2 | Keyword Mentor Search | X | |
| 3 | Social Feed (For You / Following) | X | |
| 4 | Post Interaction (Like / Follow) | X | |
| 5 | Real-time Messaging | X | |
| 6 | Schedule & Availability View | | X |
| 7 | Meeting Details & External Links | | X |
| 8 | Reschedule Approval Workflow | | X |
| 9 | Task Creation & Deadlines | | X |
| 10| Task Submission & Feedback | | X |
| 11| Progress Timeline & Milestones | | X |

---

## Backup Plan

| Risk | Likelihood | Mitigation |
|------|-----------|------------|
| **Internet connection drops** | Low | Have a pre-recorded full demo video ready on the desktop. Play the video and narrate live over it. |
| **Web app error mid-flow** | Medium | Have secondary browser tabs pre-loaded at stable states (e.g., an open chat window, an open feed) to immediately switch to if a click fails. |
| **Mobile app crashes** | Low | Have the app running on a secondary backup physical device, or switch to a screen recording of the mobile portion. |
| **Specific flow regresses** | Medium | The operator gracefully skips the affected step and pivots to an alternative feature in the same view without breaking the narration flow. |

---

## Lessons Implemented from MVP Demo

* **Product-Focused (Value Over Setup):** In the MVP, we focused on checking off basic requirements. For the final milestone, we evaluated every feature by asking, "What problem does this solve for the mentor/mentee?" Therefore, we are skipping the onboarding setup entirely and dedicating 100% of our demo time to high-value, problem-solving features like intelligent scheduling, structured feedback, and AI explanations.
* **End-to-End Realism via UI Testing:** We learned that automated tests alone can miss UX friction and state bugs. The seamless flow and robust state management you see today are the results of rigorous manual testing through the actual Web and Mobile UI layers using realistic, ongoing mentorship data.
* **Vertical Slicing for Cross-Platform Synergy:** To reduce integration chaos, we shifted our development cycle from horizontal layers to "vertical slices". The instant cross-platform handoff you will see today (an action on the React Web app instantly triggering a state change on the React Native Mobile app) is a direct result of API, Web, and Mobile being developed and validated in parallel iterations.
* **Purpose-Driven UI (Prototyping First):** Before writing code for complex views like the Progress Timeline, we utilized paper prototyping and UI mockups. This ensured our interfaces don't just display raw data, but clearly and intuitively visualize the actual growth of the mentorship journey.