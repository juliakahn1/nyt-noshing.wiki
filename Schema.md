# Postgres database schema

### `recipes`

| **column name** | **data type** | **details**               |
|-----------------|---------------|---------------------------|
| `id`            | bigint        | not null, primary key     |
| `name`          | string        | not null, indexed, unique |
| `author`        | string        | not null,                 |
| `blurb`         | text          | not null,                 |
| `ingredients`   | text          | not null                  |
| `cook_time`     | string        | not null                  |
| `preparation`   | text          | not null                  |
| `rating`        | integer       | not null                  |
| `tags`          | string        | not null                  |
| `created_at`    | datetime      | not null                  |
| `updated_at`    | datetime      | not null                  |

* `has_many :recipe_boxes`
* `has_many :comments`

### `users`

| **column name**   | **data type** | **details**                |
|-------------------|---------------|----------------------------|
| `id`              | bigint        | not null, primary key      |
| `email`           | string        | not null, indexed, unique  |
| `password_digest` | string        | not null                   |
| `recipe_box_id`   | bigint        | not null, indexed, uniqued |
| `session_token`   | string        | not null, indexed, uniqued |
| `created_at`      | datetime      | not null                   |
| `updated_at`      | datetime      | not null                   |

* `has_many :comments`
* `has_one :recipe_box`

### `recipe_boxes`

| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | bigint        | not null, primary key |
| `user_id`       | bigint        | not null, unique      |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |

* `belongs_to :user`

### `comments`

| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | bigint        | not null, primary key |
| `body`          | text          | not null              |
| `user_id`       | bigint        | not null              |
| `recipe_id`     | bigint        | not null              |

* `belongs_to :recipe`
* `has_one :user`