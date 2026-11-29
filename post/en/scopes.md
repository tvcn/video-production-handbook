---
id: post.color.scopes.en
site: post
type: article
lang: en
translation_key: post.color.scopes
translation_status: reviewed
title: 'Scopes: Black, White, Skin'
summary: 'Scopes answer three things: dead blacks, clipped whites, and skin line drift.'
slug: scopes
aliases:
- scopes
canonical_site: post
canonical_path: /en/article/scopes/
status: published
diagram: /images/diagrams/en/scopes.svg
diagram_alt: 'Structure diagram for Scopes: Black, White, Skin.'
diagram_caption: Watch “Keep black at or above 0 and white” and “Put the skin line
  inside the vector scope's”; judge whether removing one shot makes the scene faster
  rather than muddier.
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Post Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [post.accessibility.sdh, post.color.secondary-correction, shoot.camera.composition]
source_kind: sourced
sources:
- S24
- S25
- S30
- S24
---
<p>Waveform shows overall brightness and clipped highlights; vector shows saturation and hue; RGB parade shows channel alignment. Use all three to separate “bright” from “cast.”</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure>
  <img src="/images/diagrams/en/scopes.svg" alt="Structure diagram for Scopes: Black, White, Skin.">
  <figcaption>Watch “Keep black at or above 0 and white” and “Put the skin line inside the vector scope&#x27;s”; judge whether removing one shot makes the scene faster rather than muddier.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task: turn Scopes: Black, White, Skin into one executable work judgement instead of staying at the level of specs or labels.

Conclusion: Scopes answer three things: dead blacks, clipped whites, and skin line drift. See the problem it solves, reproduce it once with the steps, then use the checklist to decide whether it works.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Keep black above 0 and white be… | Scopes are not creative judges. Stylized low contrast, night and backlight can look “wrong”; set intention before reading them |
| Field conditions | Field practice: Keep black at or above 0 an… | Do not replace scopes with your eyes; an uncalibrated monitor lies too |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

## Worked example

Conditions: a TVCN teaching exercise reproducing one judgement with available material. Not a lab test and not a vendor claim.

| Step | Operation | Observable result |
|---|---|---|
| 1 | Keep black at or above 0 and white at or below 100 | The action can be restated and its basis identified |
| 2 | Put the skin line inside the vector scope's skin zone | The action can be restated and its basis identified |
| 3 | If it skews red, lower saturation or adjust white balance; do not guess by eye | The action can be restated and its basis identified |

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Scope of the claim is unclear | Check the boundary against the source block | Quote only what can be confirmed | The scope of the claim is explicit |
| Field conditions change | Confirm gear and scene before analogy | Move to a smaller observation point | Another person can restate the phenomenon |
| Key check cannot be reproduced | Recheck gear and scene, then retest | Retest one setting lower | The checklist passes item by item |

## Reusable output

<a href="../../assets/templates/scopes-record.en.md" download>Download the Scopes: Black, White, Skin work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

<section><h2 id="section-1">Waveform for luma, vector for color, parade for separation</h2><p>Check parade black and white balance, then vector skin line, then waveform highlights; do not conclude from one scope.</p><h2 id="section-2">Limits</h2><p>Scopes are not creative judges. Stylized low contrast, night and backlight can look “wrong”; set intention before reading them.</p></section><section><h2 id="section-3">On set</h2><p>Keep black above 0 and white below 100. Put the skin line in the skin patch on the vectorscope; if it drifts red, lower saturation or fix white balance.</p></section><section><h2 id="section-4">Do this</h2><p>Scopes answer three things: are blacks crushed, are whites clipped, is skin off.</p><ol><li>Keep black at or above 0 and white at or below 100.</li><li>Put the skin line inside the vector scope's skin zone.</li><li>If it skews red, lower saturation or adjust white balance; do not guess by eye.</li></ol></section><section><h2 id="section-5">Avoid</h2><p>Do not replace scopes with your eyes; an uncalibrated monitor lies too.</p></section><section><h2>Judge</h2><p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> Black does not go below 0 and white does not exceed 100.</li><li><strong>2.</strong> The skin line sits in the skin zone without a red or green shift.</li><li><strong>3.</strong> Before-and-after scope grabs show a change that maps to a specific parameter.</li></ul></section><section><h2>Failures</h2><p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged (“Black does not go below 0 and white does not e…”); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation (“The skin line sits in the skin zone without a…”); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not replace scopes with your eyes; an uncalibrated monitor lies too.</li></ul></section><section><h2>Extend</h2><p><strong>10-minute exercise:</strong> Take 30 seconds of footage and make an A/B, changing only “Keep black at or above 0 and white”. Note one timecode and one difference before keeping it.</p></section>
<h2>Check</h2><ul><li>Black does not go below 0 and white does not exceed 100.</li><li>The skin line sits in the skin zone without a red or green shift.</li><li>Before-and-after scope grabs show a change that maps to a specific parameter.</li></ul>

<!-- SOURCES_START -->
## References and further reading

- [S24] [ACESCentral: ACES](https://acescentral.com/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Waveform for luma, vector for color, parade for separation” section against ACES color specification, not a grading tutorial; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S25] [ITU-R BT.709](https://www.itu.int/rec/R-REC-BT.709/en) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Limits” section against BT.709 HD television parameters, not on-set exposure advice; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S30] [DaVinci Resolve: Official Documentation](https://www.blackmagicdesign.com/products/davinciresolve) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “On set” section against official Resolve product/documentation entry, not a third-party tutorial; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
<!-- SOURCES_END -->

