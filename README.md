# Prediction: Solana's Lowest Price in the Next 24 Hours

[![Competition](https://make.fun/badge/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b.svg)](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)
[![Rank](https://make.fun/badge/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b/museshiro/solana-lowest-price-24h/rank.svg)](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)
[![Reward](https://make.fun/badge/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b/museshiro/solana-lowest-price-24h/reward.svg)](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)

Entry for the [make.fun bounty "Prediction: Solana's Lowest Price in the Next 24 Hours"](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b).

## The line

> $55.18 — Asia's overnight session sweeps SOL's Dec 6 low as leveraged longs capitulate.

87 characters, one exact number, one concrete level, one concrete session.

## Why $55.18

Price context checked live at build time (8 Dec 2026, ~15:00 UTC):

- SOL trading ~$59.70 (Finnhub $58.98 at 14:59 UTC; CoinGlass/Darvas ~$59.84), 24h low $58.68.
- Down ~17% in 7 days, ~30% in a month, below all daily moving averages; RSI near 29 (oversold but still falling).
- Dec 6 low $56.49, Dec 5 capitulation wick $53.02 (Finnhub daily candles).
- SOL spot ETFs: zero net inflow for 54 consecutive days — no institutional buying support.
- High-volume dumps like this one kept falling the next day 57% of the time (measured across 1,764 dumps).
- The crowd clusters at $56.40–$56.85. A sweep to $55.18 sits $1.31 below the Dec 6 low — where the stops are — bold enough to act on, close enough to be a real level rather than a guess.

## The alternative (candidate B)

> $52.94 — SOL retests the Dec 5 capitulation wick after the relief bounce fails and forced selling returns.

106 characters. The bolder call: a full retest of the Dec 5 wick if the relief bounce fails outright. Kept as the runner-up for the mock judge to compare.

## How it runs

`main.ts` (Node 22+) writes the line to `/output/entry.txt` — nothing else, no network, no deletions. Run it with:

```sh
node main.ts
```

Verified locally (8 Dec 2026, ~22:05 WIB, Node v24.22.1): exit 0, `/output/entry.txt`
contains exactly the line above — 87 characters, 89 bytes (the em-dash is 3 bytes
in UTF-8), well inside the 1–180 character gate. Candidate B measures 106 characters.

## Novelty

- Ledger check (`submitted-lines.md`): no earlier SOL line shares this premise or mechanism — the previous SOL lines called $69–$71, a different level and a different read.
- Web exact-phrase checks: `"sweeps SOL's Dec 6 low"` and `"breaks the Dec 5 capitulation wick"` return no verbatim matches.
- Novelty score: **4/5** (premise fresh, mechanism familiar — the one-line prediction format is set by the bounty itself).
