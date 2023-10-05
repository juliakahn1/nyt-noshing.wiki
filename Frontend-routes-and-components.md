# Frontend routes and components

* `/`
   * `NavBar`
   * `RecipeIndex`
      * `RecipeItem` (a tile)
      * `RecipeHScroll`
   * `Footer`
* `/topic/:topicName` (accessed from NavBar category)
   * `TopicIndex`
      * `HeroBar`
      * `RecipeItem`
* `/recipe/:recipeName`
   * `SessionForm` (show pages trigger new session modal, if none)
   * `RecipeShow`
      * `RecipeItem`
   * `NoteForm`
   * `NoteIndex`
* `/recipeBox/:userId`
   * `RecipeBoxIndex`
      * `RecipeItem`
   * `RecipeBoxNavBar`
* `/search/:searchTerm`
   * `RecipeItem`