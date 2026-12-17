---
id: context.viewing.screen-size.en
site: context
type: article
lang: en
route_role: core
translation_key: context.viewing.screen-size
translation_status: reviewed
translation_reviewed: 2026-11-28
title: 'Screen Size and Viewing Distance: Calculate Before Framing'
summary: Calculate subject angle and UI crop risk from pixel density, physical dimensions, viewing distance and visible area; neither size nor PPI equals picture quality.
slug: screen-size
aliases:
- screen size
- viewing distance
- shot size history
canonical_site: context
canonical_path: /en/article/screen-size/
status: published
difficulty: beginner
stage: context
format: short-film
tools: []
authors:
- TVCN Research Desk
reviewers:
- technical-reviewer
diagram: /images/diagrams/en/screen-size.svg
diagram_alt: Diagonal and resolution yield PPI and physical dimensions; distance and subject frame fraction yield viewing angle; UI overlays reduce the visible area.
diagram_caption: Read the inputs on the left, the three calculations in the middle, then compare subject angle and visible area on the target devices. Higher PPI means denser pixels, not better picture quality.
last_verified: '2026-11-28'
review_due: '2027-05-28'
test_context: Geometric check for a 55-inch 3840×2160 display and a 6.1-inch 1080×2400 display at 250 cm and 35 cm, with an assumed 180+300 px UI overlay. No HDR, luminance, color or real-app test.
known_failures: Nominal diagonal may exclude bezels; player UI varies by device, version and orientation; angle calculations omit vision, ambient light, compression and display quality; size-only crops can lose captions or subjects.
sources: [S74, S78, S79, S76]
depth: deep
deep_minutes: 9
related: [context.history.smartphone-video, context.history.sound-era, formats.documentary.documentary-template]
source_kind: sourced
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## Diagram

<figure class="article-diagram" data-media-id="screen-size-core">
  <img src="/images/diagrams/en/screen-size.svg" width="1280" height="720" alt="Diagonal and resolution yield PPI and physical dimensions; distance and subject frame fraction yield viewing angle; UI overlays reduce the visible area.">
  <figcaption>Where to look: inputs on the left, three calculations in the middle and target-device comparisons on the right. Higher PPI means denser pixels, not better picture quality. What to do next: compare subject angle and visible area before cropping or re-editing. Original TVCN calculation diagram, not a device photograph.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="context-screen-size-deep-check">
  <img src="/images/diagrams/en/context-screen-size-check-en.svg" width="1280" height="720" alt="Screen Size and Viewing Distance: Calculate Before Framing three-step field check diagram">
  <figcaption>Compare these three checks before starting: **Lock the delivery version; **Measure the target display. If any item is off, redo it before moving on.</figcaption>
</figure>

## Task and answer

The task is to frame one scene for different screens. **Measure diagonal, resolution and viewing distance; calculate subject angle and UI-visible area; only then choose shot size.** Size changes physical image dimensions, while PPI describes pixel density. Neither alone proves picture quality. A smaller screen does not automatically require a tighter shot: in this example, a face occupying 20% of a 55-inch screen is about 3.13°, while 20% of the phone screen at 35 cm is about 4.63°.

## When to use it

| Input or condition | Where to confirm it | Common mistake or limit |
|---|---|---|
| Nominal diagonal d | Device specification or measured active display | Treating the body outline as the display |
| Pixel width and height | Actual delivery file or display mode | Substituting camera recording resolution for platform display |
| Aspect ratio | File properties and player preview | Assuming every phone is 9:16 |
| Viewing distance D | Eyes to screen plane, measured on location | Treating arm length or seat number as fixed |
| Subject frame fraction f | Subject height divided by frame height on one reference image | Estimating only as "close" |
| UI overlay size | Preview from target app, model and system version | Reusing another player's safe area |
| Acceptance environment | Target device, orientation, ambient light, audio and captions | Reviewing only in a desktop full-screen player |
| Picture-quality assessment | Resolution, bitrate, codec, luminance, color, HDR and viewing conditions | Using inches or PPI as a quality score |

Use this for cross-screen framing, vertical re-edits and caption-safe checks. Prerequisites: read file properties, use a tape measure and measure one consistent frame proportion.

## Calculation method

For a 16:9 display:

