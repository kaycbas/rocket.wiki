# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
* `POST /api/users` - sign up
* `GET /api/users/:id` - retrieve the user information
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `articles`
* `GET` `/api/articles` - get all articles (optionally filtered by params)
* `GET` `/api/articles/:id` - get article details by id
* `POST` `/api/articles` - create a new article
* `PATCH` `/api/articles/:id` - edit article relationship with user (i.e. saved, archived, favorited)
* `DELETE` `/api/articles/:id` - delete an article