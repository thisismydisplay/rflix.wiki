# rFlix User Stories

## 1) Required: Authentication & Basic Setup

### README

-   As a Project Manager or developer, I want to see a completed Readme file...
    -   so that I can understand more about your project and properly implement the code.
-   Acceptance Criteria:
    -   [ ] Readme located at the root of project has been updated with relevant info.

### Favicon

-   As a user I want to see an updated favicon...
    -   so that I can easily identify the application in a list of tabs.
-   Acceptance Criteria:
    -   [ ] Favicon has been updated to rFlix logo

### Deploy

-   As a user, I want the app to be able to be accessed
    -   so that I can use it
-   Acceptance Criteria:
    -   [ ] The app has been deployed to Heroku.

### Navigation Bar 

-   As a User, I want to see a navigation bar at the top of the page
    -   so that I can easily navigate around the website.

-   Acceptance Criteria:
    - At the top right of the page (inside the nav bar):
        -   [ ] As a registered and authorized user there should be a div containing profile icon and dropdown with profile selection, edit profile, and log out
        -   [ ] As an unregistered and unauthorized user there should be a sign in button and a demo button.

    -   [ ] At the top left of the page (inside the nav bar), there should be a div containing a link to home and any other navigation links


### Link for About Page on the Home Page

-   As a developer, I want to display links to my GitHub and LinkedIn profiles...
    -   so that prospective hiring managers can learn more about me after looking at my project.
-   As a hiring manager, I want to see links to the developers Github and LinkedIn profiles...
    -   so that I can reach out to potential new hires about their work
-   Acceptance Criteria:
    -   [ ] On the splash page there's a footer link to LinkedIn and GitHub profiles.

### Sign Up Functionality

-   As a User, I want to be able to create an account...
    - So that I can view and comment on videos

-   Acceptance Criteria:
    -   [ ] A form appears on the landing page for Sign Up (only when not already logged in) that prompts for an email address
    -   [ ] When clicking the link/button the user is redirected to a sign up form.
        -   [ ] Added: The form contains clear labeled fields: email, password, and confirm password
        -   [ ] Added: The form has a "Sign Up" button"
    -   [ ] After filling out the form and clicking a Submit button an account is created.
    -   [ ] The user is redirected to the profile creation page after a successful account creation.

    -   [ ] If the form was submitted with invalid data, the form should re-render with error messages and pre-populated fields excluding password and confirmed password.
        -   [ ] If I try to register with an email address that is already in use, it will prompt me for the password to log in with that email.


### Login Functionality

-   As a User, I want to login with my previously created account ..
    -   So that I can seamlessly access the site's functionality.

-   Acceptance Criteria:
    -   [ ] A link/button appears in the navigation for Sign In (only when not already logged in)
    -   [ ] When clicking the link/button the user is redirected to a login form [on a new page].
        -   [ ] The form contains clearly labeled fields: email address, password
        -   [ ] The form has a "Sign In" button
        -   [ ] The form has a "New to rflix? Sign up now" link.
    -   [ ] After filling out the form with email and password and clicking a Sign in button the user is logged in.
    -   [ ] The user is redirected to the select profile page after logging in.
    -   [ ] When a profile is selected, the user is redirected to the browse page and the selected profile image will display in the upper right hand corner of the navbar.
    -   [ ] The user can visually identify they’ve been logged in by having their profile icon in the navigation bar.
        -   [ ] The signup and log-in buttons will no longer be visible
    -   [ ] If the form was submitted with invalid data, the form should re-render with error messages and pre-populated email.
    

### LogIn/Signup Error handling Complete

-   As a Developer, I want to validate the LogIn/Signup forms being submitted...
    -   so my users have a good experience when using my application.
-   Acceptance Criteria:
    -   [ ] (Log In) If the email/password combination is wrong, or the email does not exist the login fails.
    -   [ ] (Log In) A message is displayed that the login failed for the provided email address and password.
    -   [ ] (Sign Up) If the email already exists, the signup form fails and redirects the user to log in.

### Logout Functionality Complete

-   As a Logged in User, I can log out of my account...
    -   so I can ensure it isn’t used without my permission.
    -   so I can keep my information secure after i am finished using the website 

