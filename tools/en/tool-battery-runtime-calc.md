---
id: tools.tool.tool-battery-runtime-calc.en
site: tools
type: tool
lang: en
route_role: core
translation_key: tools.tool.tool-battery-runtime-calc
translation_status: reviewed
translation_reviewed: 2026-12-16
title: "Battery runtime math: how many hours four 50Wh packs really power"
summary: "Estimate battery runtime by power: each 50Wh pack yields 80 percent usable energy; a camera, monitor and wireless receiver drawing 28W total gives about 5.7 hours from four packs, then derate eight percent for cold."
slug: tool-battery-runtime-calc
aliases: [tool-battery-runtime-calc]
canonical_site: tools
canonical_path: /en/article/tool-battery-runtime-calc/
status: published
difficulty: intermediate
stage: gear
format: guide
diagram: /images/diagrams/en/cr-tool-battery-runtime-calc-en.svg
diagram_alt: "Four-step check diagram for Battery runtime math: how many hours four 50Wh packs really power"
diagram_caption: "See the runtime formula: four 50Wh packs times 0.8 divided by 28W is about 5.7 hours, times 0.8 in cold."
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
related: [tools.producing.call-sheet, tools.producing.budget-map, tools.camera.camera-choice]
---
<p>Task: for Battery runtime math: how many hours four 50Wh packs really power, Runtime equals usable energy divided by total load: four 50Wh packs at 80% usable give 160Wh, 160 / 28W is about 5.7 hours, and cold weather applies a 0.8 factor. Read it to run four steps and recompute one numeric example.</p>
<!-- DIAGRAM_START -->
## Diagram
<figure data-media-id="tool-battery-runtime-calc-core">
  <img src="/images/diagrams/en/cr-tool-battery-runtime-calc-en.svg" width="1280" height="720" alt="Four-step check diagram for Battery runtime math: how many hours four 50Wh packs really power">
  <figcaption>See the runtime formula: four 50Wh packs times 0.8 divided by 28W is about 5.7 hours, times 0.8 in cold.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer
Answer: Runtime equals usable energy divided by total load: four 50Wh packs at 80% usable give 160Wh, 160 / 28W is about 5.7 hours, and cold weather applies a 0.8 factor.

## When to use it
| Condition | How to confirm | Not suitable |
|---|---|---|
| Creators and producers working on Battery runtime math: how many hours four 50Wh packs really power | Follow the four steps and recompute the worked example | Legal advice or hardware repair beyond this page |
| About 300 seconds with Battery runtime math: how many hours four 50Wh packs really power | Recalculate inputs, formula and retest from the example | Projects without baseline inputs or a way to retest |

## How to do it
1. List loads: add nominal watts for camera, monitor, wireless receiver and recorder; if a rating is unclear, multiply measured voltage by current.
2. Calculate usable energy: multiply each pack's rated Wh by 0.8 usable, then by the number of packs, leaving a reserve above cutoff.
3. Divide for runtime: total usable Wh divided by total watts gives hours; for pack swaps, compute per pack and round up.
4. Apply field correction: multiply by 0.8 for cold or heavy codecs, keep a 20% reserve and write the final hours on the call sheet.
<a href="../../assets/templates/tool-battery-runtime-calc-record.en.md" download>Download the record template (Markdown)</a>

## Worked example
Conditions: four 50Wh packs, 80% usable, camera 15W plus monitor 8W plus wireless receiver 5W. Recalc: total load 15 + 8 + 5 = 28W; usable energy 4 x 50 x 0.8 = 160Wh; runtime 160 / 28 is about 5.71 hours; a 0.8 cold factor gives 4.57 hours and a 20% reserve leaves about 3.66 hours. Retest: one pack running 30 minutes should drop about 8.3% against prediction.

## Decision table
| Situation | First action | How to verify |
|---|---|---|
| Battery runtime math: how many hours four 50Wh packs really power step 1: List loads: add nominal watts for camera, monitor, wireless receiver a drifts off target | Stop at step 1, check inputs and logged evidence before continuing | Redo step 1 and record one recomputable result |
| Battery runtime math: how many hours four 50Wh packs really power step 2: Calculate usable energy: multiply each pack's rated Wh by 0.8 usable,  drifts off target | Stop at step 2, check inputs and logged evidence before continuing | Redo step 2 and record one recomputable result |
| Battery runtime math: how many hours four 50Wh packs really power step 3: Divide for runtime: total usable Wh divided by total watts gives hours drifts off target | Stop at step 3, check inputs and logged evidence before continuing | Redo step 3 and record one recomputable result |
| Battery runtime math: how many hours four 50Wh packs really power step 4: Apply field correction: multiply by 0.8 for cold or heavy codecs, keep drifts off target | Stop at step 4, check inputs and logged evidence before continuing | Redo step 4 and record one recomputable result |

## Failure and fix
- Symptom: List loads: add nominal watts for camera, monitor, wireless  leaves no checkable record; Cause: Step 1 inputs and criteria were skipped; Fix: Redo step 1 with one input, one calculation and one retest.
- Symptom: Calculate usable energy: multiply each pack's rated Wh by 0. leaves no checkable record; Cause: Step 2 inputs and criteria were skipped; Fix: Redo step 2 with one input, one calculation and one retest.
- Symptom: Divide for runtime: total usable Wh divided by total watts g leaves no checkable record; Cause: Step 3 inputs and criteria were skipped; Fix: Redo step 3 with one input, one calculation and one retest.

## Acceptance
- [ ] Step 1 done: List loads: add nominal watts for camera, monitor, wireless receiver and recorder; if a rating is unclear, multiply measured voltage by current.
- [ ] Step 2 done: Calculate usable energy: multiply each pack's rated Wh by 0.8 usable, then by the number of packs, leaving a reserve above cutoff.
- [ ] Step 3 done: Divide for runtime: total usable Wh divided by total watts gives hours; for pack swaps, compute per pack and round up.
- [ ] Step 4 done: Apply field correction: multiply by 0.8 for cold or heavy codecs, keep a 20% reserve and write the final hours on the call sheet.
- [ ] Recompute the worked example once and retest within the stated tolerance

## Same-site next reads
<a href="../tool-light-power-calc/">Light power and circuits: whether one 10A outlet carries three 300W lamps</a> · <a href="../tool-nd-stops-calc/">ND stops: how many stops take 1/1000 to 1/50</a>
<p>Further reading: <a href="https://tools.tvcn.org/en/article/call-sheet/">Call sheet</a> · <a href="https://tools.tvcn.org/en/article/budget-map/">Budget map</a></p>
<!-- SOURCES_START -->
Experience note: this is a TVCN teaching exercise. Values, steps and filenames are exercise settings, not field measurements or client results; method limits follow the linked TVCN guides.
<!-- SOURCES_END -->
