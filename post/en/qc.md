---
id: post.delivery.qc.en
site: post
type: article
lang: en
translation_key: post.delivery.qc
translation_status: reviewed
title: 'QC: Black Frames, Frozen Frames, Dead Audio'
summary: 'QC follows a list: black frames, freezes, audio drops, subtitle overflow,
  channel swaps.'
slug: qc
aliases:
- qc
canonical_site: post
canonical_path: /en/article/qc/
status: published
diagram: /images/diagrams/en/qc.svg
diagram_alt: 'Structure diagram for QC: Black Frames, Frozen Frames, Dead Audio.'
diagram_caption: Watch “Check black frames, freeze, audio dropouts, subtitle overflow,”
  and “Use a calibrated monitor and headphones, not laptop”; judge whether removing
  one shot makes the scene faster rather than muddier.
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Post Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [post.sound.room-tone, post.vfx.rotoscoping, shoot.camera.composition]
source_kind: sourced
sources:
- S28
- S29
- S13
- S29
---
<p>QC runs a checklist: black frames, freeze, audio dropout, subtitle overflow, channel swap.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure>
  <img src="/images/diagrams/en/qc.svg" alt="Structure diagram for QC: Black Frames, Frozen Frames, Dead Audio.">
  <figcaption>Watch “Check black frames, freeze, audio dropouts, subtitle overflow,” and “Use a calibrated monitor and headphones, not laptop”; judge whether removing one shot makes the scene faster rather than muddier.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task: turn QC: Black Frames, Frozen Frames, Dead Audio into one executable work judgement instead of staying at the level of specs or labels.

Conclusion: QC follows a list: black frames, freezes, audio drops, subtitle overflow, channel swaps. See the problem it solves, reproduce it once with the steps, then use the checklist to decide whether it works.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Run the checklist: black frames… | This page only covers “QC: Black Frames, Frozen Frames, Dead Audio”; it does not replace Room Tone: Do Not Let the Picture Live in a Vacuum, Rotoscoping: One Frame at a Time, Composition: Tell the Eye Where to Look. When the problem belongs to one of those pages, use that page instead of adding more parameters here. ## References and further reading - [S28] [Netflix: Partner Help](https://partnerhelp.netflixstudios.com/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Delivery log” section against Netflix delivery help, not general platform rules; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. - [S29] [YouTube: Upload Encoding Specs](https://support.google.com/youtube/answer/1722171) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “On set” section against YouTube upload encoding recommendations, not creative standards; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. - [S13] [DCI: Digital Cinema System Specification](https://www.dcimovies.com/dci-specification/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Do this” section against DCI digital-cinema specification, not streaming upload rules; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test |
| Field conditions | Field practice: Check black frames, freeze,… | Do not judge sound on laptop speakers; you will miss low end and dropouts |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

## Worked example

Conditions: a TVCN teaching exercise reproducing one judgement with available material. Not a lab test and not a vendor claim.

| Step | Operation | Observable result |
|---|---|---|
| 1 | Check black frames, freeze, audio dropouts, subtitle overflow, and left-right channels | The action can be restated and its basis identified |
| 2 | Use a calibrated monitor and headphones, not laptop speakers | The action can be restated and its basis identified |
| 3 | Mark problems with timecode and fix the master, not the platform copy | The action can be restated and its basis identified |

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Scope of the claim is unclear | Check the boundary against the source block | Quote only what can be confirmed | The scope of the claim is explicit |
| Field conditions change | Confirm gear and scene before analogy | Move to a smaller observation point | Another person can restate the phenomenon |
| Key check cannot be reproduced | Recheck gear and scene, then retest | Retest one setting lower | The checklist passes item by item |

