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
- `GET /api/users/:userId/connections/` (Get all connections for one user)
- `GET /api/connections/:id` (Get a single connection)
- `POST /api/connections/` (Create a connection)
- `GET /api/connections/:id` (Delete a connection)

### posts
- `GET /api/posts/` (Get all posts)
- `GET /api/posts/:id` (Get a single post and associated comments and associated likes)
- `POST /api/posts/` (Create a post)
- `PATCH /api/posts/:id` (Update a post)
- `DELETE /api/posts/:id`  (Delete a post)

### comments
- `POST /api/comments` (Create a comment)
- `PATCH /api/comments/:id` (Update a comment)
- `DELETE /api/comments/:id` (Delete a comment)

### likes
- `POST /api/likes` (Create a like)
- `DELETE /api/likes/:id` (Delete a like)

### messages
- `GET /api/users/:userId/messages` - returns all messages
- `GET /api/users/:userId/messages/messageId` - return a message
- `POST /api/users/:userId/messages`  - creates a message
- `PATCH /api/users/:userId/messages/messageId` - edit a message
- `DELETE /api/users/:userId/messages/messageId` - remove a message
