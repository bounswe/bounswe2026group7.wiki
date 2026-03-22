# Meeting Report #5

## 📅 Meeting Information
* **Topic:** Project Kickoff and Foundational Infrastructure Setup
* **Date:** 2026-03-22
* **Time:** 21:00 - 21:30
* **Location:** Online - Google Meets
* **Scribe:** Muhammet Sami Çakmak

---

## 👥 Participants
| Name | Status |
| :--- | :--- |
| Burak Öğüt | Absent |
| Amin Abu-Hilga | Present |
| Övgü Su Afşar | Absent |
| Muhammet Sami Çakmak | Present |
| Beratcan Doğan | Present |
| İbrahim Kayan | Absent |
| Mehmet Bora Sarıoğlu | Present |
| Halis Tunay Aslan | Absent |
---


## 📑 Agenda
1. Project repository structure and branching strategy.
2. Technology stack finalization (Spring Boot, PostgreSQL, Docker).
3. Distribution of light tasks for the upcoming week.
4. Definition of MVP (Minimum Viable Product) authentication flow.

---

## 💬 Discussion
* **Holiday Impact:** It was noted that due to **Eid al-Fitr (Ramazan Bayramı)**, several team members are unavailable. To ensure everyone can celebrate and rest, the workload for this week has been intentionally kept light.
* **Project Structure:** It was agreed to use a monorepo approach with `/backend` and `/frontend` directories to keep the `docker-compose.yml` at the root for easy orchestration.
* **Authentication:** Discussed using JWT for stateless authentication. Decided that "Mentor" and "Mentee" roles will be the primary focus for the user model.
* **Documentation:** Swagger/OpenAPI will be integrated from day one to ensure the frontend team can easily consume backend endpoints.

---

## ⚖️ Decisions
* **Decision 1:** The project will use **Docker Compose** to standardize the development environment.
* **Decision 2:** **PostgreSQL** is confirmed as the primary relational database.
* **Decision 3:** Tasks are prioritized based on foundational setup to accommodate the holiday break.

---
