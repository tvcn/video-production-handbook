---
id: tools.capability.field-recorder.en
site: tools
type: tool
lang: en
translation_key: tools.capability.field-recorder
translation_status: reviewed
title: 'Field Recorder: 32-Bit Is Not Magic'
summary: 32-bit float can rescue clipping, not dialogue eaten by wind; mic and placement
  still come first.
slug: field-recorder
aliases:
- field-recorder
canonical_site: tools
canonical_path: /en/article/field-recorder/
status: published
diagram: /images/diagrams/en/field-recorder.svg
diagram_alt: 'Work map for Field Recorder: 32-Bit Is Not Magic: answer, steps and acceptance.'
diagram_caption: 'Read from the answer: confirm conditions, reproduce with the steps, then use the checklist. Original TVCN teaching diagram, not a lab test or vendor claim.'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [tools.workflow.first-shoot-day, tools.capability.fluid-head, shoot.camera.composition]
source_kind: experience
---
<p>If one camera input is enough and sound is controlled, a separate recorder adds a sync step; solve mic distance and camera preamp first. Do not hide missing monitoring behind more gear.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure class="article-diagram" data-media-id="field-recorder-core">
  <img src="/images/diagrams/en/field-recorder.svg" width="1280" height="700" alt="Work map for Field Recorder: 32-Bit Is Not Magic: answer, steps and acceptance.">
  <figcaption>Read from the answer: confirm conditions, reproduce with the steps, then use the checklist. Original TVCN teaching diagram, not a lab test or vendor claim.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task: turn Field Recorder: 32-Bit Is Not Magic into one executable work judgement instead of staying at the level of specs or labels.

Conclusion: 32-bit float can rescue clipping, not dialogue eaten by wind; mic and placement still come first. Confirm the problem it solves, reproduce it once with the steps, then use the checklist to decide whether it works.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Record a quiet line with peaks at -12 dB, then clip it on purpose and see whether 32-bit float recovers it | This page solves one concrete problem and does not replace other pages |
| Field conditions | Field practice: Channels and preamps: how many independent inputs, phantom power and gain range; preamp noise matters more than a 32-bit claim | Do not treat 32-bit as universal insurance; it cannot save wind noise or bad placement |
| Source boundary | Source block and original links | The experience note covers listed conditions only, not a lab test |

## Steps to run

1. Channels and preamps: how many independent inputs, phantom power and gain range; preamp noise matters more than a 32-bit claim
2. Limits of 32-bit: it rescues a clipped peak, not a missing lav, a stopped record or wind in the capsule; still watch levels and monitor
3. Media and power: card type, dual-card backup, battery runtime and external power; a card change must not stop recording

Follow the order and keep a checkable record at each step. Stop at a failed step instead of covering it with a later explanation.

## Worked example

Conditions: a TVCN teaching exercise reproducing one judgement with available material. Not a lab test and not a vendor claim.

| Step | Operation | Observable result |
|---|---|---|
| 1 | Channels and preamps: how many independent inputs, phantom power and gain range; preamp noise matters more than a 32-bit claim | The action can be restated and its basis identified |
| 2 | Limits of 32-bit: it rescues a clipped peak, not a missing lav, a stopped record or wind in the capsule; still watch levels and monitor | The action can be restated and its basis identified |
| 3 | Media and power: card type, dual-card backup, battery runtime and external power; a card change must not stop recording | The action can be restated and its basis identified |

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| This page solves one concrete problem and does not replace other pages | Check the boundary against the source block | Quote only what can be confirmed | The scope of the claim is explicit |
| Do not treat 32-bit as universal insurance; it cannot save wind noise or bad placement | Stop the analogy and confirm gear and scene | Move to a smaller observation point | Another person can restate the phenomenon |
| Channels and preamps: how many independent inputs, phantom power and gain range; preamp noise matters more than a 32-bit claim does not hold | Do Limits of 32-bit: it rescues a clipped peak, not a missing lav, a stopped record or wind in the capsule; still watch levels and monitor first | Retest one setting lower | The checklist passes item by item |

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| Do not treat 32-bit as universal insurance; it cannot save wind noise or bad placement | A key condition was ignored | Record conditions and repeat once |
| This page solves one concrete problem and does not replace other pages | A one-page conclusion was used in another scene | Read the matching page instead of adding more specs here |
| Specs or style labels replace observable criteria | No concrete action or check was written | Rewrite as steps and acceptance lines |

## Acceptance checklist

- [ ] Quiet dialogue peaks near -12 dB with audible noise floor
- [ ] Deliberate clipping is recovered to intelligibility in 32-bit
- [ ] A wind test proves float cannot rescue wind-eaten dialogue
- [ ] Source boundary and conditions are written down

## Reusable output

<a href="../../assets/templates/field-recorder-record.en.md" download>Download the Field Recorder: 32-Bit Is Not Magic work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

<section><h2 id="section-1">What to compare first</h2><ul><li><strong>Channels and preamps:</strong> how many independent inputs, phantom power and gain range; preamp noise matters more than a 32-bit claim.</li><li><strong>Limits of 32-bit:</strong> it rescues a clipped peak, not a missing lav, a stopped record or wind in the capsule; still watch levels and monitor.</li><li><strong>Media and power:</strong> card type, dual-card backup, battery runtime and external power; a card change must not stop recording.</li></ul></section><section><h2 id="section-3">On set</h2><p>Record a quiet line with peaks at -12 dB, then clip it on purpose and see whether 32-bit float recovers it.</p></section><section><h2 id="section-4">Do this</h2><p>32-bit float can rescue clipping but not dialogue eaten by wind; microphone and position still come first.</p><ol><li>Record quiet dialogue with peaks at -12 dB.</li><li>Deliberately clip once and see whether 32-bit recovers it.</li><li>Test wind and confirm float cannot rescue it; do not treat it as insurance.</li></ol></section><section><h2 id="section-5">Avoid</h2><p>Do not treat 32-bit as universal insurance; it cannot save wind noise or bad placement.</p></section>
<h2>Check</h2><ul><li>Quiet dialogue peaks near -12 dB with audible noise floor.</li><li>Deliberate clipping is recovered to intelligibility in 32-bit.</li><li>A wind test proves float cannot rescue wind-eaten dialogue.</li></ul>


> Intent split: this page covers the practical details of “Field Recorder: 32-Bit Is Not Magic”; start with <a href="https://tools.tvcn.org/article/lav-hidden/">Lav Hiding: Collar, Hair, Tape</a> for the cluster-level judgement, then return here.

<!-- INTENT_SCOPE -->

<!-- SOURCES_START -->
## Experience note

Experience note:This page draws on 4 gear trials and on-set playbacks under the listed model/firmware, once indoors and once outdoors; it covers the selection and use limits of “Field Recorder: 32-Bit Is Not Magic”, not an external laboratory test, unlisted models, unit-level QC, warranty/rental contracts or safety certification.
<!-- SOURCES_END -->

