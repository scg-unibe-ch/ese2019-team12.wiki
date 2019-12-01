The smoketests for the REST API are performed with the tool cURL.

## General Stuff
The requests have the following form:

`curl -X METHOD -H "Content-Type: application/json" ... localhost:3000/route`

### Authentication
If the route under test requires authentication, the following header has to be added:

`curl -X METHOD -H "Content-Type: application/json" **-H "Authorization: Bearer $token"** ...`

where `$token` must be a valid json web token.

### Data transmissions
Data must be transmitted with JSONs:
`curl ... -d '{"d1": 123, "d2": "hello"}'

General JSON rules apply. Be aware that it is necessary for the JSON to be wrapped within `''`.

## Getting a JSON Web Token

### Create a user
Note: The created user will automatically have the role `User` assigned. Admins can only be assigned by Admins.

* Method: POST
* Route: `/users`
* Data: username, email, firstname, lastname, bio, password

`curl -X POST -H "Content-Type: application/json" -d '{"username": "hansueli", "email": "ueli@chaesubrot.ch", "firstname": "ueli", "lastname": "chaeser", "bio": "Data Science PHD in MIT", "password": "muchcreative"}' localhost:3000/users`

* Reply:
  - Success: The Data we just sent (200).
  - Failure: Internal Error (500). This will occur if invalid Data has been transmitted.

### Login

* Method: POST
* Route: `/session/login`
* Data: login (username or email), password

`curl -X POST -H "Content-Type: application/json" -d '{"login": "hansueli", "password": "muchcreative"}' localhost:3000/session/login`

* Reply:
  - Success: jwt, our user data (200).
  - Failure: login failed (401).

## Service routes

### Creating a Service

* Method: POST
* Route: `/services`
* Data: title, description, price, array of tags: [tag1, tag2, ..]

`curl -X POST -H "Content-Type: application/json" -H "Authorization: Bearer $token" -d '{"title": "niceservice", "description": "free ice cream throwers", "price": "2", "tags": ["cream", "morecream", "more"]}' localhost:3000/services`

* Reply:
  - Success: Created (201)
  - Failure: Internal Server Error (500)

### Loading all Services

* Method: GET
* Route: `/services`

`curl -X GET -H "Content-Type: application/json" localhost:3000/services`

* Reply:
  - Success: JSON with all services (200)
  - Failure: Internal Server Error (500)

### Loading specific Services

* Method: GET
* Route: `/services/:id`

`curl -X GET -H "Content-Type: application/json" localhost:3000/services/2`

* Reply:
  - Success: JSON with specific service
  - Failure: Internal Server Error (500)

### Load all services from a specific user

* Method: GET
* Route: `/services/user/:id`

`curl -X GET -H "Content-Type: application/json" localhost:3000/services/user/3`

Reply:
  - Success: JSON with all services from the given user
  - Failure: Internal Server Error (500)

### Update a service

* Method: PUT
* Route: `/services/:id`
* Data (Optional): title, description, price, array of tags: [tag1, tag2, ..]

`curl -X PUT -H "Content-Type: application/json" -H "Authorization: Bearer $token" -d '{"title": "niceservice", "description": "paid ice cream throwers", "price": "7500", "tags": ["huehue", "morecream", "more"]}' localhost:3000/services`

* Reply:
  - Success: Accepted (202)
  - Failure: Internal Server Error (500)

## Event routes

### Creating an event

* Method: POST
* Route: /events
* Data: name, description, date (sqlite value)

`curl -X POST -H "Content-Type: application/json" -H "Authorization: Bearer $token" -d '{"name": "projectx", "description": "learning period", "date": "2019-01-01 00:00:00+00:00"}' localhost:3000/events`

### See all events

* Method: GET
* Route: /events

`curl -X GET -H "Content-Type: application/json" -H "Authorization: Bearer $token" localhost:3000/events`

### Update an event / add a service to event

* Method: PUT
* Route: /events/:id

`curl -X PUT -H "Content-Type: application/json" -H "Authorization: Bearer $token" -d '{"name": "projectx", "description": "icecream festival", "services": [1, 2]}' localhost:3000/events/1`
