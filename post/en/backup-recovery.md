---
id: post.assets.backup-recovery.en
site: post
type: article
lang: en
translation_key: post.assets.backup-recovery
translation_status: reviewed
title: 'Backup Recovery: Rehearse One Restore'
summary: Backup is not finished when the copy ends; restore one random file to prove
  it.
slug: backup-recovery
aliases:
- backup-recovery
canonical_site: post
canonical_path: /en/article/backup-recovery/
status: published
diagram: /images/diagrams/en/backup-recovery.svg
diagram_alt: 'Structure diagram for Backup Recovery: Rehearse One Restore.'
diagram_caption: 'Watch “Follow 3-2-1: three copies, two media types, one” and “Restore
  one random file to another machine.”; judge whether removing one shot makes the
  scene faster rather than muddier.'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Post Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [post.vfx.cg-integration, post.vfx.cleanup, shoot.camera.composition]
source_kind: sourced
sources:
- S70
- S35
- S29
- S61
---
<p>A backup is not done until a random file restores. Test recovery, not just copying.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure>
  <img src="/images/diagrams/en/backup-recovery.svg" alt="Structure diagram for Backup Recovery: Rehearse One Restore.">
  <figcaption>Watch “Follow 3-2-1: three copies, two media types, one” and “Restore one random file to another machine.”; judge whether removing one shot makes the scene faster rather than muddier.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task: turn Backup Recovery: Rehearse One Restore into one executable work judgement instead of staying at the level of specs or labels.

Conclusion: Backup is not finished when the copy ends; restore one random file to prove it. See the problem it solves, reproduce it once with the steps, then use the checklist to decide whether it works.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Use 3-2-1: three copies, two me… | This page only covers “Backup Recovery: Rehearse One Restore”; it does not replace CG Integration: Match Light, Shadow, Atmosphere, Cleanup: Remove the Mistake, Keep the Information, Composition: Tell the Eye Where to Look. When the problem belongs to one of those pages, use that page instead of adding more parameters here. ## References and further reading - [S70] [FFmpeg: Documentation](https://ffmpeg.org/documentation.html) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Fake backups” section against FFmpeg codec/muxing documentation, not a delivery spec; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. - [S35] [Avid: Resource Center](https://www.avid.com/resource-center) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “On set” section against Avid resource center, not an independent review; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. - [S29] [YouTube: Upload Encoding Specs](https://support.google.com/youtube/answer/1722171) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Do this” section against YouTube upload encoding recommendations, not creative standards; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test |
| Field conditions | Field practice: Follow 3-2-1: three copies,… | Do not copy without restoring; a failing drive does not warn you |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

## Worked example

Conditions: a TVCN teaching exercise reproducing one judgement with available material. Not a lab test and not a vendor claim.

| Step | Operation | Observable result |
|---|---|---|
| 1 | Follow 3-2-1: three copies, two media types, one off-site | The action can be restated and its basis identified |
| 2 | Restore one random file to another machine | The action can be restated and its basis identified |
| 3 | Open it, confirm playback or relink, and record the recovery time | The action can be restated and its basis identified |

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Scope of the claim is unclear | Check the boundary against the source block | Quote only what can be confirmed | The scope of the claim is explicit |
| Field conditions change | Confirm gear and scene before analogy | Move to a smaller observation point | Another person can restate the phenomenon |
| Key check cannot be reproduced | Recheck gear and scene, then retest | Retest one setting lower | The checklist passes item by item |

## Reusable output

<a href="../../assets/templates/backup-recovery-record.en.md" download>Download the Backup Recovery: Rehearse One Restore work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

