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

### Use Cases by Teammate
1. Create Account - Gracie
2. Create Event - Alison
3. View All Games - Janelle 
4. Register for an Event - Natasha
5. Send Borrow Request - Nathan
6. Update Profile - Malak
7. Update Board Game Collection - Jason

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
