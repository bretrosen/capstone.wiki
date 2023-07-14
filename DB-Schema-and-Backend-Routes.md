## DB Schema

![](https://i.imgur.com/gTHwway.png)

## Backend Routes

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

`GET /api/auth/logout`
* Logs out a user

`POST /api/auth/signup`
* Signs a new user up

`GET /api/auth/unauthorized`
* Returns unauthorized message for failed authentication

### Reviews
`GET /api/reviews`
* Returns information for all reviews

`GET /api/reviews/<int:id>`
* Returns information for a single review

`GET /api/reviews/current`
* Returns information for all reviews of logged-in user

`POST /api/reviews/new`
* Creates a new review

`PUT /api/reviews/<int:id>`
* Edits an existing review

`DELETE /api/reviews/<int:id>`
* Deletes an existing review

### Professors
`GET /api/profs`
* Returns information for all professors

`GET /api/profs/<int:id>`
* Returns information for a single professor

`POST /api/profs/new`
* Creates a new professor

`PUT /api/profs/<int:id>`
* Edits an existing professor

`DELETE /api/profs/<int:id>`
* Deletes an existing professor

### Courses
`GET /api/courses`
* Returns information for all courses

`GET /api/courses/<int:id>`
* Returns information for a single course

`POST /api/courses/new`
* Creates a new course

`PUT /api/courses/<int:id>`
* Updates an existing course

### Debates

`GET /api/debates/`
* Returns information for all debates

`GET /api/debates/<int:id>`
* Returns information for a single debate

`POST /api/debates/new`
* Creates a new debate

### Debate Topics

`GET /api/debate_topics/`
* Returns information for all debate topics

`POST /api/debate_topics/new`
* Creates a new debate topic


