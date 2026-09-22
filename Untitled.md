Here's a framework you can drop straight into a bard/performance-for-money system — built from scratch, not reproducing any specific game's exact table (can't do that for copyright reasons), but same design space as a D&D-style busking mechanic.

**Core idea:** money scales with *how much better than the venue's expectations you did*, not just pass/fail, and time is a multiplier, not a flat bonus (an hour of busking on a street corner shouldn't pay like an hour headlining a noble's feast).

## The formula

```
Earnings = BaseRate(venue) × Time × PerformanceFactor(Check, DC)
```

**PerformanceFactor** — this is the part that matters:

```
Margin = Check - DC
PerformanceFactor = max(0, 1 + Margin/10)
```

- Exactly meeting the DC → factor = 1 (baseline pay)
- Every 10 points over DC → doubles your pay
- Fail the check (Margin < 0, factor floors at 0) → no income, and depending on the crowd, maybe a bad reputation tick or thrown vegetables instead

If you want failure to *cost* something instead of just zeroing out (more punishing, more interesting):
```
PerformanceFactor = 1 + Margin/10   // no floor at 0
```
Now a bad enough performance means you owe money back (heckled, tip jar gets stolen, whatever fits the fiction).

## BaseRate by venue (gold/silver per hour — tune to your economy)

| Venue           | DC  | BaseRate/hr |
| --------------- | --- | ----------- |
| Street corner   | 8   | 1 sp        |
| Tavern          | 12  | 5 sp        |
| Merchant's hall | 15  | 2 gp        |
| Noble court     | 18  | 8 gp        |
| Royal feast     | 22  | 20 gp       |

## Time scaling — don't make it purely linear

Straight linear time (`Earnings ∝ Time`) means a bard can grind 20 hours straight for 20x the money, which is dumb and also lets players break your economy. Two options:

1. **Cap it**: crowds get bored/tapped out. `Time_effective = min(Time, 3-4 hours)` per sitting, per venue, per day.
2. **Diminishing returns**: `Time_effective = Time^0.7` — first hour pays full, but the curve flattens so hour 6 isn't worth much.

I'd go with the cap — it's simpler to run at the table and gives a natural reason for "okay, the crowd's thinning out, wrap it up."

## Worked example

Bard hits a 24 on a Performance check at a tavern (DC 12), plays for 3 hours.

```
Margin = 24 - 12 = 12
PerformanceFactor = 1 + 12/10 = 2.2
Earnings = 5 sp × 3 × 2.2 = 33 sp (3 gp 3 sp)
```

Nice payday for a good roll, not game-breaking.

If you want, I can turn this into a quick calculator (throw in venue, DC, check, hours, get gold out) — could be a handy tool for your worldbuilding vault if you're running sessions in that setting.