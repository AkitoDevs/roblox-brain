---
title: Simulator economy (formulas and pacing)
topic: design/simulator-economy-maths
scope: generic
source: maintainer-skill
tags: simulator economy upgrade cost growth rebirth multiplier offline earnings pacing sources sinks inflation
---
# Simulator economy: formulas and pacing

Tune the numbers before writing gameplay code. Keep one config: base income; per upgrade base cost, growth, effect, max level; rebirth requirement, growth, multiplier; offline hours and efficiency.

**Formulas**
- Next price: floor(base × g^owned). g of 1.07 to 1.15 for often-bought upgrades, 1.5 to 3 only for rare big ones. Price doubles every ln 2 / ln g levels.
- Levels a to b: base × g^a × (g^(b-a) - 1) / (g - 1); floored prices sum slightly lower.
- Buy max: walk real prices up to the balance or max level; the log formula goes off by one.
- Rebirth k needs R0 × r^k. Multiplier: additive 1 + k × p (wait ratio climbs from r/(1+p) toward r) or multiplicative q^k (constant r/q).
- Offline pay: floor(min(away, cap) × rate × efficiency).
- Unclaimed offline pay carried to the next visit (untested): add only the time that still fits under the cap and compute the pay from that added time. If the time is capped but the carried cash is not, a player who keeps declining builds an endless pot.

**Worked example (recomputed by script):** income 1, upgrades 10 × 1.15^n adding 1 per second, 40 levels, R0 1e6, p 0.5. All levels take 9 min 49 s. With r = 3, rebirth 8 waits 137 days; with r = 1.8, about 3 days 20 hours.

**Pacing starting targets (judge in Play)**
- First 10 levels 3 to 10 s each; first purchase within 30 s.
- Each rebirth wait 1.2 to 1.5 times the last (1.6 at most). Tabulate the waits and ratios.
- Offline efficiency 0.25 to 0.5, cap 8 to 12 h.
- Each rebirth unlocks something visible.
- g = 1.5 bought 50 times costs 637 million times the first price.

**Balance (untested)**
- Map sources, sinks, multipliers (boosts, passes, events, friends) and gates before tuning.
- Add enough sinks before large sources, to control inflation.
- Place a meaningful unlock before the 2 to 3 hour content wall.
- Review with a source and sink table, reward curve, inflation risks, fairness notes and playtest metrics. Premium boosts are convenient, never required.