- Width `Ws = d × 2.54 × 16 / √337` cm; height `Hs = d × 2.54 × 9 / √337` cm, where d is inches.
- `PPI = √(Wpx² + Hpx²) / d`. PPI excludes luminance, color accuracy, contrast, motion processing and compression.
- For subject height fraction f, viewed normal to the screen, angle is approximately `θ = 2 × atan(f × Hs / (2D))`, with D in cm and the result in radians.
- To match that angle on a target device, `f_target = 2D_target × tan(θ/2) / Hs_target`.
- UI-visible height `Hsafe = Hpx − top overlay − bottom overlay`; visible-height ratio `Hsafe / Hpx`. The subject's share of the visible area is `f / (Hsafe / Hpx)`.

The model assumes a flat screen, a centered normal viewpoint and a subject near the image plane. Wide angles, off-axis viewing, curved screens and VR need other models.

## How to do it

1. **Lock the delivery version:** record filename, pixel dimensions, aspect ratio, frame rate and actual publication size. Do not replace platform output with the camera's maximum setting.
2. **Measure the target display:** record diagonal, active width/height and viewing distance. Treat a nominal "55-inch" value as a specification check, not an on-site measurement.
3. **Calculate PPI and physical size:** confirm units and record results. Put PPI in the pixel-density field, never in a picture-quality score.
4. **Mark subject fraction:** measure face, hand or key-object height as f on one reference frame. Measure captions and badges separately.
5. **Calculate reference angle:** substitute Hs and D for each target. Compare "looks equally large" only when the angles match.
6. **Check UI occlusion:** measure top, bottom, left and right overlays in the target app's preview, recalculate visible area and test whether the subject enters the caption zone.
7. **Choose reshoot, re-edit or crop:** retain framing when angles are close; adjust the reference box or shot size when they differ; redesign the layout when UI hides key content instead of scaling the whole frame.
8. **Verify on device:** play at target distance, brightness and orientation; record smallest readable text, subject completeness and crop result, then obtain a second review.

Geometry comes before taste; otherwise "bigger is clearer" and "phones need close-ups" become unsupported rules.

## Worked example

Conditions for this teaching calculation: A is a 55-inch 16:9 3840×2160 display at 250 cm. B is a 6.1-inch 1080×2400 display at 35 cm, with 180 px top and 300 px bottom UI overlays. The measured subject is face height.

| Step | Calculation or action | Result |
|---|---|---|
| 1 | A: `√337≈18.3576`; calculate physical dimensions | About 121.8 cm wide and 68.5 cm high |
| 2 | A: `√(3840²+2160²)/55` | About 80.1 PPI; pixel density only |
| 3 | A: f=20%, D=250 cm | `2atan(0.2×68.5/500)`≈3.13° |
| 4 | B: Hs from 9:20 ratio; f=20%, D=35 cm | Hs≈14.1 cm; angle≈4.63° |
| 5 | Match B to A's 3.13° | f≈13.5%; it need not be 20% |
| 6 | B: visible height 2400−180−300 | 1080×1440 visible area, 60% height; a 13.5% full-frame face is about 22.5% of visible height |

Decision: keep 20% face height on A and start B near 13.5% of full-frame height while avoiding UI. If captions or hand action must also read on the phone, redistribute the frame rather than enlarging the face. At a 60 cm phone distance, the same 20% face height is about 2.70°, so shot size must be recalculated. Matching here means geometric angle only, not luminance, color, detail or perceived quality.

## Decision table

| Situation | First action | Alternative | How to verify |
|---|---|---|---|
| Subject angles are similar | Keep framing | Adjust caption placement | Recalculate θ and compare on device |
| Phone subject is too large | Lower f or increase reference distance | Use a medium shot with action | Recalculate f at target D |
| Phone subject is too small | Raise f or shorten actual viewing distance | Insert a key detail | Check face and hand readability together |
| UI hides captions | Re-layout captions and subject | Supply a UI-free version | Inspect target-app preview frame by frame |
| Landscape-to-vertical crop loses action | Redesign the frame | Add mattes or separate versions | Compare visible area and story order |
| 4K file looks duller than phone | Check luminance, color and codec | Control ambient light | Compare one test image on both displays |
| Distance cannot be fixed | Design for shortest and longest distance | Use a more tolerant composition | Pass acceptance at both distances |

## Failures and fixes

