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
**Attendees:** Natasha, Nathan, Gracie, Alison, Jason, Malak  

**Today's Tasks:**
- Figure out the timeline for the deliverable
- Decide on how to split up the work

**Business Methods:**  
Each person is responsible for implementing two business methods:  
- One they originally wrote a use case for
- One additional method  

**Assigned Business Methods:**  
- Alison: Create an event + Create a review 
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
**Attendees:** Natasha, Nathan, Gracie, Alison, Jason, Malak  

**Meeting Notes:**  
- The meeting was pushed back a by a day to accommodate for everyone.  
- Most team members pushed their Service methods and tests into the `business-merge` branch.  
- Troubleshooting was conducted to resolve merge issues.  
- Reconvene at 8 PM for a follow-up meeting to clean up branches and merge properly.

---

### Meeting 3 – March 5th, 8 PM – Branch Cleanup & Merge  
**Attendees:** Natasha, Nathan, Gracie, Alison, Jason, Malak  

**Meeting Notes:**  
- Successfully merged branches; all service methods and tests were finished (with some methods fixed the following day).  
- Discussed the next deadline for REST implementation and integration tests, scheduled for Thursday, March 14th.

---

### Meeting 4 – March 14th, 6 PM – REST Implementation & Project Extension  
**Attendees:** Nathan, Alison, Jason, Malak  

**Meeting Notes:**  
- Received a class wide project extension until March 19th.  
- Discussion focused on completing API endpoints:  
  - Team members are requested to finish their endpoints by Saturday afternoon, as endpoint dependencies impact integration tests.  
  - Goal: Endpoints and integration tests ready for Sunday.

---

### Meeting 5 – March 16th, 8:30 PM – Remaining Methods & Code Review Assignments  
**Attendees:** Natasha, Nathan, Gracie, Alison, Malak  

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

### Meeting 6 - March 17th, 2:00 PM – Code Review Session & Integration Tests Update  
**Attendees:** Malak, Janelle, Nathan, Jason, Natasha  

**Notes:**  
- All code reviewers (Malak, Janelle, Nathan, Jason) were present.  
- Natasha participated while finishing up integration tests and an extra `getRegistration` method.

**Code Reviewing Notes:**

**Service Layer:**  
- Use autowired repositories.  
- Do not use `@Valid` in the service layer; apply `@Valid` in the controller instead.  
- Ensure both service and integration tests assess all error branches.  
- Verify that saving to the repository occurs as expected.  
- Ensure `@Transactional` is applied on each method (but not on view methods).

**Service Tests:**  
- Use `@BeforeEach` for initializing tests and maintain consistency.  
- Utilize constants for object instantiations.  
- Store IDs in constants.  
- Mock everything except the service being tested; inject mocks accordingly.  
- Avoid comparing an object to itself.  
- Ensure all methods are properly mocked.  
- Assert that the response is not null initially.  
- Test every field in the create methods.

**Controller:**  
- Use `@RequestMapping` appropriately.  
- Do not instantiate any model entities directly.  
- Use `@PathVariable` for primary keys and `@RequestBody` for all other data.  
- Return responses using DTOs.  
- Include comprehensive JavaDocs.

**Tests:**  
- Use `@BeforeAll` and `@AfterAll` for setup and teardown.  
- Ensure repositories are empty at the end of tests.  
- Annotate tests with `@Order` where necessary.  
- For error handling, return the response entity string and check the error message; it should conform to an error DTO.

---

### Meeting 7 – March 17th, 8:30 PM - Documentation & Report Meeting  
**Attendees:** Natasha, Gracie, Alison  

**Project Report Components:**  
- **Welcome Page:**  
  - Introduction to the group and scope of the project  
  - *Assigned to:* Gracie (1 point)  
- **Documentation of Team Operation:**  
  - Minutes of meetings recorded and design decisions documented  
  - *Assigned to:* Natasha (1 point)  
- **Individual Roles:**  
  - Detailed descriptions of individual roles  
  - *Assigned to:* Alison (1 point)  
- **Individual Efforts:**  
  - Summarized in a table  
  - *Assigned to:* Alison (1 point)

**Quality Assurance:**  
- **Quality Assurance Plan:**  
  - *Assigned to:* Natasha and Alison  
- **Quality Assurance Report:**  
  - *Assigned to:* Gracie

## Design Decisions

- **Branching & Merge Strategy:**  
  - Use one branch per issue, with dedicated merging branches for business methods and RESTful endpoints.  
  - Leverage GitHub Projects for efficient issue tracking and team collaboration.

