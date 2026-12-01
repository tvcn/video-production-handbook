---
id: main.method.delivery-gate
site: main
type: article
lang: en
route_role: core
translation_key: main.method.delivery-gate
translation_status: translation
title: "Delivery factory: one master, six files"
summary: Delivery is not one export. From one locked master, deliver landscape, vertical, thumbnail, captions, review copy and receipt, each with a spec and a check.
slug: delivery-gate
aliases: [delivery-gate]
canonical_site: main
canonical_path: /article/delivery-gate/
status: published
diagram: /images/diagrams/en/delivery-gate.svg
diagram_alt: Flow from one master to six delivery files.
diagram_caption: See the branches from master to six files, compare each check, and build your own delivery list.
difficulty: intermediate
stage: field-note
format: handbook
authors: [TVCN editors]
last_verified: '2026-12-01'
review_due: '2027-06-01'
related: [main.method.role-handoff, post.delivery.mastering, tools.delivery.delivery-specs]
verified: 2026-12-01
source_kind: experience
sources: []
---

## At a glance

Task: turn a locked film into a file package a client can use. Conclusion: lock the master first, then derive landscape, vertical, thumbnail, captions, review copy and a receipt; each must state which version it came from and who checks it.

<!-- DIAGRAM_START -->
<figure data-media-id="delivery-gate-core">
  <img src="/images/diagrams/en/delivery-gate.svg" alt="Flow from one master to six delivery files.">
  <figcaption>See the branches from master to six files, compare each check, and build your own delivery list.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Six deliverables

| Deliverable | Derived from | Spec check | Acceptance action |
|---|---|---|---|
| Landscape master | Locked timeline, lossless or high bitrate | Frame rate, aspect and colour space match the project | Replay start, middle and end |
| Vertical cut | Same timeline with new aspect, no new project | Subject inside the safe area, captions clear of platform UI | Shrink to phone size and check once |
| Thumbnail | A frame from the master, not a new design | Claim readable at 200 pixels | Pass the small-image test before delivery |
| Captions | Dialogue script and shot timecodes | Each line within the working line, speakers labelled | Watch once with sound off |
| Review copy | Master with watermark and version date | Versioned, commentable, not usable as master | Filename carries v1/v2 and date |
| Receipt | Completed delivery checklist | File names, specs, checksums and time | Receiver confirms, then archive |

## Worked example

Condition: a 75-second phone film locked at v2-sub, for one client and one platform.

| Step | Action | Observable result |
|---|---|---|
| 1 | Lock the v2-sub timeline and export the master | Three-point replay has no dropped or black frames |
| 2 | Derive the vertical cut from the same timeline, centred | Captions stay clear at phone size |
| 3 | Grab the thumbnail from second 37 of the master | Person and action readable at 200 pixels |
| 4 | Export captions and check with sound off | Speaker labels clear, long lines fixed |
| 5 | Export the review copy with a version number | Filename carries v2 and 2026-12-01 |
| 6 | Fill the receipt and archive | Six file names and checksums complete |

Recompute: derive 6 deliverables from 1 master, pass 3 replay points, verify 2 aspects, and leave 0 files without a version number.

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| The client publishes the review copy | The filename did not state its role | Add a watermark and name it review-v2 |
| Vertical captions sit under platform buttons | Only the landscape safe area was checked | Re-lay captions to the vertical safe area |
| The thumbnail is unreadable when small | It was designed at full size | Redo it and check at 200 pixels |

## Acceptance

- [ ] All six deliverables are present
- [ ] Every file carries a version and source version
- [ ] The receipt includes checksums and is archived
- [ ] The next person can find each version by filename

## Limits

This six-file package helps one person or a small team hand off a single master. It does not replace a platform encoding spec and does not make rights decisions for you. When a platform changes its specs or a client supplies a delivery sheet, follow the written requirement and keep only the versioning and receipt practice from this page.

<!-- SOURCES_START -->
Experience note: the six deliverables and their checks combine existing delivery-risk, subtitle and accessibility methods on this site, turning a single export into an inspectable file package. Filenames, version fields and receipts are teaching conventions, not one client workflow or a claim about platform specs.
<!-- SOURCES_END -->
