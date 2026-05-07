# **1. Functional Requirements**

## **1.1 User Requirements**

### **1.1.1 User Types**

There shall be three types of users: Mentees, Mentors, and Admins.

#### **1.1.1.1 Mentees**

**1.1.1.1.1** Mentees shall be able to create and edit their profile.

**1.1.1.1.2** Mentees shall be able to specify their goals, interests, and background information.

**1.1.1.1.3** Mentees shall be able to view recommended mentor profiles.

**1.1.1.1.4** Mentees shall be able to send mentorship requests to mentors.

**1.1.1.1.5** Mentees shall be able to communicate with mentors through the in-app messaging system.

**1.1.1.1.6** Mentees shall be able to submit assignments or tasks assigned by their mentor.

**1.1.1.1.7** Mentees shall be able to view feedback given by their mentor.

**1.1.1.1.8** Mentees shall be able to view scheduled meetings.

**1.1.1.1.9** Mentees shall be limited to one active mentor at a time.

**1.1.1.1.10** Mentees shall be able to search for mentors using a keyword-based search bar.

**1.1.1.1.11** Mentees shall be able to rate their mentor on a scale of 1 to 5 stars after the mentorship relationship ends.

**1.1.1.1.12** Mentees shall be able to cancel the relationship before the duration ends.

**1.1.1.1.13** Mentees shall be able to report mentors by specifying a problem for admin investigation.

**1.1.1.1.14** Mentees shall be able to view a list of their active and past mentorships.

#### **1.1.1.2 Mentors**

**1.1.1.2.1** Mentors shall be able to create and edit their profile.

**1.1.1.2.2** Mentors shall be able to define mentoring goals and preferred mentee criteria.

**1.1.1.2.3** Mentors shall be able to define their availability schedule.

**1.1.1.2.4** Mentors shall be notified when a candidate mentee recommendation is found.

**1.1.1.2.5** Mentors shall be able to view candidate mentee profiles (background, goals, interests).

**1.1.1.2.6** Mentors shall be able to accept or reject mentorship requests.

**1.1.1.2.7** Mentors shall be able to initiate and maintain communication with mentees through the in-app messaging system.

**1.1.1.2.8** Mentors shall be able to schedule recurring weekly meetings.

**1.1.1.2.9** Mentors shall be able to assign weekly tasks to mentees.

**1.1.1.2.10** Mentors shall be able to review submitted work and provide feedback.

**1.1.1.2.11** Mentors shall be able to manage multiple mentees simultaneously.

**1.1.1.2.12** Mentors shall choose a mentorship duration from predefined options (e.g., 1 month, 3 months, 6 months).

**1.1.1.2.13** Mentors shall be able to extend the mentorship duration if they wish to continue.

**1.1.1.2.14** Mentors shall be able to end the mentorship earlier than the set duration once the defined goal is reached.

**1.1.1.2.15** Mentors shall be able to publish blog posts or articles to share their expertise and experiences.

**1.1.1.2.16** Mentors shall be able to view a list of their active and past mentorships.

#### **1.1.1.3 Admins**

**1.1.1.3.1** Admin users shall be able to investigate cases reported by mentees.

**1.1.1.3.2** Admin users shall be able to read and review reports.

**1.1.1.3.3** Admin users shall be able to ban users from the system.

### **1.1.2 Recommendation System**

**1.1.2.1** The system shall recommend mentors to mentees based on interests, goals, availability, and background.

**1.1.2.2** The system shall notify mentors when a potential mentee recommendation is found.

**1.1.2.3** The system shall support location-based recommendations so that mentors and mentees in proximity can be paired for face-to-face meetings.

**1.1.2.4** The system shall occasionally recommend mentors outside the mentee's primary goals based on shared interests or skills, to encourage diverse mentorship experiences.

**1.1.2.5** The system shall provide an explanation for each recommendation, stating which factors (e.g. proximity, shared interest, similar field) contributed to the suggestion.

