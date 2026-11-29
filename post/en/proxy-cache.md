---
id: post.assets.proxy-cache.en
site: post
type: article
lang: en
translation_key: post.assets.proxy-cache
translation_status: reviewed
title: 'Proxy and Cache: Do Not Fill the Drive First'
summary: Keep proxies and cache on a separate drive; a full edit drive drops frames.
slug: proxy-cache
aliases:
- proxy-cache
canonical_site: post
canonical_path: /en/article/proxy-cache/
status: published
diagram: /images/diagrams/en/proxy-cache.svg
diagram_alt: 'Structure diagram for Proxy and Cache: Do Not Fill the Drive.'
diagram_caption: Watch “Put proxies and cache on a second SSD.” and “Keep twenty percent
  free on the system drive”; judge whether removing one shot makes the scene faster
  rather than muddier.
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Post Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [post.editing.proxy-workflow, post.delivery.qc, shoot.camera.composition]
source_kind: sourced
sources:
- S70
- S35
- S29
- S60
---
<p>A proxy is a low-resolution copy for editing; a cache is a preview file generated for playback. Deleting cache does not lose media; deleting proxies takes the timeline offline. Keep them in separate folders.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure>
  <img src="/images/diagrams/en/proxy-cache.svg" alt="Structure diagram for Proxy and Cache: Do Not Fill the Drive.">
  <figcaption>Watch “Put proxies and cache on a second SSD.” and “Keep twenty percent free on the system drive”; judge whether removing one shot makes the scene faster rather than muddier.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task: turn Proxy and Cache: Do Not Fill the Drive First into one executable work judgement instead of staying at the level of specs or labels.

Conclusion: Keep proxies and cache on a separate drive; a full edit drive drops frames. See the problem it solves, reproduce it once with the steps, then use the checklist to decide whether it works.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Put proxies and cache on a seco… | Do not let a cleaner app delete “media cache” in one click. It may sweep proxies and originals. Confirm the path before deleting |
| Field conditions | Field practice: Put proxies and cache on a… | Do not delete originals for space; cache can be rebuilt, media cannot |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

## Worked example

Conditions: a TVCN teaching exercise reproducing one judgement with available material. Not a lab test and not a vendor claim.

| Step | Operation | Observable result |
|---|---|---|
| 1 | Put proxies and cache on a second SSD | The action can be restated and its basis identified |
| 2 | Keep twenty percent free on the system drive and never let the edit drive go red | The action can be restated and its basis identified |
| 3 | When space runs out, clear cache first; never delete originals | The action can be restated and its basis identified |

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Scope of the claim is unclear | Check the boundary against the source block | Quote only what can be confirmed | The scope of the claim is explicit |
| Field conditions change | Confirm gear and scene before analogy | Move to a smaller observation point | Another person can restate the phenomenon |
| Key check cannot be reproduced | Recheck gear and scene, then retest | Retest one setting lower | The checklist passes item by item |

## Reusable output

<a href="../../assets/templates/proxy-cache-record.en.md" download>Download the Proxy and Cache: Do Not Fill the Drive First work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

<section><h2 id="section-1">Proxies and cache are different things</h2><p>Put proxies in a Proxy folder and cache in the software's cache directory; clean cache only.</p><h2 id="section-2">Limits</h2><p>Do not let a cleaner app delete “media cache” in one click. It may sweep proxies and originals. Confirm the path before deleting.</p></section><section><h2 id="section-3">On set</h2><p>Put proxies and cache on a second SSD and keep 20 percent free on the system drive. When the edit drive fills, clear cache, not originals.</p></section><section><h2 id="section-4">Do this</h2><p>Proxies and cache belong on a separate drive; a full edit drive drops frames.</p><ol><li>Put proxies and cache on a second SSD.</li><li>Keep twenty percent free on the system drive and never let the edit drive go red.</li><li>When space runs out, clear cache first; never delete originals.</li></ol></section><section><h2 id="section-5">Avoid</h2><p>Do not delete originals for space; cache can be rebuilt, media cannot.</p></section><section><h2>Judge</h2><p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> Proxies and cache sit on the second drive and the edit drive still has free space.</li><li><strong>2.</strong> The system drive keeps at least twenty percent free with no red warning.</li><li><strong>3.</strong> After clearing cache, the project rebuilds and every original remains.</li></ul></section><section><h2>Failures</h2><p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged (“Proxies and cache sit on the second drive and…”); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation (“The system drive keeps at least twenty percent…”); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not delete originals for space; cache can be rebuilt, media cannot.</li></ul></section><section><h2>Extend</h2><p><strong>10-minute exercise:</strong> Take 30 seconds of footage and make an A/B, changing only “Put proxies and cache on a second SSD.”. Note one timecode and one difference before keeping it.</p></section>
<h2>Check</h2><ul><li>Proxies and cache sit on the second drive and the edit drive still has free space.</li><li>The system drive keeps at least twenty percent free with no red warning.</li><li>After clearing cache, the project rebuilds and every original remains.</li></ul>

<!-- SOURCES_START -->
## References and further reading

- [S70] [FFmpeg: Documentation](https://ffmpeg.org/documentation.html) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Proxies and cache are different things” section against FFmpeg codec/muxing documentation, not a delivery spec; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S35] [Avid: Resource Center](https://www.avid.com/resource-center) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Limits” section against Avid resource center, not an independent review; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S29] [YouTube: Upload Encoding Specs](https://support.google.com/youtube/answer/1722171) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “On set” section against YouTube upload encoding recommendations, not creative standards; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
<!-- SOURCES_END -->

