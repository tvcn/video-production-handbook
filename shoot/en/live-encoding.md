---
id: shoot.live.live-encoding.en
site: shoot
type: article
lang: en
translation_key: shoot.live.live-encoding
translation_status: reviewed
title: 'Live Encoding: Bitrate, Uplink, Backup'
summary: Calculate uplink before bitrate, and always keep a local recording as backup.
slug: live-encoding
aliases:
- live-encoding
canonical_site: shoot
canonical_path: /en/article/live-encoding/
status: published
diagram: /images/diagrams/en/live-encoding.svg
diagram_alt: 'Structure diagram for Live Encoding: Bitrate, Uplink, Backup.'
diagram_caption: Watch “Measure upload speed; 1.5 times the target bitrate” and “Set
  a primary stream, a hotspot backup, and”; judge whether highlights, skin and sound
  survive together.
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Shoot Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [shoot.exposure.log-footage, shoot.lighting.mixed-light, post.color.color]
source_kind: sourced
sources:
- S67
- S28
- S23
- S28
---
<p>Set bitrate at 70% of upload, keyframe every two seconds, audio 128–192 kbps. High resolution without bitrate turns motion into blocks; stable 720p beats stuttering 4K.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure>
  <img src="/images/diagrams/en/live-encoding.svg" alt="Structure diagram for Live Encoding: Bitrate, Uplink, Backup.">
  <figcaption>Watch “Measure upload speed; 1.5 times the target bitrate” and “Set a primary stream, a hotspot backup, and”; judge whether highlights, skin and sound survive together.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task: turn Live Encoding: Bitrate, Uplink, Backup into one executable work judgement instead of staying at the level of specs or labels.

Conclusion: Calculate uplink before bitrate, and always keep a local recording as backup. See the problem it solves, reproduce it once with the steps, then use the checklist to decide whether it works.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Measure upload speed first: you… | Live is not recorded. Post cannot fix it; state information once, prepare captions and graphics in advance |
| Field conditions | Field practice: Measure upload speed; 1.5 t… | Do not run one path or treat the stream as one-shot; a dropout kills more than soft image quality |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

## Worked example

Conditions: a TVCN teaching exercise reproducing one judgement with available material. Not a lab test and not a vendor claim.

| Step | Operation | Observable result |
|---|---|---|
| 1 | Measure upload speed; 1.5 times the target bitrate is the safe margin | The action can be restated and its basis identified |
| 2 | Set a primary stream, a hotspot backup, and a high-bitrate local recording | The action can be restated and its basis identified |
| 3 | Rehearse a disconnection and record the dropout time and recovery steps | The action can be restated and its basis identified |

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Scope of the claim is unclear | Check the boundary against the source block | Quote only what can be confirmed | The scope of the claim is explicit |
| Field conditions change | Confirm gear and scene before analogy | Move to a smaller observation point | Another person can restate the phenomenon |
| Key check cannot be reproduced | Recheck gear and scene, then retest | Retest one setting lower | The checklist passes item by item |

## Reusable output

<a href="../../assets/templates/live-encoding-record.en.md" download>Download the Live Encoding: Bitrate, Uplink, Backup work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

<section><h2 id="section-1">Live starts with staying up, then looking good</h2><p>Test ten minutes before: dropped frames, latency, audio sync, backup network. Do not discover upload limits after going live.</p><h2 id="section-2">Limits</h2><p>Live is not recorded. Post cannot fix it; state information once, prepare captions and graphics in advance.</p></section><section><h2 id="section-3">On set</h2><p>Measure upload speed first: you need 1.5 times the target bitrate for headroom. Set a primary stream and a hotspot backup, and record a local high-bitrate copy.</p></section><section><h2 id="section-4">Do this</h2><p>Live encoding starts with uplink bandwidth, then bitrate. Always keep a local recording as backup.</p><ol><li>Measure upload speed; 1.5 times the target bitrate is the safe margin.</li><li>Set a primary stream, a hotspot backup, and a high-bitrate local recording.</li><li>Rehearse a disconnection and record the dropout time and recovery steps.</li></ol></section><section><h2 id="section-5">Avoid</h2><p>Do not run one path or treat the stream as one-shot; a dropout kills more than soft image quality.</p></section><section><h2>Judge</h2><p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> Uplink is at least 1.5 times the target bitrate and the margin is recorded.</li><li><strong>2.</strong> When the primary drops, the hotspot backup and local recording still run.</li><li><strong>3.</strong> The rehearsal log shows the dropout time, cause, and recovery duration.</li></ul></section><section><h2>Failures</h2><p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged (“Uplink is at least 1.5 times the target bitrat…”); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation (“When the primary drops, the hotspot backup and…”); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not run one path or treat the stream as one-shot; a dropout kills more than soft image quality.</li></ul></section><section><h2>Extend</h2><p><strong>10-minute exercise:</strong> Shoot three 10-second takes by the same window, changing only “Measure upload speed; 1.5 times the target bitrate”. Compare highlights, skin and background; keep the one that is editable.</p></section>
<h2>Check</h2><ul><li>Uplink is at least 1.5 times the target bitrate and the margin is recorded.</li><li>When the primary drops, the hotspot backup and local recording still run.</li><li>The rehearsal log shows the dropout time, cause, and recovery duration.</li></ul>

<!-- SOURCES_START -->
## References and further reading

- [S67] [IETF: RFC 8216 (HLS)](https://datatracker.ietf.org/doc/html/rfc8216) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Live starts with staying up, then looking good” section against HLS protocol spec, not live-operations advice; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S28] [Netflix: Partner Help](https://partnerhelp.netflixstudios.com/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Limits” section against Netflix delivery help, not general platform rules; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S23] [SMPTE: Standards](https://www.smpte.org/standards) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “On set” section against SMPTE standards portal, not specific camera specs; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
<!-- SOURCES_END -->

