# Landing Pages

## Welcome Page
The Welcome Page is the first page the user sees. It features a title that welcomes the user to the app with a subtitle stating the app's full name. It also features an overview of what the app is designed for, and a button that redirects the user to the Login Page.

## Login Page
The Login Page is accessed from the Welcome Page. It has input fields for Username and Password. A button is pressed to login and if successful, creates a token that marks the user as logged in, and redirects to the dashboard. There is also a link to the Signup Page underneath the button.

## Signup Page
The Signup Page is accessed from the Login Page. It has input fields for Username, Password, Confirm Password, Email, and Phone. A button is pressed to signup and if successful, creates a new user, creates a token that marks that user as logged in, and redirects to the dashboard. There is also a link to the Login Page underneath the button.

# Dashboard
The dashboard of the app otherwise known as the home page shows a card that correlates with the user's current jobsite. It displays the jobsite's name, address, and most recently created material. Beneath the user's jobsite it also lists the other jobsites that are a part of the same company as the user.

## Jobsites Page
The jobsite page displays a map of the user's current jobsite, drawing a polygon around the site's bounds. It also drops markers onto the site to show the location and information about each of the materials found there. These pins will all briefly show, then any pins too close will be hidden. Zooming in will reveal all pins. Tapping these pins will reveal specific information about the materials stored in that location.

## Materials Page
The materials page is the hub for all material-related actions. Users are greeted with a list of materials, which they can click to get more details, like logs. They can also perform actions on the material, like deleting, adding more, or checking out.
Almost the same experience as the web, with the added benefit of taking pictures with your camera.

## Contacts Page
The contacts page displays a list of all the relevant users in relation to the current user. It lists everyone that is in the same company or same jobsite. Each user has a card that lists their username, first and last name, email, and phone number. The page also supports searching with an input box at the top of the page that filters the listed users based on what was inputted.

## Profile Page
Displays user's Username, Name, Email, and Phone. There is a button to Edit Profile, which redirects to the Edit Profile Page, and a button to Logout, which deletes the token and redirects to the Welcome Page.

## Edit Profile Page
Has input fields for user's Username, First name, Last name, Email, and Phone. There is a button to go back to the Profile Page, which redirects to the Profile Page, and a button to Save Changes, which updates the user with the information in the input fields and redirects to the Profile Page.

