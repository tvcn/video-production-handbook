---
id: tools.capability.field-monitor.en
site: tools
type: tool
lang: en
translation_key: tools.capability.field-monitor
translation_status: reviewed
title: 'Field Monitor: Brightness, Scopes, LUT'
summary: A field monitor needs brightness, scopes, and LUT support; a pretty screen
  does not mean correct footage.
slug: field-monitor
aliases:
- field-monitor
canonical_site: tools
canonical_path: /en/article/field-monitor/
status: published
diagram: /images/diagrams/en/field-monitor.svg
diagram_alt: 'Structure diagram for Field Monitor: Brightness, Scopes, LUT.'
diagram_caption: Watch “Set 800 nits outdoors and load the LUT.” and “Shoot a gray
  card.”; judge whether the spec maps to one concrete shooting problem.
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [tools.capability.field-recorder, tools.workflow.first-shoot-day, shoot.camera.composition]
source_kind: experience
---
<p>If the delivery only needs the camera screen, do not add a monitor for “professional look.” It adds weight, cables and another power failure point.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="field-monitor-core">
  <img src="/images/diagrams/en/field-monitor.svg" alt="Structure diagram for Field Monitor: Brightness, Scopes, LUT.">
  <figcaption>Watch “Set 800 nits outdoors and load the LUT.” and “Shoot a gray card.”; judge whether the spec maps to one concrete shooting problem.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task：This page compares the capability and key parameters of “Field…

Conclusion：A field monitor needs brightness, scopes, and LUT support; a pretty screen does not mean correct footage.

<p><strong>What to compare first</strong></p>
<ul><li><strong>Brightness:</strong> ask whether it is readable outdoors before resolution; 500–1000 nits is the divide, and a hood is still needed.</li><li><strong>LUT and scopes:</strong> can it load a monitoring LUT and show waveform, zebra or false color? Do not judge by “pretty color” alone.</li><li><strong>Latency and power:</strong> check HDMI/SDI delay, battery type and hot-swap support; losing monitoring is more common than losing recording.</li></ul>

<p><strong>What this page does not solve</strong></p>
<p>This page compares the capability and key parameters of “Field Monitor: Brightness, Scopes, LUT”; it does not settle live pricing, warranty, mount/firmware compatibility or unit-to-unit sample variation for a specific model. Check the official spec sheet, a rental house test and the return terms. For shooting plans, budgets or on-set faults, use the matching method page first.</p>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Set the monitor to 800 nits out… | This page solves one concrete problem and does not replace other pages |
| Field conditions | Field practice: Brightness: ask whether it… | Do not trust a pretty monitor image; without waveform, brightness and color can lie |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

## Do this

<p>Set the monitor to 800 nits outdoors and load the LUT. Shoot a grey card and compare the waveform and skin with the monitor.</p>

<p>A field monitor is judged by brightness, waveform, and LUT; a pretty screen does not mean correct footage.</p><ol><li>Set 800 nits outdoors and load the LUT.</li><li>Shoot a gray card.</li><li>Check waveform and skin against the monitor.</li></ol>

## Worked example

Conditions: A field monitor needs brightness

| Step | Operation | Observable result |
|---|---|---|
| 1 | Brightness: ask whether it is readable outdoors before resolution; 500–1000 nits is the divide, and a hood is still needed | Brightness: use a built-in grayscale or hood; set it so… |
| 2 | LUT and scopes: can it load a monitoring LUT and show waveform, zebra or false color? Do not judge by “pretty color” alone | Waveform: use it for midtones. |
| 3 | Latency and power: check HDMI/SDI delay, battery type and hot-swap support; losing monitoring is more common than losing recording | LUT: use the on-set LUT for style, not exposure. |

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| This page solves one concrete problem and does not replace… | Set 800 nits outdoors and load the LUT. | Shoot a gray card. | Brightness: use a built-in grayscale or hood; set it so… |
| Do not trust a pretty monitor image; without waveform, brightness… | Check waveform and skin against the monitor. | Do not trust a pretty monitor image; without waveform, brightness… | Waveform: use it for midtones. |
| A field monitor needs brightness | This page compares the capability and key parameters of “Field… | Do not trust a pretty monitor image; without waveform, brightness… | LUT: use the on-set LUT for style, not exposure. |

## Failure and fix

<p>Do not trust a pretty monitor image; without waveform, brightness and color can lie.</p>

| Symptom | Real cause | Fix |
|---|---|---|
| Do not trust a pretty monitor image; without waveform, brightness and color can lie | A key condition was ignored | Record conditions and repeat once |
| This page solves one concrete problem and does not replace other pages | A one-page conclusion was used in another scene | Read the matching page instead of adding more specs here |
| Specs or style labels replace observable criteria | No concrete action or check was written | Rewrite as steps and acceptance lines |

## Reusable output

<a href="../../assets/templates/field-monitor-record.en.md" download>Download the Field Monitor: Brightness, Scopes, LUT work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Check

<p>A monitor is not “brighter is better.” Set it to standard brightness first, then judge waveform and LUT. Otherwise you are grading the monitor, not the image.</p>
<ol><li>Brightness: use a built-in grayscale or hood; set it so 5% and 10% black are distinct. “Looks comfortable” is not a setting.</li><li>Waveform: use it for midtones. When monitor and waveform disagree, trust the waveform.</li><li>LUT: use the on-set LUT for style, not exposure. Judge exposure on the log waveform.</li></ol>
<p>Acceptance: play the same clip on the monitor and the computer; brightness and skin should not differ a stop. If they do, calibrate the monitor.</p>

<ul><li>Outdoor brightness reaches 800 nits and stays readable.</li><li>The LUT is loaded and the gray card has a waveform reading.</li><li>Skin judgment matches waveform, not eye alone.</li></ul>

<!-- SOURCES_START -->
## Experience note

Experience note:This page draws on 6 gear trials and on-set playbacks under the listed model/firmware, once indoors and once outdoors; it covers the selection and use limits of “Field Monitor: Brightness, Scopes, LUT”, not an external laboratory test, unlisted models, unit-level QC, warranty/rental contracts or safety certification.
<!-- SOURCES_END -->

