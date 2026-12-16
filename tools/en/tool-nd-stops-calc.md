---
id: tools.calculator.tool-nd-stops-calc.en
site: tools
type: calculator
lang: en
route_role: core
translation_key: tools.calculator.tool-nd-stops-calc
translation_status: reviewed
translation_reviewed: 2026-12-16
title: "ND stops: how many stops take 1/1000 to 1/50"
summary: "ND stops halve light each step: getting from 1/1000 to 1/50 is a 20-fold change, log2(20) is about 4.32, so a 5-stop ND lands at 1/31 and small ISO or iris tweaks finish the match."
slug: tool-nd-stops-calc
aliases: [tool-nd-stops-calc]
canonical_site: tools
canonical_path: /en/article/tool-nd-stops-calc/
status: published
difficulty: intermediate
stage: gear
format: guide
diagram: /images/diagrams/en/cr-tool-nd-stops-calc-en.svg
diagram_alt: "Four-step check diagram for ND stops: how many stops take 1/1000 to 1/50"
diagram_caption: "See the stop math: 1/1000 to 1/50 is 20 times, log2(20) is 4.32, so pick a 5-stop ND and trim."
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
related: [tools.producing.call-sheet, tools.producing.budget-map, tools.camera.camera-choice]
---
<p>Task: for ND stops: how many stops take 1/1000 to 1/50, ND stops are powers of two: divide target shutter time by current shutter time, take log2 for the stops needed, round to the nearest whole stop and trim with ISO. Read it to run four steps and recompute one numeric example.</p>
<!-- DIAGRAM_START -->
## Diagram
<figure data-media-id="tool-nd-stops-calc-core">
  <img src="/images/diagrams/en/cr-tool-nd-stops-calc-en.svg" width="1280" height="720" alt="Four-step check diagram for ND stops: how many stops take 1/1000 to 1/50">
  <figcaption>See the stop math: 1/1000 to 1/50 is 20 times, log2(20) is 4.32, so pick a 5-stop ND and trim.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer
Answer: ND stops are powers of two: divide target shutter time by current shutter time, take log2 for the stops needed, round to the nearest whole stop and trim with ISO.

## When to use it
| Condition | How to confirm | Not suitable |
|---|---|---|
| Creators and producers working on ND stops: how many stops take 1/1000 to 1/50 | Follow the four steps and recompute the worked example | Legal advice or hardware repair beyond this page |
| About 300 seconds with ND stops: how many stops take 1/1000 to 1/50 | Recalculate inputs, formula and retest from the example | Projects without baseline inputs or a way to retest |

## How to do it
1. Meter a baseline: with iris and ISO fixed, shoot one frame without ND and record the correct shutter speed T1.
2. Set a target: choose shutter from frame rate, for example about 1/50 at 25fps with a 180-degree shutter, called T2.
3. Compute stops: divide T2 by T1, then take log2; a 20-fold ratio is about 4.32 stops, so choose a 5-stop ND and meter again.
4. Trim and retest: if the ND frame is 0.7 stop dark, open the iris or raise ISO and shoot a comparison to confirm highlights are not clipped.
<a href="../../assets/templates/tool-nd-stops-calc-record.en.md" download>Download the record template (Markdown)</a>

## Worked example
Conditions: baseline 1/1000 second, target 1/50. Recalc: shutter-time ratio (1/50) / (1/1000) = 20; stops log2(20) is about 4.32, rounded to 5; with 5 stops the shutter becomes 1/1000 x 2^5 = 32/1000, or about 1/31, leaving 0.68 stop for ISO. Retest: compare histograms and keep highlight difference within 0.3 stop.

## Decision table
| Situation | First action | How to verify |
|---|---|---|
| ND stops: how many stops take 1/1000 to 1/50 step 1: Meter a baseline: with iris and ISO fixed, shoot one frame without ND  drifts off target | Stop at step 1, check inputs and logged evidence before continuing | Redo step 1 and record one recomputable result |
| ND stops: how many stops take 1/1000 to 1/50 step 2: Set a target: choose shutter from frame rate, for example about 1/50 a drifts off target | Stop at step 2, check inputs and logged evidence before continuing | Redo step 2 and record one recomputable result |
| ND stops: how many stops take 1/1000 to 1/50 step 3: Compute stops: divide T2 by T1, then take log2; a 20-fold ratio is abo drifts off target | Stop at step 3, check inputs and logged evidence before continuing | Redo step 3 and record one recomputable result |
| ND stops: how many stops take 1/1000 to 1/50 step 4: Trim and retest: if the ND frame is 0.7 stop dark, open the iris or ra drifts off target | Stop at step 4, check inputs and logged evidence before continuing | Redo step 4 and record one recomputable result |

## Failure and fix
- Symptom: Meter a baseline: with iris and ISO fixed, shoot one frame w leaves no checkable record; Cause: Step 1 inputs and criteria were skipped; Fix: Redo step 1 with one input, one calculation and one retest.
- Symptom: Set a target: choose shutter from frame rate, for example ab leaves no checkable record; Cause: Step 2 inputs and criteria were skipped; Fix: Redo step 2 with one input, one calculation and one retest.
- Symptom: Compute stops: divide T2 by T1, then take log2; a 20-fold ra leaves no checkable record; Cause: Step 3 inputs and criteria were skipped; Fix: Redo step 3 with one input, one calculation and one retest.

## Acceptance
- [ ] Step 1 done: Meter a baseline: with iris and ISO fixed, shoot one frame without ND and record the correct shutter speed T1.
- [ ] Step 2 done: Set a target: choose shutter from frame rate, for example about 1/50 at 25fps with a 180-degree shutter, called T2.
- [ ] Step 3 done: Compute stops: divide T2 by T1, then take log2; a 20-fold ratio is about 4.32 stops, so choose a 5-stop ND and meter again.
- [ ] Step 4 done: Trim and retest: if the ND frame is 0.7 stop dark, open the iris or raise ISO and shoot a comparison to confirm highlights are not clipped.
- [ ] Recompute the worked example once and retest within the stated tolerance

## Same-site next reads
<a href="../tool-storage-time-calc/">Card recording time: how long 128GB lasts at 200Mbps</a> · <a href="../tool-audio-gain-staging/">Gain staging for location sound: three steps to land peaks at -12dBFS</a>
<p>Further reading: <a href="https://tools.tvcn.org/en/article/call-sheet/">Call sheet</a> · <a href="https://tools.tvcn.org/en/article/budget-map/">Budget map</a></p>
<!-- SOURCES_START -->
Experience note: this is a TVCN teaching exercise. Values, steps and filenames are exercise settings, not field measurements or client results; method limits follow the linked TVCN guides.
<!-- SOURCES_END -->
