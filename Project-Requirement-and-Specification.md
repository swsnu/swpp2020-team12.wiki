

# Team 12 - Project Requirement and Specification
## Caffeine Camera: 김대은, 김종호, 김진환, 한준혁
### Document revision history

### Project Abstract

  People always want to improve their concentration while studying. Study planners and time loggers are used to increase their productivity, but these services do not directly tell us whether users really focus on their to-dos or, just procrastinate. Moreover, in the era of COVID-19, instructors and students are worried that they will lose productivity when conducting online lectures. Our web service “Caffeine Camera” is to manage the concentration-time and study habits by monitoring and analyzing their images on a webcam. In addition, We are going to add other features, such as a ranking system and group study to motivate their productivity.

, our studying  many services have come to help 
코로나 시대에는 많은 업무나 수업들이 오프라인이 아니라 온라인으로 이루어진다. - 카메라를 사용해서. lots of works of a company or 

 In the era of COVID-19, many tasks and classes are done online, and they use web-cam to connect with the others

 Caffeine camera is a webcam-based service that stimulates the user like caffeine in coffee. This service helps the user to improve their concentration while studying and achieve one’s goal with three categories. Monitor: Log how many hours you study a day while monitoring the quality of studying with three criteria – drowsiness, absent, distracted. Analyze: statistics service shows the user’s own daily/weekly/categorical study routine. Motivate: The ranking chart allows users to compare their own results with whole other users and group members. Mange Group and Study with your group members. Our group study room service provides the place for users to compete for concentration gauge with group members in real-time. Users can stimulate themselves through the real-time reflection of rankings.

### Customer

  In general, people who want to measure their ‘real’ focusing time. They can find how much time they have been concentrated, dozed-off, or distracted. To be more specific, customers who belong to an organization such as school, academy, or any kind of group study. For them, we provide a time schedule to manage their works, tools to manage groups they belong to. Moreover, if they want to study together, they just open the web-cam and can find group members.

### Competitive Landscape

  There are many services to help with studying. For instance, ‘Todait’ is an application for you to concentrate more on studying. This app consists of features like a study time logger, statistical tables. However, this app lacks a ranking system, so users are not motivated enough to study. Another application for studying is ‘열정을 품은 타이머’, which is ranked #2 in the App Store Education category. This app provides a ‘Cam Study’ feature, in which users can record their studying status, but this feature cannot notice whether the user is really concentrating on their subjects. So, our team has come up with a powerful study motivational service, which is named ‘Caffeine Coffee’. This service provides an innovative ‘Concentration gauge’ feature based on machine-learning. With this feature, our service can notice how well he/she is concentrating on, storing, and analyzing their studying patterns, which means the user could review his/her data and be motivated effectively.

#### Word Definition

- Concentration : % of concentration during the last 10 min
- Study time: Today’s study time, total webcam-on time -minus- times not concentrated on


### User Stories


#### Features

##### Login 
* Actors: Users who want to use the ‘Caffeine Camera’ service
* Preconditions: the user must be signed up before.
* Scenarios:
  1. The user enters the website and finds him/herself in the login page.  
  2. The user fills in their id and password and clicks the ‘login’ button.   
  3. If id and password is valid, the user is redirected to the home page.  
  4. If id or password is not valid, the user is alerted that login is not valid. 


##### Sign Up  
* Actors: The user who wants to use the Caffeine camera service but has not yet signed up.
* Preconditions: The user is not registered yet and is in the login page.  
* Triggers: The user clicks the 'Sign Up' button in the menu bar.  
* Scenarios:  
  1. The user finds him/herself in the sign-up page.  
  2. The user fills in an id, name(nickname), status message, password and identical confirm password.  
  3. The user clicks the ‘Sign Up’ button.
  4. The new account is created in the database and the user is redirected to the login page.
* Exceptions: The user does not fill in information or password and confirm password are different or fills unacceptable information.