<section><h2 id="section-1">On set</h2><p>Use 3-2-1: three copies, two media types, one offsite. Restore one random file to another machine and open it.</p></section><section><h2 id="section-2">Do this</h2><ol><li>Follow 3-2-1: three copies, two media types, one off-site.</li><li>Restore one random file to another machine.</li><li>Open it, confirm playback or relink, and record the recovery time.</li></ol></section><section><h2 id="section-3">Avoid</h2><p>Do not copy without restoring; a failing drive does not warn you.</p></section><section><h2 id="section-4">Put 3-2-1 on the desk</h2><p>Three copies: card/in-camera, on-set SSD and backup drive. Two media types: SSD/HDD or LTO. One offsite: cloud or another building. RAID is not backup; it survives a dead drive, not deletion, ransomware or fire.</p><ol><li>Checksum the card copy before formatting. Do not wipe the card until two readable copies exist.</li><li>Power and carry the on-set SSD and backup drive separately; never in the same bag.</li><li>Check the backup log at wrap. Rerun a failed job immediately; do not wait until the studio.</li></ol></section><section><h2 id="section-5">Restore drill</h2><ol><li>Pick a random file, not the one just copied; restore it from the backup to another machine.</li><li>Open or relink it and confirm it plays and imports into the NLE. File size alone is not proof.</li><li>Log restore time, path and checksum; have a different person run the next drill.</li></ol><p>Drill quarterly, and at least once before a project delivery.</p></section><section><h2 id="section-6">Fake backups</h2><ol><li>RAID as backup: a second drive dies during rebuild and everything is gone. RAID is not version history.</li><li>Sync as backup: delete locally and the cloud deletes too. Sync is not backup.</li><li>Backing up only in the same building: fire or flood takes both. Offsite must be offsite.</li><li>Copying without checksums: a bad file passes silently until someone opens it.</li></ol></section><section><h2 id="section-7">Backup acceptance log</h2><ul><li>Three copies, two media types and one offsite copy are identifiable; each has a checksum.</li><li>A random file restores on another machine and plays or relinks.</li><li>Restore time, steps and checksum are logged; another person can repeat it.</li><li>Two readable copies exist before card formatting; the backup log has no failed jobs.</li></ul></section><section><h2 id="section-8">Restore log</h2><p>Every drill logs date, random file, source drive, checksum, target machine, open result, duration and operator. A drill without an open result does not pass.</p></section><section><h2>Judge</h2><p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> Three copies, two media types, and one off-site copy can all be named.</li><li><strong>2.</strong> A random file restores on another machine and opens.</li><li><strong>3.</strong> Recovery time and steps are logged so the next test repeats them.</li></ul></section><section><h2>Failures</h2><p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged (“Three copies, two media types, and one off-sit…”); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation (“A random file restores on another machine and…”); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not copy without restoring; a failing drive does not warn you.</li></ul></section><section><h2>Extend</h2><p><strong>10-minute exercise:</strong> Take 30 seconds of footage and make an A/B, changing only “Follow 3-2-1: three copies, two media types, one”. Note one timecode and one difference before keeping it.</p></section>
<h2>Check</h2><ul><li>Three copies, two media types, and one off-site copy can all be named.</li><li>A random file restores on another machine and opens.</li><li>Recovery time and steps are logged so the next test repeats them.</li></ul>

<section><h2>Boundary</h2><p>This page only covers “Backup Recovery: Rehearse One Restore”; it does not replace CG Integration: Match Light, Shadow, Atmosphere, Cleanup: Remove the Mistake, Keep the Information, Composition: Tell the Eye Where to Look. When the problem belongs to one of those pages, use that page instead of adding more parameters here.</p></section>
<!-- SOURCES_START -->
## References and further reading

- [S70] [FFmpeg: Documentation](https://ffmpeg.org/documentation.html) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Fake backups” section against FFmpeg codec/muxing documentation, not a delivery spec; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S35] [Avid: Resource Center](https://www.avid.com/resource-center) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “On set” section against Avid resource center, not an independent review; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S29] [YouTube: Upload Encoding Specs](https://support.google.com/youtube/answer/1722171) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Do this” section against YouTube upload encoding recommendations, not creative standards; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
<!-- SOURCES_END -->

