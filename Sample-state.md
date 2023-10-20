# Sample state

* At any one time, there is a maximum of one user signed in
* The `savedRecipes` pertain to the current user

``` javascript
{
  recipes: {
    1: {
      id: 1,
      name: "Hard boiled egg",
      author: "Julia",
      avgRating: 3,
      numRatings: 6,
      currentUserRating: 1,
      blurb: "Perfect for a quick breakfast or combining with something. Tuna salad, let's say.",
      ingredients: ["12 eggs"],
      yield: "12 eggs",
      cookTime: "7 minutes, plus water boiling",
      preparation: ["Fill a pot with a lot of water and place over high heat until boiling.",
        "Gently place eggs in the water and turn heat down to medium-low.",
        "Let eggs simmer for 7 minutes, and remove from water immediately to place in ice bath until cooled."],
      tags: ["breakfast"],
    }
  }
  notes: {
    1: { 
      id: 1, 
      body: "I'm allergic to eggs.",
      name: "Yolko",
      userId: 2, 
      recipeId: 1,
      createdAt: "2023-10-13T21:07:05.052Z"
    }
  }
  savedRecipes: {
    1: {
      id: 1,
      cooked: true
      recipe: {
        id: 1,
        name: "Hard boiled egg",
        author: "Julia",
        avgRating: 3,
        numRatings: 6,
        currentUserRating: 1,
        blurb: "Perfect for a quick breakfast or combining with something. Tuna salad, let's say.",
        ingredients: ["12 eggs"],
        yield: "12 eggs",
        cookTime: "7 minutes, plus water boiling",
        preparation: ["Fill a pot with a lot of water and place over high heat until boiling.",
          "Gently place eggs in the water and turn heat down to medium-low.",
          "Let eggs simmer for 7 minutes, and remove from water immediately to place in ice bath until cooled."],
        tags: ["breakfast"],
      }
    }
  }
  modals: {
    signin: null,
    login: true,
    sidePanel: null
  }
  errors: {
    login: ["Incorrect username or password combination."],
    emptyNote: ["Name cannot be empty."]
  }
  session: { 
    user : {
      id: 1,
      email: 'demouser@email.com'
     }
   }
}
```