# Database Schema
### `users`
|   Column Name   | Data Type |          Details          |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* Index on `username, unique: true`
* Index on `email, unique: true`
* Index on `session_token, unique: true`
### `articles`
| Column Name | Data Type | Details                  |
|-------------|-----------|--------------------------|
| `id`          | integer   | not null, primary key    |
| `title`       | string    | not null, indexed        |
| `content`     | text      | not null                 |
| `article_url` | string    | not null, indexed, unique|
| `featured`    | boolean   | not null                 |
* Index on `title`
* Index on `article_url, unique: true`
### `saves`
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `user_id`     | integer   | not null, indexed     |
| `article_id`  | integer   | not null, indexed     |
| `archived`    | boolean   | not null              |
* Joins table linking Users and Articles
* Index on `[user_id, article_id], unique: true`
* Index on `article_id`
### `favorites`
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `user_id`     | integer   | not null, indexed     |
| `article_id`  | integer   | not null, indexed     |
* Joins table linking Users and Articles
* Index on `[user_id, article_id], unique: true`
* Index on `article_id`
## Bonus
### `tags`
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `label`     | string   | not null, indexed     |
| `author_id`  | integer   | not null, indexed     |
* Index on label
* Index on author_id
### `taggings`
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `tag_id`     | integer   | not null, indexed     |
| `article_id`  | integer   | not null, indexed     |
* Joins table between tags and articles
* Index on `[tag_id, article_id], unique: true`
* Index on `article_id`