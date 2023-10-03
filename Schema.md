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
| `rating`        | integer       | not null                  |
| `tags`          | string        | not null                  |
| `image_url`     | string        | not null                  |
| `created_at`    | datetime      | not null                  |
| `updated_at`    | datetime      | not null                  |

* `has_many :recipe_boxes`
* `has_many :notes`
* Images stored in AWS


### `recipe_boxes`

| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | bigint        | not null, primary key |
| `user_id`       | bigint        | not null, indexed, foreign key|
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |

* `has_many :recipes`
* `belongs_to :user`


### `recipes_in_boxes`

| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | bigint        | not null, primary key |
| `cooked`        | boolean       | not null              |
| `recipe_id`     | bigint        | not null, indexed, foreign key|
| `recipe_box_id` | bigint        | not null, indexed, foreign key|
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |
|                 |               |                       |

* `has_many :recipes_inside` 
* `has_many :box_origins`
* `unique index on :recipe_id and :recipe_box_id` (so recipe cannot be added to a recipe box more than once)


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

* `has_many :comments, dependent: :destroy`
* `has_one :recipe_box, dependent: :destroy`
* `has_many :recipes_saved, through: :recipe_box, source: :recipes_inside` (from `user` table => `recipe_boxes table` => `recipes_in_boxes' table) 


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