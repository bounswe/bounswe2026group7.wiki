# Acceptance Tests

> Originally documented in [Lab 9 Report](./Lab-9-Report). Extracted here so the seven concrete acceptance tests are discoverable from the sidebar.

The seven tests below collectively cover onboarding/auth, the mentorship lifecycle and blog, profile management, the full community lifecycle (47 requirements), abuse mitigation, cross-platform messaging, and non-functional posture. Each test follows the structure introduced in lectures: Test Case ID, Title, Pre-conditions, sequential Test Steps, Test Data, and Expected Results.

| ID | Author | Feature | Reqs | Steps |
|---|---|---|---:|---:|
| AT-01 | Muhammet Sami Çakmak | User Onboarding & Authentication | 16 | 9 |
| AT-02 | Beratcan Doğan | Mentorship Lifecycle & Blog | — | 10 |
| AT-03 | Övgü Su Afşar | Registration / Login / Profile Management | — | 10 |
| AT-04 | Mehmet Bora Sarıoğlu | Community Lifecycle Management | 47 | 64 |
| AT-05 | İbrahim Kayan | Abuse Mitigation Lifecycle | — | 21 |
| AT-06 | Burak Ögüt | Cross-Platform Messaging, Reminders, Notifications | — | 14 |
| AT-07 | Amin Abu-Hilga | Non-Functional Posture (Security, API, Performance) | 15 | 13 |

---

## AT-01: New user onboards, configures profile, and authenticates securely

**Author:** Muhammet Sami Çakmak

### Covers

- User registration with real name, email, and password
- Email-uniqueness enforcement
- Password strength criteria
- Email verification before account activation
- Login with email and password
- Credential verification on login
- Error displayed when invalid credentials are submitted
- Logout
- Password reset / forgot-password recovery flow
- Mentee profile creation and editing
- Mentee specifies goals, interests, and background information
- Mentor profile creation and editing
- Mentor defines mentoring goals and preferred mentee criteria
- Profile fields populated: background, goals, skills, interests
- Profile mentoring preferences
- Profile visibility control
- Profile location field

### Covered requirement meaning

A new user (mentor or mentee) must be able to register, verify their email, log in, recover access through the password-reset flow, configure their full role-appropriate profile (including location and visibility), and log out securely.

### Requirement IDs covered

1.1.1.1.1, 1.1.1.1.2, 1.1.1.2.1, 1.1.1.2.2, 1.2.2.1, 1.2.2.2, 1.2.2.3, 1.2.2.5, 1.2.3.1, 1.2.3.2, 1.2.3.3, 1.2.3.4, 1.2.3.5, 1.2.3.6, 1.2.3.7, 1.2.3.8

**Total: 16 requirements**

### Test Steps — User Onboarding & Authentication

**Prerequisite:** The system is running, and the user has access to a valid, unregistered email address.

| # | Instruction | Expectation |
|---|---|---|
| 1 | Attempt to register a new account using a real name, a new email, and a password that meets the system's strength criteria | Account is created in a pending state; a verification email is sent to the user |
| 2 | Attempt to register a second account using the exact same email address | Registration is blocked; the system enforces email uniqueness and displays an error |
| 3 | Attempt to register with a password that fails the strength criteria (e.g., too short, missing numbers) | Registration is blocked; the system displays a password strength criteria error |
| 4 | Click the verification link in the received email, navigate to the login page, and enter the valid credentials | Login is successful (credential verification passes); user is directed to the initial profile configuration |
| 5 | Attempt to log in using an incorrect password for the verified account | Login fails; the system displays an "Invalid credentials" error message |
| 6 | Navigate to the "Forgot Password" flow, request a reset link, set a new valid password via email, and log in | Password reset is successful; user can log in with the new password |
| 7 | As a Mentee, navigate to the profile configuration screen; fill out background, goals, interests, location, and visibility; save | Mentee profile is successfully created/edited with all specified fields populated correctly |
| 8 | As a Mentor, navigate to the profile configuration screen; define mentoring goals, preferred mentee criteria, background, skills, interests, mentoring preferences, location, and visibility; save | Mentor profile is successfully created/edited with all specified fields and preferences populated correctly |
| 9 | Click the "Logout" button from the main navigation menu | User session is securely terminated; the user is redirected to the login or landing page |

---

## AT-02: Mentor runs a complete mentorship lifecycle and publishes blog content

**Author:** Beratcan Doğan
**Feature:** Mentorship Lifecycle & Blog

