# Sequence Diagrams — Final Milestone

UML sequence diagrams for the eight most reviewer-facing workflows shipped in the final-milestone release. Every participant corresponds to a real Spring component verified against `backend/src/main/java/com/group7/backend/`. Asynchronous boundaries (`AFTER_COMMIT` listeners, `@Async`, `@Scheduled`, STOMP, `REQUIRES_NEW`) are called out with notes so the diagram captures the side-effect topology, not just the happy-path RPC sequence.

## 1. Mentor discovery → request → accept → shared goal → first milestone

Mentee browses ranked mentors via `MatchingController.getTopMentors`, sends a request via `MentorshipRequestController.createRequest`, the mentor accepts via `MentorshipService.acceptRequest` (which cancels every other pending request from this mentee), either party sets the shared goal, and the mentor creates the first milestone. `MentorshipPreconditions.requireSharedGoal` throws `GoalRequiredException` (HTTP 409 `GOAL_REQUIRED`) when a milestone is created before the shared goal is set.

![SD-1: Onboarding](images/final-milestone/seq-1-onboarding-puml.png)

## 2. Mentee cancels pending request → auto-ban → retry blocked → admin lifts

Cancellation flips the request to `CANCELLED` and records the violation via `BanService.recordCancellation`. Once the threshold is crossed, the next `POST /api/mentorship-requests` is short-circuited with the structured 403 `BANNED_UNTIL` envelope. The admin lifts the ban via `BanAdminController.liftBan`.

![SD-2: Cancel → Ban → Lift](images/final-milestone/seq-2-cancel-ban-lift-puml.png)

## 3. Authenticated post creation with hashtag extraction + attachment fanout

`FeedPostController.create` is rate-limited (USER-keyed bucket `feed-post-create`, 30/h), normalises hashtags via `HashtagNormalizer`, links pre-uploaded attachments, persists the post, and emits a `FeedPostCreatedEvent`. The `FeedFanoutListener` (`@Async`, `@TransactionalEventListener(AFTER_COMMIT)`) fans out STOMP frames to every follower of the author on `/topic/feed.{followerId}`.

![SD-3: Post creation + fanout](images/final-milestone/seq-3-post-fanout-puml.png)

## 4. For-You feed read path including the AFTER_COMMIT bandit listener

`FeedReadService.forYouFeed` loads a rolling candidate window (default 200 posts) and hands it to the `FeedRanker` (either the baseline `InterestOverlapFeedRanker` or the advanced `ForYouScoringPipeline` behind `FEED_ADVANCED_RANKER`). On every engagement (`POST /api/feed/posts/{id}/like`), the `FeedEngagementBanditListener` fires `AFTER_COMMIT` in a `REQUIRES_NEW` transaction on a second Hikari connection — the reason the prod pool was bumped from 10 → 20 in `application-prod.properties`.

![SD-4: For-You + bandit](images/final-milestone/seq-4-foryou-bandit-puml.png)

## 5. Feed search with keyword + hashtag + viewer-side keyword mute filtering

`FeedReadController.search` requires at least one of `q` / `hashtag` / `since` / `until` / `lang`. The keyword path uses pg_trgm-accelerated LIKE on the post body with `%` and `_` escaped at the service boundary so they cannot act as wildcards. Hashtag matching normalises via `HashtagNormalizer`. Viewer keyword-mutes are applied **after** the SQL fetch, so the visible page may surface fewer than `size` items.

![SD-5: Feed search + mute filter](images/final-milestone/seq-5-feed-search-puml.png)

## 6. Mentor-pair message send with attachment + WebSocket fanout + read receipt

Optional attachment upload via `AttachmentController.upload` (with per-user-hourly quota), then `MentorPairMessageController.send` (rate-limited 60/min), then `MessageBroadcastListener` (`@Async`, `AFTER_COMMIT`) STOMP-broadcasts on `/topic/mentor-pair.{convId}` and publishes a `NEW_MESSAGE` notification. The recipient marks-read via `PATCH …/messages/read`.

![SD-6: Mentor-pair messaging](images/final-milestone/seq-6-mentor-pair-puml.png)

## 7. Scheduled job: mentorship auto-completion at term end

`MentorshipAutoCompletionScheduler` (cron-driven via `@Scheduled`) sweeps `Mentorship` rows where `endDate < now AND status=ACTIVE`. Each row's status flip runs in its own `REQUIRES_NEW` transaction so a single per-row failure doesn't abort the sweep. Both mentor and mentee receive a `MENTORSHIP_AUTO_COMPLETED` notification.

![SD-7: Scheduled auto-completion](images/final-milestone/seq-7-auto-completion-puml.png)

## 8. User reports a feed post → admin resolves → optional ban

`ReportController.createReport` validates the target type (`POST` / `USER` / `MENTORSHIP`), enforces the target's existence + visibility, rejects self-reports, prevents duplicates via a Postgres partial-unique-index translation in `ReportService`, and emits a `ReportSubmittedEvent`. The `ReportFanoutListener` (`@Async`, `AFTER_COMMIT`) fans out `REPORT_RECEIVED` notifications to every admin. Admin transitions the report via `AdminReportController.transition` gated by `ReportStatusMachine.assertValid`. Optional follow-up: admin bans the reported user via `AdminController.banUser`.

![SD-8: Report flow + admin resolve](images/final-milestone/seq-8-report-flow-puml.png)

## Source

PlantUML sources for all eight diagrams: `sources/final-milestone-diagrams/seq-1-onboarding.puml` through `seq-8-report-flow.puml` (this wiki). A single-file Mermaid alternative carrying the same eight workflows: `sources/final-milestone-diagrams/sequence-diagrams.md` (rendered alternative; 6 of 8 diagrams render natively in GitHub previews — the auto-completion and report-flow blocks use multi-`else` `alt` chains that the Mermaid v11 parser rejects but PlantUML handles cleanly, which is why this Final-Milestone wiki page uses the PlantUML PNGs as the canonical version).
