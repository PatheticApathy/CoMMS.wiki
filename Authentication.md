# Authentication
Authentication is largely handled by functions, handlers, and database calls. Cookies are used to maintain persistent authorization.
## Logging In
Logging into an account will require a username and password to be passed through the login page.
The login function will take this info and certify that the user is in the database, then check the password against stored hashes.
If the login information is correct a cookie will be created to certify the login.
## Logging out
The logout button on the account will call the log out function, removing the cookie that certifies the account is logged in, then moves the user back to the login page.