<section><h2 id="section-1">On set</h2><p>Run the checklist: black frames, freeze frames, audio drops, subtitles outside safe area, channel swap. Judge on a calibrated monitor, not laptop speakers.</p></section><section><h2 id="section-2">Do this</h2><ol><li>Check black frames, freeze, audio dropouts, subtitle overflow, and left-right channels.</li><li>Use a calibrated monitor and headphones, not laptop speakers.</li><li>Mark problems with timecode and fix the master, not the platform copy.</li></ol></section><section><h2 id="section-3">Avoid</h2><p>Do not judge sound on laptop speakers; you will miss low end and dropouts.</p></section><section><h2 id="section-4">QC checklist</h2><p>Check the delivery spec: resolution, frame rate, duration, channels, loudness, subtitles, safe area and file naming. Do not only look at picture; sound and subtitles are the two easiest misses.</p><ol><li>Black frames and freezes: watch from head to tail at 1x and log timecode.</li><li>Dropouts and peaks: listen with headphones, not just the waveform; check left/right and phase.</li><li>Subtitles: check safe area, typos, line breaks, timing and forced subtitles.</li></ol></section><section><h2 id="section-5">Pass order</h2><ol><li>Conform first and confirm the timeline matches the master. Do not QC a platform-compressed version.</li><li>Play the whole film at 1x and log timecode and frame number at the moment you see a problem.</li><li>Recheck with scopes, a calibrated monitor and headphones; laptop speakers are reference only.</li></ol><p>QC is a full pass, not a spot check. Watch 10 minutes, rest, then continue; attention fatigue hides errors.</p></section><section><h2 id="section-6">What gets missed</h2><ol><li>Laptop speakers hide low end and dropouts. Use headphones or a monitor.</li><li>Checking only the platform preview hides problems; the platform re-encodes.</li><li>Checking only the first subtitle screen misses later safe-area, typo and timing issues.</li><li>Swapped channels can sound fine in headphones. Check phase or mono.</li></ol></section><section><h2 id="section-7">QC log</h2><ul><li>Every issue has timecode, frame, type and fix status; recheck the same spot after the fix.</li><li>Black frame, freeze, dropout, subtitle, channel and loudness all have pass/fail.</li><li>Final check uses a calibrated monitor and headphones, not laptop speakers.</li><li>Log master filename, delivery version, QC operator and date; the platform copy never replaces the master.</li></ul></section><section><h2 id="section-8">Delivery log</h2><p>Before delivery log master filename, duration, resolution, frame rate, loudness, subtitle version, QC operator and date. Keep the platform upload separate; fix problems in the master.</p></section><section><h2>Judge</h2><p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> Black frames, freeze, and audio dropouts are timecoded and fixed.</li><li><strong>2.</strong> Subtitles stay in frame and left-right channels are correct.</li><li><strong>3.</strong> Review uses a calibrated monitor and headphones, not laptop speakers.</li></ul></section><section><h2>Failures</h2><p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged (“Black frames, freeze, and audio dropouts are t…”); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation (“Subtitles stay in frame and left-right channel…”); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not judge sound on laptop speakers; you will miss low end and dropouts.</li></ul></section><section><h2>Extend</h2><p><strong>10-minute exercise:</strong> Take 30 seconds of footage and make an A/B, changing only “Check black frames, freeze, audio dropouts, subtitle overflow,”. Note one timecode and one difference before keeping it.</p></section>
<h2>Check</h2><ul><li>Black frames, freeze, and audio dropouts are timecoded and fixed.</li><li>Subtitles stay in frame and left-right channels are correct.</li><li>Review uses a calibrated monitor and headphones, not laptop speakers.</li></ul>

<section><h2>Boundary</h2><p>This page only covers “QC: Black Frames, Frozen Frames, Dead Audio”; it does not replace Room Tone: Do Not Let the Picture Live in a Vacuum, Rotoscoping: One Frame at a Time, Composition: Tell the Eye Where to Look. When the problem belongs to one of those pages, use that page instead of adding more parameters here.</p></section>
<!-- SOURCES_START -->
## References and further reading

- [S28] [Netflix: Partner Help](https://partnerhelp.netflixstudios.com/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Delivery log” section against Netflix delivery help, not general platform rules; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S29] [YouTube: Upload Encoding Specs](https://support.google.com/youtube/answer/1722171) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “On set” section against YouTube upload encoding recommendations, not creative standards; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S13] [DCI: Digital Cinema System Specification](https://www.dcimovies.com/dci-specification/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Do this” section against DCI digital-cinema specification, not streaming upload rules; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
<!-- SOURCES_END -->