**1.1.2.6** During the recommendation stage, the system shall hide the mentee's surname and profile photo from the mentor; only the first name shall be visible.

**1.1.2.7** Mentees shall not be able to search for or find other mentees.

**1.1.2.8** Mentors shall not accept mentees beyond their maximum mentee capacity.

### **1.1.3 Messaging & Communication**

**1.1.3.1** The platform shall provide an in-app messaging system.

**1.1.3.2** Users shall receive notifications for new messages.

**1.1.3.3** Users shall be able to maintain message history.

**1.1.3.4** Users shall be able to attach documents or links in messages.

**1.1.3.5** Mentors shall be able to message other mentors.

### **1.1.4 Scheduling**

**1.1.4.1** Mentors shall be able to define weekly availability.  

**1.1.4.2** Mentors shall be able to create recurring weekly meetings.  

**1.1.4.3** Mentors shall be able to create one-time meetings at arbitrary dates and times.  

**1.1.4.4** Mentors shall be able to provide an external meeting link (e.g., Google Meet, Zoom) when creating a meeting.

**1.1.4.5** The system shall display the meeting link in the meeting details view for mentors and mentees.

**1.1.4.6** The system shall send a meeting confirmation request to the mentee when a mentor schedules a meeting.  

**1.1.4.7** The system shall notify the mentor if the mentee declines or does not confirm within a defined time window.  

**1.1.4.8** The system shall send meeting reminders before scheduled meetings.  

**1.1.4.9** Mentors and mentees shall be able to request rescheduling of meetings; the other party shall approve or reject the request.  

**1.1.4.10** The connection between mentor and mentee shall be terminated automatically when the set duration ends.  

**1.1.4.11** Mentors shall be able to cancel meetings.  


### **1.1.5 Task & Progress Management**

**1.1.5.1** Mentors shall be able to assign tasks with deadlines.  

**1.1.5.2** Mentees shall be able to upload task submissions.  

**1.1.5.3** Mentors shall be able to provide structured feedback.  

**1.1.5.4** The system shall maintain task history for each mentorship relationship.  

**1.1.5.5** The system shall track mentorship progress over time based on completed tasks, milestones, and assignment submissions.  

**1.1.5.6** Mentors and mentees must define a goal together after matching and acceptance.  

**1.1.5.7** The system shall support milestones within a mentorship that break down the overall goal into trackable stages.  

**1.1.5.8** The system shall offer to send reminder notifications to mentors and mentees about pending tasks and upcoming milestones.  

**1.1.5.9** The system shall provide a mentorship timeline with start and end dates and a current date indicator.  

**1.1.5.10** The system shall display milestones, meetings, and task deadlines on the mentorship timeline.  

**1.1.5.11** The system shall add new meetings and tasks to the timeline automatically when they are created.  

**1.1.5.12** Only mentors shall be able to create, edit, or delete milestones.  

**1.1.5.13** Users shall be able to select timeline items (meeting, task, milestone) to view details.  


### **1.1.6 Blog & Content**

**1.1.6.1** Mentors shall be able to create, edit, and delete blog posts.

**1.1.6.2** Blog posts shall be visible to all authenticated users.

**1.1.6.3** Users shall be able to like and comment on blog posts.

**1.1.6.4** Mentor profiles shall display a list of their published blog posts.

### **1.1.7 Communities**

#### **1.1.7.1 Community Creation & Membership**

**1.1.7.1.1** Eligible users shall be able to create community groups based on topics, industries, interests, or mentoring domains.

**1.1.7.1.2** The system shall require community creators to define a unique community name.

**1.1.7.1.3** The system shall require community creators to define a community title.

**1.1.7.1.4** The system shall require community creators to provide a community description.

**1.1.7.1.5** The system shall require community creators to define community rules.

**1.1.7.1.6** The system shall require community creators to assign a topic or category to the community.

**1.1.7.1.7** Community creators shall be able to define community visibility as public, restricted, or private.

**1.1.7.1.8** The system shall generate a unique URL for each community.

