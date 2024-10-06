### Use Case 1: User Registration
> **Actors:** New User
>  
> **Goal:** To allow users to create an account on the recipe organizer platform.

> **Preconditions:**
> * The user has not created an account before.
> * The system is accessible, and the registration form is available.

> **Scenario:**
> 1. The user enters their email, password, and any other required details.
> 2. The system validates the inputs (e.g., email format, password strength).
> 3. The system creates the user account and sends a confirmation email (optional).
> 4. The user is redirected to the login page or automatically logged in.

> **Postconditions:**
> * The user account is successfully created and stored in the system.
> * The user can log in using their new credentials.

### Use Case 2: User Login
> **Actors:** Registered User

> **Goal:** To allow users to log into their account.

> **Preconditions:**
> * The user has already registered an account.
> * The system is accessible and displays the login form.

> **Scenario:**
> 1. The user enters their email and password (or uses a social login).
> 2. The system validates the credentials.
> 3. The system logs the user into their account and redirects them to the dashboard.

> **Postconditions:**
> The user is successfully logged in and can access their recipes.

### Use Case 3: Create Recipe

> **Actors:** Registered User

> **Goal:** To allow users to create a new recipe.

> **Preconditions:**
> * The user is logged into their account.
> * The recipe creation form is available.

> **Scenario:**
> 1. The user inputs ingredients, cooking instructions, cooking time, and optionally uploads an image.
> 2. The system validates the inputs.
> 3. The system saves the new recipe to the user's recipe collection.
> 4. The user is notified of the successful recipe creation.

> **Postconditions:**
> The recipe is successfully saved and can be viewed, edited, or deleted by the user.

### Use Case 4: Edit Recipe

> **Actors:** Registered User

> **Goal:** To allow users to edit an existing recipe.

> **Preconditions:**
> * The user is logged in and has previously created a recipe.
> * The user navigates to the recipe they want to edit.

> **Scenario:**
> 1. The user updates the recipe’s ingredients, instructions, or image.
> 2. The system validates the changes.
> 3. The system updates the recipe in the user's recipe collection.
> 4. The user is notified of the successful update.

> **Postconditions:**
> The recipe is successfully updated and reflects the new details.

### Use Case 5: Delete Recipe

> **Actors:** Registered User

> **Goal:** To allow users to delete an existing recipe.

> **Preconditions:**
> * The user is logged in and has created recipes.
> * The user navigates to the recipe they want to delete.
> * Trigger: The user selects the option to delete a recipe.

> **Scenario:**
> 1. The user confirms the deletion action.
> 2. The system removes the recipe from the user's recipe collection.
> 3. The user is notified of the successful deletion.

> **Postconditions:**
> The recipe is permanently deleted from the system.

### Use Case 6: Categorize Recipe

> **Actors:** Registered User

> **Goal:** To allow users to categorize their recipes.

> **Preconditions:**
> * The user is logged in and has created recipes.
> * The user has the ability to create categories.
> * Trigger: The user selects the option to categorize a recipe.

> **Scenario:**
> 1. The user assigns the recipe to one or more categories.
> 2. The system updates the recipe with the category information.
> 3. The user can filter and view recipes by category.

> **Postconditions:**
> The recipe is categorized and can be filtered or viewed by category.

### Use Case 7: Weekly Meal Planner

> **Actors:** Registered User

> **Goal:** To allow users to add recipes to a weekly meal planner.

> **Preconditions:**
> The user is logged in and has created or saved recipes.
> The meal planner UI is available.

> **Scenario:**

> 1. The user drags and drops recipes into the meal planner for the desired days.
> 2. The system saves the planned meals for the week.
> 3. The user can view or edit their weekly meal plan.

> **Postconditions:**
> The meal plan is saved and can be modified or referenced later.

### Use Case 8: Generate Grocery List

> **Actors:** Registered User

> **Goal:** To allow users to generate a grocery list based on their meal plan.

> **Preconditions:**
> * The user has created a meal plan for the week.
> * The system is capable of extracting ingredients from selected recipes.

> **Scenario:**
> 1. The system extracts ingredients from the recipes in the meal planner.
> 2. The system compiles a consolidated list of ingredients, removing duplicates.
> 3. The user is presented with a grocery list that can be viewed, printed, or exported.

> **Postconditions:**
> The grocery list is successfully generated and presented to the user.

### Use Case 9: Search and Filter Recipes

> **Actors:** Registered User

> **Goal:** To allow users to search for and filter recipes.

> **Preconditions:**
> * The user is logged in and has created or saved recipes.
> * The search and filter functionality is available.

> **Scenario:**
> 1. The user enters a search term or applies filters (e.g., by cooking time, dietary preference).
> 2. The system retrieves and displays relevant recipes based on the search/filter criteria.
> 3. The user views the search results or further refines the search.

> **Postconditions:**
> The user is presented with a list of recipes matching the search or filter criteria.