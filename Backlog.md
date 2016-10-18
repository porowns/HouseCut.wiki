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
3 | Feature | User | start a Household (server-side) | Automatically be an Admin | Critical | In progress
4 | Feature | User | join a Household (server-side) | with a code? | Critical | In progress
6 | Feature | Household Admin | give/take admin privileges from my Household's members (server-side) | should a sole admin be allowed to revoke their own admin privileges? | Critical | **Done** (check notes)
7 | Feature | User | delete my account (server-side) | still need to propagate to Household once that's done | Critical | In progress **check notes**
8 | Feature | Household Member | add a task to my Household's task list (server-side)| | Critical | 
9 | Feature | Household Member | get my Household's task list (server-side)| | Critical | **Testing**
10 | Feature | Household Member | get my or my roommate's task list (server-side)| | Critical | **Testing**
11 | Feature | Household Member | add a task to my household's task list (server-side) |  | Critical | 
12 | Feature | Household Member | delete a task from my household's task list (server-side) | | Critical |
13 | Feature | Household Member | edit a task in my household's task list (server-side) | this includes marking as 'done' so the task goes forward in rotation or gets deleted if no rotation or recurrence (side-note: do we want a history of completed tasks for each user? Or number of completed tasks?) | Critical | 
14 | Feature | Household Admin | add other users to my household (server-side) | | Critical | **Testing**
15 | Feature | Household Admin | kick other household members from my household (server-side) | | Critical | **Testing**
16 | Feature | Household Member | leave a household (server-side) | | Critical | **Testing**
17 | Feature | Household Member| join a household (server-side) | | Critical | **Testing**


# Client side

ID | Type | As a/an... | I want to... | Notes | Priority | Status
--- | --- | -----------| ------------ | ----- | -------- | ----- 
0 | Feature | User | create an account (client-side) | send account info to server | Critical | In progress
1 | Feature | User | login to my account (client-side) | validate account information | Critical | In progress
2 | Feature | User | change my password (client-side) | validate account information and request new password | Critical | 
3 | Feature | User | start a Household (client-side) | Automatically be an Admin | Critical | 
4 | Feature | User | join a Household (client-side) | with a token? | Critical | In progress
5 | Feature | Household Admin | invite users to my Household | with a code by text? | Critical | In progress
6 | Feature | Household Admin | give/take admin privileges from my Household's members (client-side) | | Critical | In progress
7 | Feature | User | show Login page | display login page | Critical | Complete
8 | Feature | User | show Register page | display register page | Critical | Complete
9 | Feature | User | Reach Register page from Login Page | functional register button | Critical | Complete (was broken by addition to register page xml)
10 | Feature | User | Be able to enter information on Login Page | input information | Critical | Complete
11 | Feature | User | Be able to enter information on Register Page | input information | Critical | Complete
