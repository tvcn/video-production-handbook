---
id: animation.article.animation-loop-seam-fix.en
site: animation
type: article
lang: en
route_role: core
translation_key: animation.article.animation-loop-seam-fix
translation_status: reviewed
translation_reviewed: 2026-12-16
title: "Loop seams: three fixes that hide the first and last frame"
summary: "Visible loop seams come from three places: mismatched start and end poses, unmatched velocity curves and offset particle phases; copy frame one to the end and verify over one full cycle to make it seamless."
slug: animation-loop-seam-fix
aliases: [animation-loop-seam-fix]
canonical_site: animation
canonical_path: /en/article/animation-loop-seam-fix/
status: published
difficulty: intermediate
stage: animate
format: animation
diagram: /images/diagrams/en/cr-animation-loop-seam-fix-en.svg
diagram_alt: "Four-step check diagram for Loop seams: three fixes that hide the first and last frame"
diagram_caption: "See the loop seam: 48 frames over two seconds, matching end poses and tangents and four whole particle cycles."
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
related: [animation.principles.animation-principles, animation.2d.2d-animation, animation.motion-graphics.mg-rhythm]
---
<p>Task: for Loop seams: three fixes that hide the first and last frame, Three seamless-loop fixes: identical first and end poses, matching velocity tangents at both ends and particles or textures returning to start after a whole number of cycles. Read it to run four steps and recompute one numeric example.</p>
<!-- DIAGRAM_START -->
## Diagram
<figure data-media-id="animation-loop-seam-fix-core">
  <img src="/images/diagrams/en/cr-animation-loop-seam-fix-en.svg" width="1280" height="720" alt="Four-step check diagram for Loop seams: three fixes that hide the first and last frame">
  <figcaption>See the loop seam: 48 frames over two seconds, matching end poses and tangents and four whole particle cycles.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer
Answer: Three seamless-loop fixes: identical first and end poses, matching velocity tangents at both ends and particles or textures returning to start after a whole number of cycles.

## When to use it
| Condition | How to confirm | Not suitable |
|---|---|---|
| Creators and producers working on Loop seams: three fixes that hide the first and last frame | Follow the four steps and recompute the worked example | Legal advice or hardware repair beyond this page |
| About 300 seconds with Loop seams: three fixes that hide the first and last frame | Recalculate inputs, formula and retest from the example | Projects without baseline inputs or a way to retest |

## How to do it
1. Mark one cycle: set loop length and frame count, such as 48 frames per cycle, and decide whether export includes the first frame and excludes a duplicate last frame or keeps identical ends with a note.
2. Lock start and end poses: copy frame one's pose to the final frame and confirm position, rotation and scale match exactly.
3. Match velocity tangents: set the first and last keyframe tangents to the same slope in the graph editor, or give both ends identical ease.
4. Check cyclic elements: make particle or pattern cycles whole numbers, such as two waves per second over a two-second loop gives exactly four waves, then play three loops.
<a href="../../assets/templates/animation-loop-seam-fix-record.en.md" download>Download the record template (Markdown)</a>

## Worked example
Conditions: 48-frame loop, 24fps, particles at two waves per second. Recalc: 48 / 24 = two seconds a loop; two waves per second times two seconds gives four whole cycles; three per second gives six, also whole, while 2.5 gives five and a half and exposes half a wave at the seam. Retest: play three loops for six seconds and compare the two frames at the seam; they must match exactly.

## Decision table
| Situation | First action | How to verify |
|---|---|---|
| Loop seams: three fixes that hide the first and last frame step 1: Mark one cycle: set loop length and frame count, such as 48 frames per drifts off target | Stop at step 1, check inputs and logged evidence before continuing | Redo step 1 and record one recomputable result |
| Loop seams: three fixes that hide the first and last frame step 2: Lock start and end poses: copy frame one's pose to the final frame and drifts off target | Stop at step 2, check inputs and logged evidence before continuing | Redo step 2 and record one recomputable result |
| Loop seams: three fixes that hide the first and last frame step 3: Match velocity tangents: set the first and last keyframe tangents to t drifts off target | Stop at step 3, check inputs and logged evidence before continuing | Redo step 3 and record one recomputable result |
| Loop seams: three fixes that hide the first and last frame step 4: Check cyclic elements: make particle or pattern cycles whole numbers,  drifts off target | Stop at step 4, check inputs and logged evidence before continuing | Redo step 4 and record one recomputable result |

## Failure and fix
- Symptom: Mark one cycle: set loop length and frame count, such as 48  leaves no checkable record; Cause: Step 1 inputs and criteria were skipped; Fix: Redo step 1 with one input, one calculation and one retest.
- Symptom: Lock start and end poses: copy frame one's pose to the final leaves no checkable record; Cause: Step 2 inputs and criteria were skipped; Fix: Redo step 2 with one input, one calculation and one retest.
- Symptom: Match velocity tangents: set the first and last keyframe tan leaves no checkable record; Cause: Step 3 inputs and criteria were skipped; Fix: Redo step 3 with one input, one calculation and one retest.

## Acceptance
- [ ] Step 1 done: Mark one cycle: set loop length and frame count, such as 48 frames per cycle, and decide whether export includes the first frame and excludes a duplicate last frame or keeps identical ends with a note.
- [ ] Step 2 done: Lock start and end poses: copy frame one's pose to the final frame and confirm position, rotation and scale match exactly.
- [ ] Step 3 done: Match velocity tangents: set the first and last keyframe tangents to the same slope in the graph editor, or give both ends identical ease.
- [ ] Step 4 done: Check cyclic elements: make particle or pattern cycles whole numbers, such as two waves per second over a two-second loop gives exactly four waves, then play three loops.
- [ ] Recompute the worked example once and retest within the stated tolerance

## Same-site next reads
<a href="../animation-3d-blockout-cam/">3D blockout: lock one camera focal length before placing props</a> · <a href="../animation-storyboard-ratio/">Storyboard frames and safe areas: composing 16:9 footage that survives 9:16 crop</a>
<p>Further reading: <a href="https://animation.tvcn.org/en/article/2d-animation/">2D animation basics</a> · <a href="https://animation.tvcn.org/en/article/animation-principles/">12 animation principles</a></p>
<!-- SOURCES_START -->
Experience note: this is a TVCN teaching exercise. Values, steps and filenames are exercise settings, not field measurements or client results; method limits follow the linked TVCN guides.
<!-- SOURCES_END -->
