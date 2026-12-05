---
title: Default camera passes through glass
topic: scripting/camera-glass-occlusion
scope: generic
source: community-lesson
tags: camera occlusion glass window transparency zoom popper raycast bindtorenderstep first person third person
---
# Default camera passes through glass

In the default Zoom occlusion mode, the camera zooms in only when a part with **Transparency below 0.25** hides the character (Creator Hub, camera customization page). Glass windows and other see-through walls at 0.25 or more don't count, so the camera moves straight through them.

**Fix: add your own pull-in for glass only** (suggested approach, not tested by us)
- Bind a callback with `RunService:BindToRenderStep` just after `Enum.RenderPriority.Camera`, so it runs after the default camera has placed itself.
- Raycast from the camera's focus (`Camera.Focus.Position`) to the camera position, with `RaycastParams` set to include only your glass parts (a folder or a tagged list).
- On a hit, move the camera to about 1 stud in front of the hit point, toward the focus, and keep its rotation.
- Do nothing when `CameraType` is not `Custom`, so scripted cutscene cameras are left alone.

**Check it in Play:** back into a window, orbit along it, and zoom in and out near corners. Watch for jitter where glass meets an opaque wall, because the default occlusion and your pull-in both act there.
