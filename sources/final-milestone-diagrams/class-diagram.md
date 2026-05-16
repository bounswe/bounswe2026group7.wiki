# MyMentorNet — Final Milestone UML Class Diagram

This document is the post-MVP UML class diagram for the MyMentorNet backend.
It supersedes the wiki "MVP Class Diagram" (11 entities); the current
production schema contains 67 JPA entities, 1 Neo4j projection node, and a
broad set of supporting enums.

The diagram is split into six Mermaid blocks organised by bounded context so
each block stays readable inside a GitHub markdown render. Lombok-generated
accessors (`@Getter` / `@Setter`) are intentionally omitted; only hand-written
business methods, factories and lifecycle callbacks are shown.

## UML notation reference

Conventions below follow the standard UML class-diagram notation taught in
class (see PS4). Every member uses an explicit visibility prefix and every
association carries multiplicities on both ends.

### Visibility prefixes

| Prefix | Meaning |
|---|---|
| `+` | public — accessible to any caller |
| `-` | private — only the owning class |
| `#` | protected — owning class + subclasses |
| `~` | package-private (rare here) |

### Method-signature format

Every method is written `+ name(paramName: ParamType, …) ReturnType` so the
team can review the parameter shape and the return type together — for
example `+ acceptRequest(mentorId: Long, requestId: Long, dto: AcceptRequestRequest) MentorshipResponse`.
This explicitness was a hard requirement from review feedback on earlier
diagrams.

### Relationship arrows

| Mermaid | UML name | Visual | Semantic |
|---|---|---|---|
| `<\|--` | Inheritance | solid line with hollow triangle pointing at parent | child *is-a* parent (e.g. `User <\|-- Mentor`) |
| `..\|>` | Realization / Implementation | dashed line with hollow triangle pointing at interface | class implements interface |
| `*--`   | Composition | solid line with filled diamond at the owner | the owner controls the part's lifecycle; deleting the owner cascade-deletes the part (e.g. `Mentorship *-- Milestone` — milestones are deleted when the mentorship terminates per #133/#478) |
| `o--`   | Aggregation | solid line with hollow diamond at the owner | weaker ownership — the part can outlive the whole |
| `-->`   | Association (navigable) | solid line with open arrow | one side holds a Java reference to the other (e.g. `MentorshipRequest --> Mentor`) |
| `--`    | Association (non-navigable) | plain solid line | a row-level relationship in the DB that is NOT mirrored as a Java field — e.g. `Mentorship -- MentorshipAuditLog` (audit rows reference a `mentorshipId` column but the `Mentorship` entity has no `List<MentorshipAuditLog>` collection) |
| `..>`   | Dependency | dashed line with open arrow | "changes in A may force changes in B" — used only for service-layer transient couplings, not for entity field references |

### Multiplicities

| Notation | Meaning |
|---|---|
| `"1"`    | exactly one |
| `"0..1"` | zero or one |
| `"0..*"` (or `"*"`) | zero or many |
| `"1..*"` | at least one |
| `"n..m"` | between n and m inclusive (rare) |

Multiplicities are shown on **both ends** of every association in the blocks
below so that the cardinality is unambiguous in either direction.

### Stereotypes used

| Stereotype | Meaning |
|---|---|
| `<<enumeration>>` | Java enum — values are listed inside the class box |
| `<<abstract>>` | abstract class (cannot be instantiated directly) — used on `User`, since the JPA hierarchy uses `JOINED` inheritance and the abstract base never has a row of its own |

---

## Block 1 — Identity & Profile

User hierarchy (JPA `JOINED` inheritance), profile-side embeddables, the
taxonomy helper, the Neo4j projection node used by the follow-recommendation
graph, and the password / verification token rows that the auth surface
issues.

```mermaid
classDiagram
    direction LR

    class User {
        <<abstract>>
        - id: Long
        - firstName: String
        - lastName: String
        - email: String
        - passwordHash: String
        - profilePhoto: String
        - isEmailVerified: Boolean
        - timezone: String
        - isSuspectedBot: Boolean
        - suspectedAt: OffsetDateTime
        - city: String
        - latitude: Double
        - longitude: Double
        - version: Long
        - createdAt: OffsetDateTime
        # onCreate() void
    }

    class Mentor {
        - profileVisibility: Boolean
        - bio: String
        - field: String
        - fieldUri: String
        - expertise: String
        - expertiseUri: String
        - affiliation: String
        - interests: List~TaggedTerm~
        - maxMenteeCapacity: Integer
        - currentMenteeCount: Integer
        - preferredMenteeSkills: List~TaggedTerm~
        - preferredMenteeMajor: String
        - preferredMenteeMajorUri: String
        - mentoringGoals: String
        - mentorshipDuration: Integer
        + getInterestEntries() List~TaggedTerm~
        + setInterestEntries(entries: List~TaggedTerm~) void
        + getInterests() List~String~
        + setInterests(labels: List~String~) void
        + getInterestUris() List~String~
        + getPreferredMenteeSkillEntries() List~TaggedTerm~
        + setPreferredMenteeSkillEntries(entries: List~TaggedTerm~) void
        + getPreferredMenteeSkills() List~String~
        + setPreferredMenteeSkills(labels: List~String~) void
        + getPreferredMenteeSkillUris() List~String~
    }

    class Mentee {
        - profileVisibility: Boolean
        - goals: String
        - major: String
        - majorUri: String
        - interests: List~TaggedTerm~
        - careerInterest: String
        - careerInterestUri: String
        - skills: List~TaggedTerm~
        - meetingFreqPref: String
        - backgroundInfo: String
        - affiliation: String
        - cancelCount: Integer
        - activeMentorId: Long
        + getInterestEntries() List~TaggedTerm~
        + setInterestEntries(entries: List~TaggedTerm~) void
        + getInterests() List~String~
        + setInterests(labels: List~String~) void
        + getInterestUris() List~String~
        + getSkillEntries() List~TaggedTerm~
        + setSkillEntries(entries: List~TaggedTerm~) void
        + getSkills() List~String~
        + setSkills(labels: List~String~) void
        + getSkillUris() List~String~
    }

    class Admin {
    }

    class TaggedTerm {
        <<Embeddable>>
        - label: String
        - identifierUri: String
    }

    class TaggedTermLists {
        <<utility>>
        + combine(labels: List~String~, uris: List~String~)$ List~TaggedTerm~
        + aligned(labels: List~?~, uris: List~?~)$ boolean
    }

    class PasswordResetToken {
        - id: Long
        - user: User
        - token: String
        - expiresAt: OffsetDateTime
        - used: Boolean
        - createdAt: OffsetDateTime
        # onCreate() void
    }

    class VerificationToken {
        - id: Long
        - user: User
        - token: String
        - expiresAt: OffsetDateTime
        - used: Boolean
        - createdAt: OffsetDateTime
        # onCreate() void
    }

    class UserNode {
        <<Neo4j Node>>
        - userId: Long
    }

    User <|-- Mentor
    User <|-- Mentee
    User <|-- Admin

    Mentor "1" *-- "0..*" TaggedTerm : interests / preferredSkills
    Mentee "1" *-- "0..*" TaggedTerm : interests / skills
    TaggedTermLists ..> TaggedTerm : factories

    PasswordResetToken "0..*" --> "1" User : user
    VerificationToken "0..*" --> "1" User : user

    User ..> UserNode : mirrored as

    note for User "JOINED inheritance: User, Mentor, Mentee, Admin map to four tables.\n@Version optimistic lock on every row.\nlatitude/longitude are pair-complete (both NULL or both set)."
```