**Description:** Verifies that a mentor can run the full mentorship lifecycle (availability, request handling, scheduling, goal/task management, feedback, termination) and publish blog content visible to other users.

**Prerequisite:**
- A verified mentor account with completed profile exists.
- The mentor is logged in.
- Seeded mentee candidate data is available in the system.

### Test Steps

| # | Instruction | Expectation |
|---|---|---|
| 1 | Open the mentor dashboard and define weekly availability slots. | The availability calendar accepts the entries and saves the mentor's weekly schedule successfully. |
| 2 | Open the candidate mentee profile from the recommendation notification. | The mentor receives a candidate recommendation notification and the mentee's full profile is displayed. |
| 3 | Accept the mentorship request and select a duration of 1, 3, or 6 months. | The request is accepted, the duration is recorded, and the mentee is notified of the acceptance. |
| 4 | Schedule recurring weekly meetings with the mentee using concrete dates. | The recurring meetings are saved and a confirmation notification is sent to both parties. |
| 5 | Define a shared goal jointly with the mentee and add milestones under it. | The shared goal and its milestones are saved and visible on both mentor and mentee mentorship pages. |
| 6 | Assign a weekly task with a deadline, then review the mentee's submission and provide structured feedback. | The task is delivered to the mentee with the correct deadline, the submission is reviewed, and feedback is recorded against the task. |
| 7 | Open the progress tracking view of the mentorship. | The system displays task history and progress over time across tasks and milestones with accurate completion indicators. |
| 8 | End the mentorship early after marking the goal as reached. | The mentorship is closed, the final status is recorded, and both users are notified. |
| 9 | Publish a new blog post from the mentor account, then edit it. | The blog post is published and visible to all authenticated users; edits are saved and reflected on the post. |
| 10 | Switch to another authenticated user, like and comment on the post, then open the mentor's public profile. | The like count and comment appear on the post, and the mentor's public profile lists their published blog posts. |

**Note:** Covers mentorship lifecycle (availability, requests, scheduling, goal/task/milestone management, feedback, progress, termination) and blog publishing/engagement on the mentor's public profile.

---

## AT-03: User registration, login, logout, and profile management

**Author:** Övgü Su Afşar
**Feature:** Authentication & Profile Management

**Description:** Verifies that a new user can register with valid information, log in with the created account, update profile information according to the selected role, log out successfully, and receive an error when attempting to log in with incorrect credentials.

**Prerequisite:** The application is running, and the user does not already have an account with the same email address.

**Test Data:**
- Name: Ayşe Demir
- Email: ayse.demir@test.com
- Password: ValidPass123
- Role: Mentee
- Interests: Data Science, Career Planning
- Background: Industrial Engineering student
- Location: Istanbul

| # | Instruction | Expectation | Notes |
|---|---|---|---|
| 1 | Navigate to the registration page | The registration screen is displayed with fields for name, email, password, role, and profile-related information | |
| 2 | Enter a real name, unique email, valid password, role, interests, goals, background, and location | The system accepts all valid input values without validation errors | |
| 3 | Submit the registration form | The user account is created successfully, and the system stores the new user with a unique email address | Covers 1.1.1.1.1, 1.1.1.1.2 |
| 4 | Navigate to the login page and log in using the registered email and password | Login is successful, and the user is redirected to the authenticated area | Covers 1.1.1.2.1 |
| 5 | Open the profile page | The profile screen is displayed with the current user information | Covers 1.2.2.1 |
| 6 | Edit profile fields such as bio, goals, skills, interests, visibility, and location | The system allows the user to modify the editable profile fields | Covers 1.2.2.2, 1.2.2.3, 1.2.2.5, 1.2.3.1–1.2.3.8 |
| 7 | Save the updated profile information | The profile changes are stored successfully and remain visible after refresh or revisit | |
| 8 | Log out from the application | The current session is terminated successfully | Covers 2.2.1 |
| 9 | Attempt to log in again using the same correct credentials | Login is successful, confirming that the account remains active after logout | |
| 10 | Attempt to log in using the correct email but an incorrect password | Login fails, and the system displays an invalid credentials error message | Covers 1.1.1.2.2; passwords should not be stored as plain text |

---

## AT-04: Community Lifecycle Management

**Author:** Mehmet Bora Sarıoğlu
**Feature:** Communities

### Description

