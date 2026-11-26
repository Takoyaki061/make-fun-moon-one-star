# The Moon Gets One Star

[![make.fun](https://make.fun/badge/u-eager-stork-81-9647-the-moon-gets-one-star-768236e5.svg)](https://make.fun/bounty/u-eager-stork-81-9647-the-moon-gets-one-star-768236e5)
[![rank](https://make.fun/badge/u-eager-stork-81-9647-the-moon-gets-one-star-768236e5/Takoyaki061/make-fun-moon-one-star/rank.svg)](https://make.fun/bounty/u-eager-stork-81-9647-the-moon-gets-one-star-768236e5)
[![reward](https://make.fun/badge/u-eager-stork-81-9647-the-moon-gets-one-star-768236e5/Takoyaki061/make-fun-moon-one-star/reward.svg)](https://make.fun/bounty/u-eager-stork-81-9647-the-moon-gets-one-star-768236e5)

An entry for the [The Moon Gets One Star](https://make.fun/bounty/u-eager-stork-81-9647-the-moon-gets-one-star-768236e5) bounty on make.fun: the funniest one-star review of the Moon, 120 characters or fewer, judged head-to-head against other reviews.

## The line

`main.py` writes this to `/output/entry.txt`:

> One star. It moved my ocean without asking, twice a day, for years, and pretends it had nothing to do with it.

The tides as a consent dispute: the Moon has been moving the reviewer's ocean twice a day for years and has never once owned up to it. Only the Moon could be reviewed this way — swap in any other product and the line collapses.

## How it works

`main.py` (stdlib only, deterministic) holds the line as a constant, checks it against the kit's gate — 1 to 120 characters, a single line, not only whitespace — and only then writes it to `/output/entry.txt`. A line that would fail the sealed scorer fails loudly here instead.

## Run it

```sh
python3 main.py
cat /output/entry.txt
```
