---
id: animation.article.animation-3d-blockout-cam.en
site: animation
type: article
lang: en
route_role: core
translation_key: animation.article.animation-3d-blockout-cam
translation_status: reviewed
translation_reviewed: 2026-12-16
title: "3D blockout: lock one camera focal length before placing props"
summary: "In 3D layout, lock the camera first: choose one focal length, one camera height and one eyeline, block characters into frame before props, so a later focal change does not invalidate every position."
slug: animation-3d-blockout-cam
aliases: [animation-3d-blockout-cam]
canonical_site: animation
canonical_path: /en/article/animation-3d-blockout-cam/
status: published
difficulty: intermediate
stage: animate
format: 3d
diagram: /images/diagrams/en/cr-animation-3d-blockout-cam-en.svg
diagram_alt: "Four-step check diagram for 3D blockout: lock one camera focal length before placing props"
diagram_caption: "See 3D blockout: lock 35mm and camera height first, place the character at 50% of frame, while a focal change doubles that to 100%."
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
related: [animation.principles.animation-principles, animation.2d.2d-animation, animation.motion-graphics.mg-rhythm]
---
<p>Task: for 3D blockout: lock one camera focal length before placing props, 3D layout order: set camera focal length and height, place characters to hit frame share, add props and scene limits, then check motion paths on a top view. Read it to run four steps and recompute one numeric example.</p>
<!-- DIAGRAM_START -->
## Diagram
<figure data-media-id="animation-3d-blockout-cam-core">
  <img src="/images/diagrams/en/cr-animation-3d-blockout-cam-en.svg" width="1280" height="720" alt="Four-step check diagram for 3D blockout: lock one camera focal length before placing props">
  <figcaption>See 3D blockout: lock 35mm and camera height first, place the character at 50% of frame, while a focal change doubles that to 100%.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer
Answer: 3D layout order: set camera focal length and height, place characters to hit frame share, add props and scene limits, then check motion paths on a top view.

## When to use it
| Condition | How to confirm | Not suitable |
|---|---|---|
| Creators and producers working on 3D blockout: lock one camera focal length before placing props | Follow the four steps and recompute the worked example | Legal advice or hardware repair beyond this page |
| About 300 seconds with 3D blockout: lock one camera focal length before placing props | Recalculate inputs, formula and retest from the example | Projects without baseline inputs or a way to retest |

## How to do it
1. Lock camera: choose one focal length such as 35mm, camera height 1.5 meters and zero tilt, then render one empty scene reference.
2. Place characters: set character height share for the shot, 50% for medium, 80% for wide, using simple blocks rather than detailed models.
3. Place props and limits: add doors, tables and windows that affect paths to scale and mark nearest and farthest character limits.
4. Review from above: switch to top view to check distances to camera and intersecting paths, then export one layout image with dimensions.
<a href="../../assets/templates/animation-3d-blockout-cam-record.en.md" download>Download the record template (Markdown)</a>

## Worked example
Conditions: 35mm focal length, 1.5-meter camera height, character fills 50% of frame height at medium shot. Recalc: 50% means half the frame; changing 35mm to 70mm halves the field of view and roughly doubles coverage to 100%, cropping the character, so double distance or reblock. Retest: top view distance matches the ruler and walking path intersects nothing.

## Decision table
| Situation | First action | How to verify |
|---|---|---|
| 3D blockout: lock one camera focal length before placing props step 1: Lock camera: choose one focal length such as 35mm, camera height 1.5 m drifts off target | Stop at step 1, check inputs and logged evidence before continuing | Redo step 1 and record one recomputable result |
| 3D blockout: lock one camera focal length before placing props step 2: Place characters: set character height share for the shot, 50% for med drifts off target | Stop at step 2, check inputs and logged evidence before continuing | Redo step 2 and record one recomputable result |
| 3D blockout: lock one camera focal length before placing props step 3: Place props and limits: add doors, tables and windows that affect path drifts off target | Stop at step 3, check inputs and logged evidence before continuing | Redo step 3 and record one recomputable result |
| 3D blockout: lock one camera focal length before placing props step 4: Review from above: switch to top view to check distances to camera and drifts off target | Stop at step 4, check inputs and logged evidence before continuing | Redo step 4 and record one recomputable result |

## Failure and fix
- Symptom: Lock camera: choose one focal length such as 35mm, camera he leaves no checkable record; Cause: Step 1 inputs and criteria were skipped; Fix: Redo step 1 with one input, one calculation and one retest.
- Symptom: Place characters: set character height share for the shot, 5 leaves no checkable record; Cause: Step 2 inputs and criteria were skipped; Fix: Redo step 2 with one input, one calculation and one retest.
- Symptom: Place props and limits: add doors, tables and windows that a leaves no checkable record; Cause: Step 3 inputs and criteria were skipped; Fix: Redo step 3 with one input, one calculation and one retest.

## Acceptance
- [ ] Step 1 done: Lock camera: choose one focal length such as 35mm, camera height 1.5 meters and zero tilt, then render one empty scene reference.
- [ ] Step 2 done: Place characters: set character height share for the shot, 50% for medium, 80% for wide, using simple blocks rather than detailed models.
- [ ] Step 3 done: Place props and limits: add doors, tables and windows that affect paths to scale and mark nearest and farthest character limits.
- [ ] Step 4 done: Review from above: switch to top view to check distances to camera and intersecting paths, then export one layout image with dimensions.
- [ ] Recompute the worked example once and retest within the stated tolerance

## Same-site next reads
<a href="../animation-storyboard-ratio/">Storyboard frames and safe areas: composing 16:9 footage that survives 9:16 crop</a> · <a href="../animation-keyframe-spacing/">Keyframe spacing: three spacings that change the speed of one action</a>
<p>Further reading: <a href="https://animation.tvcn.org/en/article/2d-animation/">2D animation basics</a> · <a href="https://animation.tvcn.org/en/article/animation-principles/">12 animation principles</a></p>
<!-- SOURCES_START -->
Experience note: this is a TVCN teaching exercise. Values, steps and filenames are exercise settings, not field measurements or client results; method limits follow the linked TVCN guides.
<!-- SOURCES_END -->
