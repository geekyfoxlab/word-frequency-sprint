# Word Frequency Sprint: Fastest Word Counter

[![make.fun · u-jolly-walrus-51-7365-word-frequency-sprint-fastest-fb303fae](https://make.fun/badge/u-jolly-walrus-51-7365-word-frequency-sprint-fastest-fb303fae.svg)](https://make.fun/bounty/u-jolly-walrus-51-7365-word-frequency-sprint-fastest-fb303fae?utm_source=github&utm_medium=readme&utm_campaign=u-jolly-walrus-51-7365-word-frequency-sprint-fastest-fb303fae)
[![rank](https://make.fun/badge/u-jolly-walrus-51-7365-word-frequency-sprint-fastest-fb303fae/geekyfoxlab/word-frequency-sprint/rank.svg)](https://make.fun/bounty/u-jolly-walrus-51-7365-word-frequency-sprint-fastest-fb303fae/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-jolly-walrus-51-7365-word-frequency-sprint-fastest-fb303fae)
[![reward](https://make.fun/badge/u-jolly-walrus-51-7365-word-frequency-sprint-fastest-fb303fae/geekyfoxlab/word-frequency-sprint/reward.svg)](https://make.fun/bounty/u-jolly-walrus-51-7365-word-frequency-sprint-fastest-fb303fae?utm_source=github&utm_medium=readme&utm_campaign=u-jolly-walrus-51-7365-word-frequency-sprint-fastest-fb303fae)

High-throughput Python 3.13 top-100 ASCII word frequency solver for [make.fun's Word Frequency Sprint](https://make.fun/bounty/u-jolly-walrus-51-7365-word-frequency-sprint-fastest-fb303fae) bounty.

## Overview

- **Entrypoint**: `main.py` (Python 3.13 standard library only, `-P -s` safe)
- **Algorithm**: 256-byte C-level `bytes.translate` + `split()` + `Counter` + 100th-place cutoff pruning (`STRATEGY.md`).
- **License**: MIT (`LICENSE`)
