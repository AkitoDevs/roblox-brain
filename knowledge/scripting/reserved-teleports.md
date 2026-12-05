---
title: Reserved servers and testing teleports in Studio
topic: scripting/reserved-teleports
scope: generic
source: community-lesson
tags: teleport teleportservice teleportasync teleportoptions reservedserverid privateserverid reserved server private studio test team test
---
# Reserved servers and testing teleports in Studio

**Reserved servers.** Generate a GUID and set it as `TeleportOptions.ReservedServerId`. The first teleport with a new id creates the server; reusing your original id sends later players to the same one. In live games it matches the destination's `game.PrivateServerId`, so you can key shared match info (for example in MemoryStore) by it. `ShouldReserveServer`, `ReserveServer` and `ReserveServerAsync` are deprecated.

**Testing in Studio**
- Only `TeleportAsync` is supported. The destination place opens as a new test server, so check `game.PlaceId` before deciding the origin place's objects went missing.
- In Test mode `PrivateServerId` is always empty, so give the destination a fallback (teleport data, then player count). In Team Test it is never empty, and it can differ from the reserved server id.
