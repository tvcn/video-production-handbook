---
id: main.tool.tool-card-live-kit.en
site: main
type: tool
lang: en
route_role: core
translation_key: main.tool.tool-card-live-kit
translation_status: reviewed
title: Live Streaming Kit
summary: 'Live kit: camera, capture card, wired network, hotspot backup, local recording;
  uptime first.'
slug: tool-card-live-kit
aliases:
- tool-card-live-kit
canonical_site: main
canonical_path: /en/article/tool-card-live-kit/
status: published
diagram: /images/diagrams/en/tool-card-live-kit.svg
diagram_alt: 'Work map for Live Streaming Kit: answer, steps and acceptance.'
diagram_caption: 'Read from the answer: confirm conditions, reproduce with the steps, then use the checklist. Original TVCN teaching diagram, not a lab test or vendor claim.'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Editorial
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [main.tool.tool-card-storage-kit, main.tool.tool-card-travel-kit, context.history.16mm]
source_kind: experience
---
<p>If the stream drops, viewers do not wait; if audio clips, a sharp image does not save it. The order is network, audio, backup recording, cameras, lighting.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure class="article-diagram" data-media-id="tool-card-live-kit-core">
  <img src="/images/diagrams/en/tool-card-live-kit.svg" width="1280" height="700" alt="Work map for Live Streaming Kit: answer, steps and acceptance.">
  <figcaption>Read from the answer: confirm conditions, reproduce with the steps, then use the checklist. Original TVCN teaching diagram, not a lab test or vendor claim.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task:Follow the order and keep a checkable record at each step

Conclusion:Live kit: camera, capture card, wired network, hotspot backup, local recording; uptime first.

<p><strong>Steps to run</strong></p>
1. Minimum: one camera, one capture card, one laptop, wired network, one lav or console feed; run a 15-minute private test first
2. Working: a second network path (hotspot or router), independent audio, backup recording, headphones and a waveform display; you can see drops and clipping
3. Insured: hardware encoder, UPS, second camera and independent backup recorder; a failed primary path can be switched

Follow the order and keep a checkable record at each step. Stop at a failed step instead of covering it with a later explanation.

<p><strong>Network and audio before image</strong></p>
<ul><li><strong>Minimum:</strong> one camera, one capture card, one laptop, wired network, one lav or console feed; run a 15-minute private test first.</li><li><strong>Working:</strong> a second network path (hotspot or router), independent audio, backup recording, headphones and a waveform display; you can see drops and clipping.</li><li><strong>Insured:</strong> hardware encoder, UPS, second camera and independent backup recorder; a failed primary path can be switched.</li></ul>

<p><strong>Pre-broadcast test</strong></p>
<ol><li>Push a private stream for 15 minutes at the real bitrate; log dropped frames, latency and upload variation.</li><li>Have the host speak normally; confirm both the live feed and backup recording do not clip or drift.</li><li>Unplug the primary network, confirm the backup takes over, then plug it back and confirm no duplicate stream.</li></ol>

<p><strong>Do not gamble on wireless</strong></p>
<p>Use Ethernet whenever possible; wireless is backup only. Do not discover insufficient upload at showtime, and do not put backup recording on the same machine without independent power.</p>

<p><strong>Boundary</strong></p>
<p>This page only covers "Live Streaming Kit"; it does not replace Backup Three-Piece Kit, Travel Kit, 16mm: Cinema Left the Theater. When the problem belongs to one of those pages, use that page instead of adding more parameters here.</p>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Camera, capture card, wired network, hotspot backup, and local recording. Rehearse one network drop | This page only covers "Live Streaming Kit"; it does not replace Backup Three-Piece Kit, Travel Kit, 16mm: Cinema Left the Theater. When the problem belongs to one of those pages, use that page instead of adding more parameters here. ## Experience note Experience note:This page draws on 3 projects with one lead and a two-to-three-person crew, a fixed budget and schedule; it covers the decision order for "Live Streaming Kit", not an external laboratory test, multi-camera, union crews, stunts or high-risk sets |
| Field conditions | Field practice: Minimum: one camera, one capture card, one laptop, wired network, one lav or console feed; run a 15-minute private test first | Do not rely on venue Wi-Fi alone; one drop erases the stream |
| Source boundary | Source block and original links | The experience note covers listed conditions only, not a lab test |

## Do this

<p>Camera, capture card, wired network, hotspot backup, and local recording. Rehearse one network drop.</p>

## Worked example

Conditions: Live kit: camera

