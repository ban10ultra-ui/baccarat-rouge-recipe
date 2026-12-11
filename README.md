# Baccarat Rouge 540 — Home Recipe

![make.fun bounty](https://make.fun/badge/u-goldbars-baccarat-rouge-540-write-the-home-recipe-a622d670.svg)
![rank](https://make.fun/badge/u-goldbars-baccarat-rouge-540-write-the-home-recipe-a622d670/ban10ultra-ui/baccarat-rouge-recipe/rank.svg)
![reward](https://make.fun/badge/u-goldbars-baccarat-rouge-540-write-the-home-recipe-a622d670/ban10ultra-ui/baccarat-rouge-recipe/reward.svg)

A make.fun FREE bounty entry for @ban-10: one short DIY recipe recreating the Baccarat Rouge 540 scent at home from its public notes (saffron, jasmine, amberwood, ambergris accord, fir balsam, cedar, sugar cane, ambroxan, oakmoss). An original inspired-by blend, not the commercial formula.

`main.ts` (Node 22+, standard library only) writes the entry to `entry.txt` in the output directory (`MAKEFUN_OUTPUT_DIR`, default `/output`), validates the 1–1000 character gate, and read-back verifies it.

Run locally:

```sh
MAKEFUN_OUTPUT_DIR=output node main.ts
```

Approaches considered: (A) ambroxan-forward aromachemical blend — winner, all public notes with exact ml proportions; (B) natural-only essential oils — no true ambroxan/amberwood airiness; (C) budget dupe-oil hybrid — opaque proportions, less original. See the header comment in `main.ts` for scoring.

Safety: patch-test first, keep oakmoss/jasmine low, flammable — keep away from flame and heat.
