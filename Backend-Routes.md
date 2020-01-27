# Backend Routes
## HTML
* `GET StaticPagesController#root`

## API Endpoints
### Users
* `GET /api/users` returns all users
* `GET /api/users/:id` returns specific user data
* `POST /api/users` creates new user

### Session

* `POST /api/session` log in user
* `DELETE /api/session` log out user

### Posts
* `GET /api/posts` returns all posts
* `GET /api/users/:user_id/posts` returns posts made by user
* `POST /api/posts` creates new post
* `DELETE /api/posts/:post_id` deletes post
* `PATCH /api/posts/:post_id` updates post

### Comments
* `GET /api/posts/:post_id/comments` returns all comments for specific post
* `POST /api/comments` create new comment
* `DELETE /api/comments/:comment_id` delete comment
* `PATCH /api/comments/:comment_id` update comment

### Friends
* `GET /api/users/:user_id/friends` returns all friends for specific user
* `POST /api/users/:user_id/friends` create new friendship