---
id: tools.tutorial.sync-multicam.en
site: tools
type: article
lang: en
translation_key: tools.tutorial.sync-multicam
translation_status: reviewed
title: 'Multicam Sync: Timecode and Clap'
summary: Sync timecode first, clap as backup; with both, the edit can cut confidently.
slug: sync-multicam
aliases:
- sync-multicam
canonical_site: tools
canonical_path: /en/article/sync-multicam/
status: published
diagram: /images/diagrams/en/sync-multicam.svg
diagram_alt: 'Structure diagram for Multicam Sync: Timecode and Clap.'
diagram_caption: Watch “Sync timecode, then clap once more.” and “Build a multicam
  clip in the edit.”; judge whether the spec maps to one concrete shooting problem.
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [tools.test.test-protocols, tools.capability.timecode, shoot.camera.composition]
source_kind: sourced
sources:
- S23
- S67
- S67
---
<p>Without timecode, use a clap, a line or a flash seen by every camera. Align by audio waveform in the edit; do not drag by “looks close.”</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure>
  <img src="/images/diagrams/en/sync-multicam.svg" alt="Structure diagram for Multicam Sync: Timecode and Clap.">
  <figcaption>Watch “Sync timecode, then clap once more.” and “Build a multicam clip in the edit.”; judge whether the spec maps to one concrete shooting problem.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task: turn Multicam Sync: Timecode and Clap into one executable work judgement instead of staying at the level of specs or labels.

Conclusion: Sync timecode first, clap as backup; with both, the edit can cut confidently. See the problem it solves, reproduce it once with the steps, then use the checklist to decide whether it works.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Sync timecode and clap once mor… | Syncing once is not syncing forever. Long takes drift; re-sync every twenty to thirty minutes or use timecode |
| Field conditions | Field practice: Set one frame rate and time… | Do not rely on timecode alone; one camera off-code throws the whole multicam group |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

## Worked example

Conditions: a TVCN teaching exercise reproducing one judgement with available material. Not a lab test and not a vendor claim.

| Step | Operation | Observable result |
|---|---|---|
| 1 | Set one frame rate and timecode before rolling. Do not mix frame rates on one timeline | The action can be restated and its basis identified |
| 2 | Clap three times, one second apart, on every camera. Align on the first clap in post | The action can be restated and its basis identified |
| 3 | After sync, pick a random action and check each camera. One frame is acceptable; two or more means drift | The action can be restated and its basis identified |

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Scope of the claim is unclear | Check the boundary against the source block | Quote only what can be confirmed | The scope of the claim is explicit |
| Field conditions change | Confirm gear and scene before analogy | Move to a smaller observation point | Another person can restate the phenomenon |
| Key check cannot be reproduced | Recheck gear and scene, then retest | Retest one setting lower | The checklist passes item by item |

## Reusable output

<a href="../../assets/templates/sync-multicam-record.en.md" download>Download the Multicam Sync: Timecode and Clap work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

<section><h2 id="section-1">Give multicam one shared event</h2><p>Match frame rate, shutter and audio sample rate before rolling. Mixed frame rates force speed changes that break sound sync.</p><h2 id="section-2">Limits</h2><p>Syncing once is not syncing forever. Long takes drift; re-sync every twenty to thirty minutes or use timecode.</p><h2 id="section-3">Multi-camera sync: timecode first, clap as backup</h2>
<p>The fear is “looks aligned but is two frames off.” Jam timecode if available; if not, clap on every camera. Align waveforms first, then trim frames.</p>
<ol><li>Set one frame rate and timecode before rolling. Do not mix frame rates on one timeline.</li><li>Clap three times, one second apart, on every camera. Align on the first clap in post.</li><li>After sync, pick a random action and check each camera. One frame is acceptable; two or more means drift.</li></ol>
<p>Acceptance: all cameras film a stopwatch, pause on the same frame; readings should match. If not, return to timecode or frame rate.</p></section><section><h2 id="section-4">On set</h2><p>Sync timecode and clap once more. Build a multicam clip and switch using the camera map.</p></section><section><h2 id="section-5">Do this</h2><p>Multicam sync uses timecode first and a clap as backup; with both, the edit dares to cut.</p><ol><li>Sync timecode, then clap once more.</li><li>Build a multicam clip in the edit.</li><li>Switch by the camera map, not memory.</li></ol></section><section><h2 id="section-6">Avoid</h2><p>Do not rely on timecode alone; one camera off-code throws the whole multicam group.</p></section><section><h2>Judge</h2><p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> All cameras share timecode with a clap backup.</li><li><strong>2.</strong> A multicam clip exists with the correct camera count.</li><li><strong>3.</strong> Switching follows the camera map and every shot&#x27;s source is nameable.</li></ul></section><section><h2>Failures</h2><p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged (“All cameras share timecode with a clap backup”); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation (“A multicam clip exists with the correct camera…”); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not rely on timecode alone; one camera off-code throws the whole multicam group.</li></ul></section><section><h2>Extend</h2><p><strong>10-minute exercise:</strong> Run a 60-second test with the gear you already own, measuring only “Sync timecode, then clap once more.”. Record two numbers: what you need and what the gear actually gives.</p></section>
<h2>Check</h2><ul><li>All cameras share timecode with a clap backup.</li><li>A multicam clip exists with the correct camera count.</li><li>Switching follows the camera map and every shot's source is nameable.</li></ul>

<!-- SOURCES_START -->
## References and further reading

- [S23] [SMPTE: Standards](https://www.smpte.org/standards) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Multi-camera sync: timecode first, clap as backup” section against SMPTE standards portal, not specific camera specs; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S67] [IETF: RFC 8216 (HLS)](https://datatracker.ietf.org/doc/html/rfc8216) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Give multicam one shared event” section against HLS protocol spec, not live-operations advice; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
<!-- SOURCES_END -->