---

## Block 2 — Mentorship Lifecycle

Mentorship request, the accepted mentorship aggregate, its cancellation
audit trail, milestones with nested action items, scheduled meetings with
reschedule and reminder support, weekly availability slots plus one-off
overrides (mentor and mentee), tasks with submissions, and the
mentee-rated-mentor record produced once a mentorship terminates.

```mermaid
classDiagram
    direction LR

    class MentorshipRequest {
        - id: Long
        - mentee: Mentee
        - mentor: Mentor
        - message: String
        - status: MentorshipRequestStatus
        - createdAt: OffsetDateTime
        - updatedAt: OffsetDateTime
        # onCreate() void
        # onUpdate() void
    }

    class Mentorship {
        - id: Long
        - mentor: Mentor
        - mentee: Mentee
        - request: MentorshipRequest
        - startDate: OffsetDateTime
        - endDate: OffsetDateTime
        - duration: int
        - status: MentorshipStatus
        - sharedGoal: String
        - createdAt: OffsetDateTime
        - updatedAt: OffsetDateTime
        - terminatedAt: OffsetDateTime
        - terminatedByUserId: Long
        - cancellationReason: String
        # onCreate() void
        # onUpdate() void
        + hasSharedGoal() boolean
    }

    class MentorshipAuditLog {
        - id: Long
        - mentorshipId: Long
        - fromStatus: MentorshipStatus
        - toStatus: MentorshipStatus
        - actorUserId: Long
        - reason: String
        - createdAt: OffsetDateTime
        # onCreate() void
        + of(mentorshipId: Long, fromStatus: MentorshipStatus, toStatus: MentorshipStatus, actorUserId: Long, reason: String)$ MentorshipAuditLog
    }

    class Milestone {
        - id: Long
        - mentorship: Mentorship
        - title: String
        - description: String
        - targetDate: OffsetDateTime
        - status: MilestoneStatus
        - orderIndex: Integer
        - completedAt: OffsetDateTime
        - createdAt: OffsetDateTime
        # onCreate() void
    }

    class MilestoneActionItem {
        - id: Long
        - milestone: Milestone
        - text: String
        - isCompleted: boolean
        - orderIndex: Integer
        - createdBy: User
        - completedBy: User
        - completedAt: OffsetDateTime
        - createdAt: OffsetDateTime
        # onCreate() void
    }

    class Meeting {
        - id: Long
        - mentorship: Mentorship
        - title: String
        - description: String
        - startTime: OffsetDateTime
        - endTime: OffsetDateTime
        - status: MeetingStatus
        - meetingLink: String
        - meetingType: MeetingType
        - recurring: boolean
        - recurrenceRule: String
        - createdBy: User
        - confirmedAt: OffsetDateTime
        - confirmationDeadline: OffsetDateTime
        - notes: String
        - notesUpdatedBy: User
        - notesUpdatedAt: OffsetDateTime
        - createdAt: OffsetDateTime
        # onCreate() void
    }

    class MeetingActionItem {
        - id: Long
        - meeting: Meeting
        - text: String
        - completed: boolean
        - completedAt: OffsetDateTime
        - completedBy: User
        - createdBy: User
        - orderIndex: int
        - createdAt: OffsetDateTime
        # onCreate() void
    }

    class MeetingRescheduleRequest {
        - id: Long
        - meeting: Meeting
        - requestedBy: User
        - proposedStart: OffsetDateTime
        - proposedEnd: OffsetDateTime
        - reason: String
        - status: MeetingRescheduleStatus
        - createdAt: OffsetDateTime
        - decidedAt: OffsetDateTime
        # onCreate() void
    }

    class MeetingReminderState {
        - id: Long
        - meeting: Meeting
        - reminderOffsetMinutes: int
        - sentAt: OffsetDateTime
        # onCreate() void
    }

    class AvailabilitySlot {
        - id: Long
        - mentor: Mentor
        - dayOfWeek: DayOfWeek
        - startTime: LocalTime
        - endTime: LocalTime
        - recurring: boolean
    }

    class MenteeAvailabilitySlot {
        - id: Long
        - mentee: Mentee
        - dayOfWeek: DayOfWeek
        - startTime: LocalTime
        - endTime: LocalTime
        - recurring: boolean
    }

    class AvailabilityOverride {
        - id: Long
        - mentor: Mentor
        - kind: AvailabilityOverrideKind
        - startAt: OffsetDateTime
        - endAt: OffsetDateTime
    }

    class Task {
        - id: Long
        - mentorship: Mentorship
        - title: String
        - description: String
        - dueDate: OffsetDateTime
        - status: TaskStatus
        - assignmentAttachments: List~Attachment~
        - createdAt: OffsetDateTime
        - updatedAt: OffsetDateTime
        # onCreate() void
        # onUpdate() void
    }

    class TaskSubmission {
        - id: Long
        - task: Task
        - submissionText: String
        - feedback: String
        - attachments: List~Attachment~
        - submittedAt: OffsetDateTime
        - reviewedAt: OffsetDateTime
        - reviewedBy: User
        - createdAt: OffsetDateTime
        - updatedAt: OffsetDateTime
        # onCreate() void
        # onUpdate() void
    }

    class MentorRating {
        - id: Long
        - mentorshipId: Long
        - mentorId: Long
        - menteeId: Long
        - score: Integer
        - comment: String
        - createdAt: OffsetDateTime
        # onCreate() void
        + of(mentorshipId: Long, mentorId: Long, menteeId: Long, score: Integer, comment: String)$ MentorRating
    }

    class SentMilestoneReminder {
        - id: Long
        - userId: Long
        - milestoneId: Long
        - sentAt: OffsetDateTime
        - version: Long
    }

    class SentTaskReminder {
        - id: Long
        - userId: Long
        - taskId: Long
        - sentAt: OffsetDateTime
        - version: Long
    }

    class MentorshipStatus {
        <<enumeration>>
        ACTIVE
        COMPLETED
        TERMINATED
        CANCELLED
    }

    class MentorshipRequestStatus {
        <<enumeration>>
        PENDING
        ACCEPTED
        REJECTED
        CANCELLED
    }

    class MilestoneStatus {
        <<enumeration>>
        PENDING
        IN_PROGRESS
        COMPLETED
    }

    class MeetingStatus {
        <<enumeration>>
        PENDING_CONFIRMATION
        CONFIRMED
        DECLINED
        EXPIRED
        COMPLETED
        CANCELLED
    }

    class MeetingType {
        <<enumeration>>
        ONLINE
        IN_PERSON
    }

    class MeetingRescheduleStatus {
        <<enumeration>>
        PENDING
        APPROVED
        REJECTED
    }

    class TaskStatus {
        <<enumeration>>
        PENDING
        SUBMITTED
        REVISION_REQUESTED
        COMPLETED
    }

    class AvailabilityOverrideKind {
        <<enumeration>>
        AVAILABLE
        UNAVAILABLE
    }

    Mentorship "1" --> "1" MentorshipRequest : request
    Mentorship "0..*" --> "1" Mentor : mentor
    Mentorship "0..*" --> "1" Mentee : mentee
    MentorshipRequest "0..*" --> "1" Mentor : mentor
    MentorshipRequest "0..*" --> "1" Mentee : mentee

    Mentorship "1" -- "0..*" MentorshipAuditLog : has (via mentorshipId)
    Mentorship "1" *-- "0..*" Milestone : has
    Milestone "1" *-- "0..*" MilestoneActionItem : has
    Mentorship "1" *-- "0..*" Meeting : schedules
    Meeting "1" *-- "0..*" MeetingActionItem : action items
    Meeting "1" *-- "0..*" MeetingRescheduleRequest : reschedules
    Meeting "1" *-- "0..*" MeetingReminderState : reminder log
    Mentor "1" *-- "0..*" AvailabilitySlot : weekly slots
    Mentor "1" *-- "0..*" AvailabilityOverride : overrides
    Mentee "1" *-- "0..*" MenteeAvailabilitySlot : weekly slots
    Mentorship "1" *-- "0..*" Task : tasks
    Task "1" *-- "0..*" TaskSubmission : submissions
    Mentorship "1" -- "0..1" MentorRating : final rating (via mentorshipId)

    MilestoneActionItem "0..*" --> "1" User : createdBy
    MilestoneActionItem "0..*" --> "0..1" User : completedBy
    Meeting "0..*" --> "1" User : createdBy
    Meeting "0..*" --> "0..1" User : notesUpdatedBy
    MeetingActionItem "0..*" --> "1" User : createdBy
    MeetingActionItem "0..*" --> "0..1" User : completedBy
    MeetingRescheduleRequest "0..*" --> "1" User : requestedBy
    TaskSubmission "0..*" --> "0..1" User : reviewedBy

    MentorshipRequest --> MentorshipRequestStatus
    Mentorship --> MentorshipStatus
    MentorshipAuditLog --> MentorshipStatus
    Milestone --> MilestoneStatus
    Meeting --> MeetingStatus
    Meeting --> MeetingType
    MeetingRescheduleRequest --> MeetingRescheduleStatus
    Task --> TaskStatus
    AvailabilityOverride --> AvailabilityOverrideKind

    note for MentorshipAuditLog "Append-only audit. First row carries fromStatus=null (NULL -> ACTIVE);\nsubsequent rows record state-transition pairs."
    note for SentMilestoneReminder "Idempotency rows for scheduled reminder jobs; UNIQUE(user_id, milestone_id) / (user_id, task_id)."
```

