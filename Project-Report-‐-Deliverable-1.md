# Project Report - Deliverable 1

## Meeting Minutes

---

### Meeting 1 – Jan 20th, 7 PM – Team Kickoff & Deliverable 0.5 Planning  
**Attendees:** Natasha, Nathan, Gracie, Allison, Jason, Malak  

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
**Attendees:** Janelle, Natasha, Nathan, Gracie, Allison, Jason, Malak  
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
**Attendees:** Janelle, Nathan, Gracie, Allison, Jason, Malak  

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
**Attendees:** Natasha, Gracie, Allison 
- Discussed associations, classes, and design decisions.  
- **Key Question:** Should GameOwner be a separate class (Player Role pattern)?  
- **Next Steps:**  
  - Complete persistence layer by Wednesday.  
  - Finish testing by Friday.  

---

### Meeting 6 – Feb 12th, 7 PM – Domain Model Changes  
**Attendees:** Janelle, Natasha, Nathan, Allison, Jason  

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
**Attendees:** Janelle, Natasha, Nathan, Gracie, Allison, Jason, Malak  

**Focus Areas:**  
- Write final report.  
- Set up project wiki and README.  
- Clean up GitHub issues and branches.  

**Outcome:** Project management aspects for Deliverable 1 finalized. 

## Key Design Decisions
The main area that included design decisions for our team was the domain model. Here are the major design decisions made by the team:
- We decided to use the abstraction-occurrence pattern for BoardGames to avoid repeated information for each board game instance owned by a user.
- At first our team opted for the player-role pattern to differentiate between players and game owners, but we later realized that this caused unnecessary complication in the model. Since a game owner has all functionalities of a player, we really only need to differentiate game owners so adding a simple boolean to a Player class is sufficient for all features of the application.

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

**Note**: For deliverable 1, we found especially with the class diagram, there were not many opportunities to commit to the GitHub repository, since most of the discussion and editing were done in person and on paper, respectively. Allison, Gracie and Natasha were responsible for the class diagram, and writing surrounding it. The commits don't all reflect who did what, this is why you might find discrepancies in the amount of commits done by each team member for this deliverable. After speaking with the professor about this, moving forward we plan to commit the work we did individually. Each team member contributed to this deliverable and did their part - please see the chart of hours spent working on the README for more information. 

## Use Cases

### Use Case Diagrams

**Game and Borrow Request Management**
<p align="center">
<img src="https://github.com/user-attachments/assets/4feafe63-3e66-4837-aa3f-ff687dde11c1" alt="Domain Model" width="70%">
</p>

**Event and Account Profile Management**
<p align="center">
<img src="https://github.com/user-attachments/assets/4b530a23-4855-434e-b950-0f46d676980e" alt="Domain Model" width="70%">
</p>

---

### **Game-Based**  

### **1. View All Games - Janelle**  
**Name**: Consult the List of Games Available in the System  
**Description**: System retrieves the list of all the games currently available in the system owned by Game Owners  
**Objective**: Obtain a page with a list of games  
**Actors**: A user  
**Pre-condition**: The user is logged into the system  
**Post-condition**: New page with a list of all the available games, with each game linking to a specific “About page” for the game  

**Main Scenario**:  
1. The user clicks the button “view all games”  
2. The system displays a list of available games  
3. The user can optionally choose to click into each game for a specific “About page” for the game that includes a description of the game and any reviews  

**Alternative Scenarios**:  
- **1a**. There are no games in the system  
  - **1a.1** The system displays a message that informs the user that there are no games currently available in the system.  
- **1b**. A game does not have any reviews  
  - **1b.1** The system displays a message that informs the user that there are no reviews for the game yet.  
- **1c**. The game owner deletes a board game, and they own the only copy of the game in the system  
  - **1c.1** When the user clicks the “refresh” button for the list of board games, the deleted game no longer appears in the list.  
- **1d**. The user clicks a deleted board game to read its about page before the system has refreshed the list  
  - **1d.1** The system displays a message that informs the user that the game is no longer available.  
  - **1d.2** The system displays a button to return to the home page.

### **2. Update Board Game Collection - Jason**  
**Name**: Update Board Game Collection  
**Description**: Steps for game owner (user) to update their board game collection.  
**Objective**: Keep board game collection information up-to-date.  
**Actors**: User (game owner).  
**Pre-condition**: The user must be a game owner with a pre-existing board game collection.  
**Post-condition**: The user’s board game collection information is correctly updated according to input data.  

**Main Scenario**:  
1. The user navigates to their board game collection page.  
2. The user clicks the **edit board game collection** button.  
3. An update view shows, allowing the user to edit individual board games, delete them, or add a new one:  
   - **3.1** The user can click on a board game to edit its information, then press the save button to save the changes.  
   - **3.2** The user can click on an ‘x’ in the corner of the board game icon to delete it from its collection.  
   - **3.3** The user can click on the ‘+’ button to add a new board game  
     - **3.3i** Call the **‘add board game’** use case.  
