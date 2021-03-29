# Register
As an unregistered user, I want to be able to sign up via a sign-up form.
When I'm on the sign-up page (/signup)
* I would like to be able to enter my first name, username, last name, email and password on a form.
* I would like the website to log me in upon successful sign-up.
* When I enter invalid data on the sign-up form, I would like the website to inform me of the validations I failed to pass and to refill input fields (except for password).

# Log In
As a registered user, I want to be able to log in via a login form.
When I am at the login page (/login)
* I would like to be able to enter my credentials which will be my email and password.
* I would like to be redirected to the home page upon successful login.
* When I enter invalid credentials, I would like to be notified of the invalid login attempt.

# Log Out
As a logged in user, I want to be able to sign out
* I want to be able to click my profile icon in the navigation bar and see a dropdown menu appear with the option to log out.
* Upon successful logout, I want to be directed to the homepage.

# Demo User
As an unregistered user, I want to be able to browse the site and see the functionality without signing up.
* On the login page and sign up page, I want to be able to click 'Continue as Guest' and be signed in as a guest.
* Upon successful login, I want to be redirected to the homepage.

# Home View
As a signed in user, I want to have access to the home view page (/home-view)
* I want to see a list of each group I am a part of.
* Each group should have a name, a calendar, to-do list and message board.
    * Upon clicking the group name, I want to be taken to the group's page.
    * Upon clicking the calendar, to-do list, or message board, I want to be taken to the respective page within that group's page.
* I want a button that allows me to create a new group.

# Create Group
As a signed in user, I want to be able to create a new group (/create-group)
* I want to be give the group a name.
* I want to be able to invite other members to the group via their first/last name or username.

# Group Page
As a signed in user, I want to have access to group pages that I am a part of (/group/id)
* I want to have access to the calendar, to-do list and message board
* Upon clicking the calendar, to-do list or message board, I want that section to expand
* I want to be able to invite new group members to the group.

# Calendar Page
As a signed in user, I want access to calendar pages for groups I am a part of.
* The calendar should give me an option to edit/delete an entry and add a new entry.
* Each entry should have a title and date.

# To-Do Page
As a signed in user, I want access to To-Do pages for groups I am a part of.
* The to-do list should give the option to mark a task as completed.
* The to-do list should give the option to add new tasks.
* The to-do list should give the option to add a new task group.
* The to-do list should give the option to delete a task or task group.
    
# Message Board
As a signed in user, I want access to the Message Board page for groups I am a part of.
* I want to be able to add a new message to the board.
* I want to be able to reply to messages on the board.