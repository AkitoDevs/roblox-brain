---
title: Responsive UI scaling
topic: ui/scaling
scope: generic
source: own-testing
tags: ui scale offset gui mobile aspect ratio layout
---
# Responsive UI scaling

Players use phones, tablets, consoles and large monitors, so UI must not depend on pixel sizes.

- Size and position with Scale, not Offset. Use Offset only for tiny fixed gaps.
- Set AnchorPoint deliberately (0.5, 0.5 for centered elements) and position at Scale 0.5.
- Keep shapes consistent with UIAspectRatioConstraint instead of fixed pixel heights.
- Cap extremes with UISizeConstraint (MinSize/MaxSize) so panels do not become huge on 4K or tiny on phones.
- For text, use TextScaled with a UITextSizeConstraint, or size text from the parent's AbsoluteSize.
- Lists: UIListLayout or UIGridLayout with AutomaticSize on the container, rather than computing heights by hand.
- With AutomaticSize, UIPadding is added on top of a UISizeConstraint MinSize (tested: MinSize 48 plus 10 + 10 padding drew 68 px high). Subtract the padding from MinSize, or drop MinSize and reach the tap height with padding plus content.
- Strokes and corners: UICorner supports Scale radius; UIStroke thickness is in pixels, so scale it with a UIScale or compute it from screen size.
- Always check the result in Studio's device emulator (a phone in portrait and landscape, plus a wide monitor) before calling UI done. **Restart the playtest after switching devices:** the viewport can change after scripts start, so sizes computed from `Camera.ViewportSize` at startup go stale.
- Measure the drawn size, not the property: `AbsoluteSize` already includes every ancestor UIScale. On phones keep tap targets at least about 44 px drawn and text at least about 14 px drawn.
- Touch targets can be bigger than they look: wrap a thin slider track in a taller transparent button, and connect the press handler to the knob too, since a knob drawn on top swallows the press.
- World UI: a SurfaceGui on a cylinder's flat end may not draw, so put it on a thin invisible block in front. Scaled text tops out at 100 px, so for huge floor text lower `PixelsPerStud`.
- Set ScreenGui.ScreenInsets so buttons avoid notches and the top bar area on mobile.
- **Fixed design canvas:** make a root frame with AnchorPoint 0.5, 0.5 at Position 0.5, 0.5, Size {1/s, 0, 1/s, 0} (in scale on both axes) and a UIScale of s, where s is the smaller of (viewport width / design width) and (viewport height / design height). Children then use offsets as if on the design canvas. Recompute s whenever the viewport size changes.
- **Unverified tip:** in the Device Emulator, scripted clicks can land left of the target by the safe-area inset on notched phones; confirm with real mouse input before blaming the game.
