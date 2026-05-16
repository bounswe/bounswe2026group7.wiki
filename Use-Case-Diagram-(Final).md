# Use Case Diagram — Final Milestone

Comprehensive UML use case diagram for the MyMentorNet platform at the `final-milestone` tag. Verified one-by-one against every controller under `backend/src/main/java/com/group7/backend/controller/` and every scheduled job under `backend/src/main/java/com/group7/backend/scheduler/`.

**Actors:** Guest, User (authenticated), Mentee, Mentor, Admin, System / Scheduler. Mentee, Mentor, and Admin are all `User` specialisations.

![Use Case Diagram — Final Milestone](images/final-milestone/use-case-puml.png)

## How to read this diagram

- **Stick-figure actors** in the corners — the external roles that initiate use cases.
- **Ovals** — use cases (system features), grouped into packages by feature area.
- **`<<include>>`** dashed-arrow edges — a use case that *always* runs as part of another (e.g. `Create feed post <<include>> Upload attachment` when the post carries an image).
- **`<<extend>>`** dashed-arrow edges — a use case that runs only when a condition is met (e.g. `Impose auto-ban <<extend>> Cancel own pending request` — the ban only fires when the cancellation counter crosses the threshold).
- **Inheritance triangles** — between actors (`Mentee → User`, `Mentor → User`, `Admin → User`).

## Coverage notes

The diagram captures the entire deployed REST surface (129 paths, 156 operations — see live OpenAPI at https://mymentornet.org/v3/api-docs) plus the scheduler-driven system actor. Two intentional omissions:

- **No `logout` use case** — JWT auth is stateless; the client simply drops the token (`AuthContext.logout` in `frontend/src/context/AuthContext.jsx`). There is nothing on the server to invalidate before natural expiry, so a `/api/auth/logout` endpoint would be no-op work.
- **No `change-password` use case** — password mutation today goes through the forgot-password → emailed reset-token → reset-password chain. A first-party "change password while authenticated" surface is not implemented and is therefore intentionally absent.

## Source

PlantUML source: [`sources/final-milestone-diagrams/use-case-diagram.puml`](https://github.com/bounswe/bounswe2026group7/wiki/sources/final-milestone-diagrams/use-case-diagram.puml) (this wiki). A Mermaid alternative carrying the same use cases is also committed at [`sources/final-milestone-diagrams/use-case-diagram.md`](https://github.com/bounswe/bounswe2026group7/wiki/sources/final-milestone-diagrams/use-case-diagram.md).
