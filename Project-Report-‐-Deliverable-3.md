# Project Report - Deliverable 3

## Welcome to the report of our third project deliverable!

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

## Meeting – March 25th, 2025 – Page Structure & Distribution

---

### Pages Overview

#### Login Page
- Implemented as a pop-up  
- Triggered by a button at the top of the home page  
- Allows user to:
  - Enter email and password  
  - Switch to "Create Account" mode within the same popup (adjusts form fields accordingly)  

#### Home Page
- Acts as the landing page  
- Contains:
  - Brief text about the application  
  - Section for upcoming events  
  - Section for suggested games  
  - Navigation to the Event Page and Game Page  

#### Event Page
- View all events in the system  
- Each event can be clicked into to see:
  - Description  
  - General information (location, time, etc.)  
- Options:
  - Register for an event  
  - Unregister (if already registered)  
- New tabs/pages for:
  - Registering for an event  
  - Creating a new event  

#### Game Page
- View all board games with brief descriptions  
- Each board game entry is clickable to see:
  - Reviews  
  - Options:
    - Add a review (opens a new tab/page)  
    - Send a borrow request (opens a new tab/page)  
- For game owners only:
  - Option to create a new game (opens in a new tab/page)  
  - If the game already exists: select existing  
  - If not: create both a new game and its instance  
  - Suggested UI: **"Game doesn’t exist? Add your own?"** button  

#### Account Details Page
- Update profile details  
- Toggle options:
  - Become a game owner  
  - Become a player  
- Sections for Game Owners:
  - **Your Games**
    - Simple list format  
    - Ability to delete or modify  
  - **Your Borrow Requests**
    - Displayed in a list  
    - Ability to approve or decline requests  
  - **Lending History**
    - View of past lending activity  

#### Planned for Later
- See registered events  
- View all borrow requests (as a player)  

---

### Page Distribution

- **Gracie:** Login + Home Page  
- **Janelle:** Game Page + Review Page  
- **Malak:** Game Page + Board Game Request Page  
- **Jason:** Account Details  
- **Nathan:** Account Details  
- **Alison:** Event Page  
- **Natasha:** Event Page  

## Meeting – March 31st, 2025 – Project Priorities & Role Assignments

---

### Meeting Summary

- Priorities:
  - Complete **Login Page** to test authentication
  - Focus on **Games** and **Events** components
- Use `AuthContext` for managing user ID
- Meet **Thursday at 7 PM** with completed use cases and features
- After Thursday, split tasks for **Sunday**:
  - Project report
  - Demo testing
  - UI refinement

## Meeting Minutes – April 3rd, 2025 - Final Role Assignments to Finish Deliverable

---

### Roles for Sunday

#### Login
- **Jason:** Maintain login functionality

#### Main Page
- **Gracie:**  
  - Prevent users from accessing the front page if not logged in

#### Game Page
- **Janelle / Malak:**
  - Prevent borrowing your own games  
  - Display the name of the board game owner  
  - Show pending borrow requests to prevent duplicates  

- **Natasha / Alison:**
  - Implement search bar

#### Events Page
- **Natasha / Alison:**
  - Registering for own events  
  - Fix dropdown for selecting an event  

#### User Details
- **Nathan:**
  - Show record of registered events  
  - Prevent deletion of games with pending borrow requests  

#### UI Cleanup
- **Gracie:** Ensure UI consistency  
- **Natasha / Gracie:** Demo & testing – review rubric  

---

### Deliverable
- **Final Report due Sunday morning**

## Design Decisions

---

### Account Details Page Layout
We designed the **Account Details** page with a tabular layout to improve usability and make account management more intuitive. This structure allows users to quickly view and update information such as games owned, borrow requests, and profile details in an organized and easily navigable format.

---

### Front Page as a Welcome Screen
Instead of directing users immediately to log in, we created a friendly and informative **landing page** that introduces the purpose of the platform. This approach provides context to new users and improves the overall onboarding experience by reducing friction upon first interaction.

---

### Use of React over Vue
Although Vue was the expected framework, we chose to use **React** for our frontend because:
- It is more widely adopted, with a larger community and broader ecosystem
- More comprehensive learning resources and tutorials are available
- All team members had prior experience with React, allowing us to work more efficiently

**Additional advantages of React over Vue:**
- Better integration with third-party libraries and tools
- Greater flexibility and scalability for large projects
- React’s component-based architecture aligns well with modern UI design patterns

---

### Use of shadcn/ui Component Library
To streamline our frontend development, we used **shadcn**, a modern component library built on top of Tailwind CSS. This decision helped us:
- Quickly implement clean and consistent UI components
- Save time on design and styling
- Maintain a cohesive and accessible visual design across the app
