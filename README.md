# 83 wins out of 83 on NQ futures, and why the model was rejected

An order-flow model on NQ futures won every trade over a full year. This write-up shows why that result proves nothing, and the checks that showed it.

![Results](abs_s1.png)

## The model

| Part | Setting |
|---|---|
| Instrument | NQ (E-mini NASDAQ 100 futures), regular trading hours |
| Chart | 70-tick Range bars |
| Signal | ATAS Absorption arrow on the setup bar (footprint levels where aggressive volume was absorbed) |
| Filters | Long wick, Stochastic on the right side of 50, EMA trend and a no-chop gap |
| Trigger | The next bar closes through a fair value gap (inversion) |
| Exit | 6-tick target, 200-tick stop |
| Size and costs | 2 contracts, $4.20 per contract round trip |
| Simulation | Tick by tick, entry at the open of the bar after the trigger |

## Result, October 2025 – October 2026

| Metric | Value |
|---|---|
| Trades | 83 |
| Win rate | 100% (83 of 83) |
| Net result | +$4,283 after commissions |
| Max drawdown | $0 |
| Quarters | +$1,135, +$929, +$1,548, +$671 |
| Average win / one stop | +$52 / −$2,008 |
| Break-even win rate | 97.5% |

## Why it proves nothing

![Checks](abs_s2.png)

1. **The payoff sets the win rate.** A win pays $52 and one stop costs $2,008, so the model needs to win 97.5% of the time just to break even. A high win rate is the entry ticket here, not the edge.
2. **Random direction.** On the same entries with the same target and stop, I drew the direction at random 300 times. The random runs won 99.4% of trades and made +$3,206 on average (±$1,034). The model is only +1.04σ above that.
3. **Reversed signals.** Selling every buy and buying every sell also wins: 98.8% of trades, +$2,213.
4. **Neighbouring chart sizes.** The same rules on other Range sizes:

   | Range | Net | vs random direction |
   |---|---|---|
   | 66 | +$2,574 | +0.05σ |
   | **70** | **+$4,283** | **+1.04σ** |
   | 77 | −$6,077 | −1.12σ |
   | 80 | −$10,354 | −1.72σ |
   | 90 | −$3,703 | −0.90σ |

   Range 70 is an island, not a pattern.

5. **An earlier version, traded in reverse.** Over July – early September 2026, the earlier version with a 20-tick target made +$4,787 as traded and +$4,797 reversed, with 2 stops each. Opposite trades gave the same result, so the arrow carries no information about direction.

## Verdict: rejected

The profit comes from a tight target and a wide stop, not from the absorption signal. Two stops would wipe out almost the whole year.

The first test for any high win rate system is to run the same entries in a random direction.

This is a **backtest, not live trading results**.

---

Source code is private. More about my work: [profile](https://github.com/Rustamagayev) · [NASDAQ ORB backtest](https://github.com/Rustamagayev/nasdaq-orb-backtest).
