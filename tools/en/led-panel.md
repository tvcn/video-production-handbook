---
id: tools.capability.led-panel.en
site: tools
type: tool
lang: en
translation_key: tools.capability.led-panel
translation_status: reviewed
title: 'LED Panel: CRI and Brightness'
summary: Check CRI and real output, not wattage on the box; green skin means the color
  is wrong.
slug: led-panel
aliases:
- led-panel
canonical_site: tools
canonical_path: /en/article/led-panel/
status: published
diagram: /images/diagrams/en/led-panel.svg
diagram_alt: 'Structure diagram for LED Panel: CRI and Brightness.'
diagram_caption: Watch “Set the light to 5600K at 100 percent” and “Check whether
  the hand turns green.”; judge whether the spec maps to one concrete shooting problem.
difficulty: beginner
stage: deep-guide
depth: deep
deep_minutes: 5
format: deep-guide
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [tools.capability.light-stand, tools.tutorial.lighting-one-light, shoot.virtual-production.led-virtual-production]
source_kind: experience
---
<p>For strong direction, long throws or large areas, a panel loses to a COB with a softbox. It is best for close, low-power and fast setups. This page treats colour rendering and brightness as two separate jobs: green skin is a colour problem that more wattage cannot fix; insufficient one-metre illuminance is a brightness problem that a higher-CRI light cannot fill. Test them separately and you know whether the light can key this shot or only fill it.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="led-panel-core">
  <img src="/images/diagrams/en/led-panel.svg" alt="Structure diagram for LED Panel: CRI and Brightness.">
  <figcaption>Watch “Set the light to 5600K at 100 percent” and “Check whether the hand turns green.”; judge whether the spec maps to one concrete shooting problem.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<!-- DEEP_DIVE_START -->

## Start with the answer

Task: with a sheet of white paper, the back of a hand and a one-metre illuminance reading, check separately whether this panel's colour is right and whether it is bright enough to key, then decide its role in this shoot.

Conclusion: check colour first, real output second, never the wattage on the box. Set the light to 5600K at 100% and shoot white paper and a hand; green or magenta skin means bad colour — however bright it is, it can only fill. Once colour passes, measure one-metre illuminance to see if it can key. The light is usable here only when both checks pass on their own.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Close range, low power, fast setup | The shooting distance and subject area | For strong direction, long throws or large areas a panel loses to a COB with a softbox |
| Subjects include skin, red cloth or green plants | Whether colour-sensitive objects are in frame | Black-and-white subjects hide bad colour; skin reveals it |
| Dimming range and low-output shooting | Whether you shoot dim, or film empty scenes where flicker shows | Flicker and casts show most at low output; sweep from high to low |
| Source boundary | Experience note at the foot of the page | This page does not cover a specific model's price, firmware compatibility or unit-level QC |

## Do this

Two independent tests with separate verdicts. Do not let brightness hide a colour problem.

**Test one: colour rendering**

1. Set the light to 5600K at 100% and shoot white paper and the back of a hand at fixed white balance.
2. Look for green or magenta in skin; shoot red cloth and green plants to confirm colours are not dirty.
3. Sweep dimming from high to low and look for flicker, casts and steps at low output.

**Test two: brightness and control**

4. Measure one-metre illuminance to see whether it can key.
5. Check whether the built-in diffusion is even and whether a grid can be fitted; edge spill shows when the panel is close to a face.
6. Colour right but too dim: keep it as fill. Colour wrong: replace the light — do not try to rescue skin in the grade.

## Worked example

Conditions: a TVCN composite exercise, not a client case or a lab test; one LED panel, white paper and a hand, shot indoors at fixed white balance.

| Step | Operation | Observable result |
|---|---|---|
| 1 | Shoot white paper and a hand at 5600K, 100% | Samples exist at fixed white balance |
| 2 | Look for green skin and dirty red/green | A green or magenta cast can be named explicitly |
| 3 | Sweep dimming from high to low | Flicker, casts or steps at low output are recorded |
| 4 | Measure one-metre illuminance | A number exists to judge key-light suitability |
| 5 | Check diffusion evenness and grid fit | Whether edges spill when the panel is close to a face |

