# Postgres Database Schema

## `users`
 | column name      | data type | details         |
 |------------------|-----------|-----------------|
 | `id`             | integer   | unique, indexed, primary key, not null |
 | `username`       | string    | unique, indexed, not null              |
 | `passowrd_digest`| string    | not null                               |
 | `session_token`  | string    | unique, indexed, not null              |
 | `created_at`     | datetime  | not null                               |
 | `updated_at`     | datetime  | not null                               |

- index on `id, unique: true`
- index on `username, unique: true`
- index on `session_token, unique: true` 
- `has_many :articles`
- `has_many :likes`
- `has_many :follows`
- `belongs_to :follow`

## `articles`
| articles      | data type | details                 |
|---------------|-----------|-------------------------|
| `id`          | integer   | not null, primary key, unique, indexed, unique |
| `title`       | string    | not null, unique, indexed, unique |
| `body`        | text      | not null                |
| `author_id`   | integer   | unique, indexed         |
| `topics`      | string    | array: true, default: []
| `created_at`  | datetime  | not null                |
| `updated_at`  | datetime  | not null                |
- `author_id` references `users`
- index on `author_id`
- index on `title`
- index on `id`
- `belongs_to :author`
- `has_many :likes`

## `likes`
| column name     | data type | details               |
|------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key, indexed                      |
| `liker_id`   | integer   | not null, indexed    |
| `article_id` | integer   | not null, indexed |
| `created_at`  | datetime  | not null                |
| `updated_at`  | datetime  | not null                |

- `liker_id` references `users`
- `article_id` references `articles`
- `belongs_to :liker`
- `belongs_to :article`

## `follows`
| column name     | data type | details |
|-------------|-----------|---------|
| `id`          | integer   | not null, primary key, indexed          |
| `follower_id` | integer   | not null, indexed        |
| `followed_id` | integer   | not null, indexed        |
| `created_at`  | datetime  | not null                |
| `updated_at`  | datetime  | not null                |
- `follower_id` references `users`
- `followed_id` references `users`
- `belongs_to :follower`
- `belongs_to :followed`