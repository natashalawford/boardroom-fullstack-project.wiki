# Project Report - Deliverable 1

## Meeting Minutes

---

### Meeting 1 – Jan 20th, 7 PM – Team Kickoff & Deliverable 0.5 Planning  
**Team Contract:**  
- Respond to messages within 24 hours and react to messages on Discord.  

**Internal Team Deliverable 0.5 Due Date:** Jan 27th  

**Tasks Assigned:**  
- Janelle: Gather class questions.  
- Nathan & Malak: Take class notes.  

**Workflow:**  
- Split work after class on Jan 21st.  
- Discord check-ins on Friday/Saturday.  
- Compile work for submission on Jan 27th.  

---

### Meeting 2 – Jan 21st, 8:45 PM – Deliverable 0.5 Work Distribution  
**Requirements:**  
- 5 members draft a total of 15 requirements (12 functional, 3 non-functional).  

**Tasks:**  
- Use Case Diagrams: 2 members create diagrams by Monday.  
- Use Case Scenarios: Each member drafts one.  
- Final Review: Meet Monday to finalize.  
- Submission: Ask last-minute questions on Tuesday and submit.  

---

### Meeting 3 – Jan 27th – Use Case Review & Final Submission Prep  
**Attendees:** Janelle, Natasha, Nathan, Gracie, Jason, Malak  

- Reviewed and refined use cases.  
- Removed duplicates and clarified details.  
- **Outcome:** Submission finalized.  

---

### Meeting 4 – Feb 3rd, 5:30 PM – Project Workflow & Task Assignments  
**Attendees:** Janelle, Nathan, Gracie, Alison, Jason, Malak  

**Next Meetings:**  
- Sunday (sync), Friday (review report & README).  

**Project Management:**  
- Create issues, use branches, set conventions.  

**Task Groups:**  
- **Domain Model:** 3 members, sync Sunday.  
- **Persistence Layer:** 2 members, meet Tuesday.  
- **Test Suite:** 2 members, meet Thursday.  

**Deadlines:**  
- **Soft Deadline:** Friday  
- **Final Review:** Early next week  

---

### Meeting 5 – Feb 9th, 9:30 AM – Domain Model Sync  
- Discussed associations, classes, and design decisions.  
- **Key Question:** Should GameOwner be a separate class (Player Role pattern)?  
- **Next Steps:**  
  - Complete persistence layer by Wednesday.  
  - Finish testing by Friday.  

---

### Meeting 6 – Feb 12th, 7 PM – Domain Model Changes  
**Attendees:** Janelle, Natasha, Nathan, Alison, Jason  

- Discussed domain model improvements per client requirements.  
- Proposed changes reviewed and approved by the team.  

---

### Meeting 7 – Feb 13th, 12:00 PM – Persistence Testing Work Session  
**Attendees:** Janelle, Malak  

**Actions:**  
- Create GitHub issues for repository tests.  
- Use a merge branch for testing; submit pull request after completion.  
- Create sub-branches for individual repository tests.  
- Use GitHub projects to manage issues.  

---

### Meeting 8 – Feb 16th, 9:00 PM – Project Management Finalization  
**Attendees:** Janelle, Natasha, Nathan, Gracie, Alison, Jason, Malak  

**Focus Areas:**  
- Write final report.  
- Set up project wiki and README.  
- Clean up GitHub issues and branches.  

**Outcome:** Project management aspects for Deliverable 1 finalized. 

## Key Design Decisions
The main area that included design decisions for our team was the domain model. Here are the major design decisions made by the team:
- We decided to use the abstraction-occurrence pattern for BoardGames to avoid repeated information for each board game instance owned by a user.
- At first our team opted for the player-role pattern to differentiate between players and game owners, but we later realized that this caused unnecessary complication in the model. Since a game owner has all functionalities of a player, we really only need to differentiate game owners so adding a simple boolean to a Player class is sufficient for all features of the application.

## Use Cases

### **Game-Based**  

#### **1. View All Games - Janelle**  
**Name**: Consult the List of Games Available in the System  
**Description**: System retrieves the list of all the games currently available in the system owned by Game Owners.  
**Objective**: Obtain a page with a list of games.  
**Actors**: A user.  
**Pre-condition**: The user is logged into the system.  
**Post-condition**: New page with a list of all available games, with each game linking to a specific “About page” for the game.  

##### **Main Scenario**:  
1. The user clicks the button **“View All Games”**.  
2. The system displays a list of available games.  
3. The user can optionally choose to click into each game for a specific “About page” that includes a description and any reviews.  

##### **Alternative Scenarios**:  
- **1a.** There are no games in the system.  
  - **1a.1** The system displays a message informing the user that no games are currently available.  
- **1b.** A game does not have any reviews.  
  - **1b.1** The system displays a message stating that there are no reviews for the game yet.  
- **1c.** The game owner deletes a board game, and they own the only copy in the system.  
  - **1c.1** When the user refreshes the list, the deleted game no longer appears.  
- **1d.** The user clicks a deleted board game before the system refreshes the list.  
  - **1d.1** The system informs the user that the game is no longer available.  
  - **1d.2** The system provides a button to return to the home page.  

#### **2. Update Board Game Collection - Jason**  
**Name**: Update Board Game Collection  
**Description**: Steps for a game owner to update their board game collection.  
**Objective**: Keep board game collection information up to date.  
**Actors**: User (game owner).  
**Pre-condition**: The user must be a game owner with an existing board game collection.  
**Post-condition**: The user’s board game collection is correctly updated.  

