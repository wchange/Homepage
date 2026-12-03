---
title: This round of Chapter 3 testing is nearly complete
date: 2026-12-03
category: Development update
summary: This round of Chapter 3 testing is nearly done. Giving Seal a working mirror turned out to be quite a bit more work than we expected.
cover: seal-mirror-01.png
coverAlt: A pink standing mirror reflecting Seal in the cottage
---

This round of Chapter 3 testing is nearly done, and we've been adding a few little details along the way. First up was a working reflection for the mirror in Seal's cottage. The first two screenshots show how it looked when we got it working.

![Screenshot 1 — Seal’s reflection in the pink standing mirror](../../../assets/seal-mirror-01.png)

![Screenshot 2 — Seal walks in front of the mirror and blocks most of the reflection](../../../assets/seal-mirror-02.png)

Something still felt off. The reflection stayed the same size no matter how far away Seal was! We made it grow as Seal got closer and shrink as Seal moved away. Here's what it looks like in motion:

![Seal’s reflection changes size with distance](../../../assets/seal-mirror-demo.gif)

Then we spotted a bigger problem. When Seal walks past the mirror, Seal's back should be facing it! That means drawing a new sprite of Seal from behind. But then we won't get to see Seal's face in the mirror anymore.

So now we're planning a special interaction for the mirror, complete with an animation of Seal looking in it and a matching animation for the reflection. One little idea turned into a whole pile of work (facepalm).
