---
title: Simulator economy (server rules and checks)
topic: design/simulator-economy-safety
scope: generic
source: maintainer-skill
tags: simulator economy server authoritative purchase remote rebirth offline nan suffix format paid random odds testing
---
# Simulator economy: server rules and checks

**Server rules**
- A remote says what the player wants, never an amount or price. The server looks up the price, checks, spends and grants with no yield between check and spend.
- Check every currency before subtracting any; reject negative or non-finite costs.
- For rebirth, compare the server's own balance, then reset and increment.
- Rate-limit each purchase remote per player.
- Repair on load instead of erroring: non-numbers, NaN, infinity and negatives become 0; floor fractions; clamp levels; drop unknown upgrade ids. Never save NaN or infinity.
- Offline time uses the server clock: save os.time() on leave; a missing or future value counts as now.
- Doubles are exact to 2^53 (about 9e15). Past about 1e15, store mantissa and exponent or a log value.
- Suffix formatting: 999950 can round to "1000.0K". Round first, and move up a suffix if the result reaches 1000. Format for display only; never parse it back.

**Paid random items** (re-read the current policy before shipping)
- Show every outcome and real odds before purchase, including boosted odds while luck or pity is active.
- Build the odds panel and the server roll from one weight list.
- Check ArePaidRandomItemsRestricted before spending and give restricted players a listed alternative.

**Checks that can fail**
- Fire each purchase handler with a valid id, an unknown id, NaN, infinity and a negative: bad calls leave the wallet unchanged with no errors.
- Test simultaneous buys, rebirth and rejoin with a server and two clients; if not run, call it unverified.
- Format 999950, 0, a negative and 1e63.
- Load a test save containing NaN and confirm the repair.
