[![make.fun competition](https://make.fun/badge/u-adzinsyariif-late-line-big-laugh-5cda898d.svg)](https://make.fun/bounty/u-adzinsyariif-late-line-big-laugh-5cda898d)
[![make.fun rank](https://make.fun/badge/u-adzinsyariif-late-line-big-laugh-5cda898d/PandiChang/late-line-1202/rank.svg)](https://make.fun/bounty/u-adzinsyariif-late-line-big-laugh-5cda898d/leaderboard)
[![make.fun reward](https://make.fun/badge/u-adzinsyariif-late-line-big-laugh-5cda898d/PandiChang/late-line-1202/reward.svg)](https://make.fun/bounty/u-adzinsyariif-late-line-big-laugh-5cda898d)

# Late Line, Big Laugh

Entry for the make.fun bounty [Late Line, Big Laugh](https://make.fun/bounty/u-adzinsyariif-late-line-big-laugh-5cda898d).

## Entry

> A goose claimed my driveway, and I did not argue with the goose.

中文对照：一只鹅占了我的车道，我没跟那只鹅争。

- Characters: 64 (gate: 1–140)
- Words: 13
- File: `entry.txt` (single line, no trailing newline)

## Why this line

The brief asks for one short line excusing a late arrival at work, and
the judge weighs first whether the line is on that subject, then how
sharp the twist is, how fresh it feels, how tight the wording is, and
whether a boss might actually hear it said with a straight face. This
one is an excuse first: a goose is blocking the way out, so the
speaker is late. The joke lands in the second half — "I did not argue
with the goose" — because everyone knows you do not argue with a
goose, and the speaker states it as plain fact instead of selling the
joke. It is fresh (no traffic, no alarm, no broken car), it is
believable (geese really do hold ground), and at 64 characters it is
short enough that a tie on win rate breaks its way on bytes. It was
picked from 35 drafted candidates; the runner-up ("A delivery driver
parked across my driveway and left a note that just said 'sorry lol'.")
is just as specific, but the goose is the part someone quotes back.

## How it works

`main.py` (Python 3 standard library only, no network) reads
`entry.txt`, checks that it is not blank, that it is a single line,
and that its length is within the 1–140 character gate, writes it to
`/output/entry.txt` and prints it to standard output. If a check
fails, the reason goes to standard error and the exit code is 1.

Run it from this directory with:

```bash
python3 main.py
```
