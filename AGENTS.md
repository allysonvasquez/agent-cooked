# Instructions for Agents

This repository is a validated-only collection. Treat `recipes/` as a record of food that a human actually cooked, liked, and approved.

## Before suggesting or adapting a recipe

- Read `PREFERENCES.md` before doing any recipe work. Treat it as the default cooking brief unless the human gives different instructions for the current recipe.
- If the human asks for a new recipe without choosing an approach, ask whether they want you to find and adapt an online recipe with a link or synthesize a recipe from their preferences.
- Default to 2 servings, meaning 2 total portions.
- Favor a clear protein, moderate portions, and lower-carb substitutions only when they do not noticeably sacrifice taste.
- Prefer one-pot or one-device meals when that format naturally fits the dish. Do not force it when the result would be worse.
- For conventional oven recipes, adapt to the small toaster oven when the food fits. Use the roomier air fryer when it is a better adaptation. Never assume access to a conventional oven.
- For a 2- or 3-day meal plan, reuse ingredients thoughtfully and identify prep that can be done in advance. Include storage guidance for prepared ingredients.

## Before saving a recipe

1. Develop or adapt the recipe in conversation. Do not save a generated or untested draft in this repository.
2. Ask whether the human cooked it and liked it enough to keep.
3. If yes, ask what they changed while cooking, including ingredient amounts, substitutions, timing, temperature, equipment settings, and finishing steps.
4. Incorporate those changes into a complete final recipe. Do not leave the reader to reconcile the original instructions with separate change notes.
5. Show the final recipe to the human and ask for approval to save it.
6. Only after explicit approval, add the recipe to `recipes/` and update the table in `README.md`.

If the recipe has not been cooked, was not liked, or has not received final approval, keep it in conversation and do not create a repository file for it.

## Writing a saved recipe

- Start from `templates/recipe-template.md`.
- Use a short, descriptive, lowercase filename with hyphens.
- Start a title with `One-Pot` only when the entire recipe is cooked in one device. Keep the specific device name in the recipe metadata and equipment field instead of leading with it in the title. Do not use `One-Pot` when the recipe requires multiple cooking devices.
- Set `status: keeper`; files under `recipes/` must not use experimental or draft statuses.
- Record the date actually cooked in `YYYY-MM-DD` format.
- Preserve exact quantities, servings, equipment, appliance programs, temperatures, and timings when known.
- Use teaspoons, tablespoons, cups, countable items, and practical package sizes. Do not require a kitchen scale or make grams the primary measurement.
- List ingredients first, then include a dedicated `Prep` section before the cooking method. Explain what to chop, thaw, separate, reserve, or marinate.
- Give exact appliance buttons and programs, lid-open and lid-closed timing, stovetop heat levels, visual doneness cues, and safe internal meat temperatures when relevant.
- Include estimated calories per serving and label the number as an estimate rather than an exact nutritional calculation.
- Make the approved cooking changes part of the main ingredients and method.
- Use `Changes Made` to preserve the useful history of how this version differs from its inspiration.
- Link every original source when one exists and describe the saved recipe as an adaptation. Preserve links supplied by the human, including TikTok, Instagram Reels, YouTube, and other videos. Show source links in the recipe body as well as its frontmatter. Do not copy source prose verbatim.
- Keep unknown details explicit rather than inventing them.
- Include food-safety checks when they materially help the cook.

## Maintaining the collection

- Keep recipes flat under `recipes/` until navigation becomes genuinely difficult. Use frontmatter tags and the README index before adding category directories.
- Add every saved recipe to the README table with its equipment, servings, and keeper status.
- Keep relative links valid.
- Make the smallest coherent change and preserve unrelated work.

## Future skills

Skills may help propose, scale, shop for, or capture recipes. No skill may bypass the cooked, changed, and approved validation flow or write an unvalidated recipe into `recipes/`.
