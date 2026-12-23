---
name: plan-and-shop
description: Put meals from the cook's Folio library on their meal plan and add the ingredients to their Folio grocery list. Use when they ask to plan dinners, plan a week, or shop for recipes they have saved in Folio.
---

# Plan meals and shop with Folio

1. Read what is already planned with `get_meal_plan` for the dates in question, passing the cook's time zone. Don't fill a slot that already has a meal unless they ask.
2. Find candidates with `search_recipes`, using any limits the cook gave, such as time, ingredient or label. Suggest only recipes it returns.
3. Before you settle on a recipe, read it with `get_recipe` and check it against `cook_preferences`, the household's saved allergies and diets. Leave out anything that conflicts and say why. Ingredient lists can be incomplete, so never call a recipe safe for an allergy.
4. Show the plan as a short list of day, meal and recipe, and ask what to change. Leftovers and nights off are normal: don't fill every day unless asked.
5. Once the cook agrees, call `plan_meal` once for each meal.
6. Ask whether to add the ingredients, and for how many servings. Then call `add_to_grocery_list` for each recipe. Folio merges duplicates and sorts by aisle.
7. Finish with what was planned and what was added.

If the connection is read-only, give the plan in the chat and explain that saving it needs Folio reconnected with changes allowed.
