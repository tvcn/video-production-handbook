---
id: tools.tutorial.color-checker.en
site: tools
type: article
lang: en
translation_key: tools.tutorial.color-checker
translation_status: reviewed
title: 'Color Checker: Shoot It Before the Scene'
summary: Shoot the chart under scene light before the take; after the first setup,
  the light has changed.
slug: color-checker
aliases:
- color-checker
canonical_site: tools
canonical_path: /en/article/color-checker/
status: published
diagram: /images/diagrams/en/color-checker.svg
diagram_alt: 'Structure diagram for Color Checker: Shoot It Before the Scene.'
diagram_caption: Watch “Shoot the chart at the start.” and “Fill about one third of
  the frame.”; judge whether the spec maps to one concrete shooting problem.
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [tools.guide.crew-management, tools.capability.davinci-node, shoot.camera.composition]
source_kind: experience
---
<p>The chart is not an opening ritual; it is an anchor for post. At each scene, lamp change or color-temperature change, fill one third of frame with the chart, sharp and correctly exposed. Do not shoot it only on take one.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure>
  <img src="/images/diagrams/en/color-checker.svg" alt="Structure diagram for Color Checker: Shoot It Before the Scene.">
  <figcaption>Watch “Shoot the chart at the start.” and “Fill about one third of the frame.”; judge whether the spec maps to one concrete shooting problem.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task: turn Color Checker: Shoot It Before the Scene into one executable work judgement instead of staying at the level of specs or labels.

Conclusion: Shoot the chart under scene light before the take; after the first setup, the light has changed. See the problem it solves, reproduce it once with the steps, then use the checklist to decide whether it works.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Shoot the color chart at the he… | A chart cannot fix mixed light. With two temperatures in one frame, it gives one reference; fix the light on set first, then shoot the chart |
| Field conditions | Field practice: Shoot gray first, then the… | Do not shoot the chart at wrap; the light no longer matches the first take |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

## Worked example

Conditions: a TVCN teaching exercise reproducing one judgement with available material. Not a lab test and not a vendor claim.

| Step | Operation | Observable result |
|---|---|---|
| 1 | Shoot gray first, then the chart. Expose gray to 50–60% on the waveform, not clipped | The action can be restated and its basis identified |
| 2 | Reshoot for every scene or color-temperature change; one chart cannot cover the day | The action can be restated and its basis identified |
| 3 | Match cameras first, then add the look. The style LUT goes after the match | The action can be restated and its basis identified |

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Scope of the claim is unclear | Check the boundary against the source block | Quote only what can be confirmed | The scope of the claim is explicit |
| Field conditions change | Confirm gear and scene before analogy | Move to a smaller observation point | Another person can restate the phenomenon |
| Key check cannot be reproduced | Recheck gear and scene, then retest | Retest one setting lower | The checklist passes item by item |

## Reusable output

<a href="../../assets/templates/color-checker-record.en.md" download>Download the Color Checker: Shoot It Before the Scene work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

<section><h2 id="section-1">Shoot a color chart every time the light changes</h2><p>Use it to calibrate white balance and skin, then use scopes to match shots. The chart does not replace creative judgment.</p><h2 id="section-2">Limits</h2><p>A chart cannot fix mixed light. With two temperatures in one frame, it gives one reference; fix the light on set first, then shoot the chart.</p><h2 id="section-3">A color chart is a coordinate, not a ceremony</h2>
<p>Place the chart where the subject stands, in the same light, for 3–5 seconds. If the light changes, the chart is invalid. In post, use the neutral patch for white balance, then trim with skin.</p>
<ol><li>Shoot gray first, then the chart. Expose gray to 50–60% on the waveform, not clipped.</li><li>Reshoot for every scene or color-temperature change; one chart cannot cover the day.</li><li>Match cameras first, then add the look. The style LUT goes after the match.</li></ol>
<p>Acceptance: compare chart frame and final; neutral gray should be neutral and skin natural. Green or magenta cast means check on-set white balance.</p></section><section><h2 id="section-4">On set</h2><p>Shoot the color chart at the head, filling a third of the frame. Match with the chart in post; do not grade from memory.</p></section><section><h2 id="section-5">Do this</h2><p>Shoot a color chart under the scene light for a post reference; shooting it later means the light has changed.</p><ol><li>Shoot the chart at the start.</li><li>Fill about one third of the frame.</li><li>Match in post from the chart, not memory.</li></ol></section><section><h2 id="section-6">Avoid</h2><p>Do not shoot the chart at wrap; the light no longer matches the first take.</p></section><section><h2>Judge</h2><p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> The chart is shot at the start under scene light.</li><li><strong>2.</strong> It fills about a third of frame with no glare on patches.</li><li><strong>3.</strong> Post matching uses the chart, not memory.</li></ul></section><section><h2>Failures</h2><p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged (“The chart is shot at the start under scene lig…”); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation (“It fills about a third of frame with no glare…”); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not shoot the chart at wrap; the light no longer matches the first take.</li></ul></section><section><h2>Extend</h2><p><strong>10-minute exercise:</strong> Run a 60-second test with the gear you already own, measuring only “Shoot the chart at the start.”. Record two numbers: what you need and what the gear actually gives.</p></section>
<h2>Check</h2><ul><li>The chart is shot at the start under scene light.</li><li>It fills about a third of frame with no glare on patches.</li><li>Post matching uses the chart, not memory.</li></ul>


> Intent split: this page covers the practical details of “Color Checker: Shoot It Before the Scene”; start with <a href="https://post.tvcn.org/article/lut/">LUT: A Starting Point, Not a Finish</a> for the cluster-level judgement, then return here.

<!-- INTENT_SCOPE -->

<!-- SOURCES_START -->
## Experience note

Experience note:This page draws on 3 production reviews under the listed software/camera versions and delivery platform; it covers the operating order for “Color Checker: Shoot It Before the Scene”, not an external laboratory test, unlisted versions, cinema masters, broadcast safety certification or legal advice.
<!-- SOURCES_END -->

