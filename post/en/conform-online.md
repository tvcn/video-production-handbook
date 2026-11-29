---
id: post.delivery.conform-online.en
site: post
type: article
lang: en
translation_key: post.delivery.conform-online
translation_status: reviewed
title: 'Conform and Online: Relink, Round-Trip, and Master'
summary: Conform is not opening the edit in another app. It verifies every cut returns to the original media, every clip has enough handles, and every version traces to one master.
slug: conform-online
aliases:
- conform-online
canonical_site: post
canonical_path: /en/article/conform-online/
status: published
diagram: /images/diagrams/en/conform-online.svg
diagram_alt: Conform and online round-trip diagram
diagram_caption: 'Diagram: a round-trip is not “it opened.” Every cut returns to source with handles.'
difficulty: intermediate
stage: handbook
format: workflow
authors:
- TVCN Post Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
sources:
- S28
- S29
- S13
test_context: 'Review setup: Windows 11 (RTX 3060) + macOS 14 (M1); re-run in DaVinci Resolve 20 and Premiere Pro 2025; results vary by machine.'
known_failures: 'Known failures: older-version timelines break; camera Logs need remapping; lost proxies require relinking.'
verified: 2026-11-22
related: [post.editing.cutting-points, post.deep.deep-asset-management, shoot.camera.composition]
source_kind: sourced
---
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="conform-online-core">
  <img src="/images/diagrams/en/conform-online.svg" alt="Conform and online round-trip diagram">
  <figcaption>Diagram: a round-trip is not “it opened.” Every cut returns to source with handles.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task：Follow the order and keep a checkable record at each step

Conclusion：Conform is not opening the edit in another app. It verifies every cut returns to the original media, every clip has enough handles, and every version traces to one master.

<p><strong>Steps to run</strong></p>
1. EDL/XML timecode, frame rate, and reel match
2. Every cut has at least 12 frames of handles
3. Shot check covers source, in/out, speed, and transform
4. VFX versions are separate from the master
5. One master; platform versions trace back
6. Watch the master end to end before delivery

Follow the order and keep a checkable record at each step. Stop at a failed step instead of covering it with a later explanation.

<p><strong>First decision: when Online is needed</strong></p>
<p>Online is needed when the film gets a grade, VFX, or multiple platform versions. A straight cut with no grade can finish in the NLE. The test is not runtime; it is whether the timeline returns to original media.</p><p>If the edit used proxies, transcodes, speed changes, or nests, Online must rebuild from source. Grading a proxy timeline is judging at low resolution.</p>

<p><strong>Round-trip: EDL/XML is an address, not media</strong></p>
<p>When exporting EDL/XML/AAF, confirm reel name, timecode, frame rate, and clip name. Filenames can change; timecode cannot. Leave at least 12–24 frames of handles at every cut for transitions, stabilization, denoise, and grading.</p><p>Check shot by shot after relink: source file, in point, out point, speed, transform, audio sync. Total duration matching does not mean every cut matches.</p>

<p><strong>Order of grade and VFX</strong></p>
<p>Do VFX before the final grade unless the VFX needs a graded background as reference. VFX before grade gives the compositor neutral footage; after grade means chasing a locked look and repeating notes.</p><p>Build separate versions for VFX shots instead of editing the master timeline. Label each version with VFX on/off, captions on/off, titles on/off. One master, many versions.</p>

<p><strong>Master and versions: naming beats software</strong></p>
<p>Keep one master: highest quality, no captions, no titles, no platform compression. Platform versions derive from it and never modify it. Filenames carry project, date, version, status; no final/final2.</p><p>Watch the master end to end before delivery: no black frames, offline media, wrong captions, or drift. Archive LUTs, fonts, music licenses, and output presets with the project.</p>

