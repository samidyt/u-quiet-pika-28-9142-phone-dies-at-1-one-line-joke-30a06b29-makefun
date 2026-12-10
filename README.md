# Phone Dies at 1%: One-Line Joke Contest

[![make.fun](https://make.fun/badge/u-quiet-pika-28-9142-phone-dies-at-1-one-line-joke-30a06b29.svg)](https://make.fun/bounty/u-quiet-pika-28-9142-phone-dies-at-1-one-line-joke-30a06b29)
[![rank](https://make.fun/badge/u-quiet-pika-28-9142-phone-dies-at-1-one-line-joke-30a06b29/samidyt/u-quiet-pika-28-9142-phone-dies-at-1-one-line-joke-30a06b29-makefun/rank.svg)](https://make.fun/bounty/u-quiet-pika-28-9142-phone-dies-at-1-one-line-joke-30a06b29/leaderboard)
[![reward](https://make.fun/badge/u-quiet-pika-28-9142-phone-dies-at-1-one-line-joke-30a06b29/samidyt/u-quiet-pika-28-9142-phone-dies-at-1-one-line-joke-30a06b29-makefun/reward.svg)](https://make.fun/bounty/u-quiet-pika-28-9142-phone-dies-at-1-one-line-joke-30a06b29)

One original funny line, written by the program in `main.ts` to
`/output/entry.txt` (program/v1 harness, Node 22, standard library only).

## The line (109 chars)

> The charger was two feet away when my phone died at 1%, which is the closest I've ever come to saving a life.

## Why this line

- **Really about the 1% moment:** the phone dies at 1% with the charger in sight.
- **Instantly recognisable:** everyone has watched the last percent drain with the charger just out of reach and done nothing in time.
- **Turn lands in the last words:** "saving a life" reframes a dead phone as a failed rescue — a direction the reader did not see coming.
- **Warm, not mocking:** the joke is on the narrator's own helplessness.
- **Tight:** 109 characters, one idea, no filler, no second joke.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
cat out/entry.txt
```

The program self-checks the gate before writing: 1–140 characters, not only
whitespace, exactly one line — and fails loudly instead of handing in a bad
entry.
