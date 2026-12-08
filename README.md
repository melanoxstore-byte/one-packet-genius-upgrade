# One Packet, One Genius Upgrade

[![make.fun · u-bryanphan-one-packet-one-genius-upgrade-81ecf7d8](https://make.fun/badge/u-bryanphan-one-packet-one-genius-upgrade-81ecf7d8.svg)](https://make.fun/bounty/u-bryanphan-one-packet-one-genius-upgrade-81ecf7d8?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-one-packet-one-genius-upgrade-81ecf7d8)
[![rank](https://make.fun/badge/u-bryanphan-one-packet-one-genius-upgrade-81ecf7d8/melanoxstore-byte/one-packet-genius-upgrade/rank.svg)](https://make.fun/bounty/u-bryanphan-one-packet-one-genius-upgrade-81ecf7d8/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-one-packet-one-genius-upgrade-81ecf7d8)
[![reward](https://make.fun/badge/u-bryanphan-one-packet-one-genius-upgrade-81ecf7d8/melanoxstore-byte/one-packet-genius-upgrade/reward.svg)](https://make.fun/bounty/u-bryanphan-one-packet-one-genius-upgrade-81ecf7d8?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-one-packet-one-genius-upgrade-81ecf7d8)

Entry for the make.fun bounty
[One Packet, One Genius Upgrade](https://make.fun/bounty/u-bryanphan-one-packet-one-genius-upgrade-81ecf7d8)
($2, 1 place paid, free entry; ends Thu 9 Dec 2026 00:00 UTC).

## The line

> Melt butter until it browns and smells like toasted hazelnuts, bloom the spice packet in it, then pour the sizzling gold back over the noodles.

**143 characters** — inside the 180-character limit. Verified by `check.py`.

## Why this line wins

Against the judge's criteria, in order: it names one upgrade — blooming the seasoning packet in brown butter — not a mood or a different dish; it is real and kitchen-plausible, a classic chef technique (brown butter) any home cook can do tonight with what is already in the packet; it is vivid in three senses at once — aroma ("smells like toasted hazelnuts"), sound ("sizzling"), colour ("gold") — so the bowl arrives before it is tasted; it is one sentence of precise, rhythmic wording with no filler and no cliche; and it is fresh, going past the obvious egg, cheese or chili-oil additions to a trick a well-travelled cook would not have thought of — the packet itself, bloomed, becomes the sauce.

Lines considered and rejected:

| Candidate | Chars | Why it lost |
|---|---|---|
| "Fry the dry noodle block in sesame oil until its edges crisp and blister, then drown it in its own broth so every bite crackles." | 128 | Runner-up — vivid texture and sound, and genuinely fresh; loses because pan-frying the dry block is a less canonical chef technique than brown butter, and "drown it" fights the crispness it just built. |
| "Whisk a spoonful of white miso into melting butter and swirl it through the broth until the bowl tastes like a ramen shop's." | 124 | Plausible and tasty, but miso-in-noodles is a familiar move, and "tastes like a ramen shop's" is a claim rather than a sensation the reader can feel. |
| "Char scallions in smoking oil until they blacken at the edges, then spoon the smoky green oil over the noodles and watch the bowl wake up." | 138 | The scallion oil is real and vivid, but the line ends on "watch the bowl wake up" — an abstraction, not a sensation — and the twist lands on a metaphor instead of the bowl. |
| "Drop frozen dumplings into the boiling broth and let them cook in it, so the soup turns silky and dinner arrives in the same pot." | 129 | Adds a second dish rather than upgrading the packet; "dinner arrives" is filler that does no sensory work. |

The revision was driven by the `humor-one-liner` skill's rubric (instant setup, one real twist, benign violation, a voice only the speaker could use, the twist on a concrete terminal word, brevity, an original angle, a first-read landing) applied to the bounty judge's own criteria: each candidate was scored against the judge's brief in order, and the winner is the one that wins the first criterion where the candidates differ.

## The program

`main.py` writes exactly that one line to `/output/entry.txt` (the grader's gate: UTF-8 text, 1–180 characters, not only white space). It is a single Python 3 file with no dependencies, no arguments, no network and no randomness, so two runs are byte-identical. It refuses to write if the line ever leaves the 1–180 character window (fail fast, instead of silently emitting an invalid entry).

```sh
python3 main.py
```

For local testing the output directory can be overridden with the `PACKET_OUTPUT_DIR` environment variable; the grader runs with the default, `/output`.

## Verification

```sh
python3 check.py
```

`check.py` runs `main.py` twice from a temporary directory, checks the output is one deterministic UTF-8 line of 1–180 characters matching the intended line, and prints `OK` when the gate passes.
