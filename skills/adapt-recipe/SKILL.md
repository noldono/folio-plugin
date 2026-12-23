---
name: adapt-recipe
description: Rework a recipe saved in Folio, such as making it dairy-free, swapping an ingredient, cutting the salt or using an air fryer, then save it. Use when the cook asks to change or adapt one of their Folio recipes.
---

# Adapt a Folio recipe

1. Find the recipe with `search_recipes` and read it with `get_recipe`. If several match, ask which one.
2. Work out the whole change at once. Update amounts, steps, times and servings together, so every ingredient a step uses is listed and nothing listed goes unused.
3. Respect `cook_preferences`. Never add an ingredient someone in the household is allergic to or that a diet rules out. Never call the result safe for an allergy.
4. Keep the lines that don't change exactly as they are.
5. Show the cook what changes: lines added, removed and altered, plus anything that will taste or behave differently. Say which amounts are estimates.
6. Ask whether to update the recipe or keep the original and save a copy.
7. After they agree, make one `update_recipe` call with every change, setting `as_copy` for a copy. Free accounts have a limited number of edits, so don't split one change over several calls.
