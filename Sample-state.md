# Sample state

* At any one time, there is a maximum of one user signed in
* The `savedRecipes` pertain to the current user

``` javascript
{
  entities: {
    recipes: {
      1: {
        id: 1,
        name: "My mom's brisket",
        author: "Nancy",
        blurb: "Brisket, the notoriously tricky food to make: a tough cut of meat that needs to be cooked for ages until tender. And who's recipe and marinades are best? Don't even get us started. However, this developer's mom clearly makes the best, hands down. The secret recipe? Only two simple ingredients.",
        ingredients: ["12 lb. brisket", "4 jars cocktail sauce", "5 packets French onion mix", "3 yellow onions", "5 carrots", "5 stalks of celery", "Salt and pepper"],
        yield: "1 brisket",
        cookTime: "36 hours",
        preparation: ["Place the brisket in your baking pan and rub with French onion soup mix, then cover in cocktail sauce.", "Put baking pan in the fridge and let brisket marinate overnight.", "10 hours before serving, preheat oven to 250 degrees."],
        tags: ["dinner"],
      }
      2: {
        id: 2,
        name: "Chocolate Babka",
        author: "Melissa Clark",
        blurb: "Baking a chocolate babka is no casual undertaking. The Eastern European yeast-risen coffee cake has 14 steps and takes all day to make. But the results are worth every sugarcoated second – with a moist, deeply flavored brioche-like cake wrapped around a dark fudge filling, then topped with cocoa streusel crumbs."
        ingredients: ["1/2 cup whole milk", "1 package active dry yeast", "4 1/4 cups of all purpose flour", "1 1/2 teaspoons fine sea salt", "1 teaspoon vanilla extract", "1 teaspoon grated lemon zest", "1/2 teaspoon freshly grated nutmeg"],
        cookTime: "2 hours, plus 4 hours for rising",
        yield: "2 loaves",
        preparation: ["Prepare the dough: In a small saucepan or a bowl in the microwave, warm the milk until it’s lukewarm but not hot (about 110 degrees). Add yeast and a pinch of sugar and let sit for 5 to 10 minutes, until slightly foamy.", "In an electric mixer fitted           with the dough hook, or in a food processor, mix together flour, ⅓ cup sugar, the salt, the vanilla, the lemon zest (if using) and the  nutmeg. (If you don't have a mixer or processor, use a large bowl and a wooden spoon.) Beat or process in the yeast mixture and eggs  until the dough comes together in a soft mass, about 2 minutes. If the dough sticks to the side of the bowl and doesn’t come together,  add a tablespoon more flour at a time until it does, beating very well in between additions."],
        tags: ["dessert", "brunch"],
      }
    }
    notes: {
      1: { 
        id: 1, 
        body: "No way! MY mom makes the best brisket!",
        name: "Gulliver",
        userId: 2, 
        recipeId: 1,
        createdAt: "2023-10-13T21:07:05.052Z"
      }
    }
    savedRecipes: {
      1: {
        id: 1,
        userId: 1,
        recipeId: 1,
        cooked: true
      }
      2: {
        id: 2,
        userId: 1,
        recipeId: 2,
        cooked: false
      }
    }
  ratings: {
    1: {
      id: 1,
      user_id: 2,
      recipe_id: 1, 
      rating: 4
    }
  }
  }
  ui: {
    loading: true/false,
    modal: true/false
    modalType: "signin/login"
  }
  errors: {
    login: ["Incorrect username or password combination."],
    emptyNote: ["Recipe notes cannot be empty."]
  }
  session: { 
    user : {
      id: 1,
      email: 'julia@email.com'
     }
   }
}
```