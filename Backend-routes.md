# Backend routes

## API endpoints

### `recipes`

* `GET /api/recipes` returns all recipes for Recipe Search feature
   * for recipes in recipe boxes, use `recipes_in_boxes` association/joins table
* `GET /api/recipes/:id` single recipe show page
   * for notes on a single recipe, use the association with `notes` table


### `users`

* `POST api/users` sign up

### `recipe_boxes`

* `GET /api/recipeboxes/:id` single recipe box for one user

### `recipes_in_boxes`

* `POST /api/recipesinboxes` adds recipe to a user's Recipe Box
* `DELETE /api/recipesinboxes/:id` removes recipe from a user's Recipe Box

### `notes`

* `POST /api/notes/` creates a note
* `PATCH /api/notes/:id` edits a note
* `DELETE /api/notes/:id` deletes a note

### `session`

* `GET /api/session` restore session
* `POST /api/session` log in
* `DELETE /api/session` log out