- **Work Distribution:**  
  - We decided it would be best for each member to do at least two methods
  - They would then be in change of the entire implementation, from service methods, to tests, then API implementation and Integration tests for their respective methods. This way everyone would be aware of/learn how the entire application works throughout
  - Additional work was distributed and taken on as needed

- **Absence of delete Board Game:**  
  - We decided as a team to not allow a Board Game (NOT a Specific Board Game) to be deleted. If we could delete a Board Game, This would leave Specific Board Games of this type without a Board Game. Even if there were no Specific Board Games that existed with this Board Game type, we would want to keep Board Game such that if a new Specific Board Game was created of this type, it could simply be assigned to this Board Game

- **Testing Conventions:**  
  - Employ `@BeforeAll` and `@AfterAll` in integration tests for proper setup and teardown.
  - More on testing found below

## Quality Assurance Plan

### Test Coverage Criteria 
We aim to reach a total statement coverage of 95%, a branch coverage of 85%. 

### Unit Testing Approach Briefly 
We will design unit tests to ensure that all business logic in the backend services is covered effectively. Our testing approach includes:
* Use Mockito to mock repositories to ensure isolated testing of our business logic
* Test failure scenarios where invalid data is passed to verify that proper exceptions are thrown.
* Categorize inputs into valid, invalid, and edge cases to maximize coverage with minimal tests.

### Integration Testing Approach
Integration tests will validate how different components of our system interact. Our approach includes:
* REST API Testing: Using Spring Boot Test and TestRestTemplate to send HTTP requests to our controllers and verify responses.
* Database Integration Testing: Verifying interactions with the database (ensuring data is stored and retrieved correctly).
* Error Handling Validation: Testing invalid inputs and edge cases to ensure proper error messages and HTTP status codes are returned.
* End-to-End Testing: Running tests that simulate actual user interactions with the backend API.

### Other quality assurance practices 
In addition to testing, we used the following QA practices:
* Every milestone will be reviewed by the team before merging to main 
* For each milestone, each member must merge their pull request into the corresponding merge branch (e.g. rest-merge, business-merge)
* A final code review will be conducted by the team to ensure best practice is followed.
* Use Jacoco as a code coverage tool to measure test coverage
* Make sure the naming of our endpoints is standardized and follow proper REST conventions

---
## Quality Assurance Report

### Test Case Locations  
All tests are located in:  
`project-group-17\Boardroom-backend\src\test\java\ca`  

- **Unit Tests** are located in the **Service Test** folder.  
- **Integration Tests** are located in the **Integration Test** folder.  
![Service Test Folder](https://github.com/user-attachments/assets/c883e10e-d463-4972-8672-b6481e9d856f)
![Integration Test Folder](https://github.com/user-attachments/assets/0af9328d-f194-4c0e-940d-262ff9921194)

---

## Code Coverage  

### Achieved Coverage  
Achieving our target coverage was largely uncomplicated. Most branches were easy to access by adjusting input values, and for integration tests, we organized the test sequence in a logical order (**create → read/update → delete**) to ensure coverage of each step without interference.  

Our input values were mostly chosen arbitrarily, but when targeting specific branches, we selected them carefully to follow the appropriate flow.  
<img width="1152" alt="updated-test-coverage" src="https://github.com/user-attachments/assets/c9cfc788-f702-4bda-ad5e-15ef538ff57e" />

---

### Challenges in Achieving Target Coverage  
Although achieving our target coverage was largely uncomplicated, there were still a few considerations we addressed along the way:  

**Challenge 1:** Ensuring all possible branches were covered, especially edge cases.  
**Solution 1:**  
- Deliberately created input values (edge boundaries, invalid types) to trigger less obvious control paths.  
- Cross-checked coverage reports to identify any untested conditions.  

**Challenge 2:** Managing test dependencies during integration tests.  
**Solution 2:**  
- Structured the tests in a **sequential order** (create first, then update, finally delete) to ensure logical flows and prevent one test from invalidating another.  
- Monitored any shared resources to avoid conflicting operations.  

**Challenge 3:** Isolating database dependencies for more reliable testing.  
**Solution 3:**  
- Used stubs/mocks, for example in `BorrowServiceTests`, to simulate different scenarios and replace real database calls to simplify testing.  

**Challenge 4:** Selecting the right input combinations to reach targeted coverage.  
**Solution 4:**  
- Combined arbitrary inputs with carefully chosen values designed to trigger specific branches.  
- Maintained a checklist of input scenarios to systematically cover all paths. 
- For instance, for the review service layer, we tested the branches by simulating what would happen when we provided 0 stars and 6 stars for the review, ensuring we triggered an exception for both cases. These two different inputs ensured we reached full coverage for the branches in that service layer. 