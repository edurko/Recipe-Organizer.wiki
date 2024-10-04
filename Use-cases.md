Use Case 1: User Registration
Actors: New User
Goal: To allow users to create an account on the recipe organizer platform.
Preconditions:
The user has not created an account before.
The system is accessible, and the registration form is available.
Trigger: The user navigates to the registration page and opts to create a new account.
Main Success Scenario:
The user enters their email, password, and any other required details.
The system validates the inputs (e.g., email format, password strength).
The system creates the user account and sends a confirmation email (optional).
The user is redirected to the login page or automatically logged in.
Postconditions:
The user account is successfully created and stored in the system.
The user can log in using their new credentials.
Extensions:
3a. If the user inputs invalid data (e.g., weak password), an error message is displayed.
3b. If the user’s email is already registered, the system prompts the user to log in.
Use Case 2: User Login
Actors: Registered User
Goal: To allow users to log into their account.
Preconditions:
The user has already registered an account.
The system is accessible and displays the login form.
Trigger: The user navigates to the login page and inputs their credentials.
Main Success Scenario:
The user enters their email and password (or uses a social login).
The system validates the credentials.
The system logs the user into their account and redirects them to the dashboard.
Postconditions:
The user is successfully logged in and can access their recipes and meal planner.
Extensions:
2a. If the credentials are invalid, an error message is displayed, and the user can try again.
Use Case 3: Create Recipe
Actors: Registered User
Goal: To allow users to create a new recipe.
Preconditions:
The user is logged into their account.
The recipe creation form is available.
Trigger: The user selects the option to create a new recipe.
Main Success Scenario:
The user inputs ingredients, cooking instructions, cooking time, and optionally uploads an image.
The system validates the inputs.
The system saves the new recipe to the user's recipe collection.
The user is notified of the successful recipe creation.
Postconditions:
The recipe is successfully saved and can be viewed, edited, or deleted by the user.
Extensions:
2a. If the input is invalid (e.g., missing required fields), the system prompts the user to correct the errors.
Use Case 4: Edit Recipe
Actors: Registered User
Goal: To allow users to edit an existing recipe.
Preconditions:
The user is logged in and has previously created a recipe.
The user navigates to the recipe they want to edit.
Trigger: The user selects the option to edit a recipe.
Main Success Scenario:
The user updates the recipe’s ingredients, instructions, or image.
The system validates the changes.
The system updates the recipe in the user's recipe collection.
The user is notified of the successful update.
Postconditions:
The recipe is successfully updated and reflects the new details.
Extensions:
2a. If the user inputs invalid data, the system displays an error message.
Use Case 5: Delete Recipe
Actors: Registered User
Goal: To allow users to delete an existing recipe.
Preconditions:
The user is logged in and has created recipes.
The user navigates to the recipe they want to delete.
Trigger: The user selects the option to delete a recipe.
Main Success Scenario:
The user confirms the deletion action.
The system removes the recipe from the user's recipe collection.
The user is notified of the successful deletion.
Postconditions:
The recipe is permanently deleted from the system.
Extensions:
1a. If the user cancels the deletion, the recipe remains in the system.
Use Case 6: Categorize Recipe
Actors: Registered User
Goal: To allow users to categorize their recipes.
Preconditions:
The user is logged in and has created recipes.
The user has the ability to create categories.
Trigger: The user selects the option to categorize a recipe.
Main Success Scenario:
The user assigns the recipe to one or more categories.
The system updates the recipe with the category information.
The user can filter and view recipes by category.
Postconditions:
The recipe is categorized and can be filtered or viewed by category.
Extensions:
1a. If no categories exist, the user is prompted to create a new category.
Use Case 7: Weekly Meal Planner
Actors: Registered User
Goal: To allow users to add recipes to a weekly meal planner.
Preconditions:
The user is logged in and has created or saved recipes.
The meal planner UI is available.
Trigger: The user opens the meal planner and begins adding recipes.
Main Success Scenario:
The user drags and drops recipes into the meal planner for the desired days.
The system saves the planned meals for the week.
The user can view or edit their weekly meal plan.
Postconditions:
The meal plan is saved and can be modified or referenced later.
Extensions:
2a. If the user attempts to add the same recipe multiple times, the system handles duplicates appropriately.
Use Case 8: Generate Grocery List
Actors: Registered User
Goal: To allow users to generate a grocery list based on their meal plan.
Preconditions:
The user has created a meal plan for the week.
The system is capable of extracting ingredients from selected recipes.
Trigger: The user opts to generate a grocery list.
Main Success Scenario:
The system extracts ingredients from the recipes in the meal planner.
The system compiles a consolidated list of ingredients, removing duplicates.
The user is presented with a grocery list that can be viewed, printed, or exported.
Postconditions:
The grocery list is successfully generated and presented to the user.
Extensions:
2a. If there are missing or incomplete ingredients, the system alerts the user.
Use Case 9: Search and Filter Recipes
Actors: Registered User
Goal: To allow users to search for and filter recipes.
Preconditions:
The user is logged in and has created or saved recipes.
The search and filter functionality is available.
Trigger: The user initiates a search or applies filters.
Main Success Scenario:
The user enters a search term or applies filters (e.g., by cooking time, dietary preference).
The system retrieves and displays relevant recipes based on the search/filter criteria.
The user views the search results or further refines the search.
Postconditions:
The user is presented with a list of recipes matching the search or filter criteria.
Extensions:
2a. If no matching recipes are found, the system displays a "no results" message.