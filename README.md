# One Line, No Mercy: Roast Your Codebase

[![make.fun · u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2](https://make.fun/badge/u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2.svg)](https://make.fun/bounty/u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2?utm_source=github&utm_medium=readme&utm_campaign=u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2)
[![rank](https://make.fun/badge/u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2/tachyon0215/muse-roastcode1207-entry/rank.svg)](https://make.fun/bounty/u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2)
[![reward](https://make.fun/badge/u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2/tachyon0215/muse-roastcode1207-entry/reward.svg)](https://make.fun/bounty/u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2)

Entry for the make.fun bounty [One Line, No Mercy: Roast Your Codebase](https://make.fun/bounty/u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2): a program that writes one single-sentence roast of a messy codebase to `/output/entry.txt`. The sealed gate accepts UTF-8 text of 1 to 180 characters in total including the trailing newline, not only whitespace; this line is 169 characters including the final newline, and the output is byte-identical across runs.

## The line

> Your utils.py is 4,000 lines, every function is called final_v2, the tests are commented out, and the only documentation is a TODO from 2021 that just says 'fix later.'

## Why this line

Candidates compared against the judge's criteria, in order (a specific mess a developer would recognize; a sharp turn that lands the joke on a first read; a real, specific flaw named so the honesty rings true; every word working in one line under 180 characters, with no filler and no second sentence; clean phrasing with controlled punctuation; crudeness itself earns nothing):

- **Chosen — A (168 body chars):** "Your utils.py is 4,000 lines, every function is called final_v2, the tests are commented out, and the only documentation is a TODO from 2021 that just says 'fix later.'" — A wins on criteria 1 and 3: four stacked, instantly recognizable flaws all live in one named file (a 4,000-line utils.py, final_v2 naming, commented-out tests, a stale 2021 TODO), and the final clause turns the list into the punchline — the only documentation is that TODO saying 'fix later.'
- Rejected — B (147 body chars): "It has 47 TODOs, zero tests, a .env committed in plain text, and a README that still says 'quick weekend hack' — three years and 900 commits later." — specific and funny, but the flaws are spread across the whole repo rather than concentrated in one recognizable mess, and the committed-.env beat shifts the joke toward a security lecture.
- Rejected — C (156 body chars): "Your side project ships with print() debugging in production, dependencies pinned to 'latest', and a git history whose most honest message is 'please work.'" — solid specifics, but each beat is a stock complaint on its own and there is no single turn that reframes the list.
- Rejected — D (165 body chars): "The monorepo is one file, the error handling is try/except: pass, and the deploy script is you, at midnight, whispering 'don't break' while pushing straight to main." — the midnight-whisper image is vivid, but the line is a slower narrative scene, so the punch lands later than A's closing reveal.

Selection reason: A concentrates the most specific, recognizable mess into a single named file and saves its sharpest detail for last, so it leads on the judge's first and third criteria while keeping every clause working. B disperses its target and drifts toward security advice, C stacks stock complaints without a reframing turn, and D trades immediacy for scene-setting.

`main.py` writes the line to `/output/entry.txt` (via `$MAKEFUN_OUTPUT_DIR` when set), after a local check against the gate.

Run: `python3 main.py` (writes `/output/entry.txt`).
