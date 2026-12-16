---
id: context.history.ai-video-history.en
site: context
type: history
lang: en
route_role: reference
translation_key: context.history.ai-video-history
translation_status: reviewed
translation_reviewed: 2026-11-28
title: 'AI Video Prehistory: From Automatic Processing to Traceable Generation'
summary: Use a branching timeline and production-migration table to separate processing, compositing and generation, record models, prompts, references and human control points, then choose a method shot by shot.
slug: ai-video-history
aliases:
- ai-video-history
canonical_site: context
canonical_path: /en/article/ai-video-history/
status: published
diagram: /images/diagrams/en/ai-video-history.svg
diagram_alt: Branching timeline from filters, restoration, keying and interpolation to GAN in 2014, DDPM in 2020 and generated video, with control and evidence duties for processing, compositing and generation.
diagram_caption: Read the upper branches rather than forcing filters, keying and diffusion into one line; then read the three lower lanes to choose processing, compositing or generation by input, human control and evidence. Original TVCN explanatory diagram, not a product test.
difficulty: beginner
stage: field-note
format: handbook
deep_minutes: 9
depth: deep
authors:
- TVCN Research Desk
sources:
- S19
- S20
last_verified: '2026-11-28'
review_due: '2027-05-28'
related: [context.literacy.algorithm-feed, context.history.animation.animation-history, formats.documentary.documentary-template]
source_kind: sourced
---
<!-- DIAGRAM_START -->
## Diagram

<figure class="article-diagram" data-media-id="ai-video-history-core">
  <img src="/images/diagrams/en/ai-video-history.svg" width="1280" height="720" alt="Branching timeline for automatic processing, compositing and generation, showing the inputs, control points and records required by each method.">
  <figcaption>Read the upper branches rather than forcing filters, keying and diffusion into one line; then read the three lower lanes to choose processing, compositing or generation by input, human control and evidence. Original TVCN explanatory diagram, not a product test.</figcaption>
</figure>

<figure class="article-diagram" data-media-id="deepfake-core">
  <img src="/images/diagrams/en/deepfake.svg" width="1280" height="720" alt="Comparison diagram of AI image history and deepfake observation points.">
  <figcaption>Compare the observation points in <a href="https://context.tvcn.org/en/article/deepfake/">Deepfake Detection</a>: check whether generated traces land on a specific part, then match the 2014 GAN and 2020 DDPM steps here; calling it more realistic is not traceable.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

The task is to draw a checkable prehistory of AI video and use it to choose a method. Filters, restoration, keying and interpolation are not all the same as modern generative AI: they change colour, clarity, boundaries or temporal sampling. GAN in 2014 and DDPM in 2020 are important generative-model nodes, but AI image-making remains a branching lineage, not an automatic upgrade from filters to text-to-video. Ask what the input is, what a human must control and what evidence can be saved before choosing processing, compositing or generation.

## When to use it

| Input or condition | Where to confirm it | Common mistake or limit |
|---|---|---|
| Existing footage needs cleanup or enhancement | Original file, problem frames, delivery specification | Calling restoration a newly recorded fact |
| Two existing elements must share a frame | Plate, matte, lens and lighting records | Adding a generated layer without recording the composite |
| A shot or concept does not yet exist | Creative brief, cleared references, platform rules | Treating generated material as sourceless |
| A person, news event or testimony requires factual support | Editorial policy, consent, original material | Replacing verifiable action with generation |
| Comparing models or versions | Same input, comparable settings, retained outputs | Comparing promotional reels without controlled conditions |
| Delivering AI-involved content | Local law, platform policy and contract | Using "AI-assisted" as a blanket disclosure |

The page suits development and post teams working on shorts, advertising, animation and documentary. Prerequisites are basic distinctions among original, generated and composited material; model mathematics is not required.

## How to do it

1. Name the problem: remove a scratch, separate a subject from its background, or obtain a city establishing shot that does not exist. The problem selects the method, not the model name.
2. Label each asset as photographed, scanned, licensed, generated or further modified. Record creator, version, date and traceable storage location.
3. Draw at least three branches: automatic processing, conventional and digital compositing, and generative models. Give each an input, output, human control point and a fact it cannot prove.
4. Run one minimal test per shot: hold the input and objective fixed, change one variable, and retain the original output and settings. The record is required; success is not assumed.
5. Put copyright, likeness, privacy and platform disclosure in the same shot row as the model version. Pause public delivery while the rights chain remains open.
6. Review physical continuity, factual consistency and viewing intention separately. A failure returns to its branch; it is not solved by rewriting only the prompt.

Classification prevents both "all post is AI" and "generated material needs no evidence."

## Timeline: one lineage, several branches

