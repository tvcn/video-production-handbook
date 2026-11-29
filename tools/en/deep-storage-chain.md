---
id: tools.deep.deep-storage-chain
site: tools
type: article
lang: en
translation_key: tools.deep.deep-storage-chain
translation_status: source
title: 'Storage chain: card, SSD, NAS and LTO'
summary: Storage is not one drive; it is a chain from card to work disk, backup and offline media.
slug: deep-storage-chain
aliases:
- deep-storage-chain
canonical_site: tools
canonical_path: /en/article/deep-storage-chain/
status: published
diagram: /images/diagrams/en/deep-storage-chain.svg
diagram_alt: 'Decision map for Storage chain: card, SSD, NAS and LTO: conditions, three gates, same-condition comparison and acceptance.'
diagram_caption: 'Read from storage on the left: set the input with RAID 0 holds working media only and originals are backed up elsewhere, act with A RAID 1 or NAS backup job runs, and accept with A full-drive test logs the write-speed drop. Return to the single page when a gate fails. Original TVCN diagram, not a photograph.'
difficulty: intermediate
stage: deep-guide
depth: deep
deep_minutes: 9
format: deep-guide
authors:
- TVCN Editorial
last_verified: '2026-11-28'
review_due: '2027-05-28'
related: [tools.delivery.delivery-specs, tools.calculator.dof-calculator, shoot.deep.deep-camera-move]
sources:
- S70
- S29
- S57
source_kind: sourced
---
<p>Storage is not one drive; it is a chain from card to work disk, backup and offline media. This page joins storage, SSD RAID: Edit Array, Not Archive and 3-2-1 Backup: Finish It Today into a deliverable chain: write the condition, run one small experiment against three gates, and accept with one shared record.</p>
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## Diagram

<figure class="article-diagram" data-media-id="deep-storage-chain-core">
  <img src="/images/diagrams/en/deep-storage-chain.svg" width="1280" height="720" alt="Decision map for Storage chain: card, SSD, NAS and LTO: conditions, three gates, same-condition comparison and acceptance.">
  <figcaption>Read from storage on the left: set the input with RAID 0 holds working media only and originals are backed up elsewhere, act with A RAID 1 or NAS backup job runs, and accept with A full-drive test logs the write-speed drop. Return to the single page when a gate fails. Original TVCN diagram, not a photograph.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task: in one working session, join storage, SSD RAID: Edit Array, Not Archive and 3-2-1 Backup: Finish It Today into a closed loop. Deliver a fallback version, a candidate that differs in one variable, and a hand-off record.

Conclusion: set the input with RAID 0 holds working media only and originals are backed up elsewhere, run one minimal action with A RAID 1 or NAS backup job runs, and judge hand-off with A full-drive test logs the write-speed drop. If any gate fails, repair that single point on its own page; do not hide it inside the longer chain.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Input for storage | Single page, material list and on-site record | Do not make RAID 0 the only storage; one drive failure takes all … |
| Intermediate result of SSD RAID: Edit Array, Not Archive | Single page, sample or project file | Do not plan to back up tomorrow; if the card is lost, three copie… |
| Hand-off gate of 3-2-1 Backup: Finish It Today | Single page and a third review | Only the result is kept, not the condition |
| Record and playback | Same record sheet, same conditions | Recording only conclusions makes the result irreproducible |
| Time and equipment | Call sheet, equipment list or project version | Changing two things at once prevents attribution |

This page is for creators who know the three single pages and need to join them inside a fixed time. It is not a substitute for formal training and does not present one tool workflow as the only answer.

## How to do it

1. Write material, environment and acceptance in three rows; copy RAID 0 holds working media only and originals are backed up elsewhere into the first row.
2. Run only storage for 20 minutes. Do not add the method from SSD RAID: Edit Array, Not Archive.
3. Attach SSD RAID: Edit Array, Not Archive: treat A RAID 1 or NAS backup job runs as a mid-point gate and stop there if it fails.
4. Use 3-2-1 Backup: Finish It Today as a control and judge the visible change with A full-drive test logs the write-speed drop.
5. Change one variable per round; archive the failed and successful versions together.
6. Ask another person to repeat from the record for 10 minutes. The job is done only when they can restate the order and the gates.

