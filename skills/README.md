# Future Skills

This directory is reserved for reusable skills that help with the Agent Cooked workflow. There are no implemented skills yet.

Useful candidates include:

- **Recipe ideation:** Propose recipes from available ingredients, dietary needs, time, and equipment.
- **Recipe scaling:** Recalculate ingredients, cooking vessels, and timing for a different number of servings.
- **Shopping lists:** Combine selected recipes into a deduplicated grocery list.
- **Keeper capture:** Ask the post-cook questions, incorporate the human's changes, format the approved recipe, and update the README index.

## Non-negotiable boundary

A skill may help create or revise a recipe, but it must not save anything under `recipes/` until the human confirms that they cooked it, liked it, reports what changed, and explicitly approves the final version.

Until then, the recipe remains a draft in conversation.
