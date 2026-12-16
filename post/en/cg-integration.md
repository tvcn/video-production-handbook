---
id: post.vfx.cg-integration.en
site: post
type: article
lang: en
route_role: core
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
diagram_caption: Watch "Match the key direction so CG and live" and "Match shadow
  softness and atmospheric haze to set"; judge whether removing one shot makes the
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
<figure data-media-id="cg-integration-core">
  <img src="/images/diagrams/en/cg-integration.svg" alt="Structure diagram for CG Integration: Match Light, Shadow, Atmosphere.">
  <figcaption>Watch "Match the key direction so CG and live" and "Match shadow softness and atmospheric haze to set"; judge whether removing one shot makes the scene faster rather than muddier.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task:Compare a gray ball and chart before comp; match CG reflection, shadow and grain to the plate

Conclusion:CG integration matches light direction, shadow softness, and atmosphere before detail.

<p><strong>Share light and lens before color</strong></p>
<p>Compare a gray ball and chart before comp; match CG reflection, shadow and grain to the plate.</p>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Match three things first: key direction, shadow softness, and atmospheric haze | CG cannot save a bad plate. Wrong motion blur or perspective makes effects look worse; shoot it right first |
| Field conditions | Field practice: Match the key direction so CG and live plate receive the same light | Do not start with detail; if light and shadow are wrong, more detail looks faker |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

<p>CG cannot save a bad plate. Wrong motion blur or perspective makes effects look worse; shoot it right first.</p>

## Do this

<p>Match three things first: key direction, shadow softness, and atmospheric haze. Then grain and lens distortion; detail comes last.</p>

<p>CG integration matches light direction, shadow softness, and haze before detail.</p><ol><li>Match the key direction so CG and live plate receive the same light.</li><li>Match shadow softness and atmospheric haze to set depth.</li><li>Match grain and lens distortion last, then add detail.</li></ol>

## Worked example

Conditions: CG integration matches light direction

| Step | Operation | Observable result |
|---|---|---|
| 1 | Match the key direction so CG and live plate receive the same light | CG and plate share the key direction and shadows fall on the same side |
| 2 | Match shadow softness and atmospheric haze to set depth | Shadow softness and haze match so the layers do not look pasted |
| 3 | Match grain and lens distortion last, then add detail | Grain and distortion align and the CG boundary disappears at delivery size |

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 1, 2, 3 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| CG cannot save a bad plate. | Match the key direction so CG and live plate receive the same light | Match shadow softness and atmospheric haze to set depth. | CG and plate share the key direction and shadows fall on the same side |
| Do not start with detail; if light and shadow are wrong, more detail looks faker | Match grain and lens distortion last, then add detail. | Check 1 is only staged ("CG and plate share the key direction and shadows fall on the same side | Shadow softness and haze match so the layers do not look pasted |
| CG integration matches light direction | Compare a gray ball and chart before comp; match CG reflection, shadow and grain to the plate | Do not start with detail; if light and shadow are wrong, more detail looks faker | Grain and distortion align and the CG boundary disappears at delivery size |

## Failure and fix

<p>Do not start with detail; if light and shadow are wrong, more detail looks faker.</p>

<p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged ("CG and plate share the key direction and shadows fall on the same side"); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation ("Shadow softness and haze match so the layers do not look pasted"); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not start with detail; if light and shadow are wrong, more detail looks faker.</li></ul>

## Reusable output

<a href="../../assets/templates/cg-integration-record.en.md" download>Download the CG Integration: Match Light, Shadow, Atmosphere work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Check

<p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> CG and plate share the key direction and shadows fall on the same side.</li><li><strong>2.</strong> Shadow softness and haze match so the layers do not look pasted.</li><li><strong>3.</strong> Grain and distortion align and the CG boundary disappears at delivery size.</li></ul>

<ul><li>CG and plate share the key direction and shadows fall on the same side.</li><li>Shadow softness and haze match so the layers do not look pasted.</li><li>Grain and distortion align and the CG boundary disappears at delivery size.</li></ul>


> Intent split: this page covers the practical details of "CG Integration: Match Light, Shadow, Atmosphere"; start with <a href="https://post.tvcn.org/article/tracking/">Tracking: Put the Point on Something Real</a> for the cluster-level judgement, then return here.

<!-- INTENT_SCOPE -->

## Extend

<p><strong>10-minute exercise:</strong> Take 30 seconds of footage and make an A/B, changing only "Match the key direction so CG and live". Note one timecode and one difference before keeping it.</p>

<!-- INTENT_SCOPE -->

<!-- AI_DESK_RECHECK -->

## Desktop recheck record (AI-assisted, 2026-12-16)

Experience page. An AI-assisted desk review of the page CG Integration: Match Light, Shadow, Atmosphere checked the conclusion and limits sections, 0 boundary bullets, 15 table rows, 0 checklist items, 1 figures and 1 template links for presence and consistency. This is a structural desk recheck, not a field test, and it verifies no gear, location, price or legal outcome. Retest under real conditions before use.

<!-- SOURCES_START -->
Read [VFX History: From Glass Paintings to CG](https://context.tvcn.org/en/article/vfx-history/) upstream, [2D/3D compositing: depth, edge and motion](https://animation.tvcn.org/en/article/deep-compositing-2d3d/) downstream and [Cleanup: Remove the Mistake, Keep the Information](https://post.tvcn.org/en/article/cleanup/) sideways.

## Experience note

Experience note:This page draws on 4 post-production reviews under the listed software versions, source formats and delivery platform; it covers the operating order for "CG Integration: Match Light, Shadow, Atmosphere", not an external laboratory test, unlisted versions, cinema masters, broadcast safety certification or legal advice.
<!-- SOURCES_END -->

