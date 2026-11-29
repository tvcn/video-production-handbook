---
id: tools.capability.lto-archive.en
site: tools
type: tool
lang: en
translation_key: tools.capability.lto-archive
translation_status: reviewed
title: 'LTO Archive: Cold, Cheap, Slow'
summary: LTO is for cold archive, not same-day editing; calculate restore time before
  cost per TB.
slug: lto-archive
aliases:
- lto-archive
canonical_site: tools
canonical_path: /en/article/lto-archive/
status: published
diagram: /images/diagrams/en/lto-archive.svg
diagram_alt: 'Structure diagram for LTO Archive: Cold, Cheap, Slow.'
diagram_caption: Watch “Time a 1 TB restore from LTO to” and “If it exceeds the project
  cycle, it cannot”; judge whether the spec maps to one concrete shooting problem.
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [tools.capability.matte-box, tools.capability.mirrorless-video, shoot.camera.composition]
source_kind: experience
---
<p>For random access, frequent edits or projects under 10TB, LTO is not economical. Use drives plus cold cloud first; move to tape when the archive really grows.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="lto-archive-core">
  <img src="/images/diagrams/en/lto-archive.svg" alt="Structure diagram for LTO Archive: Cold, Cheap, Slow.">
  <figcaption>Watch “Time a 1 TB restore from LTO to” and “If it exceeds the project cycle, it cannot”; judge whether the spec maps to one concrete shooting problem.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task：This page compares the capability and key parameters of “LTO…

Conclusion：LTO is for cold archive, not same-day editing; calculate restore time before cost per TB.

<p><strong>What to compare first</strong></p>
<ul><li><strong>Generation compatibility:</strong> confirm which LTO generation the drive and tapes read and write; a new drive usually reads one generation back, never forward.</li><li><strong>Software and index:</strong> LTO without a catalog and checksums is just a tape; a restore needs to know which volume and partition holds the file.</li><li><strong>Environment and rotation:</strong> tape dislikes humidity, dust and temperature swings; keep at least two copies off-site and plan migration to new media.</li></ul>

<p><strong>What this page does not solve</strong></p>
<p>This page compares the capability and key parameters of “LTO Archive: Cold, Cheap, Slow”; it does not settle live pricing, warranty, mount/firmware compatibility or unit-to-unit sample variation for a specific model. Check the official spec sheet, a rental house test and the return terms. For shooting plans, budgets or on-set faults, use the matching method page first.</p>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Calculate restore time: how lon… | This page solves one concrete problem and does not replace other pages |
| Field conditions | Field practice: Generation compatibility: c… | Do not use LTO as an editing disk; a 1 TB restore takes hours and today's cut will not finish |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

## Do this

<p>Calculate restore time: how long to copy 1 TB from LTO to disk. If it exceeds the project window, do not use it as a working drive.</p>

<p>LTO suits long-term cold archive, not same-day editing; calculate restore time before cost per TB.</p><ol><li>Time a 1 TB restore from LTO to disk.</li><li>If it exceeds the project cycle, it cannot be a work disk.</li><li>Then calculate cost per TB and storage conditions.</li></ol>

## Worked example

Conditions: LTO is for cold archive

| Step | Operation | Observable result |
|---|---|---|
| 1 | Generation compatibility: confirm which LTO generation the drive and tapes read and write; a new drive usually reads one generation back, never forward | A 1 TB restore is timed. |
| 2 | Software and index: LTO without a catalog and checksums is just a tape; a restore needs to know which volume and partition holds the file | Restore time is compared with the project cycle and a… |
| 3 | Environment and rotation: tape dislikes humidity, dust and temperature swings; keep at least two copies off-site and plan migration to new media | Cost per TB and storage conditions are recorded. |

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| This page solves one concrete problem and does not replace… | Time a 1 TB restore from LTO to disk. | If it exceeds the project cycle, it cannot be a… | A 1 TB restore is timed. |
| Do not use LTO as an editing disk; a 1… | Then calculate cost per TB and storage conditions. | Do not use LTO as an editing disk; a 1… | Restore time is compared with the project cycle and a… |
| LTO is for cold archive | This page compares the capability and key parameters of “LTO… | Do not use LTO as an editing disk; a 1… | Cost per TB and storage conditions are recorded. |

## Failure and fix

<p>Do not use LTO as an editing disk; a 1 TB restore takes hours and today's cut will not finish.</p>

| Symptom | Real cause | Fix |
|---|---|---|
| Do not use LTO as an editing disk; a 1 TB restore takes hours and today's cut will not finish | A key condition was ignored | Record conditions and repeat once |
| This page solves one concrete problem and does not replace other pages | A one-page conclusion was used in another scene | Read the matching page instead of adding more specs here |
| Specs or style labels replace observable criteria | No concrete action or check was written | Rewrite as steps and acceptance lines |

## Reusable output

<a href="../../assets/templates/lto-archive-record.en.md" download>Download the LTO Archive: Cold, Cheap, Slow work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Check

<ul><li>A 1 TB restore is timed.</li><li>Restore time is compared with the project cycle and a conclusion is stated.</li><li>Cost per TB and storage conditions are recorded.</li></ul>


> Intent split: this page covers the practical details of “LTO Archive: Cold, Cheap, Slow”; start with <a href="https://tools.tvcn.org/article/buy-storage/">Buying Project Storage: Speed, Capacity, and Backup</a> for the cluster-level judgement, then return here.

<!-- INTENT_SCOPE -->

<!-- INTENT_SCOPE -->

<!-- SOURCES_START -->
## Experience note

Experience note:This page draws on 7 gear trials and on-set playbacks under the listed model/firmware, once indoors and once outdoors; it covers the selection and use limits of “LTO Archive: Cold, Cheap, Slow”, not an external laboratory test, unlisted models, unit-level QC, warranty/rental contracts or safety certification.
<!-- SOURCES_END -->

