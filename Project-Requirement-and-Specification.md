# Team 12 - Project Requirement and Specification
## Caffeine Camera: 김대은, 김종호, 김진환, 한준혁
### Document revision history

### Project Abstract

### Customer

### Competitive Landscape

### User Stories

#### Word Definition

- Concentration : % of concentration during the last 10 min
- Study time: Today’s study time, total webcam-on time -minus- times not concentrated on

#### Features

##### Login 
* Actors: the users who want to use the ‘Caffeine camera’ service
* Preconditions: the user must be signed up before.
* Scenarios:
  1. The user enters the website and finds him/herself in the login page.  
  2. The user fills in their id and password and clicks the login button.   
  3. If id and password are valid, the user is redirected to the home page.  
  4. If id or password are not valid, the user is alerted that login is not valid. 


##### Sign Up  
* Actors: The user who wants to use the Caffeine camera service but has not yet signed up.
* Preconditions: The user is not registered yet and is in the login page.  
* Triggers: The user clicks 'Sign Up' button in the menu bar.  
* Scenarios:  
  1. The user finds him/herself in the sign up page.  
  2. The user fills in an id, name(nickname), status message, password and identical confirm password.  
  3. The user clicks ‘Sign Up’ button.
  4. The new account is created in the database and the user is redirected to the login page.
* Exceptions: The user does not fill information or password and confirm password are different or fills unacceptable information.
* Acceptance tests: 
  1. Given the user has not filled password yet, 
  2. When the user clicks ‘Sign Up’ button,
  3. Then the user should see an alert "You must fill the password field."


##### Study alone and monitor studying
* Actors: The user who wants to monitor him/herself
* Preconditions: The user must be logged in and has a webcam.
* Triggers: The user clicks the ‘Study’ button at home.
* Scenarios:
  1. The user chooses study alone mode
  2. The user chooses subject to study
  3. System switches to monitoring mode
  4. Every 3 second the system takes snapshot with webcam
  5. System determines the user’s concentration by analyzing snapshot and cookies based on three criteria
        1. Drowsiness
        2. Absent
        3. Distracted
  6. The user’s concentration gauge is updated with the system's inferred not concentrated / concentrated ratio.
  7. The user clicks the check box next to the subject when he/she wants to study the other subject.
  8. The user can monitor his/her concentration gauge by bar and study times at the bottom.
  9. When the user is absent for more than 30 minutes or clicks the 'stop’ button, he/she is redirected to the statistics and analysis page.
* Acceptance Test:
  1. When the user hits the ‘study’ button, then ask the user to decide mode.  
  2. When the user chooses study alone mode, then the system asks the user to choose subject to study and transits to monitoring mode.  
  3. Given monitoring mode, the system starts with the chosen subject and automatically fetches snapshot and cookies at set intervals.  
  4. Given a snapshot and cookies system infer the user’s concentration.  
      - When the user is absent, then the system infer properly with the given snapshot.
      - When the user is drowsy, then the system infer properly with the given snapshot.  
      - When the user is searching or watching things that are not related to the topic, then the    system infer properly with given cookies.  
      - When the user is distracted, then the system infer properly with the given snapshot. 
  5. Given system inference data, Study time and concentration gauge at the bottom updated. 
  6. When the user is absent for 30 minutes
  7. Then redirect to statistics and analysis page.  
  8. When the user clicks ‘stop’ button, redirect to statistics and analysis page.  
  9. When redirects to the statistics and analysis page, study time and concentration gauge are updated to database.  



##### Group Study  
* Actors: Users who want to study in groups
* Precondition: The user has a group joined in and has a webcam. 
* Trigger: The user clicks ‘Study with Me’ at homepage or group page. 
* Scenario: 
  1. The user selects which group to study with.
  2. The user selects which subject to study.
  3. The user finds they are in the study room page.
  4. The user can see other member’s webcam & status (studying, distracted) & their concentration gauge, which is synchronously ordered by concentration gauge.
  5. The user can send chat messages to others.
  6. The user can change subjects or exit the study room.
* Acceptance test: 
   1. Given two users are in the same group,
   2. When the user clicks ‘Study with Me’ and selects the group and subject, 
   3. Then they should be in the study room, see the other’s webcam and status.  
   1. Given the user is in the study room,
   2. When the user writes chat messages and clicks ‘Send’ button,
   3. Then the user should see the message is uploaded at the chat window.
   4. When the user click ‘Exit’ button,
   5. Then the user should go back to the ‘Statistics & Analysis’ page.
   6. When the users concentration gauge order is changed, then the order of members

##### Group
* Actors: Users who want to manage their groups
* Predictions: The user is logged in.
* Trigger: The user clicks ‘Groups’ in the homepage.
* Scenario:
  1. The user checks the groups they are in.
  2. The user joins the existing group. If the group is a private group, the user should enter a password. if the group is a public group, the user can just join the group.
  3. The user makes the group by writing the group information.
  4. The user can see the group detail: who’s in the group, each member’s study time, and their status message.
