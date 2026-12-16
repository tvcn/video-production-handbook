---
id: animation.template.template-rig-checklist.en
site: animation
type: template
lang: en
route_role: core
translation_key: animation.template.template-rig-checklist
translation_status: reviewed
translation_reviewed: 2026-12-16
title: "Rig handoff checklist: a 3-bone-chain test template"
summary: "A one-page character rig handoff sheet: confirm a rig with three bone chains, five test poses and one restart recheck."
slug: template-rig-checklist
aliases: [template-rig-checklist]
canonical_site: animation
canonical_path: /en/article/template-rig-checklist/
status: published
difficulty: intermediate
stage: animation
format: checklist
diagram: /images/diagrams/en/cr-template-rig-checklist-en.svg
diagram_alt: "Four-step check diagram for Rig handoff checklist: a 3-bone-chain test template"
diagram_caption: "See three bone chains mapped to five test poses: each pose checks motion and clipping, and a missing cell blocks handoff."
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
related: [animation.principles.animation-principles, animation.2d.2d-animation, animation.motion-graphics.mg-rhythm]
---
<p>Task: before handing a character rig to an animator, record three bone chains, five test poses and one reopen-the-project recheck on a single sheet so broken controls surface before handoff.</p>
<!-- DIAGRAM_START -->
## Diagram
<figure data-media-id="template-rig-checklist-core">
  <img src="/images/diagrams/en/cr-template-rig-checklist-en.svg" width="1280" height="720" alt="Four-step check diagram for Rig handoff checklist: a 3-bone-chain test template">
  <figcaption>See three bone chains mapped to five test poses: each pose checks motion and clipping, and a missing cell blocks handoff.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer
Answer: test each of three bone chains once and cover five poses: arm raise, squat, head turn, finger curl and prop grab; sign the sheet only after every test passes.

## When to use it
| Condition | How to confirm | Not suitable |
|---|---|---|
| One character, 3 bone chains | Rig project and control names | Cloth or hair dynamics simulation |
| 5 test poses, 1 restart recheck | Check every row on the sheet | Live multi-person facial capture rigs |

## How to do it
1. Record character name, version and the three bone-chain names, marking the root control of each.
2. Pose all five test poses, logging one check area and any mesh clipping per pose.
3. Save, reopen the project and drive each chain once to confirm controller weights survived.
4. List failures for fixing, retest after repair and sign, attaching one contact sheet of the five poses.
<a href="../../assets/templates/template-rig-checklist-record.en.md" download>Download the record template (Markdown)</a>

## Worked example
Conditions: one character, 3 bone chains, 5 poses. Recalc: 3 chains x 1 reopen test = 3 rechecks; 5 poses x 2 check cells (motion and clipping) = 10 cells; handout is 1 sheet plus 1 contact sheet, 2 items. Retest: after reopening, all 3 root controls select correctly.

## Decision table
| Situation | First action | How to verify |
|---|---|---|
| In the rig handoff checklist one bone chain loses weights | Mesh stays still when the control moves | Repaint weights and retest after reopening |
| Raised arm clips at the armpit | Weight zones lack blending | Smooth the transition over 2 edge loops and re-pose |
| Fingers bend backward | Rotation axis constraint is inverted | Flip the constraint axis and test 3 fingers |
| Hand leaves the prop during the grab pose | Prop control is not parented | Parent the prop control to the hand bone and recheck |

## Failure and fix
- Symptom: Controls fail after reopening; Cause: Script was not packed with the project; Fix: Embed the script and save again.
- Symptom: Knees flip outward in the squat; Cause: Pole vector target is missing; Fix: Add one knee pole target and retest.
- Symptom: Contact sheet misses a pose; Cause: Only 4 poses were captured; Fix: Add pose 5 before signing.

## Acceptance
- [ ] Header lists character, version and 3 bone chains
- [ ] All 5 test poses are captured with check areas noted
- [ ] Motion and clipping cells are filled for each pose
- [ ] All 3 chains pass once after a project reopen
- [ ] Failures carry fix notes and retest dates
- [ ] One sheet and one five-pose contact sheet are present

## Same-site next reads
<a href="../template-mg-storyboard/">Motion-graphics storyboard: a 3-scene, 4-layer template</a> · <a href="../history-cel-to-digital/">From cel to digital paint: 3 shifts in animation production</a>
<p>Further reading: <a href="https://animation.tvcn.org/en/article/2d-animation/">2D animation basics</a> · <a href="https://animation.tvcn.org/en/article/animation-principles/">12 animation principles</a></p>
## Retest record

| Field | Record |
|---|---|
| Date | Logged 2026-12-16; retest every 6 months or when conditions change |
| Conditions | One character, 3 bone chains (confirm by: Rig project and control names) |
| Equipment and setting | Record character name |
| Observed result | Header lists character, version and 3 bone chains |
| Failure condition | Symptom: Controls fail after reopening; Cause: Script was not packed with the project; Fix: Embed the script and save again. |

<!-- SOURCES_START -->
Experience note: this is a TVCN teaching exercise. Values, steps and filenames are exercise settings, not field measurements or client results; method limits follow the linked TVCN guides.
<!-- SOURCES_END -->
