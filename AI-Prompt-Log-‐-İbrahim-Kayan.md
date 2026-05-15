
# AI Prompt Log - İbrahim Kayan

This page documents my use of AI tools during the final milestone period. The log is curated from exported Antigravity conversations, local VSCode Codex task history, GitHub Copilot / VSCode Chat session history, and project work performed on GitHub.

I used AI tools for planning, review, debugging, documentation, and command support. I did not use AI outputs blindly. Implementation decisions, code changes, PR reviews, and test results were checked manually against the repository, requirements, GitHub issues, teammate feedback, and CI results.

## Tool Summary

### Antigravity

I used Antigravity with my Google Pro account mainly for backend implementation planning, backend PR review support, Docker/Maven test debugging, and issue investigation.

Models used:
- Gemini 3.1 Pro
- Claude 4.6 Sonnet
- Claude 4.6 Opus

Main uses:
- Planning and reviewing meeting scheduling work.
- Investigating backend waiting issues.
- Running and interpreting backend tests.
- Supporting backend PR review and merge decisions.

### VSCode Codex

I used VSCode Codex for longer backend collaboration sessions. Local Codex task history contained these main sessions:
- `Review backend PRs`
- `Run backend tests in Docker`
- `Investigate registration login`

Main uses:
- Backend PR review workflow.
- Docker-based backend testing.
- Debugging local and CI test issues.
- Investigating backend/frontend integration reports.
- Creating backend issues, PR descriptions, and review comments.
- Final milestone documentation planning.

### GitHub Copilot / VSCode Chat

I also used GitHub Copilot / VSCode Chat through my student/pro account for smaller support tasks. Full transcript export was not available from the UI, so this section records the visible session titles and summarized usage.

Observed sessions:
- `Review backend PRs`
- `Run backend tests in Docker`
- `Investigate registration login`
- `Yardımcı ol! GitHub'dan proje çekme`
- `Command sorunları hakkında yardım`

Main uses:
- Command-line help.
- Git/GitHub workflow support.
- Backend PR review support.
- Docker test command support.

## Antigravity Prompt Log

### Meeting Scheduling Implementation and Review

Tool: Antigravity  
Models: Gemini 3.1 Pro, Claude 4.6 Sonnet/Opus  
Related work: Meeting scheduling backend, issues `#131` and `#246`, PR `#352`

Representative prompts:
```text
I need to implement meeting scheduling features according to the backend issue and current project structure. Please inspect the codebase, requirements, and related issue, then suggest a consistent backend implementation plan.
```

```text
Please review whether the meeting scheduling implementation is compatible with the existing architecture, requirements, standards, and backend patterns.
```

```text
We need to check the related requirements and standards before implementation. Please inspect the requirements page and current backend structure, then tell me what the correct backend scope should be.
```

```text
I prefer to implement this in a way consistent with the existing project. Please check current controller, service, repository, DTO, migration, and notification patterns before suggesting changes.
```

```text
Can you inspect whether we need a scheduler for meeting reminders, and how it should interact with notifications?
```

```text
Please identify missing tests for the meeting scheduling feature and suggest focused tests before opening the PR.
```

```text
I want to run backend tests in Docker and understand whether the failures are related to my implementation or the local environment.
```

```text
The test output shows Flyway/database-related errors. Can you help me understand whether this is a real code problem or local database state problem?
```

Summary of AI assistance:
- Helped inspect the existing backend structure.
- Helped plan meeting entities, DTOs, service logic, scheduler behavior, and notifications.
- Helped reason about Docker/Maven test execution.
- Helped identify meaningful test coverage for meeting service and scheduler behavior.
- Helped interpret test failures and distinguish implementation problems from environment/database-state problems.

Verification:
- I manually inspected the generated plan against the backend structure.
- I reviewed code changes before committing.
- I ran backend tests and checked GitHub CI before merge.

### Backend Waiting Issues and Reminder Notifications

Tool: Antigravity  
Models: Gemini 3.1 Pro, Claude 4.6 Sonnet/Opus  
Related work: Task/milestone reminder notifications, issue `#285`, PR `#404`

Representative prompts:
```text
We need to resolve backend waiting issues related to task and milestone reminders. Please inspect the current notification, task, milestone, and scheduler structure and propose a safe implementation.
```

```text
Do not directly change the code before we clarify the design. I want to understand the correct approach first.
```

