# User Authentication
## Sign Up
* As a new user, I want to be able to sign up for an account so that I can create reviews for places.

* When logged out, I should see a "Get started" button next to the "Log in" button.
* Upon clicking the Get started button, I should be directed to a form to sign up.
* The page should include a form asking for the user's first name, last name, and email.
* The email validation should check for the '@' symbol and a domain.
* All fields are required for successful signup.
* There should be red error messages for each input if they do not pass validation.
* Upon successful sign-up, I should be logged in and redirected to the home page.

## Log in
* As a registered user, I want to be able to log in to my account securely.


* Upon clicking the "Log in" button, a modal pop-up should open that prompts for the Email Address and Password input boxes.
* In the log-in modal, there is a button with the label "Demo User". Upon clicking this "Demo User" button, the user will be logged into the "demo" account.
* I should be able to enter my email and password to log in.
* If email does not exist in the database or the password is wrong, there should be an error message in red text that says 'Email and/or password credentials are invalid'.
* If email or password does not pass validations, error messages should show below input after user tries to submit
* After successful login, I should be redirected to the home page.


## Log out
As a logged-in user, I want the ability to log out of my account to ensure the security of my information.

* User profile in the navigation bar should have a dropdown menu containing full name, email, and a log out button
* After logging out, I should be redirected back to the home page

# Google Places API Search
As a logged-in user, I should be able to search for nearby establishments using the Google Places API

* There should be a search bar in the navigation bar for logged in users
* I should be able to search for a place by name and return results
* All returned places should display their name and formatted address
* Places that are already added as a workshop should display in search results with their average review rating
* Places that are not considered workshops should have a "+" button indicating thatI can create a workshop with this record

