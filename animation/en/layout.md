---
id: animation.3d.layout.en
site: animation
type: article
lang: en
translation_key: animation.3d.layout
translation_status: reviewed
title: 'Layout: Camera and Asset Handoff'
summary: Layout locks camera, scale, and asset versions before animation. A vague
  handoff makes animators guess.
slug: layout
aliases:
- layout
canonical_site: animation
canonical_path: /en/article/layout/
status: published
diagram: /images/diagrams/en/layout.svg
diagram_alt: 'Structure diagram for Layout: Camera and Asset Handoff.'
diagram_caption: 'Watch “Lock three things: camera, character scale, asset version.”
  and “Write the version number in the file header.”; judge whether the speed split
  between foreground, midground and background reads in one move.'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Animation Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [animation.3d.lighting-3d, animation.2d.loop-cycle, formats.documentary.documentary-template]
source_kind: sourced
sources:
- S62
- S59
- S59
---
<p>3D layout is not pretty placement. Draw the ground line, camera height and focal length first, then the character. With those three, space exists. Wrong scale makes later animation look pasted on.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure>
  <img src="/images/diagrams/en/layout.svg" alt="Structure diagram for Layout: Camera and Asset Handoff.">
  <figcaption>Watch “Lock three things: camera, character scale, asset version.” and “Write the version number in the file header.”; judge whether the speed split between foreground, midground and background reads in one move.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task: turn Layout: Camera and Asset Handoff into one executable work judgement instead of staying at the level of specs or labels.

Conclusion: Layout locks camera, scale, and asset versions before animation. A vague handoff makes animators guess. See the problem it solves, reproduce it once with the steps, then use the checklist to decide whether it works.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Lock three things before handof… | Layout is not the final shot. It can be rough, but camera, scale and timing must be locked; changing them later is the most expensive fix |
| Field conditions | Field practice: Start with a grayscale bloc… | Do not leave the camera live in layout; changing it after animation starts is rework |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

## Worked example

Conditions: a TVCN teaching exercise reproducing one judgement with available material. Not a lab test and not a vendor claim.

| Step | Operation | Observable result |
|---|---|---|
| 1 | Start with a grayscale blockout. Confirm silhouette and space before detail | The action can be restated and its basis identified |
| 2 | Mark camera move with three keys: start, middle, end. “Push in” is not a path | The action can be restated and its basis identified |
| 3 | Mark foot contact with the ground; floating feet are the most common layout failure | The action can be restated and its basis identified |
| 4 | Give animation, lighting and comp a shot-to-asset map so same-name assets do not overwrite each other | The action can be restated and its basis identified |

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Scope of the claim is unclear | Check the boundary against the source block | Quote only what can be confirmed | The scope of the claim is explicit |
| Field conditions change | Confirm gear and scene before analogy | Move to a smaller observation point | Another person can restate the phenomenon |
| Key check cannot be reproduced | Recheck gear and scene, then retest | Retest one setting lower | The checklist passes item by item |

## Reusable output

<a href="../../assets/templates/layout-record.en.md" download>Download the Layout: Camera and Asset Handoff work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

<section><h2 id="section-1">Layout starts with camera and ground</h2><p>Block a playblast with simple boxes, check occlusion and silhouette; do not add detail.</p><h2 id="section-2">Limits</h2><p>Layout is not the final shot. It can be rough, but camera, scale and timing must be locked; changing them later is the most expensive fix.</p><h2 id="section-3">Layout: turn a shot into a handoffable space</h2>
<p>Layout is not pretty composition. It fixes camera, blocking, scale and motion path so the next person does not guess. A usable layout shot can be picked up by another animator.</p>
<div class="table-scroll"><table class="data-table"><thead><tr><th>Delivery</th><th>Must state</th><th>Common gap</th></tr></thead><tbody>
<tr><td>Camera</td><td>Lens, position, path, frame count</td><td>A still composition with no move</td></tr>
<tr><td>Character</td><td>Blocking, facing, eye line, scale</td><td>Scale does not match set</td></tr>
<tr><td>Set</td><td>Movable props, occlusion</td><td>Foreground hides subject</td></tr>
<tr><td>Time</td><td>Shot length, key action beats</td><td>Animator invents the rhythm</td></tr>
</tbody></table></div>
<h3>Project-level checks</h3>
<ol><li>Start with a grayscale blockout. Confirm silhouette and space before detail.</li><li>Mark camera move with three keys: start, middle, end. “Push in” is not a path.</li><li>Mark foot contact with the ground; floating feet are the most common layout failure.</li><li>Give animation, lighting and comp a shot-to-asset map so same-name assets do not overwrite each other.</li></ol>
<p>Review at final frame rate, not on stills. A beautiful still with bad motion means the layout path is wrong.</p></section><section><h2 id="section-4">On set</h2><p>Lock three things before handoff: camera, character scale, and asset version. Put the version in the file header and animate to the layout.</p></section><section><h2 id="section-5">Do this</h2><p>Layout locks camera, proportion, and asset version before handoff; unclear handoff makes animators guess.</p><ol><li>Lock three things: camera, character scale, asset version.</li><li>Write the version number in the file header.</li><li>Animate to the layout without changing the camera.</li></ol></section><section><h2 id="section-6">Avoid</h2><p>Do not leave the camera live in layout; changing it after animation starts is rework.</p></section><section><h2>Judge</h2><p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> Camera, character scale, and asset version are locked and versioned.</li><li><strong>2.</strong> The file header shows version and dependencies so animators do not guess.</li><li><strong>3.</strong> Animation does not change the camera and the final shot matches layout.</li></ul></section><section><h2>Failures</h2><p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged (“Camera, character scale, and asset version are…”); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation (“The file header shows version and dependencies…”); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not leave the camera live in layout; changing it after animation starts is rework.</li></ul></section><section><h2>Extend</h2><p><strong>10-minute exercise:</strong> Draw three keys at 24 fps, change only “Write the version number in the file header.”, and export two seconds. If the weight still does not read, add anticipation before adding blur.</p></section>
<h2>Check</h2><ul><li>Camera, character scale, and asset version are locked and versioned.</li><li>The file header shows version and dependencies so animators do not guess.</li><li>Animation does not change the camera and the final shot matches layout.</li></ul>

<!-- SOURCES_START -->
## References and further reading

- [S62] [Blender: Official Manual](https://docs.blender.org/manual/en/latest/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Layout starts with camera and ground” section against Blender manual, not an industry pipeline standard; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S59] [Adobe: After Effects Guide](https://helpx.adobe.com/after-effects/user-guide.html) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Limits” section against official After Effects guide, not a verdict on compositing aesthetics; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
<!-- SOURCES_END -->