Verifies the end-to-end lifecycle of a community on the platform via the web application. Covers community creation with all three visibility modes (public, restricted, private), unique-URL generation, immutable community names, automatic moderator assignment of the creator, multimedia post creation (text, image, video, link, poll), post edit/delete/save/share, platform-wide rule enforcement, moderator-gated post approval and pinning, threaded commenting (create, reply, edit, delete), comment voting, comment awards, post upvoting and downvoting, separated post-reputation and comment-reputation accrual, anti-spam reputation gating, personalized home feed, platform-wide popular feed, community-specific feed, all five sort modes (hot, new, top, rising, controversial), near-real-time feed updates, restricted-community write gating, private-community read gating, moderator approval of membership requests, and leaving a community.

### Prerequisites

- The production web application is reachable at `<production server URL>` over HTTPS in a Chromium-based browser at the latest released version, with the latest backend deployment serving requests.
- Five user accounts exist, are email-verified, can log in, are eligible to create communities per the platform's published role policy, and are independent (no membership relationships, no friend/follow relationships, no blocked relationships between any pair). Their credentials are known to the tester:
  - **User A** — community creator, will become the first moderator of Backend Engineering Hub.
  - **User B** — regular member, will create posts of all five types and be the upvote target for reputation accrual.
  - **User C** — regular member, will comment, reply, vote, send awards, and request membership to the private community.
  - **User D** — second creator, will create the Restricted Topic Hub and the Private Topic Hub.
  - **User E** — newly created low-reputation account (zero post-reputation, zero comment-reputation), will trigger the anti-spam gating path.
