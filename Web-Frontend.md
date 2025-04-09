# Landing Pages

## Welcome Page
The Welcome Page is the first page the user sees. It features a title that welcomes the user to the app with a subtitle stating the app's full name. It also features an overview of what the app is designed for, and a button that redirects the user to the Login Page.

## Signup Page
The Signup Page is accessed through the login page. It has five information fields: email, phone number, username, password, and confirm password. When all are filled out, the user can click signup to make an account. It creates a token that marks the user as logged in.

## Login Page
The Login Page is accessed directly after the Welcome Page. It has two information fields: username and password. When both are filled out, the user can click login to login to their account. It creates a token that marks the user as logged in.

# Dashboard
The dashboard shows the current user's jobsite and the other jobsites under the same company as them. The address and the most recent addition to the jobsite are shown under each of them and the user's jobsite links to the jobsite page when clicked.

## Jobsite Page
The jobsite page is access via sidebar, under "Your Jobsites". This page includes a map of the jobsite, marked with pointers indicating and listing information about the specific materials located on the jobsite.

### Jobsite Map
The jobsite map centers on a selected point for the jobsite's location, then draws the bounds of the jobsite. It attempts to find the bounds via Nominatim based on the latitude and longitude of the given point, but if it cannot find it it defaults to a generalized 100x100 meter square. After this it places material pins based on the latitude and longitude associated with each of them, and these markers provide information about the materials, such as their name, ID, type, and quantity.

## Contacts page
The Contacts page can be navigated to by going to the navigation bar and clicking contacts, or through the jobsite page. The page displays a table of all the user that share a company or jobsite with the current user. It provides their username, first name, last name, company, site, role, email, and phone number. Above the table is a search bar that takes in a text input that filters the users to match what was inputted. When the search button is clicked it updates the table to include only the filtered users.
Print button and download a csv of the data are now on the top right of the table.

### Contacts Profile
Clicking on a user in the table on the contacts page brings up a popup that represents that contact's profile. This popup contains the contact's profile picture, username, name, email, and phone number.

## Admin page
The Admin page can be navigated to by going to the navigation bar and clicking admin. The page can only be viewed by an admin. The page displays a table of all the users with their username, email, phone number, company, site, and role. Above the table are input boxes that allow the user to filter the table. The admin can delete a user, change the company, site, and role of a user. Once the switch table button is pressed, the table switches to a material table. That allows for filtering of the materials, adding a new material, and deleting a material.
Print button and download a csv of the data are now on the top right of the table.

## Material page
The material page is where users can view materials assigned to their specific Jobsite.
Download a csv of the data is now a button on the top right of the table.

### More Actions
By clicking more options which opens a popup where users can inspect existing material and checkout logs
Users can checkin/checkout material, add more to the stock of materials, and delete a material form this pop-up.
<br>
**UPDATE**: users must now include a picture on checkin and checkout

### Add actions
At the bottom right of the screen, there is a plus which brings up another menu where you can add materials and logs for existing materials.
<br>
**UPDATE**: You have the option to add picture to materials now.


## Profile

The Account dropdown menu shows options for Profile and Logout deletes the token and redirects to the Welcome Page.

The Profile is accessed by pressing the Account button on the dashboard, then pressing the Profile button on the Account popup. It brings up a popup that displays the user's profile picture, username, name, email, and phone number. There is a button in the lower right of the popup that goes to Edit Profile.

Edit Profile is accessed by pressing the Edit Profile button on the Profile popup. It brings up a popup above the Profile popup that allows the user to edit their profile picture, username, name, email, and phone number. Currently does not change currently logged in user.


# Frontend APi routes

There is one forntend api route "/api/picture" this route is only used to download files as blobs to the front-end public folder for storage of material pictures.