##### Study alone and monitor studying
* Actors: The user who wants to monitor him/herself
* Preconditions: The user must be logged in and has a webcam.
* Triggers: The user clicks the ‘Study’ button at home.
* Scenarios:
  1. The user chooses to study alone mode.
  2. The user chooses a subject to study.
  3. System switches to monitoring mode.
  4. Every 3 seconds, the system takes a snapshot with a webcam.
  5. System determines the user’s concentration by analyzing snapshots and cookies based on three criteria.
        1. Drowsiness
        2. Absent
        3. Distracted
  6. The user’s concentration gauge is updated with the system's inferred not concentrated / concentrated ratio.
  7. The user clicks the checkbox next to the subject when he/she wants to study the other subject.
  8. The user can monitor his/her concentration gauge by bar and study times at the bottom.
  9. When the user is absent for more than 30 minutes or clicks the 'stop’ button, he/she is redirected to the statistics and analysis page.
* Acceptance Test:
  - Given the user is logged in,
    - When the user hits the ‘study’ button, 
      -Then the user is asked to decide mode.  
    - When the user chooses study alone mode, 
      -Then the user is asked to choose a subject to study and is redirected to monitoring mode.  
  - Given monitoring mode, 
      -Then the system starts with the chosen subject and automatically fetches snapshots and cookies at set intervals.  
  - Given a snapshot and cookies system infer the user’s concentration.  
    - When the user is absent, then the system infers properly with the given snapshot.
    - When the user is drowsy, then the system infers properly with the given snapshot.  
    - When the user is searching or watching things that are not related to the topic, then the system infers properly with given cookies.  
    - When the user is distracted, then the system infers properly with the given snapshot. 
  - Given system inference data, the study time and concentration gauge at the bottom is updated. 
    - When the user is absent for 30 minutes
      - Then the user is redirected to the statistics and analysis page.  
    - When the user clicks the ‘stop’ button, he is redirected to statistics and analysis page.  
    - When the user is redirected to the statistics and analysis page, study time and concentration gauge are updated to the database.  



##### Group Study  🔥
* Actors: Users who want to study in groups
* Precondition: The user has a group joined in and has a webcam. 
* Trigger: The user clicks the ‘Study with Me’ button in the homepage or group page. 
* Scenario: 
  1. The user selects which group to study with.
  2. The user selects which subject to study.
  3. The user finds they are in the ‘Group Study’ page.
  4. The user can see other member’s webcam & status (studying, distracted) & their concentration gauge, which is synchronously ordered by concentration gauge.
  5. The user can send chat messages to others.
  6. The user can change subjects or exit the ‘Group study’ page.
* Acceptance test: 
   - Given two users are in the same group,
     - When the user clicks the ‘Study with Me’ button and selects the group and subject, 
       - Then he is redirected to the ‘group study’ page , seeing the other’s webcam and status.  
   - Given the user is in the ‘Group Study’ page,
     - When the user writes chat messages and clicks the ‘Send’ button,
       - Then the user should see the message is uploaded at the chat window.
   - When the users concentration gauge order is changed,
      - Then the order of members is changed, sorted by the concentration gauge descendingly.
     - When the user clicks the ‘Exit’ button,
       - Then the user should go back to the ‘Statistics & Analysis’ page.


##### Group 🤝
* Actors: Users who want to manage their groups
* Predictions: The user is logged in.
* Trigger: The user clicks the ‘Group’ button in the homepage.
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
  - Given the user is in the homepage,
    - When the user clicks groups in the homepage,
      - Then the user is redirected to the group page.
      - Then the user can see each group’s average study time, the number of members, and announcement.
  - Given the user is in the group page,
    - When the user clicks group name, which they already joined in,
      - Then the user can see group members and each member’s study time & status message.
    - When the user enters keyword and clicks the ‘search’ button,
      - Then the user can search existing groups related with the keyword.
    - When the user clicks group name which they are not joined in & the group is public,
    - When the user clicks group name which they are not joined in & the group is private & enter password,
      - Then the user can join the group.
    - When the user clicks the ‘add group’ button,
      - Then the user should see the add pop-up.
  - Given the user is at the add pop-up.
    - When the user fills up the form, that is, group name, announcement, private or public, and password when private,
    - When the user clicks the ‘confirm’ button,
      - Then a new group is added to the group page.
    - When the user clicks the ‘delete’ button next to the ex) ‘swpp group’,
      - Then the user leaves the ‘swpp group’.

