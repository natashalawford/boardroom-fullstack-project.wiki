# Project Report - Deliverable 2

## Welcome to the report of our second project deliverable!

### Team Introduction
We are **Group 17**, a team of seven members working together on a **Board Game Rental and Event Host Management System**. Our team members are:

- **Janelle Tam** - Software Engineering, U1
- **Malak Oualid** - Software Engineering, U1
- **Natasha Lawford** - Software Engineering, U1
- **Alison Quach** - Computer Engineering, U2
- **Nathan Reid** - Computer Engineering, U2
- **Gracie Diabo** - Software Engineering, U2
- **Jason Rustom** - Software Engineering, U2

### Project Scope
The **BoardRoom** system provides the following key features:

#### User Authentication
- Users must log in to access any features.

#### Account Types
- **Players**: Can browse available games, review them, and register for events.
- **Game Owners**: Can manage their game collection, receive borrowing requests, and track their lending history.

#### Board Game Management
- **Players**: Can view a list of all available board games and see the owners of each game.
- **Game Owners**: Can add, update, and delete board games, as well as make them available for rent.

#### Event Creation & Participation
- Users can create board game events, specifying:
  - Date
  - Time
  - Location
  - Description
  - Maximum participants
  - Game to be played
- Other users can register for these events if slots are available.

## Meeting Minutes

---

### Meeting 1 – Feb 23rd, 10:30 AM – Deliverable 2 Planning  
**Attendees:** Natasha, Nathan, Gracie, Allison, Jason, Malak  

**Today's Tasks:**
- Figure out the timeline for the deliverable
- Decide on how to split up the work

**Business Methods:**  
Each person is responsible for implementing two business methods:  
- One they originally wrote a use case for
- One additional method  

**Assigned Business Methods:**  
- Allison: Create an event + Specify Event Details  
- Natasha: Register for an Event + View Pending Borrow Requests  
- Gracie: Create Account + Login  
- Janelle: Consult list of games available + View game reviews  
- Malak: Update Profile + View lending history of board games  
- Jason: Update board game collection + Toggle Account Type  
- Nathan: Send a borrow request + Update status of borrow request  

**Business Methods Deliverables:**  
- Everyone to write test cases for their business methods  
- **Due Date:** Sunday, March 2nd  
- During the next meeting: Merge into main + clean up branches  

**API Endpoints:**  
- Each person writes API endpoints for their assigned business methods  
- Everyone writes their own integration tests for their API endpoints  
- Everyone writes their own documentation for API endpoints  
- **Due Date:** Sunday, March 9th  
- During the next meeting: Merge into main + clean up branches  

**TODAY'S ACTION ITEMS:**  
- Create issues for assigned tasks  
  - **Business Method - [Use case title]**  
    - Milestone: Business Method  
    - Label: enhancement  
  - **Business Method Test - [Use case title]**  
    - Milestone: Business Method  
    - Label: testing  
  - **RESTful Endpoint - [Use case title]**  
    - Milestone: RESTful  
    - Label: enhancement  
  - **RESTful Endpoint Test - [Use case title]**  
    - Milestone: RESTful  
    - Label: testing  
  - **RESTful Endpoint Documentation - [Use case title]**  
    - Milestone: Documentation  
    - Label: documentation  
  - Add issue to project  
- Each person creates 10 issues in total  

**Workflow Guidelines:**  
- 1 branch per issue  
- 1 merging business branch  
- 1 merging RESTful branch  
- Use GitHub Projects for issue tracking  
- Merge into the respective "merging" branch (not main)  
- Add persistence methods if needed (later, no issue for now)  
- Team will collaborate on the final project report

---

### Meeting 2 – March 5th, 9 AM – Initial Update & Troubleshooting of Service Methods & Tests
**Attendees:** Natasha, Nathan, Gracie, Allison, Jason, Malak  

**Meeting Notes:**  
- The meeting was pushed back a by a day to accommodate for everyone.  
- Most team members pushed their Service methods and tests into the `business-merge` branch.  
- Troubleshooting was conducted to resolve merge issues.  
- Reconvene at 8 PM for a follow-up meeting to clean up branches and merge properly.

---

### Meeting 3 – March 5th, 8 PM – Branch Cleanup & Merge  
**Attendees:** Natasha, Nathan, Gracie, Allison, Jason, Malak  

**Meeting Notes:**  
- Successfully merged branches; all service methods and tests were finished (with some methods fixed the following day).  
- Discussed the next deadline for REST implementation and integration tests, scheduled for Thursday, March 14th.

---

### Meeting 4 – March 14th, 6 PM – REST Implementation & Project Extension  
**Attendees:** Nathan, Allison, Jason, Malak  

**Meeting Notes:**  
- Received a class wide project extension until March 19th.  
- Discussion focused on completing API endpoints:  
  - Team members are requested to finish their endpoints by Saturday afternoon, as endpoint dependencies impact integration tests.  
  - Goal: Endpoints and integration tests ready for Sunday.

---

### Meeting 5 – March 16th, 8:30 PM – Remaining Methods & Code Review Assignments  
**Attendees:** Natasha, Nathan, Gracie, Allison, Malak  

**Gracie's Update:**  
- **Uncomplete Methods as per the Rubric:**  
  - Delete borrow request  
  - Find borrow request by ID  
  - Delete person  
  - Find registration  
  - *(Note: Create/read/delete location is not needed as Alison is handling location deletion.)*  
- **Assignments:**  
  - **Gracie** will implement:  
    - Delete borrow request  
    - Delete person  
    - Find borrow request by ID  
  - Remaining methods to be assigned:  
    - **Natasha:** Find registration  
    - **Alison:** Delete review  

**Nathan's Update:**  
- Reiterated the plan discussed during the previous meeting, noting that not everyone was aware due to low attendance.  
- **Code Review Plan:**  
  - Four team members will conduct a code review to verify code coverage and that all methods are properly implemented.  
  - Assigned code reviewers: Jason, Janelle, Malak, and Nathan.  
  - Code review session scheduled for tomorrow afternoon in Trottier.  
- **Post-Code Review:**  
  - On Tuesday and Wednesday, Gracie, Alison, and Natasha will prepare the report and documentation for test coverage.  
  - They may also help complete any missing methods to balance contributions among team members.

---
