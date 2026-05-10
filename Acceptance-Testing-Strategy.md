# Acceptance Testing Strategy

> Originally documented in [Lab 9 Report](./Lab-9-Report). Extracted here so the strategy is discoverable from the sidebar.

## 1) How we structure our acceptance tests

- We structure our acceptance tests around specific user journeys (e.g., "Mentee registers → verifies email → logs in") and categorize them based on system roles (Mentee, Mentor, Admin).
- Following the structured test document format introduced in the lectures, each test includes specific fields such as a unique Test Case ID, Test Title, Pre-conditions, sequential Test Steps, Test Data, and Expected Results.
- To ensure complete traceability, every test case is directly linked to a specific requirement ID or user story.
- For every critical workflow, we design at least one "happy path" (normal operation) and 1–2 high-risk negative scenarios. We utilize extreme or invalid data (e.g., full mentor capacity, unauthorized access attempts, invalid tokens) to expose potential defects.
- We implement a seed or reset mechanism for test data isolation to ensure each test runs in a clean, predictable state.

## 2) Acceptance testing strategy

- Our core strategy relies on **requirements-based black-box testing**, focusing on validating the system's functionality and performance from the user's perspective without needing to know the internal code structure.
- We utilize **Playwright** for automated End-to-End (E2E) testing to verify realistic user flows within actual browser environments.
- System testing is executed in an integrated environment (frontend combined with backend, such as local Docker or a staging server) to ensure all components interact correctly and transfer the right data across interfaces.
- We prioritize critical workflows, business rules enforcement, and user-visible feedback mechanisms.
- Our coverage goal is **90–95% for critical paths**. The primary success condition is that all critical flows pass seamlessly without yielding any significant UX degradation or regressions in previously working code.

## 3) Acceptance criteria — building "the right thing"

- **Core Goal Completion** — Users must be able to successfully complete their primary objectives: registration, verification, login, mentor/mentee discovery, sending/answering requests, messaging, and receiving notifications.
- **Business Rule Enforcement** — The system must strictly apply and handle all defined business constraints, such as mentor capacity limits, role-based access restrictions, and accurate request status transitions.
- **Clear User Feedback** — The system must provide clear, understandable, and consistent user feedback (success or failure messages) for all inputs, particularly for borderline or incorrect input attempts.
- **State Persistence and Integrity** — System data must be persistent and accurate; the correct data must be displayed consistently across page reloads and different user sessions without data corruption.
- **Zero Critical Regression** — New updates or features must not break previously accepted and working workflows, which we verify continuously.
- **Stakeholder Meetings** — We conduct meetings with stakeholders to demonstrate the implemented features, gather direct feedback, and verify whether the delivered system truly aligns with their initial expectations and desired goals.

---

See also:
- [Acceptance Tests](./Acceptance-Tests) — the seven concrete test cases (AT-01 through AT-07)
- [Test Data Strategy](./Test-Data-Strategy) — how we generate and validate the data the tests run against
- [Test Plan & Coverage Wiki Page](./Test-Plan-&-Coverage-Wiki-Page) — MVP-era test plan and coverage targets
