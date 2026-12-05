---
title: Stopping the default walk on R15 characters
topic: animation/default-animate-script
scope: generic
source: community-lesson
tags: r15 default animate script walk run animationplayed animationtrack stop motor6d transform override
---
# Stopping the default walk on R15 characters

If you replace or suppress the walk on an R15 character, stopping only the default walk animation is not enough. The default Animate script plays walk and run **together** and blends them by speed. Tested: at WalkSpeed 16 the walk track had weight 0.33 and the run track 0.67, both playing, so the legs keep moving from the run track alone.

**What to do** (suggested approach; only the blend above was tested by us)
- Block both the walk and the run animation ids. Read the ids from the walk and run folders inside the character's Animate script instead of hard-coding them, so custom animation packs are covered.
- Stop matching tracks as they start, in `Animator.AnimationPlayed`, and also stop any that are already playing when you connect.

**Check the result** (also a suggestion) while the character is moving: sample a hip joint's `Transform` a few times (the joint may be a Motor6D or an AnimationConstraint) and compare with what your own pose or animation should give. A list of playing tracks alone can mislead you.
