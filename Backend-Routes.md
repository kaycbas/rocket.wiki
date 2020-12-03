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
* `DELETE` `/api/articles/:id` - delete an article
### `saves`
* `POST` `/api/articles/:article_id/saves` - saves an article
* `PATCH` `/api/saves/:save_id` - edits the save relationship between user and article
* `DELETE` `/api/articles/:article_id/saves` - un-saves and article
### `favorites`
* `POST` `/api/articles/:article_id/favorites` - favorites an article
* `DELETE` `/api/articles/:article_id/favorites` - un-favorites and article