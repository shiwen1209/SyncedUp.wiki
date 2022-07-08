## HTML
`GET` / - `StaticPagesController#root`

## API Endpoints
### users
`GET /api/users` - returns the user information of displayed chirps and for the User Search feature
`POST /api/users` - sign up
session
`POST /api/session` - log in
`DELETE /api/session` - log out

### connections
`GET /api/connections`
`POST /api/connections`
`DELETE /api/connections/:id`

### posts
`GET /api/posts` - returns relevant posts (filtered by data/params)
`GET /api/posts/:id` - returns post
`POST /api/posts` - creates a post
`PATCH /api/posts/:id` - edit a post
`DELETE /api/posts/:id` - remove a post
### likes
`POST /api/likes` - like a post
`DELETE /api/likes/:id` - unlike a post

### comments
`POST /api/comments` - comment on a post
`DELETE /api/comments/:id` - delete a comment
`PATCH /api/comments/:id` - update a comment

### jobs
`GET /api/jobs`
`GET /api/job/:id`

### notifications
`GET /api/notifications`


### messages
`GET /api/messages` - returns all messages
`GET /api/messages/:id` - return a message
`POST /api/messages` - creates a message
`PATCH /api/messages/:id` - edit a message
`DELETE /api/messages/:id` - remove a message


## BONUS
### companies

### company follows

### company people