##### My Page
* Actors: Users who want to change their personal information
* Precondition: The user is logged in.
* Trigger: The user clicks the ‘My Page’ button at homepage.
* Scenario:
  1. The user checks one’s information, including ID, name, status message.
  2. The user can change one’s password and status message.
* Exception: Password should not be null.
* Acceptance test
  - Given the user is in the homepage,
    - When the user clicks the ‘My Page’ button,
      - Then the user is redirected to mypage.
      - Then the user can see his ID, name, and status message.
  - Given the user is in mypage,
    - When the user edits short message and clicks the ‘status-message-change’ button,
      - Then the status message is edited.
    - When the user clicks the ‘password-change’ button,
      - Then the change-password-pop-up is shown.
  - Given the user is at change-password-pop-up,
    - When the user enters new password and clicks confirm,
      - Then the user’s password is changed.

##### Statistics and Analysis 📊
* Actors: the users who want to analysis their study patterns
* Preconditions: the user must use the monitoring service at least once
* Triggers: the user clicks Statistics and Analysis in the menu bar in the homepage
* Scenarios: 
  1. The user can see his/her study pattern and study history by daily and weekly statistics.
  2. Daily and weekly total time, study time, wasted time, and pie charts with statistics on each subject are shown at the left.
  3. The user can see intuitively how much he/she has studied this month with the green colors on the calendar shown at the right.
  4. The more the user studies, the darker the green colors on the calendar.
  5. The user can clicks on a specific day on the calendar to see the data of the day
* Acceptance Test:
  - Given the user is in the homepage,
    - When the user clicks Statistics and Analysis in the homepage,
      - Then the user is redirected to the Statistics and Analysis page.
  - Given the user is in the statistics page,
      - Then statistics on each day and each week are shown properly.
      - Then daily and weekly pie charts are shown properly at the left side.
      - Then monthly data are shown in the calendar at the right side.
    - When the user hits the arrow button, 
      - Then the study history of the day is shown.
    - When the user clicks on a specific day on the calendar, 
      - Then the statistics at the left side is updated with the data.

##### Ranking
* Actors : Every user
* Preconditions : the user must be a registered user and logged in.
* Triggers: the user clicks the 'Ranking' button in the menu bar.
* Scenarios: 
  1. The page shows three categories: [All], [Group], [Hall of Fame], sorted by studying time in descending order.
  2. [All] shows all the user's study time ranking,
  3. [Group] shows ranking inside a specific group (which you can select)
  4. [Hall of Fame] shows the best user.
* Exceptions: the user has no group entered in.
* Acceptance tests: 
  - Given the user who is logged in, 
    - When the user clicks Ranking in the menu bar,
      - Then the user is redirected to the Ranking page. 
  - Then the user can see the page categorized by all user group and joined group, showing the rank #1 user from the all-user group.
  - Given the user is in the ranking page,
    - when the users clicks the ‘select-another-group’ button,
      - Then the users can see another joined-group’s rank.

##### Timetable
* Actors : Every user
* Preconditions : the user must be a registered user and logged in.
* Triggers: the user clicks 'Timetable' button in the menu bar.  
* Scenarios: 
  1. The page shows the schedule in the timetable. 
  2. the user can add new schedules. 
  3. If the user clicks each schedule, a detailed description shows up at the right section.  
* Exceptions: the user has no schedule.  
* Acceptance tests: 
  - Given the user is in homepage,
    - When the user clicks Timetable in the menu bar,
      - Then the user is redirected to the timetable page.
      - Then the user can see the timetable and list of subjects.
  - Given the user is in the timetable,
    - When the user clicks the subject in the time table,
      - Then edit/delete pop-up is shown.
    - When the user clicks the ‘add timetable’ button,
      - Then add timetable pop-up is shown.
    - When the user clicks the ‘add subject’ button,
      - Then add subject pop-up is shown.
    - When the user clicks the ‘delete subject’ button at ex) swpp,
      - Then the subject ‘swpp’ is deleted.
    - When the user clicks the ‘edit subject’ button at ex) swpp,
      - Then the subject ‘swpp’-edit pop-up is shown.






### the user Interface Requirements


