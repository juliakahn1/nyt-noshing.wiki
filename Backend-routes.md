# Backend routes

## HTML 

* `GET /` - `StaticPagesController#FrontendIndex`

## API endpoints

### `recipes`

* `GET /api/recipes` returns all recipes for Recipe Search feature
   * for recipes in recipe boxes, use `recipes_in_boxes` association/joins table
* `GET /api/recipes/:id` single recipe show page
   * for notes on a single recipe, use the association with `notes` table


### `users`

* `GET /api/users/:id` shows user's saved recipes in Recipe Box (maybe custom route?) 
* `POST /api/users` sign up

### `saved_recipes`

* `POST /api/saved_recipes` adds a recipe to a user's Recipe Box
* `DELETE /api/saved_recipes/:id` removes recipe from a user's Recipe Box

### `notes`

* `POST /api/notes/` creates a note
* `PATCH /api/notes/:id` edits a note
* `DELETE /api/notes/:id` deletes a note

### `session`

* `GET /api/session` restore session
* `POST /api/session` log in
* `DELETE /api/session` log out