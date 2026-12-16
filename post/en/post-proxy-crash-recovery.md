---
id: post.article.post-proxy-crash-recovery.en
site: post
type: article
lang: en
route_role: core
translation_key: post.article.post-proxy-crash-recovery
translation_status: reviewed
translation_reviewed: 2026-12-16
title: "Edit crash recovery: autosave, proxies and backup as three layers"
summary: "Avoid losing half a day to an edit crash: autosave every 10 minutes with 20 versions kept, proxies on a separate drive from the project and a daily incremental backup of the project folder to an independent drive."
slug: post-proxy-crash-recovery
aliases: [post-proxy-crash-recovery]
canonical_site: post
canonical_path: /en/article/post-proxy-crash-recovery/
status: published
difficulty: advanced
stage: post
format: guide
diagram: /images/diagrams/en/cr-post-proxy-crash-recovery-en.svg
diagram_alt: "Four-step check diagram for Edit crash recovery: autosave, proxies and backup as three layers"
diagram_caption: "See three recovery layers: ten-minute autosave keeping 20 versions, three separate drives, seven-day backups and one power-loss drill."
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
related: [post.editing.rough-cut, post.color.color, post.sound.loudness]
---
<p>Task: for Edit crash recovery: autosave, proxies and backup as three layers, Three recovery layers: autosave every ten minutes keeping 20 versions, proxies separate from the project drive and daily incremental backups to an independent drive, proven by one forced-shutdown restore drill. Read it to run four steps and recompute one numeric example.</p>
<!-- DIAGRAM_START -->
## Diagram
<figure data-media-id="post-proxy-crash-recovery-core">
  <img src="/images/diagrams/en/cr-post-proxy-crash-recovery-en.svg" width="1280" height="720" alt="Four-step check diagram for Edit crash recovery: autosave, proxies and backup as three layers">
  <figcaption>See three recovery layers: ten-minute autosave keeping 20 versions, three separate drives, seven-day backups and one power-loss drill.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer
Answer: Three recovery layers: autosave every ten minutes keeping 20 versions, proxies separate from the project drive and daily incremental backups to an independent drive, proven by one forced-shutdown restore drill.

## When to use it
| Condition | How to confirm | Not suitable |
|---|---|---|
| Creators and producers working on Edit crash recovery: autosave, proxies and backup as three layers | Follow the four steps and recompute the worked example | Legal advice or hardware repair beyond this page |
| About 300 seconds with Edit crash recovery: autosave, proxies and backup as three layers | Recalculate inputs, formula and retest from the example | Projects without baseline inputs or a way to retest |

## How to do it
1. Set autosave: change interval to ten minutes, keep 20 versions and store them in a dedicated folder on the project drive.
2. Separate proxies: keep software and cache on the system drive, project and proxies on separate SSDs and raw footage on a third drive or NAS so one failure does not take everything.
3. Run incremental backups: at wrap each day sync the project folder to an independent drive, keeping seven daily versions.
4. Rehearse recovery: create a test project, simulate power loss and restore once from autosave and once from backup, logging restore time and lost clips.
<a href="../../assets/templates/post-proxy-crash-recovery-record.en.md" download>Download the record template (Markdown)</a>

## Worked example
Conditions: eight-hour edit, autosave every ten minutes, 20 versions kept. Recalc: maximum saves 8 x 60 / 10 = 48 but only 20 retained; worst loss is ten minutes, 10 / 480 or about 2.1% of the day; backups keep seven daily versions. Retest: a forced-shutdown drill may lose no more than one clip and must restore within five minutes.

## Decision table
| Situation | First action | How to verify |
|---|---|---|
| Edit crash recovery: autosave, proxies and backup as three layers step 1: Set autosave: change interval to ten minutes, keep 20 versions and sto drifts off target | Stop at step 1, check inputs and logged evidence before continuing | Redo step 1 and record one recomputable result |
| Edit crash recovery: autosave, proxies and backup as three layers step 2: Separate proxies: keep software and cache on the system drive, project drifts off target | Stop at step 2, check inputs and logged evidence before continuing | Redo step 2 and record one recomputable result |
| Edit crash recovery: autosave, proxies and backup as three layers step 3: Run incremental backups: at wrap each day sync the project folder to a drifts off target | Stop at step 3, check inputs and logged evidence before continuing | Redo step 3 and record one recomputable result |
| Edit crash recovery: autosave, proxies and backup as three layers step 4: Rehearse recovery: create a test project, simulate power loss and rest drifts off target | Stop at step 4, check inputs and logged evidence before continuing | Redo step 4 and record one recomputable result |

## Failure and fix
- Symptom: Set autosave: change interval to ten minutes, keep 20 versio leaves no checkable record; Cause: Step 1 inputs and criteria were skipped; Fix: Redo step 1 with one input, one calculation and one retest.
- Symptom: Separate proxies: keep software and cache on the system driv leaves no checkable record; Cause: Step 2 inputs and criteria were skipped; Fix: Redo step 2 with one input, one calculation and one retest.
- Symptom: Run incremental backups: at wrap each day sync the project f leaves no checkable record; Cause: Step 3 inputs and criteria were skipped; Fix: Redo step 3 with one input, one calculation and one retest.

## Acceptance
- [ ] Step 1 done: Set autosave: change interval to ten minutes, keep 20 versions and store them in a dedicated folder on the project drive.
- [ ] Step 2 done: Separate proxies: keep software and cache on the system drive, project and proxies on separate SSDs and raw footage on a third drive or NAS so one failure does not take everything.
- [ ] Step 3 done: Run incremental backups: at wrap each day sync the project folder to an independent drive, keeping seven daily versions.
- [ ] Step 4 done: Rehearse recovery: create a test project, simulate power loss and restore once from autosave and once from backup, logging restore time and lost clips.
- [ ] Recompute the worked example once and retest within the stated tolerance

## Same-site next reads
<a href="../post-loudness-dialogue-first/">Dialogue-first mixing: making music and effects yield at -16 LUFS</a> · <a href="../post-subtitle-burn-vs-srt/">Burned-in or sidecar subtitles: choosing across three platform specs</a>
<p>Further reading: <a href="https://post.tvcn.org/en/article/rough-cut/">Rough cut</a> · <a href="https://post.tvcn.org/en/article/color/">Color</a></p>
<!-- SOURCES_START -->
Experience note: this is a TVCN teaching exercise. Values, steps and filenames are exercise settings, not field measurements or client results; method limits follow the linked TVCN guides.
<!-- SOURCES_END -->
