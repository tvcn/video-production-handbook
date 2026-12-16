---
id: post.article.post-multicam-sync-sample.en
site: post
type: article
lang: en
route_role: core
translation_key: post.article.post-multicam-sync-sample
translation_status: reviewed
translation_reviewed: 2026-12-16
title: "Multicam sync: three steps to align four clips with one clap"
summary: "Syncing four cameras is not waveform matching alone: unify frame rate, align audio at the clap frame, then check a 30-second section for lip-sync error across all four feeds and readjust beyond one frame."
slug: post-multicam-sync-sample
aliases: [post-multicam-sync-sample]
canonical_site: post
canonical_path: /en/article/post-multicam-sync-sample/
status: published
difficulty: intermediate
stage: post
format: guide
diagram: /images/diagrams/en/cr-post-multicam-sync-sample-en.svg
diagram_alt: "Four-step check diagram for Multicam sync: three steps to align four clips with one clap"
diagram_caption: "See multicam sync: four feeds at 25fps and 48kHz aligned at the clap and checked over 30 seconds within one frame."
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
related: [post.editing.rough-cut, post.color.color, post.sound.loudness]
---
<p>Task: for Multicam sync: three steps to align four clips with one clap, Three multicam sync steps: unify frame rate and sample rate, align audio at the clap frame and spot-check 30 seconds for error within one frame across four feeds. Read it to run four steps and recompute one numeric example.</p>
<!-- DIAGRAM_START -->
## Diagram
<figure data-media-id="post-multicam-sync-sample-core">
  <img src="/images/diagrams/en/cr-post-multicam-sync-sample-en.svg" width="1280" height="720" alt="Four-step check diagram for Multicam sync: three steps to align four clips with one clap">
  <figcaption>See multicam sync: four feeds at 25fps and 48kHz aligned at the clap and checked over 30 seconds within one frame.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer
Answer: Three multicam sync steps: unify frame rate and sample rate, align audio at the clap frame and spot-check 30 seconds for error within one frame across four feeds.

## When to use it
| Condition | How to confirm | Not suitable |
|---|---|---|
| Creators and producers working on Multicam sync: three steps to align four clips with one clap | Follow the four steps and recompute the worked example | Legal advice or hardware repair beyond this page |
| About 300 seconds with Multicam sync: three steps to align four clips with one clap | Recalculate inputs, formula and retest from the example | Projects without baseline inputs or a way to retest |

## How to do it
1. Unify specs: confirm all four cameras share frame rate and audio sample rate, such as 25fps and 48kHz, transcoding or resetting before sync.
2. Find the clap: zoom into all four audio waveforms, find the attack peak of the same clap and align all four tracks to that frame.
3. Match video frames: use the wide camera as reference, align the other three pictures to the clap frame and apply a frame offset if one frame off.
4. Spot-check and lock: jump 15 minutes into the shoot, watch 30 seconds of lip sync and lock once all four are within one frame before exporting the multicam sequence.
<a href="../../assets/templates/post-multicam-sync-sample-record.en.md" download>Download the record template (Markdown)</a>

## Worked example
Conditions: four cameras, 25fps, 48kHz, 20-minute event. Recalc: at 25fps one frame is 0.04 seconds; 30 seconds at 25fps is 750 frames for the check; one feed lagging one frame is 0.04 seconds, visible but acceptable within one frame. Retest: check the clap frame and 15-minute lip sync on every feed and lock only if all are within one frame.

## Decision table
| Situation | First action | How to verify |
|---|---|---|
| Multicam sync: three steps to align four clips with one clap step 1: Unify specs: confirm all four cameras share frame rate and audio sampl drifts off target | Stop at step 1, check inputs and logged evidence before continuing | Redo step 1 and record one recomputable result |
| Multicam sync: three steps to align four clips with one clap step 2: Find the clap: zoom into all four audio waveforms, find the attack pea drifts off target | Stop at step 2, check inputs and logged evidence before continuing | Redo step 2 and record one recomputable result |
| Multicam sync: three steps to align four clips with one clap step 3: Match video frames: use the wide camera as reference, align the other  drifts off target | Stop at step 3, check inputs and logged evidence before continuing | Redo step 3 and record one recomputable result |
| Multicam sync: three steps to align four clips with one clap step 4: Spot-check and lock: jump 15 minutes into the shoot, watch 30 seconds  drifts off target | Stop at step 4, check inputs and logged evidence before continuing | Redo step 4 and record one recomputable result |

## Failure and fix
- Symptom: Unify specs: confirm all four cameras share frame rate and a leaves no checkable record; Cause: Step 1 inputs and criteria were skipped; Fix: Redo step 1 with one input, one calculation and one retest.
- Symptom: Find the clap: zoom into all four audio waveforms, find the  leaves no checkable record; Cause: Step 2 inputs and criteria were skipped; Fix: Redo step 2 with one input, one calculation and one retest.
- Symptom: Match video frames: use the wide camera as reference, align  leaves no checkable record; Cause: Step 3 inputs and criteria were skipped; Fix: Redo step 3 with one input, one calculation and one retest.

## Acceptance
- [ ] Step 1 done: Unify specs: confirm all four cameras share frame rate and audio sample rate, such as 25fps and 48kHz, transcoding or resetting before sync.
- [ ] Step 2 done: Find the clap: zoom into all four audio waveforms, find the attack peak of the same clap and align all four tracks to that frame.
- [ ] Step 3 done: Match video frames: use the wide camera as reference, align the other three pictures to the clap frame and apply a frame offset if one frame off.
- [ ] Step 4 done: Spot-check and lock: jump 15 minutes into the shoot, watch 30 seconds of lip sync and lock once all four are within one frame before exporting the multicam sequence.
- [ ] Recompute the worked example once and retest within the stated tolerance

## Same-site next reads
<a href="../post-audio-repair-denoise/">Do not over-denoise: three parameter ceilings that protect the voice</a> · <a href="../post-deliver-ffmpeg-check/">Technical delivery check: four parameters that catch a broken master</a>
<p>Further reading: <a href="https://post.tvcn.org/en/article/rough-cut/">Rough cut</a> · <a href="https://post.tvcn.org/en/article/color/">Color</a></p>
<!-- SOURCES_START -->
Experience note: this is a TVCN teaching exercise. Values, steps and filenames are exercise settings, not field measurements or client results; method limits follow the linked TVCN guides.
<!-- SOURCES_END -->