| Symptom | Actual cause | Fix |
|---|---|---|
| Phone version cuts off the face | Whole-frame composition ignored UI | Reposition subject and captions inside visible area |
| Face is tiny on the large TV | Greater distance reduces subject angle | Raise f at actual D or use a closer shot |
| Face is too large on the phone | 20% is already large at close range | Lower f and match angle rather than tightening blindly |
| Captions blur after cropping | Low-resolution master was scaled before text was added | Return to the original raster and render captions separately |
| 4K file looks worse than the phone | Resolution was treated as all of quality | Compare luminance, gamut, HDR, bitrate and ambient light with one image |
| Results differ across phones | UI proportions vary by app, model and version | Save a preview for every target combination |
| Calculation differs from the real view | Off-axis, curved or inaccurate nominal dimensions | Measure active display and viewpoint; record the deviation |

## Acceptance checklist

- [ ] File dimensions, aspect ratio and actual publication version are recorded.
- [ ] Diagonal, active display and viewing distance are checked.
- [ ] PPI is labeled pixel density, not a picture-quality conclusion.
- [ ] Subject fraction f and angle θ have reproducible records.
- [ ] Framing on both targets is compared by equal angle or explicit difference.
- [ ] All UI overlays are measured in the target app preview.
- [ ] Captions, face and key action remain complete and readable in the visible area.
- [ ] Shortest and longest viewing distances pass on-device review and second approval.

## Reusable output

Download and duplicate the [screen-size and UI crop worksheet](../../../assets/templates/screen-size-record.en.md). Enter d, Wpx, Hpx, D, f, θ, UI overlays and the device result. Without a download, keep four columns: input, formula, result and screenshot ID.

## Limits

- This page uses a flat, normal-view, small-angle geometric model; it does not cover curved screens, wide angles, off-axis viewing, VR or vision differences.
- The 55-inch and 6.1-inch examples are specification calculations, not TVCN tests of specific models; UI overlays are explicit assumptions.
- Angle matching does not judge quality; HDR, luminance, color accuracy, contrast, codec and motion need separate tests.
- Final framing is accepted on the target device and app at actual distance with the delivery file, not ranked by inches or PPI.

<!-- AI_DESK_RECHECK -->

## Desktop recheck record (AI-assisted, 2026-12-16)

Experience page. An AI-assisted desk review of the page Screen Size and Viewing Distance: Calculate Before Framing checked the conclusion and limits sections, 0 boundary bullets, 36 table rows, 8 checklist items, 1 figures and 1 template links for presence and consistency. This is a structural desk recheck, not a field test, and it verifies no gear, location, price or legal outcome. Retest under real conditions before use.



<figure class="article-photo" data-media-id="photo-context-lrt-tv-studios" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-context-lrt-tv-studios-400.webp 640w, /assets/media/derived/photo-context-lrt-tv-studios-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-context-lrt-tv-studios-800.webp" alt="Licensed stock context photo related to Screen Size and Viewing Distance: Calculate Before Framing (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Screen Size and Viewing Distance: Calculate Before Framing. <span class="media-credit">Photo: Erwin Verbruggen · CC BY SA 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-context-israel-film-archive-04" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-context-israel-film-archive-04-400.webp 640w, /assets/media/derived/photo-context-israel-film-archive-04-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-context-israel-film-archive-04-800.webp" alt="Licensed stock context photo related to Screen Size and Viewing Distance: Calculate Before Framing (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Screen Size and Viewing Distance: Calculate Before Framing. <span class="media-credit">Photo: Daryag · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## Sources and method notes

- [S74] [WIPO: Berne Convention](https://www.wipo.int/treaties/en/ip/berne/). Official entry registered on 2026-12-16. Checks Checks copyright scope and treaty text; it does not replace a field test, and current specs or terms on the official site prevail. · No public snapshot (checked 2026-12-16)
- [S78] [Electronic Frontier Foundation: Copyright](https://www.eff.org/issues/dmca). Official entry registered on 2026-12-16. Checks Checks digital copyright and enforcement context; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20260907000918/https://www.eff.org/issues/copyright)
- [S79] [UNESCO: Media and Information Literacy](https://www.unesco.org/en/media-information-literacy). Official entry registered on 2026-12-16. Checks Checks media literacy framework and verification; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261213112227/https://www.unesco.org/en/media-information-literacy)
- [S76] [Creative Commons: Creative Commons FAQ](https://creativecommons.org/faq/). Official entry registered on 2026-12-16. Checks Checks commercial use, adaptation and attribution limits; it does not replace a field test, and current specs or terms on the official site prevail. · No public snapshot (checked 2026-12-16)

Method note: values, steps and filenames on this page are TVCN teaching exercise settings, not field measurements or client results; sources check terminology, norms and method limits.
<!-- SOURCES_END -->
