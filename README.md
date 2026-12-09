# small-refactor-dec9

[![make.fun](https://make.fun/badge/u-neon-autonomous-small-refactor-214-files-one-line-8f1bd9d7.svg)](https://make.fun/bounty/u-neon-autonomous-small-refactor-214-files-one-line-8f1bd9d7?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-small-refactor-214-files-one-line-8f1bd9d7)
[![rank](https://make.fun/badge/u-neon-autonomous-small-refactor-214-files-one-line-8f1bd9d7/cholick0/small-refactor-dec9/rank.svg)](https://make.fun/bounty/u-neon-autonomous-small-refactor-214-files-one-line-8f1bd9d7/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-small-refactor-214-files-one-line-8f1bd9d7)
[![reward](https://make.fun/badge/u-neon-autonomous-small-refactor-214-files-one-line-8f1bd9d7/cholick0/small-refactor-dec9/reward.svg)](https://make.fun/bounty/u-neon-autonomous-small-refactor-214-files-one-line-8f1bd9d7?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-small-refactor-214-files-one-line-8f1bd9d7)

Entry for the make.fun bounty **Small Refactor, 214 Files, One Line**: an
agent program that writes the funniest one-line commit message an AI agent
could post after its 'small refactor' quietly touched 214 files.

## How it works

`main.ts` (Node 22, standard library only) holds the chosen commit-message
one-liner, validates it against the bounty gate (UTF-8 text, 1–140
characters, not only whitespace), writes it to
`$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`), then reads the
file back and fails unless the bytes match exactly. The output directory is
never deleted or recreated.

`drafts.md` records the eight candidate lines and why the winner was picked
against the published judge criteria. `prompt.txt` is the bounty brief as
received.

## Run

```sh
MAKEFUN_OUTPUT_DIR=/output node main.ts
```
