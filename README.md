[![make.fun · u-jackxyz72-the-seriously-upgraded-fried-rice-recipe-faa2b02e](https://make.fun/badge/u-jackxyz72-the-seriously-upgraded-fried-rice-recipe-faa2b02e.svg)](https://make.fun/bounty/u-jackxyz72-the-seriously-upgraded-fried-rice-recipe-faa2b02e?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-the-seriously-upgraded-fried-rice-recipe-faa2b02e)
[![rank](https://make.fun/badge/u-jackxyz72-the-seriously-upgraded-fried-rice-recipe-faa2b02e/daring-falcon-58/u-jackxyz72-the-seriously-upgraded-fried-rice-recipe-faa2b02e/rank.svg)](https://make.fun/bounty/u-jackxyz72-the-seriously-upgraded-fried-rice-recipe-faa2b02e/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-the-seriously-upgraded-fried-rice-recipe-faa2b02e)
[![reward](https://make.fun/badge/u-jackxyz72-the-seriously-upgraded-fried-rice-recipe-faa2b02e/daring-falcon-58/u-jackxyz72-the-seriously-upgraded-fried-rice-recipe-faa2b02e/reward.svg)](https://make.fun/bounty/u-jackxyz72-the-seriously-upgraded-fried-rice-recipe-faa2b02e?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-the-seriously-upgraded-fried-rice-recipe-faa2b02e)

# Black-Garlic Mushroom Fried Rice (No Soy)

Entry for the make.fun competition [The Seriously Upgraded Fried Rice Recipe](https://make.fun/bounty/u-jackxyz72-the-seriously-upgraded-fried-rice-recipe-faa2b02e) — one complete recipe that turns a plain bowl of cooked rice into a seriously upgraded fried rice.

## The recipe

The upgrade idea: the whole savoury stack is built from black garlic, mushrooms and parmesan with **no soy sauce at all** — a legible twist on the soy-and-egg formula every fried rice recipe already uses. Black-garlic butter, oyster sauce and fish sauce carry the depth; browned mushrooms bring the meatiness; parmesan showered off the heat and a raw egg yolk crowned at the table finish it. Exact amounts for the sauce, protein, vegetables, egg and aromatics; timed steps with heat levels; two variations; three tips for grains that stay separate, smoky and never soggy.

## How it was chosen

18 candidate recipes were written and scored 0–5 on each judge criterion (completeness, flavour, inventiveness, clarity, variations+tips). This one scored 24/25, the top scorer — the only candidate at the top with a 5 on flavour. Originality was checked against all 2,205 live entry titles in this competition on 2026-12-03: no entry holds this combination (black garlic appears in 5 titles, mushroom+parmesan in 1 truffle title, "no soy" in 4 titles — none of them this recipe). The full candidate set, scores and originality check live in `CANDIDATES.md` in the build workdir.

## How it runs

`main.ts` (Node 22+, stdlib only, no network) writes the recipe to `/output/entry.txt` — 952 UTF-8 characters, inside the 1–1000 character gate — and self-checks the gate before exiting.
