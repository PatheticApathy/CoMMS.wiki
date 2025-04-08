[User API documentation](https://app.swaggerhub.com/apis-docs/louisianatechunivers/user-api/1.0)
<br>
## Config
The host can be set in the .env file in /backend under the name USER_HOST
 and the database under the name USER_DB

## Proxy
The user server acts as a proxy for all other services the name space for these proxies are listed below all with appropriate host keys in the .env file. These will be locked unless the requester has appropriate permissions via there authorization token.

* /geo: this proxy handles geodata and is backed by a Nominatim. When dockerized, we will use our own instance of Nominatim

* /material: is the proxy route for the material api

* /map: currently this is a WIP but it will host the OSM map


## Route orchestration

The routes administration can be controlled by the routes.yaml file

The method and roles can be locked down as attributes of the route