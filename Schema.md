# Database Schema
### `Users`
|   Column Name   | Data Type |          Details          |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
### `Articles`
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| title       | string    | not null              |
| url         | string    | not null              |
| content     | text      | not null              |
| discover    | boolean   | not null              |
## `Saves`
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null              |
| article_id  | integer   | not null              |
| archived    | boolean   | not null              |
| favorited   | boolean   | not null              |
