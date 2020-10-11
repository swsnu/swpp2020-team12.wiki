# Team 12 - Project Requirement and Specification
## Caffeine Camera: 김대은, 김종호 김진환, 한준혁
### Document revision history

### Project Abstract

### Customer

### Competitive Landscape

### User Stories

word definition

concentration : % of concentration during last 10 min.
study time: today’s study time, total webacam-on time - times not concentrate on.
study room: 

feature: group study

Actors: users who want to study with groups
precondition: user have group joined in
Trigger: click ‘study with me’ at homepage or group page
Scenario: 
1. user selects which group to study with
2. user selects which subject to study
3. user find they are in the study room page.
4. user can see other member’s webcam & status(studying, distacted) & their concentration gauge, that is synchronously ordered by concentration gauge.
5. user can send chat messages to others.
7. user can change subject or exit the study room

Exception..??

Acceptance test: 

Given two users are in the same group
When users click ‘study with me’ and select the group and subject, 
Then they should be in the study room, see the other’s webcam and status.

Given user is in the study room,
When user write chat message and click ‘send’
Then user should see the masssage is uploaded at chat window.

Given the user is in the study room,
When user click ‘exit’
Then user should go back to the ‘statistics & analysis’ page


feature: manage groups.

Actors: users who want to manage their groups
predictions: user is logged in
trigger: click ‘groups’ at homepage
Scenario:
1. user checks the groups they are in.
2. user joins existing group. If the group is private group, user should enter password. if the group is public group, user can just join the group.
3. user makes the group by writing the group information.
4. user can see the group detail: who’s in the group, each member’s study time, and their status message.

exceptions: 
group name cannot be same with the existing group.
to make private group, password cannot be null.
to join private group, user should enter password.

Acceptance test:

Given user is in the homepage
When user click groups at homepage
Then user find himself at groups page.
Then user can see each group’s average study time, the number of members, and announcement.

Given the user is in the groups page.
When the user clicks group name, which they already joined in,
Then user can see group members and each member’s study time & status message
When the user enters keyword and clicks search button,
Then user can search existing groups related with the keyword.
When the user clicks group name which they are not joined in & the group is public,
When the user clicks group name which they are not joined in & the group is private & enter password,
Then user can join the group.
When user clicks the add group button,
Then user should see the add pop-up.

Given user is at the add pop-up.
When the user fill up the form, that is, group name, announcement, private or public, and password when private.
When the user click confirm button
Then new group is added to groups page.




### User Interface Requirements



