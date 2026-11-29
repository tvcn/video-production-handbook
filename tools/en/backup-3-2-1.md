---
id: tools.tutorial.backup-3-2-1.en
site: tools
type: article
lang: en
translation_key: tools.tutorial.backup-3-2-1
translation_status: reviewed
title: '3-2-1 Backup: Finish It Today'
summary: 'Do 3-2-1 today: three copies, two media, one offsite; tomorrow the card
  may be gone.'
slug: backup-3-2-1
aliases:
- backup-3-2-1
canonical_site: tools
canonical_path: /en/article/backup-3-2-1/
status: published
diagram: /images/diagrams/en/backup-3-2-1.svg
diagram_alt: 'Structure diagram for 3-2-1 Backup: Finish It Today.'
diagram_caption: Watch “Copy the card to SSD the same day.” and “Copy to a second
  drive.”; judge whether the spec maps to one concrete shooting problem.
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [tools.calculator.bitrate-calculator, tools.tutorial.boom-swing, shoot.camera.composition]
depth: deep
deep_minutes: 5
sources:
- S70
- S29
- S57
source_kind: sourced
---
<p>3-2-1 is not “upload to cloud and done.” On a shoot day make at least three copies: card/camera, on-set drive, and another offline drive or cloud. One copy sits in a different building.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure>
  <img src="/images/diagrams/en/backup-3-2-1.svg" alt="Structure diagram for 3-2-1 Backup: Finish It Today.">
  <figcaption>Watch “Copy the card to SSD the same day.” and “Copy to a second drive.”; judge whether the spec maps to one concrete shooting problem.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task: turn 3-2-1 Backup: Finish It Today into one executable work judgement instead of staying at the level of specs or labels.

Conclusion: Do 3-2-1 today: three copies, two media, one offsite; tomorrow the card may be gone. See the problem it solves, reproduce it once with the steps, then use the checklist to decide whether it works.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Copy the card to an SSD, then t… | RAID is not backup, and a sync folder is not backup. A deletion syncs; ransomware encrypts the whole set. Keep at least one offline, read-only or versioned copy |
| Field conditions | Field practice: Copy the card to SSD the sa… | Do not plan to back up tomorrow; if the card is lost, three copies never happen. 20-second audio demo: one check point and the most common failure. Transcript and steps are in the article |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

## Worked example

Conditions: a TVCN teaching exercise reproducing one judgement with available material. Not a lab test and not a vendor claim.

| Step | Operation | Observable result |
|---|---|---|
| 1 | Copy the card to SSD the same day | The action can be restated and its basis identified |
| 2 | Copy to a second drive | The action can be restated and its basis identified |
| 3 | Upload to NAS or cloud, and format the card only after three copies | The action can be restated and its basis identified |

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Scope of the claim is unclear | Check the boundary against the source block | Quote only what can be confirmed | The scope of the claim is explicit |
| Field conditions change | Confirm gear and scene before analogy | Move to a smaller observation point | Another person can restate the phenomenon |
| Key check cannot be reproduced | Recheck gear and scene, then retest | Retest one setting lower | The checklist passes item by item |

## Reusable output

<a href="../../assets/templates/backup-3-2-1-record.en.md" download>Download the 3-2-1 Backup: Finish It Today work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

