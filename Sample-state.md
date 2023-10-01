# Sample state

```
{
  recipes: {
    1: {
      id: 1,
      name: "My mom's brisket",
      author: "Nancy",
      blurb: "Brisket, the notoriously tricky food to make: a tough cut of meat that needs to be cooked for ages until tender. And who's 
        recipe and marinades are best? Don't even get us started. However, this developer's mom clearly makes the best, hands down. The secret 
        recipe? Only two simple ingredients.",
      ingredients: "",
      cook_time: 30,
      preparation: ["Place the brisket in your baking pan and rub with French onion soup mix, then cover in cocktail sauce.", "Put baking pan 
        in the fridge and let brisket marinate overnight.", "10 hours before serving, preheat oven to 250 degrees."],
      rating: 4.76,
      tags: ["dinner"]
    }
    2: {
      id: 2,
      name: "Chocolate Babka",
      author: "Melissa Clark",
      blurb: "Baking a chocolate babka is no casual undertaking. The Eastern European yeast-risen coffee cake has 14 steps and takes all day 
        to make. But the results are worth every sugarcoated second – with a moist, deeply flavored brioche-like cake wrapped around a dark 
        fudge filling, then topped with cocoa streusel crumbs."
      ingredients: "",
      cook_time: 4,
      preparation: ""
      rating: 4.98,
      tags: ["dessert", "brunch"]
    }
  }
  notes: {
  }

  users: {
    1: {
      id: 1,
      email: "example@email.com",
      recipeBoxId: 1
    },
    2: {
      id: 2,
      email: "anotherexample@email.com",
      recipeBoxId: 2
    }
  }

  ui: {
    loading: true/false,
    modal: true/false
  }
  errors: {
    login: ["Incorrect username or password combination."],
    emptyNote: ["Recipe notes cannot be empty."]
  }
  session: { currentUserId: #}
}
```