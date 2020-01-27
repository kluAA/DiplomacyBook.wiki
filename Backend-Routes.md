# Backend Routes
## HTML
* `GET StaticPagesController#root`

## API Endpoints
### Users
* `GET /api/users` returns all users
* `GET /api/users/:id` returns specific user data
* `POST /api/users` creates new user

### Session

`* POST /api/session` log in user
`* DELETE /api/session` log out user

### Posts
`* GET /api/posts` returns all posts
`* GET /api/:user_id/post` returns posts made by user

### Comments
* GET /api/