4. After changes are made, the user will click **save** to save all their changes.  
5. The system will update the information in the database and on the page.  
6. The system displays a confirmation message.  

**Alternative Scenarios**:  
- **1a**: The user has no board games in their collection  
  - **1a.1**: The user will only be able to add a board game (and there will be no edit board game collection button until they add one).  
- **3a**: The user decides to cancel the update.  
- **3.1a/3.3ia**: The user inputs invalid information while updating/adding a board game  
  - **3.1a.1 or 3.3ia.1**: The system detects invalid or missing information.  
  - **3.1a.2 or 3.3ia.2**: The system displays an error message prompting the user to correct these errors.  
  - **3.1a.3 or 3.3ia.3**: The user corrects the information and resubmits the form.

### **3. Send Borrow Request - Nathan**  
**Name**: Send borrow request  
**Description**: The user requests to borrow a board game belonging to one or many game owner(s) for specified start and end dates.  
**Objective**: Enable the user to indicate their desire to borrow a board game to one or many game owner(s) for a requested time period.  
**Actors**: The user, the game owner(s)  
**Pre-condition**: The user must be logged into their account  
**Post-condition**: The user has successfully requested to borrow a board game from one or many game owner(s) for specified start and end dates  

**Main Scenario**:  
1. Call use case "Consult the List of Games Available in the System"  
2. The user selects one of the available board games  
3. The user clicks the button "Request to Borrow"  
4. The user enters the desired dates for which they will borrow the board game  
5. The user clicks on the submit button  
6. The system notifies the game owner(s) of the request  
7. The system opens a new page to confirm the request information  

**Alternative Scenarios**:  
- **4a**. The user cancels the request  
  - **4a.1** The user decides not to proceed and clicks "Cancel."  
  - **4a.2** The system unselects the board game.  
  - **4a.3** The use case continues at step 1.  
- **5a**. The dates are incorrect  
  - **5a.1** The system displays a warning and the use case continues at step 4.  
- **5b**. The dates selected are unavailable for all copies of the board game  
  - **5b.1** The system displays a warning and the use case ends in failure.

---

### **Event-Based**  

### **4. Create Event - Alison**  
**Name**: Create an Event  
**Description**: The user creates a new event for a board game.  
**Objective**: Enable users to organize board game events.  
**Actors**: A user  
**Pre-condition**: The user is logged into the system  
**Post-condition**: The event is created and displayed on the event list for other users to view and register.  

**Main Scenario**:  
1. The user enters a name and specifies details for the event.  
2. The user submits the form to create the event.  
3. The system validates the input details and confirms that the request was created.  
4. The system notifies the user with a confirmation message of the creation of the event.  

**Alternative Scenarios**:  
- **1a**. User submits an invalid date  
  - **1a.1** The system prompts the user to correct the error and the use case continues at step 1.  
- **1b**. User submits a blank field  
  - **1b.1** The system prompts the user to enter values to required fields and the use case continues at step 1.  
- **2a**. User cancels event creation  
  - **2a.1** The system discards the input and returns to the previous screen.


### **5. Register for an Event - Natasha**  
**Name**: Register for an Event  
**Description**: The user registers for an event in the board game management system.  
**Objective**: Enable the user to successfully register for an event and receive confirmation of their registration.  
**Actors**: A User, An Event Host  
**Pre-condition**:  
- The user must be logged into their account  
- The event must have available slots for registration  

**Post-condition**:  
- The user is successfully registered for the event  
- The system updates the list of participants for the event  
- The user receives confirmation of their registration  

**Main Scenario**:  
1. The user navigates to the “Events” section of the board game management system.  
2. The system displays a list of available events with details including date, time, location, board game, and remaining participant slots.  
3. The user selects an event they want to register for.  
4. The system checks if the event has available slots.  
5. The user submits their intent to register.  
6. The system registers the user for the event and updates the list of participants.  
7. The system sends a confirmation notification to the user.  
8. The system notifies the event host that a new participant has registered.  

**Alternative Scenarios**:  
- **3a**. The Event is Full  
  - **3a.1** The system displays an error message informing the user that the event is full.  
  - **3a.2** The system does not continue with registration (Ends in failure).  
- **4a**. The User Attempts to Register for an Overlapping Event  
  - **4a.1** The system displays a timing conflict notification.  
  - **4a.2** The system prompts the user to confirm whether to unregister from the previously registered conflicting event.  
  - **4a.3** If the user confirms, they are unregistered from the old event, and use case proceeds to step 5.  
  - **4a.4** If the user cancels, the registration is not completed (Ends in failure).  
- **5a**. The User Cancels Registration  
  - **5a.1** The user clicks on the “Cancel” button instead of confirming.  
  - **5a.2** The system exits the registration process without making any changes to the event or the user’s participation history and registered events. Use case returns to step 2.  

---

### **Profile-Based**  

