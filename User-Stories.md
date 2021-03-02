## Login

As an **unauthorized user**, I want to **be able to login to the website via
a form**, so that I can **access my private information**.

### Questions

- Will the user enter a username or an email address to login?
  - User will login via email and password
- What routes should we use for login?
  - User will login via `/login` route
- Where should the user be redirected after login?
  - User will be redirected to the `/` homepage
- Will we allow OAuth authentication via a third party?
  - Not yet -- maybe in a future story
- What happens if the user doesn't exist yet?
  - Display the message ```Invalid Login :( please try again.```
- What happens if the user enters the wrong password?
  - Display the message ```Invalid Login :( please try again.```
- Should this story include allowing a user to reset their password?
  - Not yet -- maybe in a future story
- Should logging in use session-based or use token-based authentication?
  - We will use token-based auth for now

### Acceptance Criteria

1. **Given** that I'm a logged-out user and
   - **When** I'm on the `/login` route
   - **Then** there will be a login form with an email and password field and a
     "Login" button to submit the form.
2. **When** I try to fill out the form with an invalid email and password
   combination and press Enter or press the "Login" button
   - **Then** at the top of the form, I will see a red message
     `Invalid Login :( please try again.`
3. **When** I try to fill out the form with an email that doesn't exist in the
   system and press Enter or press the "Login" button
   - **Then** at the top of the form, I will see a red message
     `Invalid Login :( please try again.`
4. **When** I try to fill out the form with a valid email and password and press
   press Enter or press the "Login" button
   - **Then** I will be redirected to the homepage at the `/` route.
5. **Given** that I am a logged-in user
   - **When** I refresh the homepage at the `/` route
   - **Then** I will still be logged in
6. **Given** that I am a logged-out user
   - **When** I try to navigate to the homepage at the `/` route
   - **Then** I will be redirected to the `/login` route

## Signup

As an **unauthorized user**, I want to **be able to sign up for the website
via a signup form**, so that I can **access Bluebird**.

### Questions

- Will the user enter a username and an email address to signup?
- Will we confirm their password during signup?
- What routes should we use for signup?
- Where should the user be redirected after signup?
- Will we allow OAuth authentication via a third party?
- What happens if the user with the username or email already exists?
- What happens if the user enters the wrong password confirmation?

### Acceptance Criteria

1. **Given** that I'm a user who has not signed up yet and
   - **When** I'm on the `/signup` route
   - **Then** there will be a signup form with an email, username, and password
     field and a "Sign Up" button to submit the form.
2. **When** I try to fill out the form with an email or username that already
   exists with a valid password and press Enter or press the "Sign Up" button
   - **Then** at the top of the form, I will see a red message
     `User with that email or username already exists.`
3. **When** I try to fill out the form with a password shorter than 6 characters
   and press Enter or press the "Sign Up" button
   - **Then** at the top of the form, I will see a red message
     `Password must be at least 6 characters long.`
3. **When** I try to fill out the form with a valid email, username, and
   password and press Enter or press the "Sign Up" button
   - **Then** I will be redirected to the homepage at the `/` route.
4. **Given** that I am a user that just signed up
   - **When** I refresh the homepage at the `/` route
   - **Then** I will still be logged in


## View Plates

As a **logged-in user**, I want to **see all my plates made
in EasyMeals as a grid on the profile page**, so that I can **create a balanced nutrition plan**.

### Questions

- Who will be able to see the plates?
  - Only the user who created the plates
- How will the plates look on the page? 
  - Each plate will be displayed inside of a grid 

### Acceptance Criteria

1. **Given** that I'm a user who is authenticated
   - **When** I'm on the `/profile` route
   - **Then** there will be a grid layout with every plate.


## Create a Plate

As a **logged-in user**, I want to **create a plate via a form on the create plate page**, so that I can **access it later on my profile**.

### Questions

- Who will be able to create a plate?

- How does a user create a plate?
  - Filling out the create plate form and clicking submit
- Can the user make more than one plate?
  - Yes, a user can make any amount of plates
- How will the user know the plate has been created?
  - A success message, "Your plate has been created", will be displayed with a link to the user profile


1. **Given** that I'm a user who is unauthenticated
   - **When** I want to create a plate
   - **Then** I must sign up or login 
2. **Given** that I'm a user who is authenticated
   - **When** I was to create a plate
   - **Then** I must select a recipe for each food group and click the submit button 
3. **Given** that I'm a user who is authenticated
   - **When** I have created a plate and clicked submit
   - **Then** The plate appears on the profile page 

## Delete a Plate

As a **logged-in user**, I want to **be able to delete my own plate**, so that I
can **remove a plate I no longer wish to use and see on my profile page**.

### Questions

-Who is able to delete a plate?
  - The user who created the plate 

1. **Given** that I'm a user who is authenticated
   - **When** I want to delete a plate
   - **Then** I must go to my profile page and click the delete button by the plate 


## User Profile Page

As a **logged-in user**, I want to **be able to see all my plates and saved plates**, so that I can **browse through t all of my meal plans and add them to the calendar as needed*.


###Questions
- Who is able to access the user profile?
  - Only the logged in user is able to access their own profile page

## Calendar

As a **logged-in user**, I want to **add plates to my calendar**, so that I can **plan out my meals to fit with my schedule*.

### Questions
- How will the user access the calendar?
  - The calendar can be accessed in the navigation menu and through the profile page
- Who can access the calendar?
  - Only the logged in user can access the calendar

1. **Given** that I'm a user who is authenticated
   - **When** I want to see my calendar
   - **Then** I must click on the calendar link from the navigation menu 
2. **Given** that I'm a user who is authenticated 
   - **When** I want to add a plate to my calendar
   - **Then** I must click the date and select from my plates 
