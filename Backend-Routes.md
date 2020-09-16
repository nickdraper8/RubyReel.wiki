## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users` - returns relevant users (filtered by `data`/`params`)
* `GET /api/users/:id` - returns a user
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `videos`
* `GET /api/videos` - returns relevant videos (filtered by `data`/`params`)
* `GET /api/videos/:id` - returns a video
* `POST /api/videos` - creates a video
* `PATCH /api/videos/:id` - edits a video
* `DELETE /api/videos/:id` - deletes a video

### `comments`
* `GET /api/videos/:video_id/comments` - returns comments relative to video
* `POST /api/videos/:video_id/comments` - creates a comment on specific video
* `DELETE /api/comments/:id` - deletes a comment

### `likes`
* `POST /api/video/:video_id/likes` - like a video
* `DELETE /api/video/:video_id/likes` - unlike a video
* `POST /api/comments/:comment_id/likes` - like a comment
* `DELETE /api/comments/:comment_id/likes` - unlike a comment

## `subscriptions`
* `POST /api/user/:user_id/subscriptions` - subscribe to a user
* `DELETE /api/user/:user_id/subscriptions` - unsubscribe from a user