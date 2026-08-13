# Agent Cooked

**Wonderfully tasty recipes, agent-assisted and validated by a hungry human.**

This is a personal collection of recipes worth making again. An agent may help find, adapt, or develop a recipe, but it does not become part of this collection until a human has cooked it, refined it, and approved the final version.

## The validated-only flow

1. An agent helps develop or adapt a recipe in conversation.
2. A human cooks it.
3. The agent asks whether it was good enough to keep.
4. If it was, the agent asks what changed during cooking.
5. The agent incorporates those changes and presents the final recipe for approval.
6. Only after approval does the agent save it in [`recipes/`](recipes/) and update this index.

Generated ideas and untested drafts stay in conversation. Everything under `recipes/` has made it through a real kitchen.

## Recipes

| Recipe | Equipment | Servings | Status |
| --- | --- | ---: | --- |
| [Aroma Chicken Rice with Mushrooms and Bok Choy](recipes/aroma-chicken-rice-bok-choy.md) | Aroma Professional Plus | 2 | Keeper |

## Repository map

```text
agent-cooked/
├── README.md                    # Collection overview and recipe index
├── AGENTS.md                    # Rules for agents working in this repository
├── recipes/                     # Human-validated keepers only
├── templates/
│   └── recipe-template.md       # Standard format for saved recipes
└── skills/
    └── README.md                # Ideas and guardrails for future skills
```

Recipes stay in one flat directory for now. Their metadata and this index make them easy to find without forcing them into categories too early.

## Future skills

This repository may eventually include agent skills for proposing meals from available ingredients, scaling recipes, building shopping lists, and capturing newly validated keepers. Those tools should make the workflow easier without weakening the rule that only a human-approved recipe belongs in `recipes/`.
