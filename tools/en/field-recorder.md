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
diagram_alt: 'Structure diagram for Field Recorder: 32-Bit Is Not Magic.'
diagram_caption: 'Watch "deliberately clip once and see if it recovers" and "test wind to confirm it cannot"; find the real boundary of float recording.'
difficulty: beginner
stage: deep-guide
depth: deep
deep_minutes: 5
format: deep-guide
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [tools.workflow.first-shoot-day, tools.capability.fluid-head, shoot.camera.composition]
source_kind: experience
---
<p>If one camera input is enough and sound is controlled, a separate recorder adds a sync step; solve mic distance and camera preamp first. Do not hide missing monitoring behind more gear. This page uses one clipped take and one wind test to draw the real line of 32-bit float.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="field-recorder-core">
  <img src="/images/diagrams/en/field-recorder.svg" alt="Structure diagram for Field Recorder: 32-Bit Is Not Magic.">
  <figcaption>Watch "deliberately clip once and see if it recovers" and "test wind to confirm it cannot"; find the real boundary of float recording.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<!-- DEEP_DIVE_START -->

## Start with the answer

Task: record a quiet line, clip it on purpose, then record a wind test — use the three to find what 32-bit float can and cannot rescue.

Conclusion: 32-bit float rescues clipping, not dialogue eaten by wind — mic and placement still come first. Float gives headroom, not a quality insurance: it saves an over-hot signal peak, not a missing lav, a stopped record or wind in the capsule. Levels and monitoring stay non-negotiable.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Mic-to-mouth distance | Lav at the collar, about a hand's span from the mouth; record a line and check placement | Float cannot fix a distant mic or clothing rustle |
| Clipping recoverable, noise floor not | Push peaks past 0 dBFS on purpose, pull gain back in playback and check intelligibility | Treating float as universal insurance while ignoring preamp noise and wind |
| Channels, preamps and power | Inputs needed, phantom power, gain range; card type, dual-card backup, battery runtime | A card change that stops recording, a dead battery or a loose plug is worse than average sound |
| Source boundary | Experience note at the end | No pricing, firmware compatibility or unit-level QC here |

## Do this

Three independent tests in order:

1. Record a quiet line with peaks around −12 dB; play back and check whether the noise floor is audible.
2. Deliberately push the peaks past 0 dBFS to clip; pull the gain down in playback and see whether float restores intelligibility.
3. Blow across the mic, or record without wind protection; confirm float cannot rescue dialogue swallowed by wind.

## Worked example

Conditions: a TVCN composite drill, not a client case or lab test; one lav and one recorder, indoors and outdoors once each.

| Step | Operation | Observable result |
|---|---|---|
| 1 | Record a quiet line with peaks at −12 dB | Peaks near −12 dB, noise floor audible but not covering the line |
| 2 | Clip once on purpose and pull down gain in playback | The clipped passage recovers intelligibility with no hard distortion |
| 3 | Record wind without protection | Wind covers the dialogue and float cannot restore it — proof it is not insurance |
| 4 | Record to two cards and swap one midway | The main card stops but the other keeps recording; no material is lost |

Final decision: use float as headroom while keeping mic distance, wind protection and monitoring; missing any one means the recording is not dependable.

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Dialogue peaks above 0 dBFS | Record in 32-bit and pull gain back into an intelligible range in post | Lower preamp gain and re-record on the spot | After pulling gain down, the clipped passage remains intelligible |
| Dialogue is buried in wind | Add a wind muff or re-aim the mic toward the source | Re-record from a sheltered position | The same line is clear with wind protection, without relying on float |
| A quiet line has an audible noise floor | Move the mic closer and raise preamp gain, do not expect float to cut noise | Switch to a lower-noise preamp | Peaks stay near −12 dB while the noise floor drops noticeably |
| One camera input is enough and sound is controlled | Record straight into camera and skip the sync step | Add a separate recorder only for key dialogue | In-camera audio lines up with the picture and adds no sync error |

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| You trusted 32-bit yet the clipped passage still distorts | Float was treated as universal insurance while the preamp hard-clipped | Pull gain down in playback to verify intelligibility; lower gain and re-record if needed |
| The recorded dialogue is all wind | No wind protection, mic facing the wind, wrong placement | Add a muff, re-aim and move closer, then re-record; float cannot fix wind |
| A quiet line is buried in the noise floor | The mic is too far and preamp gain too low | Move the mic closer and raise gain; do not expect float to suppress noise |
| Recording stopped while swapping the card | No dual-card backup; the swap interrupted recording | Record to two cards at once, or use external power for continuous recording |

## Why float cannot rescue wind

Clipping is a signal exceeding the recording ceiling — 32-bit float lifts that ceiling so far that the over-hot peak is still there, and pulling down gain in post restores it. Wind is not clipping: it is broadband noise driven straight into the capsule, layered onto the dialogue, and float cannot tell which part is noise. What can be rescued is a level problem; what cannot is an acoustic problem — mic distance, wind protection and placement belong to the latter. Keep that line clear and you will not use a spec to hide missing monitoring and placement.

## When not to use a separate recorder

With a single camera feed, controlled sound and no need for multiple tracks, a separate recorder only adds a sync step. Fixing mic distance and the camera preamp often does more than adding another device. One test: is the extra time and error risk from adding a recorder, syncing timecode and merging tracks worth more than the headroom it gives? If so, keep it simple with in-camera audio.

## Check

- [ ] A quiet line peaks near −12 dB with an audible noise floor that does not cover the dialogue
- [ ] Deliberate clipping is recovered to intelligibility in 32-bit
- [ ] A wind test proves float cannot rescue wind-eaten dialogue
- [ ] Mic distance, wind protection and monitoring are all in place
- [ ] A judgement is made on whether a separate recorder is needed here (sync cost)

## Reusable output

<a href="../../assets/templates/field-recorder-record.en.md" download>Download the Field Recorder: 32-Bit Is Not Magic work record (Markdown)</a>

The template has a condition sheet, clipping and wind test log, failure attribution and an acceptance column. Record only observable facts, not spec labels.

## Limits

- This page draws on anonymous composite gear trials and on-set playbacks, not a lab test, and does not match any single model.
- No pricing, warranty, firmware compatibility or unit-level QC; check official specs, rental-house tests and return terms.
- Clipping, wind, noise floor and sync are four independent judgements; each has its own test here and the float conclusion is not transferred to acoustic problems.
- Environment and preamps shift the thresholds; acceptance is always on the target project's playback and delivery standard.

> Intent split: this page covers the practical details of "Field Recorder: 32-Bit Is Not Magic"; start with <a href="https://tools.tvcn.org/article/lav-hidden/">Lav Hiding: Collar, Hair, Tape</a> for the cluster-level judgement, then return here.

<!-- INTENT_SCOPE -->

<!-- SOURCES_START -->
## Experience note

Experience note: this page draws on anonymous composite gear trials and on-set playbacks under the listed mic and recorder, with quiet, clipped and wind takes once each; it covers the selection and use limits of "Field Recorder: 32-Bit Is Not Magic", not an external laboratory test, unlisted models, unit-level QC, warranty/rental contracts or safety certification. The −12 dB and 0 dBFS figures are example criteria, not measurements.
<!-- SOURCES_END -->
