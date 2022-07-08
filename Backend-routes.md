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
- `GET /api/users/:userId/connections/` (Get all connections)
- `GET /api/users/:userId/connections/:connectionId` (Get a single connection)
- `POST /api/users/:userId/connections/` (Create a connection)
- `DELETE /api/users/:userId/connections/:connectionId` (Delete a connection)

### posts
- `GET /api/users/:userId/posts/` (Get all posts)
- `GET /api/users/:userId/posts/:postId` (Get a single post and associated comments and associated likes)
- `POST /api/users/:userId/posts/` (Create a post)
- `PATCH /api/users/:userId/posts/:postId` (Update a post)
- `DELETE /api/users/:userId/posts/:postId` (Delete a post)

### comments
- `POST /api/users/:userId/posts/:postId/comments` (Create a comment)
- `PATCH /api/users/:userId/posts/:postId/comments/:commentId` (Update a comment)
- `DELETE /api/users/:userId/posts/:postId/comments/:commentId` (Delete a comment)

### postLikes
- `POST /api/users/:userId/posts/:postId/likes` (Create a like)
- `DELETE /api/users/:userId/posts/:postId/likes/:likeId` (Delete a like)

### commentLikes
- `POST /api/users/:userId/posts/:postId/comments/:commentId/likes` (Create a like)
- `DELETE /api/users/:userId/posts/:postId/comments/:commentId/likes/:likeId` (Delete a like)

### messages
- `GET /api/users/:userId/messages` - returns all messages
- `GET /api/users/:userId/messages/messageId` - return a message
- `POST /api/users/:userId/messages`  - creates a message
- `PATCH /api/users/:userId/messages/messageId` - edit a message
- `DELETE /api/users/:userId/messages/messageId` - remove a message