| Date or phase | Node | Source or evidence type | What changed |
|---|---|---|---|
| Earlier image and video processing | Filters, stabilisation, denoising, restoration | Software manuals, algorithm papers, version records | Existing pixels are processed by rules or statistics while people control input and use |
| Compositing and local control | Keying, masks, tracking, layer compositing | Project files, mattes, node graphs, lens data | Elements from different sources enter an inspectable relationship |
| Temporal sampling and motion processing | Interpolation, optical flow, retiming, stabilisation | Original sequence, intermediate frames, settings, playback | Time interpretation changes without creating new on-site facts |
| 2014 | Goodfellow and colleagues introduced GAN | Original paper S19 | A generator and discriminator train against each other, forming an important generative-model node |
| 2020 | Ho and colleagues introduced DDPM | Original paper S20 | Noising and denoising establish an image-generation path |
| Later video generation | Text-to-video, image-to-video, controllable generation | Model cards, version notes, outputs and prompt records | More shot candidates become possible, adding consistency, provenance and disclosure problems |

This table does not claim that GAN or DDPM directly invented text-to-video, nor that keying and interpolation are all generative AI. Dates mark nodes supported by original papers. A product's first release, settings and capabilities require its official version documentation.

## Source types and production migration

| Method family | Main input | Human control point | Record to retain | Common misreading |
|---|---|---|---|---|
| Automatic processing | Existing pixels or sequence | Region, strength, use, stop condition | Original, before/after, settings, version | Restored detail is original detail |
| Compositing | Two or more existing elements | Matte, position, light, motion, lens | Plates, layers, nodes, composite decisions | More layers automatically mean more realism |
| Generation | Text, image, noise, reference or control conditions | Input, selection, modification, narrative role | Model, version, prompt, references, seed or settings, output, edits | Generated output has no author or rights chain |

Migration runs in three directions. First, whole-image processing gives way to local control: global filters become masks and nodes. Second, direct manipulation gives way to candidate generation: a shot can be proposed before it is found or filmed. Third, resemblance gives way to traceability: model version, references and edit history become part of delivery. These are not replacements; many shots still combine photography, processing, compositing and generation.

## What changed

Early automatic tools delegated repetitive treatment to rules and parameters while people chose input, region and intensity. Masks, tracking and nodes later divided control more finely. Generative models added another possibility: candidates can be sampled from conditions without a complete pre-existing shot. Expanded capability does not mean expanded control by itself. Consistency, action, facts and rights still require shot-level review.

## How to use it now

- Log model, version, prompt, references, settings, output location and human edits in shot records, treating generated assets as carefully as photographed footage.
- Compare processing or compositing first when existing material can solve the problem. Consider generation only when the shot genuinely does not exist.
- Evaluate generation for establishing shots, concepts and clearly fictional passages. Prefer original footage or explicit illustration for news, testimony, key faces and evidential detail.
- Study algorithm papers, software versions, production practice, platform policy and rights chains together, not only demonstrations.

## Do not misread

Do not treat generated material as sourceless or "AI-assisted" as a universal disclaimer. Generation may involve training and output rights, reference clearance, likeness, platform disclosure and client contracts; obligations differ by region. A prompt is not a director: it proposes candidates but does not alone guarantee blocking, cross-shot consistency or facts.

## Worked example

Conditions: this is a hypothetical 24-second, 1920×1080, 24fps concept plan, not a client project and not a claim that any model passed a test. Shot 1 is an eight-second photographed material close-up; shot 2 is an eight-second fictional city establishing shot; shot 3 is an eight-second photographed product. Only shot 2 is planned as generated. Region, platform and commercial scope are unconfirmed, so the work remains an internal sample.

| Step | Calculation or action | Result |
|---|---|---|
| 1 | 8 + 8 + 8 = 24 seconds; enter all three shots and their asset identities in the shot list | Duration closes and each source remains traceable |
| 2 | Test denoising on shot 1, build a reference board using owned elements for shot 2, and plan keying and compositing for shot 3 | Processing, generation and compositing stay distinct |
| 3 | Hold the reference board fixed for shot 2 and change only the composition description once | Comparable generation records exist; without a usable candidate, shoot or remove the shot |
| 4 | After compositing the product into shot 2, check light direction, sharpness, motion direction and contact shadow | Composite relations can be inspected rather than accepted because they "look close" |
| 5 | Watermark the sample and restrict circulation because region and commercial scope are unconfirmed | Publication is blocked instead of recording unknown rights as cleared |

Final decision: use a hybrid process and discuss publication only after rights and disclosure checks. If the generated building cannot retain a stable structure across candidates, replace it with a photographed establishing shot. If generation is not narratively necessary, remove it. More candidates do not hide a problem. These are planned outcomes, not measured quality, speed or cost.

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 24, 1920, 1080, 2, 1, 2 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Decision table

