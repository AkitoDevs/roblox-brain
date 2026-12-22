---
title: First-person viewmodel tips (unverified)
topic: scripting/viewmodel-tips
scope: generic
source: community-lesson
tags: viewmodel first person fps camera light spotlight pointlight flashlight muzzle flash not showing bindtorenderstep pivotto workspace folder
---
# First-person viewmodel tips

Every line here is an unverified tip from outside reading, not tested by us.

- **Unverified tip:** a SpotLight or PointLight inside a viewmodel parented to the Camera is reported not to light the scene, even when it is enabled and aimed correctly. Parent the viewmodel to a Folder that the client creates under Workspace instead. Instances a client creates don't replicate, so other players won't see it.
- **Unverified tip:** turn off `CanCollide`, `CanQuery`, `CanTouch` and `CastShadow` on its parts, so it can't block your own raycasts or throw a shadow.
- **Unverified tip:** move it every frame with `PivotTo` from `RunService:BindToRenderStep`, at a priority just after the camera (`Enum.RenderPriority.Camera.Value + 1`), or it trails one frame behind the view.
