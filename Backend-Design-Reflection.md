<h1> Implementation Decisions </h1>

* We added a method in Recipe and Inventory called getIngredient(). It takes the name of an ingredient and returns the Ingredient in the Recipe or Inventory with that name. This was used to make testing a little easier.

* We also added another constructor to Ingredient. This constructor takes a name as a String and an integer amount.

* We also added a new class in the controllers package called APIIngredientController. It handles the API behavior of an ingredient such as adding, editing, and deleting.

* We also decided to embed/combine addIngredientRecipe.html/removeIngredientRecipe.html into addRecipe.html.

* Decided to embed/combine editSelectedRecipe.html into editRecipe.html.

<h1> Reflection </h1>

<p> The recipe design as part of my team's design greatly influenced my individual design since a lot of the components from my design were already in the team design, so I had very little to add on to my team's design. As part of the UC2/UC7 requirements, a lot of the Recipe class had to be changed. The changes in UC4/UC5 were very little compared to this, so this was greatly reflected in my design. The only difference between my design and my team's design was a PUT endpoint in APIRecipeController to edit the recipe (called editRecipe). Other than this, all the major design components are covered in my team's design. </p>