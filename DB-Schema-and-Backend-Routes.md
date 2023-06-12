## DB Schema
***

![](https://i.imgur.com/yCdeC6A.png)

## Backend Routes
***

### Users
`GET /api/users`
* Returns information for all users

`GET /api/users/<int:id>`
* Returns information for one user

### Auth
`GET /api/auth`
* Returns information for logged-in user

`POST /api/auth/login`
* Logs in a user

`DELETE /api/auth`
* Logs out a user

`POST /api/auth/signup`
* Signs a new user up

