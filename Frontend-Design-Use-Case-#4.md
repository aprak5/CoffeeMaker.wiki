# Task Flows
## Scenario 1 (Blue Circle)
1.) User clicks Edit Recipe. The system switches to the edit recipe page view. 

2.) User selects the recipe to edit from the drop down menu of available recipes.

3.) User clicks Edit Recipe. The system switches to the edit selected recipe page view.

4.) User enters the new invalid price for the recipe in the textbox. 

5.) User clicks Submit. 

6.) The system displays an error message "Please enter a valid price.". The user clicks OK. 

7.) The system switches back to the edit selected recipe page view.

## Scenario 2 (Green Triangle)
1.) User clicks Edit Recipe. The system switches to the edit recipe page view. 

2.) User selects the recipe to edit from the drop down menu of available recipes.

3.) User clicks Edit Recipe. The system switches to the edit selected recipe page view.

4.) User clicks Add Ingredient for the recipe. The system switches to the add ingredient to recipe page view.

5.) User selects the ingredient to add from the drop down menu of available ingredients. User also enters a valid amount and clicks Add Ingredient. The system switches back to the edit selected recipe page view.

6.) User clicks Submit. The system switches back to the edit recipe page view.

7.) The user clicks Submit. 

8.) The system returns the user to the main menu.

## Scenario 3 (Yellow Diamond)
1.) User clicks Edit Recipe. The system switches to the edit recipe page view. 

2.) User selects the recipe to edit from the drop down menu of available recipes.

3.) User clicks Edit Recipe. The system switches to the edit selected recipe page view.

4.) User enters a valid price for the recipe.

5.) User clicks Submit. The system switches back to the edit recipe page view.

6.) The user clicks Submit. 

7.) The system returns the user to the main menu.

***

# Wireframe
![](https://github.ncsu.edu/engr-csc326-spring2022/csc326-OBPI-214-19/blob/main/images/Wireframe_UC4.jpg?raw=true)
***

# Design Explanation

On the wireframe above, the blue circles indicate scenario 1. For scenario one, the user clicks "Edit Recipe" on the main menu page and then selects the recipe to edit from the dropdown on the Edit Recipe page. The user then clicks "Edit Recipe" on the Edit Recipe. The user then enters an invalid price on the Edit Selected Recipe page and clicks "Submit". An error message is displayed and the user clicks "OK". When the user clicks "OK" on the error dialog box, they end up back on the same page. On the wireframe above, the green triangles indicate scenario 2. For scenario two, the user clicks "Edit Recipe" on the main menu page and then selects the recipe to edit from the dropdown on the Edit Recipe page. The user then clicks "Edit Recipe" on the Edit Recipe. The user then clicks "Add Ingredient". When the user clicks "Add Ingredient" on the Edit Selected Recipe page, they go to the Add Ingredient to Recipe page. Here they enter a valid amount and clicks "Add Ingredient". They then go back to the Edit Selected Recipe page and click "Submit". They then go back to the Edit Recipe page and click "Submit", where they end up back on the Main Menu page. On the wireframe above, the yellow diamonds indicate scenario 3. For scenario three, the user clicks "Edit Recipe" on the main menu page and then selects the recipe to edit from the dropdown on the Edit Recipe page. The user then clicks "Edit Recipe" on the Edit Recipe. The user then enters a valid price on the Edit Selected Recipe page and clicks "Submit". When the user clicks "Submit", they end up back on Edit Recipe page; here they also click "Submit", which leads them back to the Main Menu page. Each page for UC4 has sufficient white space around each form feature (buttons, labels, tables, drop-downs, etc...) to provide the user with a clear, balanced interface. We aligned each feature to make sure the user finds the forms adequately organized and aesthetically pleasing. Another feature of the forms is the prioritization of user interactivity over user entry (shown by more buttons and other interactive features over textboxes). This will help minimize errors encountered in the program. In the text entry fields the maximum entry is up to 15 characters (that displays in the textbox with out overflowing/scrolling). The overall maximum character entry limit for the textbox is stated in the assumptions section below. Each feature in the forms are usable in at least one scenario, and this helps satisfy the requirements stated in the scenarios above. 

***

# Requirements Assumptions
1.) An ingredient must be in the inventory to be added to the recipe.

2.) All recipe names will be 15 characters or less, so they will fit in the recipes table on the edit recipe page view.

3.) All ingredient names will be 10 characters or less, so they will fit in the ingredients table on the edit selected recipe page view.

4.) The recipe name will be 15 characters or less.

5.) The ingredient amount will be 15 digits or less.

6.) The price will be 15 digits or less.
