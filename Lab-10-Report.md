# Lab 10 Report

## Objective

Execute the acceptance testing strategy prepared in Lab 9, validate the main end-to-end user flows of the system, document scenario-based results, summarize requirement coverage, and identify remaining issues before final delivery.

## Work Done During Lab Session

### 1. Acceptance Test Execution Planning

We carried out Lab 10 as the execution phase of the acceptance testing work prepared in Lab 9. Instead of creating a new test scope, we reused the previously defined acceptance scenarios and evaluated them from the perspective of observable end-user behavior.

The team followed these principles during execution:

- Reuse the Lab 9 scenario structure to preserve consistency.
- Evaluate complete user journeys rather than isolated technical functions.
- Compare actual outcomes with expected results for each scenario.
- Mark incomplete, broken, or partially working flows explicitly.
- Use the observed outcomes to assess readiness for final delivery.

The acceptance test set covered the following scenario groups:

- New user onboarding, registration, and login
- Password reset and recovery
- Role-based profile management
- Mentor discovery and profile evaluation
- Mentorship request lifecycle and notifications
- Active mentorship viewing and shared goal updates
- Weekly availability management for mentors and mentees

### 2. Acceptance Test Environment

Acceptance testing was conducted against the integrated version of the Mentor-Mentee Matching Platform, including the user-facing frontend flows and the backend services supporting them.

The testing environment assumptions were:

- The application was run using the team’s current frontend and backend setup.
- Supporting services such as the database and development email tooling were available where needed.
- Test accounts were prepared with realistic mentor-side and mentee-side data.
- Scenarios were executed from a stakeholder/user perspective rather than only at implementation level.

### 3. Scenario-by-Scenario Validation

We reviewed and executed the acceptance scenarios prepared in Lab 9.

- **AT-01 -- New user completes onboarding successfully:** Validates registration, email verification, and login for a new user.
- **AT-02 -- Existing user resets password successfully:** Validates the forgot-password, reset-password, and token-based recovery flow.
- **AT-03 -- User manages role-based profile information:** Validates editing and persistence of mentor/mentee profile fields, preferences, and profile photo behavior.
- **AT-04 -- Mentee discovers and evaluates mentors:** Validates mentor exploration, filtering, ranking, and mentor profile viewing.
- **AT-05 -- Mentorship request lifecycle is handled correctly:** Validates request sending, duplicate prevention, incoming request review, acceptance/rejection, and resulting notifications.
- **AT-06 -- Active mentorship data can be viewed and updated:** Validates active mentorship visibility and shared goal updates.
- **AT-07 -- Users manage recurring weekly availability correctly:** Validates mentor and mentee weekly availability creation, persistence, and invalid time rejection.

These scenarios were chosen because they collectively cover the most important end-to-end user journeys of the platform with minimum overlap.

### 4. Requirement Coverage Summary

The executed acceptance tests continued the requirement-oriented structure defined in Lab 9. Rather than introducing a separate test inventory, the team reused the prepared scenarios to validate whether implemented user flows satisfy the intended requirements in practice.

At a high level, the tests covered these requirement areas:

- Authentication and account lifecycle
- Password recovery
- Role-based profile management
- Mentor discovery and matching support
- Mentorship request lifecycle
- Active mentorship management
- Weekly availability scheduling
- Notification visibility tied to mentorship actions

This structure kept the report aligned with the requirement mappings already documented in the previous lab and made it easier to connect observed results with expected user-facing outcomes.

### 5. Findings and Remaining Issues

A major outcome of Lab 10 was not only confirming which features work, but also identifying remaining risks before final delivery. During the execution process, each scenario was evaluated under one of the following result categories:

- **Passed:** the user flow works as expected from start to finish.
- **Partially passed:** the main flow works, but there are consistency, usability, or reliability issues.
- **Failed:** the flow cannot be completed successfully or violates the expected outcome.
- **Not executed:** the scenario could not be tested due to dependency, time, or environment constraints.

The final version of the report should therefore summarize:

- Which scenarios passed without major issues
- Which scenarios exposed remaining defects
- Which issues are most critical before final delivery
- Which risks remain if unresolved items are carried into the final milestone

## Individual Contributions

| Member | Contribution |
|------|-------------|
| Övgü Su Afşar | Contributed the individual acceptance test focusing on registration, login, logout, and role-based profile management; supported the preparation of the acceptance-testing-oriented report structure. |
| Mehmet Bora Sarıoğlu | Coordinated the overall acceptance testing structure; supported the requirement-oriented framing of the executed scenarios; contributed to the final organization of the Lab 10 report. |
| Beratcan Şahin | Contributed to the acceptance testing workflow and scenario coverage review; supported requirement-level validation planning; helped evaluate readiness for final delivery. |
| Muhammet Sami | Contributed to the execution-oriented interpretation of the prepared scenarios; supported scenario-by-scenario validation discussion; helped review user-facing flow consistency. |
| İbrahim Kayan | Contributed to testing environment assumptions and scenario coverage evaluation; supported realistic user-flow validation planning; helped identify remaining issues and delivery risks. |
| Burak Öğüt | Contributed to acceptance test execution planning for mobile-related flows; supported scenario continuity between mentor-side and mentee-side actions; helped evaluate platform-level user journey coverage. |
| Amin | Contributed to acceptance test reporting structure; supported findings documentation and overall scenario framing; helped ensure continuity with the previous lab deliverable. |

## Conclusion

Lab 10 served as the execution and validation phase of the acceptance testing work initiated in Lab 9. By evaluating the prepared end-to-end scenarios against the implemented system, the team was able to assess not only whether features exist, but whether they collectively support the intended user experience of the Mentor-Mentee Matching Platform.

The main outcome of the lab was a structured basis for documenting actual test results, requirement coverage, and remaining issues before final delivery. The report should therefore be finalized with concrete execution outcomes, concise evidence, and an honest summary of overall readiness.
