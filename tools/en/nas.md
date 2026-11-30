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
diagram_alt: 'Structure diagram for NAS: Shared Storage, Shared Rules.'
diagram_caption: 'Watch "whether two writers to one file conflict" and "whether an offline copy opens with the NAS unplugged"; judge whether this NAS can carry team sharing.'
difficulty: beginner
stage: deep-guide
depth: deep
deep_minutes: 5
format: deep-guide
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [tools.tutorial.nd-calculate, tools.calculator.nd-calculator, shoot.camera.composition]
source_kind: experience
---
<p>For one person and one project, power and management cost exceed a direct SSD. Do not buy complex storage early for a "team" feeling. This page splits "is sharing safe" into three checkable things: permissions, conflicts and backup.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="nas-core">
  <img src="/images/diagrams/en/nas.svg" alt="Structure diagram for NAS: Shared Storage, Shared Rules.">
  <figcaption>Watch "whether two writers to one file conflict" and "whether an offline copy opens with the NAS unplugged"; judge whether this NAS can carry team sharing.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<!-- DEEP_DIVE_START -->

## Start with the answer

Task: create user groups and read-only permissions, enable the recycle bin and snapshots, have two people write the same file to test conflict, then unplug the NAS to confirm an offline copy.

Conclusion: NAS shares media, but naming, permissions and trash rules come first — otherwise sharing means overwriting. NAS solves sharing and versions, not backup: fire, accidental deletion and ransomware will take every copy on it. Add at least one offline drive and one offsite copy, and restore a version from a snapshot before calling it a backup.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Permissions and naming rules | User groups by project: editors read/write, clients read-only; remove departing staff the same day | Everyone read-write; two simultaneous edits erase the version |
| Recycle bin and snapshots | Recycle bin on, snapshots kept 7–30 days | Emptying the bin or deleting without checking a snapshot loses the file |
| Bays, redundancy and network | At least two bays in mirror; multitrack editing needs 2.5GbE or faster | A single-drive NAS is not backup; gigabit suits proxies only |
| Source boundary | Experience note at the end | No pricing, firmware compatibility or unit-level QC here |

## Do this

In order, leaving a checkable record at each step:

1. Create user groups by project: editors read/write, clients read-only; remove departing staff the same day.
2. Enable the recycle bin and snapshots (7–30 days); check a snapshot before deleting; never empty the bin directly.
3. Have two people write the same file at once and see whether a conflict warning or lock appears.
4. Restore a version from last week from a snapshot; unplug the NAS and confirm an offline copy still opens.

## Worked example

Conditions: a TVCN composite drill, not a client case or lab test; a three-person project team.

| Step | Operation | Observable result |
|---|---|---|
| 1 | Create user groups, editors read/write, clients read-only | A permission table is visible; not everyone can write |
| 2 | Enable the bin, delete a file and recover it | The deleted file is restored from the bin |
| 3 | Have two people write the same file | A conflict warning or lock appears; no silent overwrite |
| 4 | Restore last week's version from a snapshot | The old version opens with correct content |
| 5 | Unplug the NAS and open the offline copy | Media on the offline drive is readable without the NAS |

Final decision: pass all five and the NAS serves as a collaboration drive with independent backup; fail any one and fix it before the whole team goes live.

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Two people edit one file and overwrite each other's changes | Set permissions by role; give write access only to those who need it | Switch to a tool with file locking | A two-writer test produces a conflict warning, not a silent overwrite |
| A deleted file cannot be recovered | Enable the bin and 7–30 day snapshots; check a snapshot before deleting | Restore from the offline copy | A deleted file is recoverable from the bin or a snapshot |
| Multicam editing stutters on the NAS | Use 2.5G/10G NICs, switches and cabling | Keep only proxies on gigabit and originals locally | The same multitrack timeline plays back without stuttering |
| There is one NAS and no independent backup | Add an offline drive and an offsite copy | At least mirror two bays | An offline copy opens with the NAS unplugged |

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| Two people edited one file and one set of changes vanished | Everyone had write access with no permission or conflict mechanism | Remove unnecessary write access by role and enable conflict warnings or locking |
| A file was deleted and even the bin is empty | Snapshots were off, or the bin was emptied directly | Enable 7–30 day snapshots and check them before deleting |
| A drive failed and RAID did not rebuild | No rebuild drill was ever done; RAID was treated as backup | Practise failed-drive rebuilds regularly and keep an offline copy |
| Unplugging the NAS took all the media offline | The collaboration drive was the only storage | Add an offline drive and an offsite copy, then verify it opens unplugged |

## Why a NAS is not a backup

Sharing and backup are two different jobs. A NAS lets many people access the same file and keep versions, but fire, accidental deletion and ransomware will take every copy on it at once — including the mirror in RAID. Backup means another copy in another place: a powered-off offline drive, an offsite copy, and snapshots that can actually be restored. The test is blunt: unplug the NAS and can you still open the media? If yes, you have a backup; if not, you have put all your eggs in a more expensive basket.

## When not to use a NAS

For one person, one project and a modest amount of media, a NAS costs more in power, management and maintenance than a directly attached SSD. Copy a drive or use a cloud link when someone needs the media. One test: is the time saved by team collaboration worth more than the time spent setting up the NAS, managing permissions and doing backups? If not, keep the flow simple with an SSD.

## Check

- [ ] User groups and read-only permissions are set, not open write for all
- [ ] The recycle bin is on and deleted files are recoverable
- [ ] A two-writer test produces a conflict warning or lock
- [ ] A random version from last week restores from a snapshot
- [ ] An offline copy opens with the NAS unplugged

## Reusable output

<a href="../../assets/templates/nas-record.en.md" download>Download the NAS: Shared Storage, Shared Rules work record (Markdown)</a>

The template has a permission sheet, conflict and restore logs, failure attribution and an acceptance column. Record only observable facts, not spec labels.

## Limits

- This page draws on anonymous composite gear trials and on-set playbacks, not a lab test, and does not match any single model.
- No pricing, warranty, firmware compatibility or unit-level QC; check official specs, rental-house tests and return terms.
- Permissions, recovery and backup are three independent judgements; each has its own test here and one conclusion is not transferred to another.
- Team size and network conditions shift the thresholds; acceptance is always on the target project's real collaboration and restore drill.

> Intent split: this page covers the practical details of "NAS: Shared Storage, Shared Rules"; start with <a href="https://tools.tvcn.org/article/buy-storage/">Buying Project Storage: Speed, Capacity, and Backup</a> for the cluster-level judgement, then return here.

<!-- INTENT_SCOPE -->

<!-- SOURCES_START -->
## Experience note

Experience note: this page draws on anonymous composite gear trials and on-set playbacks under the listed NAS configuration, user groups and one restore drill; it covers the selection and use limits of "NAS: Shared Storage, Shared Rules", not an external laboratory test, unlisted models, unit-level QC, warranty/rental contracts or safety certification. The 7–30 days and 2.5GbE figures are example criteria, not measurements.
<!-- SOURCES_END -->
