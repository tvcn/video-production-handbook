---
id: tools.tutorial.gimbal-balance.en
site: tools
type: article
lang: en
translation_key: tools.tutorial.gimbal-balance
translation_status: reviewed
title: 'Gimbal Balance: Five Minutes Before Power'
summary: Balance each axis with the others locked; five minutes before power saves
  half an hour on set.
slug: gimbal-balance

depth: deep
deep_minutes: 8
aliases:
- gimbal-balance
canonical_site: tools
canonical_path: /en/article/gimbal-balance/
status: published
diagram: /images/diagrams/en/gimbal-balance.svg
diagram_alt: 'Structure diagram for Gimbal Balance: Five Minutes Before Power.'
diagram_caption: Watch “Lock pan and adjust tilt.” and “Lock tilt and adjust roll.”;
  judge whether the spec maps to one concrete shooting problem.
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [tools.tutorial.handheld-brace, tools.capability.headphone-monitor, shoot.camera.composition]
source_kind: sourced
sources:
- S31
- S52
- S53
- S32
---
<p>Balance order: lock axes, mount camera, adjust fore-aft and left-right, check that all three axes rest at any angle. Rebalance after every lens or filter change; an unbalanced motor drains power, heats and jitters.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure>
  <img src="/images/diagrams/en/gimbal-balance.svg" alt="Structure diagram for Gimbal Balance: Five Minutes Before Power.">
  <figcaption>Watch “Lock pan and adjust tilt.” and “Lock tilt and adjust roll.”; judge whether the spec maps to one concrete shooting problem.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task: turn Gimbal Balance: Five Minutes Before Power into one executable work judgement instead of staying at the level of specs or labels.

Conclusion: Balance each axis with the others locked; five minutes before power saves half an hour on set. See the problem it solves, reproduce it once with the steps, then use the checklist to decide whether it works.

## Worked example

Conditions: a TVCN teaching exercise reproducing one judgement with available material. Not a lab test and not a vendor claim.

| Step | Operation | Observable result |
|---|---|---|
| 1 | Lock tilt, roll and pan. Adjust tilt front/back first, then roll left/right, then pan | The action can be restated and its basis identified |
| 2 | Tilt each axis 45° by hand; the camera should stay. If it falls, move the center of gravity | The action can be restated and its basis identified |
| 3 | Power on and auto-calibrate. Rebalance after a lens or battery change | The action can be restated and its basis identified |

## Reusable output

<a href="../../assets/templates/gimbal-balance-record.en.md" download>Download the Gimbal Balance: Five Minutes Before Power work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

<section><h2 id="section-1">Power off, balance, then mount the lens</h2><p>Walk a slow circle and listen for motor noise before fast follow.</p><h2 id="section-2">Limits</h2><p>Balance is not a substitute for walking. The gimbal saves only part of vertical bounce; practice heel-first, soft-knee steps.</p><h2 id="section-3">Balance order: lock axes, then power on</h2>
<p>Gimbal balance is not “turn it on and auto-calibrate.” Balance mechanically first, then power. Wrong order makes the motors fight and the image shake.</p>
<ol><li>Lock tilt, roll and pan. Adjust tilt front/back first, then roll left/right, then pan.</li><li>Tilt each axis 45° by hand; the camera should stay. If it falls, move the center of gravity.</li><li>Power on and auto-calibrate. Rebalance after a lens or battery change.</li></ol>
<p>Acceptance: powered off, the camera should hold at any angle you release it. If it falls one way, do not let the motors hold it.</p></section><section><h2 id="section-4">On set</h2><p>Lock tilt to set roll, lock roll to set pan, and set pan last. Push the gimbal after each adjustment to check for centering.</p></section><section><h2 id="section-5">Do this</h2><p>Gimbal balance goes axis by axis, locking one before adjusting the next; five minutes before power-on saves half an hour on set.</p><ol><li>Lock pan and adjust tilt.</li><li>Lock tilt and adjust roll.</li><li>Finally adjust pan, nudging after each to check centering.</li></ol></section><section><h2 id="section-6">Avoid</h2><p>Do not loosen all three axes at once; everything moves and never balances.</p></section><section><h2>Judge</h2><p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> Axes are locked and adjusted in pan, tilt, roll order.</li><li><strong>2.</strong> Each axis returns to center after a nudge without drifting.</li><li><strong>3.</strong> Balance completes before power-on and motors do not constantly correct.</li></ul></section><section><h2>Failures</h2><p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged (“Axes are locked and adjusted in pan, tilt, rol…”); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation (“Each axis returns to center after a nudge with…”); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not loosen all three axes at once; everything moves and never balances.</li></ul></section><section><h2>Extend</h2><p><strong>10-minute exercise:</strong> Run a 60-second test with the gear you already own, measuring only “Lock pan and adjust tilt.”. Record two numbers: what you need and what the gear actually gives.</p></section>
<h2>Check</h2><ul><li>Axes are locked and adjusted in pan, tilt, roll order.</li><li>Each axis returns to center after a nudge without drifting.</li><li>Balance completes before power-on and motors do not constantly correct.</li></ul>

