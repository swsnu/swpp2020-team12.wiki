# Document revision history

Rev. 1.0 2020-10-30 - initial version

# System Architecture
<img src="https://github.com/creambread-duck/test/blob/main/%EC%BA%A1%EC%B2%98.PNG?raw=true">
Our service consists of frontend, backend, and some external services. React and Redux build frontend(view pages) with promised actions and states. MySQL and django build backend. External services such as Amazon SageMaker Google Cloud are used to implement ML features.


# Design Details
## Models
<img src="https://github.com/creambread-duck/test/blob/main/KakaoTalk_20201030_003501501.png?raw=true">


## View
<img src="https://github.com/creambread-duck/test/blob/main/draft_3-1.png?raw=true">

## Frontend
### Components
- Sign in page(/signin)
  - Sign in
  - If the user clicks ‘Sign In’ button with correct ID and PW, redirect to the ‘/’ page
  - If the user clicks ‘Sign up’ button, redirect to the ‘/signup’ page










# Testing Plan
## Unit testing
Units of both Front-end and Back-end will be tested to insure the service. Front-end(react, redux) will be tested with enzyme and jest. Back-end(django) will be tested with python unittest module. Our goal of coverage for unit testing is 80%.

## Functional Testing
Front-end will be tested with Jest and Enzyme by mocking data and the server. Back-end will be tested with Python unittest module to check API functionalities. Mocked data and clients will be used to make appropriate test stories.

