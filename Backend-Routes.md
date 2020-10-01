## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users/:id` - returns a user
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `videos`
* `GET /api/videos` - returns relevant videos (filtered by `data`/`params`)
* `GET /api/users/:id/videos` - returns videos uploaded by specific user
* `GET /api/videos/:id` - returns a video
* `POST /api/videos` - creates a video
* `PATCH /api/videos/:id` - edits a video
* `DELETE /api/videos/:id` - deletes a video

### `comments`
* `GET /api/videos/:video_id/comments` - returns comments relative to video
* `POST /api/videos/:video_id/comments` - creates a comment on specific video
* `DELETE /api/comments/:id` - deletes a comment
* `PATCH /api/comments/:id` - edits a comment

### `likes`
* `POST /api/videos/:video_id/like` - likes a video
* `POST /api/videos/:video_id/unlike` - unlikes a video
* `POST /api/videos/:video_id/dislike` - dislikes a video
* `POST /api/videos/:video_id/undislike` - undislikes a video
* `POST /api/videos/:video_id/changelike` - switches status of the like (like <=> dislike)

### `views`
* `POST /api/videos/:video_id/addview` - adds a view to a video

### `subscriptions`
* `POST /api/user/:user_id/subscriptions` - subscribe to a user
* `DELETE /api/user/:user_id/subscriptions` - unsubscribe from a user