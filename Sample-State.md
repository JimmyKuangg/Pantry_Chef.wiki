```
{
  categories: [
    { 
      id: 1,
      name: 'Breakfast'
    },
    { 
      id: 2,
      name: 'Lunch'
    },
    ...
  ],
  errors: {
    session: [
      {
        nousername: 'Username field is required'
      },
      ...
    ]
  },
  ingredients: [
    {
      id: 1,
      name: 'Egg'
    },
    { 
      id: 2,
      name: 'Tomato'
    },
    { 
      id: 3,
      name: 'Salt'
    },
    ...
  },
  pantries: {
    user: 'demouser',
    ingredients: [
      {
        id: 3
        ingredient: 'Salt'
      },
      {
        id: 5
        ingredient: 'Pepper'
      },
      ...
    ]
  },
  recipes: [
    { 
      id: 1.
      name: 'Shakshuka',
      author: 'demouser',
      cookTime: '30 minutes',
      calories: '350',
      ingredients: [
        {
          id: 3,
          ingredient: 'Salt'
        },
        ...
      ],
      categories: [
        'Breakfast',
        'Entree',
        ...
      ],
      steps: [
        'Start by blanching your tomatoes in boiling water ...",
        ...
      ],
  ],
  session: {
    isLoggedIn: true,
    user: {
      username: 'demouser',
      id: 1
    }
  },
  ui: {
    modal: 'createRecipe',
    sideMenu: true
  }
}
```
