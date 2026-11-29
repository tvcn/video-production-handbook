---
id: post.color.lut.en
site: post
type: article
lang: en
translation_key: post.color.lut
translation_status: reviewed
title: 'LUT: A Starting Point, Not a Finish'
summary: A LUT is a start, not a finish. Return to primary correction and check blacks
  and highlights.
slug: lut
aliases:
- lut
canonical_site: post
canonical_path: /en/article/lut/
status: published
diagram: /images/diagrams/en/lut.svg
diagram_alt: 'Structure diagram for LUT: A Starting Point, Not a Finish.'
diagram_caption: Watch “Balance exposure and white balance before the LUT.” and “Check
  whether blacks lifted or highlights picked up”; judge whether removing one shot
  makes the scene faster rather than muddier.
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Post Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [post.delivery.mastering, post.editing.mix-dialogue, shoot.camera.composition]
source_kind: sourced
sources:
- S24
- S25
- S30
- S30
---
<p>A LUT is a starting point, not a finish. After applying it, return to primary correction for blacks and highlights.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure>
  <img src="/images/diagrams/en/lut.svg" alt="Structure diagram for LUT: A Starting Point, Not a Finish.">
  <figcaption>Watch “Balance exposure and white balance before the LUT.” and “Check whether blacks lifted or highlights picked up”; judge whether removing one shot makes the scene faster rather than muddier.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task: turn LUT: A Starting Point, Not a Finish into one executable work judgement instead of staying at the level of specs or labels.

Conclusion: A LUT is a start, not a finish. Return to primary correction and check blacks and highlights. See the problem it solves, reproduce it once with the steps, then use the checklist to decide whether it works.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Balance exposure and white bala… | This page only covers “LUT: A Starting Point, Not a Finish”; it does not replace Mastering: One File to Rule the Delivery, Mixing: Land the Dialogue Before the Music, Composition: Tell the Eye Where to Look. When the problem belongs to one of those pages, use that page instead of adding more parameters here. ## References and further reading - [S24] [ACESCentral: ACES](https://acescentral.com/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “On set” section against ACES color specification, not a grading tutorial; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. - [S25] [ITU-R BT.709](https://www.itu.int/rec/R-REC-BT.709/en) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Do this” section against BT.709 HD television parameters, not on-set exposure advice; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. - [S30] [DaVinci Resolve: Official Documentation](https://www.blackmagicdesign.com/products/davinciresolve) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Node order” section against official Resolve product/documentation entry, not a third-party tutorial; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test |
| Field conditions | Field practice: Balance exposure and white… | Do not use a LUT as a repair; it only tints the problem one color |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

## Worked example

Conditions: a TVCN teaching exercise reproducing one judgement with available material. Not a lab test and not a vendor claim.

| Step | Operation | Observable result |
|---|---|---|
| 1 | Balance exposure and white balance before the LUT | The action can be restated and its basis identified |
| 2 | Check whether blacks lifted or highlights picked up a cast | The action can be restated and its basis identified |
| 3 | Fix in primary and then decide how much LUT strength to keep | The action can be restated and its basis identified |

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Scope of the claim is unclear | Check the boundary against the source block | Quote only what can be confirmed | The scope of the claim is explicit |
| Field conditions change | Confirm gear and scene before analogy | Move to a smaller observation point | Another person can restate the phenomenon |
| Key check cannot be reproduced | Recheck gear and scene, then retest | Retest one setting lower | The checklist passes item by item |

## Reusable output

<a href="../../assets/templates/lut-record.en.md" download>Download the LUT: A Starting Point, Not a Finish work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

