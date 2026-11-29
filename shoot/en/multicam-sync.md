---
id: shoot.multicam.multicam-sync.en
site: shoot
type: article
lang: en
translation_key: shoot.multicam.multicam-sync
translation_status: reviewed
title: 'Multicam Sync: Timecode and a Camera Map'
summary: Draw the camera map, then sync timecode. The edit must know which camera
  stood where.
slug: multicam-sync
aliases:
- multicam-sync
canonical_site: shoot
canonical_path: /en/article/multicam-sync/
status: published
diagram: /images/diagrams/en/multicam-sync.svg
diagram_alt: 'Structure diagram for Multicam Sync: Timecode and a Camera Map.'
diagram_caption: Watch “Draw a top-down map and label what size” and “Sync by timecode
  or clap and confirm all”; judge whether highlights, skin and sound survive together.
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Shoot Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [shoot.camera.nd-filter, shoot.lighting.night-interior, post.color.color]
source_kind: sourced
sources:
- S67
- S28
- S23
- S53
---
<p>With timecode, jam sync; without it, use a shared clap or flash. Every camera must see the same event and align by audio waveform; do not guess from picture.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure>
  <img src="/images/diagrams/en/multicam-sync.svg" alt="Structure diagram for Multicam Sync: Timecode and a Camera Map.">
  <figcaption>Watch “Draw a top-down map and label what size” and “Sync by timecode or clap and confirm all”; judge whether highlights, skin and sound survive together.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task: turn Multicam Sync: Timecode and a Camera Map into one executable work judgement instead of staying at the level of specs or labels.

Conclusion: Draw the camera map, then sync timecode. The edit must know which camera stood where. See the problem it solves, reproduce it once with the steps, then use the checklist to decide whether it works.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Draw a top-down camera map and… | Sync is not one-time. Long records drift; realign every twenty to thirty minutes, and use a timecode generator for critical scenes |
| Field conditions | Field practice: Draw a top-down map and lab… | Do not put two cameras on the same size; multicam is not duplicate cam |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

## Worked example

Conditions: a TVCN teaching exercise reproducing one judgement with available material. Not a lab test and not a vendor claim.

| Step | Operation | Observable result |
|---|---|---|
| 1 | Draw a top-down map and label what size A, B, and C shoot | The action can be restated and its basis identified |
| 2 | Sync by timecode or clap and confirm all three angles align | The action can be restated and its basis identified |
| 3 | Check that each camera contributes different information, not the same size | The action can be restated and its basis identified |

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Scope of the claim is unclear | Check the boundary against the source block | Quote only what can be confirmed | The scope of the claim is explicit |
| Field conditions change | Confirm gear and scene before analogy | Move to a smaller observation point | Another person can restate the phenomenon |
| Key check cannot be reproduced | Recheck gear and scene, then retest | Retest one setting lower | The checklist passes item by item |

## Reusable output

<a href="../../assets/templates/multicam-sync-record.en.md" download>Download the Multicam Sync: Timecode and a Camera Map work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

<section><h2 id="section-1">Unify the time base before multicam</h2><p>Match frame rate, shutter, white balance and audio sample rate. Color can be matched later; mixed frame rates cannot sync losslessly.</p><h2 id="section-2">Limits</h2><p>Sync is not one-time. Long records drift; realign every twenty to thirty minutes, and use a timecode generator for critical scenes.</p></section><section><h2 id="section-3">On set</h2><p>Draw a top-down camera map and mark what A, B, and C cover. Sync by timecode or a clap; the editor uses the map to find the take.</p></section><section><h2 id="section-4">Do this</h2><p>Multicam starts with a camera map, then timecode. The edit must know where each camera stood. Two cameras on the same size is repetition, not coverage.</p><ol><li>Draw a top-down map and label what size A, B, and C shoot.</li><li>Sync by timecode or clap and confirm all three angles align.</li><li>Check that each camera contributes different information, not the same size.</li></ol></section><section><h2 id="section-5">Avoid</h2><p>Do not put two cameras on the same size; multicam is not duplicate cam.</p></section><section><h2>Judge</h2><p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> The map shows what A, B, and C each cover with no duplicate size.</li><li><strong>2.</strong> All three angles align frame-accurately on the timeline.</li><li><strong>3.</strong> Each angle offers different information, so cuts have a reason.</li></ul></section><section><h2>Failures</h2><p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged (“The map shows what A, B, and C each cover with…”); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation (“All three angles align frame-accurately on the…”); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not put two cameras on the same size; multicam is not duplicate cam.</li></ul></section><section><h2>Extend</h2><p><strong>10-minute exercise:</strong> Shoot three 10-second takes by the same window, changing only “Draw a top-down map and label what size”. Compare highlights, skin and background; keep the one that is editable.</p></section>
<h2>Check</h2><ul><li>The map shows what A, B, and C each cover with no duplicate size.</li><li>All three angles align frame-accurately on the timeline.</li><li>Each angle offers different information, so cuts have a reason.</li></ul>

<!-- SOURCES_START -->
## References and further reading

- [S67] [IETF: RFC 8216 (HLS)](https://datatracker.ietf.org/doc/html/rfc8216) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Unify the time base before multicam” section against HLS protocol spec, not live-operations advice; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S28] [Netflix: Partner Help](https://partnerhelp.netflixstudios.com/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Limits” section against Netflix delivery help, not general platform rules; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S23] [SMPTE: Standards](https://www.smpte.org/standards) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “On set” section against SMPTE standards portal, not specific camera specs; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
<!-- SOURCES_END -->