---

## Block 3 — Social Feed

Author-posted content (`FeedPost`), the soft-delete edit history, the
hashtag join entity, comment + comment-like + like + bookmark + share
(`FeedPostShare` doubles as repost and quote-share via `is_repost`), the
follow edge, the per-viewer hashtag Beta posterior used by the For-You
ranker, the keyword-mute setting, and the per-user "last feed read"
cursor that powers unread-counts.

```mermaid
classDiagram
    direction LR

    class FeedPost {
        - id: Long
        - authorId: Long
        - body: String
        - createdAt: OffsetDateTime
        - updatedAt: OffsetDateTime
        - deletedAt: OffsetDateTime
        - lang: String
        - version: Long
        - hashtags: Set~FeedPostHashtag~
        - attachments: List~Attachment~
        + FeedPost(authorId: Long, body: String)
    }

    class FeedPostHashtag {
        - id: FeedPostHashtagId
        - post: FeedPost
        + FeedPostHashtag(post: FeedPost, tag: String)
    }

    class FeedPostHashtagId {
        <<Embeddable>>
        - postId: Long
        - tag: String
    }

    class FeedPostEditHistory {
        - id: Long
        - postId: Long
        - editorId: Long
        - previousBody: String
        - previousHashtags: List~String~
        - editedAt: OffsetDateTime
        # onCreate() void
    }

    class FeedPostComment {
        - id: Long
        - postId: Long
        - authorId: Long
        - parentCommentId: Long
        - body: String
        - createdAt: OffsetDateTime
        - updatedAt: OffsetDateTime
        - deletedAt: OffsetDateTime
        - version: Long
        + FeedPostComment(postId: Long, authorId: Long, body: String)
    }

    class FeedPostCommentLike {
        - id: FeedPostCommentLikeId
        - createdAt: OffsetDateTime
    }

    class FeedPostCommentLikeId {
        <<Embeddable>>
        - commentId: Long
        - userId: Long
    }

    class FeedPostLike {
        - id: FeedPostLikeId
        - createdAt: OffsetDateTime
    }

    class FeedPostLikeId {
        <<Embeddable>>
        - postId: Long
        - userId: Long
    }

    class FeedPostBookmark {
        - id: FeedPostBookmarkId
        - createdAt: OffsetDateTime
    }

    class FeedPostBookmarkId {
        <<Embeddable>>
        - postId: Long
        - userId: Long
    }

    class FeedPostShare {
        - id: Long
        - postId: Long
        - sharerId: Long
        - createdAt: OffsetDateTime
        - body: String
        - repost: boolean
        + FeedPostShare(postId: Long, sharerId: Long)
    }

    class Follow {
        - id: FollowId
        - createdAt: OffsetDateTime
    }

    class FollowId {
        <<Embeddable>>
        - followerId: Long
        - followeeId: Long
    }

    class FailedGraphSync {
        - id: Long
        - followerId: Long
        - followeeId: Long
        - changeType: ChangeType
        - failureReason: String
        - failedAt: OffsetDateTime
        - resyncedAt: OffsetDateTime
        + from(event: FollowChangedEvent, failureReason: String)$ FailedGraphSync
    }

    class LastFeedReadAt {
        - userId: Long
        - lastReadAt: OffsetDateTime
    }

    class UserKeywordMute {
        - id: Long
        - userId: Long
        - keyword: String
        - createdAt: OffsetDateTime
        + UserKeywordMute(userId: Long, keyword: String)
        # onCreate() void
    }

    class ViewerHashtagEngagement {
        - userId: Long
        - hashtag: String
        - alpha: double
        - beta: double
        - createdAt: OffsetDateTime
        - lastUpdated: OffsetDateTime
        + ViewerHashtagEngagement(userId: Long, hashtag: String, alpha: double, beta: double)
        + getUserId() Long
        + getHashtag() String
        + getAlpha() double
        + getBeta() double
        + getCreatedAt() OffsetDateTime
        + getLastUpdated() OffsetDateTime
        + setAlpha(alpha: double) void
        + setBeta(beta: double) void
    }

    class LastMatchNotification {
        - userId: Long
        - notifiedMatchUserId: Long
        - sentAt: OffsetDateTime
        - version: Long
    }

    FeedPost "1" *-- "0..*" FeedPostHashtag : tagged
    FeedPostHashtag *-- FeedPostHashtagId
    FeedPost "1" -- "0..*" FeedPostEditHistory : history (via postId)
    FeedPost "1" -- "0..*" FeedPostComment : comments (via postId)
    FeedPostComment "1" -- "0..*" FeedPostCommentLike : likes (via commentId)
    FeedPostCommentLike *-- FeedPostCommentLikeId
    FeedPost "1" -- "0..*" FeedPostLike : likes (via postId)
    FeedPostLike *-- FeedPostLikeId
    FeedPost "1" -- "0..*" FeedPostBookmark : bookmarks (via postId)
    FeedPostBookmark *-- FeedPostBookmarkId
    FeedPost "1" -- "0..*" FeedPostShare : shares (via postId)
    FeedPost "0..*" --> "0..*" Attachment : attachments
    Follow *-- FollowId

    note for FeedPostShare "is_repost=FALSE, body=NULL: silent share.\nis_repost=TRUE, body=NULL: bare repost.\nis_repost=TRUE, body=text: quote-share."
    note for Follow "Directional follower -> followee edge.\nUpserted via INSERT ... ON CONFLICT DO NOTHING."
    note for ViewerHashtagEngagement "Beta(alpha, beta) posterior per viewer/hashtag for Thompson-sampling exploration."
```