##### **Main Scenario**:  
1. The user navigates to their board game collection page.  
2. The user clicks **"Edit Board Game Collection"**.  
3. An update view appears, allowing the user to:  
   - **3.1** Click on a board game to edit its information, then save changes.  
   - **3.2** Click an **‘X’** to delete a board game.  
   - **3.3** Click the **‘+’** button to add a new board game (calls "Add Board Game" use case).  
4. The user saves changes.  
5. The system updates the database and displays a confirmation message.  

##### **Alternative Scenarios**:  
- **1a.** The user has no board games in their collection.  
  - **1a.1** The user will only be able to add a board game.  
- **3a.** The user cancels the update.  
- **3.1a / 3.3ia.** Invalid information is entered.  
  - **3.1a.1 / 3.3ia.1** The system detects invalid input.  
  - **3.1a.2 / 3.3ia.2** The system prompts the user to correct errors.  
  - **3.1a.3 / 3.3ia.3** The user corrects and resubmits.  

#### **3. Send Borrow Request - Nathan**  
**Name**: Send Borrow Request  
**Description**: The user requests to borrow a board game belonging to one or many game owner(s) for specified start and end dates.  
**Objective**: Enable the user to indicate their desire to borrow a board game from one or many game owner(s) for a requested time period.  
**Actors**: The user, the game owner(s).  
**Pre-condition**: The user must be logged into their account.  
**Post-condition**: The user has successfully requested to borrow a board game from one or many game owner(s) for specified start and end dates.  

##### **Main Scenario**:  
1. Call use case **Consult the List of Games Available in the System**.  
2. The user selects one of the available board games.  
3. The user clicks the button **“Request to Borrow”**.  
4. The user enters the desired dates for which they will borrow the board game.  
5. The user clicks on the **Submit** button.  
6. The system notifies the game owner(s) of the request.  
7. The system opens a new page to confirm the request information.  

##### **Alternative Scenarios**:  
- **4a.** The user cancels the request.  
  - **4a.1** The user decides not to proceed and clicks **"Cancel."**  
  - **4a.2** The system unselects the board game.  
  - **4a.3** The use case continues at step **1**.  
- **5a.** The dates are incorrect.  
  - **5a.1** The system displays a warning, and the use case continues at step **4**.  
- **5b.** The dates selected are unavailable for all copies of the board game.  
  - **5b.1** The system displays a warning, and the use case ends in failure.  

---

### **Event-Based**  

#### **4. Create Event - Alison**  
**Name**: Create an Event  
**Description**: The user creates a new event for a board game.  
**Objective**: Enable users to organize board game events.  
**Actors**: A user.  
**Pre-condition**: The user is logged into the system.  
**Post-condition**: The event is created and displayed in the event list.  

##### **Main Scenario**:  
1. The user enters event details.  
2. The user submits the form.  
3. The system validates input and confirms the event creation.  
4. The system notifies the user with a confirmation message.  

##### **Alternative Scenarios**:  
- **1a.** Invalid date entered.  
  - **1a.1** The system prompts the user to correct the error.  
- **1b.** Blank field submission.  
  - **1b.1** The system prompts the user to enter required values.  
- **2a.** The user cancels event creation.  
  - **2a.1** The system discards the input and returns to the previous screen.  

#### **5. Register for an Event - Natasha**  
**Name**: Register for an Event  
**Description**: The user registers for a board game event.  
**Objective**: Enable users to register for events.  
**Actors**: A User, An Event Host.  
**Pre-condition**:  
- The user must be logged in.  
- The event must have available slots.  
**Post-condition**:  
- The user is successfully registered.  
- The system updates the event’s participant list.  

##### **Main Scenario**:  
1. The user navigates to the **“Events”** section.  
2. The system displays available events.  
3. The user selects an event.  
4. The system checks availability.  
5. The user submits their registration.  
6. The system registers the user and sends a confirmation.  
7. The system notifies the event host.  

##### **Alternative Scenarios**:  
- **3a.** Event is full.  
  - **3a.1** The system informs the user.  
- **4a.** User attempts to register for an overlapping event.  
  - **4a.1** The system warns the user and asks for confirmation to unregister from the previous event.  
- **5a.** User cancels registration.  
  - **5a.1** The system exits without changes.  

---

### **Profile-Based**  

#### **6. Create Account - Gracie**  
**Name**: Create an Account  
**Description**: The user creates an account.  
**Objective**: Enable users to participate in the system.  
**Actors**: A User.  
**Pre-condition**: The user opens the application.  
**Post-condition**: The account is created, and the user can log in.  

##### **Main Scenario**:  
1. The user enters their email and password.  
2. The user submits the form.  
3. The system validates and creates the account.  
4. The system sends a confirmation.  

##### **Alternative Scenarios**:  
- **1a.** Invalid email or password.  
- **2a.** User cancels account creation.  
- **2b.** User already has an account.  

#### **7. Update Profile - Malak**  
**Name**: Update Profile  
**Description**: Users update profile details.  
**Objective**: Allow users to modify profile details.  
**Actors**: A user.  
**Pre-condition**: The user is logged in.  
**Post-condition**: The profile is updated.  

##### **Main Scenario**:  
1. The user navigates to the profile page.  
2. Clicks **"Edit Profile"**.  
3. Updates their details.  
4. Clicks **"Save Changes"**.  
5. The system validates input and updates the profile.  

##### **Alternative Scenarios**:  
- **4a.** No changes detected.  
- **5a.** User cancels update.  
- **6a.** Invalid input detected.  


--- 

### Use Case Diagrams

**Game and Borrow Request Management**
<p align="center">
<img src="https://github.com/user-attachments/assets/4feafe63-3e66-4837-aa3f-ff687dde11c1" alt="Domain Model" width="70%">
</p>

**Event and Account Profile Management**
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
