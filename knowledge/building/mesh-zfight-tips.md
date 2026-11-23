---
title: Mesh z-fighting and coplanar audits (unverified)
topic: building/mesh-zfight-tips
scope: generic
source: community-lesson
tags: zfight z-fighting coplanar flicker mesh floor paint trim stripes audit raycast queryable
---
# Mesh z-fighting and coplanar audits

Every line here is labelled **Unverified tip:** because it comes from outside reading and has not been tested by us. See also building/part-techniques-and-zfighting.

- **Unverified tip (imported meshes):** coplanar faces of different materials that overlap flicker. Give floor paint and trim real thickness (about 0.05 studs or more above the surface), run stripes slightly past the ends of what they sit on, and make props that meet a wall or slab either sink into it or stop short, never sit flush.
- **Unverified tip (auditing):** a raycast-grid scan misses non-queryable parts, because rays pass through them, so a decorative mesh with queries off and its top exactly at the floor's top still flickers. Audit by comparing the bounds of every visible part directly, then sink hidden mesh tops a few tenths of a stud below the walkable surface. Confirm by moving the suspect away and taking the same low-angle screenshot.
- **Unverified tip (automated check):** before uploading, group axis-aligned faces by plane and report only overlaps that have open air in front of them.