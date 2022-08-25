# Task Flows
## Scenario 1 (Blue Circle)
1.) User clicks Add Recipe. The system switches to the add recipe page view. 

2.) User enters the name and price of the recipe into the provided fields. The name and price are both valid for the recipe.

3.) User clicks Add Ingredient. The system switches to the add ingredient to recipe page view.

4.) User selects the ingredient to add to the recipe from the drop down menu of available ingredients. User also enters a valid amount.

5.) User clicks Add Ingredient. The system switches back to the add recipe page view.

6.) The user clicks Add Recipe. The system returns the user to the main menu.

## Scenario 2 (Green Triangle)
1.) User clicks Add Recipe. The system switches to the add recipe page view.

2.) User enters the name of a recipe already in the database. They also enter a valid price.

3.) User clicks Add Ingredient. The system switches to the add ingredient to recipe page view.

4.) User selects the ingredient to add to the recipe from the drop down menu of available ingredients. User also enters a valid amount.

5.) User clicks Add Ingredient. The system switches back to the add recipe page view.

6.) The user clicks Add Recipe. The system shows an error window with the message "A recipe with this name has already been added. Please choose a different name.".

## Scenario 3 (Yellow Diamond)
1.) User clicks Add Recipe. The system switches to the add recipe page view.

2.) User enters the name and price of the recipe into the provided fields. The name and price are both valid for the recipe.

3.) The user clicks Add Recipe without adding any ingredients. They system shows an error window with the message "A recipe must have at least one ingredient to be added.".

***

# Wireframe
![](https://github.com/aprak5/CSC326_Spring2022OBPT/blob/main/images/Wireframe_UC2.png?raw=true)
***

# Design Explanation

On the wireframe above, the blue circles indicate scenario 1. For scenario one, the user clicks "Add Recipe" on the main menu page and then clicks "Add Ingredient" on the Add Recipe page at least once and fills out the ingredient fields on the Add Ingredient to Recipe page. The user then clicks "Add Ingredient" on the Add Ingredient to Recipe and fills out the recipe fields on the Add Recipe page. When the user clicks "Add Recipe" on the Add Recipe page, they end up back at the main menu page. On the wireframe above, the green triangles indicate scenario 2. For scenario two, the user clicks "Add Recipe" on the main menu page and then clicks "Add Ingredient" at least once, filling out all required fields on the Add Ingredient to Recipe and Add Recipe pages. The name of the recipe is the same as one already in the system, so an error message is displayed on the Add Recipe page. On the wireframe above, the yellow diamonds indicate scenario 3. For scenario three, the user clicks "Add Recipe" on the main menu page and then fills out the Name and Price fields on the Add Recipe page. The user then clicks "Add Recipe" and an error message is displayed on the Add Recipe page. Each page for UC2 has sufficient white space around each form feature (buttons, labels, tables, drop-downs, etc...) to provide the user with a clear, balanced interface. We aligned each feature to make sure the user finds the forms adequately organized and aesthetically pleasing. Another feature of the forms is the prioritization of user interactivity over user entry (shown by more buttons and other interactive features over textboxes). This will help minimize errors encountered in the program. In the text entry fields the maximum entry is up to 15 characters (that displays in the textbox with out overflowing/scrolling). The overall maximum character entry limit for the textbox is stated in the assumptions section below. Each feature in the forms are usable in at least one scenario, and this helps satisfy the requirements stated in the scenarios above. 

***

# Requirements Assumptions
1.) We are assuming that an ingredient must be in the inventory to be added to the recipe.

2.) We are assuming that all ingredient names will be 10 characters or less, so they will fit in the ingredients table on the add recipe page view.

3.) We are assuming that the recipe name will be 15 characters or less.

4.) We are assuming that the ingredient amount will be 15 digits or less.

5.) We are assuming that the price will be 15 digits or less.