-   Acceptance Criteria:
    -   [ ] A link/button appears in the profile dropdown for Sign out of Uflix (only when logged in)
        -   [ ]  The navbar is correctly displayed on all page views of the website when the video player is not full screen
    -   [ ] When clicking this button/link the session ends and the user is logged out.
        -   [ ] An alert should pop up, notifying me that the website is logging me out.
        -   [ ] After logging out, the user should be redirected to the home page.
        -   [ ] After being redirected, the navbar should now show a Log In/Sign Up and demo user button, and no logout button or username should remain in the navbar.
    -   [ ] The logged out user can log in with a separate account without issue.

### Demo Login Functionality Complete

-   As a new user, I can use a Demo Account...
    -   so that I can use the application without having to use the signup form [or logging in].

-   Acceptance Criteria:
    -   [ ] A link/button appears in the nav bar of the landing page titled “Demo Login” (only when logged out).
    -   [ ] When clicking this button/link the user is automatically logged in as a Demo User without the need to fill out the signup/login form.
    -   [ ] The user is redirected as if they successfully completed the Log In form.
    -   [ ] When logged in as a Demo user, the signup and login buttons should be replaced with the profile icon and dropdown
    -   [ ] As a demo user, I should have access to the same functionality and views as any other user logged into the site


### Auth Styling Complete

-   As a User, I would like to see at least basic styling on the signup and login forms...
    -   so that the application looks professional and makes me feel secure as a user.
    -   [ ] Sign up and Login forms have been styled appropriately.

# 2) Browse Page

## Read Browse Page

-   As a logged in profile I can navigate the browse page to find content I want to view

-   Acceptance Criteria:
    -   Browse page displays existing video content and allows browsing
        -   [ ] There is a grid/carousel of videos
        -   [ ] Upon clicking a video, I am taken to the video details

# 3) Profiles

## Read Profile Page
-   As a logged in user I want to be able to see my profiles and select the profile I want to use
    -   so that I can manage my browsing experience based on a profile I have created

-   Acceptance Criteria:
    -   [ ] after login, a user is prompted to select/create a profile
    -   [ ] selecting an existing profile redirects to the browse/home page
    -   [ ] selecting create profile redirects to a form/modal where a profile can be created; upon creation the user is redirected to the browse/home page and the currently selected profile image displays in the top right of the navbar
 
## Create/Update/Delete Profile Page

-   As a logged in profile I can add and change my current profile details to update my details
    - so I can customize my name and image

-   Acceptance Criteria:
    -   [ ] From the profile dropdown I can select 'edit profile details'
    -   [ ] The 'edit profile' button will display a form/modal where I can update profile details (name, image)
    -   [ ] The form/modal will have a delete profile that prompts for confirmation and on confirmation deletes the profile (unless it is the only/default profile which does not allow deletion) and takes the user to profile selection

# 4) Comments

## Create Comments

- As a logged in profile I can create a comment on a video...
  - so that I can make my opinion of the content known to other viewers

- Acceptance Criteria:
  - [ ] on the video details page/modal, when comments are open i can add a new comment

## Read Comments

- As a logged in profile I can read comments on a video...
  - to see what other viewers have said about the content

- Acceptance Criteria:
  - [ ] on the video details page/modal, there is a comments section that expands on click
  - [ ] when comments are expanded i can read and scroll through existing comments

## Update/Delete Comments

- As a logged in profile I can update and delete comments on a series that I have made...
  - to control what I am publicly posting for others to view

- Acceptance Criteria:
  - [ ] when reading comments, a delete and edit button are shown next to comments by the logged in user-profile
  - [ ] clicking edit or delete allows me to edit or delete my comment

# 5) Watchlist

- As user-profile I can add and remove videos from my watchlist
  - so I can save content i want to view later while browsing

- Acceptance Criteria:

  - [ ] On a video detail page if a video is not in my watchlist I can select 'add to my list' and the video will be added to my watchlist
  - [ ] On a video detail page if a collection is already in my watchlist I can select 'remove from my list' and the video will be removed from my watchlist
  - [ ] When I click on my watchlist I am taken to a list of videos I have added, where I can select a video to view its details and view in player

# 6) Video Player

- As a user-profile, selecting a video will render the video in a player with controls
  - so that I can consume video content and control my viewing experience

- Acceptance Criteria:
  - [ ] selecting a video renders the video in the player
  - [ ] player functions correctly and has basic functionality (play, pause, scroll, volume)