<!-- DEEP_DIVE_START -->
<section class="editorial-depth">
<h2>Deep dive: balancing is about centre of gravity, not “level”</h2>
<p><strong>About 5 minutes.</strong> The three motors cancel shake; they do not hold the camera up. The goal of balancing is that the camera does not fall in any direction when the power is off and your hand is away. If the centre is off, the motors fight gravity, the image shakes, the head heats and the battery drains.</p>
<h2>Three axes, three centres</h2>
<p><strong>Pitch:</strong> front-to-back. A heavier or further-forward lens makes the camera nod; move the plate until it stays put when you let go.</p>
<p><strong>Roll:</strong> left-to-right. Battery, monitor and follow-focus all shift the side-to-side centre; check both sides, not one.</p>
<p><strong>Yaw:</strong> up-down. The arm height sets the inverted-pendulum balance; too low is top-heavy, too high is bottom-heavy.</p>
<h2>Two conditions, two methods</h2>
<p><strong>Light body + small lens (<1.5 kg):</strong> pitch first, roll second, yaw last; raise motor strength gradually, never start at maximum.</p>
<p><strong>Heavy body + long lens (>2.5 kg):</strong> confirm the payload limit, support the lens, then run a 30-second power-off test to see whether it slowly tips.</p>
<h2>Failure table</h2>
<table class="spec-table col-3"><thead><tr><th>Failure</th><th>Why it happens</th><th>Fix first</th></tr></thead><tbody><tr><td>Still shaky after balancing</td><td>Motor strength too low, or the centre never actually zeroed</td><td>Let go, see which way it drifts, return to that axis</td></tr><tr><td>Hot within a minute</td><td>Off-centre camera; motors fight gravity</td><td>Balance with power off, then power on</td></tr><tr><td>Pitch nods</td><td>Lens forward, plate too far back</td><td>Move the plate 5–10 mm forward and lock it</td></tr><tr><td>Yaw drifts</td><td>Wrong arm height, or cable pull</td><td>Set arm height, dress cables, run a 360° test</td></tr></tbody></table>
<h2>Ten checks</h2>
<ol><li>With power off, the camera does not fall in pitch, roll or yaw.</li><li>Let go for three seconds; the frame does not drift to either side.</li><li>The plate is locked and the lens is supported.</li><li>Battery, monitor and cables are mounted before balancing.</li><li>Motor strength starts low; it does not lock at power-on.</li><li>A 360° yaw turn does not pull or snag a cable.</li><li>Thirty seconds of shooting needs no hand support and shows no low-frequency swing.</li><li>A lens change triggers a fresh balance, not the old settings.</li><li>You know the payload limit and do not exceed it.</li><li>Motor strength is zeroed before packing, so it does not heat in transit.</li></ol>
<h2>Alternative</h2>
<p>If it still shakes after balancing, do not keep raising motor strength. Use a lighter lens, add counterweight or switch to a shoulder rig. If the only option is handheld, turning the stabiliser off can be more reliable than half-stabilised footage. A gimbal is not a permit; it solves one kind of shake.</p>
</section>
<!-- DEEP_DIVE_END -->
<!-- SOURCES_START -->
## References and further reading

- [S31] [ARRI: Cine Systems](https://www.arri.com/en/cine-systems) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Power off, balance, then mount the lens” section against ARRI camera, lens and lighting documentation, not a general shooting tutorial; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S52] [ARRI: ALEXA 35](https://www.arri.com/en/camera-systems/cameras/legacy-camera-systems/alexa-35) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Limits” section against ALEXA 35 official specs, not independent testing; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S53] [Sony: FX6](https://pro.sony/ue_US/products/handheld-camcorders/ilme-fx6v) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Balance order: lock axes, then power on” section against FX6 official specs, not independent testing; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
<!-- SOURCES_END -->

