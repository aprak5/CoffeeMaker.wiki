* We added a method in Recipe and Inventory called getIngredient(). It takes the name of an ingredient and returns the Ingredient in the Recipe or Inventory with that name. This was used to make testing a little easier.

* We also added another constructor to Ingredient. This constructor takes a name as a String and an integer amount.

* We also added a new class in the controllers package called APIIngredientController. It handles the API behavior of an ingredient such as adding, editing, and deleting.