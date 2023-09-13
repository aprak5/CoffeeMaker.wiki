# Task Flows
## Scenario 1 (Blue Circle)
1.) User clicks Add Inventory. The system switches to the add inventory page view. 

2.) User selects the ingredient to add inventory to from the drop down menu of available ingredients. 

3.) User clicks Add Inventory. The system switches to the add inventory to ingredient page view.

4.) User enters a valid amount.

5.) User clicks Submit. The system switches back to the add inventory page view.

6.) The user clicks Submit. 

7.) The system returns the user to the main menu.

## Scenario 2 (Green Triangle)
1.) User clicks Add Inventory. The system switches to the add inventory page view. 

2.) User selects the ingredient to add inventory to from the drop down menu of available ingredients. 

3.) User clicks Add Inventory. The system switches to the add inventory to ingredient page view.

4.) User enters an invalid amount.

5.) User clicks Submit. The system displays an error message: "Please enter a valid amount for the ingredient.".

6.) The user clicks OK.

7.) The user returns to the add inventory to ingredient page view.

## Scenario 3 (Yellow Diamond)
1.) User clicks Add Inventory. The system switches to the add inventory page view. 

2.) User selects no ingredient to add inventory to from the drop down menu of available ingredients. 

3.) User clicks Submit. 

4.) The system returns the user to the main menu.

***

# Wireframe
![](https://github.ncsu.edu/engr-csc326-spring2022/csc326-OBPI-214-19/blob/main/images/Wireframe_UC5.jpg?raw=true)
***

# Design Explanation

On the wireframe above, the blue circles indicate scenario 1. For scenario one, the user clicks "Add Inventory" on the main menu page and then selects an ingredient from the dropdown and clicks "Add Inventory" on the Add Ingredient to Inventory page. The user then clicks "Submit" on the Add Ingredient to Inventory after entering a valid amount. This takes the user back to the Add Inventory page, and after they click "Submit" end up back at the main menu page. On the wireframe above, the green triangles indicate scenario 2. For scenario two, the user clicks "Add Inventory" on the main menu page and then selects an ingredient from the dropdown and clicks "Add Inventory" on the Add Ingredient to Inventory page. The user then clicks "Submit" on the Add Ingredient to Inventory after entering an invalid amount. This displays an error message to the user (with no inventory added), and after they click "OK" end up back at the Add Inventory to Ingredient page. On the wireframe above, the yellow diamonds indicate scenario 3. For scenario three, the user clicks "Add Inventory" on the main menu page and then selects no ingredient from the dropdown and clicks "Add Inventory" on the Add Ingredient to Inventory page. This takes the user back to the Main Menu page, and no inventory is added. Each page for UC5 has sufficient white space around each form feature (buttons, labels, tables, drop-downs, etc...) to provide the user with a clear, balanced interface. We aligned each feature to make sure the user finds the forms adequately organized and aesthetically pleasing. Another feature of the forms is the prioritization of user interactivity over user entry (shown by more buttons and other interactive features over textboxes). This will help minimize errors encountered in the program. In the text entry fields the maximum entry is up to 15 characters (that displays in the textbox with out overflowing/scrolling). The overall maximum character entry limit for the textbox is stated in the assumptions section below. Each feature in the forms are usable in at least one scenario, and this helps satisfy the requirements stated in the scenarios above. 

***

# Requirements Assumptions
1.) An ingredient must be in the inventory to have additional inventory added.

2.) Ingredient names will be 10 characters or less, so they will fit in the ingredients table on the add inventory page view.

3.) The ingredient amount will be 15 digits or less.
