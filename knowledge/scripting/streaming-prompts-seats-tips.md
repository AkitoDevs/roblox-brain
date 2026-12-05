---
title: Streaming, prompts and seats tips
topic: scripting/streaming-prompts-seats-tips
scope: generic
source: community-lesson
tags: streaming enabled persistent model count wait proximity prompt camera seat jump change state leave
---
# Streaming, prompt and seat tips

Lines marked **Unverified tip:** come from outside reading and were not tested by us; lines marked **Tested:** were checked in Studio.

- **Unverified tip:** with StreamingEnabled, persistent models can arrive one at a time. A client controller that lists sibling models once at startup can miss some and never hook their events. Have the server store the expected count as an attribute on the parent folder and make clients wait until that many children exist, with a timeout.
- **Unverified tip:** distant scenery built from parts (a huge sky object, a far skyline) never reaches players beyond the streaming radius. Group it in a Model with `ModelStreamingMode` set to Persistent, and confirm from the client during a playtest that it exists. Edit-mode screenshots prove nothing here.
- **Unverified tip:** a player inside a ProximityPrompt's range gets no prompt and the key does nothing when the prompt's part is outside the camera view, for example after walking backwards to it. Turning `RequiresLineOfSight` off is reported not to change this. For onboarding, turn the camera toward the next target or place targets where players already face. When a prompt seems dead, check the camera before the distance or the code.
- **Unverified tip:** setting `Humanoid.Jump` from a script may not eject a seated player, because the default control script writes that property every frame. For a custom leave-seat button, call `ChangeState` with the Jumping state, and restore any hidden default touch controls in the same step.
- **Tested:** teleporting a seated character with `PivotTo` while the `SeatWeld` still exists drags the seat along, even an anchored one, so seats drift out of their chairs. Destroy the `SeatWeld`, wait a moment (0.3 s worked), then teleport. Destroying and teleporting in the same frame left the character where it was. As a safety net (not tested), store each seat's home CFrame and restore it when its occupant leaves.
