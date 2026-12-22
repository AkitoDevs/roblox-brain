---
title: Clipping, ZIndex and button shine
topic: ui/clipping-zindex-and-shine
scope: generic
source: community-lesson
tags: ui zindex zindexbehavior screengui billboardgui clipsdescendants uicorner rounded corners clipping shine sweep glint uigradient button
---
# Clipping, ZIndex and button shine

- **Clipping and rounded corners (tested):** ClipsDescendants cuts children, including rotated ones, to the plain rectangle and ignores UICorner, so a glint frame fills rounded corners square.
- **Shine on rounded buttons (suggestion, not tested):** lay a white overlay the size of the button with the same UICorner, give it a UIGradient that is transparent except for one narrow band (rotated about 25 degrees), tween the gradient's Offset from about -1.3 to 1.3, and hide it between sweeps.
- **Script-made ScreenGuis (tested):** `Instance.new("ScreenGui")` starts with ZIndexBehavior Global, where raising a bar's ZIndex can draw its background over its own icons. Set `ZIndexBehavior = Enum.ZIndexBehavior.Sibling` so children draw above their parent.
- **Script-made BillboardGuis (unverified):** reported to sort the same way, which hides captions under their buttons. Set `ZIndexBehavior` to Sibling on them too.
