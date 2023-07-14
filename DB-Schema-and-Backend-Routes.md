## DB Schema

![](https://i.imgur.com/ebygtbL.png)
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

`DELETE /api/auth`
* Logs out a user

`POST /api/auth/signup`
* Signs a new user up

### Reviews
`GET /api/reviews`
* Returns information for all reviews

`GET /api/reviews/<int:id>`
* Returns information for a single review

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

`POST /api/profs`
* Creates a new professor

`PUT /api/profs/<int:id>`
* Edits an existing professor

`DELETE /api/profs/<int:id>`
* Deletes an existing professor

### Debates
`GET /api/debates/<int:id>`
* Returns information for a single debate

`POST /api/debates`
* Creates a new debate

### Courses
`GET /api/courses`
* Returns information for all courses

`GET /api/courses/<int:id>`
* Returns information for a single course

`POST /api/courses`
* Creates a new course
