---
id: animation.deep.deep-3d-light-material
site: animation
type: article
lang: en
translation_key: animation.deep.deep-3d-light-material
translation_status: source
title: '3D light and material: one variable at a time'
summary: Light and material disguise each other; lock one before judging the other.
slug: deep-3d-light-material
aliases:
- deep-3d-light-material
canonical_site: animation
canonical_path: /en/article/deep-3d-light-material/
status: published
diagram: /images/diagrams/en/deep-3d-light-material.svg
diagram_alt: 'Decision map for 3D light and material: one variable at a time: conditions, three gates, same-condition comparison and acceptance.'
diagram_caption: 'Read from 3D Lighting: Three Points and HDRI on the left: set the input with With HDRI off, the key already defines form, act with Fill and rim do their jobs without flattening the key, and accept with HDRI stays at 20 to 30 percent and does not take over. Return to the single page when a gate fails. Original TVCN diagram, not a photograph.'
difficulty: intermediate
stage: deep-guide
depth: deep
deep_minutes: 9
format: deep-guide
authors:
- TVCN Editorial
last_verified: '2026-11-28'
review_due: '2027-05-28'
related: [animation.deep.deep-animation-qc, animation.deep.deep-blockout-to-animatic, formats.brand.brand-film]
sources:
- S62
- S59
source_kind: sourced
---
<p>Light and material disguise each other; lock one before judging the other. This page joins 3D Lighting: Three Points and HDRI, Materials: Roughness and Specular and Render: Samples and Noise into a deliverable chain: write the condition, run one small experiment against three gates, and accept with one shared record.</p>
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## Diagram

<figure class="article-diagram" data-media-id="deep-3d-light-material-core">
  <img src="/images/diagrams/en/deep-3d-light-material.svg" width="1280" height="720" alt="Decision map for 3D light and material: one variable at a time: conditions, three gates, same-condition comparison and acceptance.">
  <figcaption>Read from 3D Lighting: Three Points and HDRI on the left: set the input with With HDRI off, the key already defines form, act with Fill and rim do their jobs without flattening the key, and accept with HDRI stays at 20 to 30 percent and does not take over. Return to the single page when a gate fails. Original TVCN diagram, not a photograph.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task: in one working session, join 3D Lighting: Three Points and HDRI, Materials: Roughness and Specular and Render: Samples and Noise into a closed loop. Deliver a fallback version, a candidate that differs in one variable, and a hand-off record.

Conclusion: set the input with With HDRI off, the key already defines form, run one minimal action with Fill and rim do their jobs without flattening the key, and judge hand-off with HDRI stays at 20 to 30 percent and does not take over. If any gate fails, repair that single point on its own page; do not hide it inside the longer chain.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Input for 3D Lighting: Three Points and HDRI | Single page, material list and on-site record | Do not start with HDRI; environment light hides the form. |
| Intermediate result of Materials: Roughness and Specular | Single page, sample or project file | Do not hide material with texture; wrong roughness looks like paper even with fine detail. |
| Hand-off gate of Render: Samples and Noise | Single page and a third review | Do not brute-force noise with total samples; without the source, render time is spent in the wrong place. |
| Record and playback | Same record sheet, same conditions | Recording only conclusions makes the result irreproducible |
| Time and equipment | Call sheet, equipment list or project version | Changing two things at once prevents attribution |

This page is for creators who know the three single pages and need to join them inside a fixed time. It is not a substitute for formal training and does not present one tool workflow as the only answer.

## How to do it

1. Write material, environment and acceptance in three rows; copy With HDRI off, the key already defines form into the first row.
2. Run only 3D Lighting: Three Points and HDRI for 20 minutes. Do not add the method from Materials: Roughness and Specular.
3. Attach Materials: Roughness and Specular: treat Fill and rim do their jobs without flattening the key as a mid-point gate and stop there if it fails.
4. Use Render: Samples and Noise as a control and judge the visible change with HDRI stays at 20 to 30 percent and does not take over.
5. Change one variable per round; archive the failed and successful versions together.
6. Ask another person to repeat from the record for 10 minutes. The job is done only when they can restate the order and the gates.

This order makes the input checkable, the action observable and the hand-off defensible. Starting with a complete result usually turns a single-point fault into a vague capability problem.

