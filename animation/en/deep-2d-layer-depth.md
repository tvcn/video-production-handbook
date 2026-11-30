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
| Input for 2D Camera: Pan and Multiplane | Single page, material list and on-site record | Do not pan the whole image at one speed; equal layers flatten the space. |
| Intermediate result of 2D Compositing: Separate Background, Character, Light | Single page, sample or project file | Do not draw everything on one layer; one change forces a full repaint. |
| Hand-off gate of Layout: Camera and Asset Handoff | Single page and a third review | Do not leave the camera live in layout; changing it after animation means rework. |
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
| The whole image pans as one piece, with no offset between near and far edges | Give far, mid and near layers separate offsets, starting near 1:2:4 | Hide the mid layer and pan with only near and far | When the near layer crosses one character width, the far layer has moved under half that distance |
| One character change forces repainting the background and light | Split character, background, foreground and light; put the shadow on its own layer | Pan for ten seconds with the character layer alone | Hiding the character still leaves a complete background; moving the character changes no background pixels |
| The layout camera is still marked adjustable and the composition changes mid-animation | Record the camera still and pan range in the hand-off sheet before animating | Return to the locked blockout camera and change only the layers | Camera parameters in the animation file match the hand-off still |
| The next artist needs a verbal walkthrough to know which layer moves first | Attach layer names, offset values and a failed-version screenshot to the record | Ask them to rebuild the layer order from filenames alone | They can name the first and last moving layer without explanation |

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| The frame reads as a flat translation rather than a space | All three layers share one offset, so the foreground never leads the background | Reset offsets near 1:2:4 and pan again |
| One pose change leaves repainted marks behind | Shadows or light were baked into the character layer | Separate shadow and light, then check that moving the character leaves background pixels unchanged |
| The camera changes halfway through and the sequence must be re-timed | The hand-off had no locked camera still or pan range | Write the camera values back into layout before continuing |
| The rebuilt layer order does not match the original | The record kept the final look but not layer names or offset values | Add the layer list and a failed-version screenshot, then rebuild from files |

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
