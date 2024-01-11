## `users`
- `GET /api/users/id:` - returns the user information for the user matching the id parameter
- `POST /api/users` - signs up a user and logs them in
- `PATCH /api/users/:id` - allows a user to edit their account information (requires logged in, can only edit their own user information)

## `session`
- `POST /api/session` - sign user in 
- `DELETE /api/session` - sign user out

## `articles` 
- `GET /api/articles` - returns all of the articles in the database
- `GET /api/article/:id` - returns a single article matching the id parameter
- `GET /api/articles?topic` - returns a list of articles pertaining to the search query
- `POST /api/articles` - create a new article (requires logged in)
- `PATCH /api/article/:id` - update an existing article (requires logged in, only the author of the article can update it)
- `DELETE /api/profile/:id` = delete the article matching the id parameter (requires logged in, only the author of the article can delete it)

## `follows`
- `POST /api/follows` - create a new follow (requires logged in)
- `DELETE /api/follow/:id` - remove a follow (requires logged in)

## `likes`
- `POST /api/likes` - create a new like (requires logged in)
- `DELETE /api/like/:id` - remove a like (requires logged in)