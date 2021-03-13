# User Story for Gwimer

***
## Log in
As a user who is not logged, I want to be able to log in using a form located on a splash page to view my personalized feed and content.

### Questions
* Will the user use an email or username to login?
> * User will login to Gwimer using a username combined with a password
* What routes will we use to login?
> * User will login through the /login route
* Where should the user be redirected after logging in?
> * User will be redirected to the /home route
* What happens if the user doesn't exist yet?
> * Display the message Invalid Login :( please try again.
* What happens if the user enters the wrong password?
> * Display the message Invalid Login :( please try again.

### Acceptance Criteria
1. Given that I'm a logged-out user and
> * When I am on the / route
> * There will be a login form on the splash page for me to sign in with

## Sign up
As an unauthorized user, I want to be able to sign up for the website via a signup form, so that I can access Gwimer.

## Questions
* Will the user enter a username and an email address to signup?
> * User will enter a username and email address to sign up
* Will we confirm their password during signup?
> * We will confirm User password during signup
* What routes should we use for signup?
> * There will be a signup modal for the user to create an account
* Where should the user be redirected after signup?
> * After signup, the User will be redirected to the /home route
* What happens if the user with the username or email already exists?
> * If the user already exists, the user will get an error message
* What happens if the user enters the wrong password confirmation?
> * The user will have to complete the form with matching passwords

### Acceptance Criteria
1. Given that I'm a user who has not signed up yet and
> * When I'm on the /signup route
> * Then there will be a signup modal with an email, username, and password field and a "Sign Up" button to submit the form.
2. When I try to fill out the form with an email or username that already exists with a valid password and press Enter or press the "Sign Up" button
> * Then at the top of the form, I will see a red message User with that email or username already exists.
3. When I try to fill out the form with a password shorter than 6 characters and press Enter or press the "Sign Up" button
> * Then at the top of the form, I will see a red message Password must be at least 6 characters long.
4. When I try to fill out the form with a valid email, username, and password and press Enter or press the "Sign Up" button
> * Then I will be redirected to the homepage at the /home route.
5. Given that I am a user that just signed up
> * When I refresh the homepage at the / route then I will still be logged in and redirected to the /home route

## Profile Page
As an authorized user, I want to access and edit my profile page

### Questions
* How will the User access their profile page
> * From the navbar when logged in, the user will be able to click on the profile link
* How will the user be able to edit their profile
> * On the profile page, there is a button to access a form to edit the profile
* How will the user be able to add a profile picture
> * On the profile page, there will be a button for a form to upload a profile picture

## Game Page
As an authorized user, I want to access, view and create game walkthroughs

### Questions
* How will the user access the games pages
> * From the navbar when logged in, the user can click on games in the navbar to be brought to a list of games with walkthroughs
* How can the user access a game
> * From the games page, a user can click on a game and see all the walkthroughs listed for that game
* How can a user create a walkthrough
> * From the games page, there will be a button for create walkthrough which will bring up a form page to add a walkthrough
* How can a user comment on a walkthrough
> * A user can added a comment to a walkthrough from the bottom of that walkthrough page

## Posts
As an authorized user, I want to access, view and create posts about games

### Questions
* Will the user be able to create a post
> * A User will be able to create a post on the /home page
* Will a user be able to reply to a post
> * A user will be able to reply to a post by clicking on that post and hitting reply
* Will a user be able to like a post
> * A user will be able to like a post by clicking on like
 