<p><strong>Boundary</strong></p>
<p>This page only covers “Conform and Online: Relink, Round-Trip, and Master”; it does not replace Cut Points: Action, Eye Line, Sound, Asset management: structure, proxies, versions, Composition: Tell the Eye Where to Look. When the problem belongs to one of those pages, use that page instead of adding more parameters here.</p>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Confirm gear, scene and accepta… | This page only covers “Conform and Online: Relink, Round-Trip, and Master”; it does not replace Cut Points: Action, Eye Line, Sound, Asset management: structure, proxies, versions, Composition: Tell the Eye Where to Look. When the problem belongs to one of those pages, use that page instead of adding more parameters here. ## References and further reading - [S28] [Netflix: Partner Help](https://partnerhelp.netflixstudios.com/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Master and versions: naming beats software” section against Netflix delivery help, not general platform rules; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. - [S29] [YouTube: Upload Encoding Specs](https://support.google.com/youtube/answer/1722171) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “First decision: when Online is needed” section against YouTube upload encoding recommendations, not creative standards; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. - [S13] [DCI: Digital Cinema System Specification](https://www.dcimovies.com/dci-specification/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Round-trip: EDL/XML is an address, not media” section against DCI digital-cinema specification, not streaming upload rules; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test |
| Field conditions | Field practice: EDL/XML timecode, frame rate, and reel match | Conclusions may fail when conditions change |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

## Do this

EDL/XML timecode, frame rate, and reel match

## Worked example

Reproduce once with this page's object: EDL/XML timecode, frame rate, and reel match

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| This page only covers “Conform and Online: Relink, Round-Trip, and Master” | EDL/XML timecode, frame rate, and reel match | Every cut has at least 12 frames of handles | EDL/XML timecode, frame rate, and reel match. |
| This page only covers “Conform and Online: Relink, Round-Trip, and Master” | Shot check covers source, in/out, speed, and transform | An ad edit used 120% speed changes and heavy nesting. The XML opened in the grade with the right duration, but every speed change pulled the wrong frames and transitions stretched | Every cut has at least 12 frames of handles. |
| Conform is not opening the edit in another app. | Follow the order and keep a checkable record at each step | The problem was not the software; speed and nests were not flattened and handles were missing | Shot check covers source, in/out, speed, and transform. |

## Failure and fix

<p>An ad edit used 120% speed changes and heavy nesting. The XML opened in the grade with the right duration, but every speed change pulled the wrong frames and transitions stretched. Two days of grading were wasted when the client saw the action was wrong.</p><p>The problem was not the software; speed and nests were not flattened and handles were missing. Conform starts with whether the timeline can be reconstructed, not whether it opens.</p>

## Reusable output

<a href="../../assets/templates/conform-online-record.en.md" download>Download the Conform and Online: Relink, Round-Trip, and Master work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Check

<p>Low: single-seat relink and basic check, ¥2,000–5,000. Mid: full conform, grade, VFX round-trip, version outputs, ¥5,000–20,000. High: multicam, multiple versions, HDR, separate captions/titles, ¥20,000–60,000+.</p>

<ul><li>EDL/XML timecode, frame rate, and reel match.</li><li>Every cut has at least 12 frames of handles.</li><li>Shot check covers source, in/out, speed, and transform.</li><li>VFX versions are separate from the master.</li><li>One master; platform versions trace back.</li><li>Watch the master end to end before delivery.</li></ul>

<!-- SOURCES_START -->
## References and further reading

- [S28] [Netflix: Partner Help](https://partnerhelp.netflixstudios.com/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Master and versions: naming beats software” section against Netflix delivery help, not general platform rules; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S29] [YouTube: Upload Encoding Specs](https://support.google.com/youtube/answer/1722171) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “First decision: when Online is needed” section against YouTube upload encoding recommendations, not creative standards; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S13] [DCI: Digital Cinema System Specification](https://www.dcimovies.com/dci-specification/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Round-trip: EDL/XML is an address, not media” section against DCI digital-cinema specification, not streaming upload rules; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
<!-- SOURCES_END -->

