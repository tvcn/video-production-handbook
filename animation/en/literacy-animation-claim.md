---
id: animation.literacy.literacy-animation-claim.en
site: animation
type: literacy
lang: en
route_role: core
translation_key: animation.literacy.literacy-animation-claim
translation_status: reviewed
translation_reviewed: 2026-12-16
title: "Spotting exaggeration in animation demos: 3 questions for visual claims"
summary: "When an animation demo promises professional results in 3 seconds or one-click cinematic output, use three questions to check image source, time span and failure examples."
slug: literacy-animation-claim
aliases: [literacy-animation-claim]
canonical_site: animation
canonical_path: /en/article/literacy-animation-claim/
status: published
difficulty: beginner
stage: concept
format: guide
diagram: /images/diagrams/en/cr-literacy-animation-claim-en.svg
diagram_alt: "Four-step check diagram for Spotting exaggeration in animation demos: 3 questions for visual claims"
diagram_caption: "See the order of three questions: image source, time span, failure examples; a blank cell downgrades the claim to style reference."
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [animation.principles.animation-principles, animation.2d.2d-animation, animation.motion-graphics.mg-rhythm]
---
<!-- DEEP_DIVE_START -->
<p>Task: when an animation demo claims speed or quality, use three questions in 60 seconds to judge whether frames were cherry-picked, time was compressed and failures were hidden.</p>
<!-- DIAGRAM_START -->
## Diagram
<figure data-media-id="literacy-animation-claim-core">
  <img src="/images/diagrams/en/cr-literacy-animation-claim-en.svg" width="1280" height="720" alt="Four-step check diagram for Spotting exaggeration in animation demos: 3 questions for visual claims">
  <figcaption>See the order of three questions: image source, time span, failure examples; a blank cell downgrades the claim to style reference.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer
Answer: ask image source first, time span second, failure examples third; if any of the three lacks evidence, treat the demo as style reference only, not a reproducible claim.

## When to use it
| Condition | How to confirm | Not suitable |
|---|---|---|
| General viewers seeing 15-60 second animation demos | Three-question list and 1 check sheet | Software procurement needing full technical benchmarks |
| Judging promo claims against visual evidence | Compare frames with 3 questions | Evaluating a model's internal architecture |

## How to do it
1. Ask image source: is this raw output, post-processed or cut from several clips? Record one verifiable source note.
2. Ask time span: were retries, rendering and rework cut out of the 60-second film? Separate the shown duration from the actual time spent.
3. Ask failure examples: is a failed result or boundary condition shown? If not, find one counterexample before judging.
4. Write the three answers on a three-row sheet and limit the verdict to reference or style reference only.
<a href="../../assets/templates/literacy-animation-claim-record.en.md" download>Download the record template (Markdown)</a>

## Worked example
Conditions: a 30-second demo claims 3-second generation and first-pass success. Recalc: 30 seconds at 24fps is 720 frames; 3-second generation implies 240 frames per second; 3 questions require at least 1 piece of evidence each for 3 items. Retest: place a failure sample beside the same shot and log one visible difference.

## Decision table
| Situation | First action | How to verify |
|---|---|---|
| An animation demo claims 3-second generation for a 30-second film | First ask whether time includes rendering and retries | Request one uncut timing screen recording |
| The demo only shows 3 best-looking shots | Ask whether frames were cherry-picked | Request 3 outputs from the same prompt in a row |
| No failure example appears in comments | Only successes were shown | Run one boundary case yourself and log it |
| Details change every frame | Post interpolation or filters applied | Ask for an unprocessed raw output capture |

## Failure and fix
- Symptom: Swept along by editing rhythm; Cause: Cut video treated as real-time generation; Fix: Recalculate 720 frames for 30 seconds before judging.
- Symptom: Styling mistaken for capability; Cause: Only 1 sample reviewed; Fix: Test 3 different inputs.
- Symptom: Boundary cases ignored; Cause: All inputs are simple scenes; Fix: Add one complex-background case before judging.

<figure data-media-id="animation-literacy-animation-claim-deep-check">
  <img src="/images/diagrams/en/animation-literacy-animation-claim-check-en.svg" width="1280" height="720" alt="Spotting exaggeration in animation demos: 3 questions for visual claims — three-step field check diagram">
  <figcaption>Compare these three checks before starting: check the inputs, run the steps and record the result. If any item is off, redo it before moving on.</figcaption>
</figure>

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "An animation demo claims 3-second generation for a 30-second film", with "First ask whether time includes rendering and retries" as the first action and "Request one uncut timing screen recording" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "Skipping the input and scope check in step one and going straight to execution". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "All 3 questions have an answer and evidence" and note the date, conditions and observed result while running "Ask image source: is this raw output, post-processed or cut from several clips? Record one verifiable source note.". If any of the three items does not match, return to step one and write down why.

## Acceptance
- [ ] All 3 questions have an answer and evidence
- [ ] At least 1 raw output is checked beyond the edited film
- [ ] Time span separates final duration from generation time
- [ ] At least 1 failure example or boundary case is found
- [ ] Verdict lands in only one of two levels
- [ ] Log includes one recomputable number such as 720 or 240

## Same-site next reads
<a href="../literacy-ai-animation-rights/">AI animation style and rights boundaries: 3 evidence layers before delivery</a> · <a href="../article-animation-sound-sync/">Animation lip-sync and sound sync: keeping 24fps drift within 1 frame</a>
<p>Further reading: <a href="https://animation.tvcn.org/en/article/2d-animation/">2D animation basics</a> · <a href="https://animation.tvcn.org/en/article/animation-principles/">12 animation principles</a></p>
## Retest record

| Field | Record |
|---|---|
| Date | Logged 2026-12-16; retest every 6 months or when conditions change |
| Conditions | General viewers seeing 15-60 second animation demos (confirm by: Three-question list and 1 check sheet) |
| Equipment and setting | Ask image source: is this raw output |
| Observed result | All 3 questions have an answer and evidence |
| Failure condition | Symptom: Swept along by editing rhythm; Cause: Cut video treated as real-time generation; Fix: Recalculate 720 frames for 30 seconds before judging. |



<figure class="article-photo" data-media-id="photo-animation-khq-tvbroadcaststudio" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-khq-tvbroadcaststudio-400.webp 640w, /assets/media/derived/photo-animation-khq-tvbroadcaststudio-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-khq-tvbroadcaststudio-800.webp" alt="Licensed stock context photo related to Spotting exaggeration in animation demos: 3 questions for visual claims (not a test of this page)" width="1280" height="852" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Spotting exaggeration in animation demos: 3 questions for visual claims. <span class="media-credit">Photo: T85cr1ft19m1n · CC0 1.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Experience note: this is a TVCN teaching exercise. Values, steps and filenames are exercise settings, not field measurements or client results; method limits follow the linked TVCN guides.
<!-- SOURCES_END -->
