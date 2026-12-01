---
title: "Product Scope"
topics: [concepts, product-scope, local-first, release-boundary]
sources:
  - id: rules
    type: file
    path: AGENTS.md
  - id: server
    type: file
    path: src/server.ts
  - id: license
    type: file
    path: LICENSE
  - id: readme
    type: file
    path: README.md
---

# Product Scope

Things MCP provides task management through Things' supported Mac automation. The shipped server has twenty tools; it is free software under the MIT license [@server] [@license]. Local operation requires no project-operated account or hosted service [@rules].

## Settled product boundaries

There is no companion app, setup window, menu-bar app or Apple Shortcuts bridge. Installation and permission controls use existing client interfaces. Things itself owns cloud synchronization; the bridge does not collect Things Cloud credentials or write to its database [@rules].

Unsupported repeat-rule editing stays excluded, without a replacement scheduler or substitute workflow. Browser access remains optional and replaceable. These choices keep the core small and constrain future expansion [@rules]. The server also has no run scheduler of its own: recurring automation (for example, an hourly Today-list triage) and handing a to-do's instructions to a coding agent are features of the connected client, such as Claude Desktop's scheduled tasks, not of Things MCP [@readme]. See [Supported Automation Boundary](supported-automation-boundary.md), [Client Connections](../architecture/client-connections.md), and [README Leads With Capabilities And Safety Before Examples](../decisions/readme-leads-with-safety-before-examples.md).
