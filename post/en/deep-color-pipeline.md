---
id: post.deep.deep-color-pipeline
site: post
type: article
lang: en
translation_key: post.deep.deep-color-pipeline
translation_status: source
title: 'Colour pipeline: management, primary, LUT'
summary: Colour is not a LUT; wrong order of management, primary and LUT makes it dirtier.
slug: deep-color-pipeline
aliases:
- deep-color-pipeline
canonical_site: post
canonical_path: /en/article/deep-color-pipeline/
status: published
diagram: /images/diagrams/en/deep-color-pipeline.svg
diagram_alt: 'Decision map for Colour pipeline: management, primary, LUT: conditions, three gates, same-condition comparison and acceptance.'
diagram_caption: 'Read from Color Management: Put the LUT in the Right Place on the left: set the input with Every source has a named input transform, act with Working, display, and delivery spaces are written separately, and accept with One creative LUT sits on the correct node. Return to the single page when a gate fails. Original TVCN diagram, not a photograph.'
difficulty: intermediate
stage: deep-guide
depth: deep
deep_minutes: 9
format: deep-guide
authors:
- TVCN Editorial
last_verified: '2026-11-28'
review_due: '2027-05-28'
related: [post.deep.deep-edit-rhythm, post.deep.deep-master-delivery, shoot.camera.axis-line]
sources:
- S24
- S25
- S30
source_kind: sourced
---
<p>Colour is not a LUT; wrong order of management, primary and LUT makes it dirtier. This page joins Color Management: Put the LUT in the Right Place, Primary Correction: Exposure and White Balance and LUT: A Starting Point, Not a Finish into a deliverable chain: write the condition, run one small experiment against three gates, and accept with one shared record.</p>
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## Diagram

<figure class="article-diagram" data-media-id="deep-color-pipeline-core">
  <img src="/images/diagrams/en/deep-color-pipeline.svg" width="1280" height="720" alt="Decision map for Colour pipeline: management, primary, LUT: conditions, three gates, same-condition comparison and acceptance.">
  <figcaption>Read from Color Management: Put the LUT in the Right Place on the left: set the input with Every source has a named input transform, act with Working, display, and delivery spaces are written separately, and accept with One creative LUT sits on the correct node. Return to the single page when a gate fails. Original TVCN diagram, not a photograph.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task: in one working session, join Color Management: Put the LUT in the Right Place, Primary Correction: Exposure and White Balance and LUT: A Starting Point, Not a Finish into a closed loop. Deliver a fallback version, a candidate that differs in one variable, and a hand-off record.

Conclusion: set the input with Every source has a named input transform, run one minimal action with Working, display, and delivery spaces are written separately, and judge hand-off with One creative LUT sits on the correct node. If any gate fails, repair that single point on its own page; do not hide it inside the longer chain.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Input for Color Management: Put the LUT in the Right Place | Single page, material list and on-site record | Do not use a LUT to hide technical problems; it makes them look p… |
| Intermediate result of Primary Correction: Exposure and White Balance | Single page, sample or project file | Do not use a LUT as a repair; it only tints the problem one color… |
| Hand-off gate of LUT: A Starting Point, Not a Finish | Single page and a third review | Only the result is kept, not the condition |
| Record and playback | Same record sheet, same conditions | Recording only conclusions makes the result irreproducible |
| Time and equipment | Call sheet, equipment list or project version | Changing two things at once prevents attribution |

This page is for creators who know the three single pages and need to join them inside a fixed time. It is not a substitute for formal training and does not present one tool workflow as the only answer.

## How to do it

1. Write material, environment and acceptance in three rows; copy Every source has a named input transform into the first row.
2. Run only Color Management: Put the LUT in the Right Place for 20 minutes. Do not add the method from Primary Correction: Exposure and White Balance.
3. Attach Primary Correction: Exposure and White Balance: treat Working, display, and delivery spaces are written separately as a mid-point gate and stop there if it fails.
4. Use LUT: A Starting Point, Not a Finish as a control and judge the visible change with One creative LUT sits on the correct node.
5. Change one variable per round; archive the failed and successful versions together.
6. Ask another person to repeat from the record for 10 minutes. The job is done only when they can restate the order and the gates.

