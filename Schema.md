Schema
```javascript
// Category
{
	Name: ‘Chinese’,
	Recipes: {
		1. { ShaksukaId },
		2. { OtherRecipeId}
        }
}


// Recipe

{
	Id: 1,
	Name: ‘shakshuka’,
	Ingredients: {
		Salt: [1, “cup”, saltId],
		Papper: [1, “cup”, pepperId]
        },
        Steps: {
                1: ‘Cook It’
                2: ‘Eat it’’
        },
        photoUrl: “potatoes.com/shakshuka”,
        cookTime: “10 HOURS”,
        Calories: 100 kcal,
        Description: ‘Stuff from North Africa’’,
        Categories: ‘Whatever Shakshuka is’,
        Author Id: 1,
}


// Ingredients
{
	Id: 1
	Name: ‘Salt’,
	Category: ‘Spices’
	PhotoUrl: ‘saltysalts.com/salt’,
}

// Pantry 
{
	Id: 1
	Salt: [5, pounds, saltId],
	Pepper: [6, buckets, pepperId]
}

// Users 
{
	Id: 1,
	firstName: ‘Jimmy’,
	lastName: ‘Kuang’,
	photoUrl: ‘person.com/person’,
	pantryId: 1,
	favorites: [recipe1Id, recipe2Id],
	recipePreferences: [‘keto’, ‘chinese’]
}
```