**1.1.7.1.9** Community names shall be unique across the platform.

**1.1.7.1.10** Community names shall not be editable after creation.

**1.1.7.1.11** Users who create communities shall automatically become the first moderator of that community.

**1.1.7.1.12** Users shall be able to join public communities without approval.

**1.1.7.1.13** Users shall be able to leave communities they have joined.

**1.1.7.1.14** Restricted communities shall allow public viewing but require moderator approval for posting or commenting.

**1.1.7.1.15** Private communities shall restrict both viewing and participation to approved members only.

**1.1.7.1.16** Community moderators shall be able to approve or reject membership requests for restricted and private communities.


### **1.1.8 Community Content**

#### **1.1.8.1 Posts**

**1.1.8.1.1** Users shall be able to create posts within communities if permitted by community rules.

**1.1.8.1.2** Users shall be able to create text posts within communities.

**1.1.8.1.3** Users shall be able to create image posts within communities.

**1.1.8.1.4** Users shall be able to create video posts within communities.

**1.1.8.1.5** Users shall be able to create link posts within communities.

**1.1.8.1.6** Users shall be able to create poll posts within communities.

**1.1.8.1.7** Users shall be able to edit their own posts.

**1.1.8.1.8** Users shall be able to delete their own posts.

**1.1.8.1.9** Users shall be able to share community posts.

**1.1.8.1.10** Users shall be able to save/bookmark community posts.

**1.1.8.1.11** The system shall enforce both platform-wide rules and community-specific rules before allowing content publication.

**1.1.8.1.12** Community moderators shall be able to require post approval before content becomes publicly visible.

**1.1.8.1.13** Community moderators shall be able to pin important posts.

#### **1.1.8.2 Comments**

**1.1.8.2.1** Users shall be able to comment on community posts.

**1.1.8.2.2** Users shall be able to reply to comments.

**1.1.8.2.3** Users shall be able to edit their own comments.

**1.1.8.2.4** Users shall be able to delete their own comments.

**1.1.8.2.5** Users shall be able to upvote or downvote comments.

**1.1.8.2.6** Users shall be able to send awards to comments where applicable.

### **1.1.9 Community Voting & Reputation**

**1.1.9.1** Users shall be able to upvote community posts.

**1.1.9.2** Users shall be able to downvote community posts.

**1.1.9.3** The system shall calculate content visibility based on voting activity.

**1.1.9.4** The platform shall maintain user reputation scores based on received upvotes.

**1.1.9.5** The platform shall maintain separate post reputation and comment reputation metrics.

**1.1.9.6** The system shall use reputation metrics as anti-spam and trust indicators where necessary.

### **1.1.10 Community Feed & Discovery**

**1.1.10.1** The system shall provide personalized home feeds based on joined communities and user interactions.

**1.1.10.2** The system shall provide platform-wide popular content feeds.

**1.1.10.3** The system shall provide community-specific feeds.

**1.1.10.4** Users shall be able to sort content by hot, new, top, rising, and controversial categories.

**1.1.10.5** Feed ranking shall consider voting activity, engagement levels, content freshness, and user subscriptions.

### **1.1.11 Community Moderation**

#### **1.1.11.1 Moderator Management**

**1.1.11.1.1** Community moderators shall be able to invite additional moderators.

**1.1.11.1.2** Community moderators shall be able to remove posts.

**1.1.11.1.3** Community moderators shall be able to remove comments.

**1.1.11.1.4** Community moderators shall be able to ban users from participating in communities.

**1.1.11.1.5** Community moderators shall be able to mute users temporarily.

#### **1.1.11.2 Automated Moderation**

**1.1.11.2.1** Community moderators shall be able to configure automated moderation tools.

**1.1.11.2.2** Automated moderation tools shall be able to detect spam content.

**1.1.11.2.3** Automated moderation tools shall be able to filter prohibited keywords.

**1.1.11.2.4** Automated moderation tools shall be able to enforce content tagging or flair requirements.

