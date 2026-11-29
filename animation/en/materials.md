---
id: animation.3d.materials.en
site: animation
type: article
lang: en
translation_key: animation.3d.materials
translation_status: reviewed
title: 'Materials: Roughness and Specular'
summary: Roughness and specular decide plastic, wood, or metal before texture maps.
slug: materials
aliases:
- materials
canonical_site: animation
canonical_path: /en/article/materials/
status: published
diagram: /images/diagrams/en/materials.svg
diagram_alt: 'Structure diagram for Materials: Roughness and Specular.'
diagram_caption: Watch “Test three spheres under one light with roughness” and “Compare
  highlight size and edge softness.”; judge whether the speed split between foreground,
  midground and background reads in one move.
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Animation Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [animation.motion-graphics.mg-infographic, animation.motion-graphics.mg-rhythm, formats.documentary.documentary-template]
source_kind: sourced
sources:
- S62
- S59
- S59
---
<p>Do not start with “metal” or “wood”; start with behavior: reflection sharpness, roughness, edge translucency, dents. The same “metal” can be mirror, brushed or rusted. The difference is behavior, not the label.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure>
  <img src="/images/diagrams/en/materials.svg" alt="Structure diagram for Materials: Roughness and Specular.">
  <figcaption>Watch “Test three spheres under one light with roughness” and “Compare highlight size and edge softness.”; judge whether the speed split between foreground, midground and background reads in one move.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task: turn Materials: Roughness and Specular into one executable work judgement instead of staying at the level of specs or labels.

Conclusion: Roughness and specular decide plastic, wood, or metal before texture maps. See the problem it solves, reproduce it once with the steps, then use the checklist to decide whether it works.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Under one light, test three sph… | Materials cannot save a model. Without thickness, seams and bevels, the best texture still looks like paper. Fix shape first |
| Field conditions | Field practice: Place a known-size referenc… | Do not hide material with texture; wrong roughness looks like paper no matter the map |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

## Worked example

Conditions: a TVCN teaching exercise reproducing one judgement with available material. Not a lab test and not a vendor claim.

| Step | Operation | Observable result |
|---|---|---|
| 1 | Place a known-size reference (coin, A4 sheet) in the scene and calibrate texture repeats first | The action can be restated and its basis identified |
| 2 | Use a grayscale roughness map, not one value. Paint oil, dry and worn areas separately | The action can be restated and its basis identified |
| 3 | Start normal strength at 0.3 and add gradually; maxed-out normals darken edges | The action can be restated and its basis identified |
| 4 | Judge materials under final lighting, not default HDRI. Change the light and the material reads differently | The action can be restated and its basis identified |

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Scope of the claim is unclear | Check the boundary against the source block | Quote only what can be confirmed | The scope of the claim is explicit |
| Field conditions change | Confirm gear and scene before analogy | Move to a smaller observation point | Another person can restate the phenomenon |
| Key check cannot be reproduced | Recheck gear and scene, then retest | Retest one setting lower | The checklist passes item by item |

## Reusable output

<a href="../../assets/templates/materials-record.en.md" download>Download the Materials: Roughness and Specular work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

<section><h2 id="section-1">Ask what the surface does before naming it</h2><p>Test with a gray ball and a grid: check reflection, roughness and normal; set those three before color.</p><h2 id="section-2">Limits</h2><p>Materials cannot save a model. Without thickness, seams and bevels, the best texture still looks like paper. Fix shape first.</p><h2 id="section-3">Materials: scale first, roughness second</h2>
<p>A material looks fake not because the texture is low resolution, but because its scale is wrong. Wood grain at one meter and at ten centimeters is not the same image. Without a scale reference, roughness is also wrong.</p>
<div class="table-scroll"><table class="data-table"><thead><tr><th>Material</th><th>Define first</th><th>Common error</th></tr></thead><tbody>
<tr><td>Wood</td><td>Grain direction, board width</td><td>One tile stretched across a wall</td></tr>
<tr><td>Metal</td><td>Brush direction, roughness</td><td>All mirror, reads as plastic</td></tr>
<tr><td>Cloth</td><td>Weave density, fold scale</td><td>Texture larger than folds</td></tr>
<tr><td>Skin</td><td>Pore scale, oily zones</td><td>One roughness for the whole face</td></tr>
</tbody></table></div>
<h3>Project-level checks</h3>
<ol><li>Place a known-size reference (coin, A4 sheet) in the scene and calibrate texture repeats first.</li><li>Use a grayscale roughness map, not one value. Paint oil, dry and worn areas separately.</li><li>Start normal strength at 0.3 and add gradually; maxed-out normals darken edges.</li><li>Judge materials under final lighting, not default HDRI. Change the light and the material reads differently.</li></ol>
<p>Before delivery, make a material contact sheet: one material under hard light, backlight and shadow, to prove it is not only working in one setup.</p></section><section><h2 id="section-4">On set</h2><p>Under one light, test three spheres with roughness from 0.2 to 0.8 and watch the highlight size. Set the material before adding texture.</p></section><section><h2 id="section-5">Do this</h2><p>Materials set roughness and specular before texture; those two decide plastic, wood, or metal.</p><ol><li>Test three spheres under one light with roughness from 0.2 to 0.8.</li><li>Compare highlight size and edge softness.</li><li>Lock the material before adding texture.</li></ol></section><section><h2 id="section-6">Avoid</h2><p>Do not hide material with texture; wrong roughness looks like paper no matter the map.</p></section><section><h2>Judge</h2><p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> Three spheres show clearly different highlight sizes under one light.</li><li><strong>2.</strong> The difference between 0.2 and 0.8 roughness is nameable, not just color.</li><li><strong>3.</strong> Texture is added after material approval and does not hide highlight issues.</li></ul></section><section><h2>Failures</h2><p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged (“Three spheres show clearly different highlight…”); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation (“The difference between 0.2 and 0.8 roughness i…”); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not hide material with texture; wrong roughness looks like paper no matter the map.</li></ul></section><section><h2>Extend</h2><p><strong>10-minute exercise:</strong> Draw three keys at 24 fps, change only “Compare highlight size and edge softness.”, and export two seconds. If the weight still does not read, add anticipation before adding blur.</p></section>
<h2>Check</h2><ul><li>Three spheres show clearly different highlight sizes under one light.</li><li>The difference between 0.2 and 0.8 roughness is nameable, not just color.</li><li>Texture is added after material approval and does not hide highlight issues.</li></ul>

<!-- SOURCES_START -->
## References and further reading

- [S62] [Blender: Official Manual](https://docs.blender.org/manual/en/latest/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Materials: scale first, roughness second” section against Blender manual, not an industry pipeline standard; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S59] [Adobe: After Effects Guide](https://helpx.adobe.com/after-effects/user-guide.html) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Ask what the surface does before naming it” section against official After Effects guide, not a verdict on compositing aesthetics; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
<!-- SOURCES_END -->

