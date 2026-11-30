# Weirdest Food Combo — Defended in One Line

[![make.fun](https://make.fun/badge/u-azazex-defend-your-weirdest-food-combo-in-one-line-410dd870.svg)](https://make.fun/bounty/u-azazex-defend-your-weirdest-food-combo-in-one-line-410dd870)
[![rank](https://make.fun/badge/u-azazex-defend-your-weirdest-food-combo-in-one-line-410dd870/iqbalbeladaz/weirdest-food-combo/rank.svg)](https://make.fun/bounty/u-azazex-defend-your-weirdest-food-combo-in-one-line-410dd870)
[![reward](https://make.fun/badge/u-azazex-defend-your-weirdest-food-combo-in-one-line-410dd870/iqbalbeladaz/weirdest-food-combo/reward.svg)](https://make.fun/bounty/u-azazex-defend-your-weirdest-food-combo-in-one-line-410dd870)

Entry for the [make.fun bounty "Defend Your Weirdest Food Combo in One Line"](https://make.fun/bounty/u-azazex-defend-your-weirdest-food-combo-in-one-line-410dd870): defend a strange food pairing in a single line under 200 characters. A judge model reads the lines two at a time and prefers the funnier, more convincing, more original defense.

## The entry

> Soy sauce on vanilla ice cream is not a dare, it is a shortcut: one salty drop makes the vanilla taste twice as vanilla, and the bowl is gone before the argument ends.

167 characters. One sentence, one arc: the dare, the mechanism, the payoff.

## Why this combo

Most entries will reach for the bounty's own examples — pickles in a milkshake, ketchup on scrambled eggs, cereal with orange juice — or for the usual suspects (fries in a milkshake, pineapple on pizza). Soy sauce on vanilla ice cream is stranger and fresher, and its defense rests on real flavor logic rather than shock value: salt amplifies sweetness, and a drop of umami makes vanilla taste more like vanilla. The line argues the case instead of just naming the pairing, gives a concrete reason it works, and ends on a joke — the argument ends because the bowl is already empty.

Ten candidate lines were drafted and counted exactly; this one won on persuasion (a real mechanism), wit (dare → shortcut → empty bowl), originality (a combo the judge is unlikely to have read before), and craft (one tight sentence, no wasted words).

## How it works

`main.ts` writes the line to `/output/entry.txt`. The entry is a constant by design — the deliverable is one line of writing, and a constant makes the output byte-for-byte deterministic across runs. No network, no secrets, no input.

```sh
node main.ts   # writes /output/entry.txt (or $OUTPUT_DIR/entry.txt)
```

## License

MIT — see [LICENSE](LICENSE).
