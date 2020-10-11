# Team 12 - Project Requirement and Specification
## Caffeine Camera: 김대은, 김종호, 김진환, 한준혁
### Document revision history

### Project Abstract

### Customer

### Competitive Landscape

### User Stories

word definition

concentration : % of concentration during last 10 min.
study time: today’s study time, total webacam-on time - times not concentrate on.
study room: 
* Feature: Login 
* Actors: Users who want to use the ‘Caffeine camera’ service
* Preconditions: user must be signed up before.
* Scenarios:
  1. user enter website and find him/herself in the login page
  2. user fill in their id and password and click login button.
  3. If id and password are valid redirected to home page.
  4. If id or password are not valid alert user that login is not valid.


* Feature: Sign Up
* Actors: User who wants to use the Caffeine camera’ service but has not yet signed up.
* Preconditions: The user is not registered yet and is in login page.
* Triggers: User clicks 'Sign Up' in the menu bar.
* Scenarios:
  1.User find him/herself in the sign up page.
  2.User fill id, name(nickname), status message, password and identical confirm password.
  3.User click sign up 
* Exceptions: The user does not fill information or fills unacceptable information.
* Acceptance tests: The user, who has not filled password and filled unacceptable e-mail address, tries to sign up.


* Feature: study alone and monitor studying
* Actors: User who want to monitor him/herself
* Preconditions: user must be logged in and have webcam.
* Triggers: user clicks ‘study’ button at home
* Scenarios:
  1.user choose study alone mode
  2.System switch to monitoring mode
  3.Every 3 seconds system take snapshot with webcam
  4.System determine user’s concentration by analyzing snapshot and cookies based on three criteria
    A.Drowsiness
    B.Absent
    C.Distracted
  5.User’s concentration gauge is updated with system’s inferred not concentrated / concentrated ratio.
  6.User can monitor his/her concentration gauge by bar and study times at the bottom.
  7.When user absent more than 30 minutes or click ‘stop’ button redirected to statistics and analysis page.
* Acceptance Test:
When the user hit start button then ask user to decide mode.
when the user chooses study alone mode. Then system transits to monitoring mode
Given monitoring mode system automatically fetch snapshot and cookies at set intervals.
Given snapshot and cookies system infer user’s concentration.
When user is absent, then system infer properly with given snapshot
When user is drowsy, then system infer properly with given snapshot
When user is searching or watching things is not related to topic, then system infer properly with given cookies.
When user is distracted, then system infer properly with given snapshot
Given system inference data, Study time and concentration gauge at the bottom updated.
When user absent for 30 minutes then redirected to statistics and analysis page.
When user click ‘stop’ button redirected to statistics and analysis page.
When redirects to statistics and analysis page, study time and concentration gauge are updated to database.



feature: group study. 

Actors: users who want to study with groups. 
precondition: user have group joined in and have webcam. 
Trigger: click ‘study with me’ at homepage or group page. 
Scenario: 
1. user selects which group to study with
2. user selects which subject to study
3. user find they are in the study room page.
4. user can see other member’s webcam & status(studying, distacted) & their concentration gauge, that is synchronously ordered by concentration gauge.
5. user can send chat messages to others.
7. user can change subject or exit the study room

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
trigger: click ‘groups’ in homepage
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
Then user finds himself at group page.
Then user can see each group’s average study time, the number of members, and announcement.

Given the user is in the group page.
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

Feature: My page
actors: users who want to change their personal information
precondition: user is logged in
trigger: click ‘mypage’ at homepage
scenario:
1. user checks their information, including ID, name, status message.
2. user can change their password and status message.

exception: password should not be null.

Acceptance test
Given user is in the homepage
When user clicks mypage
Then user finds himself at mypage.
Then user can see his ID, name, and status message.

Given user is in mypage.
When user edits short message and clicks status message change button
Then status message is editted.
When user clicks password change button
Then the change-password-pop-up will appear.

Given user is at change-password-pop-up.
When user enters new password and click confirm
Then user’s password is changed.

*Feature: Statistics and Analysis
*Actors: Users who want to analysis their study patterns
*Preconditions: The user must use the monitoring service at least once
*Triggers: The user clicks ‘Statistics and Analysis’ button in the homepage
*Scenarios: 
  1.The user can see his/her study pattern and study history by daily and weekly statics.
  2.Daily and weekly total time, study time, wasted time and pie charts with statistics on each subject are shown at the left.
  3.The user can see intuitively how much he/she has studied at this month with the green colors on the calendar shown at the right.
  4.The more the user study, the darker the green colors on the calendar.
  5.The user can click on a specific day on the calendar to see the data of the day
*Acceptance Test:
  1.When the user hits the arrow button, the study history of the day should be shown.
  2.When the user hits the home button, he finds himself in the homepage.
  3.Given daily and weekly data, statics on each day and each week should be shown properly.
  4.Given data on each subject, daily and weekly pie charts should be shown properly.
  5.When the user clicks on a specific day on the calendar, the statics at the left side should be updated with the data.
  6.Given daily data, the background green color of each day in the calendar should change according to the data.


Ranking

Actors : Every user
Preconditions : The user must be a registered user and logged in.
Triggers: User clicks 'Ranking' in the menu bar.
Scenarios: The page shows three categories: [All], [Group], [Hall of Fame]. [All] shows all user's study time ranking, [Group] shows ranking inside a specific group (which you can select), and [Hall of Fame] shows the best user.
Exceptions: The user has no group entered in.
Acceptance tests: 
- Given the user has not entered in any group yet, 
- When the user clicks Ranking in the menu bar,
- Then the user should see Ranking page.




Timetable

Actors : Every user
Preconditions : The user must be a registered user and logged in.
Triggers: User clicks 'Timetable' in the menu bar.
Scenarios: The page shows your schedule in the timetable. You can add new schedules. If you click each schedule, detailed description shows up at the right section.
Exceptions: The user has no schedule.
Acceptance tests: 
- Given the user does not have any schedule yet, 
- When the user clicks Timetable in the menu bar,
- Then the user should see an empty Timetable page.



Sign Up

Actors : Non-registered person
Preconditions : The user must NOT be a registered user and NOT logged in.
Triggers: User clicks 'Sign Up' in the menu bar.
Scenarios: User fills all information then clicks Sign Up.
Exceptions: The user does not fill information or fills unacceptable information.
Acceptance tests: 
- Given the user has not filled password yet, 
- When the user clicks Sign Up,
- Then the user should see an alert "You must fill the password field."


### User Interface Requirements



