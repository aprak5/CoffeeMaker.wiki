## UC4
### Scenario Description: 
In the given scenario, we are editing a recipe, which the user chooses from the frontend. The recipe has a unique name, has a positive integer for the price, and has a list of ingredients. Any fields changed in the given recipe and is saved in the database to be used in recipes later. There are four alternate flows for this scenario. One occurs if the price of the recipe is not positive. Another occurs if the units are not a positive integer. Another occurs when the recipe cannot be saved since another user deleted it. The last occurs when the user tries to save the recipe with no ingredients. In all of those flows, the recipe is not saved to the database.

***

### Design Explanation:
The design starts off by getting the inventory. There are many instances of the recipe class and if the user is going to edit it, the user needs to gain access to it first. To do so, the design accesses the recipe's name, which the is the updated recipe, which the user wants saved. Therefore, we use the findByName() method in RecipeService to check if there is already a recipe with the same name. If it returns null, then there is not a recipe in the database with the same name (possibly because another user has deleted it). In this case, the recipe is not updated and control goes back to the front end. If it does not return null, the name of the recipe is valid. Next, we use the updateRecipe() method in Recipe to check/update if the given recipe for the current Recipe (in the database) is valid. If the given price is not a positive integer, this method will return an exception. This will also happen if the units of the ingredient is not a positive integer or if the recipe has no ingredients. If the method returns an exception, the ingredient is not added and control goes back to the front end. If it returns void, the units and price and number of ingredients are valid. In this case, since all fields of the recipe are valid, it can be updated in the database. So, we update the recipe to the database then we use the save() method that Recipe Service inherits from Service to save the recipe to the database to be used later. Finally, control is returned to the front end so that the user can do something else with the system.


***

### Sequence Diagram:
![](https://github.ncsu.edu/engr-csc326-spring2022/csc326-OBPI-214-19/blob/main/images/M2_Individual_Dynamic.png?raw=true)

## UC7
### Scenario Description: 
In our scenario, we are adding an ingredient to the inventory. The ingredient has a unique name and has a positive integer for the amount. The ingredient is successfully added to the inventory and is saved in the database to be used in recipes later. There are two alternate flows for this scenario. One occurs if the name of the ingredient is not unique. The other occurs if the amount is not a positive integer. In both of those flows the ingredient is not added to the inventory or saved to the database.

***

### Design Explanation:
Our design starts off by getting the inventory. There is only one instance of the inventory and if we are going to add an ingredient to it, we need to gain access to it first. Then, we use the findByName() method in Ingredient Service to check if there is already an ingredient with the same name. If it does not return null, then there is already an ingredient in the inventory with the same name. In this case, the ingredient is not added and control goes back to the front end. If it does return null, the name of the ingredient is valid. Next, we use the checkAmount() method in Ingredient to check if the given amount for the ingredient is valid. If the given amount is not a positive integer, this method will return false. If the method returns false, the ingredient is not added and control goes back to the front end. If it returns true, the amount is valid. In this case, since both the name and the amount of the ingredient are valid, it can be added to the inventory. So, we add the ingredient to the inventory then we use the save() method that Ingredient Service inherits from Service to save the ingredient to the database to be used later. Finally, control is returned to the front end so that the user can do something else with the system.


***

### Sequence Diagram:
![](https://github.com/aprak5/CSC326_Spring2022OBPT/blob/main/images/SequenceDiagram.png?raw=true)