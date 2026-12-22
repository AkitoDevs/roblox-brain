---
title: Scripted poses on rigs using animation constraints
topic: animation/r15-animation-constraints
scope: generic
source: community-lesson
tags: animation r15 animationconstraint motor6d transform tween preSimulation pose avatar joint upgrade
---
# Scripted poses on rigs using animation constraints

R15 player characters spawn with AnimationConstraints instead of Motor6Ds when the avatar joint upgrade is enabled (checked against the Creator Hub reference). Code that only looks for Motor6D, or that poses a joint through `C0`, can then do nothing.

- **Find joints as either class:** accept `Motor6D` and `AnimationConstraint`. An `IsA("Motor6D")` filter misses the new joints.
- **Write `Transform`, not `C0`.** An AnimationConstraint works from its attachments plus `Transform`.
- **Write it in `RunService.PreSimulation`, every frame.** The Animator usually overwrites `Transform` after `PreAnimation` and before `PreSimulation`, and joint transforms are applied as a batch after `PreSimulation`. A one-off write or tween is lost on the next animated frame.
- **To mix with a playing animation,** read the Animator's value in that step and blend from it.
- **Unverified tip:** finding joints by the part they move rather than by name is safer on unusual rigs, and stopping the avatar's own animations may be needed while a full-body scripted pose plays.
- **Unverified tip:** in Edit mode, writing `Transform` or stepping the Animator is reported not to move these rigs. To preview a baked clip, clone the rig once per key, anchor every part, and place each child after its parent at parent CFrame × parent attachment × joint transform × inverse of the child attachment. A row of clones shows the whole clip in one capture.

Test on your own avatar, and judge poses in a playtest.
