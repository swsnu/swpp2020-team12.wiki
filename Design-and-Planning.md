# Document revision history
Rev. 1.0 2020-10-30 - initial version  

Rev. 1.1 2020-11-14 - ER diagram: 'subject' 'time' field to 'days'  

Rev. 1.2 2020-11-28 - Rank page: get monthly -> total rank. API and reducers changed accordingly   

Rev. 1.3 2020-11-28 - add getlogin in controller, delete mypage, change ER-diagram of study room.  

# System Architecture
<img src="https://github.com/creambread-duck/test/blob/main/%EC%BA%A1%EC%B2%98.PNG?raw=true">
Our service consists of frontend, backend, and some external services. React and Redux build frontend(view pages) with promised actions and states. MySQL and django build backend. External services such as Amazon SageMaker Google Cloud are used to implement ML features.


## Models
![](https://user-images.githubusercontent.com/57564205/101976781-fd234580-3c8b-11eb-8a40-74cadcf56f47.png)

This figure shows the model Entity-Relationship Diagram.  
Each table represents for entity set, and numbers next to the line represents relationship. (ManytoMany, OneetoMany, OnetoOne).  

## Controller
![](https://user-images.githubusercontent.com/57564205/97662128-89e9b980-1ab9-11eb-95a5-87b27eabb630.png)

## View
<img src="https://github.com/creambread-duck/test/blob/main/draft_3-1.png?raw=true">

# Design Details
## Frontend
### Components
![](https://user-images.githubusercontent.com/57564205/101976805-4c697600-3c8c-11eb-9f6c-30f6f045911e.jpg)

Yellow and orange mean list component, respectively.

The user action for each page is descripted as below.  

- Sign in page(/signin)
  - Sign in
  - If the user clicks ‘Sign In’ button with correct ID and PW, redirect to the ‘/’ page
  - If the user clicks ‘Sign up’ button, redirect to the ‘/signup’ page

- Sign up page(/signup)
  - Sign up a new user
  - Get ‘ID’, ‘Name’,  ‘Password’, ‘Status Message’ as user inputs
  - If the user clicks ‘Sign Up’ button with correct data, redirect to the ‘/signin’ page
  - If the user clicks ‘Cancel’ button, redirect to the ‘/signin’ page

- Main page(/)
  - Shows menu.
  - If the user clicks ‘Menu’ button, shows the menu.
  - If the user clicks ‘Menu’ button again, fold the menu.
  - If the user clicks ‘Study’ button, redirect to the ‘/study’ page
  - If the user clicks ‘Mypage’ button, redirect to the ‘/mypage’ page
  - If the user clicks ‘Subject’ button, redirect to the ‘/subject' page
  - If the user clicks ‘Group’ button. redirect to the ‘/group’ page
  - If the user clicks ‘Statistic and analysis’ button, redirect to the ‘/analysis’ page.
  - If the user clicks ‘Ranking’ button, redirect to the ‘/ranking’ page.

- Mypage(/mypage)
  - Shows user’s information
  - If the user clicks ‘Password Change’ button, ‘Password change’ pop-up is shown. The user may fill the new password form and clicks ‘Confirm’ button to change password.
  - If the user clicks ‘Change’ button, ‘Short message change’ pop-up is shown. The user may fill the New message input and click ‘‘Confirm’ button to change status message.

- Group(/group/)
  - Shows a subscribed groups list and search new group. 
  - If the user clicks the 'Create Group’ button, show a pop-up with the new group form. The user may create a new group by filling the group name and group description and click ‘Confirm’ button. If the user wants it to be a private group, fill password input during creation. The user may quit the pop-up without forming.
  - If the user clicks ‘Group name’ of the subscribed group, show a pop-up window with the group's info. The user can see the group's name, group’s description, and group members’ name, study time and short message. The user may leave the group by clicking ‘Delete’ button. The user also can start study with groups by click ‘study with me’ button. The user can quit the pop-up window by clicking ‘ok’ button.
  - If the user writes the group’s name to search for, then clicks ‘Search’ button, shows the list of groups that contain search terms in their name. If the user clicks the group name of searched result, he is redirected to the group info page.  

- Group info (/group/:group_id) 
  - Shows group’s information including group’s name, description, the number of members  and average of study times and concentration gauge of the members. 
  - The user may join the group by click ‘join’ button. If the group is private, confirm-window asks the user to submit a password to join the group.

- Subject(/subject)
  - Shows a list of user’s subjects.
  - If the user clicks the 'Create Subject’ button, show a pop-up with the new subject form. The user may create a new subject by filling the subject name, time, description and click ‘Confirm’ button. 
  - If the user clicks ‘subject name’ show a pop-up window with the subject's info.

- Statistics & analysis (/statistics_analysis)
  - Shows daily and weekly analysis and a calendar which shows data for each day
  - If the user clicks ‘history’ button, shows the user’s history
  - If the user clicks a specific day on the calendar, analysis of the corresponding day will be shown

- Choosing_group(/choosing_group)
  - Shows a list of created groups
  - If the user clicks ‘Study with me!’ button, redirect to the ‘/study’ page

- Study (/study/:group_id’)
  - Records users’ study with webcam
  - If the user clicks ‘change subject’ button, show a pop-up window with subject list
  - If the user enters chat message and click ‘enter’ button, the message is uploaded
  - If the user clicks ‘exit’ button, ends recording and redirects to the ‘/statistics_analysis’ page

- Ranking (/ranking)
  - Shows total and group ranking between users
  - If user clicks ‘select another group’, show a pop-up window with group lists that user joined
  - If the user clicks ‘Monthly’ of ‘Daily’, show ranking of users by __total__(revised 1.2)/daily study times.

### Components Relation
![](https://user-images.githubusercontent.com/57564205/101976836-96525c00-3c8c-11eb-854f-7ab61e073185.png)
The arrows show redirection. They start from the button, and direct to the page.

## Services

### State
|<center>Reducer</center>|<center>State</center>|
|:--------:|:--------:|
|UserReducer|isLoggedin|
|GroupReducer|myGroupList|
||SearchGroupList|
||specificGroupInfo|
||unenrolledGroupInfo|
|StudyReducer|myStudyInfo|
||ChatList|
||GroupsStudyInfo|
|SubjectReducer|mySubjectList|
|RankReducer|groupRank|
||myGroupRank|
||userRank|
||myUserRank|
|StaticsReducer|monthlyMydata|
||weeklyMydata|
||dailyDetaileddata|

### Actions
|<center>Reducer</center>|<center>Action</center>|<center>Function</center>|
|:--------:|:--------:|:--------:|
|Study|getRoomMember(group_id)|get the current studying info of active members of the study room.|
||getMyStudyInfo()|get the current studying info of the user|
||postCapturetoServer(img)|post the captured webcam image to server|
||getMessage()|get chat messages from server|
||postMessage(string)|post new message to server|
||startStudy(subject, group_id)|start the studying with the chosen subject and group.|
||endstudy(group_id)|end the current studying|
||changeSubject(subject, group_id)|end the current studying and restart new studying with new subject|
|Group|getGroups()|get user’s groups|
||SearchGroups(group_name)|search groups by group name|
||getGroup(group_id)|get selected group|
||getUnenrolledGroup(group_id)|get selected unenrolled group|
||addGroup(data)|post new group|
||deleteGroup(group_id)|delete selected user’s group|
||joinGroup(group_id)|put user as group member|
|Subject|getSubjects()|get user’s subjects|
||getSubject(subject_id)|get user’s selected subject|
||addSubject(data)|post new subject|
||editSubject(subject_id)|put user’s selected subject|
||deleteSubject(subject_id)|delete user’s selected subject|
|User|signin(data)|send ID/Password to sign in|
||signout()|sign out the current user|
||loginstatus()|get the login status of the user|
||changePassword(password)|change password of the user|
||changeMessage(message)|change short message of the user|
|Ranking|groupDayRank(group_id)|get the daily rank list of the group|
||userDayRank()|get the daily rank list of the whole users|
||groupTotalRank()|get the total rank list of the group|
||userTotalRank()|get the total rank list of the whole users|
|Statistics and Analysis|getMonthlydata(year, month)|get the monthly study data of the user|
||getWeeklydata(date)|get all study data of the user from a week before a specific day to a specific day|
||getDailySubject(date)|get the user’s daily study for each subject|


## Backend
### Rest API Structure
|<center>Model</center>|<center>URL</center>|<center>GET</center>|<center>POST</center>|<center>PUT</center>|<center>DELETE</center>|
|:--------:|:--------:|:--------:|:--------:|:--------:|:--------:|
|User|/user/signin|x|login|x|x|
||/user/signout|logout|x|x|x|
||/user/signup|x|create new user|x|x|
||/user/info|get user information|x|change password and shortmessage|x|
|Group|/group/|get user’s group list|create group|x|x|
||/group/:group_id|get specific group|x|join group|delete group|
||/group/search/?groupname=input|search group by its name|x|x|x|
|Subject|/subject|get user’s subjects|create new subject|x|x|
||/subject/:subject_id|get specific subject|x|change subject info|delete subject|
|Study|/study/status|get active study|start study change subject|stop study|x|
||/study/infer|x|infer concentration with image|x|x|
||/study/:study_room_id|get study info of members|x|x|x|
|Ranking|/ranking/user/|get the daily rank of all users|get the total rank of all users|x|x|
||/ranking/group/:group_id/|get specific group’s daily rank|get specific group’s total rank|x|x|
|Statistic|/statistic/:year/:month|get the user’s monthly data|x|x|x|
||/statistic/:date|get the user’s weekly total data|x|x|x|
||/statistic/:date/subjects|get the user’s daily study for each subject|x|x|x|
|Chat|/chat/:stdy_room_id|get chat list|post new chat|x|x|



# Planning
## Sprint Progress
<img src="https://github.com/creambread-duck/test/blob/main/progress.png?raw=true">

## Implementing Plan
|<center>Page</center>|<center>Feature</center>|<center>Difficulties</center>|<center>Time</center>|<center>Sprints</center>|<center>Assigned</center>|<center>Chanllenge</center>|
|:--------:|:--------:|:--------:|:--------:|:--------:|:--------:|:--------:|
|Signin|sign in and go to the main page|1|1|5|김진환||
|Main|redirect to other pages|1|1|5|한준혁||
|Study|activate webcam|3|2|3|한준혁||
||screenshot webcam |4|3|3|한준혁||
||analyze image|5|3|4|한준혁||
||chatting|5|3|5|한준혁  김종호  김진환|use deep learning API|
|Mypage|change password|1|1|5|한준혁|use channels and chat|
||change message|1|1|5|김종호||
|Group|see joined group|2|2|2|한준혁  김종호  김진환||
||search & join group|3|2|2|한준혁  김종호  김진환||
||add group|1|1|2|한준혁  김종호  김진환||
||delete group|2|1|2|한준혁  김종호  김진환||
|Analysis|daily analysis|3|2|4|김진환|sort data|
||weekly analysis|3|2|4|김진환|sort data|
||daily stat|4|3|4|한준혁  김진환||
|Ranking|show rank|3|2|4|김진환|sort data|
|subject|show subjects and timetable|2|2|3|한준혁  김종호||
||add subject|1|1|3|김종호||
||delete and edit subject|1|1|3|김종호||



## Testing Plan
### Unit testing
Units of both Front-end and Back-end will be tested to insure the service. Front-end(react, redux) will be tested with enzyme and jest. Back-end(django) will be tested with python unittest module. Our goal of coverage for unit testing is 80%.

### Functional Testing
Front-end will be tested with Jest and Enzyme by mocking data and the server. Back-end will be tested with Python unittest module to check API functionalities. Mocked data and clients will be used to make appropriate test stories.

### Integration Testing
We will use Travis CI for integration testing.