This order makes the input checkable, the action observable and the hand-off defensible. Starting with a complete result usually turns a single-point fault into a vague capability problem.

## Worked example

Conditions: a TVCN composite exercise, not a client case or a measurement. One 20-minute session; versions A and B differ in one variable; all three gates are judged item by item.

| Step | Operation | Result and check |
|---|---|---|
| 1 | Write the condition sheet with Every source has a named input transform and lock material and equipment | Three rows complete; another person can restate the input |
| 2 | Make version A using only Color Management: Put the LUT in the Right Place | Continue only when Every source has a named input transform holds |
| 3 | Make version B by adding Primary Correction: Exposure and White Balance and checking Working, display, and delivery spaces are written separately | The two versions differ in one variable |
| 4 | Review with LUT: A Starting Point, Not a Finish against One creative LUT sits on the correct node | Keep the change if a difference is observable; otherwise revert |

Final decision: keep the fallback that passes all three gates. Replace it only when the candidate still shows an observable difference under the same conditions; otherwise revert and record why.

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Do not use a LUT to hide technical problems; it makes them look p… | Rewrite row one of the condition sheet as a tickable version of Every source has a named input transform | Return to the single page Color Management: Put the LUT in the Right Place | A third person can restate the input |
| Do not use a LUT as a repair; it only tints the problem one color… | Revert to fallback and keep one change | Isolate the point in a 10-minute test | Playbacks differ in one variable only |
| Only the result is kept, not the condition | Rewrite One creative LUT sits on the correct node as a visible or audible action | Move to a closer observation point | The change is visible without explanation |
| The next person cannot repeat the result | Complete the variable log and keep the failed version | Agree a same-condition review time | They finish one independent run from the record |

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| Do not use a LUT to hide technical problems; it makes them look p… | Input conditions were never written in a checkable form | Rewrite row one with Every source has a named input transform |
| Do not use a LUT as a repair; it only tints the problem one color… | Both versions changed several factors, so nothing can be attributed | Revert and keep a single change |
| Only the result is kept, not the condition | The acceptance line states a conclusion, not an observable signal | Rewrite One creative LUT sits on the correct node as a concrete action or state |
| Another person cannot repeat the result | Failed versions and the variable log were not kept | Archive the failure and complete the log |

## Acceptance checklist

- [ ] Every source has a named input transform
- [ ] Working, display, and delivery spaces are written separately
- [ ] One creative LUT sits on the correct node
- [ ] Monitor is calibrated; grey ramp and color chart pass
- [ ] References are marked light or color
- [ ] Handoff includes LUTs, node tree, and limits
- [ ] All three gates (Every source has a named input transform; Working, display, and delivery spaces are written separately; One creative LUT sits on the correct node) were checked and ticked in the record.
- [ ] Both the fallback and the candidate version have records and the failure reason is traceable.

## Reusable output

<a href="../../../assets/templates/deep-color-pipeline-record.en.md" download>Download the Colour pipeline: management, primary, LUT record template (Markdown)</a>

The template contains a condition sheet, an A/B variable log, three gate checks, a failure record and an acceptance column. Copy one per session and record only observable facts.

## Boundaries

- This is a TVCN composite exercise with no named client, measurement sample or success rate. Every result is a judgement criterion, not measured data.
- Sources support terminology and general rules only; they do not verify the condition mix, time values or acceptance gates on this page.
- Equipment versions, regional rules and team habits change the right action. Accept the result on the target project's playback and delivery standard.

<!-- SOURCES_START -->
## References and further reading

- [S24] [ACESCentral: ACES](https://acescentral.com/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Problem” section against ACES color specification, not a grading tutorial; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S25] [ITU-R BT.709](https://www.itu.int/rec/R-REC-BT.709/en) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Judgement” section against BT.709 HD television parameters, not on-set exposure advice; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S30] [DaVinci Resolve: Official Documentation](https://www.blackmagicdesign.com/products/davinciresolve) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Method” section against official Resolve product/documentation entry, not a third-party tutorial; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
<!-- SOURCES_END -->
