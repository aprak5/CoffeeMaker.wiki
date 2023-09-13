<h1> Endpoint Design </h1>
<h2> Recipe Endpoints </h2>
<br/>
<h2> PUT: </h2>
<p> Function: editRecipe(Recipe recipe)</p>

<p> Route: PUT /recipe/ {recipe} </p>

<p> Description: This API endpoint will update a given recipe's fields with the (recipe's) field provided, or an error 
(404/Not Found) if an recipe with the provided name cannot be found. </p>

<p> Data Details: If we have a recipe by the name Matcha Latte, we would call our endpoint as PUT
/recipes/Matcha Latte. The API should return a 200/OK and JSON data that looks like: <br>
{ <br>
   //update of Recipe object <br>
  'id': 58, <br>
  'name': 'Matcha Latte', <br>
  'price': 5000, //was 4000 <br>
  'recipeIngredients': 'Matcha', 'Milk', 'Sugar', <br>
} <br>
If we call our endpoint instead as PUT /recipe/nope we would expect to get a 
404/Not Found and no recipe JSON data. </p>
<h2> GET: </h2>

<p> Function: getRecipe(String name) </p>

<p> Route: GET /recipe/ {name} </p>

<p> Description: This API endpoint will return an recipe with the name provided, or an error 
(404/Not Found) if an recipe with the provided name cannot be found. </p>

<p> Data Details: If we have an recipe by the name Matcha Latte, we would call our endpoint as GET
/recipes/Matcha Latte. The API should return a 200/OK and JSON data that looks like: <br>
{ <br>
   //retrieval of Recipe object <br>
  'id': 58, <br>
  'name': 'Matcha Latte', <br>
  'price': 4000, <br>
  'recipeIngredients': 'Matcha', 'Milk', 'Sugar', <br>
} <br>
If we call our endpoint instead as GET /recipe/nope we would expect to get a 
404/Not Found and no recipe JSON data. </p>
<h2> POST: </h2>

<p> Function: createRecipe(Recipe recipe) </p>

<p> Route: POST /recipe/ {recipe} </p>

<p> Description: This API endpoint will add an recipe with the fields provided, or an error 
(404/Not Found) if an recipe with the provided fields cannot be added. </p>

<p> Data Details: If we have an fields by the name Matcha Latte, we would call our endpoint as POST
/recipes/Matcha Latte. The API should return a 200/OK and JSON data that looks like: <br>
{ <br>
   //start of Recipe object <br>
  'id': 58, <br>
  'name': 'Matcha Latte', <br>
  'price': 4000, <br>
  'recipeIngredients': 'Matcha', 'Milk', 'Sugar', <br>
} <br>
If we call our endpoint instead as POST /recipe/nope we would expect to get a 
404/Not Found and no recipe JSON data. </p>
<h2> DELETE: </h2>

<p> Function: deleteRecipe(String name) </p>

<p> Route: DELETE /recipe/ {name} </p>

<p> Description: This API endpoint will delete an recipe with the name provided, or an error 
(404/Not Found) if an recipe with the provided name cannot be found. </p>

<p> Data Details: If we have an recipe by the name Matcha Latte, we would call our endpoint as DELETE
/recipes/Matcha Latte. The API should return a 200/OK and JSON data that looks like: <br>
{ <br>
   //end of Recipe object <br>
} <br>
If we call our endpoint instead as DELETE /recipe/nope we would expect to get a 
404/Not Found and no recipe JSON data. </p>

<hr/>

<h2> Ingredient Endpoints </h2>
<br/>
<h2> PUT: </h2>
<p> Function: updateInventory(Ingredient ingredient, int amount)</p>

<p> Route: PUT /inventory/ {name} </p>

<p> Description: This API endpoint will update an ingredient's amount with the (ingredient's) name provided, or an error 
(404/Not Found) if an ingredient with the provided name cannot be found. </p>

<p> Data Details: If we have an ingredient by the name Matcha, we would call our endpoint as PUT
/recipes/Matcha. The API should return a 200/OK and JSON data that looks like: <br>
{ <br>
   //update of Ingredient object <br>
  'id': 57, <br>
  'name': 'Matcha', <br>
  'amount': 50, //was 40 <br>
} <br>
If we call our endpoint instead as PUT /inventory/nope we would expect to get a 
404/Not Found and no ingredient JSON data. </p>
<h2> GET: </h2>

<p> Function: getIngredient(String name) </p>

<p> Route: GET /inventory/ {name} </p>

<p> Description: This API endpoint will return an ingredient with the name provided, or an error 
(404/Not Found) if an ingredient with the provided name cannot be found. </p>

<p> Data Details: If we have an ingredient by the name Matcha, we would call our endpoint as GET
/recipes/Matcha. The API should return a 200/OK and JSON data that looks like: <br>
{ <br>
   //retrieval of Ingredient object <br>
  'id': 57, <br>
  'name': 'Matcha', <br>
  'amount': 50, <br>
} <br>
If we call our endpoint instead as GET /inventory/nope we would expect to get a 
404/Not Found and no ingredient JSON data. </p>
<h2> POST: </h2>

<p> Function: addIngredient(String name) </p>

<p> Route: POST /inventory/ {name} </p>

<p> Description: This API endpoint will add an ingredient with the name provided, or an error 
(404/Not Found) if an ingredient with the provided name cannot be added. </p>

<p> Data Details: If we have an ingredient by the name Matcha, we would call our endpoint as POST
/recipes/Matcha. The API should return a 200/OK and JSON data that looks like: <br>
{ <br>
   //start of Ingredient object <br>
  'id': 57, <br>
  'name': 'Matcha', <br>
  'amount': 50, <br>
} <br>
If we call our endpoint instead as POST /inventory/nope we would expect to get a 
404/Not Found and no ingredient JSON data. </p>
<h2> DELETE: </h2>

<p> Function: removeIngredient(String name) </p>

<p> Route: DELETE /inventory/ {name} </p>

<p> Description: This API endpoint will delete an ingredient with the name provided, or an error 
(404/Not Found) if an ingredient with the provided name cannot be found. </p>

<p> Data Details: If we have an ingredient by the name Matcha, we would call our endpoint as DELETE
/recipes/Matcha. The API should return a 200/OK and JSON data that looks like: <br>
{ <br>
   //end of Ingredient object <br>
} <br>
If we call our endpoint instead as DELETE /inventory/nope we would expect to get a 
404/Not Found and no ingredient JSON data. </p>
