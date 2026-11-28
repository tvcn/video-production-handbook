---
id: animation.deep.deep-compositing-2d3d
site: animation
type: article
lang: en
translation_key: animation.deep.deep-compositing-2d3d
translation_status: source
title: '2D/3D compositing: depth, edge and motion'
summary: Compositing is not layering; depth, edge and motion must agree on the same space.
slug: deep-compositing-2d3d
aliases:
- deep-compositing-2d3d
canonical_site: animation
canonical_path: /en/article/deep-compositing-2d3d/
status: published
diagram: /images/diagrams/en/deep-compositing-2d3d.svg
diagram_alt: 'Decision map for 2D/3D compositing: depth, edge and motion: conditions, three gates, same-condition comparison and acceptance.'
diagram_caption: 'Read from 2D Compositing: Separate Background, Character, Light on the left: set the input with Background, character, foreground, and light are separate layers with clear structure, act with Shadows live on their own layer, not baked into the character, and accept with Changing an action moves only the character layer; background and light stay. Return to the single page when a gate fails. Original TVCN diagram, not a photograph.'
difficulty: intermediate
stage: deep-guide
depth: deep
deep_minutes: 9
format: deep-guide
authors:
- TVCN Editorial
last_verified: '2026-11-28'
review_due: '2027-05-28'
related: [animation.deep.deep-loop-cycle-design, animation.deep.deep-render-budget, formats.brand.brand-film]
sources:
- S63
- S62
- S59
source_kind: sourced
---
<p>Compositing is not layering; depth, edge and motion must agree on the same space. This page joins 2D Compositing: Separate Background, Character, Light, Render: Samples and Noise and Motion Graphics Transition: Shape to Shape into a deliverable chain: write the condition, run one small experiment against three gates, and accept with one shared record.</p>
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## Diagram

<figure class="article-diagram" data-media-id="deep-compositing-2d3d-core">
  <img src="/images/diagrams/en/deep-compositing-2d3d.svg" width="1280" height="720" alt="Decision map for 2D/3D compositing: depth, edge and motion: conditions, three gates, same-condition comparison and acceptance.">
  <figcaption>Read from 2D Compositing: Separate Background, Character, Light on the left: set the input with Background, character, foreground, and light are separate layers with clear structure, act with Shadows live on their own layer, not baked into the character, and accept with Changing an action moves only the character layer; background and light stay. Return to the single page when a gate fails. Original TVCN diagram, not a photograph.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task: in one working session, join 2D Compositing: Separate Background, Character, Light, Render: Samples and Noise and Motion Graphics Transition: Shape to Shape into a closed loop. Deliver a fallback version, a candidate that differs in one variable, and a hand-off record.

Conclusion: set the input with Background, character, foreground, and light are separate layers with clear structure, run one minimal action with Shadows live on their own layer, not baked into the character, and judge hand-off with Changing an action moves only the character layer; background and light stay. If any gate fails, repair that single point on its own page; do not hide it inside the longer chain.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Input for 2D Compositing: Separate Background, Character, Light | Single page, material list and on-site record | Do not draw everything on one layer; one change forces a full red… |
| Intermediate result of Render: Samples and Noise | Single page, sample or project file | Do not brute-force noise with total samples; without the source, … |
| Hand-off gate of Motion Graphics Transition: Shape to Shape | Single page and a third review | Do not use white flashes and pushes as universal transitions; if … |
| Record and playback | Same record sheet, same conditions | Recording only conclusions makes the result irreproducible |
| Time and equipment | Call sheet, equipment list or project version | Changing two things at once prevents attribution |

This page is for creators who know the three single pages and need to join them inside a fixed time. It is not a substitute for formal training and does not present one tool workflow as the only answer.

## How to do it

1. Write material, environment and acceptance in three rows; copy Background, character, foreground, and light are separate layers with clear structure into the first row.
2. Run only 2D Compositing: Separate Background, Character, Light for 20 minutes. Do not add the method from Render: Samples and Noise.
3. Attach Render: Samples and Noise: treat Shadows live on their own layer, not baked into the character as a mid-point gate and stop there if it fails.
4. Use Motion Graphics Transition: Shape to Shape as a control and judge the visible change with Changing an action moves only the character layer; background and light stay.
5. Change one variable per round; archive the failed and successful versions together.
6. Ask another person to repeat from the record for 10 minutes. The job is done only when they can restate the order and the gates.

This order makes the input checkable, the action observable and the hand-off defensible. Starting with a complete result usually turns a single-point fault into a vague capability problem.

## Worked example

Conditions: a TVCN composite exercise, not a client case or a measurement. One 20-minute session; versions A and B differ in one variable; all three gates are judged item by item.

| Step | Operation | Result and check |
|---|---|---|
| 1 | Write the condition sheet with Background, character, foreground, and light are separate layers with clear structure and lock material and equipment | Three rows complete; another person can restate the input |
| 2 | Make version A using only 2D Compositing: Separate Background, Character, Light | Continue only when Background, character, foreground, and light are separate layers with clear structure holds |
| 3 | Make version B by adding Render: Samples and Noise and checking Shadows live on their own layer, not baked into the character | The two versions differ in one variable |
| 4 | Review with Motion Graphics Transition: Shape to Shape against Changing an action moves only the character layer; background and light stay | Keep the change if a difference is observable; otherwise revert |

Final decision: keep the fallback that passes all three gates. Replace it only when the candidate still shows an observable difference under the same conditions; otherwise revert and record why.

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Do not draw everything on one layer; one change forces a full red… | Rewrite row one of the condition sheet as a tickable version of Background, character, foreground, and light are separate layers with clear structure | Return to the single page 2D Compositing: Separate Background, Character, Light | A third person can restate the input |
| Do not brute-force noise with total samples; without the source, … | Revert to fallback and keep one change | Isolate the point in a 10-minute test | Playbacks differ in one variable only |
| Do not use white flashes and pushes as universal transitions; if … | Rewrite Changing an action moves only the character layer; background and light stay as a visible or audible action | Move to a closer observation point | The change is visible without explanation |
| The next person cannot repeat the result | Complete the variable log and keep the failed version | Agree a same-condition review time | They finish one independent run from the record |

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| Do not draw everything on one layer; one change forces a full red… | Input conditions were never written in a checkable form | Rewrite row one with Background, character, foreground, and light are separate layers with clear structure |
| Do not brute-force noise with total samples; without the source, … | Both versions changed several factors, so nothing can be attributed | Revert and keep a single change |
| Do not use white flashes and pushes as universal transitions; if … | The acceptance line states a conclusion, not an observable signal | Rewrite Changing an action moves only the character layer; background and light stay as a concrete action or state |
| Another person cannot repeat the result | Failed versions and the variable log were not kept | Archive the failure and complete the log |

## Acceptance checklist

- [ ] Background, character, foreground, and light are separate layers with clear structure
- [ ] Shadows live on their own layer, not baked into the character
- [ ] Changing an action moves only the character layer; background and light stay
- [ ] A 50 percent low-sample pass shows whether noise comes from light or material
- [ ] Light and material samples were adjusted separately
- [ ] Final noise is traced to a specific source, not brute-forced
- [ ] All three gates (Background, character, foreground, and light are separate layers with clear structure; Shadows live on their own layer, not baked into the character; Changing an action moves only the character layer; background and light stay) were checked and ticked in the record.
- [ ] Both the fallback and the candidate version have records and the failure reason is traceable.

## Reusable output

<a href="../../../assets/templates/deep-compositing-2d3d-record.en.md" download>Download the 2D/3D compositing: depth, edge and motion record template (Markdown)</a>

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
