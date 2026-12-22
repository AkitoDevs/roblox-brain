---
title: Terrain voxel surface height and grass through floors
topic: building/terrain-voxel-tips
scope: generic
source: community-lesson
tags: terrain writevoxels smooth terrain voxel occupancy resolution surface height buried parts grass blades decoration poke through floor leafygrass
---
# Terrain voxel surface height

With smooth terrain written by `Terrain:WriteVoxels`, the surface does not sit at "layer bottom + occupancy × resolution". It sits higher, so parts placed from that math end up buried.

**Tested** (one flat voxel layer, resolution 4, known layer bottom):

| Occupancy | Surface above layer bottom | Math would predict |
|---|---|---|
| 0.25 | 3 studs | 1 stud |
| 0.5 | 4 studs | 2 studs |
| 1 | 6 studs | 4 studs |

In this test the surface was about 2 studs (half a voxel) above occupancy × resolution.

**Using it**
- Converting a target surface height to occupancy: subtract half the resolution from the height above the layer bottom, then divide by the resolution.
- Or raycast down onto the terrain after writing it and place parts at the hit height.
- Other resolutions, stacked layers and slopes were not tested, so measure those before relying on the offset.

**Grass through floors (reported by several developers, not tested by us)**
- Animated blades grow only on the Grass material, and they draw through parts above them.
- Lower the terrain under a building below the floor top. Then repaint the voxels under it, and about one voxel (4 studs) around it, with a material that has no blades. A worn dirt ring looks natural, and LeafyGrass stays green.
