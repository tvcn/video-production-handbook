---
id: post.delivery.platform-deliverables.en
site: post
type: article
lang: en
translation_key: post.delivery.platform-deliverables
translation_status: reviewed
title: 'Platform Deliverables: One Master, Many Safe Areas'
summary: One master everywhere is the most expensive shortcut. Keep one master, derive platform versions by frame, runtime, captions, loudness, and cover; every version traces back.
slug: platform-deliverables
aliases:
- platform-deliverables
canonical_site: post
canonical_path: /en/article/platform-deliverables/
status: published
diagram: /images/diagrams/en/platform-deliverables.svg
diagram_alt: Multi-platform delivery matrix diagram
diagram_caption: 'Diagram: one row per platform. Do not upload the master; derive and log each version.'
difficulty: intermediate
stage: handbook
format: workflow
authors:
- TVCN Post Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
sources:
- S28
- S29
- S13
test_context: 'Review setup: Windows 11 (RTX 3060) + macOS 14 (M1); re-run in DaVinci Resolve 20 and Premiere Pro 2025; results vary by machine.'
known_failures: 'Known failures: older-version timelines break; camera Logs need remapping; lost proxies require relinking.'
verified: 2026-11-22
related: [post.color.primary-correction, post.assets.project-structure, shoot.camera.composition]
source_kind: sourced
---
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="platform-deliverables-core">
  <img src="/images/diagrams/en/platform-deliverables.svg" alt="Multi-platform delivery matrix diagram">
  <figcaption>Diagram: one row per platform. Do not upload the master; derive and log each version.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task：Follow the order and keep a checkable record at each step

Conclusion：One master everywhere is the most expensive shortcut. Keep one master, derive platform versions by frame, runtime, captions, loudness, and cover; every version traces back.

<p><strong>Steps to run</strong></p>
1. One master; every platform version traces back
2. Each platform has frame, runtime, caption, and loudness specs
3. Vertical is recomposed, not center-cropped
4. All three caption types are played
5. Full QC per platform
6. Filename includes platform and version

Follow the order and keep a checkable record at each step. Stop at a failed step instead of covering it with a later explanation.

<p><strong>Lock the master before the platforms</strong></p>
<p>Keep one master: highest resolution, highest bitrate, no captions, no titles, no platform compression. Platform versions derive from it; never edit the master. Filenames carry project, date, version, status; no final/final2.</p><p>Write the platform list first: one primary, two distribution, one website/private. For each, write frame, runtime, bitrate, captions, cover, loudness. Without the list, the wrong frame is discovered on upload day.</p>

<p><strong>Frame and safe area: not one crop</strong></p>
<p>16:9 to 9:16 is not cropping the sides. Eyes, hands, product, and captions must be recomposed. Check each platform’s safe area, especially the top and bottom buttons in vertical. A key action at the edge of the wide is lost in vertical.</p><p>Shoot two compositions: landscape wide, vertical medium. Cropping in post saves only part; if the set did not leave room, post zooms and loses both quality and composition.</p>

<p><strong>Captions: burned, sidecar, open</strong></p>
<p>Burned-in captions are in the picture and cannot be turned off; sidecar captions may not display; open captions serve access and silent viewing. Test all three by playing, not by checking file existence.</p><p>Caption safe area, size, lines, and CPS follow the platform. Vertical captions must not cover the mouth; landscape captions stay inside 90%. Do not squeeze two-language small type; split versions.</p>

<p><strong>Loudness and QC: the platform compresses again</strong></p>
<p>Deliver to platform loudness; do not expect the platform to fix it. Dialogue-led work often sits at -16 LUFS; music and ads follow platform rules. Short drama and feed can be slightly hotter but not so hot that the platform compresses. Watch the upload end to end for black frames, freezes, audio drops, and caption drift.</p><p>One QC row per platform: file, frame, runtime, loudness, captions, cover, title, link. Ticks are not paperwork; they identify which version failed.</p>

<p><strong>Boundary</strong></p>
<p>This page only covers “Platform Deliverables: One Master, Many Safe Areas”; it does not replace Primary Correction: Exposure and White Balance, Project Structure: Folders Beat Software, Composition: Tell the Eye Where to Look. When the problem belongs to one of those pages, use that page instead of adding more parameters here.</p>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Confirm gear, scene and accepta… | This page only covers “Platform Deliverables: One Master, Many Safe Areas”; it does not replace Primary Correction: Exposure and White Balance, Project Structure: Folders Beat Software, Composition: Tell the Eye Where to Look. When the problem belongs to one of those pages, use that page instead of adding more parameters here. ## References and further reading - [S28] [Netflix: Partner Help](https://partnerhelp.netflixstudios.com/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Lock the master before the platforms” section against Netflix delivery help, not general platform rules; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. - [S29] [YouTube: Upload Encoding Specs](https://support.google.com/youtube/answer/1722171) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Frame and safe area: not one crop” section against YouTube upload encoding recommendations, not creative standards; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. - [S13] [DCI: Digital Cinema System Specification](https://www.dcimovies.com/dci-specification/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Captions: burned, sidecar, open” section against DCI digital-cinema specification, not streaming upload rules; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test |
| Field conditions | Field practice: One master; every platform version traces back | Conclusions may fail when conditions change |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

## Do this

One master; every platform version traces back

## Worked example

Reproduce once with this page's object: One master; every platform version traces back

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| This page only covers “Platform Deliverables: One Master, Many Safe Areas” | One master; every platform version traces back | Each platform has frame, runtime, caption, and loudness specs | One master; every platform version traces back. |
| This page only covers “Platform Deliverables: One Master, Many Safe Areas” | Vertical is recomposed, not center-cropped | A product ad was cut in 16:9 with the product at frame right | Each platform has frame, runtime, caption, and loudness specs. |
| One master everywhere is the most expensive shortcut. | Follow the order and keep a checkable record at each step | The fix is recomposition, not a product close-up sticker. | Vertical is recomposed, not center-cropped. |

## Failure and fix

<p>A product ad was cut in 16:9 with the product at frame right. The 9:16 center crop left half the product, and captions covered the hand. After upload, the first three seconds did not show what was sold and completion halved.</p><p>The fix is recomposition, not a product close-up sticker. Shoot a vertical medium on set so post has room; without it, a re-shoot is cheaper than patching.</p>

## Reusable output

<a href="../../assets/templates/platform-deliverables-record.en.md" download>Download the Platform Deliverables: One Master, Many Safe Areas work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Check

<p>Low: master plus two platform versions, ¥1,000–3,000. Mid: four platforms, captions, covers, QC, ¥3,000–10,000. High: eight-plus platforms, bilingual, multiple versions, HDR/SDR, ¥10,000–30,000+.</p>

<ul><li>One master; every platform version traces back.</li><li>Each platform has frame, runtime, caption, and loudness specs.</li><li>Vertical is recomposed, not center-cropped.</li><li>All three caption types are played.</li><li>Full QC per platform.</li><li>Filename includes platform and version.</li></ul>

<!-- SOURCES_START -->
## References and further reading

- [S28] [Netflix: Partner Help](https://partnerhelp.netflixstudios.com/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Lock the master before the platforms” section against Netflix delivery help, not general platform rules; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S29] [YouTube: Upload Encoding Specs](https://support.google.com/youtube/answer/1722171) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Frame and safe area: not one crop” section against YouTube upload encoding recommendations, not creative standards; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S13] [DCI: Digital Cinema System Specification](https://www.dcimovies.com/dci-specification/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Captions: burned, sidecar, open” section against DCI digital-cinema specification, not streaming upload rules; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
<!-- SOURCES_END -->

