# Instructions for Agents

This repository is a validated-only collection. Treat `recipes/` as a record of food that a human actually cooked, liked, and approved.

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
- Make the approved cooking changes part of the main ingredients and method.
- Use `Changes Made` to preserve the useful history of how this version differs from its inspiration.
- Link the original source when one exists and describe this recipe as an adaptation. Do not copy source prose verbatim.
- Keep unknown details explicit rather than inventing them.
- Include food-safety checks when they materially help the cook.

## Maintaining the collection

- Keep recipes flat under `recipes/` until navigation becomes genuinely difficult. Use frontmatter tags and the README index before adding category directories.
- Add every saved recipe to the README table with its equipment, servings, and keeper status.
- Keep relative links valid.
- Make the smallest coherent change and preserve unrelated work.

## Future skills

Skills may help propose, scale, shop for, or capture recipes. No skill may bypass the cooked, changed, and approved validation flow or write an unvalidated recipe into `recipes/`.
