# Material API
The material API is the interface layer for interacting with material database.

The host can be set in the .env file in the /backend directory under the name MATERIAL_HOST
 and the database under the name MATERIAL_DB
# Routes 
Api route documentation can be found [here](https://app.swaggerhub.com/apis/CJW041/material-tracker_api/1.0#/)

## Security
The material API itself has limited security, because it is meant to be ran behind a reverse-proxy.
You can use the material API from the /material route on the user API.
To use the material API this way you would need to be verified as a registered user however.

## Constraints
The Material API has constraints that the user API must be running to get the Jobsite and user id for adding material, and checkout/checkin logs.