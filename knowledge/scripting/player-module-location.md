---
title: Where the default PlayerModule lives now
topic: scripting/player-module-location
scope: generic
source: community-lesson
tags: playermodule getcontrols playerscripts starterplayer controls disable movement freeze player menu cutscene input action system inputcontext sink
---
# Where the default PlayerModule lives now

Old snippets that wait for `PlayerScripts.PlayerModule` and call `GetControls():Disable()` can hang or error in newer places.

**From the Roblox docs**
- When the Workspace setting that moves player scripts to the Input Action System is on (its name starts with `PlayerScriptsUse`), the default player scripts live under `StarterPlayer`, not in each player's PlayerScripts.
- `StarterPlayer.CreateDefaultPlayerModule` is on by default. Turned off, Roblox adds no default camera or control scripts at all.

**Reported by developers, not tested by us**
- The new module has no `GetControls()`. Roblox advises against depending on the inside of PlayerModule, because the default scripts can change.

**Freezing movement without it**
- **Unverified tip:** sink the movement input instead: an InputContext with `Sink` on, a high `Priority` and actions bound to the same movement keys, enabled only while the menu or cutscene is open. In older code, `ContextActionService:BindActionAtPriority` with a handler that returns `Enum.ContextActionResult.Sink` does the same.
- Turn it off again on every exit path, including death and respawn, or the player stays frozen.
- Check it with keyboard, touch and gamepad. The thumbstick is separate input from the movement keys.
