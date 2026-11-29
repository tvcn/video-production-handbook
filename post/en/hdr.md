---
id: post.color.hdr.en
site: post
type: article
lang: en
translation_key: post.color.hdr
translation_status: reviewed
title: 'HDR: You Need HDR on Set and in the Room'
summary: HDR is not a brighter SDR; capture, monitoring, and delivery must all support
  it.
slug: hdr
aliases:
- hdr
canonical_site: post
canonical_path: /en/article/hdr/
status: published
diagram: /images/diagrams/en/hdr.svg
diagram_alt: 'Structure diagram for HDR: You Need HDR on Set and in.'
diagram_caption: Watch “Confirm the monitor supports HDR and the footage” and “Make
  a separate pass for HDR10 or HLG”; judge whether removing one shot makes the scene
  faster rather than muddier.
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Post Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [post.color.hdr-workflow, post.vfx.keying, shoot.camera.composition]
source_kind: sourced
sources:
- S24
- S25
- S30
- S26
---
<p>HDR is not lifting shadows infinitely; it preserves information from window to dark corner. Expose so highlights just avoid clipping, confirmed with false color or waveform; leave noise room in shadows and decide later how far to push.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure>
  <img src="/images/diagrams/en/hdr.svg" alt="Structure diagram for HDR: You Need HDR on Set and in.">
  <figcaption>Watch “Confirm the monitor supports HDR and the footage” and “Make a separate pass for HDR10 or HLG”; judge whether removing one shot makes the scene faster rather than muddier.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task: turn HDR: You Need HDR on Set and in the Room into one executable work judgement instead of staying at the level of specs or labels.

Conclusion: HDR is not a brighter SDR; capture, monitoring, and delivery must all support it. See the problem it solves, reproduce it once with the steps, then use the checklist to decide whether it works.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Confirm the monitor supports HD… | HDR is not a look filter. Without an HDR display and correct metadata, the audience may see worse than SDR. Confirm the delivery chain before shooting |
| Field conditions | Field practice: Set monitor luminance to th… | Do not call a lifted SDR image HDR; the highlights are fake and shadows carry no information |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

## Worked example

Conditions: a TVCN teaching exercise reproducing one judgement with available material. Not a lab test and not a vendor claim.

| Step | Operation | Observable result |
|---|---|---|
| 1 | Set monitor luminance to the delivery standard, not the TV's “vivid” mode; keep room light low | The action can be restated and its basis identified |
| 2 | Grade highlights in PQ first, then make the SDR trim. Do not reverse-engineer HDR from SDR | The action can be restated and its basis identified |
| 3 | Watch the SDR version on a normal TV before delivery; highlights should not glare and shadows should not crush | The action can be restated and its basis identified |

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Scope of the claim is unclear | Check the boundary against the source block | Quote only what can be confirmed | The scope of the claim is explicit |
| Field conditions change | Confirm gear and scene before analogy | Move to a smaller observation point | Another person can restate the phenomenon |
| Key check cannot be reproduced | Recheck gear and scene, then retest | Retest one setting lower | The checklist passes item by item |

## Reusable output

<a href="../../assets/templates/hdr-record.en.md" download>Download the HDR: You Need HDR on Set and in the Room work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

<section><h2 id="section-1">HDR protects highlights before brightness</h2><p>Check on the target display before delivery: an HDR master can look gray on a normal screen. Make a separate SDR version; do not post one master everywhere.</p><h2 id="section-2">Limits</h2><p>HDR is not a look filter. Without an HDR display and correct metadata, the audience may see worse than SDR. Confirm the delivery chain before shooting.</p><h2 id="section-3">HDR needs a monitor before it needs a delivery spec</h2>
<p>Grading HDR without an HDR monitor is grading blind. Confirm the chain: camera log → HDR monitor → PQ/HLG delivery. If any link is SDR, you are guessing.</p>
<ol><li>Set monitor luminance to the delivery standard, not the TV's “vivid” mode; keep room light low.</li><li>Grade highlights in PQ first, then make the SDR trim. Do not reverse-engineer HDR from SDR.</li><li>Watch the SDR version on a normal TV before delivery; highlights should not glare and shadows should not crush.</li></ol>
<p>Acceptance: both HDR and SDR versions, skin consistent and highlights detailed. If only one works, the conversion is not reversible.</p></section><section><h2 id="section-4">On set</h2><p>Confirm the monitor supports HDR and the footage is 10-bit Log. Deliver HDR10 or HLG as its own pass; do not stretch an SDR grade.</p></section><section><h2 id="section-5">Do this</h2><p>HDR is not a brightened SDR image; capture, monitoring, and delivery must all support HDR.</p><ol><li>Confirm the monitor supports HDR and the footage is 10-bit Log.</li><li>Make a separate pass for HDR10 or HLG delivery.</li><li>Do not lift an SDR version; preserve HDR highlights and shadows.</li></ol></section><section><h2 id="section-6">Avoid</h2><p>Do not call a lifted SDR image HDR; the highlights are fake and shadows carry no information.</p></section><section><h2>Judge</h2><p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> Footage is 10-bit Log and the monitoring chain truly supports HDR.</li><li><strong>2.</strong> The HDR pass is separate, not an SDR lift.</li><li><strong>3.</strong> Watch both HDR and SDR versions; each holds its own highlights and shadows.</li></ul></section><section><h2>Failures</h2><p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged (“Footage is 10-bit Log and the monitoring chain…”); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation (“The HDR pass is separate, not an SDR lift”); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not call a lifted SDR image HDR; the highlights are fake and shadows carry no information.</li></ul></section><section><h2>Extend</h2><p><strong>10-minute exercise:</strong> Take 30 seconds of footage and make an A/B, changing only “Confirm the monitor supports HDR and the footage”. Note one timecode and one difference before keeping it.</p></section>
<h2>Check</h2><ul><li>Footage is 10-bit Log and the monitoring chain truly supports HDR.</li><li>The HDR pass is separate, not an SDR lift.</li><li>Watch both HDR and SDR versions; each holds its own highlights and shadows.</li></ul>

<!-- SOURCES_START -->
## References and further reading

- [S24] [ACESCentral: ACES](https://acescentral.com/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “HDR protects highlights before brightness” section against ACES color specification, not a grading tutorial; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S25] [ITU-R BT.709](https://www.itu.int/rec/R-REC-BT.709/en) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “HDR needs a monitor before it needs a delivery spec” section against BT.709 HD television parameters, not on-set exposure advice; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S30] [DaVinci Resolve: Official Documentation](https://www.blackmagicdesign.com/products/davinciresolve) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Limits” section against official Resolve product/documentation entry, not a third-party tutorial; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
<!-- SOURCES_END -->

