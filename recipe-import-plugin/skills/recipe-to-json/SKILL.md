---
name: recipe-to-json
description: Convert recipes into a JSON file that imports into Tim's Meal Planner app. Use when Tim pastes, links, photographs or attaches a recipe and wants it in the meal planner, or asks for recipe JSON.
---

# Recipe to Meal Planner JSON

Turn whatever recipe is given (link, pasted text, photo, PDF) into one JSON file to drag into the Meal Planner app.

## Steps

1. Get the full recipe. For a link, fetch the page. If it is blocked, paywalled or missing the ingredients or steps, ask for the text or a screenshot. Never fill gaps from memory or from a similar recipe.
2. Convert it using the format and rules below. Several recipes go in one file.
3. Check that every ingredient in the source is in the JSON, and that the file parses.
4. Deliver a downloadable file named after the recipe, such as `chicken-tacos.json`, or `recipes-YYYY-MM-DD.json` for several. If you cannot create files, give the JSON in one code block and say to save it as a `.json` file.
5. Reply briefly: the recipe name, the ingredient count, and anything unclear or that you had to interpret. To import: drag the file onto the Meal Planner page, or on a phone use Options > Meals > Import recipes (JSON).

## Format

```json
{
  "meals": [
    {
      "name": "Chicken Tacos",
      "tags": [],
      "notes": "Serves 4.\n\nSear chicken 6 minutes per side.\n\nWarm tortillas and serve with lime.\n\nSource: https://example.com/chicken-tacos",
      "ingredients": [
        { "name": "boneless chicken thighs", "quantity": 1.5, "unit": "lb" },
        { "name": "onion, finely chopped", "quantity": 1, "unit": "whole" },
        { "name": "black beans (15 oz can), drained", "quantity": 1, "unit": "can" },
        { "name": "salt", "quantity": null, "unit": null }
      ]
    }
  ]
}
```

## Rules

- **name**: short and plain. Drop filler such as "The Best Ever". The app skips a recipe whose name already exists.
- **tags**: leave empty unless Tim asks for tags. Unknown tags are created in the app.
- **notes**: the cooking instructions, in plain text with no markdown. Put a blank line between steps. Start with the servings if known, and end with the source link if there is one. Keep temperatures, times and useful tips; leave out the blog story.
- **quantity**: a number or null. Convert fractions to decimals (1/3 is 0.33). For a range, use the higher number and put the range in the name: "garlic, minced (2-3 cloves)".
- **unit**: one of `tsp`, `tbsp`, `cup`, `fl oz`, `oz`, `lb`, `g`, `kg`, `ml`, `l`, `pinch`, `dash`, `can`, `pkg`, `bunch`, `slice`, `clove`, `piece`, `whole`, or null. Use `whole` for counted items such as eggs or onions. If nothing fits (jar, sprig), use `piece` and put the container or size in the name.
- **ingredient name**: the ingredient first, then the preparation: "carrots, sliced". The shopping list adds up ingredients whose names match exactly, so use plain, consistent names.
- "To taste", "for serving" and similar: quantity and unit null, with the wording in the name only if it helps.
- If an ingredient is used in separate parts, list it once per part: "ketchup", then "ketchup (for topping)".
- If both US and metric amounts are given, use US.
