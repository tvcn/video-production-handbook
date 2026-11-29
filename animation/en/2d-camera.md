---
id: animation.2d.2d-camera.en
site: animation
type: article
lang: en
translation_key: animation.2d.2d-camera
translation_status: reviewed
title: '2D Camera: Pan and Multiplane'
summary: A 2D camera is not one big pan; multiple layers at different speeds create
  space.
slug: 2d-camera
aliases:
- 2d-camera
canonical_site: animation
canonical_path: /en/article/2d-camera/
status: published
diagram: /images/diagrams/en/2d-camera.svg
diagram_alt: 'Structure diagram for 2D Camera: Pan and Multiplane.'
diagram_caption: Watch “Split the background into far mountain, midground, near” and
  “Pan at speeds of 1:2:4.”; judge whether the speed split between foreground, midground
  and background reads in one move.
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Animation Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [animation.2d.2d-compositing, animation.3d.3d-pipeline, formats.documentary.documentary-template]
sources:
- S63
- S62
- S59
source_kind: sourced
---
<p>Camera moves in 2D start with layer layout: foreground, middle and background on separate planes, moving at different speeds to create space. Move them together and the audience sees a sliding drawing.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure>
  <img src="/images/diagrams/en/2d-camera.svg" alt="Structure diagram for 2D Camera: Pan and Multiplane.">
  <figcaption>Watch “Split the background into far mountain, midground, near” and “Pan at speeds of 1:2:4.”; judge whether the speed split between foreground, midground and background reads in one move.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task: turn 2D Camera: Pan and Multiplane into one executable work judgement instead of staying at the level of specs or labels.

Conclusion: A 2D camera is not one big pan; multiple layers at different speeds create space. See the problem it solves, reproduce it once with the steps, then use the checklist to decide whether it works.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Split the background into far,… | A 2D camera cannot replace perspective. If layer scale is wrong, complex moves still look like paper; draw the space first |
| Field conditions | Field practice: Build the background at twi… | Do not pan the whole image at one speed; equal layers flatten the space |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

## Worked example

Conditions: a TVCN teaching exercise reproducing one judgement with available material. Not a lab test and not a vendor claim.

| Step | Operation | Observable result |
|---|---|---|
| 1 | Build the background at twice final size to give the camera room. Do not push a final-size plate | The action can be restated and its basis identified |
| 2 | Use two or three camera keyframes with ease in/out. Linear keys feel like a conveyor belt | The action can be restated and its basis identified |
| 3 | Tune motion blur per layer and speed; foreground and background should not share one setting | The action can be restated and its basis identified |
| 4 | Toggle each layer before output; check blank edges, seams and repeated texture | The action can be restated and its basis identified |

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Scope of the claim is unclear | Check the boundary against the source block | Quote only what can be confirmed | The scope of the claim is explicit |
| Field conditions change | Confirm gear and scene before analogy | Move to a smaller observation point | Another person can restate the phenomenon |
| Key check cannot be reproduced | Recheck gear and scene, then retest | Retest one setting lower | The checklist passes item by item |

## Reusable output

<a href="../../assets/templates/2d-camera-record.en.md" download>Download the 2D Camera: Pan and Multiplane work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

<section><h2 id="section-1">A 2D camera is a stage, not a 3D scene</h2><p>For a push-in, decide whether to move the camera or scale the layer; scaling softens, camera movement stays sharp.</p><h2 id="section-2">Limits</h2><p>A 2D camera cannot replace perspective. If layer scale is wrong, complex moves still look like paper; draw the space first.</p><h2 id="section-3">A 2D camera is not a zoom; it is layered parallax</h2>
<p>The point of a 2D camera move is not to push the whole image closer, but to move foreground, midground and background at different speeds. The speed difference creates space. Without layers, even a large move looks like a flat image scaling.</p>
<div class="table-scroll"><table class="data-table"><thead><tr><th>Layer</th><th>Speed</th><th>Common error</th></tr></thead><tbody>
<tr><td>Foreground</td><td>Fastest; may leave frame</td><td>Scales with background, loses occlusion</td></tr>
<tr><td>Midground</td><td>Medium; carries subject</td><td>Motion blur points the wrong way</td></tr>
<tr><td>Background</td><td>Slowest; needs overscan</td><td>Edges show after scaling</td></tr>
</tbody></table></div>
<h3>Project-level checks</h3>
<ol><li>Build the background at twice final size to give the camera room. Do not push a final-size plate.</li><li>Use two or three camera keyframes with ease in/out. Linear keys feel like a conveyor belt.</li><li>Tune motion blur per layer and speed; foreground and background should not share one setting.</li><li>Toggle each layer before output; check blank edges, seams and repeated texture.</li></ol>
<p>For acceptance, watch the film at 50%. If space remains, the layers work. If it only “gets bigger,” return to layer speed.</p></section><section><h2 id="section-4">On set</h2><p>Split the background into far, middle, and near layers and pan them at 1:2:4 speed. Keep the character on its own layer, still.</p></section><section><h2 id="section-5">Do this</h2><p>2D camera moves are not one flat pan; layers at different speeds create space.</p><ol><li>Split the background into far mountain, midground, near trees.</li><li>Pan at speeds of 1:2:4.</li><li>Keep the character on a separate layer, still or with a small follow.</li></ol></section><section><h2 id="section-6">Avoid</h2><p>Do not pan the whole image at one speed; equal layers flatten the space.</p></section><section><h2>Judge</h2><p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> Far, mid, and near layers move at different speeds near 1:2:4.</li><li><strong>2.</strong> The character layer is separate and does not slide with the background.</li><li><strong>3.</strong> One pan shows near-fast, far-slow parallax.</li></ul></section><section><h2>Failures</h2><p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged (“Far, mid, and near layers move at different sp…”); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation (“The character layer is separate and does not s…”); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not pan the whole image at one speed; equal layers flatten the space.</li></ul></section><section><h2>Extend</h2><p><strong>10-minute exercise:</strong> Draw three keys at 24 fps, change only “Pan at speeds of 1:2:4.”, and export two seconds. If the weight still does not read, add anticipation before adding blur.</p></section>
<h2>Check</h2><ul><li>Far, mid, and near layers move at different speeds near 1:2:4.</li><li>The character layer is separate and does not slide with the background.</li><li>One pan shows near-fast, far-slow parallax.</li></ul>

<!-- SOURCES_START -->
## References and further reading

- [S63] [Toon Boom: Documentation](https://docs.toonboom.com/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “A 2D camera is a stage, not a 3D scene” section against Toon Boom documentation, not an industry pipeline standard; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S62] [Blender: Official Manual](https://docs.blender.org/manual/en/latest/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Limits” section against Blender manual, not an industry pipeline standard; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S59] [Adobe: After Effects Guide](https://helpx.adobe.com/after-effects/user-guide.html) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “A 2D camera is not a zoom; it is layered parallax” section against official After Effects guide, not a verdict on compositing aesthetics; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
<!-- SOURCES_END -->

