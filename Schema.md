# Postgres database schema

**To add:**
How to incorporate the `recipes_in_boxes` join table between `recipes` and `recipe_boxes`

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
| `calculated_rating`        | integer       | not null                  |
| `tags`          | string        | not null                  |
| `image_url`     | string        | not null                  |
| `created_at`    | datetime      | not null                  |
| `updated_at`    | datetime      | not null                  |

* `has_many :saves`
* `has_many :notes`
* `has_many :ratings`
* Images stored in AWS

### `saved_recipes`

| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | bigint        | not null, primary key |
| `cooked`        | boolean       | not null              |
| `recipe_id`     | bigint        | not null, indexed, foreign key|
| `user_id`       | bigint        | not null, indexed, foreign key|
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |
|                 |               |                       |

* `belongs_to :user`
* `belongs_to :recipe`
* `unique index on :recipe_id and :user_id` (so recipe cannot be saved more than once)


### `users`

| **column name**   | **data type** | **details**                |
|-------------------|---------------|----------------------------|
| `id`              | bigint        | not null, primary key      |
| `email`           | string        | not null, indexed, unique  |
| `password_digest` | string        | not null                   |
| `recipe_box_id`   | bigint        | not null, indexed, foreign key|
| `session_token`   | string        | not null, indexed, unique  |
| `created_at`      | datetime      | not null                   |
| `updated_at`      | datetime      | not null                   |

* `has_many :notes, dependent: :destroy`
* `has_many :saved_recipes, dependent: :destroy`
* `has_many :recipes, through: :saved_recipes`
* `has_many :ratings`

### `notes`

| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | bigint        | not null, primary key |
| `body`          | text          | not null              |
| `user_id`       | bigint        | not null, indexed, foreign key|
| `recipe_id`     | bigint        | not null, indexed, foreign key|
| `created_at`      | datetime      | not null                   |
| `updated_at`      | datetime      | not null                   |

* `belongs_to :recipe`
* `belongs_to :user, dependent: :destroy`

### `rating`

| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | bigint        | not null, primary key |
| `user_id`       | bigint        | not null, indexed, foreign key|
| `recipe_id`     | bigint        | not null, indexed, foreign key|
| `rating`        | integer       | not null, indexed, foreign key, between 1-5 |
| `created_at`    | datetime      | not null                   |
| `updated_at`    | datetime      | not null                   |

* `belongs_to :recipe`
* `belongs_to :user, dependent: :destroy`
