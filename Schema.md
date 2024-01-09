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
- 'belongs_to :follow`

-
| Articles      | Data Type | Details         |
|---------------|-----------|-----------------|
| Id            | Integer   | unique, indexed |
| Title         | String    | unique, indexed |
| Body          | Text      |                 |
| Author Id     | Integer   | unique, indexed |

-
| Likes      | Data Type | Details               |
|------------|-----------|-----------------------|
| Id         | Integer   |                       |
| Liker Id   | Integer   | References User Id    |
| Article Id | Integer   | References Article Id |

-
| Follows     | Data Type | Details |
|-------------|-----------|---------|
| Id          | Integer             |
| Follower Id | Integer   |         |
| Followed Id | Integer   |         |