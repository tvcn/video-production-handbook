---
id: post.article.post-dolby-atmos-stereo.en
site: post
type: article
lang: en
route_role: core
translation_key: post.article.post-dolby-atmos-stereo
translation_status: reviewed
translation_reviewed: 2026-12-16
title: "Immersive mix to stereo: three steps so 5.1 does not collapse"
summary: "Downmixing 5.1 to stereo starts with dialogue: anchor dialogue in the centre, fold surrounds with a dedicated downmix meter, cross over low end at 80Hz and trim the LFE about 3dB relative to the 5.1 mix."
slug: post-dolby-atmos-stereo
aliases: [post-dolby-atmos-stereo]
canonical_site: post
canonical_path: /en/article/post-dolby-atmos-stereo/
status: published
difficulty: advanced
stage: delivery
format: guide
diagram: /images/diagrams/en/cr-post-dolby-atmos-stereo-en.svg
diagram_alt: "Four-step check diagram for Immersive mix to stereo: three steps so 5.1 does not collapse"
diagram_caption: "See 5.1 to stereo: dialogue centred at 0.707, surrounds trimmed 3dB and LFE below 80Hz added at 0.5, auditioned on three devices."
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
related: [post.editing.rough-cut, post.color.color, post.sound.loudness]
---
<p>Task: for Immersive mix to stereo: three steps so 5.1 does not collapse, Downmixing 5.1 to stereo protects three things: centred dialogue, surrounds folded about 3dB lower and LFE below 80Hz added to left and right at a 0.5 coefficient with phase checked. Read it to run four steps and recompute one numeric example.</p>
<!-- DIAGRAM_START -->
## Diagram
<figure data-media-id="post-dolby-atmos-stereo-core">
  <img src="/images/diagrams/en/cr-post-dolby-atmos-stereo-en.svg" width="1280" height="720" alt="Four-step check diagram for Immersive mix to stereo: three steps so 5.1 does not collapse">
  <figcaption>See 5.1 to stereo: dialogue centred at 0.707, surrounds trimmed 3dB and LFE below 80Hz added at 0.5, auditioned on three devices.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer
Answer: Downmixing 5.1 to stereo protects three things: centred dialogue, surrounds folded about 3dB lower and LFE below 80Hz added to left and right at a 0.5 coefficient with phase checked.

## When to use it
| Condition | How to confirm | Not suitable |
|---|---|---|
| Creators and producers working on Immersive mix to stereo: three steps so 5.1 does not collapse | Follow the four steps and recompute the worked example | Legal advice or hardware repair beyond this page |
| About 300 seconds with Immersive mix to stereo: three steps so 5.1 does not collapse | Recalculate inputs, formula and retest from the example | Projects without baseline inputs or a way to retest |

## How to do it
1. Check stems: group dialogue, music, effects, surrounds and LFE, confirming the 5.1 master keeps dialogue mainly in the centre.
2. Centre dialogue: fold centre to left and right at about 0.707 each, hold dialogue 4-6dB above music and prevent panning from pulling speech off centre.
3. Surrounds and low end: fold surrounds at -3dB, low-pass LFE at 80Hz, add at 0.5 to left and right and confirm phase alignment with the mains.
4. Audition two versions: listen once on monitors, headphones and a phone speaker each; check intelligible speech, controlled bass and still-readable surround effects.
<a href="../../assets/templates/post-dolby-atmos-stereo-record.en.md" download>Download the record template (Markdown)</a>

## Worked example
Conditions: dialogue peak -6dBFS, music -12dBFS, surrounds -15dBFS. Recalc: dialogue to music gap is -6 minus -12 = 6dB, at the top of the 4-6dB band; surrounds at -3dB become -18dBFS; LFE at 0.5 adds about -6dB; audition once on three devices, three rounds. Retest: log one intelligibility result per round and deliver only if all three pass.

## Decision table
| Situation | First action | How to verify |
|---|---|---|
| Immersive mix to stereo: three steps so 5.1 does not collapse step 1: Check stems: group dialogue, music, effects, surrounds and LFE, confir drifts off target | Stop at step 1, check inputs and logged evidence before continuing | Redo step 1 and record one recomputable result |
| Immersive mix to stereo: three steps so 5.1 does not collapse step 2: Centre dialogue: fold centre to left and right at about 0.707 each, ho drifts off target | Stop at step 2, check inputs and logged evidence before continuing | Redo step 2 and record one recomputable result |
| Immersive mix to stereo: three steps so 5.1 does not collapse step 3: Surrounds and low end: fold surrounds at -3dB, low-pass LFE at 80Hz, a drifts off target | Stop at step 3, check inputs and logged evidence before continuing | Redo step 3 and record one recomputable result |
| Immersive mix to stereo: three steps so 5.1 does not collapse step 4: Audition two versions: listen once on monitors, headphones and a phone drifts off target | Stop at step 4, check inputs and logged evidence before continuing | Redo step 4 and record one recomputable result |

## Failure and fix
- Symptom: Check stems: group dialogue, music, effects, surrounds and L leaves no checkable record; Cause: Step 1 inputs and criteria were skipped; Fix: Redo step 1 with one input, one calculation and one retest.
- Symptom: Centre dialogue: fold centre to left and right at about 0.70 leaves no checkable record; Cause: Step 2 inputs and criteria were skipped; Fix: Redo step 2 with one input, one calculation and one retest.
- Symptom: Surrounds and low end: fold surrounds at -3dB, low-pass LFE  leaves no checkable record; Cause: Step 3 inputs and criteria were skipped; Fix: Redo step 3 with one input, one calculation and one retest.

## Acceptance
- [ ] Step 1 done: Check stems: group dialogue, music, effects, surrounds and LFE, confirming the 5.1 master keeps dialogue mainly in the centre.
- [ ] Step 2 done: Centre dialogue: fold centre to left and right at about 0.707 each, hold dialogue 4-6dB above music and prevent panning from pulling speech off centre.
- [ ] Step 3 done: Surrounds and low end: fold surrounds at -3dB, low-pass LFE at 80Hz, add at 0.5 to left and right and confirm phase alignment with the mains.
- [ ] Step 4 done: Audition two versions: listen once on monitors, headphones and a phone speaker each; check intelligible speech, controlled bass and still-readable surround effects.
- [ ] Recompute the worked example once and retest within the stated tolerance

## Same-site next reads
<a href="../post-proxy-crash-recovery/">Edit crash recovery: autosave, proxies and backup as three layers</a> · <a href="../post-loudness-dialogue-first/">Dialogue-first mixing: making music and effects yield at -16 LUFS</a>
<p>Further reading: <a href="https://post.tvcn.org/en/article/rough-cut/">Rough cut</a> · <a href="https://post.tvcn.org/en/article/color/">Color</a></p>
<!-- SOURCES_START -->
Experience note: this is a TVCN teaching exercise. Values, steps and filenames are exercise settings, not field measurements or client results; method limits follow the linked TVCN guides.
<!-- SOURCES_END -->