<section><h2 id="section-1">Three copies, two media, one off-site, same day</h2><p>Every copy must read: randomly play one file and check name and duration. “Copy completed” is not a backup.</p><h2 id="section-2">Limits</h2><p>RAID is not backup, and a sync folder is not backup. A deletion syncs; ransomware encrypts the whole set. Keep at least one offline, read-only or versioned copy.</p></section><section><h2 id="section-3">On set</h2><p>Copy the card to an SSD, then to another drive, then to NAS or cloud. Format the card only after three copies exist.</p></section><section><h2 id="section-4">Do this</h2><p>3-2-1 backup finishes the same day: three copies, two media types, one offsite; wait until tomorrow and the media may be gone.</p><ol><li>Copy the card to SSD the same day.</li><li>Copy to a second drive.</li><li>Upload to NAS or cloud, and format the card only after three copies.</li></ol></section><section><h2 id="section-5">Avoid</h2><p>Do not plan to back up tomorrow; if the card is lost, three copies never happen.</p></section><figure class="article-audio"><audio controls preload="none" src="../../../assets/audio/en/tool-backup-3-2-1.en.mp3"></audio><figcaption>20-second audio demo: one check point and the most common failure. Transcript and steps are in the article.</figcaption></figure><section><h2>Judge</h2><p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> Three copies complete the same day with matching file counts.</li><li><strong>2.</strong> Two media types are used, one offsite or cloud.</li><li><strong>3.</strong> The card is formatted only after all three are confirmed.</li></ul></section><section><h2>Failures</h2><p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged (“Three copies complete the same day with matchi…”); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation (“Two media types are used, one offsite or cloud”); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not plan to back up tomorrow; if the card is lost, three copies never happen.</li></ul></section><section><h2>Extend</h2><p><strong>10-minute exercise:</strong> Run a 60-second test with the gear you already own, measuring only “Copy the card to SSD the same day.”. Record two numbers: what you need and what the gear actually gives.</p></section>
<h2>Check</h2><ul><li>Three copies complete the same day with matching file counts.</li><li>Two media types are used, one offsite or cloud.</li><li>The card is formatted only after all three are confirmed.</li></ul>

<!-- DEEP_DIVE_START -->
## Deep dive
<p><strong>About 5 minutes.</strong> Backup is not dragging files to another drive. It is making sure tomorrow can still open and export them.</p>
### The same-day backup routine
<p>Offload, verify, rename, make two media copies, and keep one away from the machine. Name files date_project_camera_card; never “final.” Open three random files after the copy instead of trusting the progress bar.</p><p>Skip it today and tomorrow starts from zero. Confirm both copies before formatting the card.</p>
### Run a restore drill
<p>Once a month, pick a random project and open it from backup: find the original media and export one minute. Record how long it took and what was missing. An untested backup is only reassurance.</p><p>Put the restore steps on one page at the root of the project drive. In six months you will forget the password, the software version, and where the adapter went.</p>
### Cards, drives, and the cloud
<p>A card is transport, not storage; the working drive is the copy being edited; backup drives and an offsite copy are insurance. Each has a job and none replaces another.</p><p>Cloud is for small files and final delivery, not hundreds of gigabytes of raw footage a day. Upload time is also a cost.</p>
### Naming and folders
<p>A project root holds four things: media, projects, exports, documents. Media by date_camera, projects by version, exports by platform. Do not leave everything on the desktop.</p><p>Ban “final,” “final2,” and “really final.” Use date and version so three months later you still know what shipped.</p>
### Ten steps for every offload
<ul><li>Confirm the card plays back before copying</li><li>Copy to the first working drive</li><li>Verify file count and decode with a checksum tool</li><li>Rename date_project_camera_card</li><li>Copy to a second backup drive</li><li>Move one copy off this machine</li><li>Open three random files and play them</li><li>Confirm both copies before formatting the card</li><li>Put restore steps at the project root</li><li>Run one restore drill per month</li></ul><p>Backup is not dragging files across; it is making sure tomorrow can still open, export, and deliver. Before formatting the card, open both copies once; open, play, and export is what makes a backup real.</p>
<!-- DEEP_DIVE_END -->


> Intent split: this page covers the practical details of “3-2-1 Backup: Finish It Today”; start with <a href="https://tools.tvcn.org/article/buy-storage/">Buying Project Storage: Speed, Capacity, and Backup</a> for the cluster-level judgement, then return here.

<!-- INTENT_SCOPE -->

<!-- SOURCES_START -->
## References and further reading

- [S70] [FFmpeg: Documentation](https://ffmpeg.org/documentation.html) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Three copies, two media, one off-site, same day” section against FFmpeg codec/muxing documentation, not a delivery spec; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S29] [YouTube: Upload Encoding Specs](https://support.google.com/youtube/answer/1722171) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Limits” section against YouTube upload encoding recommendations, not creative standards; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S57] [Blackmagic: URSA Mini Pro 12K Specs](https://www.blackmagicdesign.com/products/blackmagicursaminipro/techspecs) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “On set” section against URSA Mini Pro 12K specs, not independent testing; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
<!-- SOURCES_END -->

