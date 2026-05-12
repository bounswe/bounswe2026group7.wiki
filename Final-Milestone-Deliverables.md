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

### İbrahim Kayan (Backend)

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
   2. **Prompts:** [Prompts log](./Prompts-Kayan)
6. **Individual Testing Efforts:**
   1. _[Test 1 Name, Commit #ID]: [brief explanation]_
7. **Additional Information:** _to be filled_
8. **Code Highlights:** _to be filled (recommended; spec extra)_
9. **Lessons Learned:** _to be filled (recommended; spec extra)_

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