---

## Block 4 — Messaging & Attachments

The conversation aggregate (mentorship, mentor-pair, admin direct, and the
singleton admin broadcast), its participant junction, append-only messages,
and the uploaded-file `Attachment` that messages, tasks, and feed posts all
reference.

```mermaid
classDiagram
    direction LR

    class Conversation {
        - id: Long
        - kind: ConversationKind
        - mentorship: Mentorship
        - pairAId: Long
        - pairBId: Long
        - participants: Set~ConversationParticipant~
        - createdAt: OffsetDateTime
        # onCreate() void
    }

    class ConversationParticipant {
        - id: ConversationParticipantId
        - conversation: Conversation
        - user: User
        - joinedAt: OffsetDateTime
        # onCreate() void
    }

    class ConversationParticipantId {
        <<Embeddable>>
        - conversationId: Long
        - userId: Long
    }

    class Message {
        - id: Long
        - conversation: Conversation
        - sender: User
        - content: String
        - attachment: Attachment
        - sentAt: OffsetDateTime
        - readAt: OffsetDateTime
        # onCreate() void
    }

    class Attachment {
        - id: UUID
        - filename: String
        - contentType: String
        - sizeBytes: long
        - uploader: User
        - createdAt: OffsetDateTime
        # onCreate() void
    }

    class ConversationKind {
        <<enumeration>>
        MENTORSHIP
        MENTOR_PAIR
        ADMIN_DIRECT
        ADMIN_BROADCAST
    }

    Conversation "1" *-- "0..*" ConversationParticipant : participants
    ConversationParticipant *-- ConversationParticipantId
    ConversationParticipant "0..*" --> "1" User : user
    Conversation "0..1" --> "0..1" Mentorship : mentorship
    Conversation --> ConversationKind
    Conversation "1" *-- "0..*" Message : messages
    Message "0..*" --> "1" User : sender
    Message "0..*" --> "0..1" Attachment : attachment
    Attachment "0..*" --> "1" User : uploader

    note for Conversation "MENTORSHIP -> mentorship FK populated, partial unique index ensures at most one.\nMENTOR_PAIR -> pairAId<pairBId; ADMIN_BROADCAST -> singleton row.\nMentor-pair conversations and admin DMs reuse this aggregate."
    note for Attachment "Same Attachment row may be referenced by Message.attachment,\nTask.assignmentAttachments, TaskSubmission.attachments, or FeedPost.attachments.\nOrphan cleanup scans all four FK sources before reclaiming a row."
```

