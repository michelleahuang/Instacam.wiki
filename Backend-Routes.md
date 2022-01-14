# Backend Routes

## HTML
* `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users` - returns user information/profile
* `POST /api/users` - signs up a new user

### `session`
* `POST /api/session` - log in 
* `DELETE /api/session` - log out

### `posts`
* `GET /api/posts` - returns relevant posts
* `GET /api/posts/:id` - returns one specific post
* `POST /api/posts` - creates/uploads a post
* `PATCH /api/posts/:id` - edit/update a post
* `DELETE /api/posts/:id` - remove/delete a post

### `likes`
* `POST /api/likes` - like a post
* `DELETE /api/likes/:id` - unlike a post

### `comments`
* `POST /api/comments` - comment on a post
* `DELETE /api/comments/:id` - delete a comment on a post