### **6. Create Account - Gracie**  
**Name**: Create an Account  
**Description**: The user creates an account to access the board game management system.  
**Objective**: Enable the user to participate and engage with the board game management system.  
**Actors**: A User  
**Pre-condition**: The user opened the application.  
**Post-condition**: The account is created, and the user can now interact in the system and log in or out.  

**Main Scenario**:  
1. The user enters their email and desired password.  
2. The user submits the form to create an account.  
3. The system validates the input and confirms that the account was created.  
4. The system notifies the user with a confirmation message of the creation of the account, leaving the user logged in.  

**Alternative Scenarios**:  
- **1a**. User submits an invalid email address  
  - **1a.1** The system prompts the user to correct the error and the use case continues at step 1.  
- **1b**. User submits an invalid password  
  - **1b.1** The system prompts the user to correct the error and the use case continues at step 1.  
- **1c**. User submits one or more blank fields  
  - **1c.1** The system prompts the user to enter values into the required fields and the use case continues at step 1.  
- **2a**. User cancels account creation  
  - **2a.1** The system discards the input and returns to the previous screen.  
- **2b**. User already has an account  
  - **2b.1** The system displays a message indicating that the user has an existing account and prompts them to the login page.  

### **7. Update profile - Malak**  
**Name**: Update profile  
**Description**: Steps for a user to update their profile information, such as their name, account type, and list of owned board games (for Game Owners).  
**Objective**: Allow users to modify their profile details to keep their information up to date.  
**Actors**: A user (Player or Game Owner).  
**Pre-condition**: The user must be logged in and must have an existing account.  
**Post-condition**: The user's profile information is updated and saved in the system. The changes are reflected on the user's profile page.  

**Main Scenario** (Success Path):  
1. The user navigates to their profile page.  
2. The user clicks the **"Edit Profile"** button.  
3. The system displays editable fields for profile details (e.g., name, account type, owned board games for Game Owners).  
4. The user modifies their information.  
5. The user clicks the **"Save Changes"** button.  
6. The system validates the input and displays a confirmation message.  
7. The system displays the updated profile information on the user's profile page.  

**Alternative Scenarios**:  
- **4a.** The user attempts to save unchanged information  
  - **4a.1.** The user does not modify any fields.  
  - **4a.2.** The user clicks the **“Save Changes”** button.  
  - **4a.3.** The system detects that no changes were made and displays a message: "No updates detected."  
  - **4a.4.** The use case continues at step 1 without making any modifications.  
- **5a.** The user cancels the update  
  - **5a.1.** The user decides not to proceed and clicks **"Cancel."**  
  - **5a.2.** The system discards changes and returns to the profile page.  
- **6a.** Invalid input detected  
  - **6a.1.** The system detects invalid or missing information (e.g., empty name field).  
  - **6a.2.** The system displays an error message prompting the user to correct the input.  
  - **6a.3.** The use case continues at step 4. 

## **Functional Requirements (12 Total)**

---

### **Event Creation & Participation**

- **FR1:** The board game management system shall enable users to create events by specifying the event’s details, including the date, time, location, event description, board game, and maximum number of participants.
- **FR2:**  The board game management system shall allow users to register for events if slots are available.
- **FR4:**  The board game management system shall provide a list of all board games available in the application including the title, number of players needed, a picture, and Game Owner(s) for each game.

---

### **Account Management**

- **FR5:** The board game management system shall allow users to update personal profiles.
- **FR6:** The board game management system shall allow the users to track their participation history.  
  - **FR6.1:** The board game management system shall display the lending history of a Game Owner.  
  - **FR6.2:** The board game management system shall display the list of events a user has participated in.
- **FR7:** The board game management system shall allow users to toggle their account type between being a Player and Game Owner without creating a new account.

---

### **Game Management and Browsing**

- **FR8:** The board game management system shall allow Game Owners to update board games in their collection.
- **FR9:** The board game management system shall provide the user with a page displaying the list of available board games.
- **FR10:** The board game management system shall provide the user with the reviews of each game.

---

### **Borrowing Requests**
- **FR11:** The board game management system shall allow the user to send a borrow request to a game owner for a specific game throughout specified dates.
- **FR12:** The board game management system shall allow the game owner to accept or decline a borrow request.

---

### **Extra Use Cases (ungraded)**

- **FR13:** The board game management system shall inform necessary users of an event booking.  
  - **FR13.1:** The board game management system shall inform registrants that they have registered for an event as confirmation.  
  - **FR13.2:** The board game management system shall inform event hosts that a user has signed up for their event.

## **Non-Functional Requirements (3 Total)**

- **NFR1:** The board game management system shall take less than 2s to perform any action following a request from the user.
- **NFR2:** The board game management system shall enforce ownership limits through validity checks, ensuring a Game Owner owns at most one copy of each game.
- **NFR3:** The board game management system shall enforce that all necessary inputs, including borrowing duration, are specified by the borrower before confirming the game-lending transaction.