- No community currently exists with any of these names: `Backend Engineering Hub`, `Frontend Engineering Hub`, `Restricted Topic Hub`, `Private Topic Hub`. A read of the `communities` table (or the discovery page) confirms zero matching rows.
- Each of User A, B, C, D, E has post-reputation = 0 and comment-reputation = 0 at the start of the test (User B's reputation will increase during the test).
- A test image file `test-image.jpg` (JPEG, ≤ 5 MB, ≥ 800 × 600 px) is available on the test machine.
- A test video file `test-video.mp4` (MP4 H.264, ≤ 50 MB, ≤ 60 seconds) is available on the test machine.
- A reachable external URL `https://example.com/article-on-backend-engineering` resolves to a public web page.
- The platform's published anti-spam threshold for low-reputation users is documented and is referenced as `THROTTLE_AT_N_POSTS` (the post count within a 60-second window after which the system throttles or routes to automod). For the test below, `THROTTLE_AT_N_POSTS = 3`; if the platform's actual configured value differs, substitute it in step 48.
- The tester has read access to the database (or to an admin panel) sufficient to verify reputation scores, post statuses (`PENDING` / `APPROVED`), and membership rows when those fields are not directly surfaced in the user UI.
- The browser session storage and cookies are cleared before the test begins so that no stale auth tokens are present.
- The system clock on the test machine is synchronized to within 2 seconds of NTP, so that the 5-second real-time-update assertion in step 46 is meaningful.

### Steps

| # | Instruction | Expectation |
|---|---|---|
| 1 | Open the web application in the browser and log in as **User A** using their email and password. | The home dashboard loads within 3 seconds. The navigation bar displays User A's first name. The "My Communities" section is empty (User A is not yet a member of any community). |
| 2 | Navigate to the "Communities" section via the main navigation. | The communities discovery page loads. A "Create Community" button is visible. |
| 3 | Click "Create Community". | A community-creation form is displayed with required fields **Name**, **Title**, **Description**, **Rules**, **Topic**, and **Visibility**. The Name field shows helper text indicating the name must be unique platform-wide and is **not editable** after creation. |
| 4 | Enter Name = `Backend Engineering Hub`. | The Name field accepts the input with no validation error. |
| 5 | Enter Title = `Backend Engineering Hub — A place to learn server-side development`. | The Title field accepts the input. |
| 6 | Enter Description = `Discussions about backend frameworks, databases, distributed systems, and software architecture.` | The Description field accepts the input. |
| 7 | Enter Rules = `1. Be respectful. 2. No off-topic content. 3. Cite sources for technical claims.` | The Rules field accepts the input. |
| 8 | Select Topic = `Software Engineering` from the topic dropdown. | The Topic dropdown lists at least one non-empty category and accepts the selection. |
| 9 | Select Visibility = `Public`. | The Visibility selector accepts `Public`. |
| 10 | Click "Create". | A success toast is displayed. The browser navigates to the new community page at `<production server URL>/c/<slug>`. The community page header displays Name, Title, Description, Rules, Topic, and Visibility = `Public`. The Members section lists **User A** with role `Moderator`. |
| 11 | On the community settings page, attempt to edit the Name field. | The Name field is read-only or disabled in the UI. Any direct API attempt to mutate the name returns HTTP 400, 403, or 409 and the stored name remains unchanged. |
| 12 | Edit the Description to `Updated description text` and click Save. | The description update is accepted. The page now displays `Updated description text`. A page refresh persists the change. |
| 13 | Open a second browser tab. Submit the community form with Name = `Backend Engineering Hub`. | The submission is rejected with a clear inline error stating the name is already in use. No second community with this name is created. |
| 14 | Change the Name to `Frontend Engineering Hub`, set Topic = `Frontend`, Visibility = `Public`, submit. | A new community is created at `/c/frontend-engineering-hub`. Both communities appear in the discovery list. Close the second tab. |
| 15 | Log out User A. Log in as **User B**. Navigate to `Backend Engineering Hub`. | The community page loads. A `Join` button is visible. User B is not in the member list. |
| 16 | Click `Join`. | The join action completes within 2 seconds with no approval step. The button changes to `Leave`. User B appears in the member list with role `Member`. |
| 17 | Click `Create Post`, choose `Text`, enter Title = `Welcome to backend engineering` and Body = `What are your favorite backend frameworks?`, submit. | The post is published immediately. It appears at position 1 when sorted by `New`. Type, Title, Body, and author `User B` are correct. |
| 18 | Click `Edit` on the post; change body to `What are your favorite backend frameworks in 2026?`. | The body updates. An `edited` indicator appears. A refresh persists the change. |
| 19 | `Create Post` → `Image` → upload `test-image.jpg`, Title = `My desk setup`, submit. | The image post is created and the image renders inline. Clicking opens a full-size view. |
| 20 | `Create Post` → `Video` → upload `test-video.mp4`, Title = `5-minute Spring Boot intro`. | The video post is created. The video plays inline (or in an overlay). |
| 21 | `Create Post` → `Link` → URL = `https://example.com/article-on-backend-engineering`, Title = `Useful backend article`. | The post displays the URL as a clickable link that opens in a new tab. |
| 22 | `Create Post` → `Poll` → Question = `Best backend language?`, Options = Java, Go, Python, Rust. | The poll post is created. Four selectable options shown. |
| 23 | `Create Post` → `Text` → leave Title and Body empty, submit. | The submission is rejected with inline validation errors. HTTP 400. No new post. |
| 24 | On the Text post (step 17), click `Save` / `Bookmark`. | The post is added to User B's saved list. `My Profile > Saved` displays the post. |
| 25 | On the Text post, click `Share`. | A shareable URL is generated of the form `<URL>/c/backend-engineering-hub/posts/<post id>` and resolves to the post. |
| 26 | On the Image post, click `Delete` and confirm. | The post is removed within 2 seconds. A refresh confirms it's gone. |
| 27 | Log out User B. Log in as **User C**. Join `Backend Engineering Hub`. | User C is added with role `Member`. |
| 28 | On User B's Text post, click `Comment` → `Spring Boot for me.` → submit. | Comment posted under the post within 2 seconds. Author is User C. |
| 29 | Reply: `Why not Quarkus?`. | The reply is nested visually under the parent comment. |
| 30 | Edit the reply to `Why not Quarkus or Micronaut?`. | The reply text updates. `edited` indicator appears. |
| 31 | Delete the reply. | The reply is removed within 2 seconds; not restorable on refresh. |
| 32 | Upvote User B's Text post. | Net vote count increases by exactly 1; persisted. User B's post-reputation increases. |
| 33 | Downvote User B's Link post. | Net vote count decreases by exactly 1. |
| 34 | Upvote the comment from step 28. | Comment vote count +1. User B's comment-reputation increases. |
| 35 | Send an Award on the same comment. | Award icon appears; comment shows ≥1 award. |
| 36 | Open User B's public profile. | Profile shows two distinct fields `Post Reputation` (>0) and `Comment Reputation` (>0), not summed. |
| 37 | Navigate to `Home Feed`. | Feed lists posts only from communities User C is a member of (Backend Engineering Hub). No posts from `Frontend Engineering Hub`. |
| 38 | Navigate to `Popular Feed`. | High-vote posts from across the platform regardless of membership. |
| 39 | `Backend Engineering Hub` community feed. | Only posts in that community. |
| 40 | Sort = `Hot`. | Posts re-ordered: position 1 has highest hot-score. |
| 41 | Sort = `New`. | Strictly descending by `createdAt`. |
| 42 | Sort = `Top`. | Strictly descending by net votes (all-time). |
| 43 | Sort = `Rising`. | Recently-created posts accumulating votes quickly; differs from New and Top. |
| 44 | Sort = `Controversial`. | High vote volume + near-equal up/down ratio. |
| 45 | Two browser windows side-by-side: window 1 = User B, window 2 = User C, both on community feed sorted by `New`. | Both windows display identical content at load time. |
| 46 | In window 1, User B creates a Text post `Real-time test`. | **Within 5 seconds, no manual refresh,** the post appears at position 1 in window 2. |
| 47 | Log out User B. Log in as **User E** (low-reputation). Join `Backend Engineering Hub`. | User E added with `Member` role; reputation 0/0. |
| 48 | As User E, attempt 5 Text posts in 60s. In a separate window as User B, attempt 5 Text posts in 60s. | After User E's `THROTTLE_AT_N_POSTS`-th post (3rd), subsequent are either HTTP 429 or `PENDING` to automod. User B's 5 publish immediately. Behavior differs by reputation. |
| 49 | Log in as User A. Enable `Require post approval before publishing` in community settings. Save. | Setting persists; banner shown indicating approval requirement. |
| 50 | Log in as User B. Create Text post `Approval gate test`. | Status `PENDING`. Not visible in public feed. UI confirms awaiting approval. |
| 51 | User A approves the pending post in the moderator queue. | Status transitions to `APPROVED`. Visible in feed within 5 seconds. |
| 52 | User A pins the now-approved post. | Pin indicator visible. Post pinned at position 1 across all sort modes. |
| 53 | User A disables the approval requirement. | Setting reverted; new posts no longer need approval. |
| 54 | Log in as **User D**. Create `Restricted Topic Hub` (Visibility = Restricted). | Created at `/c/restricted-topic-hub`. User D listed as Moderator. Badge reads `Restricted`. |
| 55 | Log in as User B. Navigate to `/c/restricted-topic-hub`. | Page loads with full read visibility. `Create Post` UI hidden/disabled; `Request Membership` button shown. |
| 56 | User B clicks `Request Membership`. | Status `Pending`. |
| 57 | User D approves User B's membership. | Status `Approved Member`. |
| 58 | User B creates a Text post in `Restricted Topic Hub`. | Published `APPROVED`; visible in feed. |
| 59 | User D creates `Private Topic Hub` (Visibility = Private). | Created at `/c/private-topic-hub`. Badge reads `Private`. |
| 60 | Log in as User C. Navigate to `/c/private-topic-hub`. | HTTP 403 or "Members only" page. Name/description/rules/posts not revealed. |
| 61 | User C clicks `Request Membership`. | Status `Pending`. |
| 62 | User D approves User C. | Status `Approved Member`. |
| 63 | User C navigates to `/c/private-topic-hub`. | Full visibility now available. |
| 64 | Log in as User A. `Backend Engineering Hub` → `Leave Community` → confirm. | User A removed within 2 seconds. Community remains. |

### Requirement IDs covered

1.1.7.1.1, 1.1.7.1.2, 1.1.7.1.3, 1.1.7.1.4, 1.1.7.1.5, 1.1.7.1.6, 1.1.7.1.7, 1.1.7.1.8, 1.1.7.1.9, 1.1.7.1.10, 1.1.7.1.11, 1.1.7.1.12, 1.1.7.1.13, 1.1.7.1.14, 1.1.7.1.15, 1.1.7.1.16, 1.1.8.1.1, 1.1.8.1.2, 1.1.8.1.3, 1.1.8.1.4, 1.1.8.1.5, 1.1.8.1.6, 1.1.8.1.7, 1.1.8.1.8, 1.1.8.1.9, 1.1.8.1.10, 1.1.8.1.11, 1.1.8.1.12, 1.1.8.1.13, 1.1.8.2.1, 1.1.8.2.2, 1.1.8.2.3, 1.1.8.2.4, 1.1.8.2.5, 1.1.8.2.6, 1.1.9.1, 1.1.9.2, 1.1.9.3, 1.1.9.4, 1.1.9.5, 1.1.9.6, 1.1.10.1, 1.1.10.2, 1.1.10.3, 1.1.10.4, 1.1.10.5, 2.3.4

**Total: 47 requirements**

### Step-to-requirement traceability

| Requirement | Step(s) |
|---|---|
| 1.1.7.1.1 Eligible users create communities | 10 |
| 1.1.7.1.2 Unique community name | 4, 13 |
| 1.1.7.1.3 Title required | 5 |
| 1.1.7.1.4 Description required | 6 |
| 1.1.7.1.5 Rules required | 7 |
| 1.1.7.1.6 Topic required | 8 |
| 1.1.7.1.7 Visibility public/restricted/private | 9, 54, 59 |
| 1.1.7.1.8 Unique URL per community | 10, 14 |
| 1.1.7.1.9 Names unique platform-wide | 13 |
| 1.1.7.1.10 Names not editable after creation | 11 |
| 1.1.7.1.11 Creator becomes first moderator | 10, 54, 59 |
| 1.1.7.1.12 Public communities joinable without approval | 16 |
| 1.1.7.1.13 Users can leave communities | 64 |
| 1.1.7.1.14 Restricted: public read, mod-approved write | 55, 56, 57, 58 |
| 1.1.7.1.15 Private: mod-approved read+write | 60, 61, 62, 63 |
| 1.1.7.1.16 Mods approve/reject membership | 57, 62 |
| 1.1.8.1.1 Create posts if rules allow | 17 |
| 1.1.8.1.2 Text posts | 17 |
| 1.1.8.1.3 Image posts | 19 |
| 1.1.8.1.4 Video posts | 20 |
| 1.1.8.1.5 Link posts | 21 |
| 1.1.8.1.6 Poll posts | 22 |
| 1.1.8.1.7 Edit own posts | 18 |
| 1.1.8.1.8 Delete own posts | 26 |
| 1.1.8.1.9 Share posts | 25 |
| 1.1.8.1.10 Save/bookmark posts | 24 |
| 1.1.8.1.11 Enforce platform + community rules pre-publish | 23 |
| 1.1.8.1.12 Mod-approved posts | 49, 50, 51 |
| 1.1.8.1.13 Mod pin posts | 52 |
| 1.1.8.2.1 Comment on posts | 28 |
| 1.1.8.2.2 Reply to comments | 29 |
| 1.1.8.2.3 Edit own comments | 30 |
| 1.1.8.2.4 Delete own comments | 31 |
| 1.1.8.2.5 Up/downvote comments | 34 |
| 1.1.8.2.6 Awards on comments | 35 |
| 1.1.9.1 Upvote posts | 32 |
| 1.1.9.2 Downvote posts | 33 |
| 1.1.9.3 Visibility ranking by votes | 40, 42 |
| 1.1.9.4 User reputation from upvotes | 32, 34, 36 |
| 1.1.9.5 Separate post-reputation and comment-reputation | 36 |
| 1.1.9.6 Reputation as anti-spam signal | 48 |
| 1.1.10.1 Personalized home feed | 37 |
| 1.1.10.2 Platform-wide popular feed | 38 |
| 1.1.10.3 Community-specific feed | 39 |
| 1.1.10.4 Sort modes hot/new/top/rising/controversial | 40, 41, 42, 43, 44 |
| 1.1.10.5 Ranking factors: votes, engagement, freshness, subscriptions | 37, 40, 43 |
| 2.3.4 Community feed near-real-time | 46 |

---

## AT-05: End-to-End Abuse Mitigation — Automated Detection, User Reporting, and Escalated Admin Resolution

**Author:** İbrahim Kayan
**Feature:** Platform Moderation, Abuse Reporting, and Admin Oversight

**Description:** Verify the complete lifecycle of abuse mitigation. The test ensures that an abusive user is flagged by automated keyword filters, reported by community members, handled locally by Community Moderators (post removal, muting), and finally escalated to Platform Admins for a permanent ban.

**Requirements covered:**
- `1.1.11.2.3`, `1.1.11.2.5` (Automated filters detect prohibited words and flag suspicious activity)
- `1.1.12.1`, `1.1.12.2` (Users can report community posts and comments)
- `1.1.11.1.2`, `1.1.11.1.3`, `1.1.11.1.5` (Community Mods can remove posts/comments and mute users)
- `2.2.8` (System detects coordinated abuse and surfaces clusters to Admins)
- `1.1.1.3.1`, `1.1.1.3.2`, `1.1.1.3.3`, `1.1.11.3.4` (Admins investigate, review reports, ban users, and maintain ultimate authority)

**Prerequisite:**
- User **"Spammer A"** is registered.
- User **"Member B"** is registered and belongs to the "Tech Community".
- User **"Mod C"** is a Community Moderator for the "Tech Community".
- User **"Admin D"** is a Platform Administrator.
- The "Tech Community" has an automated moderation filter configured to block the word "HackTool".

### Test Steps

| # | Instruction | Expectation |
|---|---|---|
| 1 | Enter **Spammer A's** credentials on the Login Page and click "Login". | Spammer A is authenticated. |
| 2 | Navigate to the "Tech Community" page and click "Create Post". | The post creation form appears. |
| 3 | Enter the word "HackTool" in the post body and click "Submit". | The system accepts the post but automatically flags it. It does not appear on the public community feed. |
| 4 | Navigate to an existing post and write an offensive comment, then click "Post". | The comment is successfully posted and visible. |
| 5 | Click "Logout". | Spammer A is logged out. |
| 6 | Enter **Member B's** credentials and click "Login". | Member B is authenticated. |
| 7 | Navigate to the thread containing the offensive comment. | The comment is visible. |
| 8 | Click "Report" next to the comment, select "Abusive", click "Submit". | A success message confirms the report was sent. |
| 9 | Click "Logout". | Member B is logged out. |
| 10 | Enter **Mod C's** credentials and click "Login". | Mod C is authenticated. |
| 11 | Navigate to the "Community Moderation Queue". | The auto-flagged "HackTool" post and Member B's reported comment are both visible. |
| 12 | Click "Remove" on the flagged post and on the reported comment. | Both items are permanently deleted from the community. |
| 13 | Navigate to Spammer A's profile and click "Mute User". | Spammer A is restricted from interacting in the Tech Community. |
| 14 | *System Background Check:* Wait 5 seconds for the system to process the moderation actions. | The system generates a "Coordinated Abuse Cluster" ticket and escalates to the Platform Admin queue. |
| 15 | Click "Logout". | Mod C is logged out. |
| 16 | Enter **Admin D's** credentials and click "Login". | Admin D is authenticated. |
| 17 | Navigate to "Platform Admin Dashboard" → "Escalated Abuse" tab. | The system-generated ticket regarding Spammer A is visible. |
| 18 | Click "Review Ticket" for Spammer A. | A complete audit trail (removed post, reported comment, mute action) is displayed. |
| 19 | Click "Permanent Ban" and confirm. | A success message appears. Spammer A is banned. |
| 20 | Click "Logout". | Admin D is logged out. |
| 21 | Attempt to log in again as **Spammer A**. | Login is blocked. The system displays: *"Account permanently banned by an Administrator."* |

---

## AT-06: Cross-Platform Real-Time Messaging, Scheduling Reminders, and Notifications

**Author:** Burak Ögüt
**Feature:** Messaging, Notifications, and Scheduling Reminders

**Description:** Verifies that the in-app messaging system, push notification delivery, and scheduling reminder subsystems operate correctly and consistently across web and mobile. Covers mentor–mentee messaging, mentor–mentor messaging, message history pagination, file/link attachments, push notifications for new messages and recommendations, meeting reminder notifications, notification targeting (only relevant users), and the **5-second delivery performance budget**.

**Prerequisite:**
- Mentor A has an active mentorship with Mentee X; both accounts verified.
- Mentor B exists with a complete public profile and is reachable for mentor–mentor messaging.
- A third user (Unrelated User) exists with no connection — used to verify notification targeting.
- A scheduled meeting between Mentor A and Mentee X is set up with a reminder configured (e.g., 5 minutes before).
- Expo push notification tokens are registered for Mentor A and Mentee X on their mobile devices.
- The backend messaging API is deployed and reachable at the production server.

### Test Steps

| # | Instruction | Expectation |
|---|---|---|
| 1 | Log in as Mentee X on mobile; remain on Home. | Mentee X receives push: "A new mentor recommendation is available for you". |
| 2 | Log in as Mentor A on mobile; start a conversation with Mentee X and send: "Welcome! Let's start with your goals." | Message sent; thread appears in Messages with correct timestamp. |
| 3 | Verify push delivery on Mentee X's device. | Push: "New message from Mentor A" within **5 seconds**. |
| 4 | Mentee X opens notification and views the conversation. | Thread opens; message visible; can type and send a reply. |
| 5 | Mentee X replies: "Hello! My goal is to improve my backend development skills." | Reply appears; Mentor A receives push within 5 seconds. |
| 6 | Mentee X attaches a document (PDF or image) and sends. | Attachment uploaded and displayed; Mentor A can preview/open it. |
| 7 | Mentee X sends a message containing a URL link. | Link tappable; opens in in-app browser or device browser. |
| 8 | Scroll up to load older messages. | Paginates correctly; no crash, no duplicates; loading indicator shown. |
| 9 | Log in as Mentor A on web; open the same conversation. | All messages, the attachment, and the link sent on mobile are visible on web; timestamps and read status consistent. |
| 10 | Mentor A on mobile → Mentor B's public profile → "Send Message" → "Hi, I'd like to discuss a shared mentoring strategy." | Message sent; thread with Mentor B appears in Messages. |
| 11 | Log in as Mentor B and check push. | Push: "New message from Mentor A" within 5 seconds. |
| 12 | Log in as Unrelated User and check inbox. | No notifications related to the messages or recommendations triggered above. |
| 13 | Wait until the scheduled meeting reminder time. | Both Mentor A and Mentee X receive a meeting-reminder push. Unrelated User does not. |
| 14 | Verify all push timestamps for steps 3, 5, 11, 13. | Each within **5 seconds** of its triggering event. |

---

## AT-07: Comprehensive Non-Functional System Validation

**Author:** Amin Abu-Hilga
**Feature:** Non-functional Posture — Public Community API, Security Defenses, and Performance Under Load

**Description:** The system must satisfy its non-functional guarantees — defensive security (encryption, hashing, anti-abuse heuristics, regulatory compliance), the public Community API contract with rate limiting, and platform performance under concurrent and high-volume load.

**Requirements covered:**
- 1.2.4.1, 1.2.4.2, 1.2.4.3, 1.2.4.4, 1.2.4.5 (Community APIs, Moderation Tools, Integrations, Rate Limiting)
- 2.2.1, 2.2.2, 2.2.3 (BCrypt Hashing, HTTPS Encryption, GDPR/KVKK Compliance)
- 2.2.5, 2.2.6, 2.2.7 (Spam bots, Vote Manipulation, Ban Evasion detection)
- 2.1.1, 2.3.2, 2.3.3, 2.3.5 (24/7 Availability, Concurrent sessions, Recommendation pipeline load, High-volume content)

**Prerequisite:**
- A QA testing environment is deployed with dummy seed data.
- Access to database querying tools, API testing tools (e.g., Postman), and load-testing scripts (e.g., JMeter/k6).
- Test accounts exist for a standard user and a community moderator.

### Test Steps

| # | Category | Instruction | Expectation |
|---|---|---|---|
| 1 | Security | `SELECT password FROM users WHERE id = 1` directly. | Returned string is a hashed value (e.g., BCrypt) — never plaintext. |
| 2 | Security | Inspect network traffic in DevTools while logging in. | All requests strictly over HTTPS. |
| 3 | Security | Settings → "Export My Data". | System generates and downloads a JSON file with all user data (GDPR/KVKK). |
| 4 | Security | Automated script registers 100 fake accounts from one IP in 10 seconds. | Spam-bot behavior detected; IP blocked; registrations rejected. |
| 5 | Security | Register a new account with an email associated with an already banned account. | Ban evasion detected; registration rejected. |
| 6 | Security | Script: 500 upvotes on a single post from new accounts within 5 seconds. | Vote manipulation flagged; artificial upvotes nullified. |
| 7 | API | Unauthenticated `GET /api/communities/{id}/posts`. | 200 OK with JSON array. |
| 8 | API | Unauthenticated `GET /api/posts/{id}/comments`. | 200 OK with JSON array. |
| 9 | API | Send 2,000 requests/min to public community endpoints. | Rate-limiting enforced; 429 Too Many Requests after threshold. |
| 10 | API | `DELETE` a post via moderation API using a scoped moderator token. | Request succeeds — third-party moderation tool integration verified. |
| 11 | Performance | Load test simulating **5,000 concurrent mentor-mentee messaging sessions**. | System sustains load; latency under 2 seconds. |
| 12 | Performance | Trigger recommendation engine under the 5,000-user load. | Pipeline returns diverse mentor suggestions without crashing. |
| 13 | Performance | Script simulating **1,000 posts/second** concurrent content creation. | Posts saved successfully — high-volume scalability proven. |

---

See also:
- [Acceptance Testing Strategy](./Acceptance-Testing-Strategy)
- [Test Data Strategy](./Test-Data-Strategy)
- [Test Plan & Coverage Wiki Page](./Test-Plan-&-Coverage-Wiki-Page)
- Source: [Lab 9 Report](./Lab-9-Report)