Final decision: use it as a key only if colour passes and one-metre illuminance is sufficient; if colour fails, replace the light; if only brightness is short, keep it as fill.

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Skin looks green or red cloth looks dirty | Replace with a better-rendering light; do not add wattage | Use it only as fill on non-skin subjects | Reshoot paper and hand at fixed white balance; the cast is gone |
| Colour passes but one-metre illuminance is short | Keep as fill and use a brighter light to key | Move the panel closer (watch for edge spill) | Re-measure illuminance at the key position to meet the shot |
| Flicker or steps appear at low output | Use a light with smoother dimming, or shoot bright and add ND | Avoid the low-output range | Sweep high to low with no flicker or cast |
| Strong direction, long throw or large area needed | Use a COB with a softbox | Combine panels (match their colour rendering) | Illuminance and control meet the target at the required distance |

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| Faces look green on camera | The light's colour rendering is wrong; cheap panels push green dirty | Replace with a better-rendering light; grading cannot recover skin |
| High wattage on the box but the shot is underexposed | Wattage is not one-metre illuminance; measure actual output | Choose on measured illuminance; change the light or move it closer |
| Flicker or steps at low brightness | The dimming circuit is unstable at low output | Use a smoother-dimming light, or shoot bright and add ND |
| A bright edge appears when lighting a face up close | Uneven diffusion or no grid | Fit a grid, adjust distance, or use a controlled light |

## Why colour and brightness are tested separately

Colour decides whether hues are right; brightness decides whether there is enough light. They are independent physical properties, yet the wattage on the box implies they are one thing. Green skin is a colour fault — more wattage only amplifies the green. Insufficient one-metre illuminance is a brightness fault — a higher-CRI light will not add the missing photons. Separating the tests makes every fix traceable: wrong colour means change the light, low output means change the brightness, instead of lumping both into a vague “this light is no good.”

## When a panel is not the first choice

For strong direction, long throws or large-area lighting, a panel's output and control lose to a COB with a softbox: a panel has a large emitting surface but poor throw, and falls off quickly at distance. Panels excel at close, low-power, fast-setup interviews and talking heads. The only test that matters is this: at this shoot's distance and direction, can the panel deliver without losing colour? If not, use a COB rather than trading light quality for setup speed.

## Check

- [ ] White paper and hand sampled at 5600K/100% with fixed white balance
- [ ] Green or magenta skin cast can be named explicitly (or confirmed absent)
- [ ] Dimming swept high to low with no flicker, cast or steps
- [ ] One-metre illuminance measured and judged against key-light needs
- [ ] Diffusion evenness and grid fit confirmed

## Reusable output

<a href="../../assets/templates/led-panel-record.en.md" download>Download the LED Panel: CRI and Brightness work record (Markdown)</a>

The template carries a condition sheet, logs for the colour and brightness tests, failure attribution and a check column. Record only observable facts; do not substitute specs or style labels for a judgment.

## Limits

- This page draws on anonymised, composite gear trials and on-set playbacks, not a laboratory test, and does not correspond to any single model.
- It does not cover a specific model's price, warranty, firmware compatibility or unit-level QC; check official specs, rental-house tests and return terms.
- Colour rendering and brightness are two independent issues; this page tests them separately and does not carry a conclusion from one over to another.
- Subjects, distance and dimming habits shift the thresholds; accept against playback and delivery standards on the target project.

> Intent split: this page covers the practical details of “LED Panel: CRI and Brightness”; start with <a href="https://tools.tvcn.org/article/buy-light-kit/">Buying a Light Kit: Soft Before Bright</a> for the cluster-level judgement, then return here.

<!-- INTENT_SCOPE -->

<!-- INTENT_SCOPE -->

<!-- SOURCES_START -->
## Experience note

Experience note: this page draws on anonymised, composite gear trials and on-set playbacks, under the listed light types and colour temperature once indoors and once outdoors; it covers the selection and use limits of “LED Panel: CRI and Brightness”, not an external laboratory test, unlisted models, unit-level QC, warranty/rental contracts or safety certification. Illuminance, distances and colour temperatures in the text are judgement examples, not measurements.
<!-- SOURCES_END -->
