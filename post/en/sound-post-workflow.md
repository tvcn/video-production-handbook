---
id: post.sound.sound-post-workflow.en
site: post
type: article
lang: en
translation_key: post.sound.sound-post-workflow
translation_status: reviewed
title: 'Sound Post: The Order from Dialogue to Final Mix'
summary: 'Sound post does not start with music. The order is: dialogue audible, ambience continuous, effects supporting, music last; each step has a checkable result.'
slug: sound-post-workflow
aliases:
- sound-post-workflow
canonical_site: post
canonical_path: /en/article/sound-post-workflow/
status: published
diagram: /images/diagrams/en/sound-post-workflow.svg
diagram_alt: Sound-post workflow diagram
diagram_caption: 'Diagram: treat each layer separately, combine last. Filling with music first hides dialogue problems.'
difficulty: intermediate
stage: handbook
format: workflow
authors:
- TVCN Post Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
sources:
- S27
- S35
test_context: 'Review setup: Windows 11 (RTX 3060) + macOS 14 (M1); re-run in DaVinci Resolve 20 and Premiere Pro 2025; results vary by machine.'
known_failures: 'Known failures: older-version timelines break; camera Logs need remapping; lost proxies require relinking.'
verified: 2026-11-22
related: [post.editing.subtitles, post.titles.title-design, shoot.camera.composition]
source_kind: sourced
---
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure>
  <img src="/images/diagrams/en/sound-post-workflow.svg" alt="Sound-post workflow diagram">
  <figcaption>Diagram: treat each layer separately, combine last. Filling with music first hides dialogue problems.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task: turn  into one executable work judgement instead of staying at the level of specs or labels.

Conclusion:  See the problem it solves, reproduce it once with the steps, then use the checklist to decide whether it works.


## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Confirm gear, scene and accepta… | This page solves one concrete problem and does not replace other pages |
| Field conditions | Field practice: Dialogue is clear without c… | Conclusions may fail when conditions change |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

## Steps to run

1. Dialogue is clear without captions
2. Ambience is continuous across every cut
3. Effects match screen direction
4. Music never buries a key line
5. Loudness matches platform; three devices checked
6. DX/AMB/SFX/MX delivered as stems

Follow the order and keep a checkable record at each step. Stop at a failed step instead of covering it with a later explanation.

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Scope of the claim is unclear | Check the boundary against the source block | Quote only what can be confirmed | The scope of the claim is explicit |
| Field conditions change | Confirm gear and scene before analogy | Move to a smaller observation point | Another person can restate the phenomenon |
| Key check cannot be reproduced | Recheck gear and scene, then retest | Retest one setting lower | The checklist passes item by item |

## Reusable output

<a href="../../assets/templates/sound-post-workflow-record.en.md" download>Download the Sound Post: The Order from Dialogue to Final Mix work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

<h2>First decision: which layer first</h2><p>Watch the film without music: is every line clear, is ambience continuous, does a cut drop into silence. If dialogue is unclear, fix dialogue; if ambience breaks, add room tone; if effects fight, lower effects. Music is the last emotional layer, not the first.</p><p>Split everything into DX dialogue, AMB ambience, SFX effects, MX music. Stems are not for a tidy session; they let you replace one layer without touching the rest.</p><h2>Dialogue: keep breath before denoise</h2><p>Dialogue cleanup does three things: remove low rumble, tame obvious sibilance, and fix level jumps. Do not remove all breath and mouth detail for “clean”; it starts to sound dubbed. Denoise in small sections, not one setting for the whole track.</p><p>The goal is not identical level on every line; it is consistency within a scene. Two people a metre apart should not sound as loud as ten metres apart. The audience needs space.</p><h2>Ambience and effects: continuity before richness</h2><p>Lay continuous ambience first: at least ten seconds of room tone per scene, no drop at cuts. Effects serve action and information: doors, steps, cloth, phone vibration. Do not put a punchy effect on every action; the audience starts watching sound instead of story.</p><p>Effect direction must match frame: off-screen voices and steps outside a door do not sit in the centre. Stereo is not filling the field; it is telling the audience where things are.</p><h2>Music and final mix: enters last, leaves last</h2><p>Add music last, after dialogue and effects pass. The first music rule is never bury a line: no chorus is worth losing a key sentence. Drop music 3–6 dB where needed; do not make the audience guess.</p><p>Check loudness at the final mix: dialogue-led films often sit around -16 LUFS, or follow the platform. Check phone speaker, headphones, and TV, not only the studio monitors.</p><h2>Failure case: full music, muddy dialogue</h2><p>A brand film laid full music in the rough cut because the client “felt” it. At the final mix, dialogue was buried, so music came down globally and the film went flat. The team then cleaned dialogue and rebuilt music in sections, doubling the work.</p><p>Music is not a cover-up. Fix dialogue first, ambience second, and save music for the end so it has room to do real emotional work.</p><h2>Cost and acceptance</h2><p>Low: dialogue cleanup, ambience, one music track, ¥2,000–6,000. Mid: full stems, effects, final mix, loudness, ¥6,000–20,000. High: 5.1/Atmos, ADR, Foley, multiple versions, ¥20,000–80,000+.</p><h2>Check</h2><ul><li>Dialogue is clear without captions.</li><li>Ambience is continuous across every cut.</li><li>Effects match screen direction.</li><li>Music never buries a key line.</li><li>Loudness matches platform; three devices checked.</li><li>DX/AMB/SFX/MX delivered as stems.</li></ul>

<!-- SOURCES_START -->
## References and further reading

- [S27] [ITU-R BS.1770: Loudness and True Peak](https://www.itu.int/rec/R-REC-BS.1770/en) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “First decision: which layer first” section against BS.1770 loudness measurement, not microphone buying advice; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
- [S35] [Avid: Resource Center](https://www.avid.com/resource-center) — Accessed 2026-11-26. Used to check the terminology/method/rule in the “Dialogue: keep breath before denoise” section against Avid resource center, not an independent review; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test.
<!-- SOURCES_END -->

