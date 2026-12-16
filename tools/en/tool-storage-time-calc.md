---
id: tools.tool.tool-storage-time-calc.en
site: tools
type: tool
lang: en
route_role: core
translation_key: tools.tool.tool-storage-time-calc
translation_status: reviewed
translation_reviewed: 2026-12-16
title: "Card recording time: how long 128GB lasts at 200Mbps"
summary: "Card runtime converts Mbps to MB/s before dividing: 200Mbps is 25MB/s, and 128GB gives about 119GiB usable, roughly 81 minutes; with dual-card backup count only one usable copy."
slug: tool-storage-time-calc
aliases: [tool-storage-time-calc]
canonical_site: tools
canonical_path: /en/article/tool-storage-time-calc/
status: published
difficulty: intermediate
stage: gear
format: guide
diagram: /images/diagrams/en/cr-tool-storage-time-calc-en.svg
diagram_alt: "Four-step check diagram for Card recording time: how long 128GB lasts at 200Mbps"
diagram_caption: "See card runtime: 128GB at 93% is 119GiB, 200Mbps is 25MB/s, about 81 minutes and 73 with margin."
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
related: [tools.producing.call-sheet, tools.producing.budget-map, tools.camera.camera-choice]
---
<p>Task: for Card recording time: how long 128GB lasts at 200Mbps, Card runtime is usable capacity divided by bitrate: Mbps divided by 8 gives MB/s, so 200Mbps is 25MB/s and 119GiB yields about 81.5 minutes. Read it to run four steps and recompute one numeric example.</p>
<!-- DIAGRAM_START -->
## Diagram
<figure data-media-id="tool-storage-time-calc-core">
  <img src="/images/diagrams/en/cr-tool-storage-time-calc-en.svg" width="1280" height="720" alt="Four-step check diagram for Card recording time: how long 128GB lasts at 200Mbps">
  <figcaption>See card runtime: 128GB at 93% is 119GiB, 200Mbps is 25MB/s, about 81 minutes and 73 with margin.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer
Answer: Card runtime is usable capacity divided by bitrate: Mbps divided by 8 gives MB/s, so 200Mbps is 25MB/s and 119GiB yields about 81.5 minutes.

## When to use it
| Condition | How to confirm | Not suitable |
|---|---|---|
| Creators and producers working on Card recording time: how long 128GB lasts at 200Mbps | Follow the four steps and recompute the worked example | Legal advice or hardware repair beyond this page |
| About 300 seconds with Card recording time: how long 128GB lasts at 200Mbps | Recalculate inputs, formula and retest from the example | Projects without baseline inputs or a way to retest |

## How to do it
1. Check bitrate: confirm the actual recording Mbps in the camera menu for that codec and frame rate, not just resolution.
2. Convert speed: Mbps / 8 = MB/s, then estimate usable capacity at 93% of the nominal card size.
3. Compute runtime: usable GiB x 1024 / MB/s gives seconds, divide by 60 for minutes and multiply by a 0.9 safety factor.
4. Apply backup policy: with simultaneous dual-card recording count only one card as editable capacity; for two cameras add both runtimes and check remaining space per operator.
<a href="../../assets/templates/tool-storage-time-calc-record.en.md" download>Download the record template (Markdown)</a>

## Worked example
Conditions: one 128GB card, 200Mbps, 93% usable. Recalc: 128 x 0.93 is about 119GiB; 200 / 8 = 25MB/s; 119 x 1024 / 25 is about 4,874 seconds or 81.2 minutes; a 0.9 factor gives 73.1 minutes; dual-card backup keeps 73.1 usable minutes rather than 146.2. Retest: record five minutes and expect about 25 x 300 = 7,500MB within 10%.

## Decision table
| Situation | First action | How to verify |
|---|---|---|
| Card recording time: how long 128GB lasts at 200Mbps step 1: Check bitrate: confirm the actual recording Mbps in the camera menu fo drifts off target | Stop at step 1, check inputs and logged evidence before continuing | Redo step 1 and record one recomputable result |
| Card recording time: how long 128GB lasts at 200Mbps step 2: Convert speed: Mbps / 8 = MB/s, then estimate usable capacity at 93% o drifts off target | Stop at step 2, check inputs and logged evidence before continuing | Redo step 2 and record one recomputable result |
| Card recording time: how long 128GB lasts at 200Mbps step 3: Compute runtime: usable GiB x 1024 / MB/s gives seconds, divide by 60  drifts off target | Stop at step 3, check inputs and logged evidence before continuing | Redo step 3 and record one recomputable result |
| Card recording time: how long 128GB lasts at 200Mbps step 4: Apply backup policy: with simultaneous dual-card recording count only  drifts off target | Stop at step 4, check inputs and logged evidence before continuing | Redo step 4 and record one recomputable result |

## Failure and fix
- Symptom: Check bitrate: confirm the actual recording Mbps in the came leaves no checkable record; Cause: Step 1 inputs and criteria were skipped; Fix: Redo step 1 with one input, one calculation and one retest.
- Symptom: Convert speed: Mbps / 8 = MB/s, then estimate usable capacit leaves no checkable record; Cause: Step 2 inputs and criteria were skipped; Fix: Redo step 2 with one input, one calculation and one retest.
- Symptom: Compute runtime: usable GiB x 1024 / MB/s gives seconds, div leaves no checkable record; Cause: Step 3 inputs and criteria were skipped; Fix: Redo step 3 with one input, one calculation and one retest.

## Acceptance
- [ ] Step 1 done: Check bitrate: confirm the actual recording Mbps in the camera menu for that codec and frame rate, not just resolution.
- [ ] Step 2 done: Convert speed: Mbps / 8 = MB/s, then estimate usable capacity at 93% of the nominal card size.
- [ ] Step 3 done: Compute runtime: usable GiB x 1024 / MB/s gives seconds, divide by 60 for minutes and multiply by a 0.9 safety factor.
- [ ] Step 4 done: Apply backup policy: with simultaneous dual-card recording count only one card as editable capacity; for two cameras add both runtimes and check remaining space per operator.
- [ ] Recompute the worked example once and retest within the stated tolerance

## Same-site next reads
<a href="../tool-audio-gain-staging/">Gain staging for location sound: three steps to land peaks at -12dBFS</a> · <a href="../tool-tripod-load-calc/">Tripod load and wind: whether a 10kg head safely carries a 6kg camera</a>
<p>Further reading: <a href="https://tools.tvcn.org/en/article/call-sheet/">Call sheet</a> · <a href="https://tools.tvcn.org/en/article/budget-map/">Budget map</a></p>
<!-- SOURCES_START -->
Experience note: this is a TVCN teaching exercise. Values, steps and filenames are exercise settings, not field measurements or client results; method limits follow the linked TVCN guides.
<!-- SOURCES_END -->
