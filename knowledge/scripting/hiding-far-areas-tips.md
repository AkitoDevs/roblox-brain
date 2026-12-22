---
title: Hiding and unloading far areas (unverified)
topic: scripting/hiding-far-areas-tips
scope: generic
source: community-lesson
tags: streaming streamingtargetradius hide area arena hub lobby far distant zone culling parent nil script timeout exhausted camera zoom requeststreamaroundasync batch
---
# Hiding and unloading far areas

Lines marked **Unverified tip:** come from outside reading and have not been tested by us.

**Let streaming hide it**
- **Unverified tip:** walls alone don't hide a distant arena. Invisible walls hide nothing, and a zoomed-out camera rises above solid ones. With StreamingEnabled on, place the area so its nearest edge is farther from the hub than `Workspace.StreamingTargetRadius`, and hub players never receive it.
- From the Roblox docs: that radius is the farthest content streams in, but the engine may keep areas it has already loaded while memory allows. A player who comes back can still see the arena.
- **Unverified tip:** for that case, keep the area's tallest part below the top of a solid hill or wall, or lower `StarterPlayer.CameraMaxZoomDistance`.
- Call `player:RequestStreamAroundAsync(position)` before teleporting someone there.

**If a client script hides areas itself**
- **Unverified tip:** setting one huge folder's `Parent` to nil moves everything in a single frame. With tens of thousands of parts this was reported to stop the script with "exhausted allowed execution time".
- **Unverified tip:** move the folder's children to a stash folder outside Workspace instead, 10 to 20 at a time with `task.wait()` between batches. Show the new area first, then hide the old one.
- Leave anything other scripts look up by name, such as a spawn pad, where it is.

Related: scripting/performance-frame-streaming.