```text
How should we prevent duplicate reminder notifications, and how should this fit the current project structure?
```

```text
Please inspect current notification event publishing logic and tell me whether reminder notifications should reuse it or use a separate path.
```

```text
What entities or tables are needed to prevent duplicate reminder notifications for tasks and milestones?
```

```text
Can you check whether reminder windows should include past overdue items, future items, or only a specific time window?
```

```text
Please suggest tests for reminder deduplication, notification preferences, and reminder payload metadata.
```

```text
Before implementation, tell me the risks of this scheduler design, especially duplicate sends, transaction boundaries, and performance.
```

Summary of AI assistance:
- Helped evaluate reminder scheduling design.
- Helped compare possible deduplication approaches.
- Helped decide on dedicated sent-reminder tracking.
- Helped reason about future-time windows, notification payload metadata, and scheduler transaction boundaries.
- Helped identify focused tests for reminder behavior.

Verification:
- I corrected the AI when it moved too quickly toward implementation.
- Final implementation decisions were checked manually against project structure.
- Tests and CI were used to validate the behavior.

### Backend Test Execution and Debugging

Tool: Antigravity  
Models: Gemini 3.1 Pro, Claude 4.6 Sonnet/Opus  
Related work: Full backend regression tests and Docker/Maven workflow

Representative prompts:
```text
I want to run full backend tests on Docker. What is the correct command for this project?
```

```text
The command seems to start the backend server instead of running tests. What is happening?
```

```text
Please explain why `docker compose run backend mvn verify` is not actually running tests in this project.
```

```text
Can you give me a correct Docker command that uses a Maven image and mounts the backend folder?
```

```text
The backend tests fail because they cannot connect to localhost:5433. What does this mean inside the Docker container?
```

```text
The tests failed with database connection or Testcontainers errors. Can you help me understand whether this is a code problem or environment problem?
```

```text
The test output says it cannot fetch `postgres:16-alpine`. I already pulled the image manually. Why can this still fail?
```

```text
I accidentally ran the command from the wrong folder and Maven says there is no POM. What is the correct working directory and volume mount?
```

Summary of AI assistance:
- Helped identify that running the backend service container was not the same as running Maven tests.
- Helped switch to a Maven Docker image for test execution.
- Helped debug PostgreSQL/Testcontainers-related local failures.
- Helped form repeatable test commands.
- Helped separate local Docker/Testcontainers problems from actual backend regressions.

Verification:
- I reran the commands locally.
- I compared local failures with GitHub CI results.
- I treated environment-only failures separately from actual code failures.

### Backend PR Review Support

Tool: Antigravity  
Models: Gemini 3.1 Pro, Claude 4.6 Sonnet/Opus  
Related work: Backend PR review and merge support

Representative prompts:
```text
I need to review two backend PRs and merge them if there is no problem. Please inspect the changes carefully and focus on backend correctness, tests, and compatibility with current dev.
```

```text
Please compare the PR branch with dev, inspect backend changes, and tell me if there are any risks before merge.
```

```text
Give me a review comment in Markdown format after checking the implementation and test status.
```

```text
If tests are green, is this PR ready to merge? Please consider business logic, project requirements, current structure, compatibility, and consistency.
```

```text
The GitHub checks passed but local tests had some environment-related failures. Should I treat this as a PR blocker?
```

Summary of AI assistance:
- Helped structure backend review steps.
- Helped identify what tests should be run for a PR.
- Helped prepare concise review/approval comments.
- Helped distinguish PR-related issues from unrelated dev-branch or environment issues.

Verification:
- PRs were reviewed manually on GitHub.
- I checked GitHub checks before merging.
- I ran local focused or full backend tests when needed.

## VSCode Codex Prompt Log (Mainly ChatGPT 5.3 Codex, Sometimes GPT 5.5 )

### Backend PR Review Workflow

Tool: VSCode Codex  
Related local session: `Review backend PRs`  
Related work: Backend PR review, PR `#441` and later backend PRs

Representative prompts:
```text
Hi, I am currently working on a project. My friends requested me to review some PRs on backend side. I will give you necessary info and links if you need. I am now on dev branch and it is up to date.
```

```text
This is first PR to review. Other useful links: requirements, standards, backend issues and PRs. I prefer to pull the branch from GitHub, examine the branch, fix if needed, run backend tests with Docker, and then merge if all are green.
```

