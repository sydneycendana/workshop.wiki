# User Authentication
## Sign Up
* As a new user, I want to be able to sign up for an account so that I can create reviews for workshops.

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

# Google Places API
## Google Place Autocomplete API Search
As a logged-in user, I should be able to search for nearby establishments using the Google Place Autocomplete API

* There should be a search bar in the navigation bar for logged in users
* I should be able to search for a place by name and the search bar should try to autocomplete my input
* All returned places should display their name
* If I found the place I am looking for, I can click into it to retrieve more details

## Google Place Details API Search
After searching for a place using Google's Autocomplete API, I can select one of the search results

* When selected, if the place is already an added workshop, I should be redirected to the specific workshop details page
* If the place is not yet a workshop, a modal should open with more information
* The displayed information should include the name, formatted address, and phone number
## Google Place Autocomplete API Search
As a logged-in user, I should be able to search for nearby establishments using the Google Place Autocomplete API

* There should be a search bar in the navigation bar for logged in users
* I should be able to search for a place by name and the search bar should try to autocomplete my inpiut
* All returned places should display their name
* There should be a "+" button in the modal indicating that I can add add it as a workshop

# Workshops
## Workshop Search
Any user can search for workshops closest to them

* On the home page, there will be a prompt 'Find workshops near me' with an input to put in a town, city, or postal code
* This search functionality will use the Google Place Autocomplete API
* The returned results will show workshops within a 25 mile radius of the address input
* The returned results will be ordered by nearest

### Create
* As a logged in user, I can create a workshop that I find using the Google Places API search
* In order to create a workshop, I also need to be the first to leave a review
* The created workshop information should include a business name, formatted address, phone number, and status

### Read
* Any user can find and read the information and reviews about a workshop by using the home page workshop search feature
* When workshops are returned from the search, they should show a preview image, the name, and their review icons with ratings averaging from all reviews
* The rating decimal numbers will be red if it is less than 2.5, orange if 2.6-4.0, and green if 4.1-5.0
* Clicking into a workshop will open a new page showing more details including the address, phone number, reviews, and images

### Delete
* Only a moderator of the application can delete a workshop
* Deleting a workshop will remove it from the workshop search feature

# Reviews
### Create
* As a logged in user, I can add a review for a workshop
* A review will include a rating 1-5 about the wifi, pet friendliness, noise level as well as a description for added notes
* The ratings are required fields and should show error messages if I try to submit without inputs
* I can only add one review per workshop

### Read
* Any user can find and read reviews about a workshop
* The wifi, pet friendliness, and noise level scales will have icons with a decimal number rating

### Update
* As the owner of a review, I can edit the fields and resubmit
* The fields should already be filled in with prior inputs when going to edit

### Delete
* As the owner of a review, I can delete the review

# Review Images
### Create
* As a logged in user, I can optionally add an image to my review
* If it is the first added photo, it will be the preview photo for the workshop
* The file endings must be .jpeg, .jpg, or .png
* If the images do not meet validations, error messages will be shown

### Read
* Any user can view the images associated with a workshop

### Update
* As the owner of a review, I can edit the images I added

### Delete
* As the owner of a review, I can delete the review images

# Votes
### Create
* As a logged in user, I can choose to like or dislike a review depending on if I found it helpful
* If I like a review, the like icon will turn green indicating that I have voted already
* If I dislike a review, the like icon will turn red indicating that I have voted already
* I can only add one vote per review

### Read
* Any user can view the votes associated with a review
* The like and dislike icon should show a number above them, indicating the number of votes it has received
* Votes can be positive or negative numbers

### Update
* As the owner of a vote, I can choose to click the opposite button to change my vote
* On an update, the vote number will change

### Delete
* As the owner of a vote, I can click the colored like/dislike icon to remove it
* On delete, the vote number will change



