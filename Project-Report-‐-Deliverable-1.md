# Project Report - Deliverable 1

## Meeting Minutes
Attendees (All Meetings): Janelle, Natasha, Nathan, Gracie, Allison, Jason, Malak  

### Meeting 1 – Jan 20th, 7 PM 
* Team Contract: Respond to messages within 24 hours and react to messages on Discord.
* Deliverable 0.5 Due Date: Monday, Jan 27th.
**Tasks:**
* Janelle: Ask questions in class and add them to the Google Doc.
* Nathan & Malak: Take notes from class discussion.
** Workflow:**
* Split up work after class tomorrow.
* Check-in on Discord Friday/Saturday with progress.
* Meet next Monday (Jan 27th) to compile work and submit.

### Meeting 2 - Jan 21st, 8:45 PM
 **Requirements:**
* 5 people draft 5 requirements each (total 15: 12 functional, 3 non-functional).
* One person volunteers for non-functional requirements.

* Meet Saturday to finalize requirements and select use cases.
* Use Case Diagrams: 2 people (1 each) to complete diagrams by Monday.
* Use Case Scenarios: Each member creates one scenario for the Monday meeting.
* Final Review: Meet Monday to finalize submission.
* Submission Day: Ask last-minute questions on Tuesday and submit.

### Meeting 3 – Feb 3rd, 5:30 PM
* Next Meeting: Sunday, Feb 9th at 9:30 AM: Team sync.
* Friday: Review progress, finalize report, and complete README.
**Project Management:**
* Create issues for tasks and make branches from them.
* Establish team conventions and workflows.
**Work Distribution:**
* Part 1 (First few days): 3 people work on the domain model, meet Sunday to sync.
* Part 2 (Next few days): 2 people work on the persistence layer, meet Tuesday evening.
* Part 3 (Final days): 2 people work on the test suite and build layer, meet Thursday evening.
**Deadlines:**
* Soft Deadline: Friday (Review and write report/README).
* Use Case Tasks: Complete by Monday.
* Ask Questions: During class Tuesday.
* Final Team Meeting: Tuesday or Wednesday night.

### Meeting 4 (Domain Model Sync) - Feb 9th, 9:30 AM
We discussed the domain model (the associations, classes, design decisions, etc.)
Question: should GameOwner be its own separate class or not (should we use Player Role pattern)? Ask on ed
Next steps: Persistence layer to be finished by Wed, testing to be finished by Fri

### Meeting 5 (Domain Model Changes) - Feb 12th, 7:00 PM
We discussed some possible changes to the domain model to improve its efficiency and accuracy regarding the application requirements from the client. These changes were presented to the team and upon everyone agreeing, they were put into effect to create a new domain model.

### Meeting 6 (Persistence Testing Work Session) -
Feb 13th, 12:00pm (between Malak and Janelle)
Create a github issue for each repository test
Create a merge branch for testing - only submit a pull request for the merge branch when everything is tested
Create sub-branches off the merge branch for each repository test
Use Github projects to help manage issues

## Key Design Decisions
The main area that included design decisions for our team was the domain model. Here are the major design decisions made by the team:
- We decided to use the abstraction-occurrence pattern for BoardGames to avoid repeated information for each board game instance owned by a user.
- At first our team opted for the player-role pattern to differentiate between players and game owners, but we later realized that this caused unnecessary complication in the model. Since a game owner has all functionalities of a player, we really only need to differentiate game owners so adding a simple boolean to a Player class is sufficient for all features of the application.

## Use Cases

_Use Cases by Teammate_
1. Create Account - Gracie
2. Create Event - Alison
3. View All Games - Janelle 
4. Register for an Event - Natasha
5. Send Borrow Request - Nathan
6. Update Profile - Malak
7. Update Board Game Collection - Jason

_Use Case Diagrams_
<p align="center">
<img src="https://github.com/user-attachments/assets/4feafe63-3e66-4837-aa3f-ff687dde11c1" alt="Domain Model" width="70%">
</p>
<p align="center">
<img src="https://github.com/user-attachments/assets/4b530a23-4855-434e-b950-0f46d676980e" alt="Domain Model" width="70%">
</p>

## Domain Model
<p align="center">
<img src="https://github.com/user-attachments/assets/76a0b67e-23e8-4908-b8c9-b4447c790eaf" alt="Domain Model" width="100%">
</p>

Our final domain model was designed with clarity and simplicity in mind. 
* The SpecificBoardGame class tracks each physical game set owned by a person for loaning purposes, while the Game class represents the game type (e.g., Monopoly). 
* A description attribute is included in SpecificBoardGame to allow owners to add important details (e.g., “piece missing,” “special edition”). 
* We included a Location class instead of using a string inside Event to accommodate multiple events at specific locations and to potentially enable location-based filtering. 
* Additionally, we used a boolean to indicate whether a Person is a game owner, as this approach keeps the model concise while ensuring that game owners retain all player capabilities. 
* Finally, we introduced enumeration classes to manage RequestStatus, which determines the state of each loan within BorrowRequest, and GameStatus, which tracks the availability of each SpecificBoardGame.
