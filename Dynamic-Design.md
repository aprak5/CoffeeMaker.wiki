### Scenario Description: 
In our scenario, we are adding an ingredient to the inventory. The ingredient has a unique name and has a positive integer for the amount. The ingredient is successfully added to the inventory and is saved in the database to be used in recipes later. There are two alternate flows for this scenario. One occurs if the name of the ingredient is not unique. The other occurs if the amount is not a positive integer. In both of those flows the ingredient is not added to the inventory or saved to the database.

***

### Design Explanation:
Our design starts off by getting the inventory. There is only one instance of the inventory and if we are going to add an ingredient to it, we need to gain access to it first. Then, we use the findByName() method in Ingredient Service to check if there is already an ingredient with the same name. If it does not return null, then there is already an ingredient in the inventory with the same name. In this case, the ingredient is not added and control goes back to the front end. If it does return null, the name of the ingredient is valid. Next, we use the checkAmount() method in Ingredient to check if the given amount for the ingredient is valid. If the given amount is not a positive integer, this method will return false. If the method returns false, the ingredient is not added and control goes back to the front end. If it returns true, the amount is valid. In this case, since both the name and the amount of the ingredient are valid, it can be added to the inventory. So, we add the ingredient to the inventory then we use the save() method that Ingredient Service inherits from Service to save the ingredient to the database to be used later. Finally, control is returned to the front end so that the user can do something else with the system.


***

### Sequence Diagram:
![](https://github.ncsu.edu/aprak5/CSC326_Spring2022OBPT/blob/main/images/SequenceDiagram.png?raw=true)