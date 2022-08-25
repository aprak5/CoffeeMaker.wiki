# Task Flows
## Scenario 1 (Blue Circle)
1.) User clicks Add Ingredient. The system switches to the add ingredient to inventory page view.

2.) The user enters a valid name and valid amount into the provided fields.

3.) The user clicks the Add Ingredient button. The system prints a success message and the user is returned to the cleared form and can either add another new ingredient or go back to the main menu.

## Scenario 2 (Green Triangle)
1.) User clicks Add Ingredient. The system switches to the add ingredient to inventory page view.

2.) The user enters the name of an ingredient already in the inventory. The user also enters a valid amount for the units.

3.) The user clicks the Add Ingredient button. The system shows an error window with a message that says "An ingredient with that name is already in the inventory. Please choose a different name."

## Scenario 3 (Yellow Diamond)
1.) User clicks Add Ingredient. The system switches to the add ingredient to inventory page view.

2.) The user enters a valid name and an invalid amount for the units.

3.) The user clicks the Add Ingredient button. The system shows an error window with a message that says "An ingredient must have a positive integer amount.".
***

# Wireframe
![](https://github.com/aprak5/CSC326_Spring2022OBPT/blob/main/images/WireframeUC7.png?raw=true)
***

# Design Explanation

On the wireframe above, the blue circles indicate scenario 1. For scenario one, the user clicks "Add Ingredient" on the main menu page and then clicks "Add Ingredient" on the Add Ingredient to Inventory page, after filling out the required ingredient fields. The user then clicks "Add Ingredient" on the Add Ingredient to Inventory page and a success message is displayed. On the wireframe above, the green triangles indicate scenario 2. For scenario two, the user clicks "Add Ingredient" on the main menu page and then clicks "Add Ingredient" at least once, filling out all required fields on the Add Ingredient to Inventory page. The name of the recipe is the same as one already in the system, so an error message is displayed on the Add Ingredient to Inventory page. On the wireframe above, the yellow diamonds indicate scenario 3. For scenario three, the user clicks "Add Ingredient" on the main menu page and then fills out the Name and Amount (given Amount field is invalid) fields on the Add Ingredient to Inventory page. The user then clicks "Add Ingredient" and an error message is displayed on the Add Ingredient to Inventory page (for invalid Amount). Each page for UC7 has sufficient white space around each form feature (buttons, labels, tables, drop-downs, etc...) to provide the user with a clear, balanced interface. We aligned each feature to make sure the user finds the forms adequately organized and aesthetically pleasing. Another feature of the forms is the prioritization of user interactivity over user entry (shown by more buttons and other interactive features over textboxes). This will help minimize errors encountered in the program. In the text entry fields the maximum entry is up to 15 characters (that displays in the textbox with out overflowing/scrolling). The overall maximum character entry limit for the textbox is stated in the assumptions section below. Each feature in the forms are usable in at least one scenario, and this helps satisfy the requirements stated in the scenarios above.

***

# Requirement Assumptions
1.) We are assuming that a message will appear when an ingredient is added to let the user know that the ingredient was successfully added to the inventory.

2.) We are assuming that an ingredient name will be 10 characters or less.

3.) We are assuming that the ingredient amount will be 15 digits or less.