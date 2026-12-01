---
title: "README Leads With Capabilities And Safety Before Examples"
topics: [release-boundary, open-source, product-scope]
sources:
  - id: readme
    type: file
    path: README.md
---

# README Leads With Capabilities And Safety Before Examples

The public README is read by someone deciding whether to let Things MCP touch
their task library. Scenes of Claude filing to-dos and triaging a Today list
are persuasive, but they imply the server already has license to change the
reader's data. The December 1, 2026 rewrite (PRs #66 and #67) moved install
steps, the capability table and the safety section ahead of any automation or
example content so trust-building information comes first [@readme].

## Decision

The README is ordered Install, then "What it can do," then "Safe by
default," then "Bonus: automate it," then "What it looks like." A reader sees
what the server is allowed to touch and how writes are guarded: read-only
until "Allow changes" is turned on, a revision check before every edit, and a
separate permission for Trash. That comes before scenes that depict it acting on
their behalf [@readme]. The Bonus section sits between the safety notes and
the examples because it explains that scheduling and handing a to-do's
instructions to a coding agent are features of the connected client, not of
Things MCP, before the examples below it show those flows in action [@readme].

## Consequences

Future README edits should add new capability or safety claims to "What it
can do" and "Safe by default" rather than only inside example narration, and
should keep persuasive example scenes after the trust-building sections
instead of at the top. See [Product Scope](../concepts/product-scope.md) for
the scheduler and handoff boundary this ordering assumes, and
[Release Readiness](../guides/release-readiness.md) for the publication
procedure that keeps the maintained wiki and README in step.
