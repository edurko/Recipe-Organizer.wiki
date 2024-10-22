### User Authentication
_1. As a user, I want to create an account, so that I can save my recipes and meal plans._

> **Acceptance Criteria:**
> * Users can sign up with an email and password.
> * Users can sign up using social media accounts (e.g., Google, Facebook).

_2. As a user, I want to log in, so that I can access my saved recipes and account settings._

> **Acceptance Criteria:**
> * Users can log in with their email and password.
> * Users can log in via social media accounts (e.g., Google, Facebook).
> * Error messages are displayed for incorrect credentials.

_3. As a user, I want to update profile information, so that I can keep my account details accurate and up-to-date._

> **Acceptance Criteria:**
> * Users can edit personal information such as name, email address, and profile picture.
> * The system validates profile information format before saving changes
> * Users receive a confirmation message once profile updates are saved successfully.

### Recipe Management
_1. As a user, I want to add new recipes to the app, so that I can store my favorite dishes._

> **Acceptance Criteria:**
> * Users can fill out a form with the recipe title, ingredients, and instructions.
> * Users can upload images for the recipe.
> * The recipe is saved and accessible from the user's recipe collection.

_2. As a user, I want to edit my recipes, so that I can update or correct the details._

> **Acceptance Criteria:**
> * Users can edit any part of a saved recipe (e.g., ingredients, instructions, images).
> * Changes are saved and updated in the user’s recipe collection.

_3. As a user, I want to delete a recipe, so that I can remove it from my collection if I no longer need it._

> **Acceptance Criteria:**
> * Users can delete a recipe from their collection.
> * Users receive a confirmation prompt before the recipe is deleted.

_4. As a user, I want to view all of my saved recipes, so that I can browse my collection._

> **Acceptance Criteria:**
> * Users can see a list of all their saved recipes.
> * Each recipe is displayed with its title, image, and a preview of the ingredients.
> * Clicking on a recipe opens the full details.

### Recipe Categorization
_1. As a user, I want to categorize my recipes, so that I can easily organize and find them._

> **Acceptance Criteria:**
> * Users can create custom categories (e.g., breakfast, lunch, desserts).
> * Users can assign multiple recipes to one or more categories.
> * Recipes are displayed within their categories.

_2. As a user, I want to browse recipes by category, so that I can quickly find recipes for specific meals._

> **Acceptance Criteria:**
> * Users can select a category to view all recipes assigned to it.
> * Recipes are sorted alphabetically or by date added within the category.

_3. As a user, I want to edit or delete categories, so that I can adjust how my recipes are organized._

> **Acceptance Criteria:**
> * Users can rename or delete categories.
> * Deleting a category does not delete the recipes in it.

### Meal Planning

1. As a user, I want to generate a grocery list from selected recipes, so that I can easily shop for the required ingredients.

> **Acceptance Criteria:**
> * Users can select multiple recipes.
> * The system automatically compiles a list of ingredients from the selected recipes.
> * Users can view, edit, and customize the grocery list before finalizing it.

_2. As a user, I want the grocery list to consolidate duplicate ingredients, so that I can avoid buying the same item multiple times._

> **Acceptance Criteria:**
> * The system consolidates ingredients from different recipes (e.g., "1 cup of flour" and "2 cups of flour" become "3 cups of flour").
> * The grocery list displays the total quantity of each ingredient.
> * Users can manually adjust quantities if needed.

_3. As a user, I want to add extra items to my grocery list manually, so that I can include non-recipe-related products._

> **Acceptance Criteria:**
> * Users can add custom items to the grocery list.
> * The custom items are categorized in the grocery list (or users can assign categories).
> * Custom items can be edited or removed before finalizing the list.

_4. As a user, I want to check off items on my grocery list as I shop, so that I can track what I’ve already purchased._

> **Acceptance Criteria:**
> * Users can mark items as "checked" once purchased.
> * Checked items are moved to a "purchased" section or crossed off.
> * Users can undo the check-off if needed.

### Search and Filter
_1. As a user, I want to search for recipes by ingredients/recipe name so that I can find recipes that use what I have on hand._

> **Acceptance Criteria:**
> * Users can enter one or more ingredients/recipe name into a search bar.
> * The system returns recipes that include those ingredients/names.

_2. As a user, I want to filter recipes by dietary preferences, so that I can find recipes that match my diet (e.g., vegetarian, gluten-free)._

> **Acceptance Criteria:**
> * Users can apply filters for dietary preferences (e.g., vegetarian, vegan, gluten-free).
> * The system shows only recipes that meet the selected dietary criteria.

_3. As a user, I want to search for recipes by cuisine type, so that I can explore different kinds of meals (e.g., Italian, Mexican)._

> **Acceptance Criteria:**
> * Users can filter recipes by cuisine (e.g., Italian, Chinese, American).
> * The system displays only recipes that match the selected cuisine type.