<section><h2 id="section-1">On set</h2><p>Balance exposure and white balance before the LUT. After applying it, check for lifted blacks and stained highlights, then return to primary.</p></section><section><h2 id="section-2">Do this</h2><ol><li>Balance exposure and white balance before the LUT.</li><li>Check whether blacks lifted or highlights picked up a cast.</li><li>Fix in primary and then decide how much LUT strength to keep.</li></ol></section><section><h2 id="section-3">Avoid</h2><p>Do not use a LUT as a repair; it only tints the problem one color.</p></section><section><h2 id="section-4">Kinds of LUT</h2><p>Separate three kinds: technical LUT (Log→Rec.709, colour-space conversion), creative LUT (a look) and calibration LUT (monitor or printer). A technical LUT belongs at the front of colour management; a creative LUT comes after the primary grade. Do not stack all three in one node.</p><p>Confirm the LUT’s input colour space and cube size. Put a Rec.709 LUT on Log footage and black level and highlights will be wrong.</p></section><section><h2 id="section-5">Node order</h2><ol><li>Convert to the working colour space first; do not apply a creative LUT to camera-native Log.</li><li>Do the primary grade: exposure, white balance and black level. Bring the plate back to neutral.</li><li>Apply the LUT at controlled strength; then fix black level, highlights and skin with curves or wheels.</li><li>Finish with output transform and legalisation; check the waveform and scopes.</li></ol></section><section><h2 id="section-6">LUT misuse</h2><ol><li>Using a LUT to fix exposure: on a blown plate it only tints the highlight; detail does not return.</li><li>Running the LUT at 100%: blacks lift and skin turns orange. Drop to 50–70% and see if it still works.</li><li>Applying one LUT across lenses without matching: each lens has its own cast. Match first.</li><li>Treating a creative LUT as a technical transform: the colour space is wrong, so everything after is wrong.</li></ol></section><section><h2 id="section-7">Grade acceptance log</h2><ul><li>Before the LUT: exposure is correct and white balance neutral; black level neither lifts nor crushes on the waveform.</li><li>After the LUT: highlights are not visibly tinted and skin has not gone uniformly orange or green.</li><li>At 50% LUT strength the image still holds; that proves the base grade is right.</li><li>Log LUT name, input colour space, strength and node order; check once in Rec.709 before delivery.</li></ul></section><section><h2 id="section-8">Grade log</h2><p>Log LUT name, input colour space, strength, node position, output transform and viewing standard. Watch the whole timeline in Rec.709 before delivery, not a single frame.</p></section><section><h2>Judge</h2><p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> The footage is correctly exposed and neutral before the LUT.</li><li><strong>2.</strong> After the LUT, blacks are not lifted and highlights show no obvious cast.</li><li><strong>3.</strong> Lower the LUT strength and the image still returns to a deliverable state.</li></ul></section><section><h2>Failures</h2><p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged (“The footage is correctly exposed and neutral b…”); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation (“After the LUT, blacks are not lifted and highl…”); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not use a LUT as a repair; it only tints the problem one color.</li></ul></section><section><h2>Extend</h2><p><strong>10-minute exercise:</strong> Take 30 seconds of footage and make an A/B, changing only “Balance exposure and white balance before the LUT.”. Note one timecode and one difference before keeping it.</p></section>
<h2>Check</h2><ul><li>The footage is correctly exposed and neutral before the LUT.</li><li>After the LUT, blacks are not lifted and highlights show no obvious cast.</li><li>Lower the LUT strength and the image still returns to a deliverable state.</li></ul>

<section><h2>Boundary</h2><p>This page only covers “LUT: A Starting Point, Not a Finish”; it does not replace Mastering: One File to Rule the Delivery, Mixing: Land the Dialogue Before the Music, Composition: Tell the Eye Where to Look. When the problem belongs to one of those pages, use that page instead of adding more parameters here.</p></section>
<!-- SOURCES_START -->
## References and further reading

- [S24] [ACESCentral: ACES](https://acescentral.com/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “On set” section against ACES color specification, not a grading tutorial; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S25] [ITU-R BT.709](https://www.itu.int/rec/R-REC-BT.709/en) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Do this” section against BT.709 HD television parameters, not on-set exposure advice; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S30] [DaVinci Resolve: Official Documentation](https://www.blackmagicdesign.com/products/davinciresolve) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Node order” section against official Resolve product/documentation entry, not a third-party tutorial; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
<!-- SOURCES_END -->

