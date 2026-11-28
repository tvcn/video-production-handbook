---
id: animation.deep.deep-2d-layer-depth
site: animation
type: article
lang: en
translation_key: animation.deep.deep-2d-layer-depth
translation_status: source
title: '2D layer depth: from layers to final'
summary: 2D space is not drawn; it is built from layers, speed differences and occlusion.
slug: deep-2d-layer-depth
aliases:
- deep-2d-layer-depth
canonical_site: animation
canonical_path: /en/article/deep-2d-layer-depth/
status: published
diagram: /images/diagrams/en/deep-2d-layer-depth.svg
diagram_alt: 'Decision map for 2D layer depth: from layers to final: conditions, three gates, same-condition comparison and acceptance.'
diagram_caption: 'Read from 2D Camera: Pan and Multiplane on the left: set the input with Far, mid, and near layers move at different speeds near 1:2:4, act with The character layer is separate and does not slide with the background, and accept with One pan shows near-fast, far-slow parallax. Return to the single page when a gate fails. Original TVCN diagram, not a photograph.'
difficulty: intermediate
stage: deep-guide
depth: deep
deep_minutes: 9
format: deep-guide
authors:
- TVCN Editorial
last_verified: '2026-11-28'
review_due: '2027-05-28'
related: [animation.deep.deep-3d-light-material, animation.deep.deep-animation-qc, formats.brand.brand-film]
sources:
- S63
- S62
- S59
source_kind: sourced
---
<p>2D space is not drawn; it is built from layers, speed differences and occlusion. This page joins 2D Camera: Pan and Multiplane, 2D Compositing: Separate Background, Character, Light and Layout: Camera and Asset Handoff into a deliverable chain: write the condition, run one small experiment against three gates, and accept with one shared record.</p>
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## Diagram

<figure class="article-diagram" data-media-id="deep-2d-layer-depth-core">
  <img src="/images/diagrams/en/deep-2d-layer-depth.svg" width="1280" height="720" alt="Decision map for 2D layer depth: from layers to final: conditions, three gates, same-condition comparison and acceptance.">
  <figcaption>Read from 2D Camera: Pan and Multiplane on the left: set the input with Far, mid, and near layers move at different speeds near 1:2:4, act with The character layer is separate and does not slide with the background, and accept with One pan shows near-fast, far-slow parallax. Return to the single page when a gate fails. Original TVCN diagram, not a photograph.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task: in one working session, join 2D Camera: Pan and Multiplane, 2D Compositing: Separate Background, Character, Light and Layout: Camera and Asset Handoff into a closed loop. Deliver a fallback version, a candidate that differs in one variable, and a hand-off record.

Conclusion: set the input with Far, mid, and near layers move at different speeds near 1:2:4, run one minimal action with The character layer is separate and does not slide with the background, and judge hand-off with One pan shows near-fast, far-slow parallax. If any gate fails, repair that single point on its own page; do not hide it inside the longer chain.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Input for 2D Camera: Pan and Multiplane | Single page, material list and on-site record | Do not pan the whole image at one speed; equal layers flatten the… |
| Intermediate result of 2D Compositing: Separate Background, Character, Light | Single page, sample or project file | Do not draw everything on one layer; one change forces a full red… |
| Hand-off gate of Layout: Camera and Asset Handoff | Single page and a third review | Do not leave the camera live in layout; changing it after animati… |
| Record and playback | Same record sheet, same conditions | Recording only conclusions makes the result irreproducible |
| Time and equipment | Call sheet, equipment list or project version | Changing two things at once prevents attribution |

This page is for creators who know the three single pages and need to join them inside a fixed time. It is not a substitute for formal training and does not present one tool workflow as the only answer.

## How to do it

1. Write material, environment and acceptance in three rows; copy Far, mid, and near layers move at different speeds near 1:2:4 into the first row.
2. Run only 2D Camera: Pan and Multiplane for 20 minutes. Do not add the method from 2D Compositing: Separate Background, Character, Light.
3. Attach 2D Compositing: Separate Background, Character, Light: treat The character layer is separate and does not slide with the background as a mid-point gate and stop there if it fails.
4. Use Layout: Camera and Asset Handoff as a control and judge the visible change with One pan shows near-fast, far-slow parallax.
5. Change one variable per round; archive the failed and successful versions together.
6. Ask another person to repeat from the record for 10 minutes. The job is done only when they can restate the order and the gates.

