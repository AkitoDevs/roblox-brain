---
title: UIScale gotchas (one per object, shared tweens, full-width bars)
topic: ui/uiscale-gotchas
scope: generic
source: community-lesson
tags: uiscale multiple stack two hover press pulse tween full width bar banner scale offset uisizeconstraint maxsize absolutesize
---
# UIScale gotchas

**One UIScale per object (reported by developers, not tested by us).** A second UIScale on the same object is ignored. If a button already has one for its press animation, adding another for phones does nothing. Multiply the factors into one UIScale, or put the second on a parent frame.

**Don't share it between animations.** A new tween cancels the old one on the same property, so a hover tween on the UIScale stops a looping pulse for good. Keep the UIScale for hover and press, and pulse something nothing else touches, such as the thickness and transparency of a child frame's UIStroke.

**Full-width bars shrink.** From the Roblox docs, UIScale multiplies the object's final size, and that includes the part set with Scale. A bar with X Scale 1 under a UIScale of 0.7 covers 70% of its parent, and one under 1.3 overflows.
- On each axis that uses Scale, divide both its Scale and its Offset by the factor. Leave axes that use only Offset alone.
- Apply it again whenever the factor changes.

**Unverified tip:** a UISizeConstraint is reported to apply before the UIScale, so a MaxSize of 400 under a UIScale of 1.5 draws up to 600 px. Divide the limit by the factor when you mean screen pixels.

Check all of this with `AbsoluteSize`, which shows the drawn size. Related: ui/scaling, ui/ui-motion-gotchas.