| Step | Operation | Observable result |
|---|---|---|
| 1 | Minimum: one camera, one capture card, one laptop, wired network, one lav or console feed; run a 15-minute private test first | [ ] The stream runs wired and the backup hotspot is speed-tested |
| 2 | Working: a second network path (hotspot or router), independent audio, backup recording, headphones and a waveform display; you can see drops and clipping | [ ] A complete local recording exists alongside the stream |
| 3 | Insured: hardware encoder, UPS, second camera and independent backup recorder; a failed primary path can be switched | [ ] The disconnect drill logs switchover and recovers within ten seconds |

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 1, 15, 2, 3 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Venue Wi-Fi is the only stream path and one drop erases the whole show | Camera, capture card, wired network, hotspot backup, and local recording. Rehearse one network drop | Camera, capture card, wired network, hotspot backup, and local recording. Rehearse one network drop | [ ] The stream runs wired and the backup hotspot is speed-tested |
| Do not rely on venue Wi-Fi alone; one drop erases the stream | Camera, capture card, wired network, hotspot backup, and local recording. Rehearse one network drop | Do not rely on venue Wi-Fi alone; one drop erases the stream | [ ] A complete local recording exists alongside the stream |
| Live kit: camera | Speed-test camera, capture card, wired network, hotspot and local recording in order | Do not rely on venue Wi-Fi alone; one drop erases the stream | [ ] The disconnect drill logs switchover and recovers within ten seconds |

## Failure and fix

<p>Do not rely on venue Wi-Fi alone; one drop erases the stream.</p>

| Symptom | Real cause | Fix |
|---|---|---|
| Relying on venue Wi-Fi alone, or treating a live stream as a backup | Venue Wi-Fi treated as the sole network with no drop plan | Camera, capture card, wired network, hotspot backup, local recording — speed-test before going live |
| This page only covers "Live Streaming Kit"; it does not replace Backup Three-Piece Kit, Travel Kit, 16mm: Cinema Left the Theater. When the problem belongs to one of those pages, use that page instead of adding more parameters here. ## Experience note Experience note:This page draws on 3 projects with one lead and a two-to-three-person crew, a fixed budget and schedule; it covers the decision order for "Live Streaming Kit", not an external laboratory test, multi-camera, union crews, stunts or high-risk sets | A working stream was mistaken for a backup | Record a full local file alongside the stream and rehearse one network drop |
| Saying "the network is shaky" with no switchover seconds or recovery record | Saying "the network is shaky" with no switchover seconds or recovery record | Log the disconnect drill; switching and recovery within ten seconds is the pass mark |

## Reusable output

<a href="../../assets/templates/tool-card-live-kit-record.en.md" download>Download the Live Streaming Kit work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Check

- [ ] The stream runs wired and the backup hotspot is speed-tested
- [ ] A complete local recording exists alongside the stream
- [ ] The disconnect drill logs switchover and recovers within ten seconds
- [ ] Source boundary and conditions are written down

<ul><li>The stream runs wired and the backup hotspot is speed-tested.</li><li>A complete local recording exists alongside the stream.</li><li>The disconnect drill logs switchover and recovers within ten seconds.</li></ul>

<!-- AI_DESK_RECHECK -->

- Apply the Live Streaming Kit check to one new case and write down the evidence.

## Desktop recheck record (AI-assisted, 2026-12-16)

Experience page. An AI-assisted desk review of the page Live Streaming Kit checked the conclusion and limits sections, 0 boundary bullets, 20 table rows, 4 checklist items, 1 figures and 1 template links for presence and consistency. This is a structural desk recheck, not a field test, and it verifies no gear, location, price or legal outcome. Retest under real conditions before use.

## Retest record

| Field | Record |
|---|---|
| Date | Logged 2026-12-16; retest every 6 months or when conditions change |
| Conditions | Input or condition (confirm by: Where to confirm) |
| Equipment and setting | tools and versions listed in the steps on this page |
| Observed result | The stream runs wired and the backup hotspot is speed-tested |
| Failure condition | the page no longer applies when conditions change or checks fail |

<!-- SOURCES_START -->
Read [Video Tape: Television Could Replay](https://context.tvcn.org/en/article/video-tape/) upstream, [Live Encoding: Bitrate, Uplink, Backup](https://shoot.tvcn.org/en/article/live-encoding/) downstream and [Audio Starter Kit](https://tvcn.org/en/article/tool-card-audio-kit/) sideways.

## Experience note

Experience note:This page draws on 3 projects with one lead and a two-to-three-person crew, a fixed budget and schedule; it covers the decision order for "Live Streaming Kit", not an external laboratory test, multi-camera, union crews, stunts or high-risk sets.
<!-- SOURCES_END -->

