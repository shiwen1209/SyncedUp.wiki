## HTML
`GET` / - `StaticPagesController#root`

## API Endpoints
### users
- `GET /api/users/userId` - User's show page that returns the user profile information including the following:
  * User title, position, about me and location info
  * User associated experiences
  * User associated educations
  * User associated connections
- `POST /api/users` - sign up
  * User enter email and password to sign up 
session
- `POST /api/session` - log in
- `DELETE /api/session` - log out

### connections
- `GET /api/connections`
- `POST /api/connections`
- `DELETE /api/connections/:id`

### posts
- `GET /api/posts` - returns relevant posts (filtered by data/params)
- `GET /api/posts/:id` - returns post
- `POST /api/posts` - creates a post
- `PATCH /api/posts/:id` - edit a post
- `DELETE /api/posts/:id` - remove a post

### likes
- `POST /api/likes` - like a post
- `DELETE /api/likes/:id` - unlike a post

### comments
- `POST /api/comments` - comment on a post
- `DELETE /api/comments/:id` - delete a comment
- `PATCH /api/comments/:id` - update a comment

### messages
- `GET /api/messages` - returns all messages
- `GET /api/messages/:id` - return a message
- `POST /api/messages` - creates a message
- `PATCH /api/messages/:id` - edit a message
- `DELETE /api/messages/:id` - remove a message