```text
Can we review and merge that PR?
```

```text
We should review another PR, not this one. I will send the link when it is ready.
```

```text
The PR has merge conflicts and E2E errors. Let's examine the PR, but wait for my teammate to fix conflicts before merge.
```

```text
Now the E2E test passes and merge conflicts are solved. Let's review the PR properly and determine whether to merge.
```

```text
Is it really ready to merge? Did you check all necessary things carefully? Or should we run tests on the PR branch to be sure?
```

```text
Assuming tests are green, give me a review comment to add to the PR page.
```

Summary of AI assistance:
- Helped establish a backend review workflow.
- Helped fetch and inspect PR branches locally.
- Helped compare PR branches with `dev`.
- Helped prepare review findings and comments.
- Helped decide when to wait for teammate fixes instead of merging immediately.

Verification:
- I checked the actual PRs on GitHub.
- I waited for CI checks and teammate responses before merge decisions.

### Running Backend Tests in Docker

Tool: VSCode Codex  
Related local session: `Run backend tests in Docker`

Representative prompts:
```text
First I want to start with running backend tests on my terminal to be sure we are safe to start, and dev is okay before starting review. I run tests on Docker normally.
```

```text
Is it normal, seeming any problem?
```

```text
You are actually running the backend server, not the tests. This is why it never finishes.
```

```text
Now the tests failed with many ApplicationContext errors. What is the problem?
```

```text
The tests are green now. By now, our test strategy is okay?
```

```text
Give me the full backend test command to run on my terminal.
```

```text
The command failed because Maven is not installed. What should I do?
```

```text
The command failed because there is no POM in `/app`. What is the correct command and directory?
```

```text
Are you kidding me, what is the problem? The tests still fail with Testcontainers image fetch errors.
```

```text
If you say this is not a code problem, let's continue and not waste time.
```

Summary of AI assistance:
- Helped correct the initial mistaken Docker command.
- Helped construct Maven-container-based test commands.
- Helped interpret backend test outputs.
- Helped identify when failures were caused by local environment, Docker, Testcontainers, or wrong working directory.

Verification:
- I reran tests locally multiple times.
- I checked successful outputs such as `BUILD SUCCESS`.
- I compared local status with GitHub CI status.

### End/Cancel Mentorship and Timeline Preservation

Tool: VSCode Codex  
Related local session: `Run backend tests in Docker`  
Related work: Issue `#478`, PR `#491`

Representative prompts:
```text
When user clicks to end mentorship button it works, but we want to trace the progress. For example, consider a 6 month mentorship ended at 5th month. We want to track which actions have been taken, milestones, meetings, tasks, in the progress timeline.
```

```text
For mentorships that end normally, or are cancelled/ended before end time, there should be a progress timeline. Timeline should include start-end date, milestones, tasks, meetings etc.
```

```text
We have a button like "delete mentorship data" that deletes data. Are we also okay with that?
```

```text
We are already here to modify backend. If what we talked about this end/cancel mentorship issue is clear, let's prepare a complete issue body and title.
```

```text
Did you validate from our code and project structure that cleanup currently deletes meetings, tasks, milestones and related children?
```

```text
If tests are green, are we exactly okay considering the issue, business logic, requirements, standards, current structure, compatibility and consistency?
```

```text
Only normal residual risk remains: frontend integration expectations. What can we do or need to do?
```

Summary of AI assistance:
- Helped inspect current mentorship termination and cleanup behavior.
- Helped clarify that progress/timeline data should be preserved after end/cancel/auto-completion.
- Helped prepare issue `#478`.
- Helped implement backend changes preserving timeline data and adding explicit cleanup endpoint.
- Helped prepare PR body and frontend integration notes.

Verification:
- I ran the full backend test suite.
- GitHub checks passed.
- The PR was reviewed and merged.

### Author-Based Feed Posts Endpoint

Tool: VSCode Codex  
Related local session: `Run backend tests in Docker`  
Related work: Issue `#471`, PR `#474`

Representative prompts:
```text
author id ye göre postları listelicek, endpoint var mı
```

```text
Can we do this easily? And to do this which action should we do? Opening new issue, or new PR?
```

```text
Before opening issue, here is more detailed reason for the new endpoint. Please give me issue body and title.
```

```text
Is `GET /api/feed/users/{authorId}/posts?page=0&size=20` okay?
```