This order makes the input checkable, the action observable and the hand-off defensible. Starting with a complete result usually turns a single-point fault into a vague capability problem.

## Worked example

Conditions: a TVCN composite exercise, not a client case or a measurement. One 20-minute session; versions A and B differ in one variable; all three gates are judged item by item.

| Step | Operation | Result and check |
|---|---|---|
| 1 | Write the condition sheet with RAID 0 holds working media only and originals are backed up elsewhere and lock material and equipment | Three rows complete; another person can restate the input |
| 2 | Make version A using only storage | Continue only when RAID 0 holds working media only and originals are backed up elsewhere holds |
| 3 | Make version B by adding SSD RAID: Edit Array, Not Archive and checking A RAID 1 or NAS backup job runs | The two versions differ in one variable |
| 4 | Review with 3-2-1 Backup: Finish It Today against A full-drive test logs the write-speed drop | Keep the change if a difference is observable; otherwise revert |

Final decision: keep the fallback that passes all three gates. Replace it only when the candidate still shows an observable difference under the same conditions; otherwise revert and record why.

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| RAID 0 is the only storage and one drive failure takes everything | Use RAID as a working disk and keep separate independent backups | Return to the storage page | Three copies complete the same day with matching file counts |
| You plan to back up tomorrow but the card could be lost first | Make three copies before wrap and format the card only after confirming | Isolate backup alone in a 10-minute test | Three copies have matching counts and the card is not formatted first |
| Only “storage is enough” is recorded, not capacity and media | Log capacity, media, speed and location | Check one actual file as a closer observation point | The next person can find and read the media from the record |
| The next person cannot find the media | Complete the three locations, media and log | Agree a same-condition check and walk through it | They independently find all three copies from the record |

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| One drive failed and all media on RAID 0 was lost | Redundancy-free RAID 0 was treated as the only storage | Use RAID as a working disk and keep three independent backups |
| The card was lost and not one of the three copies existed | Backup was pushed to “tomorrow” instead of done the same day | Make three copies before wrap and format the card only after confirming |
| Only “enough” was recorded and the next person cannot find the media | Capacity, media and location were not logged | Add a capacity/media/location log and verify by reading one actual file |
| The next person cannot find the media from the record | Failed versions and location logs were not kept | Archive the failed record and add a location log so they can check independently |

## Acceptance checklist

- [ ] RAID 0 holds working media only and originals are backed up elsewhere
- [ ] A RAID 1 or NAS backup job runs
- [ ] A full-drive test logs the write-speed drop
- [ ] Three copies complete the same day with matching file counts
- [ ] Two media types are used, one offsite or cloud
- [ ] The card is formatted only after all three are confirmed
- [ ] All three gates (RAID 0 holds working media only and originals are backed up elsewhere; A RAID 1 or NAS backup job runs; A full-drive test logs the write-speed drop) were checked and ticked in the record.
- [ ] Both the fallback and the candidate version have records and the failure reason is traceable.

## Reusable output

<a href="../../../assets/templates/deep-storage-chain-record.en.md" download>Download the Storage chain: card, SSD, NAS and LTO record template (Markdown)</a>

The template contains a condition sheet, an A/B variable log, three gate checks, a failure record and an acceptance column. Copy one per session and record only observable facts.

## Boundaries

- This is a TVCN composite exercise with no named client, measurement sample or success rate. Every result is a judgement criterion, not measured data.
- Sources support terminology and general rules only; they do not verify the condition mix, time values or acceptance gates on this page.
- Equipment versions, regional rules and team habits change the right action. Accept the result on the target project's playback and delivery standard.

<!-- SOURCES_START -->
## References and further reading

- [S70] [FFmpeg: Documentation](https://ffmpeg.org/documentation.html) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Problem” section against FFmpeg codec/muxing documentation, not a delivery spec; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S29] [YouTube: Upload Encoding Specs](https://support.google.com/youtube/answer/1722171) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Judgement” section against YouTube upload encoding recommendations, not creative standards; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S57] [Blackmagic: URSA Mini Pro 12K Specs](https://www.blackmagicdesign.com/products/blackmagicursaminipro/techspecs) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Method” section against URSA Mini Pro 12K specs, not independent testing; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
<!-- SOURCES_END -->
