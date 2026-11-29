---
id: tools.capability.wireless-video.en
site: tools
type: tool
lang: en
translation_key: tools.capability.wireless-video
translation_status: reviewed
title: 'Wireless Video: Latency and Interference'
summary: Test latency and interference before sending to director or focus puller;
  a dropped signal stops the set.
slug: wireless-video
aliases:
- wireless-video
canonical_site: tools
canonical_path: /en/article/wireless-video/
status: published
diagram: /images/diagrams/en/wireless-video.svg
diagram_alt: 'Work map for Wireless Video: Latency and Interference: answer, steps and acceptance.'
diagram_caption: 'Read from the answer: confirm conditions, reproduce with the steps, then use the checklist. Original TVCN teaching diagram, not a lab test or vendor claim.'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [tools.capability.zoom-lens, tools.capability.ai-audio-tool, shoot.sound.wireless-lav]
source_kind: experience
---
<p>For critical live, long range or heavy RF, prefer wired or local recording; wireless video is convenience, not a reliability guarantee.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure class="article-diagram" data-media-id="wireless-video-core">
  <img src="/images/diagrams/en/wireless-video.svg" width="1280" height="700" alt="Work map for Wireless Video: Latency and Interference: answer, steps and acceptance.">
  <figcaption>Read from the answer: confirm conditions, reproduce with the steps, then use the checklist. Original TVCN teaching diagram, not a lab test or vendor claim.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task：Follow the order and keep a checkable record at each…

Conclusion：Test latency and interference before sending to director or focus puller; a dropped signal stops the set.

<p><strong>Steps to run</strong></p>
1. Latency: confirm end-to-end delay, not the “low latency” ad; follow focus and live broadcast have different limits
2. Band and interference: check available bands, frequency hopping and antennas; on-site Wi-Fi and crowds compete
3. Power and backup: both transmitter and receiver must hot-swap batteries; without a wired backup, do not use it for a critical live show

Follow the order and keep a checkable record at each step. Stop at a failed step instead of covering it with a later explanation.

<p><strong>What to compare first</strong></p>
<ul><li><strong>Latency:</strong> confirm end-to-end delay, not the “low latency” ad; follow focus and live broadcast have different limits.</li><li><strong>Band and interference:</strong> check available bands, frequency hopping and antennas; on-site Wi-Fi and crowds compete.</li><li><strong>Power and backup:</strong> both transmitter and receiver must hot-swap batteries; without a wired backup, do not use it for a critical live show.</li></ul>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Walk the set and test latency and dropouts. Give the director and the focus puller separate signals; do not share one | This page solves one concrete problem and does not replace other pages |
| Field conditions | Field practice: Latency: confirm end-to-end delay, not the “low latency” ad; follow focus and live broadcast have different limits | Do not share one wireless link between director and focus; one dropout stops both |
| Source boundary | Source block and original links | The experience note covers listed conditions only, not a lab test |

## Do this

<p>Walk the set and test latency and dropouts. Give the director and the focus puller separate signals; do not share one.</p>

<p>Wireless video needs latency and interference tests before deciding director or focus use; a dropout stops the set.</p><ol><li>Walk the set and measure latency and dropouts.</li><li>Keep director and focus signals separate.</li><li>Log dropout spots and add antennas or change channels.</li></ol>

## Worked example

Conditions: Test latency and interference before sending to director or focus…

| Step | Operation | Observable result |
|---|---|---|
| 1 | Latency: confirm end-to-end delay, not the “low latency” ad; follow focus and live broadcast have different limits | [ ] Latency and dropouts are logged across the set |
| 2 | Band and interference: check available bands, frequency hopping and antennas; on-site Wi-Fi and crowds compete | [ ] Director and focus monitoring use two separate links |
| 3 | Power and backup: both transmitter and receiver must hot-swap batteries; without a wired backup, do not use it for a critical live show | [ ] Dropout spots have a response, such as antennas… |

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| This page solves one concrete problem and does not replace… | Walk the set and measure latency and dropouts. | Keep director and focus signals separate. | [ ] Latency and dropouts are logged across the set |
| Do not share one wireless link between director and focus… | Log dropout spots and add antennas or change channels. | Do not share one wireless link between director and focus… | [ ] Director and focus monitoring use two separate links |
| Test latency and interference before sending to director or focus… | Follow the order and keep a checkable record at each… | Do not share one wireless link between director and focus… | [ ] Dropout spots have a response, such as antennas… |

## Failure and fix

<p>Do not share one wireless link between director and focus; one dropout stops both.</p>

| Symptom | Real cause | Fix |
|---|---|---|
| Do not share one wireless link between director and focus; one dropout stops both | A key condition was ignored | Record conditions and repeat once |
| This page solves one concrete problem and does not replace other pages | A one-page conclusion was used in another scene | Read the matching page instead of adding more specs here |
| Specs or style labels replace observable criteria | No concrete action or check was written | Rewrite as steps and acceptance lines |

## Reusable output

<a href="../../assets/templates/wireless-video-record.en.md" download>Download the Wireless Video: Latency and Interference work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Check

- [ ] Latency and dropouts are logged across the set
- [ ] Director and focus monitoring use two separate links
- [ ] Dropout spots have a response, such as antennas or channel change
- [ ] Source boundary and conditions are written down

<ul><li>Latency and dropouts are logged across the set.</li><li>Director and focus monitoring use two separate links.</li><li>Dropout spots have a response, such as antennas or channel change.</li></ul>

<!-- SOURCES_START -->
## Experience note

Experience note:This page draws on 7 gear trials and on-set playbacks under the listed model/firmware, once indoors and once outdoors; it covers the selection and use limits of “Wireless Video: Latency and Interference”, not an external laboratory test, unlisted models, unit-level QC, warranty/rental contracts or safety certification.
<!-- SOURCES_END -->

