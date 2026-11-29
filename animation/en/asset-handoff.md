---
id: animation.pipeline.asset-handoff.en
site: animation
type: article
lang: en
translation_key: animation.pipeline.asset-handoff
translation_status: reviewed
title: 'Asset Handoff: Names, Versions, Cache'
summary: Handoff states names, versions, cache, and dependencies. Miss one and the
  next person rebuilds.
slug: asset-handoff
aliases:
- asset-handoff
canonical_site: animation
canonical_path: /en/article/asset-handoff/
status: published
diagram: /images/diagrams/en/asset-handoff.svg
diagram_alt: 'Structure diagram for Asset Handoff: Names, Versions, Cache.'
diagram_caption: Watch “Name assets project_asset_version.” and “Deliver to a shared
  drive with a dependency”; judge whether the speed split between foreground, midground
  and background reads in one move.
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Animation Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [animation.3d.blockout, animation.deep.deep-2d-layer-depth, formats.documentary.documentary-template]
source_kind: sourced
sources:
- S62
- S63
- S59
- S63
---
<p>A handoff must open on someone else&#x27;s machine without you: relative texture paths, versioned caches, filenames with scene and date. Never use “final final” as a version.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure>
  <img src="/images/diagrams/en/asset-handoff.svg" alt="Structure diagram for Asset Handoff: Names, Versions, Cache.">
  <figcaption>Watch “Name assets project_asset_version.” and “Deliver to a shared drive with a dependency”; judge whether the speed split between foreground, midground and background reads in one move.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task: turn Asset Handoff: Names, Versions, Cache into one executable work judgement instead of staying at the level of specs or labels.

Conclusion: Handoff states names, versions, cache, and dependencies. Miss one and the next person rebuilds. See the problem it solves, reproduce it once with the steps, then use the checklist to decide whether it works.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Name assets project_asset_versi… | A handoff is not zipping the entire project. Deliver only assets and caches for the current shot; archive old versions, or the package becomes too big to touch |
| Field conditions | Field practice: Name assets project_asset_v… | Do not leave assets on a personal desktop; the next person cannot find them |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

## Worked example

Conditions: a TVCN teaching exercise reproducing one judgement with available material. Not a lab test and not a vendor claim.

| Step | Operation | Observable result |
|---|---|---|
| 1 | Name assets project_asset_version | The action can be restated and its basis identified |
| 2 | Deliver to a shared drive with a dependency list and cache path | The action can be restated and its basis identified |
| 3 | Have the next person open it once before taking over | The action can be restated and its basis identified |

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Scope of the claim is unclear | Check the boundary against the source block | Quote only what can be confirmed | The scope of the claim is explicit |
| Field conditions change | Confirm gear and scene before analogy | Move to a smaller observation point | Another person can restate the phenomenon |
| Key check cannot be reproduced | Recheck gear and scene, then retest | Retest one setting lower | The checklist passes item by item |

## Reusable output

<a href="../../assets/templates/asset-handoff-record.en.md" download>Download the Asset Handoff: Names, Versions, Cache work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

<section><h2 id="section-1">Names, versions and paths must open on their own</h2><p>A handoff must open on someone else's machine without you: relative texture paths, versioned caches, filenames with scene and date. Never use “final final” as a version.</p><p>Give each asset one line: who made it, what it is for, what it depends on, which version is current. The receiver should rebuild from the note without asking you.</p><h2 id="section-2">Limits</h2><p>A handoff is not zipping the entire project. Deliver only assets and caches for the current shot; archive old versions, or the package becomes too big to touch.</p></section><section><h2 id="section-3">On set</h2><p>Name assets project_asset_version and deliver to a shared drive with a dependency list and cache path. The next person runs it once before starting.</p></section><section><h2 id="section-4">Do this</h2><p>Asset handoff states naming, version, cache, and dependencies; miss one and the next person rebuilds.</p><ol><li>Name assets project_asset_version.</li><li>Deliver to a shared drive with a dependency list and cache path.</li><li>Have the next person open it once before taking over.</li></ol></section><section><h2 id="section-5">Avoid</h2><p>Do not leave assets on a personal desktop; the next person cannot find them.</p></section><section><h2>Judge</h2><p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> Asset names include project, asset, and version and sort cleanly.</li><li><strong>2.</strong> The shared drive holds a dependency list and cache path.</li><li><strong>3.</strong> The next person opens the asset from the list without asking the original artist.</li></ul></section><section><h2>Failures</h2><p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged (“Asset names include project, asset, and versio…”); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation (“The shared drive holds a dependency list and c…”); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not leave assets on a personal desktop; the next person cannot find them.</li></ul></section><section><h2>Extend</h2><p><strong>10-minute exercise:</strong> Draw three keys at 24 fps, change only “Deliver to a shared drive with a dependency”, and export two seconds. If the weight still does not read, add anticipation before adding blur.</p></section>
<h2>Check</h2><ul><li>Asset names include project, asset, and version and sort cleanly.</li><li>The shared drive holds a dependency list and cache path.</li><li>The next person opens the asset from the list without asking the original artist.</li></ul>

<!-- SOURCES_START -->
## References and further reading

- [S62] [Blender: Official Manual](https://docs.blender.org/manual/en/latest/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Names, versions and paths must open on their own” section against Blender manual, not an industry pipeline standard; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S63] [Toon Boom: Documentation](https://docs.toonboom.com/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Limits” section against Toon Boom documentation, not an industry pipeline standard; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S59] [Adobe: After Effects Guide](https://helpx.adobe.com/after-effects/user-guide.html) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “On set” section against official After Effects guide, not a verdict on compositing aesthetics; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
<!-- SOURCES_END -->