```text
According to issue content, project requirements and standards, and current project structure, proceed consistently and compatibly.
```

```text
I want now to run full backend tests on terminal. Give me commands.
```

```text
Tests are green, so I go to open PR and wait for review. Give me a sentence about test result to add PR body.
```

Summary of AI assistance:
- Helped investigate whether author-based post listing already existed.
- Helped prepare issue `#471`.
- Helped implement a consistent backend endpoint for listing posts by author.
- Helped prepare PR body and test statement.

Verification:
- I ran full backend tests.
- GitHub checks passed.
- The PR was reviewed and merged.

### Backend/Frontend Integration Reports

Tool: VSCode Codex  
Related local session: `Run backend tests in Docker`

Representative prompts:
```text
Frontend says: "Change request endpointi görünmüyor". What is this related to, where should we investigate?
```

```text
PATCH /api/mentorships/{id}/end flow is failing with 409 Conflict. We must investigate the problem.
```

```text
Both mentor and mentee can end the mentorship, is our code suitable for that?
```

```text
Give me the last feedback to say to frontend team now.
```

```text
Front team says there is a problem related to backend: "change availability" or "change request endpoint missing". What is the problem really?
```

Summary of AI assistance:
- Helped inspect whether reported issues were backend API gaps, frontend usage problems, or expected race behavior.
- Helped prepare clear feedback for frontend/mobile team.
- Helped distinguish backend bugs from client-side stale-cache/double-request behavior.

Verification:
- I checked backend logic and tests.
- I shared clarified feedback with teammates.
- No backend change was made when investigation showed client-side handling was needed.

### Registration/Login Investigation

Tool: VSCode Codex  
Related local session: `Investigate registration login`

Representative prompts:
```text
Normally we have no problem on registration, verification and login, but now verification says invalid verification token. Can you investigate?
```

```text
We did not have this problem before deploy. We deployed the app; could this be deployment related?
```

```text
How can I check APP_BASE_URL and deployment environment variables?
```

```text
We checked the app base URL and corrected it. Now we are trying redeploy. What should we check next if it still fails?
```

Summary of AI assistance:
- Helped inspect backend auth verification logic.
- Helped identify that invalid token meant the token was not found in the database.
- Helped reason about deployment-specific email verification URL problems.
- Helped prepare droplet/environment checks.

Verification:
- I checked the deployment environment with teammates.
- I treated the issue as deployment configuration related, not immediately as a backend code bug.

### Broadcast and Notification Navigation Discussion

Tool: VSCode Codex  
Related local session: `Run backend tests in Docker`

Representative prompts:
```text
Front team mentioned "broadcast". I don't know much about it. Can you examine the code structure, requirements, issues, PRs, and wiki pages to understand what it means?
```

```text
I did not understand the concept actually. What is broadcast, why is it required, or is it required, behind logic and business logic?
```

```text
Currently notifications appear on screen, but when we click them, they are only marked as read. Should users be navigated to the related page?
```

```text
So this cannot be solved by only frontend, right? Backend change compulsory?
```

```text
Did you understand my concern exactly? Please investigate the code and project structure to determine the complexity of this task.
```

Summary of AI assistance:
- Helped investigate whether broadcast meant admin-only chat, site-wide announcement, or user notification fanout.
- Helped reason about notification click navigation and whether backend metadata would be required.
- Helped determine that the notification navigation task should be postponed due to limited time.

Verification:
- I discussed scope with teammates.
- No implementation was started for postponed work.

### Seed Data Discussion

Tool: VSCode Codex  
Related local session: `Run backend tests in Docker`

Representative prompts:
```text
My teammate requested seed data: 100 mentors, 900 mentees, posts, hashtags, diverse data. How can we handle this job?
```

```text
On the code side, is there anything related to seeding? We should do something like that, not terminal seeding.
```

```text
Why don't we create a new seed file?
```

```text
We passed the final demo presentation and delivered final milestone deliverables. Now we need to handle documentation-related jobs.
```

Summary of AI assistance:
- Helped inspect existing seed-related structure.
- Helped reason about whether to extend existing seed scripts or create new seed logic.
- Helped clarify that the work should be repository-based and repeatable rather than manual terminal-only data insertion.

Verification:
- This work was discussed as planning/context for demo and documentation.
- Final implementation decisions were deferred.

