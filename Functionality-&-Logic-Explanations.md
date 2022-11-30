**Explanations of important aspects of the UI Diagrams:**

<h3>Adding Functionality</h3>

<img src= "https://user-images.githubusercontent.com/91110170/203129215-8c738f31-de7f-4c83-bf28-fe4ca7bba68e.png" width="100" height="100">

- The addition symbol in the bottom middle of our app design will be used to create new ingredients, recipes, & meal plans. Once it is clicked it will provide the options to create one of the previously mentioned items, the user will then select one of them to create, and then in a newly opened fragment, will need to fill in the attributes of the specific thing they are creating. For instance, if the user chose to create a new ingredient, the user would then be asked to fill in all of the following attributes for the ingredient; it's description, date, location, amount, unit, and category. After all of the attributes have been filled in by the user, they will press a done button, that will then create the item they specified on the respective page for it (i.e. a newly made ingredient will now be viewable on the ingredient page accessible by the navigation taskbar). The add button serves no purpose in the shopping list.

&nbsp;

<h3>Sorting Functionality</h3>

<img src= "https://user-images.githubusercontent.com/91110170/203129553-587406ed-8ee2-458b-99f0-f407826973d4.png" width="280" height="150">

- The sorting menu is positioned in the top right of the activities that require sorting (ingredients & recipes). They are clickable drop down menus that will include the required sorting methods. All strings will be sorted alphanumerically, all integers will be sorted highest to lowest, and the dates will be sorted by the earliest date to the latest date.

&nbsp;

<h3>Homescreen</h3>

<image src= "https://user-images.githubusercontent.com/91110170/203128093-1a6f6d2d-2c72-4286-8560-1fd69527d038.png" width="250" height="480">

- App opens on the calendar of the meal plan, which has clickable days on it that show whether or not a meal plan exists on that day. A day with a meal plan on it can be clicked and the meal plan can then be viewed.

&nbsp;

<h3>Ingredient Fragment</h3>

<image src= "https://user-images.githubusercontent.com/113879588/204378060-ae105ca0-18ea-48c6-a3ae-0eb2ed727cda.png" width="320" height="480">

- We do not allow the user to edit an ingredient name because our database is synced across recipes and meal plan databases. For example, if someone changed the ingredient name banana to pears, all recipes and meal plans that contain the banana ingredient would change to pears. Thus we believe we should not allow a user to change the ingredient name.
- We do allow recipe names to be changed however because we believe no one would make a recipe with burger ingredients simply to change it to being noodle soup.

&nbsp;

<h3>Shopping List Activity</h3>

<image src= "https://user-images.githubusercontent.com/91110170/204875401-905950cb-3f4c-421c-a29b-a6cfba704a71.png" width="180" height="150">

- The "Amount Bought" in the shopping list, is the amount of the ingredient that will be bought if the add button is pressed. Therefore it will always start at zero when the activity is opened. The "Amount Needed" is the difference in the amount in the ingredient storage and the amount needed for the meal plan.

&nbsp;

Additional information on how to use the app can be found in the UI Mockups.