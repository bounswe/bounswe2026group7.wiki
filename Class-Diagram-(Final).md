# Class Diagram — Final Milestone

The final-milestone domain model is split into six UML class-diagram blocks, one per bounded context, so each block stays readable. All ~56 JPA entities, 8 embeddables, 14 enums, and 1 Neo4j projection node are covered.

Every method signature carries a full parameter list and return type (`+ name(p1: T1, p2: T2) ReturnType`). Relationship arrows follow standard UML notation: inheritance `<|--`, composition `*--` (owner controls lifecycle, FK CASCADE), aggregation `o--`, association `-->` (navigable) or `--` (DB-only relationship without a Java back-reference). Multiplicities (`"1"`, `"0..*"`, `"1..*"`, `"0..1"`) are shown on both ends of every association.

## Block 1 — Identity & Profile

User hierarchy (JPA `JOINED` inheritance), profile-side embeddables, the taxonomy helper, the Neo4j projection node used by the follow-recommendation graph, and the password / verification token rows that the auth surface issues.

![Class Diagram — Identity & Profile](images/final-milestone/class-1-identity-puml.png)

## Block 2 — Mentorship Lifecycle

Request → active mentorship → milestones + action items + tasks + submissions + meetings (with reschedule requests + action items + reminders) + audit log + post-termination ratings. Status enums on every state-bearing row.

![Class Diagram — Mentorship Lifecycle](images/final-milestone/class-2-mentorship-puml.png)

## Block 3 — Social Feed

Feed posts, hashtags, edit history, comments + comment likes, likes / bookmarks / shares, follow graph (with the Postgres-outbox `FailedGraphSync` for Neo4j re-sync), keyword mutes, viewer-specific Beta posteriors driving the For-You ranker.

![Class Diagram — Social Feed](images/final-milestone/class-3-feed-puml.png)

## Block 4 — Messaging & Attachments

Polymorphic conversations (mentorship pair / mentor-pair / admin-direct / admin-broadcast) with participants and messages. Attachments are a single table backing both feed-post images and chat file shares.

![Class Diagram — Messaging & Attachments](images/final-milestone/class-4-messaging-puml.png)

## Block 5 — Notifications & Moderation

In-app notification rows, per-user notification preferences, push-device registration, the polymorphic Report entity + state machine, the Ban table backing both auto-ban (cancellation threshold) and admin-imposed bans, and the bot-signal table used by `SpamDetectionService`.

![Class Diagram — Notifications & Moderation](images/final-milestone/class-5-notifications-puml.png)

## Block 6 — Key Services

The ten most architecturally significant service classes with their primary public method signatures. Cross-service dependencies (dashed arrows) cover the notification-publisher fanout, ban-gate guards, and the matching-service preconditions.

![Class Diagram — Key Services](images/final-milestone/class-6-services-puml.png)

## Source

PlantUML sources for all six blocks: `sources/final-milestone-diagrams/class-1-identity.puml` through `class-6-services.puml` (this wiki). A single-file Mermaid alternative carrying the same six blocks: `sources/final-milestone-diagrams/class-diagram.md`.