---

## Block 5 — Notifications & Moderation

In-app notification rows, per-user category preferences, FCM device tokens
for push delivery, the polymorphic report (post / mentorship / user) and its
status machine, ban records (admin / spam / cancellation), and the append-
only `BotSignal` audit that feeds the auto-ban detector.

```mermaid
classDiagram
    direction LR

    class Notification {
        - id: Long
        - recipient: User
        - type: NotificationType
        - title: String
        - body: String
        - isRead: boolean
        - readAt: OffsetDateTime
        - createdAt: OffsetDateTime
        # onCreate() void
    }

    class UserNotificationPreferences {
        - userId: Long
        - user: User
        - matchesEnabled: boolean
        - messagesEnabled: boolean
        - meetingsEnabled: boolean
        - tasksEnabled: boolean
        - requestsEnabled: boolean
        - taskDeadlineRemindersEnabled: boolean
        - milestoneRemindersEnabled: boolean
        - feedEngagementEnabled: boolean
        - newFollowerEnabled: boolean
        - updatedAt: OffsetDateTime
        # onCreate() void
        # onUpdate() void
        + isEnabledFor(type: NotificationType) boolean
    }

    class UserDevice {
        - id: Long
        - user: User
        - token: String
        - createdAt: OffsetDateTime
        - lastSeenAt: OffsetDateTime
        # onCreate() void
    }

    class Report {
        - id: Long
        - reporterId: Long
        - targetType: ReportTargetType
        - targetId: Long
        - problemType: ProblemType
        - description: String
        - status: ReportStatus
        - createdAt: OffsetDateTime
        - reviewedAt: OffsetDateTime
        - reviewedById: Long
        - version: Long
    }

    class ReportStatusMachine {
        <<utility>>
        + canTransition(from: ReportStatus, to: ReportStatus)$ boolean
        + isTerminal(status: ReportStatus)$ boolean
        + legalNextStates(from: ReportStatus)$ Set~ReportStatus~
    }

    class Ban {
        - id: Long
        - user: User
        - reason: String
        - source: BanSource
        - banCount: int
        - expiresAt: OffsetDateTime
        - liftedAt: OffsetDateTime
        - liftedByAdminId: Long
        - expiryNotified: boolean
        - createdAt: OffsetDateTime
        # onCreate() void
        + isActive(now: OffsetDateTime) boolean
    }

    class BotSignal {
        - id: Long
        - signalType: SignalType
        - user: User
        - ip: String
        - userAgent: String
        - emailHash: String
        - payloadHash: String
        - createdAt: OffsetDateTime
        # onCreate() void
    }

    class NotificationType {
        <<enumeration>>
        MATCH_FOUND
        REQUEST_RECEIVED
        REQUEST_ACCEPTED
        REQUEST_REJECTED
        REQUEST_SUBMITTED
        TASK_ASSIGNED
        TASK_SUBMITTED
        TASK_REVIEWED
        NEW_MESSAGE
        MEETING_REMINDER
        MEETING_PENDING_CONFIRMATION
        MEETING_CONFIRMED
        MEETING_DECLINED
        MEETING_AUTO_DECLINED
        MEETING_RESCHEDULE_REQUESTED
        MEETING_RESCHEDULE_APPROVED
        MEETING_RESCHEDULE_REJECTED
        MEETING_CANCELLED
        MILESTONE_CREATED
        MILESTONE_COMPLETED
        ACTION_ITEM_COMPLETED
        TASK_DEADLINE_REMINDER
        MILESTONE_REMINDER
        USER_BANNED
        BAN_LIFTED
        BAN_EXPIRED
        MENTORSHIP_CANCELLED
        MENTORSHIP_ENDED
        MENTORSHIP_EXTENDED
        MENTORSHIP_AUTO_COMPLETED
        FEED_LIKE
        FEED_COMMENT
        FEED_SHARE
        NEW_FOLLOWER
        REPORT_RECEIVED
    }

    class ReportStatus {
        <<enumeration>>
        OPEN
        UNDER_REVIEW
        RESOLVED
        DISMISSED
    }

    class ReportTargetType {
        <<enumeration>>
        POST
        MENTORSHIP
        USER
    }

    class ProblemType {
        <<enumeration>>
        INAPPROPRIATE_BEHAVIOR
        HARASSMENT
        SPAM
        MISLEADING_PROFILE
        OTHER
    }

    class BanSource {
        <<enumeration>>
        MENTEE_CANCELLATION
        ADMIN
        SYSTEM_SPAM
    }

    class SignalType {
        <<enumeration>>
        HONEYPOT
        TIMING_TOO_FAST
        FORM_TOKEN_INVALID
        FORM_TOKEN_EXPIRED
        EMAIL_LIMIT
        IP_BURST
    }

    Notification "0..*" --> "1" User : recipient
    Notification --> NotificationType
    UserNotificationPreferences "1" --> "1" User : user
    UserDevice "0..*" --> "1" User : user
    Ban "0..*" --> "1" User : user
    Ban --> BanSource
    BotSignal "0..*" --> "0..1" User : user
    BotSignal --> SignalType
    Report --> ReportStatus
    Report --> ReportTargetType
    Report --> ProblemType
    ReportStatusMachine ..> ReportStatus : guards

    note for Report "Polymorphic target: targetId carries no FK (POST/USER/MENTORSHIP).\nReporter, reviewer kept flat (no @ManyToOne) to keep list reads N+1-free."
    note for UserNotificationPreferences "isEnabledFor switch is exhaustive over NotificationType;\nsystem-mandated notices (bans, mentorship lifecycle) bypass opt-outs."
```

