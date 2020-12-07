## Log in
As a user who is not logged in, I want to be able to log in using a form located on a page to view my personalized feed and content.

### Questions
* Will the user use an email or username to login?
    * User will login using a username combined with a password
* What routes will we use to login?
    * User will login through users/login
* Where should the user be redirected after logging in?
    * User will be redirected to /stories


### Acceptance Criteria
1. Given I am a user that is not logged in and
    * When I'm on the /login route
    * Then there will be a login form with an email and password field and a "Submit" button to submit the form.
    



## Sign up
As an unauthorized user, I want to be able to sign up for the website via a signup form, so that I can access Medium Rare.

### Questions
* Will the user enter a username and an email address to signup?
* Will we confirm their password during signup?
* What routes should we use for signup?
* Where should the user be redirected after signup?
    

### Acceptance Criteria
1. Given that I'm a user who has not signed up yet and
    *When I'm on the /signup route
    *Then there will be a signup form with an email, username, and password field and a "Submit" button to submit the form.
2. When I try to fill out the form with an email or username that already exists with a valid password and press Enter or press the "Submit" button
    *Then at the top of the form, I will see a message User with that email or username already exists.
3. When I try to fill out the form with a valid email, username, and password and press Enter or press the "Sign Up" button
    *Then I will be redirected to the homepage at the / route. 




## See all the Stories
As a user regardless of logged in or not, I want to see all the stories that users have created in Medium Rare as a list on the homepage, so I can read all about delicious food!

### Questions
* Will the user be required to log in to view stories?
    * User will be required to log in or create an account if they want to interact with any content on the app.

### Acceptance Criteria
1. Given that I am a user who is not logged in
    * When I'm on the /stories route
    * Then there will be a form in the navbar asking the user to log in or create an account, meanwhile stories are visible in the main page




## Create a story
As a logged in user, I want to create stories about delicious meat.

### Questions
* Will the user be required to log in to create a story?
    * User will be required to log in or create an account if they want to create a new story.
* Will the user be able to make a story title that has already been used?
    * User will be able to create story titles regardless of whether or not they have been used before.

### Acceptance Criteria
1. Given that I am a user who is logged in
    * When I'm on the /create-stories route
    * Then there will be a form asking me to create a title, story, tags

2. When I try to submit a form creating my new story-----




## Edit a story
As a logged in user, I want to edit stories that belong to me.

### Questions
* What happens when a user tries to edit a story that doesn't belong to them
    * The edit button will not be visible next to stories a user does not own.

### Acceptance Criteria
1. Given that I am a owner of a story
    * When I'm on the /my-stories route
    * Then there will be an edit button located next to each of my stories




## Delete a story
As a logged in user, I want to delete stories that belong to me.

### Questions
* Will a user be able to undo a delete?
    * There will not be a way to undo a delete, immediately after clicking the delete button a div will appear asking the user to confirm their decision.

* Where should the user go to delete a story?
    * User will navigate to /my-stories 'a' link in the navbar to delete stories or have the option to delete if their story is viewable on the main /stories route.

### Acceptance Criteria
1. Given that I'm a logged in user
    *When I try to delete my post
    *Then the post will be deleted from the database


