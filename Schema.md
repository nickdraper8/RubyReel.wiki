## `users`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `videos`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| title       | string    | not null                  |
| body        | string    |                           |
| uploader_id | integer   | not null, indexed         |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |
* `uploader_id` references `users`
* index on `uploader_id`

## `likes`
| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| id               | integer   | not null, primary key          |
| is_like?         | boolean   | not null, default: false       |
| liker_id         | integer   | not null, indexed, foreign key |
| likeable_id      | integer   | not null, indexed, foreign key |
| likeable_type    | string    | not null, indexed              |
| created_at       | datetime  | not null                       |
| updated_at       | datetime  | not null                       |
* `liker_id` references `users`
* `likeable_id` references `videos` or `comments` depending on `likeable_type`
* index on `[:liker_id, :likeable_id, :likeable_type], unique: true`
* `is_like?` can only be `true` if it is a like, and `false` if it is a dislike

## `comments`
| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| id                | integer   | not null, primary key          |
| content           | string    | not null                       |
| video_id          | integer   | not null, indexed, foreign key |
| author_id         | integer   | not null, indexed, foreign key |
| created_at        | datetime  | not null                       |
| updated_at        | datetime  | not null                       |
* `video_id` references `videos`
* `author_id` references `users`
* index on `video_id`
* index on `author_id`

## `subscriptions`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| creator_id    | integer   | not null, indexed, foreign key |
| subscriber_id | integer   | not null, indexed, foreign key |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |
* `creator_id` references `users`
* `subscriber_id` references `users`
* index on `[:creator_id, :subscriber_id], unique: true`

## `views`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| video_id    | integer   | not null, indexed, foreign key |
| ip_address  | string    | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* `video_id` references `videos`
* `ip_address` references a specific ip_address that visited a videos show page
* controller logic only allows views on the same video with the same ip address to be created every 30 seconds to prevent spam