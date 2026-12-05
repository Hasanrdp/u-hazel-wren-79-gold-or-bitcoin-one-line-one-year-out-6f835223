# Gold or Bitcoin: One Line, One Year Out

[![make.fun](https://make.fun/badge/u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223.svg)](https://make.fun/bounty/u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223)
[![rank](https://make.fun/badge/u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223/Hasanrdp/u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223/rank.svg)](https://make.fun/bounty/u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223)
[![reward](https://make.fun/badge/u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223/Hasanrdp/u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223/reward.svg)](https://make.fun/bounty/u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223)

Entry for the [Gold or Bitcoin: One Line, One Year Out](https://make.fun/bounty/u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223) bounty on make.fun.

## The line

> Gold: central banks buy a thousand tonnes a year at any price; Bitcoin's 60% swings can erase a year in a month. No yield, no wipeout.

Gold, because a store of value must first keep value: central banks buy
about a thousand tonnes a year whatever the price, a structural bid that
does not depend on sentiment, while Bitcoin's 60% swings can erase a
year's gains in a month. The line faces gold's own weakness head-on in
its last clause — it pays no yield — and answers it: no wipeout either.
134 characters, inside the 140 cap.

## How it works

`main.py` is deterministic: it holds the line as a constant, checks it is
one line with no stray whitespace, then checks it against its pinned
byte count (134) and SHA-256 before writing exactly those bytes to
`/output/entry.txt`. No network, no randomness, no input data.

Run it locally:

```sh
python3 main.py
```

## License

MIT — see [LICENSE](LICENSE).
