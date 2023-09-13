### Overview:
Some of the changes my team made to the class diagrams include the addition of the Ingredient class, IngredientService class, and the IngredientRepository interface. We also made alterations to the already included Recipe and Inventory classes. I, individually, changed the APIRecipeController class.

***

### APIRecipeController Java Class:
The only functionality missing in the previous version of the APIRecipeController class was the ability to edit the recipe; it already had the ability to create, delete, and access recipe(s). I added the editRecipe() method to ensure this could be done with ease. This method would take the parameters needed for the construction of the updated recipe and update a given recipe with the given updated recipe.

***

### Ingredient Java Class:
The attributes of an Ingredient object include a long field to store the id for database purposes, a string to store the ingredient's name, and an int to store the amount of units needed of that ingredient. The class also includes methods for setting these fields and checking that the units are valid. The class has an equals() method to ensure no duplicate ingredients are being added to the inventory and a toString method to help with testing and frontend display.

***

### Recipe Java Class:
A big change we made to the recipe class was the removal of the milk, chocolate, sugar, and coffee fields and the removal of the set methods for each ingredient. With the addition of the Ingredient class, Recipe objects can be simplified by reducing redundant methods and storing the Recipe ingredients in a List instead of individual fields that would be hard to program without knowing ahead of time what and how many ingredients will be needed for each Recipe. The removed fields were replaced with a single List for Ingredient objects. This design decision allows the user to have as many or as little ingredients for each recipe as they need. The removed setMilk, setChocolate, etc. methods were replaced with a single addIngredient method that takes in a name and amount for an Ingredient object to be created and added to the stored List. This makes the design more efficient by combining several redundant methods into one. Along with the addIngredient method, a removeIngredient and an updateIngredient method were added. These methods are for editing a recipe's Ingredient objects.

***

### Inventory Java Class:
The Inventory class was changed by the removal of the milk, coffee, chocolate, and sugar Integer attributes that were replaced my a single List called ingredients. This way the Inventory can hold a changing number of Ingredients and does not need to have them all listed out beforehand. We also added a method to called checkIngredient that takes in an Ingredient parameter and checks if it is valid. This method replaced the checkCoffee, checkChocolate, checkMilk, and checkSugar methods. This replacement helps to reduce having multiple methods with similar functionality. The two other changes we made to the Inventory class were the addIngredient and updateInventory methods. The addIngredient method takes in a string and int to be used to create an Ingredient object that will be added to the Inventory's list of Ingredients. The updateInventory method takes in an Ingredient object and an int amount to add units to that specific Ingredient in the Inventory.

***

![](https://github.ncsu.edu/engr-csc326-spring2022/csc326-OBPI-214-19/blob/main/images/M2_Individual_Static.png?raw=true)