**1.1.11.2.5** Automated moderation tools shall be able to flag suspicious activity for moderator review.

#### **1.1.11.3 Administrative Oversight**

**1.1.11.3.1** Admin users shall be able to remove communities that repeatedly violate platform policies.

**1.1.11.3.2** Admin users shall be able to remove illegal, harmful, or prohibited content.

**1.1.11.3.3** Admin users shall be able to replace inactive community moderators when necessary.

**1.1.11.3.4** Admin users shall maintain ultimate authority over all communities on the platform.

### **1.1.12 Community Reporting**

**1.1.12.1** Users shall be able to report community posts.

**1.1.12.2** Users shall be able to report comments.

**1.1.12.3** Users shall be able to report private messages.

**1.1.12.4** Users shall be able to report communities.

**1.1.12.5** Reports shall be routed to community moderators or platform admins depending on the violation type.

## **1.2 System Requirements**

### **1.2.1 Notifications**

**1.2.1.1** The system shall send push notifications for new recommendations.

**1.2.1.2** The system shall send push notifications for new messages.

**1.2.1.3** The system shall send notifications for meeting reminders.

**1.2.1.4** Notifications shall only be sent to relevant users.

**1.2.1.5** The system shall notify mentees when a mentor accepts their request.

**1.2.1.6** The system shall notify the user that a mentorship request was successfully submitted.

**1.2.1.7** The system shall send notifications for task deadlines and milestone reminders.

### **1.2.2 Profiles**

**1.2.2.1** User profiles shall include background, goals, skills, and interests.

**1.2.2.2** Profiles shall display mentoring preferences.

**1.2.2.3** Users shall be able to control profile visibility.

**1.2.2.4** Mentor profiles shall display their published blog posts.

**1.2.2.5** User profiles shall include a location field to support location-based recommendations.

### **1.2.3 Sign-Up & Authentication**

**1.2.3.1** Users shall register with real name, email, and password.

**1.2.3.2** Email addresses shall be unique.

**1.2.3.3** Passwords shall meet defined security criteria.

**1.2.3.4** Email addresses shall be verified before account activation.

**1.2.3.5** Users shall be able to log in using their registered email address and password.

**1.2.3.6** The system shall verify the user's credentials (email and password) during login.

**1.2.3.7** The system shall display an error message when invalid credentials are provided.

**1.2.3.8** Users shall be able to log out of the system.

### **1.2.4 Community API & Integrations** (Optional)

**1.2.4.1** The platform may provide APIs for retrieving community posts.

**1.2.4.2** The platform may provide APIs for retrieving comments.

**1.2.4.3** The platform may provide APIs for moderation tools.

**1.2.4.4** The platform may support third-party integrations subject to platform policies.

**1.2.4.5** API access may be rate-limited.


# **2. Non-Functional Requirements**

## **2.1 Availability**

**2.1.1** The system shall be available 24/7 except during maintenance periods.

**2.1.2** The system shall support web and mobile access.

## **2.2 Security**

**2.2.1** User passwords shall be stored as hashed in the database.

**2.2.2** Communication between users shall be encrypted.

**2.2.3** The system shall comply with GDPR and KVKK regulations.

**2.2.4** The system shall enforce temporary bans for mentees who trigger frequent relationship cancellations.

**2.2.5** The system shall detect spam bots.

**2.2.6** The system shall detect vote manipulation attempts.

**2.2.7** The system shall detect ban evasion attempts.

**2.2.8** The system shall detect coordinated abuse behavior.

## **2.3 Performance**

**2.3.1** The system shall deliver notifications within 5 seconds of triggering events.

**2.3.2** The system shall support concurrent mentor-mentee sessions without performance degradation.

**2.3.3** The recommendation system shall utilize data processing to analyze user profiles and generate relevant and diverse mentor suggestions.

**2.3.4** Community feed updates shall be reflected to users in near real-time.

**2.3.5** The platform shall support high volumes of concurrent content creation, voting, and commenting activities without performance degradation.