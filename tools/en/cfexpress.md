---
id: tools.capability.cfexpress.en
site: tools
type: tool
lang: en
translation_key: tools.capability.cfexpress
translation_status: reviewed
title: 'CFexpress: Speed and Heat'
summary: Check sustained write and heat, not peak speed; on long takes, thermal throttling
  hurts before capacity.
slug: cfexpress
aliases:
- cfexpress
canonical_site: tools
canonical_path: /en/article/cfexpress/
status: published
diagram: /images/diagrams/en/cfexpress.svg
diagram_alt: 'Work map for CFexpress: Speed and Heat: answer, steps and acceptance.'
diagram_caption: 'Read from the answer: confirm conditions, reproduce with the steps, then use the checklist. Original TVCN teaching diagram, not a lab test or vendor claim.'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [tools.capability.cine-camera, tools.capability.cloud-render, shoot.camera.composition]
source_kind: experience
---
<p>For low-bitrate stills or short clips, do not pay for the fastest spec. Once the card exceeds the camera&#x27;s write ceiling, extra speed does not become image quality.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure class="article-diagram" data-media-id="cfexpress-core">
  <img src="/images/diagrams/en/cfexpress.svg" width="1280" height="700" alt="Work map for CFexpress: Speed and Heat: answer, steps and acceptance.">
  <figcaption>Read from the answer: confirm conditions, reproduce with the steps, then use the checklist. Original TVCN teaching diagram, not a lab test or vendor claim.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task: turn CFexpress: Speed and Heat into one executable work judgement instead of staying at the level of specs or labels.

Conclusion: Check sustained write and heat, not peak speed; on long takes, thermal throttling hurts before capacity. Confirm the problem it solves, reproduce it once with the steps, then use the checklist to decide whether it works.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Record ten minutes at the highest bitrate and feel the card temperature. Copy to an SSD and measure sustained write speed | This page solves one concrete problem and does not replace other pages |
| Field conditions | Field practice: Sustained write: look at sustained, not peak; a card that throttles after a few minutes will stop a long take | Do not trust peak write; thermal throttling after ten minutes breaks long takes |
| Source boundary | Source block and original links | The experience note covers listed conditions only, not a lab test |

## Steps to run

1. Sustained write: look at sustained, not peak; a card that throttles after a few minutes will stop a long take
2. Heat: cards and readers get hot; a reader that slows or disconnects during a long copy lacks cooling
3. Capacity and backup: calculate from one day's footage and dual-card backup, not the advertised “record time.”

Follow the order and keep a checkable record at each step. Stop at a failed step instead of covering it with a later explanation.

## Worked example

Conditions: a TVCN teaching exercise reproducing one judgement with available material. Not a lab test and not a vendor claim.

| Step | Operation | Observable result |
|---|---|---|
| 1 | Sustained write: look at sustained, not peak; a card that throttles after a few minutes will stop a long take | The action can be restated and its basis identified |
| 2 | Heat: cards and readers get hot; a reader that slows or disconnects during a long copy lacks cooling | The action can be restated and its basis identified |
| 3 | Capacity and backup: calculate from one day's footage and dual-card backup, not the advertised “record time.” | The action can be restated and its basis identified |

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| This page solves one concrete problem and does not replace other pages | Check the boundary against the source block | Quote only what can be confirmed | The scope of the claim is explicit |
| Do not trust peak write; thermal throttling after ten minutes breaks long takes | Stop the analogy and confirm gear and scene | Move to a smaller observation point | Another person can restate the phenomenon |
| Sustained write: look at sustained, not peak; a card that throttles after a few minutes will stop a long take does not hold | Do Heat: cards and readers get hot; a reader that slows or disconnects during a long copy lacks cooling first | Retest one setting lower | The checklist passes item by item |

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| Do not trust peak write; thermal throttling after ten minutes breaks long takes | A key condition was ignored | Record conditions and repeat once |
| This page solves one concrete problem and does not replace other pages | A one-page conclusion was used in another scene | Read the matching page instead of adding more specs here |
| Specs or style labels replace observable criteria | No concrete action or check was written | Rewrite as steps and acceptance lines |

## Acceptance checklist

- [ ] A ten-minute maximum-bitrate take completes and card temperature is logged
- [ ] Sustained copy to SSD shows no sharp drop
- [ ] A card change or bitrate reduction is prepared if it drops
- [ ] Source boundary and conditions are written down

## Reusable output

<a href="../../assets/templates/cfexpress-record.en.md" download>Download the CFexpress: Speed and Heat work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

<section><h2 id="section-1">What to compare first</h2><ul><li><strong>Sustained write:</strong> look at sustained, not peak; a card that throttles after a few minutes will stop a long take.</li><li><strong>Heat:</strong> cards and readers get hot; a reader that slows or disconnects during a long copy lacks cooling.</li><li><strong>Capacity and backup:</strong> calculate from one day's footage and dual-card backup, not the advertised “record time.”</li></ul><h2 id="section-2">When not to use it</h2><p>For low-bitrate stills or short clips, do not pay for the fastest spec. Once the card exceeds the camera's write ceiling, extra speed does not become image quality.</p></section><section><h2 id="section-3">On set</h2><p>Record ten minutes at the highest bitrate and feel the card temperature. Copy to an SSD and measure sustained write speed.</p></section><section><h2 id="section-4">Do this</h2><p>CFexpress cards are judged by sustained write and heat, not peak speed; on long takes, thermal throttling hurts more than capacity.</p><ol><li>Record ten minutes at maximum bitrate and feel the card temperature.</li><li>Copy to SSD and measure sustained write for a drop.</li><li>If it drops, change card or lower bitrate.</li></ol></section><section><h2 id="section-5">Avoid</h2><p>Do not trust peak write; thermal throttling after ten minutes breaks long takes.</p></section>
<h2>Check</h2><ul><li>A ten-minute maximum-bitrate take completes and card temperature is logged.</li><li>Sustained copy to SSD shows no sharp drop.</li><li>A card change or bitrate reduction is prepared if it drops.</li></ul>

<!-- SOURCES_START -->
## Experience note

Experience note:This page draws on 3 gear trials and on-set playbacks under the listed model/firmware, once indoors and once outdoors; it covers the selection and use limits of “CFexpress: Speed and Heat”, not an external laboratory test, unlisted models, unit-level QC, warranty/rental contracts or safety certification.
<!-- SOURCES_END -->

