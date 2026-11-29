---
id: tools.capability.nas.en
site: tools
type: tool
lang: en
translation_key: tools.capability.nas
translation_status: reviewed
title: 'NAS: Shared Storage, Shared Rules'
summary: NAS shares media, so set naming, permissions, and trash rules first; otherwise
  sharing means overwriting.
slug: nas
aliases:
- nas
canonical_site: tools
canonical_path: /en/article/nas/
status: published
diagram: /images/diagrams/en/nas.svg
diagram_alt: 'Work map for NAS: Shared Storage, Shared Rules: answer, steps and acceptance.'
diagram_caption: 'Read from the answer: confirm conditions, reproduce with the steps, then use the checklist. Original TVCN teaching diagram, not a lab test or vendor claim.'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [tools.tutorial.nd-calculate, tools.calculator.nd-calculator, shoot.camera.composition]
source_kind: experience
---
<p>For one person and one project, power and management cost exceed a direct SSD. Do not buy complex storage early for a “team” feeling.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure class="article-diagram" data-media-id="nas-core">
  <img src="/images/diagrams/en/nas.svg" width="1280" height="700" alt="Work map for NAS: Shared Storage, Shared Rules: answer, steps and acceptance.">
  <figcaption>Read from the answer: confirm conditions, reproduce with the steps, then use the checklist. Original TVCN teaching diagram, not a lab test or vendor claim.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task: turn NAS: Shared Storage, Shared Rules into one executable work judgement instead of staying at the level of specs or labels.

Conclusion: NAS shares media, so set naming, permissions, and trash rules first; otherwise sharing means overwriting. Confirm the problem it solves, reproduce it once with the steps, then use the checklist to decide whether it works.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Create user groups, read-only permissions, and a recycle bin. Have two people write the same file and test the conflict warning | This page solves one concrete problem and does not replace other pages |
| Field conditions | Field practice: Bays and redundancy: at least two bays in mirror; a single-drive NAS is not backup, only a network disk | Do not give everyone read-write; two simultaneous edits erase a version |
| Source boundary | Source block and original links | The experience note covers listed conditions only, not a lab test |

## Steps to run

1. Bays and redundancy: at least two bays in mirror; a single-drive NAS is not backup, only a network disk
2. Network: gigabit is enough for a small team; multicam editing needs 2.5G/10G NICs, switches and cabling
3. Recovery: confirm rebuild after a failed drive and readability of old disks; RAID without a restore drill is reassurance only

Follow the order and keep a checkable record at each step. Stop at a failed step instead of covering it with a later explanation.

## Worked example

Conditions: a TVCN teaching exercise reproducing one judgement with available material. Not a lab test and not a vendor claim.

| Step | Operation | Observable result |
|---|---|---|
| 1 | Bays and redundancy: at least two bays in mirror; a single-drive NAS is not backup, only a network disk | The action can be restated and its basis identified |
| 2 | Network: gigabit is enough for a small team; multicam editing needs 2.5G/10G NICs, switches and cabling | The action can be restated and its basis identified |
| 3 | Recovery: confirm rebuild after a failed drive and readability of old disks; RAID without a restore drill is reassurance only | The action can be restated and its basis identified |

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| This page solves one concrete problem and does not replace other pages | Check the boundary against the source block | Quote only what can be confirmed | The scope of the claim is explicit |
| Do not give everyone read-write; two simultaneous edits erase a version | Stop the analogy and confirm gear and scene | Move to a smaller observation point | Another person can restate the phenomenon |
| Bays and redundancy: at least two bays in mirror; a single-drive NAS is not backup, only a network disk does not hold | Do Network: gigabit is enough for a small team; multicam editing needs 2.5G/10G NICs, switches and cabling first | Retest one setting lower | The checklist passes item by item |

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| Do not give everyone read-write; two simultaneous edits erase a version | A key condition was ignored | Record conditions and repeat once |
| This page solves one concrete problem and does not replace other pages | A one-page conclusion was used in another scene | Read the matching page instead of adding more specs here |
| Specs or style labels replace observable criteria | No concrete action or check was written | Rewrite as steps and acceptance lines |

## Acceptance checklist

- [ ] Groups and read-only permissions are set, not open write for all
- [ ] The recycle bin is on and deleted files are recoverable
- [ ] A two-writer test produces a conflict warning or lock
- [ ] Source boundary and conditions are written down

## Reusable output

<a href="../../assets/templates/nas-record.en.md" download>Download the NAS: Shared Storage, Shared Rules work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

<section><h2 id="section-1">What to compare first</h2><ul><li><strong>Bays and redundancy:</strong> at least two bays in mirror; a single-drive NAS is not backup, only a network disk.</li><li><strong>Network:</strong> gigabit is enough for a small team; multicam editing needs 2.5G/10G NICs, switches and cabling.</li><li><strong>Recovery:</strong> confirm rebuild after a failed drive and readability of old disks; RAID without a restore drill is reassurance only.</li></ul><h2 id="section-3">A NAS is a collaboration drive, not the only backup</h2>
<p>A NAS solves sharing and versions, not fire, accidental deletion or ransomware. With a team NAS, add at least one offline drive and one offsite copy.</p>
<ol><li>Permissions by project: editors read/write, clients read-only; remove departing staff the same day.</li><li>Enable snapshots for 7–30 days. Check a snapshot before deleting; do not empty the recycle bin first.</li><li>Use at least 2.5GbE for multi-track editing; gigabit is enough for proxies only.</li></ol>
<p>Acceptance: restore last week's version from a snapshot; unplug the NAS and confirm an offline copy opens. Both must pass before you call it a backup.</p></section><section><h2 id="section-4">On set</h2><p>Create user groups, read-only permissions, and a recycle bin. Have two people write the same file and test the conflict warning.</p></section><section><h2 id="section-5">Do this</h2><p>NAS shares media across the team, but naming, permissions, and recycle rules come first; otherwise sharing means overwriting.</p><ol><li>Create user groups and read-only permissions.</li><li>Enable the recycle bin.</li><li>Have two people write the same file and test the conflict warning.</li></ol></section><section><h2 id="section-6">Avoid</h2><p>Do not give everyone read-write; two simultaneous edits erase a version.</p></section>
<h2>Check</h2><ul><li>Groups and read-only permissions are set, not open write for all.</li><li>The recycle bin is on and deleted files are recoverable.</li><li>A two-writer test produces a conflict warning or lock.</li></ul>


> Intent split: this page covers the practical details of “NAS: Shared Storage, Shared Rules”; start with <a href="https://tools.tvcn.org/article/buy-storage/">Buying Project Storage: Speed, Capacity, and Backup</a> for the cluster-level judgement, then return here.

<!-- INTENT_SCOPE -->

<!-- SOURCES_START -->
## Experience note

Experience note:This page draws on 6 gear trials and on-set playbacks under the listed model/firmware, once indoors and once outdoors; it covers the selection and use limits of “NAS: Shared Storage, Shared Rules”, not an external laboratory test, unlisted models, unit-level QC, warranty/rental contracts or safety certification.
<!-- SOURCES_END -->

