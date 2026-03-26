
---

# MVP Milestone

## Tasks by Area

### **Frontend (React Web)**

**Responsible:**

* Muhammet Sami Çakmak
* Amin Abu Hilga

**Tasks:**

* Implement registration page with form validation
* Implement login page and protected route structure
* Implement logout functionality and JWT storage in localStorage
* Create profile view and profile editing interfaces (own profile)
* Implement mentor page view for mentees with interests, goals, and background fields (discovering profile)
* Build mentor discovery interface with mentor card components
* Implement mentee candidate list for mentors
* Develop mentorship request interface (send request button and request form)
* Create incoming mentorship requests interface for mentors
* Implement active mentorship list page
* Implement mentor dashboard for managing mentoring preferences
* Build availability calendar UI for mentors

---

### **Mobile (React Native)**

**Responsible:**

* Övgü Su Afşar
* Burak Öğüt

**Tasks:**

* Implement mobile registration screen with form validation
* Integrate registration API with React Native frontend
* Implement login screen with secure token storage
* Create profile screen with editing capabilities
* Implement avatar upload with ImagePicker
* Build mentor discovery screen using FlatList
* Implement mentee suggestion screen for mentors
* Implement mentorship request sending functionality
* Create incoming mentorship request screen with accept/reject actions
* Implement active mentorship list screen
* Build mentor availability editing screen

---

### **Backend (Spring Boot)**

**Responsible:**

* Mehmet Bora Sarıoğlu
* İbrahim Kayan
* Beratcan Doğan

**Tasks:**

* Implement authentication service (registration and login)
* Implement JWT token generation and verification
* Implement user role structure (Mentor / Mentee)
* Create profile CRUD endpoints (GET/PUT /api/profiles/{id})
* Implement mentor matching API (/api/matching/mentors)
* Implement mentee suggestion API (/api/matching/mentees)
* Implement mentorship request creation endpoint
* Implement mentorship acceptance and rejection logic
* Implement mentorship relationship state management (PENDING, ACTIVE, REJECTED)
* Implement mentor availability storage and retrieval endpoints
* Implement notification triggering infrastructure

---

### **DevOps / Infrastructure**

**Responsible:**

* Beratcan Doğan
* Amin Abu-Hilga

**Tasks:**

* Create Spring Boot backend project scaffolding
* Configure PostgreSQL database schema
* Implement Docker containers for backend and database
* Configure Docker Compose for local development environment
* Implement CI/CD pipeline with GitHub Actions
* Configure environment variable management (.env)
* Integrate Swagger/OpenAPI documentation
* Implement database migrations with Flyway or Liquibase
* Configure logging system (SLF4J + Logback)
* Prepare development and staging deployment environments

---

### Deliverables for MVP Milestone

* Working user registration and login system
* Web and mobile profile management interfaces
* Basic mentor and mentee matching system
* Mentorship request and acceptance workflow
* Mentor availability management
* Active mentorship relationship listing
* Docker-based deployment environment
* Functional CI/CD pipeline with GitHub Actions
* API documentation via Swagger

---

# Final Milestone

## Tasks by Area

### **Frontend (React Web)**

**Responsible:**

* Muhammet Sami Çakmak
* Amin Abu Hilga

**Tasks:**

* Implement real-time messaging interface
* Create conversation list and chat UI components
* Implement file upload and link preview in chat
* Build calendar interface for meeting scheduling
* Implement meeting creation and rescheduling UI
* Create task assignment and task tracking interfaces
* Build progress dashboard and charts
* Implement mentorship cancellation UI with confirmation dialog
* Create reporting interface for users
* Implement notification center page and dropdown
* Add advanced matching filters and comparison interface

---

### **Mobile (React Native)**

**Responsible:**

* Övgü Su Afşar
* Burak Öğüt

**Tasks:**

* Implement real-time chat screen using WebSocket
* Implement push notifications using Firebase Cloud Messaging
* Build meeting calendar screen and meeting details page
* Implement task list and submission screen
* Implement feedback display interface
* Implement cancellation workflow UI
* Implement report user functionality
* Implement notification list screen
* Add mentor filtering and comparison UI

---

### **Backend (Spring Boot)**

**Responsible:**

* Mehmet Bora Sarıoğlu
* İbrahim Kayan
* Beratcan Doğan

**Tasks:**

* Implement WebSocket messaging system using Spring WebSocket + STOMP
* Implement message persistence and chat history APIs
* Implement meeting scheduling service and reminder scheduler
* Implement task management APIs (assign, submit, review)
* Implement mentorship cancellation logic and relationship archiving
* Implement automatic temporary ban logic for repeated cancellations
* Implement user reporting system and admin review queue
* Implement push notification infrastructure via FCM
* Implement advanced score-based matching algorithm
* Implement performance optimizations and query improvements

---

### **DevOps / Infrastructure**

**Responsible:**

* Beratcan Doğan
* Amin Abu-Hilga

**Tasks:**

* Deploy production environment in cloud infrastructure
* Configure Nginx reverse proxy and SSL certificates
* Implement monitoring stack (Prometheus + Grafana)
* Configure centralized logging with ELK stack
* Implement automated database backup strategy
* Configure load balancing for WebSocket connections
* Implement rate limiting and API protection
* Perform load testing and performance optimization
* Ensure GDPR / KVKK compliance in data handling

---

### Deliverables for Final Milestone

* Real-time messaging system with WebSocket
* Meeting scheduling with reminders
* Task assignment and progress tracking system
* Mentorship cancellation and relationship lifecycle management
* Automatic temporary ban system
* User reporting and moderation system
* Push notification infrastructure using FCM
* Advanced mentor/mentee matching algorithm
* Production-ready deployment with monitoring and logging
* Completed load testing and compliance checks

---
