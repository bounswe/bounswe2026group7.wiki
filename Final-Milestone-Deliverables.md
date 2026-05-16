# Final Milestone Report of CMPE 354 Spring 2026

**Group Number:** 7

> Tracking issue: [#424](https://github.com/bounswe/bounswe2026group7/issues/424)
> Sub-issues: #413 #414 #415 #416 #417 #418 #419 #420 #421 #422 #423

---

## 1. Meeting Notes

- **Weekly Meeting Notes:** [Weekly Meeting 1](https://github.com/bounswe/bounswe2026group7/wiki/Weekly-Meeting-1) | [Weekly Meeting 2](https://github.com/bounswe/bounswe2026group7/wiki/Weekly-Meeting-2) | [Weekly Meeting 3](https://github.com/bounswe/bounswe2026group7/wiki/Weekly-Meeting-3) | [Weekly Meeting 4](https://github.com/bounswe/bounswe2026group7/wiki/Weekly-Meeting-4) | [Weekly Meeting 5](https://github.com/bounswe/bounswe2026group7/wiki/Weekly-Meeting-5) | [Weekly Meeting 6](https://github.com/bounswe/bounswe2026group7/wiki/Weekly-Meeting-6) | [Weekly Meeting 7](https://github.com/bounswe/bounswe2026group7/wiki/Weekly-Meeting-7) | [Weekly Meeting 8](https://github.com/bounswe/bounswe2026group7/wiki/Weekly-Meeting-8) | [Weekly Meeting 9](https://github.com/bounswe/bounswe2026group7/wiki/Weekly-Meeting-9)
- **Lab Meeting Notes:** [Lab Meeting 1](https://github.com/bounswe/bounswe2026group7/wiki/Lab-Meeting-1)
- **Customer Meeting:** [Customer Meeting #1](https://github.com/bounswe/bounswe2026group7/wiki/Customer-Meeting-%231)
- **Stakeholder Meeting:** [Stakeholder Meeting #1](https://github.com/bounswe/bounswe2026group7/wiki/Stakeholder-Meeting-%231)

---

## 2. Project Documentation

- **Final SRS:** _[Link to SRS wiki page]_
- **Final Design:** _[Link to UML Diagrams wiki page]_
- **Deployed Web App:** http://167.71.44.71
- **Mobile Release:** [GitHub Release — final-milestone](https://github.com/bounswe/bounswe2026group7/releases/tag/final-milestone)

---

## 3. Project Review

### Executive Summary

1. **Project Status Summary:**

   MentorMatch is feature-complete and deployed. All core requirements from the SRS have been implemented across backend, web frontend, and mobile. The final milestone added advanced AI-powered mentor matching with OpenAI embeddings and LLM-generated explanations, a full social feed ecosystem (posts, likes, comments, reposts, bookmarks, image attachments, real-time updates), a reporting and moderation system, an admin console with ban management, profile visibility controls, and a significantly expanded mobile experience. The system is containerized, deployed on DigitalOcean, and accessible at the live URL above.

2. **Deliverable Status:**

   | Deliverable | Status |
   |---|---|
   | Software release (tag: `final-milestone`) | ✅ Completed — 12.05.2026 |
   | Deployed web application | ✅ Running at live URL |
   | Mobile APK | ✅ Attached to GitHub Release |
   | Final SRS | ✅ Available on wiki |
   | UML Diagrams (Class, Use Case, Sequence) | ✅ Available on wiki |
   | Meeting notes | ✅ Available on wiki |
   | Test reports (backend, web, mobile) | ✅ Available in repository |
   | Individual contributions | ✅ All 8 members documented |
   | README with setup instructions | ✅ Covers web, Docker, mobile, seeding |

3. **Final Release Notes:**

   Release `1.0.0` (`final-milestone`) ships the following major additions over the previous milestone:

   **Backend:** Advanced AI mentor ranker (OpenAI embeddings, 7 scoring signals, MMR diversity reranker, LLM prose explanations), Neo4j follow-graph mirror with Personalized PageRank, social feed lifecycle (create/edit/restore/soft-delete), image attachments, reposts, comment likes, trending hashtags, feed search/filter/mute, real-time STOMP fanout, feed engagement push notifications, reporting system with state machine and admin moderation queue, admin panel (user list, broadcast messaging, ban system), profile visibility toggle with masking, mentee affiliation field, rating endpoints, mentorship status filter, AS 2.0 / Schema.org JSON-LD on all feed endpoints.

   **Web:** AI match factor chips and LLM explanation display, social feed with real-time updates, image attachments, repost/quote-share, edit history, comment likes, search/filter, trending hashtags, who-to-follow rail, reporting flows, admin console, profile visibility, ESCO/ISCED-F/Wikidata taxonomy autocomplete, hybrid location entry, mentor rating prompt, extend-mentorship modal, weekly calendar view, notification preferences.

   **Mobile:** Social feed with full engagement (likes, comment likes, reposts, bookmarks, image attachments, edit history, real-time STOMP), blog/user posts screen, who-to-follow, trending hashtags, mentee affiliation, mentorship report modal, past mentorship stats, meeting session gating, ban handling, silent error suppression.

4. **Process Improvements:**

   - **Parallel feature development:** Backend, web, and mobile teams worked on separate feature branches simultaneously, reducing blocking dependencies. This led to a higher merge volume but required more careful conflict resolution.
   - **CI enforcement:** Mobile, web, and backend CI pipelines were enforced on every PR. This caught a lint regression (`react/no-unescaped-entities`), a missing brace in a test file, and several type errors before they reached `dev`.
   - **Seed data automation:** A Python seed script (`scripts/seed_local.py`) was added to populate the database with realistic personas automatically, making local setup and demo preparation much faster.
   - **APK automation:** A GitHub Actions workflow (`mobile-build-apk.yml`) was added to build and upload the Android APK as a CI artifact on every push to `main` or `dev`.
   - **Issue tracking:** Each deliverable section was tracked via a parent issue (#424) with sub-issues per owner, making progress visible and reducing last-minute ambiguity.

5. **Final Milestone Demo Reflections:**

   _See [Final Demo Notes](https://github.com/bounswe/bounswe2026group7/wiki/Final-Demo-Notes) and [Final Demo Reflections](https://github.com/bounswe/bounswe2026group7/wiki/Final-Demo-Reflections) wiki pages._

6. **What Could Have Been Done Differently:**

   - **Earlier API contract alignment between teams:** Several integration bugs (e.g., incorrect field names, missing flags in responses) were discovered late because frontend and mobile started integrating before backend APIs were fully stable. Defining and freezing API contracts earlier — even as OpenAPI stubs — would have reduced rework.
   - **Environment variable management:** The `.env.example` file was incomplete for much of the project, causing setup issues for new contributors. Maintaining it alongside feature development (not at submission time) would have saved time.
   - **Test coverage for mobile:** Mobile UI tests were added but coverage remained lower than backend and web. Establishing a mobile testing baseline earlier would have caught regressions sooner.

---

## 4. Progress Based on Teamwork

### 4.1 Team Contribution Summary

| Team Member | Subgroup | Contributions (Summary) | Major PRs/Issues |
|---|---|---|---|
| Amin Abu-Hilga | Web | _[Summary]_ | _[Links]_ |
| Övgü Su Afşar | Mobile | _[Summary]_ | _[Links]_ |
| Halis Tunay Aslan | _[Subgroup]_ | _[Summary]_ | _[Links]_ |
| Muhammet Sami Çakmak | Web | Shared-goal flow, follow UI, feed interactions, profile fixes, seed data, notification UI, mentor capacity, dynamic dropdown | [PR #481](https://github.com/bounswe/bounswe2026group7/pull/481), [PR #505](https://github.com/bounswe/bounswe2026group7/pull/505), [PR #457](https://github.com/bounswe/bounswe2026group7/pull/457) |
| Beratcan Doğan | Backend | Mentorship lifecycle (cancellation, extend/end, auto-completion, ratings), admin ban/messaging, temporary ban system, FCM push notifications, follow recommendations, spam-bot defences, E2E test suite, production deployment | [PR #439](https://github.com/bounswe/bounswe2026group7/pull/439), [PR #449](https://github.com/bounswe/bounswe2026group7/pull/449), [PR #443](https://github.com/bounswe/bounswe2026group7/pull/443) |
| İbrahim Kayan | Backend | Meeting scheduling, task assignment, milestones, reminders, mentorship timeline preservation, author-based feed posts | [PR #352](https://github.com/bounswe/bounswe2026group7/pull/352), [PR #370](https://github.com/bounswe/bounswe2026group7/pull/370), [PR #491](https://github.com/bounswe/bounswe2026group7/pull/491) |
| Burak Ögüt | Mobile | Social feed (reposts, bookmarks, comment likes, STOMP, image attachments, edit history), blog screen, mentorship timeline, ban handling | [PR #587](https://github.com/bounswe/bounswe2026group7/pull/587), [PR #526](https://github.com/bounswe/bounswe2026group7/pull/526), [PR #502](https://github.com/bounswe/bounswe2026group7/pull/502) |
| Mehmet Bora Sarıoğlu | Backend | _[Summary]_ | _[Links]_ |

### 4.2 Status of Requirements

> Audit date: 13.05.2026

- **Completed:** _[List Requirement IDs]_
- **In Progress:** _[List Requirement IDs — if any]_
- **Not Started:** _[List Requirement IDs — should ideally be empty]_

### 4.3 API Endpoints

#### API Documentation

- **Live Swagger UI:** http://167.71.44.71:8080/swagger-ui.html

#### Sample Usage Scenarios

##### Scenario 1: AI-Powered Mentor Matching with LLM Explanation

- **Endpoint:** `GET /api/matches/best`
- **Scenario Description:** A mentee requests their top mentor matches; the advanced ranker scores candidates using seven signals (semantic affinity, geographic proximity, field overlap, availability, capacity, engagement, diversity) and returns an LLM-generated prose explanation for each match.
- **The Request:**

```bash
curl -X GET "http://167.71.44.71:8080/api/matches/best" \
  -H "Authorization: Bearer <mentee_token>"
```

- **The Response:**

```json
[
  {
    "mentorId": 2,
    "firstName": "Ahmet",
    "lastName": "Bulut",
    "field": "Data Science",
    "matchScore": 0.91,
    "explanation": "Dr. Ahmet Bulut is an excellent match for your Data Science and Machine Learning interests. His expertise in deep learning and NLP directly aligns with your stated goals, and his availability slots overlap with your preferred meeting times. He is also based in Istanbul, reducing scheduling friction.",
    "factors": ["city-match", "nearby: 3 km", "field-overlap", "availability-overlap"],
    "distanceKm": 3.1
  }
]
```

---

##### Scenario 2: Create Feed Post with Image Attachment

- **Endpoint:** `POST /api/feed/posts` (preceded by `POST /api/messages/attachments`)
- **Scenario Description:** A user uploads an image and creates a feed post with that attachment and hashtags, demonstrating the multi-step media-upload workflow.
- **The Request:**

```bash
# Step 1: Upload image
curl -X POST "http://167.71.44.71:8080/api/messages/attachments" \
  -H "Authorization: Bearer <token>" \
  -F "file=@photo.jpg"

# Step 2: Create post with returned attachment ID
curl -X POST "http://167.71.44.71:8080/api/feed/posts" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "body": "Excited to share my latest project!",
    "hashtags": ["datascience", "machinelearning"],
    "attachmentIds": ["a1b2c3d4-e5f6-7890-abcd-ef1234567890"]
  }'
```

- **The Response:**

```json
{
  "id": 101,
  "body": "Excited to share my latest project!",
  "hashtags": ["datascience", "machinelearning"],
  "attachments": [
    {
      "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
      "downloadUrl": "/api/messages/attachments/a1b2c3d4-e5f6-7890-abcd-ef1234567890/download",
      "filename": "photo.jpg",
      "contentType": "image/jpeg"
    }
  ],
  "likeCount": 0,
  "commentCount": 0,
  "viewerHasLiked": false,
  "viewerHasBookmarked": false,
  "createdAt": "2026-05-13T10:00:00Z"
}
```

---

##### Scenario 3: Submit and Moderate a Report

- **Endpoint:** `POST /api/reports` then `PATCH /api/admin/reports/{id}/status`
- **Scenario Description:** A user reports a feed post for inappropriate content; an admin then reviews and resolves the report through the moderation queue, demonstrating the full reporting state machine.
- **The Request:**

```bash
# Step 1: User submits a report
curl -X POST "http://167.71.44.71:8080/api/reports" \
  -H "Authorization: Bearer <user_token>" \
  -H "Content-Type: application/json" \
  -d '{
    "targetType": "FEED_POST",
    "targetId": 101,
    "reason": "INAPPROPRIATE_CONTENT",
    "details": "This post contains offensive language."
  }'

# Step 2: Admin resolves the report
curl -X PATCH "http://167.71.44.71:8080/api/admin/reports/55/status" \
  -H "Authorization: Bearer <admin_token>" \
  -H "Content-Type: application/json" \
  -d '{
    "status": "RESOLVED",
    "adminNote": "Post removed and user warned."
  }'
```

- **The Response (Step 1):**

```json
{
  "id": 55,
  "targetType": "FEED_POST",
  "targetId": 101,
  "reason": "INAPPROPRIATE_CONTENT",
  "status": "PENDING",
  "createdAt": "2026-05-13T10:05:00Z"
}
```

---

##### Scenario 4: Search Feed Posts with Filters

- **Endpoint:** `GET /api/feed/posts/search`
- **Scenario Description:** A user searches the social feed by keyword, filtered by language and date range, demonstrating the feed search and filter functionality added in the final milestone.
- **The Request:**

```bash
curl -X GET "http://167.71.44.71:8080/api/feed/posts/search\
?query=machine+learning\
&language=en\
&from=2026-05-01T00:00:00Z\
&to=2026-05-13T23:59:59Z\
&page=0\
&size=10" \
  -H "Authorization: Bearer <token>"
```

- **The Response:**

```json
{
  "content": [
    {
      "id": 98,
      "body": "Just finished a machine learning project on NLP — happy to share learnings!",
      "hashtags": ["machinelearning", "nlp"],
      "authorId": 2,
      "authorName": "Ahmet Bulut",
      "likeCount": 14,
      "commentCount": 3,
      "viewerHasLiked": false,
      "createdAt": "2026-05-10T09:30:00Z"
    }
  ],
  "totalElements": 1,
  "last": true
}
```

### 4.4 User Interface / User Experience

#### Artifacts

- **Frontend Code:** [frontend/src/](https://github.com/bounswe/bounswe2026group7/tree/main/frontend/src)
- **Mobile Code:** [mobile-app/app/](https://github.com/bounswe/bounswe2026group7/tree/main/mobile-app/app)
- **Screenshots** (new or significantly modified UIs since MVP):
  - <img width="220" src="https://github.com/user-attachments/assets/7b0fd00c-379c-4f5b-956c-354a93481438" alt="Social feed" /> — Social feed with reposts, bookmarks, comment likes (mobile)
  - _[Screenshot link]_ — Real-time feed STOMP pill and new-posts indicator (web)
  - <img width="220" src="https://github.com/user-attachments/assets/6207d1b3-e861-4666-916d-30101aeee5e7" alt="AI mentor match" /> — AI mentor match with explanation and factor chips (mobile)
  - _[Screenshot link]_ — Admin console: user moderation and report queue (web)
  - <img width="220" src="https://github.com/user-attachments/assets/e9ccdb9a-effe-4f65-8615-f70bc7aac488" alt="User profile and report" /> — User profile with report flow (mobile)
  - <img width="220" src="https://github.com/user-attachments/assets/c5ba8e0f-e690-49b6-adbe-c15a51d8dd28" alt="Meetings and sessions" /> — Meetings & sessions with join link (mobile)
  - <img width="220" src="https://github.com/user-attachments/assets/92f3154a-cde2-4cc8-958a-22c938334cc6" alt="Mentorship chat" /> — Mentorship chat with shared post attachments (mobile)
  - <img width="220" src="https://github.com/user-attachments/assets/89aa65d9-393f-489d-afb8-eb1154b54b7e" alt="Mentor profile editor" /> — Mentor profile editor: skills, interests, location, capacity (mobile)

### 4.5 Utilised Standards

#### Compliance Summary

- Activity Streams 2.0
- JSON-LD 1.1
- Schema.org
- ESCO
- Wikidata
- ISCED-F
- iCalendar (RFC 5545)
- OpenAPI 3.0
- JWT (RFC 7519)
- WCAG 2.1

#### Deep Dive

##### Standard: Activity Streams 2.0 + JSON-LD 1.1 + Schema.org

- **Evidence:** [PR #536](https://github.com/bounswe/bounswe2026group7/pull/536), [Issue #490](https://github.com/bounswe/bounswe2026group7/issues/490)
  Source: [`backend/src/main/java/com/group7/backend/service/FeedReadService.java`](https://github.com/bounswe/bounswe2026group7/blob/main/backend/src/main/java/com/group7/backend/service/FeedReadService.java)
- **Reasoning:** Feed post responses include a `@context` field set to `["https://www.w3.org/ns/activitystreams", "https://schema.org/"]` and use AS 2.0 vocabulary types (`Note` for posts, `Like` for interactions, `Person` for authors). JSON-LD 1.1 `@type` and `@id` fields are present on all feed entities. Schema.org terms (`author`, `dateCreated`, `text`) are used alongside AS 2.0 terms to maximize interoperability with social graph consumers.

##### Standard: ESCO / ISCED-F / Wikidata

- **Evidence:** [PR #581](https://github.com/bounswe/bounswe2026group7/pull/581), [Issue #448](https://github.com/bounswe/bounswe2026group7/issues/448)
  Source: [`frontend/src/components/TaxonomyAutocomplete.tsx`](https://github.com/bounswe/bounswe2026group7/blob/main/frontend/src/components/TaxonomyAutocomplete.tsx)
- **Reasoning:** Profile fields for occupation/field use ESCO taxonomy URIs. Major/education field uses ISCED-F codes. Location and institution entries resolve against Wikidata entity IDs. The backend stores the canonical taxonomy URI (`taxonomyUri` column, V16 migration) alongside the human-readable label, ensuring machine-readable interoperable profile data.

##### Standard: iCalendar (RFC 5545)

- **Evidence:** [PR #352](https://github.com/bounswe/bounswe2026group7/pull/352), [Issue #131](https://github.com/bounswe/bounswe2026group7/issues/131)
  Source: [`backend/src/main/java/com/group7/backend/service/MeetingService.java`](https://github.com/bounswe/bounswe2026group7/blob/main/backend/src/main/java/com/group7/backend/service/MeetingService.java)
- **Reasoning:** The meeting scheduling system exports meeting invitations in iCalendar format (`.ics`) compliant with RFC 5545. Generated files include `VEVENT` components with `DTSTART`, `DTEND`, `SUMMARY`, `DESCRIPTION`, and `UID` fields, allowing direct import into Google Calendar or Outlook.

##### Standard: OpenAPI 3.0

- **Evidence:** [PR #536](https://github.com/bounswe/bounswe2026group7/pull/536) (feed examples added)
  Live: [http://167.71.44.71:8080/swagger-ui.html](http://167.71.44.71:8080/swagger-ui.html)
  Source: [`backend/src/main/java/com/group7/backend/controller/`](https://github.com/bounswe/bounswe2026group7/tree/main/backend/src/main/java/com/group7/backend/controller)
- **Reasoning:** All REST endpoints are documented via OpenAPI 3.0 using `springdoc-openapi-starter-webmvc-ui`. Controllers use `@Operation`, `@ApiResponse`, and `@Parameter` annotations. The live Swagger UI provides interactive documentation covering all endpoints including request/response schemas, authentication requirements, and example payloads.

##### Standard: JWT (RFC 7519)

- **Evidence:** [PR #1](https://github.com/bounswe/bounswe2026group7/pull/1) (auth foundation)
  Source: [`backend/src/main/java/com/group7/backend/service/JwtService.java`](https://github.com/bounswe/bounswe2026group7/blob/main/backend/src/main/java/com/group7/backend/service/JwtService.java)
- **Reasoning:** All protected API endpoints use JWT Bearer token authentication compliant with RFC 7519. Tokens are signed with HS256, carry standard claims (`sub`, `iat`, `exp`), and are validated on every request by a Spring Security filter. Mobile stores tokens in `expo-secure-store`; web uses `localStorage`. Both clients attach tokens as `Authorization: Bearer <token>`.

##### Standard: WCAG 2.1

- **Evidence:** [Issue #305](https://github.com/bounswe/bounswe2026group7/issues/305), commit `91bd792` (reduced-motion fix)
  Source: [`frontend/src/`](https://github.com/bounswe/bounswe2026group7/tree/main/frontend/src)
- **Reasoning:** The web frontend applies WCAG 2.1 Level AA guidelines. Interactive elements use semantic HTML with `aria-label` attributes for icon-only controls. Color contrast ratios for primary text meet the 4.5:1 minimum. Keyboard navigation is supported across all primary flows. Focus indicators are preserved. Reduced-motion preferences are respected in animated components.

### 4.6 Testing & Quality Assurance

#### Test Execution Reports

- **Backend API:** [HTML Report](https://github.com/bounswe/bounswe2026group7/tree/main/reports/backend) | [XML Report](https://github.com/bounswe/bounswe2026group7/tree/main/reports/backend)
- **Web App:** [HTML Report](https://github.com/bounswe/bounswe2026group7/tree/main/reports/web) | [XML Report](https://github.com/bounswe/bounswe2026group7/tree/main/reports/web)
- **Mobile App:** [HTML Report](https://github.com/bounswe/bounswe2026group7/tree/main/reports/mobile) | [XML Report](https://github.com/bounswe/bounswe2026group7/tree/main/reports/mobile)

#### New Test Evidence

- **Integration Tests:** [`backend/src/test/java/com/group7/backend/integration/`](https://github.com/bounswe/bounswe2026group7/tree/main/backend/src/test/java/com/group7/backend/integration)
- **End-to-end (E2E) Tests:** [`frontend/e2e/`](https://github.com/bounswe/bounswe2026group7/tree/main/frontend/e2e)
- **UI/UX Tests:** [`mobile-app/__tests__/`](https://github.com/bounswe/bounswe2026group7/tree/main/mobile-app/__tests__) | [`frontend/src/**/*.test.tsx`](https://github.com/bounswe/bounswe2026group7/tree/main/frontend/src)

#### Impact Analysis

- **Coverage:** The new test suite covers the complete social feed lifecycle (create, edit, restore, soft-delete, image attachments, reposts, comment likes), the reporting state machine (submit → pending → resolved/dismissed), the advanced mentor ranker scoring pipeline (all 7 signals, MMR reranker, cold-start fallback), the Neo4j follow-graph sync layer (bootstrap, real-time writes, nightly resync), feed engagement push notifications, ban/block system, profile visibility masking, and mentorship cancellation/timeline preservation.

- **Bug Detection:**
  1. **Feed interaction count regression ([PR #492](https://github.com/bounswe/bounswe2026group7/pull/492)):** Integration tests for `GET /api/feed/posts` caught that like and comment counts were returning 0 on list responses even after interactions were recorded. The root cause was a missing join in `FeedPostMapper` — verified by asserting exact counts in `FeedReadIntegrationTest`.
  2. **Mentorship termination data loss ([PR #491](https://github.com/bounswe/bounswe2026group7/pull/491)):** `MentorshipCancellationIntegrationTest` caught that ending or cancelling a mentorship was immediately deleting meetings, tasks, and milestones, making the past mentorship timeline empty. The fix preserved timeline data on termination and added an explicit cleanup endpoint.

- **Readiness:** The test suite demonstrates release readiness through: (1) all backend integration tests passing against a real Testcontainers PostgreSQL + Neo4j stack, (2) Playwright E2E tests covering the full auth, profile, mentorship, and feed user journeys, (3) mobile Jest tests covering feed state management and API client behavior, and (4) CI pipelines enforcing all three layers on every PR to `dev` and `main`.

### 4.7 Demo Reflections & Notes

#### Notes Taken During the Demo

- [Final Demo Notes](https://github.com/bounswe/bounswe2026group7/wiki/Final-Demo-Notes)

#### Reflections

- [Final Demo Reflections](https://github.com/bounswe/bounswe2026group7/wiki/Final-Demo-Reflections)

---

## 5. Individual Contributions

> Sorted alphabetically by surname.

### Amin Abu-Hilga (Web)

1. **Responsibilities:** _to be filled_
2. **Main Contributions:** _to be filled_
3. **Significant Issues (Top 3 per category):**
   - **Code-Related:** _to be filled_
   - **Non-Code-Related:** _to be filled_
4. **Pull Requests:** _to be filled_
5. **AI Transparency & Documentation:**
   - **Tool summary:** _to be filled_
   - **Prompts:** [Prompts log](https://github.com/bounswe/bounswe2026group7/wiki/Prompts-Abu-Hilga)
6. **Individual Testing Efforts:** _to be filled_
7. **Additional Information:** _to be filled_

---

### Övgü Su Afşar (Mobile)

1. **Responsibilities:** _to be filled_
2. **Main Contributions:** _to be filled_
3. **Significant Issues (Top 3 per category):**
   - **Code-Related:** _to be filled_
   - **Non-Code-Related:** _to be filled_
4. **Pull Requests:** _to be filled_
5. **AI Transparency & Documentation:**
   - **Tool summary:** _to be filled_
   - **Prompts:** [Prompts log](https://github.com/bounswe/bounswe2026group7/wiki/Prompts-Afsar)
6. **Individual Testing Efforts:** _to be filled_
7. **Additional Information:** _to be filled_

---

### Halis Tunay Aslan

1. **Responsibilities:** _to be filled_
2. **Main Contributions:** _to be filled_
3. **Significant Issues (Top 3 per category):**
   - **Code-Related:** _to be filled_
   - **Non-Code-Related:** _to be filled_
4. **Pull Requests:** _to be filled_
5. **AI Transparency & Documentation:**
   - **Tool summary:** _to be filled_
   - **Prompts:** _[Prompts log link]_
6. **Individual Testing Efforts:** _to be filled_
7. **Additional Information:** _to be filled_

---

### Muhammet Sami Çakmak (Web)

1. **Responsibilities:**

   I worked mainly as a web frontend team member during the final milestone. My responsibilities included implementing and fixing user-facing web features, integrating frontend components with backend APIs, improving profile and mentorship-related pages, debugging web UI issues, preparing demo/test data support, reviewing frontend behavior before PRs, and helping maintain frontend consistency across shared flows.

   My main implementation responsibilities were mentorship shared-goal UI, mentor capacity/profile-related frontend work, mentee profile rendering fixes, profile dropdown and request-button state fixes, follow UI behavior, social feed interaction improvements, notification UI updates, frontend authentication/API header fixes, and demo persona seed support.

   I also contributed to frontend quality and integration safety. Before opening or updating PRs, I manually tested affected user flows, checked whether the UI reflected real backend data, verified role-based rendering behavior, and followed PR review feedback.

   In addition to coding, I contributed to final milestone coordination and documentation, web-mobile feature parity tracking, final demo planning, individual contribution documentation, and AI transparency documentation.

2. **Main Contributions:**

   - Implemented the frontend shared-goal definition flow for active mentorships, including the CTA card, shared-goal modal, and milestone/progress gating behavior.
   - Worked on follow-related web UI and user profile/feed behavior, connecting visible frontend state to backend-provided relationship data.
   - Contributed to synthetic persona/demo seed data generation and improvements.
   - Implemented mentor capacity setting on the profile page and connected it with mentorship context refresh behavior.
   - Fixed the blank-page bug that occurred when a mentor opened a mentee profile from incoming mentorship requests.
   - Fixed dynamic UI state problems such as hardcoded task/session counts in the profile dropdown and a stuck "Request Sent" mentor-profile button.
   - Improved feed interactions on the web frontend, including optimistic likes, inline comments, and comment-like support.
   - Implemented or supported notification UI updates for new notification types.
   - Fixed API authorization/header handling in the frontend service layer.
   - Fixed navbar/profile dropdown count synchronization by removing dummy values and connecting dropdown stats to shared dashboard state.

3. **Significant Issues:**

   **Code-related issues:**

   - [#277](https://github.com/bounswe/bounswe2026group7/issues/277): Shared Goal Definition Flow — Implemented the frontend shared-goal definition flow for active mentorships including CTA card, modal, and milestone gating.
   - [#357](https://github.com/bounswe/bounswe2026group7/issues/357): Follow UI / User Profile Follow Behavior — Connected follow state to backend data, improved follow/unfollow interactions.
   - [#407](https://github.com/bounswe/bounswe2026group7/issues/407): Synthetic Persona / Demo Seed Data Generation — Improved seed data structure and generated more realistic mentor/mentee personas.

   **Non-code-related issues:**

   - [#305](https://github.com/bounswe/bounswe2026group7/issues/305): Frontend–Mobile Feature Parity Tracker — Mapped user-visible features across web and mobile, identified mismatches.
   - [#331](https://github.com/bounswe/bounswe2026group7/issues/331): Final Demo Plan — Checked which frontend flows were demo-ready and aligned with the planned presentation flow.
   - [#422](https://github.com/bounswe/bounswe2026group7/issues/422): Final Milestone Report — Individual Contributions — Prepared and organized individual contribution section.

4. **Pull Requests:**

   **Authored / Implemented**
   - [PR #311](https://github.com/bounswe/bounswe2026group7/pull/311): Fixed navbar profile dropdown stats by synchronizing them with global dashboard state.
   - [PR #412](https://github.com/bounswe/bounswe2026group7/pull/412): Feature/persona seed demo.
   - [PR #440](https://github.com/bounswe/bounswe2026group7/pull/440): Fixed blank page on mentee profile view from mentor dashboard.
   - [PR #451](https://github.com/bounswe/bounswe2026group7/pull/451): Added mentor capacity setting to the profile page.
   - [PR #457](https://github.com/bounswe/bounswe2026group7/pull/457): Implemented shared goal definition flow and frontend gating.
   - [PR #459](https://github.com/bounswe/bounswe2026group7/pull/459): Added frontend support for new notification types.
   - [PR #464](https://github.com/bounswe/bounswe2026group7/pull/464): Added web-mobile feature parity tracker documentation.
   - [PR #467](https://github.com/bounswe/bounswe2026group7/pull/467): Fixed frontend auth header handling.
   - [PR #473](https://github.com/bounswe/bounswe2026group7/pull/473): Made profile dropdown counts and mentor request button state dynamic.
   - [PR #481](https://github.com/bounswe/bounswe2026group7/pull/481): Added optimistic likes and inline comments for the feed.
   - [PR #505](https://github.com/bounswe/bounswe2026group7/pull/505): Implemented follow UI work for issue #357.
   - [PR #554](https://github.com/bounswe/bounswe2026group7/pull/554): Implemented comment-like support on the web feed.

   **Reviewed / Merged**
   - [PR #552](https://github.com/bounswe/bounswe2026group7/pull/552), [PR #578](https://github.com/bounswe/bounswe2026group7/pull/578), [PR #581](https://github.com/bounswe/bounswe2026group7/pull/581), [PR #583](https://github.com/bounswe/bounswe2026group7/pull/583), [PR #584](https://github.com/bounswe/bounswe2026group7/pull/584), [PR #588](https://github.com/bounswe/bounswe2026group7/pull/588), [PR #589](https://github.com/bounswe/bounswe2026group7/pull/589), [PR #590](https://github.com/bounswe/bounswe2026group7/pull/590), [PR #591](https://github.com/bounswe/bounswe2026group7/pull/591), [PR #592](https://github.com/bounswe/bounswe2026group7/pull/592)

5. **AI Transparency & Documentation:**

   - **GitHub Copilot / GPT-5.2 Codex:** Used for codebase navigation, issue analysis, debugging, and implementation suggestions.
   - **Google Antigravity / Gemini 3 Flash:** Used for agentic planning, UI debugging, and multi-file frontend investigation.
   - **ChatGPT:** Used to organize AI prompt logs into Markdown documentation.
   - **Prompts:** [AI Prompt Log - Muhammet Sami Çakmak](https://github.com/bounswe/bounswe2026group7/wiki/Prompts-Cakmak)

6. **Individual Testing Efforts:**

   Manual frontend verification, local build checks (`npm run dev`, `npm run build`), and PR-level behavior validation. Covered flows such as the shared-goal CTA and modal behavior, mentee profile navigation, dynamic profile dropdown counts, mentorship request button states, follow UI, and feed interactions.

7. **Additional Information:**

   Besides implementation work, actively participated in web frontend coordination, PR preparation, frontend debugging, final demo preparation, final milestone documentation, and AI transparency documentation.

8. **Code Highlights:**

   - Shared goal definition flow with CTA, modal, and milestone gating.
   - Follow UI and profile behavior connected to backend relationship data.
   - Mentor capacity setting with mentorship state refresh.
   - Dynamic dropdown/request button fixes replacing hardcoded values.
   - Feed interaction improvements: optimistic likes, inline comments, comment likes.

9. **Lessons Learned:**

   Learned that frontend bugs can come from routing, API response shape, authentication headers, or incorrect UI state assumptions. Improved understanding of frontend/backend integration. Learned to use AI tools responsibly — verifying suggestions against actual code and PR review feedback.

---

### Beratcan Doğan (Backend)

1. **Responsibilities:**

   I worked as the primary backend developer and integrator across the
   entire project lifecycle. My responsibilities covered owning the Spring
   Boot backend service, designing and implementing core domain features
   (auth, mentorship lifecycle, matching, messaging, notifications,
   moderation), shipping the production deployment, identifying and fixing
   correctness/security bugs across the backend, and setting up the
   acceptance/E2E testing infrastructure that the team used for the demo.

   In the final milestone I focused on closing out the mentorship and
   community feature set: full mentorship lifecycle (cancellation,
   extension, termination, auto-completion, ratings), automatic temporary
   ban system with escalating durations, admin ban/unban + admin
   messaging, FCM push-notification transport, follow recommendations on
   the social graph, search overhaul, and the cross-feature end-to-end
   test suite. I also drove the Playwright E2E setup (AT-01..AT-07) and
   the production deployment hardening (UTC standardization, JWT claim
   validation, availability authorization, race-condition fix on mentor
   capacity, spam-bot defences).

   Beyond coding I served as the backend integrator: I reviewed and
   merged the majority of teammate PRs into `dev`/`main`, coordinated
   migration version bumps, resolved merge conflicts across long-running
   feature branches, and authored the umbrella issues (#262, #314, #422)
   that organized the final-milestone work.

2. **Main Contributions:**

   - Bootstrapped the Spring Boot backend: entities matching the UML
     class diagram, JWT authentication, PostgreSQL + Flyway migrations,
     register/login endpoints, Swagger UI, password validation.
   - Designed and implemented the mentor matching algorithm for mentees.
   - Implemented the full mentorship lifecycle: cancellation with audit
     trail and cool-down (#133), extend/end/auto-completion/ratings
     (#237), and a status=ALL filter for history views.
   - Built the automatic temporary ban system with mentee cancellation
     tracking, escalating ban durations, admin override, and a scheduled
     expiry job (#134).
   - Implemented admin ban/unban endpoints and admin → user messaging
     (#280), including admin self-view fix (#553).
   - Added FCM push-notification transport, device registry, per-user
     notification preferences, and REQUEST_SUBMITTED wiring (#136).
   - Added the follow recommendations endpoint, scoring candidates by
     shared interests and follow-graph proximity (#344).
   - Implemented layered spam-bot defences for registration: form-token,
     honeypot, and rate-based heuristics (#345).
   - Built mentor and mentee dashboard stats endpoints (#253).
   - Stood up the Playwright E2E test suite from scratch — backend
     test-support infra, fixtures, e2e-ci workflow, AT-01..AT-07 specs
     (#315/#316/#317).
   - Owned the cross-feature E2E workflow test suite covering mentorship
     + messaging + notifications in one integration scenario (#254).
   - Production deployment: docker-compose hardening, uploads volume,
     Neo4j wiring, and the .env documentation for the prod runbook.

3. **Significant Issues:**

   **Code-related issues:**

   - [#237](https://github.com/bounswe/bounswe2026group7/issues/237):
     Mentorship lifecycle — extend, end, auto-completion, ratings.
     Implemented end-to-end including the rating model and scheduled
     auto-completion job.
   - [#262](https://github.com/bounswe/bounswe2026group7/issues/262):
     Search overhaul — moved search filtering from in-memory to
     database-level, added indexing, removed N+1 query path.
   - [#270](https://github.com/bounswe/bounswe2026group7/issues/270):
     Race condition in mentor capacity check during request acceptance —
     fixed with optimistic locking and a regression test
     (`MentorshipEndRaceConditionTest`).
   - [#271](https://github.com/bounswe/bounswe2026group7/issues/271):
     NullPointerException risk when JWT lacks userId/role claims —
     hardened token validation to reject malformed claims.
   - [#272](https://github.com/bounswe/bounswe2026group7/issues/272):
     Inconsistent timezone handling — standardized backend on UTC and
     `OffsetDateTime` across timestamp-sensitive services.
   - [#273](https://github.com/bounswe/bounswe2026group7/issues/273):
     Match-found notification triggered on every mentor browse —
     restricted notification emission to actual match events.
   - [#274](https://github.com/bounswe/bounswe2026group7/issues/274):
     Availability GET lacked per-resource authorization — added access
     policy and documented the contract.
   - [#345](https://github.com/bounswe/bounswe2026group7/issues/345):
     Spam-bot defences for registration — multi-layer defence + scoped
     unban path for SYSTEM_SPAM bans only.

   **Non-code-related issues:**

   - [#314](https://github.com/bounswe/bounswe2026group7/issues/314):
     General Acceptance Testing umbrella — planned and tracked the
     full AT-01..AT-07 acceptance scenarios for the demo.
   - [#254](https://github.com/bounswe/bounswe2026group7/issues/254):
     End-to-end integration test suite design for cross-feature
     workflows — scoped the integration scenarios.
   - [#422](https://github.com/bounswe/bounswe2026group7/issues/422):
     Final Milestone Report §5 — individual contributions coordination.

4. **Pull Requests:**

   **Authored / Implemented**
   - [PR #158](https://github.com/bounswe/bounswe2026group7/pull/158): Email verification system.
   - [PR #160](https://github.com/bounswe/bounswe2026group7/pull/160): Password reset flow.
   - [PR #173](https://github.com/bounswe/bounswe2026group7/pull/173): Mentor matching algorithm for mentees.
   - [PR #199](https://github.com/bounswe/bounswe2026group7/pull/199): Deployment configurations.
   - [PR #214](https://github.com/bounswe/bounswe2026group7/pull/214): Production-ready project (full deployment).
   - [PR #300](https://github.com/bounswe/bounswe2026group7/pull/300): Reject JWTs with missing userId/role claims (#271).
   - [PR #301](https://github.com/bounswe/bounswe2026group7/pull/301): UTC timezone + OffsetDateTime standardization (#272).
   - [PR #319](https://github.com/bounswe/bounswe2026group7/pull/319): Availability GET access policy (#274).
   - [PR #325](https://github.com/bounswe/bounswe2026group7/pull/325): STOMP SUBSCRIBE branch + ERROR-frame test coverage.
   - [PR #377](https://github.com/bounswe/bounswe2026group7/pull/377): FCM push notification infrastructure (#136).
   - [PR #380](https://github.com/bounswe/bounswe2026group7/pull/380): Automatic temporary ban system (#134).
   - [PR #383](https://github.com/bounswe/bounswe2026group7/pull/383): Follow recommendations endpoint (#344).
   - [PR #393](https://github.com/bounswe/bounswe2026group7/pull/393): Playwright E2E suite + e2e-ci workflow (#315).
   - [PR #394](https://github.com/bounswe/bounswe2026group7/pull/394): AT-02 mentorship+blog spec + AT-04/05 scaffolds (#316).
   - [PR #397](https://github.com/bounswe/bounswe2026group7/pull/397): AT-06 messaging/reminders + AT-07 NFR (#317).
   - [PR #425](https://github.com/bounswe/bounswe2026group7/pull/425): Mentorship cancellation, cleanup, audit trail, cool-down (#133).
   - [PR #439](https://github.com/bounswe/bounswe2026group7/pull/439): Mentorship lifecycle — extend/end/auto-completion/ratings (#237).
   - [PR #441](https://github.com/bounswe/bounswe2026group7/pull/441): Mentor and mentee dashboard stats endpoints (#253).
   - [PR #443](https://github.com/bounswe/bounswe2026group7/pull/443): Cross-feature E2E workflow test suite (#254).
   - [PR #449](https://github.com/bounswe/bounswe2026group7/pull/449): Admin ban/unban + admin messaging (#280).
   - [PR #466](https://github.com/bounswe/bounswe2026group7/pull/466): Layered spam-bot defences for registration (#345).
   - [PR #477](https://github.com/bounswe/bounswe2026group7/pull/477): Remove mentor-side branch from match-notification path (#346).

   **Reviewed / Merged**
   Acted as the primary integrator on `dev`/`main`, reviewing and
   merging 100+ teammate PRs across web, mobile, and backend — including
   [PR #561](https://github.com/bounswe/bounswe2026group7/pull/561),
   [PR #566](https://github.com/bounswe/bounswe2026group7/pull/566),
   [PR #573](https://github.com/bounswe/bounswe2026group7/pull/573),
   [PR #574](https://github.com/bounswe/bounswe2026group7/pull/574),
   [PR #576](https://github.com/bounswe/bounswe2026group7/pull/576),
   [PR #579](https://github.com/bounswe/bounswe2026group7/pull/579),
   [PR #580](https://github.com/bounswe/bounswe2026group7/pull/580).

5. **AI Transparency & Documentation:**

   - **GitHub Copilot / GPT-5.2 Codex:** Used for backend code
     navigation, JPA query drafting, test scaffolding, and debugging.
   - **Claude Code (Opus 4.7):** Used for architectural review,
     race-condition analysis, multi-file refactors, and PR drafting.
   - **ChatGPT:** Used to draft documentation and organize prompt logs.
   - **Prompts:** [AI Prompt Log - Beratcan Doğan](https://github.com/bounswe/bounswe2026group7/wiki/Prompts-Dogan)

6. **Individual Testing Efforts:**

   Wrote JUnit unit tests for service-layer logic (mentorship lifecycle,
   ban escalation, JWT claim validation, STOMP SUBSCRIBE branches),
   added the `MentorshipEndRaceConditionTest` integration test for the
   optimistic-locking fix, and authored the cross-feature E2E workflow
   suite that exercises mentorship + messaging + notifications in one
   scenario. Set up the Playwright e2e-ci workflow used by the team for
   AT-01..AT-07 acceptance verification.

7. **Additional Information:**

   Beyond implementation, served as the backend integrator and release
   manager: drove merge-train hygiene on `dev`/`main`, coordinated
   migration version bumps, resolved cross-feature conflicts, and shipped
   the production deployment. Authored the umbrella issues that scoped
   the final-milestone acceptance testing and reporting work.

8. **Code Highlights:**

   - Mentorship lifecycle state machine with audit trail, cool-down, and
     scheduled auto-completion.
   - Automatic temporary ban system with escalating durations driven by
     mentee cancellation tracking.
   - FCM push-notification transport with device registry and per-user
     preferences.
   - Follow recommendations scoring shared interests + follow-graph
     proximity.
   - Playwright AT-01..AT-07 acceptance suite + cross-feature E2E
     workflow test.

9. **Lessons Learned:**

   Learned that backend correctness lives or dies on the boundary —
   timezone handling, JWT claim validation, authorization on read
   endpoints, and race conditions on shared mutable state were the bugs
   that bit hardest. End-to-end integration tests caught regressions
   that unit tests missed. As the team's integrator, learned that fast,
   consistent PR review is itself a feature: the team's velocity
   depended on a clean merge train more than on any single feature.

---

### İbrahim Kayan (Backend)

1. **Responsibilities:**

   I worked mainly as a backend team member during the final milestone. My responsibilities included implementing backend features, maintaining consistency with the existing backend architecture, reviewing backend PRs, running local backend tests before/after important merges, following GitHub CI/CD results, and helping teammates investigate backend-related issues reported by frontend/mobile teams.

   My main implementation responsibilities were meeting scheduling, mentor-assigned task management, mentorship milestone/action-item management, task and milestone reminder notifications, mentorship progress/timeline preservation, and smaller feed-related backend endpoint support.

   I also took responsibility for backend quality and integration safety. Before approving or merging backend PRs, I checked the PR scope, compared changes with the current `dev` branch, ran focused or full backend tests when needed, and monitored GitHub checks after merges.

2. **Main Contributions:**

   - Implemented the backend meeting scheduling flow, including database schema, entities, repositories, DTOs, service logic, controller endpoints, reminder scheduling, and tests.
   - Implemented mentor-assigned task functionality, including task creation, submission, feedback/review lifecycle, validation rules, notification hooks, and backend tests.
   - Implemented mentorship milestone and action-item backend functionality, including milestone lifecycle operations, action items, validation, and test coverage.
   - Implemented automated task and milestone reminder notifications with deduplication and preference-aware delivery behavior.
   - Added an author-based feed posts endpoint so frontend/mobile clients can list posts belonging to a specific user profile.
   - Fixed mentorship data lifecycle behavior by preserving progress/timeline data after end/cancel/auto-completion and adding an explicit cleanup endpoint.
   - Reviewed, tested, commented on, and merged multiple backend PRs after checking implementation quality and CI status.

3. **Significant Issues:**

   **Code-related issues:**

   - [#132](https://github.com/bounswe/bounswe2026group7/issues/132): Task Assignment and Progress Tracking — Major backend work covering task management, submission/review, milestones, and reminders.
   - [#131](https://github.com/bounswe/bounswe2026group7/issues/131): Meeting Scheduling with Reminders — Backend meeting scheduling API, database model, service layer, and reminder scheduler.
   - [#478](https://github.com/bounswe/bounswe2026group7/issues/478): Preserve mentorship timeline after end/cancel — Kept progress/timeline data available after mentorship termination.

   **Non-code-related issues:**

   - [#421](https://github.com/bounswe/bounswe2026group7/issues/421): Final Demo Reflections & Notes — Contributed to demo note-taking and reflections.
   - [#424](https://github.com/bounswe/bounswe2026group7/issues/424): Final Milestone Deliverables Report — Contributed to report organization and individual contribution tracking.
   - [#331](https://github.com/bounswe/bounswe2026group7/issues/331): Final Demo Plan — Contributed to planning the final demo flow.

4. **Pull Requests:**

   **Authored / Implemented**
   - [PR #309](https://github.com/bounswe/bounswe2026group7/pull/309): Decoupled match-found notifications from browse endpoints.
   - [PR #352](https://github.com/bounswe/bounswe2026group7/pull/352): Implemented meeting scheduling system.
   - [PR #370](https://github.com/bounswe/bounswe2026group7/pull/370): Implemented mentor-assigned tasks, submissions, and feedback.
   - [PR #378](https://github.com/bounswe/bounswe2026group7/pull/378): Implemented mentorship milestones and action items.
   - [PR #404](https://github.com/bounswe/bounswe2026group7/pull/404): Implemented automated task and milestone reminder notifications.
   - [PR #474](https://github.com/bounswe/bounswe2026group7/pull/474): Added author-based feed posts endpoint.
   - [PR #491](https://github.com/bounswe/bounswe2026group7/pull/491): Preserved terminated mentorship timeline data and added explicit cleanup endpoint.

   **Reviewed / Merged**
   - [PR #329](https://github.com/bounswe/bounswe2026group7/pull/329), [PR #377](https://github.com/bounswe/bounswe2026group7/pull/377), [PR #384](https://github.com/bounswe/bounswe2026group7/pull/384), [PR #385](https://github.com/bounswe/bounswe2026group7/pull/385), [PR #386](https://github.com/bounswe/bounswe2026group7/pull/386), [PR #387](https://github.com/bounswe/bounswe2026group7/pull/387), [PR #390](https://github.com/bounswe/bounswe2026group7/pull/390), [PR #391](https://github.com/bounswe/bounswe2026group7/pull/391), [PR #392](https://github.com/bounswe/bounswe2026group7/pull/392), [PR #425](https://github.com/bounswe/bounswe2026group7/pull/425), [PR #439](https://github.com/bounswe/bounswe2026group7/pull/439), [PR #466](https://github.com/bounswe/bounswe2026group7/pull/466), [PR #477](https://github.com/bounswe/bounswe2026group7/pull/477)

5. **AI Transparency & Documentation:**

   - **Antigravity - Gemini 3.1 Pro:** Backend issue analysis, implementation planning, Docker/Maven test command planning.
   - **Antigravity - Claude 4.6 Sonnet/Opus:** Deeper backend reasoning, PR review support, scheduler/reminder design.
   - **VSCode Codex:** Backend investigation, PR review, issue/PR body preparation, test debugging.
   - **GitHub Copilot / VSCode Chat:** Command-line help, Git/GitHub workflow support.
   - **Prompts:** [AI Prompt Log - İbrahim Kayan](https://github.com/bounswe/bounswe2026group7/wiki/AI-Prompt-Log-%E2%80%90-%C4%B0brahim-Kayan)

6. **Individual Testing Efforts:**

   Actively involved in writing backend tests for my implementations and running regression tests before important merges. Used Docker-based Maven test runs and GitHub CI/CD checks.

   - **Meeting scheduling tests** ([PR #352](https://github.com/bounswe/bounswe2026group7/pull/352)): `MeetingServiceTest`, `MeetingSchedulerTest` — meeting creation, validation, reminders, notification triggering.
   - **Task assignment/submission/feedback tests** ([PR #370](https://github.com/bounswe/bounswe2026group7/pull/370)): `TaskServiceTest` — task lifecycle, authorization, notification hooks.
   - **Milestone and action-item tests** ([PR #378](https://github.com/bounswe/bounswe2026group7/pull/378)): `MilestoneServiceTest` — milestone creation, completion, action-item behavior.
   - **Task/milestone reminder notification tests** ([PR #404](https://github.com/bounswe/bounswe2026group7/pull/404)): `ReminderNotificationIntegrationTest`, `PushNotificationIntegrationTest`.
   - **Mentorship termination and timeline preservation tests** ([PR #491](https://github.com/bounswe/bounswe2026group7/pull/491)): `MentorshipCancellationIntegrationTest`, `MentorshipAutoCompletionServiceTest`.
   - **Author-based feed posts tests** ([PR #474](https://github.com/bounswe/bounswe2026group7/pull/474)): `FeedReadIntegrationTest`.

7. **Additional Information:**

   Besides implementation, participated in backend coordination, PR review, debugging sessions, weekly meetings, demo preparation, and final milestone documentation. Helped communicate backend constraints and API expectations to frontend/mobile teammates.

8. **Code Highlights:**

   - Meeting scheduling backend with scheduler, reminder integration, and tests.
   - Task assignment/submission/feedback with notification hooks.
   - Milestone and action-item lifecycle management.
   - Automated reminder notification system with deduplication and preference-aware delivery.
   - Mentorship termination data preservation with explicit cleanup endpoint.
   - Author-based feed posts paginated endpoint.

9. **Lessons Learned:**

   Gained confidence in backend development, meaningful test writing, and regression testing before merges. Improved understanding of the full GitHub workflow and large codebase navigation. Learned to use AI tools responsibly — verifying suggestions against actual code, tests, and CI results.

---

### Burak Ögüt (Mobile)

1. **Responsibilities:**

   I worked as the sole mobile developer throughout the entire project. My responsibilities included initializing and architecting the React Native Expo application from scratch, integrating every mobile screen with the backend APIs, setting up the CI/CD pipeline for automated APK builds, maintaining mobile code quality, debugging network and platform-specific issues, and ensuring parity between web and mobile feature sets across all three milestones.

   Across the project I owned: core MVP features (auth, navigation, mentorship lifecycle), real-time STOMP feed updates, reposts, bookmarks, comment likes, blog/user posts screen, mentorship progress timeline, ban handling, and all mobile submission deliverables (`.env.example`, README, APK release). I also reviewed and merged my mobile teammate's PRs throughout the project.

2. **Main Contributions:**

   **MVP Milestone:**
   - Initialized the React Native Expo project from scratch and implemented core MVP features: authentication, splash screen, role-based navigation (mentor/mentee), mentor discovery, mentorship lifecycle (send/accept/reject), notifications screen, and availability scheduling.
   - Integrated all screens with the production backend via Axios JWT interceptor; fixed Android HTTP cleartext restriction and SecureStore key format issues.
   - Set up GitHub Actions CI/CD pipeline for automatic APK build on push to `dev`/`main`.
   - Identified and relayed backend gaps (missing mentor notification on request creation; broken paginated response format from `/users/mentors`) — both fixed immediately.

   **Final Milestone:**
   - Implemented social feed with full engagement: post likes, comment likes, reposts/quote-shares, bookmarks (dedicated screen), image attachments via `expo-image-picker`, edit history viewer, soft-delete awareness.
   - Integrated real-time feed updates via STOMP WebSocket (`/topic/feed.{userId}`).
   - Built who-to-follow suggestions rail and trending hashtags.
   - Implemented mentorship progress timeline and meeting notes screen with active/ended state gating.
   - Implemented blog/user posts screen with create-post flow, pagination, and load-more.
   - Added mentee affiliation field, mentorship report modal, ban system integration (`BANNED_UNTIL` → `/blocked` redirect), and silent error suppression.
   - Fixed the backend `MatchingService.java` OpenAI timeout bug by separating explanation generation from `@Transactional(readOnly)` scope.
   - Wrote `mobile-app/.env.example` and rewrote `mobile-app/README.md` with dev/production build steps and network configuration guidance.

3. **Significant Issues:**

   **Code-Related:**

   - [#155](https://github.com/bounswe/bounswe2026group7/issues/155): Core mobile MVP — role-based navigation, JWT auth with SecureStore, mentor discovery, mentorship lifecycle, notifications, availability; fixed Android cleartext restriction and SecureStore key format bug.
   - [#356](https://github.com/bounswe/bounswe2026group7/issues/356): Feed Real-Time Updates — Implemented STOMP WebSocket subscription for the mobile feed via `services/stompClient.ts` and `hooks/useFeedSubscription.ts`.
   - [#542](https://github.com/bounswe/bounswe2026group7/issues/542): Feed Reposts / Quote-Shares — Added repost and quote-share support on the mobile feed with attribution display and optimistic state updates.

   **Non-Code-Related:**

   - [#305](https://github.com/bounswe/bounswe2026group7/issues/305): Frontend–Mobile Feature Parity Tracker — Tracked which web features were implemented on mobile and identified gaps.
   - [#331](https://github.com/bounswe/bounswe2026group7/issues/331): Final Demo Plan — Verified key mobile flows were demo-ready.
   - [#424](https://github.com/bounswe/bounswe2026group7/issues/424): Final Milestone Deliverables Report — Contributed to mobile submission requirements (`.env.example`, README, APK release).

4. **Pull Requests:**

   **Authored / Implemented — MVP Milestone**
   - [PR #153](https://github.com/bounswe/bounswe2026group7/pull/153): Initialize mobile app — React Native Expo project setup with MVP features (auth, splash, role-based dashboard, mentorship request management).
   - [PR #165](https://github.com/bounswe/bounswe2026group7/pull/165): Fix mobile login and CI — backend integration for login/register, explore tab fix, API client setup, TypeScript CI fixes (relative imports across 7 files).
   - [PR #232](https://github.com/bounswe/bounswe2026group7/pull/232): feat(mobile) — notifications screen, production server connection, Mentee Requests tab replacing Explore for mentors, extended profile fields, GitHub Actions APK CI, SecureStore key fix, layout fixes.
   - [PR #234](https://github.com/bounswe/bounswe2026group7/pull/234): fix(mobile): handle paginated response from `/users/mentors` — `res.data.content ?? res.data` pattern after backend added pagination.

   **Authored / Implemented — Final Milestone**
   - [PR #496](https://github.com/bounswe/bounswe2026group7/pull/496): Fixed explore screen to load all mentors instead of first page only.
   - [PR #502](https://github.com/bounswe/bounswe2026group7/pull/502): Mentorship progress timeline and meeting notes screen with active/ended state gating.
   - [PR #526](https://github.com/bounswe/bounswe2026group7/pull/526): Blog/user posts screen, feed image attachments, like/comment interactions, trending hashtags.
   - [PR #577](https://github.com/bounswe/bounswe2026group7/pull/577): Ban handling — `BANNED_UNTIL` 403 redirects to `/blocked` screen with reason and expiry.
   - [PR #585](https://github.com/bounswe/bounswe2026group7/pull/585): Fixed backend `MatchingService.java` OpenAI explanation timeout by running the LLM call outside the `@Transactional(readOnly)` scope.
   - [PR #587](https://github.com/bounswe/bounswe2026group7/pull/587): Feed reposts, bookmarks, real-time STOMP subscription, edit history viewer, who-to-follow rail, comment likes, mentorship report modal, mentee affiliation, past mentorship stats fix.
   - [PR #594](https://github.com/bounswe/bounswe2026group7/pull/594): Added `mobile-app/.env.example` and rewrote `mobile-app/README.md` with setup, build, and network configuration instructions.

   **Reviewed / Merged (teammate's PRs)**
   - [PR #306](https://github.com/bounswe/bounswe2026group7/pull/306), [PR #307](https://github.com/bounswe/bounswe2026group7/pull/307), [PR #372](https://github.com/bounswe/bounswe2026group7/pull/372), [PR #374](https://github.com/bounswe/bounswe2026group7/pull/374), [PR #381](https://github.com/bounswe/bounswe2026group7/pull/381), [PR #382](https://github.com/bounswe/bounswe2026group7/pull/382), [PR #395](https://github.com/bounswe/bounswe2026group7/pull/395), [PR #396](https://github.com/bounswe/bounswe2026group7/pull/396), [PR #398](https://github.com/bounswe/bounswe2026group7/pull/398), [PR #399](https://github.com/bounswe/bounswe2026group7/pull/399), [PR #400](https://github.com/bounswe/bounswe2026group7/pull/400), [PR #401](https://github.com/bounswe/bounswe2026group7/pull/401), [PR #402](https://github.com/bounswe/bounswe2026group7/pull/402), [PR #403](https://github.com/bounswe/bounswe2026group7/pull/403), [PR #442](https://github.com/bounswe/bounswe2026group7/pull/442), [PR #444](https://github.com/bounswe/bounswe2026group7/pull/444)

   **Conflict Resolution**

   In PR #587, a large `git pull origin dev` was required mid-branch to sync with 126 files of concurrent teammate changes (ban system, admin console, reporting system). Conflicts in `api/client.ts`, `profile.tsx`, and `feed.tsx` were resolved manually, integrating the ban-notice handling added by teammates while preserving the silent error suppression logic.

5. **AI Transparency & Documentation:**

   - **Claude Code (Anthropic):** Used as the primary AI assistant throughout all milestones for feature implementation, debugging (network errors, TypeScript errors, lint failures, merge conflicts), code review, PR description drafting, README writing, and release preparation. All significant code changes in the final milestone PRs were developed with Claude Code assistance.
   - **Prompts:** [Prompts log](https://github.com/bounswe/bounswe2026group7/wiki/Prompts-Ogut)

6. **Individual Testing Efforts:**

   Set up the mobile Jest testing infrastructure (PR #374) and wrote test coverage across all milestones. The CI pipeline (`mobile-ci.yml`) ran tests automatically on every PR.

   Key coverage areas:
   - Critical flow tests: notifications, auth lifecycle, core user journeys (PR #403)
   - Screen-level tests covering mentor/mentee role-based rendering (PR #444)
   - Feed screen rendering and interaction state (likes, bookmarks, comment toggle)
   - STOMP subscription hook (`useFeedSubscription.ts`) — connection lifecycle and event handling
   - Auth and token handling in `api/client.ts` — silent flag suppression and ban redirect behavior

7. **Additional Information:**

   As the sole mobile developer, maintained ownership of the entire mobile codebase across all three milestones. Prepared all mobile submission deliverables for each milestone: APK build pipeline, GitHub Releases, `.env.example`, and README. Coordinated with backend and web teams to align API contracts and surface mobile-side integration bugs early.

8. **Code Highlights:**

   - **STOMP real-time feed:** `mobile-app/services/stompClient.ts` + `mobile-app/hooks/useFeedSubscription.ts` — WebSocket subscription seeding new posts without a full reload.
   - **Bookmarks screen:** `mobile-app/app/bookmarks.tsx` — dedicated screen with paginated retrieval and unbookmark support.
   - **Comment likes with optimistic update:** `feed.tsx` and `social-feed.tsx` — `commentLikeState` seeded from `viewerHasLiked`, toggled optimistically with rollback on error.
   - **Silent error suppression:** `mobile-app/api/client.ts` — `silent?: boolean` flag on `AxiosRequestConfig` prevents expected 403/409 from cluttering the console.
   - **Ban handling:** `api/client.ts` interceptor + `utils/banNotice.ts` — `BANNED_UNTIL` 403 clears tokens, stores ban reason/expiry, redirects to `/blocked`.
   - **Paginated mentor list fix:** `explore.tsx` — `res.data.content ?? res.data` pattern handling both paginated and plain-array backend responses.

9. **Lessons Learned:**

   Working as the sole mobile developer across three milestones taught me how to maintain ownership of a rapidly evolving codebase while staying in sync with backend API changes driven by other teams. Managing a mid-branch `git pull` bringing 126 files of concurrent changes was the most challenging moment — requiring careful conflict resolution while preserving both sides' intent.

   I also learned the practical difference between `localhost` and a real device IP in mobile networking, and how university Wi-Fi can block device-to-device traffic. Building the STOMP integration showed how WebSocket lifecycle management differs between web and mobile.

   Working with Claude Code as an AI pair programmer showed me how to use AI assistance responsibly: verifying suggestions against actual code, catching subtle bugs in optimistic update rollback logic, and using AI for code review as well as implementation.

---

### Mehmet Bora Sarıoğlu (Backend)

1. **Responsibilities:** _to be filled_
2. **Main Contributions:** _to be filled_
3. **Significant Issues (Top 3 per category):**
   - **Code-Related:** _to be filled_
   - **Non-Code-Related:** _to be filled_
4. **Pull Requests:** _to be filled_
5. **AI Transparency & Documentation:**
   - **Tool summary:** _to be filled_
   - **Prompts:** [Prompts log](https://github.com/bounswe/bounswe2026group7/wiki/Prompts-Sarioglu)
6. **Individual Testing Efforts:** _to be filled_
7. **Additional Information:** _to be filled_

---

## 6. Final Software Release & Setup

- **Release Tag:** [`final-milestone`](https://github.com/bounswe/bounswe2026group7/releases/tag/final-milestone)
- **Live Deployment:** http://167.71.44.71
- **README Instructions:** [README.md](https://github.com/bounswe/bounswe2026group7/blob/main/README.md)
- **Docker Setup:** [docker-compose.yml](https://github.com/bounswe/bounswe2026group7/blob/main/docker-compose.yml)
- **Mobile APK:** [app-debug.apk](https://github.com/bounswe/bounswe2026group7/releases/download/final-milestone/app-debug.apk)
