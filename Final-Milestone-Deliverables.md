# Final Milestone Report of CMPE 354 Spring 2026

**Group Number:** _[Insert Group Number Here]_

> Tracking issue: [#424](https://github.com/bounswe/bounswe2026group7/issues/424)
> Sub-issues: #413 #414 #415 #416 #417 #418 #419 #420 #421 #422 #423

---

## 1. Meeting Notes

> Owner: see [#413](https://github.com/bounswe/bounswe2026group7/issues/413)

- **Meeting Notes:** _[Link to meeting notes]_

---

## 2. Project Documentation

> Owner: see [#413](https://github.com/bounswe/bounswe2026group7/issues/413)

- **Final SRS:** _[Link to SRS]_
- **Final Design:** _[Link to UML Diagrams]_
- **Deployed Web App:** _[Link]_
- **Mobile Release:** _[Link to GitHub Release with .apk]_

---

## 3. Project Review

### Executive Summary

> Owner: see [#414](https://github.com/bounswe/bounswe2026group7/issues/414)

1. **Project Status Summary:** _to be filled_
2. **Deliverable Status:** _to be filled_
3. **Final Release Notes:** _to be filled_
4. **Process Improvements:** _to be filled — reuse content from [Project Retrospective](./Project-Retrospective)_
5. **Final Milestone Demo Reflections:** _to be filled after the demo — see also [§4.7](#47-demo-reflections--notes)_
6. **What Could Have Been Done Differently:** _to be filled_

---

## 4. Progress Based on Teamwork

### 4.1 Team Contribution Summary

> Owner: see [#415](https://github.com/bounswe/bounswe2026group7/issues/415)

| Team Member | Contributions (Summary) | Major PRs/Issues |
| --- | --- | --- |
| Amin Abu-Hilga | _[Summary]_ | _[Link #1 (closed)], [Link #2 (closed)]_ |
| Övgü Su Afşar | _[Summary]_ | _[Link #1 (closed)], [Link #2 (closed)]_ |
| Muhammet Sami Çakmak | _[Summary]_ | _[Link #1 (closed)], [Link #2 (closed)]_ |
| Beratcan Doğan | _[Summary]_ | _[Link #1 (closed)], [Link #2 (closed)]_ |
| İbrahim Kayan | _[Summary]_ | _[Link #1 (closed)], [Link #2 (closed)]_ |
| Burak Ögüt | _[Summary]_ | _[Link #1 (closed)], [Link #2 (closed)]_ |
| Mehmet Bora Sarıoğlu | _[Summary]_ | _[Link #1 (closed)], [Link #2 (closed)]_ |

### 4.2 Status of Requirements

> Owner: see [#416](https://github.com/bounswe/bounswe2026group7/issues/416)
> Audit date: _to be filled_

- **Completed:** _[List Requirement IDs]_
- **In Progress:** _[List Requirement IDs]_
- **Not Started:** _[List Requirement IDs — should ideally be empty per Lab 9]_

### 4.3 API Endpoints

> Owner: see [#417](https://github.com/bounswe/bounswe2026group7/issues/417)

#### API Documentation

- **Live Swagger UI:** _[Link]_

#### Sample Usage Scenarios (4 scenarios — ≥3 new, 1 search-related)

##### Scenario 1: _[Name of Scenario]_

- **Endpoint:** `[METHOD] /api/path`
- **Scenario Description:** _[Description]_
- **The Request:**

```bash
curl -X POST "https://api.example.com/path" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{ "field": "value" }'
```

- **The Response:**

```json
{
  "field": "value"
}
```

##### Scenario 2: _[Name of Scenario]_

- **Endpoint:** `[METHOD] /api/path`
- **Scenario Description:** _[Description]_
- **The Request:**

```bash
curl -X POST "https://api.example.com/path" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{ "field": "value" }'
```

- **The Response:**

```json
{
  "field": "value"
}
```

##### Scenario 3: _[Name of Scenario]_

- **Endpoint:** `[METHOD] /api/path`
- **Scenario Description:** _[Description]_
- **The Request:**

```bash
curl -X POST "https://api.example.com/path" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{ "field": "value" }'
```

- **The Response:**

```json
{
  "field": "value"
}
```

##### Scenario 4: _[Name of Scenario — search-related]_

- **Endpoint:** `[METHOD] /api/path`
- **Scenario Description:** _[Description]_
- **The Request:**

```bash
curl -X GET "https://api.example.com/search?..." \
  -H "Authorization: Bearer <token>"
```

- **The Response:**

```json
{
  "field": "value"
}
```

### 4.4 User Interface / User Experience

> Owner: see [#418](https://github.com/bounswe/bounswe2026group7/issues/418)

#### Artifacts

- **Link to Frontend Code:** _[Link to `frontend/src/` and `mobile-app/src/` on `main`]_
- **Screenshots** (only new or significantly modified UIs since MVP):
  - _[Link]_ & _[Description]_
  - _[Link]_ & _[Description]_

### 4.5 Utilised Standards

> Owner: see [#419](https://github.com/bounswe/bounswe2026group7/issues/419)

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
- _(any others applied)_

#### Deep Dive

##### Standard: _[Name]_

- **Evidence:** _[Issue / PR link]_, _[source-code path #L<line>]_
- **Reasoning:** _[How the implementation fulfils the standard]_

##### Standard: _[Name]_

- **Evidence:** _[Issue / PR link]_, _[source-code path #L<line>]_
- **Reasoning:** _[How the implementation fulfils the standard]_

> Repeat the `Standard: ... / Evidence / Reasoning` block for every standard listed in the Compliance Summary.

### 4.6 Testing & Quality Assurance

> Owner: see [#420](https://github.com/bounswe/bounswe2026group7/issues/420)

#### Test Execution Reports (verbose XML + HTML, per layer)

- **Backend API:** _[Link to HTML Report]_ | _[Link to XML]_
- **Web App:** _[Link to HTML Report]_ | _[Link to XML]_
- **Mobile App:** _[Link to HTML Report]_ | _[Link to XML]_

#### New Test Evidence

- **Integration Tests:** _[Link to source code]_
- **End-to-end (E2E) Tests:** _[Link to source code]_
- **UI/UX Tests:** _[Link to source code]_

#### Impact Analysis

- **Coverage:** _to be filled_
- **Bug Detection:**
  1. _[Specific bug or edge case caught by the new tests]_
  2. _[Specific bug or edge case caught by the new tests]_
- **Readiness:** _to be filled_

### 4.7 Demo Reflections & Notes

> Owner: see [#421](https://github.com/bounswe/bounswe2026group7/issues/421)

#### Notes Taken During the Demo

- _[Link to [Final Demo Notes](./Final-Demo-Notes) wiki page]_

#### Reflections

- _[Link to [Final Demo Reflections](./Final-Demo-Reflections) wiki page]_

---

## 5. Individual Contributions

> Owner: see [#422](https://github.com/bounswe/bounswe2026group7/issues/422)
> Sorted alphabetically by surname. Each member's prompts log lives on a dedicated wiki page.

### Amin Abu-Hilga (Web)

1. **Responsibilities:** _to be filled_
2. **Main Contributions:** _to be filled_
3. **Significant Issues (Top 3 per category):**
   - **Code-Related:**
     - _[Issue #ID]: [brief explanation]_
     - _[Issue #ID]: [brief explanation]_
     - _[Issue #ID]: [brief explanation]_
   - **Non-Code-Related:**
     - _[Issue #ID]: [brief explanation]_
     - _[Issue #ID]: [brief explanation]_
     - _[Issue #ID]: [brief explanation]_
4. **Pull Requests:**
   - _[PR #ID]: [Description] — [Conflict Resolution if applicable]_
5. **AI Transparency & Documentation:**
   1. **Tool summary:**
      1. _[Tool 1]: [explanation]_
      2. _[Tool n]: [explanation]_
   2. **Prompts:** [Prompts log](./Prompts-Abu-Hilga)
6. **Individual Testing Efforts:**
   1. _[Test 1 Name, Commit #ID]: [brief explanation]_
   2. _[Test 2 Name, Commit #ID]: [brief explanation]_
7. **Additional Information:** _to be filled_
8. **Code Highlights:** _to be filled (recommended; spec extra)_
9. **Lessons Learned:** _to be filled (recommended; spec extra)_

### Övgü Su Afşar (Mobile)

1. **Responsibilities:** _to be filled_
2. **Main Contributions:** _to be filled_
3. **Significant Issues (Top 3 per category):**
   - **Code-Related:**
     - _[Issue #ID]: [brief explanation]_
   - **Non-Code-Related:**
     - _[Issue #ID]: [brief explanation]_
4. **Pull Requests:**
   - _[PR #ID]: [Description] — [Conflict Resolution if applicable]_
5. **AI Transparency & Documentation:**
   1. **Tool summary:**
      1. _[Tool 1]: [explanation]_
   2. **Prompts:** [Prompts log](./Prompts-Afsar)
6. **Individual Testing Efforts:**
   1. _[Test 1 Name, Commit #ID]: [brief explanation]_
7. **Additional Information:** _to be filled_
8. **Code Highlights:** _to be filled (recommended; spec extra)_
9. **Lessons Learned:** _to be filled (recommended; spec extra)_

### Muhammet Sami Çakmak (Web)

1. **Responsibilities:** _to be filled_
2. **Main Contributions:** _to be filled_
3. **Significant Issues (Top 3 per category):**
   - **Code-Related:**
     - _[Issue #ID]: [brief explanation]_
   - **Non-Code-Related:**
     - _[Issue #ID]: [brief explanation]_
4. **Pull Requests:**
   - _[PR #ID]: [Description] — [Conflict Resolution if applicable]_
5. **AI Transparency & Documentation:**
   1. **Tool summary:**
      1. _[Tool 1]: [explanation]_
   2. **Prompts:** [Prompts log](./Prompts-Cakmak)
6. **Individual Testing Efforts:**
   1. _[Test 1 Name, Commit #ID]: [brief explanation]_
7. **Additional Information:** _to be filled_
8. **Code Highlights:** _to be filled (recommended; spec extra)_
9. **Lessons Learned:** _to be filled (recommended; spec extra)_

### Beratcan Doğan (Backend)

1. **Responsibilities:** _to be filled_
2. **Main Contributions:** _to be filled_
3. **Significant Issues (Top 3 per category):**
   - **Code-Related:**
     - _[Issue #ID]: [brief explanation]_
   - **Non-Code-Related:**
     - _[Issue #ID]: [brief explanation]_
4. **Pull Requests:**
   - _[PR #ID]: [Description] — [Conflict Resolution if applicable]_
5. **AI Transparency & Documentation:**
   1. **Tool summary:**
      1. _[Tool 1]: [explanation]_
   2. **Prompts:** [Prompts log](./Prompts-Dogan)
6. **Individual Testing Efforts:**
   1. _[Test 1 Name, Commit #ID]: [brief explanation]_
7. **Additional Information:** _to be filled_
8. **Code Highlights:** _to be filled (recommended; spec extra)_
9. **Lessons Learned:** _to be filled (recommended; spec extra)_

### İbrahim Kayan (Group 7, Backend)

1. **Responsibilities:**

   I worked mainly as a backend team member during the final milestone. My responsibilities included implementing backend features, maintaining consistency with the existing backend architecture, reviewing backend PRs, running local backend tests before/after important merges, following GitHub CI/CD results, and helping teammates investigate backend-related issues reported by frontend/mobile teams.

   My main implementation responsibilities were meeting scheduling, mentor-assigned task management, mentorship milestone/action-item management, task and milestone reminder notifications, mentorship progress/timeline preservation, and smaller feed-related backend endpoint support. For these areas, I worked on database migrations, entity/repository/service/controller layers, DTOs, validation rules, scheduler behavior, notification integration, and related backend tests.

   I also took responsibility for backend quality and integration safety. Before approving or merging backend PRs, I checked the PR scope, compared changes with the current `dev` branch, examined whether the implementation matched requirements and project standards, ran focused or full backend tests when needed, and monitored GitHub checks after merges. When test failures occurred, I helped identify whether they were caused by implementation bugs, merge conflicts, database migration problems, Docker/Testcontainers issues, or CI/environment problems.

   In addition to coding, I contributed to backend/frontend coordination. I helped clarify API expectations for reported issues such as mentorship end/cancel behavior, missing endpoints, author-based post listing, notification behavior, registration/deployment problems, and broadcast-related discussions. I also participated in weekly meetings, customer/demo preparation, final milestone planning, final report work, AI transparency documentation, and backend issue/PR tracking.


2. **Main Contributions:**

   - Implemented the backend meeting scheduling flow, including meeting-related database schema, entities, repositories, DTOs, service logic, controller endpoints, reminder scheduling, and tests.
   - Implemented mentor-assigned task functionality, including task creation, submission, feedback/review lifecycle, validation rules, notification hooks, and backend tests.
   - Implemented mentorship milestone and action-item backend functionality, including milestone lifecycle operations, action items, validation, and test coverage.
   - Implemented automated task and milestone reminder notifications with deduplication and preference-aware delivery behavior.
   - Added an author-based feed posts endpoint so frontend/mobile clients can list posts belonging to a specific user profile.
   - Fixed mentorship data lifecycle behavior by preserving progress/timeline data after end/cancel/auto-completion and adding an explicit cleanup endpoint for past mentorship data.
   - Reviewed, tested, commented on, and merged multiple backend PRs after checking implementation quality, GitHub CI status, and local backend test results.
   - Helped investigate backend/frontend integration reports such as mentorship end/cancel behavior, missing endpoint reports, registration/deployment issues, notification behavior, and broadcast-related discussions.
   - Contributed to final milestone documentation, prompt transparency documentation, issue selection, PR contribution tracking, testing-effort reporting, and final demo-related documentation.

3. **Significant Issues:**

   **Code-related issues:**

   - [#132](https://github.com/bounswe/bounswe2026group7/issues/132): Task Assignment and Progress Tracking  
     Worked on a major backend work package covering task management, task submission/review behavior, progress tracking, related sub-issues such as task management `#248`, mentorship milestones `#283`, and task/milestone reminder notifications `#285`.

   - [#131](https://github.com/bounswe/bounswe2026group7/issues/131): Meeting Scheduling with Reminders  
     Worked on the parent backend feature for mentorship meeting scheduling, including the meeting scheduling API, database model, service layer, reminder scheduler, and related implementation issue `#246`.

   - [#478](https://github.com/bounswe/bounswe2026group7/issues/478): Preserve mentorship timeline after end/cancel  
     Investigated and implemented the backend change needed to keep progress/timeline data available after a mentorship is ended, cancelled, or auto-completed. Also added an explicit cleanup endpoint for deleting past mentorship data when requested.

   **Non-code-related issues:**

   - [#421](https://github.com/bounswe/bounswe2026group7/issues/421): Final Demo Reflections & Notes  
     Contributed to final demo note-taking and helped document demo feedback/reflections.

   - [#424](https://github.com/bounswe/bounswe2026group7/issues/424): Final Milestone Deliverables Report  
     Contributed to final report organization, individual contribution tracking, AI documentation, and deliverables preparation.

   - [#331](https://github.com/bounswe/bounswe2026group7/issues/331): Final Demo Plan  
     Contributed to planning the final demo flow and aligning backend readiness with the demo scenario.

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

   - [PR #329](https://github.com/bounswe/bounswe2026group7/pull/329): Reviewed/merged match-notification decoupling work.
   - [PR #377](https://github.com/bounswe/bounswe2026group7/pull/377): Reviewed/merged FCM push notification infrastructure.
   - [PR #384](https://github.com/bounswe/bounswe2026group7/pull/384): Reviewed/merged social feed post core with hashtags.
   - [PR #385](https://github.com/bounswe/bounswe2026group7/pull/385): Reviewed/merged feed interactions: like/comment/share/bookmark.
   - [PR #386](https://github.com/bounswe/bounswe2026group7/pull/386): Reviewed/merged feed surfaces: For You, Following, and search.
   - [PR #387](https://github.com/bounswe/bounswe2026group7/pull/387): Reviewed/merged real-time feed fanout and unread-count cursor.
   - [PR #390](https://github.com/bounswe/bounswe2026group7/pull/390): Reviewed/merged shared-goal precondition gate.
   - [PR #391](https://github.com/bounswe/bounswe2026group7/pull/391): Reviewed/merged mentorship progress aggregation endpoint.
   - [PR #392](https://github.com/bounswe/bounswe2026group7/pull/392): Reviewed/merged mentorship timeline aggregation endpoint.
   - [PR #425](https://github.com/bounswe/bounswe2026group7/pull/425): Reviewed/merged mentorship cancellation, cleanup, and audit trail.
   - [PR #439](https://github.com/bounswe/bounswe2026group7/pull/439): Reviewed/merged mentorship lifecycle work.
   - [PR #466](https://github.com/bounswe/bounswe2026group7/pull/466): Reviewed/merged spam-bot defence backend work.
   - [PR #477](https://github.com/bounswe/bounswe2026group7/pull/477): Reviewed/merged cleanup of mentor-side match-notification branch.


   **Conflict Resolution / Merge Safety Notes**

   - [PR #370](https://github.com/bounswe/bounswe2026group7/pull/370): Addressed a merge-conflict-related regression where `publishTaskReviewed` had been dropped during conflict resolution, then verified the task review/notification flow again.
   - [PR #466](https://github.com/bounswe/bounswe2026group7/pull/466): Waited until merge conflicts and E2E failures were resolved by the PR owner, then reviewed the updated branch and merged only after GitHub checks passed.
   - [PR #477](https://github.com/bounswe/bounswe2026group7/pull/477): Reviewed the branch after it was synchronized with the latest `dev`, then ran focused backend tests for match-notification cleanup before merge.
   - Feed-related PRs such as [PR #384](https://github.com/bounswe/bounswe2026group7/pull/384), [PR #385](https://github.com/bounswe/bounswe2026group7/pull/385), [PR #386](https://github.com/bounswe/bounswe2026group7/pull/386), and [PR #387](https://github.com/bounswe/bounswe2026group7/pull/387): Paid attention to migration/version conflicts around feed migrations and reviewed/merged only after database migration ordering issues were resolved and checks were green.
   
5. **AI Transparency & Documentation:**

   1. **Tool summary:**
      - **Antigravity - Gemini 3.1 Pro:** Used for backend issue analysis, implementation planning, Docker/Maven test command planning, and interpreting local test failures.
      - **Antigravity - Claude 4.6 Sonnet/Opus:** Used for deeper backend reasoning, PR review support, scheduler/reminder design discussion, and debugging implementation or CI-related problems.
      - **VSCode Codex:** Used for backend investigation, PR review, issue/PR body preparation, test debugging, seed-data planning, and final milestone documentation.
      - **GitHub Copilot / VSCode Chat:** Used for command-line help, Git/GitHub workflow support, Docker test command support, and smaller backend investigation tasks.

   2. **Prompts:** [AI Prompt Log - İbrahim Kayan](https://github.com/bounswe/bounswe2026group7/wiki/AI-Prompt-Log-%E2%80%90-%C4%B0brahim-Kayan)

6. **Individual Testing Efforts:**

   I was actively involved in both writing backend tests for my own implementations and running regression tests before important backend PR merges. I used local Docker-based Maven test runs and GitHub CI/CD checks to verify backend stability. When tests failed, I investigated whether the cause was implementation logic, database configuration, Flyway migration state, Docker/Testcontainers setup, merge conflicts, or CI environment behavior.

   **General regression and PR verification**
   - Ran full backend regression tests locally before important merges whenever feasible.
   - Followed GitHub CI/CD checks after PRs and merges to `dev`.
   - Used focused tests for PR-specific review when full regression testing was unnecessary or too costly.
   - Reported test/CI status to teammates and continued merge flow only after failures were clarified or fixed.

   **Meeting scheduling tests**  
   Related: [#131](https://github.com/bounswe/bounswe2026group7/issues/131), [#246](https://github.com/bounswe/bounswe2026group7/issues/246), [PR #352](https://github.com/bounswe/bounswe2026group7/pull/352)  
   Commits: `717ae54`, `db688fe`, `d24946c`, `d714384`, `a09acd9`  
   Test files: `MeetingServiceTest`, `MeetingSchedulerTest`  
   Covered meeting creation, validation, mentorship authorization, date/time constraints, service exceptions, reminder scheduler behavior, notification triggering, and migration/application-context compatibility.

   **Task assignment/submission/feedback tests**  
   Related: [#132](https://github.com/bounswe/bounswe2026group7/issues/132), [#248](https://github.com/bounswe/bounswe2026group7/issues/248), [PR #370](https://github.com/bounswe/bounswe2026group7/pull/370)  
   Commits: `5c0214a`, `650ea65`, `1152789`, `b96c75f`, `e5d6588`  
   Test files: `TaskServiceTest` and related controller/service tests  
   Covered task creation, assignment, submission, feedback/review, status transitions, validation, authorization, notification hooks, and domain exception cases.

   **Milestone and action-item tests**  
   Related: [#132](https://github.com/bounswe/bounswe2026group7/issues/132), [#283](https://github.com/bounswe/bounswe2026group7/issues/283), [PR #378](https://github.com/bounswe/bounswe2026group7/pull/378)  
   Commits: `1edcd38`, `389da26`, `622bc00`, `1a74792`, `ba9c9b1`, `8324b2f`  
   Test files: `MilestoneServiceTest` and related milestone/action-item tests  
   Covered milestone creation, update, completion, action-item behavior, target-date validation, mentorship ownership checks, authorization, and domain exceptions.

   **Task/milestone reminder notification tests**  
   Related: [#285](https://github.com/bounswe/bounswe2026group7/issues/285), [PR #404](https://github.com/bounswe/bounswe2026group7/pull/404)  
   Commit: `853acee`  
   Test files: `ReminderNotificationIntegrationTest`, `PushNotificationIntegrationTest`, `UserNotificationPreferencesControllerTest`, `FcmPushDeliveryServiceTest`  
   Covered task and milestone deadline reminders, deduplication, notification preferences, push delivery behavior, FCM payload metadata, and integration with the existing notification infrastructure.

   **Mentorship termination and timeline preservation tests**  
   Related: [#478](https://github.com/bounswe/bounswe2026group7/issues/478), [PR #491](https://github.com/bounswe/bounswe2026group7/pull/491)  
   Commit: `c65f76b`  
   Test files: `MentorshipControllerTest`, `EndToEndWorkflowTest`, `MentorshipCancellationIntegrationTest`, `MentorshipAutoCompletionServiceTest`, `MentorshipServiceTest`  
   Covered end/cancel/auto-completion flows, preservation of progress/timeline data, prevention of immediate deletion of meetings/tasks/milestones, explicit cleanup endpoint behavior, authorization, and regression coverage for previous cleanup behavior.

   **Author-based feed posts endpoint tests**  
   Related: [#471](https://github.com/bounswe/bounswe2026group7/issues/471), [PR #474](https://github.com/bounswe/bounswe2026group7/pull/474)  
   Commit: `cf2968c`  
   Test file: `FeedReadIntegrationTest`  
   Covered listing posts by author id, pagination, non-deleted post filtering, response-format compatibility, and frontend/mobile profile-post needs.

   Overall, my testing effort covered both feature-level correctness and merge safety for the shared `dev` branch.


7. **Additional Information:**

   Besides implementation work, I actively participated in backend coordination, PR review, debugging sessions, weekly meetings, customer/demo preparation, and final milestone documentation. I also helped communicate backend constraints and API expectations to frontend/mobile teammates, especially when reported issues required clarifying whether the fix belonged to backend, frontend, or integration behavior.

8. **Code Highlights:**

   - **Meeting scheduling backend:** Implemented the backend structure for scheduling mentorship meetings, including database schema, entities, repositories, DTOs, controller endpoints, service rules, scheduler behavior, notification integration, and tests.
   - **Task assignment/submission/feedback backend:** Implemented mentor-assigned tasks, mentee submissions, mentor feedback/review behavior, validation, persistence, notification hooks, and related service tests.
   - **Milestone and action-item backend:** Implemented mentorship milestone management with action items, lifecycle operations, validation rules, and backend test coverage.
   - **Task/milestone reminder notification system:** Added automated reminders with deduplication and preference-aware notification delivery for task and milestone deadlines.
   - **Terminated mentorship timeline preservation:** Changed end/cancel/auto-completion behavior so past mentorships keep progress/timeline data, and added an explicit endpoint for deleting past mentorship data when requested.
   - **Author-based feed posts endpoint:** Added a paginated endpoint for listing posts authored by a specific user, supporting frontend profile-post views.

9. **Lessons Learned:**

   During the final milestone, I gained much more confidence in backend development and project workflow. I learned how to write more meaningful backend tests, how to use regression testing before merges, and how to debug failing tests by separating real implementation problems from Docker, Testcontainers, database, or Flyway migration issues.

   I also improved my understanding of the full GitHub workflow: creating issues, opening feature branches, preparing PRs, reviewing teammates' PRs, responding to feedback, checking CI/CD results, and merging only after the project was in a safe state. I gained practical experience with deployment-related concepts such as public URLs, environment variables, DigitalOcean usage, and how production configuration can affect features like email verification.

   Another important learning point was managing a large codebase. I became more comfortable navigating many backend directories, understanding existing patterns before adding new code, and keeping new implementations consistent with the project architecture. Weekly meetings, customer/demo preparation, and teammate discussions also helped me understand the importance of communication and shared expectations, especially for backend/frontend API contracts.

   Finally, I learned to use AI tools more responsibly. AI was useful for planning, review, debugging, command support, and documentation, but I learned that its suggestions must always be verified with the actual code, requirements, tests, CI results, and teammate feedback. Preparing the AI prompt log also helped me understand the importance of prompt management and transparency in software projects.


### Burak Ögüt (Mobile)

1. **Responsibilities:** _to be filled_
2. **Main Contributions:** _to be filled_
3. **Significant Issues (Top 3 per category):**
   - **Code-Related:**
     - _[Issue #ID]: [brief explanation]_
   - **Non-Code-Related:**
     - _[Issue #ID]: [brief explanation]_
4. **Pull Requests:**
   - _[PR #ID]: [Description] — [Conflict Resolution if applicable]_
5. **AI Transparency & Documentation:**
   1. **Tool summary:**
      1. _[Tool 1]: [explanation]_
   2. **Prompts:** [Prompts log](./Prompts-Ogut)
6. **Individual Testing Efforts:**
   1. _[Test 1 Name, Commit #ID]: [brief explanation]_
7. **Additional Information:** _to be filled_
8. **Code Highlights:** _to be filled (recommended; spec extra)_
9. **Lessons Learned:** _to be filled (recommended; spec extra)_

### Mehmet Bora Sarıoğlu (Backend)

1. **Responsibilities:** _to be filled_
2. **Main Contributions:** _to be filled_
3. **Significant Issues (Top 3 per category):**
   - **Code-Related:**
     - _[Issue #ID]: [brief explanation]_
   - **Non-Code-Related:**
     - _[Issue #ID]: [brief explanation]_
4. **Pull Requests:**
   - _[PR #ID]: [Description] — [Conflict Resolution if applicable]_
5. **AI Transparency & Documentation:**
   1. **Tool summary:**
      1. _[Tool 1]: [explanation]_
   2. **Prompts:** [Prompts log](./Prompts-Sarioglu)
6. **Individual Testing Efforts:**
   1. _[Test 1 Name, Commit #ID]: [brief explanation]_
7. **Additional Information:** _to be filled_
8. **Code Highlights:** _to be filled (recommended; spec extra)_
9. **Lessons Learned:** _to be filled (recommended; spec extra)_

---

## 6. Final Software Release & Setup

> Owner: see [#423](https://github.com/bounswe/bounswe2026group7/issues/423)

- **Release Tag:** `final-milestone`
- **Live Deployment:** _[URL]_
- **README Instructions:** _[Link to README.md]_
- **Docker Setup:** _[Link to docker-compose.yml]_
- **Mobile APK:** _[Link](https://github.com/bounswe/bounswe2026group7/releases/tag/final-milestone)_