* Exceptions: 
  - The group name cannot be the same as the existing group.
  - To make a private group, a password cannot be null.
  - To join a private group, the user should enter a password.
* Acceptance test:
  1. Given the user is in the homepage,
  2. When the user click groups at homepage,
  3. Then the user finds himself at the group page.
  4. Then the user can see each group’s average study time, the number of members, and announcement.
  1. Given the user is in the group page,
  2. When the user clicks group name, which they already joined in,
  3. Then the user can see group members and each member’s study time & status message.
  4. When the user enters keyword and clicks search button,
  5. Then the user can search existing groups related with the keyword.
  6 .When the user clicks group name which they are not joined in & the group is public,
  7. When the user clicks group name which they are not joined in & the group is private & enter password,
  8. Then the user can join the group.
  9. When the user clicks the add group button,
  10. Then the user should see the add pop-up.
  11. Given the user is at the add pop-up.
  12. When the user fills up the form, that is, group name, announcement, private or public, and password when private.
  13. When the user click confirm button
  14. Then new group is added to group page.

##### My Page
* Actors: Users who want to change their personal information
* Precondition: The user is logged in.
* Trigger: The user clicks ‘My Page’ at homepage.
* Scenario:
  1. The user checks one’s information, including ID, name, status message.
  2. The user can change one’s password and status message.
* Exception: Password should not be null.
* Acceptance test
  1. Given the user is in the homepage,
  2. When the user clicks ‘My Page’ button,
  3. Then the user finds himself at My Page.
  4. Then the user can see his ID, name, and status message.
  1. Given the user is in mypage.
  2. When the user edits short message and clicks status message change button
  3. Then the status message is edited.
  1. When the user clicks password change button
  2. Then the change-password-pop-up will appear.
  1. Given the user is at change-password-pop-up.
  2. When the user enters new password and click confirm
  3. Then the user’s password is changed.

##### Statistics and Analysis
* Actors: the users who want to analysis their study patterns
* Preconditions: the user must use the monitoring service at least once
* Triggers: the user clicks ‘Statistics and Analysis’ button in the homepage
* Scenarios: 
  1. The user can see his/her study pattern and study history by daily and weekly statistics.
  2. Daily and weekly total time, study time, wasted time and pie charts with statistics on each subject are shown at the left.
  3. The user can see intuitively how much he/she has studied this month with the green colors on the calendar shown at the right.
  4. The more the user studies, the darker the green colors on the calendar.
  5. The user can click on a specific day on the calendar to see the data of the day
* Acceptance Test:
  1. When the user hits the arrow button, 
  2. Then the study history of the day should be shown.
  3. When the user hits the home button,
  4. Then he/she finds himself/herself in the homepage.
  5. Given daily and weekly data, 
  6. Then statistics on each day and each week should be shown properly.
  7. Given data on each subject, 
  8. Then daily and weekly pie charts should be shown properly.
  9. When the user clicks on a specific day on the calendar, 
  10. Then the statistics at the left side should be updated with the data.
  11. Given daily data, 
  12. Then the background green color of each day in the calendar should change according to the data.


##### Ranking
* Actors : Every user
* Preconditions : the user must be a registered user and logged in.
* Triggers: the user clicks 'Ranking' in the menu bar.
* Scenarios: The page shows three categories: [All], [Group], [Hall of Fame]. [All] shows all the user's study time ranking, [Group] shows ranking inside a specific group (which you can select), and [Hall of Fame] shows the best user.
* Exceptions: the user has no group entered in.
* Acceptance tests: 
  1. Given the user who is logged in, 
  2. When the user clicks Ranking in the menu bar,
  3. Then the user should see Ranking page.


##### Timetable
* Actors : Every user
* Preconditions : the user must be a registered user and logged in.
* Triggers: the user clicks 'Timetable' in the menu bar.  
* Scenarios: 
  1. The page shows your schedule in the timetable. 
  2. You can add new schedules. 
  3. If you click each schedule, detailed description shows up at the right section.  
* Exceptions: the user has no schedule.  
* Acceptance tests: 
  1. Given the user is in homepage
  2. When the user clicks Timetable in the menu bar,
  3. Then the user is redirected to the timetable page, and can see the timetable and list of subjects
  1. Given the user is in the timetable
  2. When the user clicks the subject in time table
  3. Then edit/delete pop-up is shown.
  1. When the user clicks add timetable button
  2. Then add timetable pop-up is shown
  1. When the user clicks add subject button
  2. Then add subject pop-up is shown
  1. When the user clicks delete subject button at ex) swpp,
  2. Then the subject ‘swpp’ is deleted






### the user Interface Requirements

![](https://github.com/junhyekh/test/blob/main/draft%20(1)-1.png)