---

## Block 6 — Key Services

Architecturally significant service classes. Each lists its hand-written
public methods with full Java-style signatures (Java does not surface a
formal "throws" in this notation; checked-exception behaviour is documented
in the source). Cross-service collaborations are shown as associations;
service-to-repository wiring is summarised as associations to repository
group classes to keep the diagram readable.

```mermaid
classDiagram
    direction TB

    class AuthService {
        - userRepository: UserRepository
        - passwordEncoder: PasswordEncoder
        - jwtService: JwtService
        - verificationTokenRepository: VerificationTokenRepository
        - passwordResetTokenRepository: PasswordResetTokenRepository
        - emailService: EmailService
        - banService: BanService
        - clock: Clock
        + register(request: RegisterRequest) UserResponse
        + authenticate(request: LoginRequest) AuthResponse
        + verifyEmail(token: String) void
        + resendVerification(email: String) void
        + requestPasswordReset(email: String) void
        + resetPassword(token: String, newPassword: String) void
        + validateResetToken(token: String) void
    }

    class MentorshipRequestService {
        - mentorshipRequestRepository: MentorshipRequestRepository
        - menteeRepository: MenteeRepository
        - mentorRepository: MentorRepository
        - notificationEventPublisher: NotificationEventPublisher
        - banService: BanService
        - mentorshipCooldownPolicy: MentorshipCooldownPolicy
        + createRequest(menteeId: Long, dto: MentorshipRequestCreateRequest) MentorshipRequestResponse
        + getSentRequests(menteeId: Long, pageable: Pageable) Page~MentorshipRequestResponse~
        + getReceivedRequests(mentorId: Long, pageable: Pageable) Page~MentorshipRequestResponse~
        + cancelOwnPendingRequest(menteeId: Long, requestId: Long) void
    }

    class MentorshipService {
        - mentorshipRepository: MentorshipRepository
        - mentorshipRequestRepository: MentorshipRequestRepository
        - mentorshipAuditLogRepository: MentorshipAuditLogRepository
        - mentorshipCleanupService: MentorshipCleanupService
        - mentorshipCooldownPolicy: MentorshipCooldownPolicy
        - notificationEventPublisher: NotificationEventPublisher
        - banService: BanService
        - clock: Clock
        + acceptRequest(mentorId: Long, requestId: Long, dto: AcceptRequestRequest) MentorshipResponse
        + rejectRequest(mentorId: Long, requestId: Long) void
        + getActiveMentorships(userId: Long) List~MentorshipResponse~
        + getMentorshipsByStatus(userId: Long, statusFilter: String, requested: Pageable) Page~MentorshipResponse~
        + getMentorship(userId: Long, mentorshipId: Long) MentorshipResponse
        + setSharedGoal(userId: Long, mentorshipId: Long, dto: SharedGoalRequest) MentorshipResponse
        + cancelMentorship(actorUserId: Long, mentorshipId: Long, dto: CancelMentorshipRequest) MentorshipResponse
        + endMentorship(mentorUserId: Long, mentorshipId: Long, dto: EndMentorshipRequest) MentorshipResponse
        + extendMentorship(mentorUserId: Long, mentorshipId: Long, dto: ExtendMentorshipRequest) MentorshipResponse
        + deleteMentorshipData(actorUserId: Long, mentorshipId: Long) void
        + getAuditTrail(userId: Long, mentorshipId: Long) List~MentorshipAuditLogResponse~
    }

    class MatchingService {
        - menteeRepository: MenteeRepository
        - mentorRepository: MentorRepository
        - availabilitySlotRepository: AvailabilitySlotRepository
        - menteeAvailabilitySlotRepository: MenteeAvailabilitySlotRepository
        - scoringPipeline: MentorScoringPipeline
        - explanationService: MatchExplanationService
        - readOnlyTx: TransactionTemplate
        - rankingWindow: int
        + getTopMentors(menteeId: Long, keyword: String, pageable: Pageable) Page~MentorMatchResponse~
        + getTopMentors(menteeId: Long, keyword: String, maxDistanceKm: Double, pageable: Pageable) Page~MentorMatchResponse~
        + getTopMentors(menteeId: Long, keyword: String, maxDistanceKm: Double, availabilityDays: Set~DayOfWeek~, mentorshipDuration: Set~Integer~, expertiseKeywords: Set~String~, pageable: Pageable) Page~MentorMatchResponse~
        + getTopMentorsList(menteeId: Long, keyword: String) List~MentorMatchResponse~
        + getTopMentorsList(menteeId: Long, keyword: String, availabilityDays: Set~DayOfWeek~, mentorshipDuration: Set~Integer~, expertiseKeywords: Set~String~) List~MentorMatchResponse~
        + getCandidateMentees(mentorId: Long, keyword: String, pageable: Pageable) Page~MenteeCandidateResponse~
    }

    class MilestoneService {
        - milestoneRepository: MilestoneRepository
        - actionItemRepository: MilestoneActionItemRepository
        - mentorshipRepository: MentorshipRepository
        - userRepository: UserRepository
        - notificationEventPublisher: NotificationEventPublisher
        + createMilestone(mentorshipId: Long, mentorId: Long, request: MilestoneCreateRequest) MilestoneDetailResponse
        + listMilestones(mentorshipId: Long, userId: Long) List~MilestoneSummaryResponse~
        + getMilestone(id: Long, userId: Long) MilestoneDetailResponse
        + updateMilestone(id: Long, mentorId: Long, request: MilestoneUpdateRequest) MilestoneDetailResponse
        + deleteMilestone(id: Long, mentorId: Long) void
        + addActionItem(milestoneId: Long, mentorId: Long, request: MilestoneActionItemCreateRequest) MilestoneActionItemResponse
        + updateActionItem(id: Long, userId: Long, request: MilestoneActionItemUpdateRequest) MilestoneActionItemResponse
        + deleteActionItem(id: Long, mentorId: Long) void
    }

    class BanService {
        - banRepository: BanRepository
        - menteeRepository: MenteeRepository
        - userRepository: UserRepository
        - notificationEventPublisher: NotificationEventPublisher
        - properties: BanProperties
        - clock: Clock
        + isBanned(userId: Long) boolean
        + getActiveBan(userId: Long) Optional~Ban~
        + getActiveBanBySource(userId: Long, source: BanSource) Optional~Ban~
        + listBansForUser(userId: Long) List~Ban~
        + recordCancellation(menteeId: Long, reason: String) Optional~Ban~
        + imposeAdminBan(targetUserId: Long, adminId: Long, reason: String, durationHours: long) Ban
        + imposeSystemBan(targetUserId: Long, reason: String, durationHours: long) Ban
        + unbanUser(targetUserId: Long, adminId: Long) Ban
        + liftBan(banId: Long, adminId: Long) Ban
    }

    class FeedReadService {
        - feedPostRepository: FeedPostRepository
        - userRepository: UserRepository
        - followRepository: FollowRepository
        - hashtagNormalizer: HashtagNormalizer
        - feedRanker: FeedRanker
        - feedInteractionService: FeedInteractionService
        - forYouPipeline: Optional~ForYouScoringPipeline~
        - feedPostMapper: FeedPostMapper
        - keywordMuteService: UserKeywordMuteService
        - candidateWindow: int
        + forYouFeed(viewerId: Long, pageable: Pageable) Page~FeedPostListItem~
        + followingFeed(viewerId: Long, pageable: Pageable) Page~FeedPostListItem~
        + postsByAuthor(authorId: Long, viewerId: Long, pageable: Pageable) Page~FeedPostListItem~
        + search(keyword: String, hashtag: String, since: OffsetDateTime, until: OffsetDateTime, lang: String, viewerId: Long, pageable: Pageable) Page~FeedPostListItem~
    }

    class FeedInteractionService {
        - feedPostRepository: FeedPostRepository
        - likeRepository: FeedPostLikeRepository
        - bookmarkRepository: FeedPostBookmarkRepository
        - shareRepository: FeedPostShareRepository
        - commentRepository: FeedPostCommentRepository
        - commentLikeRepository: FeedPostCommentLikeRepository
        - userRepository: UserRepository
        - feedPostMapper: FeedPostMapper
        - notificationEventPublisher: NotificationEventPublisher
        - eventPublisher: ApplicationEventPublisher
        - repostIdempotencyWindow: Duration
        + toggleLike(postId: Long, userId: Long) FeedPostInteractionState
        + toggleBookmark(postId: Long, userId: Long) FeedPostInteractionState
        + listBookmarks(userId: Long, pageable: Pageable) Page~FeedPostListItem~
        + batchCounts(postIds: Collection~Long~) Map~Long, PostCounts~
        + recordShare(postId: Long, sharerId: Long) FeedPostInteractionState
        + recordRepost(postId: Long, sharerId: Long, body: String, idempotencyKey: String) FeedPostInteractionState
        + addComment(postId: Long, authorId: Long, body: String) FeedCommentResponse
        + listComments(postId: Long, viewerId: Long, pageable: Pageable) Page~FeedCommentResponse~
        + editComment(commentId: Long, requesterId: Long, body: String) FeedCommentResponse
        + deleteComment(commentId: Long, requesterId: Long) void
        + getComment(commentId: Long, viewerId: Long) FeedCommentResponse
        + toggleCommentLike(commentId: Long, userId: Long) FeedCommentResponse
        + getInteractionState(postId: Long, viewerId: Long) FeedPostInteractionState
        + interactionState(postId: Long, viewerId: Long) FeedPostInteractionState
    }

    class FollowRecommendationService {
        - userRepository: UserRepository
        - followRepository: FollowRepository
        - ranker: FollowRanker
        - clock: Clock
        - props: FollowRecommendationProperties
        - engagementService: EngagementStatsService
        - viewerInteractionRepository: ViewerInteractionRepository
        - popularityCache: PopularityByMajorCache
        - mmr: MmrReranker
        - pprServiceProvider: ObjectProvider~PersonalizedPageRankService~
        - semanticServiceProvider: ObjectProvider~SemanticSimilarityService~
        - rankingWindow: int
        + recommend(viewerId: Long, pageable: Pageable) Page~FollowRecommendationResponse~
    }

    class NotificationEventPublisher {
        - applicationEventPublisher: ApplicationEventPublisher
        + publishRequestAccepted(recipientId: Long, mentorFirstName: String) void
        + publishRequestReceived(recipientId: Long, menteeFirstName: String) void
        + publishRequestRejected(recipientId: Long, mentorFirstName: String) void
        + publishRequestSubmitted(recipientId: Long, mentorFirstName: String) void
        + publishMatchFound(recipientId: Long, counterpartName: String) void
        + publishNewMessage(recipientId: Long, senderName: String) void
        + publishMeetingReminder(recipientId: Long, reminderText: String) void
        + publishTaskAssigned(menteeId: Long, taskTitle: String) void
        + publishTaskSubmitted(mentorId: Long, menteeName: String, taskTitle: String) void
        + publishTaskReviewed(menteeId: Long, taskTitle: String, needsRevision: boolean) void
        + publishMeetingPendingConfirmation(recipientId: Long, mentorName: String) void
        + publishMeetingConfirmed(recipientId: Long, menteeName: String) void
        + publishMeetingDeclined(recipientId: Long, menteeName: String) void
        + publishMeetingAutoDeclined(recipientId: Long, menteeName: String) void
        + publishMeetingRescheduleRequested(recipientId: Long, requesterName: String) void
        + publishMeetingRescheduleApproved(recipientId: Long, approverName: String) void
        + publishMeetingRescheduleRejected(recipientId: Long, approverName: String) void
        + publishMeetingCancelled(recipientId: Long, mentorName: String) void
        + publishMilestoneCreated(menteeId: Long, milestoneTitle: String) void
        + publishMilestoneCompleted(userId: Long, milestoneTitle: String, isMentor: boolean) void
        + publishActionItemCompleted(mentorId: Long, menteeName: String, itemText: String) void
        + publishUserBanned(recipientId: Long, expiresAt: OffsetDateTime, reason: String, banCount: int) void
        + publishBanLifted(recipientId: Long) void
        + publishBanExpired(recipientId: Long) void
        + publishMentorshipCancelled(recipientId: Long, otherFirstName: String, reason: String) void
        + publishMentorshipEnded(recipientId: Long, mentorFirstName: String, reason: String) void
        + publishMentorshipExtended(recipientId: Long, mentorFirstName: String, newEndDate: OffsetDateTime, reason: String) void
        + publishMentorshipAutoCompleted(recipientId: Long, counterpartFirstName: String) void
        + publishFeedLike(recipientId: Long, actorFirstName: String, postId: Long) void
        + publishFeedComment(recipientId: Long, actorFirstName: String, postId: Long) void
        + publishFeedShare(recipientId: Long, actorFirstName: String, postId: Long) void
        + publishNewFollower(recipientId: Long, followerFirstName: String, followerId: Long) void
        + publishReportReceived(adminId: Long, reportId: Long, targetType: ReportTargetType, problemType: ProblemType) void
        + publish(recipientId: Long, type: NotificationType, title: String, body: String) void
        + publish(event: NotificationCreatedEvent) void
    }

    AuthService --> UserRepository
    AuthService --> VerificationTokenRepository
    AuthService --> PasswordResetTokenRepository
    AuthService --> BanService
    AuthService --> JwtService
    AuthService --> EmailService

    MentorshipRequestService --> MentorshipRequestRepository
    MentorshipRequestService --> MenteeRepository
    MentorshipRequestService --> MentorRepository
    MentorshipRequestService --> BanService
    MentorshipRequestService --> NotificationEventPublisher
    MentorshipRequestService --> MentorshipCooldownPolicy

    MentorshipService --> MentorshipRepository
    MentorshipService --> MentorshipRequestRepository
    MentorshipService --> MentorshipAuditLogRepository
    MentorshipService --> MentorshipCleanupService
    MentorshipService --> MentorshipCooldownPolicy
    MentorshipService --> BanService
    MentorshipService --> NotificationEventPublisher

    MatchingService --> MenteeRepository
    MatchingService --> MentorRepository
    MatchingService --> AvailabilitySlotRepository
    MatchingService --> MenteeAvailabilitySlotRepository

    MilestoneService --> MilestoneRepository
    MilestoneService --> MilestoneActionItemRepository
    MilestoneService --> MentorshipRepository
    MilestoneService --> UserRepository
    MilestoneService --> NotificationEventPublisher

    BanService --> BanRepository
    BanService --> MenteeRepository
    BanService --> UserRepository
    BanService --> NotificationEventPublisher

    FeedReadService --> FeedPostRepository
    FeedReadService --> UserRepository
    FeedReadService --> FollowRepository
    FeedReadService --> FeedInteractionService

    FeedInteractionService --> FeedPostRepository
    FeedInteractionService --> FeedPostLikeRepository
    FeedInteractionService --> FeedPostBookmarkRepository
    FeedInteractionService --> FeedPostShareRepository
    FeedInteractionService --> FeedPostCommentRepository
    FeedInteractionService --> FeedPostCommentLikeRepository
    FeedInteractionService --> UserRepository
    FeedInteractionService --> NotificationEventPublisher

    FollowRecommendationService --> UserRepository
    FollowRecommendationService --> FollowRepository

    note for MatchingService "Three overloads of getTopMentors and two of getTopMentorsList exist;\nthe most general one is shown above (full filter set: distance, availability,\nduration, expertise)."
    note for NotificationEventPublisher "Stateless fan-out: each publishX method emits a NotificationCreatedEvent\non Spring's ApplicationEventPublisher. Listeners persist a Notification row\nand fan out to push via FcmPushDeliveryService."
```
