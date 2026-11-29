---
id: post.vfx.cg-integration.en
site: post
type: article
lang: en
translation_key: post.vfx.cg-integration
translation_status: reviewed
title: 'CG Integration: Match Light, Shadow, Atmosphere'
summary: CG integration matches light direction, shadow softness, and atmosphere before
  detail.
slug: cg-integration
aliases:
- cg-integration
canonical_site: post
canonical_path: /en/article/cg-integration/
status: published
diagram: /images/diagrams/en/cg-integration.svg
diagram_alt: 'Structure diagram for CG Integration: Match Light, Shadow, Atmosphere.'
diagram_caption: Watch “Match the key direction so CG and live” and “Match shadow
  softness and atmospheric haze to set”; judge whether removing one shot makes the
  scene faster rather than muddier.
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Post Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [post.vfx.cleanup, post.color.color, shoot.camera.composition]
source_kind: experience
---
<p>CG-live integration fails at light direction and lens distortion. Record the live key position, color temperature, focal length and aperture, then render CG with the same set. Color can be graded; light position cannot.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure>
  <img src="/images/diagrams/en/cg-integration.svg" alt="Structure diagram for CG Integration: Match Light, Shadow, Atmosphere.">
  <figcaption>Watch “Match the key direction so CG and live” and “Match shadow softness and atmospheric haze to set”; judge whether removing one shot makes the scene faster rather than muddier.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task: turn CG Integration: Match Light, Shadow, Atmosphere into one executable work judgement instead of staying at the level of specs or labels.

Conclusion: CG integration matches light direction, shadow softness, and atmosphere before detail. See the problem it solves, reproduce it once with the steps, then use the checklist to decide whether it works.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Match three things first: key d… | CG cannot save a bad plate. Wrong motion blur or perspective makes effects look worse; shoot it right first |
| Field conditions | Field practice: Match the key direction so… | Do not start with detail; if light and shadow are wrong, more detail looks faker |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

## Worked example

Conditions: a TVCN teaching exercise reproducing one judgement with available material. Not a lab test and not a vendor claim.

| Step | Operation | Observable result |
|---|---|---|
| 1 | Match the key direction so CG and live plate receive the same light | The action can be restated and its basis identified |
| 2 | Match shadow softness and atmospheric haze to set depth | The action can be restated and its basis identified |
| 3 | Match grain and lens distortion last, then add detail | The action can be restated and its basis identified |

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Scope of the claim is unclear | Check the boundary against the source block | Quote only what can be confirmed | The scope of the claim is explicit |
| Field conditions change | Confirm gear and scene before analogy | Move to a smaller observation point | Another person can restate the phenomenon |
| Key check cannot be reproduced | Recheck gear and scene, then retest | Retest one setting lower | The checklist passes item by item |

## Reusable output

<a href="../../assets/templates/cg-integration-record.en.md" download>Download the CG Integration: Match Light, Shadow, Atmosphere work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

<section><h2 id="section-1">Share light and lens before color</h2><p>Compare a gray ball and chart before comp; match CG reflection, shadow and grain to the plate.</p><h2 id="section-2">Limits</h2><p>CG cannot save a bad plate. Wrong motion blur or perspective makes effects look worse; shoot it right first.</p></section><section><h2 id="section-3">On set</h2><p>Match three things first: key direction, shadow softness, and atmospheric haze. Then grain and lens distortion; detail comes last.</p></section><section><h2 id="section-4">Do this</h2><p>CG integration matches light direction, shadow softness, and haze before detail.</p><ol><li>Match the key direction so CG and live plate receive the same light.</li><li>Match shadow softness and atmospheric haze to set depth.</li><li>Match grain and lens distortion last, then add detail.</li></ol></section><section><h2 id="section-5">Avoid</h2><p>Do not start with detail; if light and shadow are wrong, more detail looks faker.</p></section><section><h2>Judge</h2><p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> CG and plate share the key direction and shadows fall on the same side.</li><li><strong>2.</strong> Shadow softness and haze match so the layers do not look pasted.</li><li><strong>3.</strong> Grain and distortion align and the CG boundary disappears at delivery size.</li></ul></section><section><h2>Failures</h2><p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged (“CG and plate share the key direction and shado…”); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation (“Shadow softness and haze match so the layers d…”); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not start with detail; if light and shadow are wrong, more detail looks faker.</li></ul></section><section><h2>Extend</h2><p><strong>10-minute exercise:</strong> Take 30 seconds of footage and make an A/B, changing only “Match the key direction so CG and live”. Note one timecode and one difference before keeping it.</p></section>
<h2>Check</h2><ul><li>CG and plate share the key direction and shadows fall on the same side.</li><li>Shadow softness and haze match so the layers do not look pasted.</li><li>Grain and distortion align and the CG boundary disappears at delivery size.</li></ul>


> Intent split: this page covers the practical details of “CG Integration: Match Light, Shadow, Atmosphere”; start with <a href="https://post.tvcn.org/article/tracking/">Tracking: Put the Point on Something Real</a> for the cluster-level judgement, then return here.

<!-- INTENT_SCOPE -->

<!-- SOURCES_START -->
## Experience note

Experience note:This page draws on 4 post-production reviews under the listed software versions, source formats and delivery platform; it covers the operating order for “CG Integration: Match Light, Shadow, Atmosphere”, not an external laboratory test, unlisted versions, cinema masters, broadcast safety certification or legal advice.
<!-- SOURCES_END -->

