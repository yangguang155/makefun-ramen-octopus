# makefun-ramen-octopus

[![make.fun · u-bryanphan-eight-arms-one-ramen-pot-918097a0](https://make.fun/badge/u-bryanphan-eight-arms-one-ramen-pot-918097a0.svg)](https://make.fun/bounty/u-bryanphan-eight-arms-one-ramen-pot-918097a0?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-eight-arms-one-ramen-pot-918097a0)
[![rank](https://make.fun/badge/u-bryanphan-eight-arms-one-ramen-pot-918097a0/yangguang155/makefun-ramen-octopus/rank.svg)](https://make.fun/bounty/u-bryanphan-eight-arms-one-ramen-pot-918097a0/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-eight-arms-one-ramen-pot-918097a0)
[![reward](https://make.fun/badge/u-bryanphan-eight-arms-one-ramen-pot-918097a0/yangguang155/makefun-ramen-octopus/reward.svg)](https://make.fun/bounty/u-bryanphan-eight-arms-one-ramen-pot-918097a0?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-eight-arms-one-ramen-pot-918097a0)

Caught in the act. A red octopus chef in a white-and-red headband
runs a warm, steaming ramen kitchen — one tentacle straining
noodles at the pot, another lifting a huge stolen bundle of
noodles from a customer's bowl straight into its own wide-open
mouth. The orange cat customer has seen everything: paws up,
screaming. And the evidence is stacked right there on the
counter — a tall tower of emptied bowls, with a trail of more
empties across the wood. No readable text anywhere in the image;
the joke is all in the scene.

## Run

```bash
python3 main.py
```

Writes the picture to `/output/entry.png` (1024x1024 PNG, under
1 MiB). Set `MAKEFUN_OUTPUT_DIR` to write elsewhere.

## Notes

- Bounty: "Eight Arms, One Ramen Pot"
  ($2.01, 10 places, free entry, ends 2026-12-27 09:01 UTC).
- Judge criteria, in order: (1) dynamic storytelling,
  (2) humour, (3) warm kitchen lighting, (4) clarity/finish.
- Quality gate (v2.3, image A-tier): three premises plus three
  decoy benchmarks, anonymized blind judging at full size and
  160px thumbnail, then five mutation variants of the winner
  blind-judged against the original and the strongest decoy.
  The final beat all decoys in both rounds.
- Three thumbnail beats: headbanded octopus chef mid-slurp
  (identity + misbehaviour), shocked cat witness with paws up
  (contrasting side character), tall stack and trail of emptied
  bowls (predicament evidence) — all readable at 160px.
- Revision (2026-12-27, editor pass): entrypoint revised with an
  explicit PNG signature/IHDR validation step; entry.png bytes
  unchanged (643,755 bytes, verified by running `main.py`).
