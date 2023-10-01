# Sample state

```
{
  recipes: {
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