| Situation | First action | Alternative | How to verify |
|---|---|---|---|
| Original image has scratches or noise | Apply local treatment and retain a before/after comparison | Reshoot the essential shot | Restoration does not alter verifiable detail |
| Subject is photographed; background does not exist | Photograph the subject and composite a cleared background | Generate the full shot with disclosure | Light, motion, edges and contact agree |
| A fictional city establishing shot is needed | Build candidates from owned references | Build, photograph or remove the shot | Structure remains continuous with adjacent shots |
| One character appears across shots | Lock references and character design; compare neighbouring shots | Use photography or a graphic character design | Face, wardrobe, props and scale do not drift |
| News, testimony or evidential image | Use traceable original material | Clearly illustrate fiction without presenting it as footage | Every fact returns to an original record |
| Model version changes | Preserve the old output and settings; open a separate test | Revert to the established workflow | Inputs match and outputs are recorded |
| Disclosure or rights are unclear | Pause publication and check region and platform | Replace with owned or explicitly cleared material | Permission, dates and disclosure text are complete |

## Failures and fixes

| Symptom | Actual cause | Fix |
|---|---|---|
| The same character has a new face in every shot | References, viewpoint or identity constraints are insufficient and no cross-shot review occurs | Lock character references, compare adjacent shots and switch to photography if needed |
| A generated building deforms within a shot | A partial candidate was treated as an editable continuous space | Mark structural landmarks, inspect shot by shot and shorten or replace unstable generation |
| Hands or props flicker | Single frames were selected without temporal review | Watch action at normal speed, inspect contact frames and remove unfixable passages |
| Restored pixels are cited as on-site evidence | Enhanced imagery and the original record were conflated | Keep both versions and base factual claims only on inspectable original information |
| Identical prompts produce different results | Model version, settings, randomness or references changed | Fix version and input, retain settings and label unrepeatable output |
| Only the final MP4 survives | Generation was treated as a sourceless deliverable | Rebuild the reference, prompt, candidate, edit and permission record |
| AI involvement cannot be disclosed at delivery | Region and platform duties were absent from development | Add region, use and disclosure fields to the shot list; do not publish while unknown |
| Every post process is called AI | Rules, conventional compositing and generation were mixed | Reclassify by input, mechanism and control point; record them separately |

## Acceptance checklist

- [ ] The timeline separates processing, compositing and generation, with original papers supporting 2014 and 2020.
- [ ] Every shot records asset identity, creator or source, version and storage location.
- [ ] Human control covers input, local edits, narrative role and stop condition.
- [ ] Generation records include model, version, prompt, references, settings and candidate outputs.
- [ ] Normal-speed and frame-level reviews are separate; continuity is not judged from one still.
- [ ] News, testimony and evidential detail were not replaced by generated action.
- [ ] Region, use, permission scope, platform disclosure and client requirements are checked.
- [ ] The reusable record names unknowns rather than marking them passed.

## Reusable output

Download the [AI video lineage and generation record](../../../assets/templates/ai-video-history-record.en.md). Build the method branches first, then record input, version, prompt, references, human edits, rights and disclosure for every AI-involved shot. Open a new version for a new model or use and retain earlier candidates for comparison.

## Limits

- Only GAN in 2014 and DDPM in 2020 are used as history nodes supported here by original papers. They do not cover the whole history of automatic processing or directly establish text-to-video.
- Filters, restoration, keying and interpolation may use rules, conventional algorithms or machine learning; they should not all be labelled generative AI.
- Model behaviour varies with version, input, region and service terms. No commercial model was tested here for quality, speed, cost or safety.
- The 24-second example is a method demonstration, not a client case, and has no real generated footage or audience data.
- Copyright, privacy, likeness and AI disclosure depend on publication region, use and platform. This is not local legal advice.
- Final acceptance uses original material, traceable project files, target-screen playback and applicable delivery standards, not one selected output in place of the whole film.



<figure class="article-photo" data-media-id="photo-context-israel-film-archive-7" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-context-israel-film-archive-7-640.webp 640w, /assets/media/derived/photo-context-israel-film-archive-7-960.webp 960w, /assets/media/derived/photo-context-israel-film-archive-7-1280.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-context-israel-film-archive-7-960.webp" alt="Licensed stock context photo related to AI Video Prehistory: From Automatic Processing to Traceable Generation (not a test of this page)" width="960" height="720" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: AI Video Prehistory: From Automatic Processing to Traceable Generation. <span class="media-credit">Photo: Daryag · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
To connect this lineage to filmable judgements, read [Scene Description](https://story.tvcn.org/en/article/scene-description/) first.

## Sources / Experience note

- [S19] [Generative Adversarial Nets (2014)](https://arxiv.org/abs/1406.2661) — Accessed 2026-11-28. Used for the 2014 timeline node and the generator-discriminator relationship. It is original research, not an evaluation of a particular video product. · [Archived snapshot](https://web.archive.org/web/20261214154226/https://arxiv.org/abs/1406.2661)
- [S20] [Denoising Diffusion Probabilistic Models (2020)](https://arxiv.org/abs/2006.11239) — Accessed 2026-11-28. Used for the 2020 timeline node and the noising-to-denoising path. It does not prove the full capability of a modern video model. · [Archived snapshot](https://web.archive.org/web/20261214060257/https://arxiv.org/abs/2006.11239)
- The method branches, migration table and 24-second plan are reusable TVCN working models, not a project retrospective. No client, generation-count, success-rate or performance data is claimed.
<!-- SOURCES_END -->
