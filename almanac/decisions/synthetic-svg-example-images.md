---
title: "Example Images Are Synthetic Things-Style SVGs"
topics: [privacy, release-boundary, open-source]
sources:
  - id: readme
    type: file
    path: README.md
  - id: img
    type: file
    path: docs/img/
  - id: contributing
    type: file
    path: CONTRIBUTING.md
---

# Example Images Are Synthetic Things-Style SVGs

The README's example scenes need to look like real Things 3 usage without
publishing a real screenshot. `CONTRIBUTING.md` keeps screenshots, logs,
personal configuration and packaged binaries out of the source tree
[@contributing], and a real screenshot would also show the maintainer's
actual task titles and local file paths. The four images under `docs/img`
cannot be literal screenshots, so they are drawn instead.

## Decision

Each file in `docs/img` is a generated SVG (`hero-triage.svg`,
`before-after-today.svg`, `meeting-todo.svg` and `morning-plan.svg`), not a
PNG or GIF [@img]. The markup reproduces the real Things layout: the
sidebar's Inbox/Today/Upcoming/Anytime/Someday/Logbook/Trash rows, project
and area rows, square checkboxes, tag pills and note text, rather than a
generic mockup [@img]. Colors are sampled from a focused Things 3.25 window:
project blue `#1c60c3` and the sidebar icon colors are sampled directly, while
checkbox, tag and note grays are estimated rather than sampled [@readme].
Every title, name and date in the images is synthetic ("Pay invoice 1095",
"Book follow-up for Jan 8"), so no real task content or local path ever
reaches a committed asset [@img]. The hero image runs a single before/after
triage animation and falls back to its final frame when `prefers-reduced-motion`
is set or the viewer does not support SVG animation [@img].

## Consequences

Redrawing an example after a Things UI change means resampling colors from a
real, focused Things window rather than reusing old hex values or guessing.
New example scenes must keep using placeholder names and dates and must stay
inline SVG text, which keeps the asset diffable and keeps it out of the
binary/screenshot prohibition in [@contributing]. See
[Task Data Boundary](../concepts/task-data-boundary.md) for the related rule
against putting real task content in shared artifacts, and
[README Leads With Capabilities And Safety Before Examples](readme-leads-with-safety-before-examples.md)
for where these images sit in the document.
