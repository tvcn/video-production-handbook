---
id: post.article.post-audio-repair-denoise.en
site: post
type: article
lang: en
route_role: core
translation_key: post.article.post-audio-repair-denoise
translation_status: reviewed
translation_reviewed: 2026-12-16
title: "Do not over-denoise: three parameter ceilings that protect the voice"
summary: "Most ruined dialogue comes from pushing noise tools too far: keep reduction under 6dB, high-frequency repair under 3dB and gate threshold above -45dB, preferring a little room noise to underwater artefacts."
slug: post-audio-repair-denoise
aliases: [post-audio-repair-denoise]
canonical_site: post
canonical_path: /en/article/post-audio-repair-denoise/
status: published
difficulty: intermediate
stage: post
format: guide
diagram: /images/diagrams/en/cr-post-audio-repair-denoise-en.svg
diagram_alt: "Four-step check diagram for Do not over-denoise: three parameter ceilings that protect the voice"
diagram_caption: "See repair ceilings: 6dB reduction, 3dB high-end repair and a -45dB gate dropping a -50dB floor to about -56dB."
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
related: [post.editing.rough-cut, post.color.color, post.sound.loudness]
---
<p>Task: for Do not over-denoise: three parameter ceilings that protect the voice, Three repair ceilings: reduction at or under 6dB, high-frequency repair at or under 3dB and gate no higher than -45dB, applied in two gentle passes with A/B against the original. Read it to run four steps and recompute one numeric example.</p>
<!-- DIAGRAM_START -->
## Diagram
<figure data-media-id="post-audio-repair-denoise-core">
  <img src="/images/diagrams/en/cr-post-audio-repair-denoise-en.svg" width="1280" height="720" alt="Four-step check diagram for Do not over-denoise: three parameter ceilings that protect the voice">
  <figcaption>See repair ceilings: 6dB reduction, 3dB high-end repair and a -45dB gate dropping a -50dB floor to about -56dB.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer
Answer: Three repair ceilings: reduction at or under 6dB, high-frequency repair at or under 3dB and gate no higher than -45dB, applied in two gentle passes with A/B against the original.

## When to use it
| Condition | How to confirm | Not suitable |
|---|---|---|
| Creators and producers working on Do not over-denoise: three parameter ceilings that protect the voice | Follow the four steps and recompute the worked example | Legal advice or hardware repair beyond this page |
| About 300 seconds with Do not over-denoise: three parameter ceilings that protect the voice | Recalculate inputs, formula and retest from the example | Projects without baseline inputs or a way to retest |

## How to do it
1. Listen first: identify whether noise is air-conditioning low end, electrical hiss or room reverb; each needs a different tool, not one magic plug-in.
2. Separate low end and hiss: high-pass below 80Hz for air conditioning, then broadband reduction of at most 6dB and repair at most 3dB of high end.
3. Gate last: set the noise gate threshold no higher than -45dB and close only in pauses so line tails are not cut.
4. A/B each move: toggle between processed and original for ten seconds after every change and step back if the voice sounds dull or watery.
<a href="../../assets/templates/post-audio-repair-denoise-record.en.md" download>Download the record template (Markdown)</a>

## Worked example
Conditions: target reduction 6dB, high-end repair 3dB, gate -45dB. Recalc: noise floor -50dB drops to about -56dB; speech peak -12dBFS gives signal-to-noise rising from 38dB to 44dB, a 6dB gain without crossing the 10dB ceiling. Retest: during a ten-second A/B switch, the voice stays open, no metallic water sound appears and noise audibly drops.

## Decision table
| Situation | First action | How to verify |
|---|---|---|
| Do not over-denoise: three parameter ceilings that protect the voice step 1: Listen first: identify whether noise is air-conditioning low end, elec drifts off target | Stop at step 1, check inputs and logged evidence before continuing | Redo step 1 and record one recomputable result |
| Do not over-denoise: three parameter ceilings that protect the voice step 2: Separate low end and hiss: high-pass below 80Hz for air conditioning,  drifts off target | Stop at step 2, check inputs and logged evidence before continuing | Redo step 2 and record one recomputable result |
| Do not over-denoise: three parameter ceilings that protect the voice step 3: Gate last: set the noise gate threshold no higher than -45dB and close drifts off target | Stop at step 3, check inputs and logged evidence before continuing | Redo step 3 and record one recomputable result |
| Do not over-denoise: three parameter ceilings that protect the voice step 4: A/B each move: toggle between processed and original for ten seconds a drifts off target | Stop at step 4, check inputs and logged evidence before continuing | Redo step 4 and record one recomputable result |

## Failure and fix
- Symptom: Listen first: identify whether noise is air-conditioning low leaves no checkable record; Cause: Step 1 inputs and criteria were skipped; Fix: Redo step 1 with one input, one calculation and one retest.
- Symptom: Separate low end and hiss: high-pass below 80Hz for air cond leaves no checkable record; Cause: Step 2 inputs and criteria were skipped; Fix: Redo step 2 with one input, one calculation and one retest.
- Symptom: Gate last: set the noise gate threshold no higher than -45dB leaves no checkable record; Cause: Step 3 inputs and criteria were skipped; Fix: Redo step 3 with one input, one calculation and one retest.

## Acceptance
- [ ] Step 1 done: Listen first: identify whether noise is air-conditioning low end, electrical hiss or room reverb; each needs a different tool, not one magic plug-in.
- [ ] Step 2 done: Separate low end and hiss: high-pass below 80Hz for air conditioning, then broadband reduction of at most 6dB and repair at most 3dB of high end.
- [ ] Step 3 done: Gate last: set the noise gate threshold no higher than -45dB and close only in pauses so line tails are not cut.
- [ ] Step 4 done: A/B each move: toggle between processed and original for ten seconds after every change and step back if the voice sounds dull or watery.
- [ ] Recompute the worked example once and retest within the stated tolerance

## Same-site next reads
<a href="../post-deliver-ffmpeg-check/">Technical delivery check: four parameters that catch a broken master</a> · <a href="../post-titlesafe-thumbnail/">Short-video covers: title safe areas across three crops</a>
<p>Further reading: <a href="https://post.tvcn.org/en/article/rough-cut/">Rough cut</a> · <a href="https://post.tvcn.org/en/article/color/">Color</a></p>
<!-- SOURCES_START -->
Experience note: this is a TVCN teaching exercise. Values, steps and filenames are exercise settings, not field measurements or client results; method limits follow the linked TVCN guides.
<!-- SOURCES_END -->
