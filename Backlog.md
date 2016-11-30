## User story backlog

### When **creating** or **editing** a new backlog item (do not delete any backlog items!):  
**ID**: Choose the next highest integer available.  
**Type**: 'Feature', 'Bug', 'Technical' (re-factoring, cleanup, etc.), 'Other'  
**As a/an...**: 'User', 'Household Admin', 'Household Member', etc.  
**I want to...**: The functionality the user desires.  
**Notes**: Any notes about this user story for you and/or the team.  
**Priority**: 'Critical', 'High', 'Medium', 'Low'  
**Status**: 'Done', 'Testing', 'In progress', 'None' or ''  
  
 
# Server side
  
ID | Type | As a/an... | I want to... | Notes | Priority | Status
--- | --- | -----------| ------------ | ----- | -------- | ----- 
0 | Feature | User | create an account (server-side) | | Critical | **Done**
1 | Feature | User | login to my account (server-side) | | Critical | **Done**
2 | Feature | User | change my password (server-side) | | Critical | 
3 | Feature | User | start a Household (server-side) | Automatically be an Admin | Critical | **Done**
4 | Feature | User | join a Household (server-side) |  | Critical | **Done**
5 | Feature | User | delete a Household (server-side) | must be an admin | Critical | **Done**
6 | Feature | Household Admin | give/take admin privileges from my Household's members (server-side) | | Critical | **Done**
7 | Feature | User | delete my account (server-side) | | Critical | **Done**
9 | Feature | Household Member | get my Household's task list (server-side)| | Critical | **Testing**
10 | Feature | Household Member | get my or my roommate's task list (server-side)| | Critical | **Testing**
11 | Feature | Household Member | add a task to my household's task list (server-side) |  | Critical |  **Testing**
12 | Feature | Household Member | delete a task from my household's task list (server-side) | | Critical | **Testing**
13 | Feature | Household Member | Mark a task as completed in my household's task list (server-side) | this includes marking as 'done' so the task goes forward in rotation or gets deleted if no rotation or recurrence (side-note: do we want a history of completed tasks for each user? Or number of completed tasks?) | Critical | **Testing**
14 | Feature | Household Admin | add other users to my household (server-side) | | Critical | **Testing**
15 | Feature | Household Admin | kick other household members from my household (server-side) | | Critical | **Testing**
16 | Feature | Household Member | leave a household (server-side) | | Critical | **Testing**
17 | Feature | Household Member| join a household (server-side) | | Critical | **Testing**
18 | Feature | Household Member | get a list of my roommates (server-side) | | Critical | **Testing**
19 | Feature | User | Create a grocery item | | Critical | **Testing**
20 | Feature | User | Delete a grocery item | | Critical | **Testing**
21 | Functionality | Client | GET the grocery list | | Critical | **Testing**

# Client side

ID | Type | As a/an... | I want to... | Notes | Priority | Status
--- | --- | -----------| ------------ | ----- | -------- | ----- 
0 | Feature | User | create an account (client-side) | send account info to server | Critical | Complete
1 | Feature | User | login to my account (client-side) | validate account information | Critical | Complete
2 | Feature | User | change my password (client-side) | validate account information and request new password | Critical | 
3 | Feature | User | start a Household (client-side) | Automatically be an Admin | Critical | Done
4 | Feature | User | join a Household (client-side) | with a token? | Critical | Done
6 | Feature | Household Admin | give/take admin privileges from my Household's members (client-side) | must have at least one admin at all times | Critical | Testing
7 | Feature | User | show Login page | display login page | Critical | Complete
8 | Feature | User | show Register page | display register page | Critical | Complete
9 | Feature | User | Reach Register page from Login Page | functional register button | Critical | Complete 
10 | Feature | User | View my Household's tasks | | Critical | Done
11 | Feature | User | Create a new task | | Critical | Done
12 | Feature | User | View Roommates in Home Page | | Critical | In Progress
13 | Feature | User | Show Grocery List | | Critical | In Progress