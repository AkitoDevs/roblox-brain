---
title: GUI inset and AbsolutePosition (unverified)
topic: ui/gui-inset-tips
scope: generic
source: community-lesson
tags: absoluteposition guiinset topbarinset ignoreguiinset topbar overlap offscreen console phone jump button touch buttons mobile
---
# GUI inset and AbsolutePosition

Every line here is labelled **Unverified tip:** because it comes from outside reading and has not been tested by us.

- **Unverified tip:** `GuiObject.AbsolutePosition` is measured from below the top-bar inset for every ScreenGui, even with `IgnoreGuiInset` on, so something drawn at the top of the screen can report a negative Y. Overlap and off-screen checks against the top-bar rectangle then give false results.
- **Unverified tip:** add `GuiService:GetGuiInset()` to get screen coordinates before comparing with `GuiService.TopbarInset` or the viewport. Read both live, since console top bars are taller than phone ones.
- **Unverified tip:** place custom touch buttons from the real jump button. Read its `AbsolutePosition` and `AbsoluteSize`, set yours in an arc to its left, up-left and above, and update them when it moves. A small icon menu can use the free top-bar space that `TopbarInset` reports.
