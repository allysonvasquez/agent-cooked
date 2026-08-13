# Agent Cooked

**Tasty recipes, agent-assisted and validated by a hungry human.**

This is a personal collection of recipes worth making again (in my opinion). Each one started with help from an agent, then got adapted and refined during/after I actually cooked it. A recipe does not make it into the collection until it's been validated for yumminess.

## Why?

I bookmark and save a ton of recipes from TikTok, Reels, and YouTube. I usually throw them into a ChatGPT session to adjust the serving size, substitute ingredients I already have on hand, or combine them with something similar I've made before.

I was doing this often enough that the *really* good recipes kept getting lost in a sea of chat sessions. I figured I should systematize the process: save the ones I love, keep track of how my agent helped refine them, and eventually build a skill that can pinpoint new recipes for me based on my preferences, what I tend to have on hand, and etcetera etcetera.

## How a recipe makes it in

1. I find a recipe or ask an agent to help me come up with one.
2. The agent adjusts the serving size, ingredients, or cooking method.
3. I cook it.
4. If it is good enough to keep, the agent asks what I changed while making it.
5. The agent folds those changes into a clean final version.
6. Once I approve it, the recipe gets saved under [`recipes/`](recipes/) and added to this index.

## Recipes

| Recipe                                                                                                       | Equipment               | Servings | Status |
| ------------------------------------------------------------------------------------------------------------ | ----------------------- | -------- | ------ |
| [One-Pot Chicken, Mushroom, Rice, and Bok Choy](recipes/one-pot-chicken-mushroom-rice-bok-choy.md) | Aroma Professional Plus | 2        | Keeper |

## Repository map

```text
agent-cooked/
├── README.md
├── AGENTS.md
├── PREFERENCES.md
├── recipes/
├── templates/
│   └── recipe-template.md
└── skills/
    └── README.md
```

The recipes will stay in one flat directory for now. Their metadata and this index should be enough to keep them organized without making me decide whether something belongs under chicken, rice, weeknight dinners, or whatever else.

## Future skills

Eventually, I want to build skills that can help me:

- Find new recipes based on my preferences, cooking devices, or ingredients I tend to have on hand
- Adjust servings and substitute ingredients
- Create shopping lists
- Make my life easier