## Worked example

Conditions: a TVCN composite exercise, not a client case or a measurement. One 20-minute session; versions A and B differ in one variable; all three gates are judged item by item.

| Step | Operation | Result and check |
|---|---|---|
| 1 | Write the condition sheet with With HDRI off, the key already defines form and lock material and equipment | Three rows complete; another person can restate the input |
| 2 | Make version A using only 3D Lighting: Three Points and HDRI | Continue only when With HDRI off, the key already defines form holds |
| 3 | Make version B by adding Materials: Roughness and Specular and checking Fill and rim do their jobs without flattening the key | The two versions differ in one variable |
| 4 | Review with Render: Samples and Noise against HDRI stays at 20 to 30 percent and does not take over | Keep the change if a difference is observable; otherwise revert |

Final decision: keep the fallback that passes all three gates. Replace it only when the candidate still shows an observable difference under the same conditions; otherwise revert and record why.

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| HDRI hides the terminator created by the key light | Turn HDRI off and render a sphere test with the key alone | Bring HDRI back at 20 percent and compare | With HDRI off the terminator stays clear; adding HDRI does not move its direction |
| Roughness is shown only by swapping textures, and all three spheres have the same highlight | Keep textures fixed and render 0.2 and 0.8 side by side | Remove textures first and judge the bare material balls | The highlight sizes under one light can be named on the spot |
| Total samples are raised to crush noise and render time doubles | Run a 50 percent sample pass and inspect light samples and material samples separately | Change only material samples and hold light samples still | The low-sample pass shows whether noise comes from the light or the material, not an even grain |
| A colleague renders the same file with a different sense of form | Write key intensity, HDRI share and roughness values into the hand-off sheet | Ask them to render one HDRI-off sphere first | They reproduce the key direction without guessing whether HDRI is on |

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| Form and mood collapse into one ambient layer | HDRI was set before the key and the key has no job shaping form | Turn HDRI off, rebuild the key, then hold HDRI at 20–30 percent |
| Finer textures look more like paper and the material never changes | Texture was used instead of a roughness judgement | Remove texture, compare 0.2 and 0.8 highlights, then put texture back |
| Total samples double but noise stays in the shadows | Light samples and material samples were never separated | Adjust the matching sampler and check again on a 50 percent pass |
| The key direction changes after another artist renders the file | The hand-off recorded only the final image, not HDRI share or light values | Add intensity, share and roughness values, then re-render the sphere test |

## Acceptance checklist

- [ ] With HDRI off, the key already defines form
- [ ] Fill and rim do their jobs without flattening the key
- [ ] HDRI stays at 20 to 30 percent and does not take over
- [ ] Three spheres show clearly different highlight sizes under one light
- [ ] The difference between 0.2 and 0.8 roughness is nameable, not just color
- [ ] Texture is added after material approval and does not hide highlight issues
- [ ] All three gates (With HDRI off, the key already defines form; Fill and rim do their jobs without flattening the key; HDRI stays at 20 to 30 percent and does not take over) were checked and ticked in the record.
- [ ] Both the fallback and the candidate version have records and the failure reason is traceable.

## Reusable output

<a href="../../../assets/templates/deep-3d-light-material-record.en.md" download>Download the 3D light and material: one variable at a time record template (Markdown)</a>

The template contains a condition sheet, an A/B variable log, three gate checks, a failure record and an acceptance column. Copy one per session and record only observable facts.

## Boundaries

- This is a TVCN composite exercise with no named client, measurement sample or success rate. Every result is a judgement criterion, not measured data.
- Sources support terminology and general rules only; they do not verify the condition mix, time values or acceptance gates on this page.
- Equipment versions, regional rules and team habits change the right action. Accept the result on the target project's playback and delivery standard.

<!-- SOURCES_START -->
## References and further reading

- [S62] [Blender: Official Manual](https://docs.blender.org/manual/en/latest/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Problem" section against Blender manual, not an industry pipeline standard; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S59] [Adobe: After Effects Guide](https://helpx.adobe.com/after-effects/user-guide.html) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Judgement" section against official After Effects guide, not a verdict on compositing aesthetics; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
<!-- SOURCES_END -->
