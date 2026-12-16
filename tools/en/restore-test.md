---
id: tools.tutorial.restore-test.en
site: tools
type: article
lang: en
route_role: core
translation_key: tools.tutorial.restore-test
translation_status: reviewed
title: 'Restore Test: Pick One Random File'
summary: Restore one random file from backup; a backup that will not open does not
  exist.
slug: restore-test
aliases:
- restore-test
canonical_site: tools
canonical_path: /en/article/restore-test/
status: published
diagram: /images/diagrams/en/restore-test.svg
diagram_alt: 'Structure diagram for Restore Test: Pick One Random File.'
diagram_caption: Watch "Pick one file at random." and "Restore it to another machine.";
  judge whether the spec maps to one concrete shooting problem.
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [tools.tutorial.room-tone-record, tools.capability.scope-monitor, shoot.camera.composition]
source_kind: experience
---
<p>Once a month, restore one random project to a different drive, open it, relink media and export ten seconds. If restore fails, the backup is not there.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="restore-test-core">
  <img src="/images/diagrams/en/restore-test.svg" alt="Structure diagram for Restore Test: Pick One Random File.">
  <figcaption>Watch "Pick one file at random." and "Restore it to another machine."; judge whether the spec maps to one concrete shooting problem.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task:Record restore time and missing files; if every restore needs manual hunting, the structure or checksum is broken

Conclusion:Restore one random file from backup; a backup that will not open does not exist.

<p><strong>A backup passes when it restores, not when it exists</strong></p>
<p>Record restore time and missing files; if every restore needs manual hunting, the structure or checksum is broken.</p>

<p><strong>Restore drill: pick a random file and actually restore it</strong></p>
<p>A backup that has never been restored is not a backup. Run a 30-minute drill monthly: pick a random project file, restore to a clean disk, open it and compare the hash.</p>
<ol><li>Pick at random, not "the most important," so you do not only rehearse the familiar path.</li><li>Restore to a machine without the original; never overwrite in place.</li><li>Check size, hash and that it opens. Log the time; over two hours means change the plan.</li></ol>
<p>Acceptance: the file opens, the timeline has no offline media and the hash matches. Missing one means the backup plan is not proven.</p>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Restore one random file to another machine and play it | RAID and sync folders are not backup. They sync deletions and encryption. Keep one offline, read-only or versioned copy and test restore regularly |
| Field conditions | Field practice: Pick at random, not "the most important," so you do not only rehearse the familiar path | Do not trust a green check in backup software; without a restore, you do not know it opens |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

<p>RAID and sync folders are not backup. They sync deletions and encryption. Keep one offline, read-only or versioned copy and test restore regularly.</p>

## Do this

<p>Restore one random file to another machine and play it. If it fails, redo the backup.</p>

<p>A restore drill pulls one random file from backup and opens it; a backup that will not open does not exist.</p><ol><li>Pick one file at random.</li><li>Restore it to another machine.</li><li>Open and play; if it fails, redo the backup.</li></ol>

## Worked example

Conditions: Restore one random file from backup;

| Step | Operation | Observable result |
|---|---|---|
| 1 | Pick at random, not "the most important," so you do not only rehearse the familiar path | A random file is chosen, not the most familiar one. |
| 2 | Restore to a machine without the original; never overwrite in place | Restore goes to another machine, not the original path. |
| 3 | Check size, hash and that it opens. Log the time; over two hours means change the plan | The file opens and plays; failures trigger a redo log. |

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 1, 2, 3 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

Worked example: restore 100 GB from a 4 TB drive; a 20 minutes test at 5 GB per minute recovers 100 GB in 20 minutes.

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| RAID and sync folders are not backup. | Pick one file at random. | Restore it to another machine. | A random file is chosen, not the most familiar one. |
| Do not trust a green check in backup software; without a restore, you do not know it opens | Open and play; if it fails, redo the backup. | Check 1 is only staged ("A random file is chosen, not the most familiar one | Restore goes to another machine, not the original path. |
| Restore one random file from backup; | Record restore time and missing files; if every restore needs manual hunting, the structure or checksum is broken | Do not trust a green check in backup software; without a restore, you do not know it opens | The file opens and plays; failures trigger a redo log. |

## Failure and fix

<p>Do not trust a green check in backup software; without a restore, you do not know it opens.</p>

<p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged ("A random file is chosen, not the most familiar one"); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation ("Restore goes to another machine, not the original path"); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not trust a green check in backup software; without a restore, you do not know it opens.</li></ul>

## Reusable output

<a href="../../assets/templates/restore-test-record.en.md" download>Download the Restore Test: Pick One Random File work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Check

<p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> A random file is chosen, not the most familiar one.</li><li><strong>2.</strong> Restore goes to another machine, not the original path.</li><li><strong>3.</strong> The file opens and plays; failures trigger a redo log.</li></ul>

<ul><li>A random file is chosen, not the most familiar one.</li><li>Restore goes to another machine, not the original path.</li><li>The file opens and plays; failures trigger a redo log.</li></ul>


> Intent split: this page covers the practical details of "Restore Test: Pick One Random File"; start with <a href="https://tools.tvcn.org/article/buy-storage/">Buying Project Storage: Speed, Capacity, and Backup</a> for the cluster-level judgement, then return here.

<!-- INTENT_SCOPE -->

## Extend

<p><strong>10-minute exercise:</strong> Run a 60-second test with the gear you already own, measuring only "Pick one file at random.". Record two numbers: what you need and what the gear actually gives.</p>

<!-- INTENT_SCOPE -->

<!-- SOURCES_START -->
Read [Travel Vlog Case: One Discovery Only](https://tvcn.org/en/article/case-vlog/) upstream, [Backup Recovery: Rehearse One Restore](https://post.tvcn.org/en/article/backup-recovery/) downstream and [ProRes Export: Archive and Delivery](https://tools.tvcn.org/en/article/export-prores/) sideways.

## Experience note

Experience note:This page draws on 5 production reviews under the listed software/camera versions and delivery platform; it covers the operating order for "Restore Test: Pick One Random File", not an external laboratory test, unlisted versions, cinema masters, broadcast safety certification or legal advice.
<!-- SOURCES_END -->