This order makes the input checkable, the action observable and the hand-off defensible. Starting with a complete result usually turns a single-point fault into a vague capability problem.

## Worked example

Conditions: a TVCN composite exercise, not a client case or a measurement. One 20-minute session; versions A and B differ in one variable; all three gates are judged item by item.

| Step | Operation | Result and check |
|---|---|---|
| 1 | Write the condition sheet with Far, mid, and near layers move at different speeds near 1:2:4 and lock material and equipment | Three rows complete; another person can restate the input |
| 2 | Make version A using only 2D Camera: Pan and Multiplane | Continue only when Far, mid, and near layers move at different speeds near 1:2:4 holds |
| 3 | Make version B by adding 2D Compositing: Separate Background, Character, Light and checking The character layer is separate and does not slide with the background | The two versions differ in one variable |
| 4 | Review with Layout: Camera and Asset Handoff against One pan shows near-fast, far-slow parallax | Keep the change if a difference is observable; otherwise revert |

Final decision: keep the fallback that passes all three gates. Replace it only when the candidate still shows an observable difference under the same conditions; otherwise revert and record why.

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Do not pan the whole image at one speed; equal layers flatten the… | Rewrite row one of the condition sheet as a tickable version of Far, mid, and near layers move at different speeds near 1:2:4 | Return to the single page 2D Camera: Pan and Multiplane | A third person can restate the input |
| Do not draw everything on one layer; one change forces a full red… | Revert to fallback and keep one change | Isolate the point in a 10-minute test | Playbacks differ in one variable only |
| Do not leave the camera live in layout; changing it after animati… | Rewrite One pan shows near-fast, far-slow parallax as a visible or audible action | Move to a closer observation point | The change is visible without explanation |
| The next person cannot repeat the result | Complete the variable log and keep the failed version | Agree a same-condition review time | They finish one independent run from the record |

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| Do not pan the whole image at one speed; equal layers flatten the… | Input conditions were never written in a checkable form | Rewrite row one with Far, mid, and near layers move at different speeds near 1:2:4 |
| Do not draw everything on one layer; one change forces a full red… | Both versions changed several factors, so nothing can be attributed | Revert and keep a single change |
| Do not leave the camera live in layout; changing it after animati… | The acceptance line states a conclusion, not an observable signal | Rewrite One pan shows near-fast, far-slow parallax as a concrete action or state |
| Another person cannot repeat the result | Failed versions and the variable log were not kept | Archive the failure and complete the log |

## Acceptance checklist

- [ ] Far, mid, and near layers move at different speeds near 1:2:4
- [ ] The character layer is separate and does not slide with the background
- [ ] One pan shows near-fast, far-slow parallax
- [ ] Background, character, foreground, and light are separate layers with clear structure
- [ ] Shadows live on their own layer, not baked into the character
- [ ] Changing an action moves only the character layer; background and light stay
- [ ] All three gates (Far, mid, and near layers move at different speeds near 1:2:4; The character layer is separate and does not slide with the background; One pan shows near-fast, far-slow parallax) were checked and ticked in the record.
- [ ] Both the fallback and the candidate version have records and the failure reason is traceable.

## Reusable output

<a href="../../../assets/templates/deep-2d-layer-depth-record.en.md" download>Download the 2D layer depth: from layers to final record template (Markdown)</a>

The template contains a condition sheet, an A/B variable log, three gate checks, a failure record and an acceptance column. Copy one per session and record only observable facts.

## Boundaries

- This is a TVCN composite exercise with no named client, measurement sample or success rate. Every result is a judgement criterion, not measured data.
- Sources support terminology and general rules only; they do not verify the condition mix, time values or acceptance gates on this page.
- Equipment versions, regional rules and team habits change the right action. Accept the result on the target project's playback and delivery standard.

<!-- SOURCES_START -->
## References and further reading

- [S63] [Toon Boom: Documentation](https://docs.toonboom.com/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Problem” section against Toon Boom documentation, not an industry pipeline standard; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S62] [Blender: Official Manual](https://docs.blender.org/manual/en/latest/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Judgement” section against Blender manual, not an industry pipeline standard; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S59] [Adobe: After Effects Guide](https://helpx.adobe.com/after-effects/user-guide.html) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Method” section against official After Effects guide, not a verdict on compositing aesthetics; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
<!-- SOURCES_END -->
