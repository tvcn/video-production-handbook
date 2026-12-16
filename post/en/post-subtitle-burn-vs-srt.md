---
id: post.article.post-subtitle-burn-vs-srt.en
site: post
type: article
lang: en
route_role: core
translation_key: post.article.post-subtitle-burn-vs-srt
translation_status: reviewed
translation_reviewed: 2026-12-16
title: "Burned-in or sidecar subtitles: choosing across three platform specs"
summary: "Choose subtitle delivery by platform: short-video platforms usually take burned-in captions, long-video platforms prefer SRT or native captions and broadcast takes a separate subtitle master; keep at most two subtitle sources per film."
slug: post-subtitle-burn-vs-srt
aliases: [post-subtitle-burn-vs-srt]
canonical_site: post
canonical_path: /en/article/post-subtitle-burn-vs-srt/
status: published
difficulty: advanced
stage: post
format: guide
diagram: /images/diagrams/en/cr-post-subtitle-burn-vs-srt-en.svg
diagram_alt: "Four-step check diagram for Burned-in or sidecar subtitles: choosing across three platform specs"
diagram_caption: "See subtitle delivery: one timecoded master exports burn-in, sidecar SRT and broadcast captions, 14 characters per vertical line."
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
related: [post.editing.rough-cut, post.color.color, post.sound.loudness]
---
<p>Task: for Burned-in or sidecar subtitles: choosing across three platform specs, Three subtitle routes: burn-in for short video, sidecar SRT for owned sites and a standalone master for broadcast, all exported from one timecoded source rather than edited three times. Read it to run four steps and recompute one numeric example.</p>
<!-- DIAGRAM_START -->
## Diagram
<figure data-media-id="post-subtitle-burn-vs-srt-core">
  <img src="/images/diagrams/en/cr-post-subtitle-burn-vs-srt-en.svg" width="1280" height="720" alt="Four-step check diagram for Burned-in or sidecar subtitles: choosing across three platform specs">
  <figcaption>See subtitle delivery: one timecoded master exports burn-in, sidecar SRT and broadcast captions, 14 characters per vertical line.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer
Answer: Three subtitle routes: burn-in for short video, sidecar SRT for owned sites and a standalone master for broadcast, all exported from one timecoded source rather than edited three times.

## When to use it
| Condition | How to confirm | Not suitable |
|---|---|---|
| Creators and producers working on Burned-in or sidecar subtitles: choosing across three platform specs | Follow the four steps and recompute the worked example | Legal advice or hardware repair beyond this page |
| About 300 seconds with Burned-in or sidecar subtitles: choosing across three platform specs | Recalculate inputs, formula and retest from the example | Projects without baseline inputs or a way to retest |

## How to do it
1. Set the master: build one timecoded subtitle file, proofread spelling, line breaks and speaker labels, and keep it as the only source.
2. Choose platform route: export burned-in 1080x1920 for short video, attach SRT on owned sites and build an XML or IMSC caption master at matching frame rate for broadcast.
3. Control line length: keep vertical lines under 14 Chinese characters and horizontal under 20, with each cue on screen at least 1.2 and at most 4 seconds.
4. Compare two outputs: sample one 30-second section and confirm burned-in and sidecar text match word for word with no more than one frame timing offset.
<a href="../../assets/templates/post-subtitle-burn-vs-srt-record.en.md" download>Download the record template (Markdown)</a>

## Worked example
Conditions: 60-second video, vertical lines of 14 characters, cues lasting 1.2-4 seconds. Recalc: 60 / 1.2 = 50 cues maximum and 60 / 4 = 15 minimum; at 14 characters per line, 50 cues carry at most 700 characters; one master exports three deliverables. Retest: compare 30 seconds and require identical text and timing within one frame.

## Decision table
| Situation | First action | How to verify |
|---|---|---|
| Burned-in or sidecar subtitles: choosing across three platform specs step 1: Set the master: build one timecoded subtitle file, proofread spelling, drifts off target | Stop at step 1, check inputs and logged evidence before continuing | Redo step 1 and record one recomputable result |
| Burned-in or sidecar subtitles: choosing across three platform specs step 2: Choose platform route: export burned-in 1080x1920 for short video, att drifts off target | Stop at step 2, check inputs and logged evidence before continuing | Redo step 2 and record one recomputable result |
| Burned-in or sidecar subtitles: choosing across three platform specs step 3: Control line length: keep vertical lines under 14 Chinese characters a drifts off target | Stop at step 3, check inputs and logged evidence before continuing | Redo step 3 and record one recomputable result |
| Burned-in or sidecar subtitles: choosing across three platform specs step 4: Compare two outputs: sample one 30-second section and confirm burned-i drifts off target | Stop at step 4, check inputs and logged evidence before continuing | Redo step 4 and record one recomputable result |

## Failure and fix
- Symptom: Set the master: build one timecoded subtitle file, proofread leaves no checkable record; Cause: Step 1 inputs and criteria were skipped; Fix: Redo step 1 with one input, one calculation and one retest.
- Symptom: Choose platform route: export burned-in 1080x1920 for short  leaves no checkable record; Cause: Step 2 inputs and criteria were skipped; Fix: Redo step 2 with one input, one calculation and one retest.
- Symptom: Control line length: keep vertical lines under 14 Chinese ch leaves no checkable record; Cause: Step 3 inputs and criteria were skipped; Fix: Redo step 3 with one input, one calculation and one retest.

## Acceptance
- [ ] Step 1 done: Set the master: build one timecoded subtitle file, proofread spelling, line breaks and speaker labels, and keep it as the only source.
- [ ] Step 2 done: Choose platform route: export burned-in 1080x1920 for short video, attach SRT on owned sites and build an XML or IMSC caption master at matching frame rate for broadcast.
- [ ] Step 3 done: Control line length: keep vertical lines under 14 Chinese characters and horizontal under 20, with each cue on screen at least 1.2 and at most 4 seconds.
- [ ] Step 4 done: Compare two outputs: sample one 30-second section and confirm burned-in and sidecar text match word for word with no more than one frame timing offset.
- [ ] Recompute the worked example once and retest within the stated tolerance

## Same-site next reads
<a href="../post-color-management-aces/">Multicam colour management: bringing three cameras into one timeline</a> · <a href="../post-roughcut-notes-batch/">Rough-cut feedback: turning 50 notes into ten decisions</a>
<p>Further reading: <a href="https://post.tvcn.org/en/article/rough-cut/">Rough cut</a> · <a href="https://post.tvcn.org/en/article/color/">Color</a></p>
<!-- SOURCES_START -->
Experience note: this is a TVCN teaching exercise. Values, steps and filenames are exercise settings, not field measurements or client results; method limits follow the linked TVCN guides.
<!-- SOURCES_END -->
