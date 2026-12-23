# Solana backrun searcher

Independent, one-person project. I am building an atomic arbitrage searcher for pump.fun tokens traded on PumpSwap, Meteora and Raydium.

**Status: testing. No live trading yet.** Every result below is simulated. No real funds have been traded with this system.

## What it does

When a large trade moves the price of a token on one market, the same token can be briefly cheaper or more expensive on another. The searcher closes that gap: it buys on one market and sells on the other in a single transaction. If the trade is not profitable, the whole transaction fails and no position is left open.

## Rules

- It trades only behind a user's transaction, never ahead of it.
- No sandwiching and no frontrunning, on any route.
- Atomic arbitrage only: no sniping and no copy trading.
- One trigger, one trade.

## What has been measured

Latency trial on 23 December 2026, from a server in Frankfurt with a shred feed:

| | |
| --- | --- |
| Duration | 113 minutes |
| Blocks sampled | 1 in 5 |
| Real arbitrages observed | 571 |
| Cases where my arrival time would have been first | 54 |
| Simulated income | +0.432 SOL |
| Simulated cost of lost attempts | -0.031 SOL |
| Simulated result | +0.401 SOL |

How to read these numbers:

- Income is what the real winner of each opportunity earned on chain.
- The cost of a lost attempt is the average fee paid by the bots that really tried and failed on that same opportunity. This figure was missing for 82 losses, which are counted as zero cost.
- Attempts on opportunities that do not exist, and transactions that would land late, are not included. Both would lower the result.
- Two opportunities make up more than half of the income, so the sample is too small to predict a steady return.

## What I learned

In about three cases out of four, the winning transaction reached my server at the same moment as the trade that triggered it. A faster server alone cannot compete for those. This is why I am looking for an open, supervised auction with clear rules.

## Next steps

1. Measure order flow in listening mode, without sending any transaction.
2. Test bundle submission with very small amounts.
3. Report results, including losses.
