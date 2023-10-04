# Frontend routes and components

* `/`
   * `NavBar`
   * `RecipeIndex`
      * `RecipeItem` — a tile
      * `RecipeHScroll`
   * `Footer`
* `/:topicName`
   * `TopicIndex`
      * `HeroBar`
      * `RecipeItem`
* `/:recipeName`
   * `SessionForm` — show pages trigger new session, if none
   * `RecipeShow`
      * `RecipeItem`
   * `NoteForm`
   * `NoteIndex`
* `/recipeBox/:userId`
   * `RecipeIndex`
      * `RecipeItem`
   * `RecipeBoxNav`
* `/search/:searchTerm`
   * `RecipeItem`