### Final Milestone Documentation

Tool: VSCode Codex  
Related local session: current final-report documentation work

Representative prompts:
```text
We will handle first personal parts. We can find my personal contributions, related issues, PRs, commits etc. on GitHub.
```

```text
Please focus on PRs after MVP milestone since this report is for final milestone.
```

```text
Can you investigate all backend PRs related to me? Created, merged, assigned, reviewed, commented, or mentioned.
```

```text
Now let's clarify non-code-related issues. List non-code-related issues that I am assigned with their title or short description.
```

```text
Move on code-related issues. List my code-related issues and tell recommendations.
```

```text
Let's continue with clarifying the testing efforts part. What do we have?
```

```text
For AI documentation, what should we put into this section? What do we have already, and what should I send you?
```

```text
Let's create the prompt wiki page. Title and then body.
```

Summary of AI assistance:
- Helped collect contribution evidence from GitHub, wiki pages, issues, PRs, commits, and local history.
- Helped select significant code and non-code issues.
- Helped prepare testing-effort descriptions.
- Helped document AI usage transparently.

Verification:
- I reviewed and corrected the selected PR/issue lists.
- I provided additional context where needed.
- The final text is intended to be reviewed before being added to the project wiki/report.

## GitHub Copilot / VSCode Chat Prompt Log

Full raw transcript export was not available from the VSCode Chat UI. Therefore, this section records the available session titles and summarized usage.

### Review Backend PRs

Tool: GitHub Copilot / VSCode Chat  
Model: Codex 5.2

Prompt summary:
```text
Review backend PRs using the given GitHub PR links, project requirements, standards, backend issues, and current dev branch.
```

Detailed prompt themes:
```text
Check backend correctness, risks, tests, and compatibility with current dev.
```

```text
Help me decide whether this PR is ready to merge after local tests and GitHub checks.
```

Use:
- Helped structure backend PR review.
- Helped identify possible backend risks.
- Helped prepare review comments.

Verification:
- I manually checked PR diffs and GitHub checks.

### Run Backend Tests in Docker

Tool: GitHub Copilot / VSCode Chat  
Model: Codex 5.2

Prompt summary:
```text
Help me run backend tests using Docker and understand command/test failures.
```

Detailed prompt themes:
```text
Find the correct Docker command for running Maven tests.
```

```text
Explain why a command starts the backend server instead of running tests.
```

```text
Help interpret terminal errors from Docker, Maven, and Testcontainers.
```

Use:
- Helped with Docker and Maven command troubleshooting.
- Helped interpret terminal errors.

Verification:
- I reran commands locally and checked actual test output.

### Investigate Registration Login

Tool: GitHub Copilot / VSCode Chat  
Model: Codex 5.2

Prompt summary:
```text
Investigate registration, email verification, and login problems after deployment.
```

Detailed prompt themes:
```text
Check whether invalid verification token is caused by backend logic or deployment configuration.
```

```text
Help identify which environment variables should be checked on the deployed server.
```

Use:
- Helped reason about verification-token and deployment URL issues.
- Helped prepare environment checks.

Verification:
- I checked the backend code and deployment configuration manually.

### Git and Command Help

Tool: GitHub Copilot / VSCode Chat  
Model: Codex 5.2

Prompt summary:
```text
Help me with GitHub project clone/pull workflow and command-line problems.
```

Detailed prompt themes:
```text
Explain how to pull the latest dev branch.
```

```text
Help fix PowerShell command syntax problems.
```

```text
Help understand branch switching, local cleanup, and PR branch workflow.
```

Use:
- Helped with Git and PowerShell command usage.
- Helped reduce command mistakes during backend review and testing.

Verification:
- I executed commands manually and checked their output.

## Verification and Responsibility Notes

AI tools were used as assistants for planning, review, debugging, and documentation. I remained responsible for:
- Inspecting the actual code before accepting suggestions.
- Creating GitHub issues and PRs with project-specific context.
- Running local backend tests where feasible.
- Checking GitHub CI/CD results.
- Discussing uncertain product decisions with teammates.
- Avoiding merges until tests, review feedback, and CI status were acceptable.
- Correcting AI suggestions when they were incomplete, premature, or inconsistent with the project workflow.

AI-generated suggestions were not treated as final authority. They were filtered through project requirements, backend conventions, teammate feedback, and actual test results.
