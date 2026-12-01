# Things MCP

**Let Claude run your Things 3.** It reads your lists, files loose to-dos into the right project, turns meeting notes into tasks, and preps the work before you get to it. Read-only until you say otherwise. Built for Claude, works in ChatGPT too.

![Claude triaging a Things Today list](docs/img/hero-triage.svg)

## Install in 2 minutes (Claude Desktop or Cowork, macOS)

1. Open Things 3 and leave it running.
2. Download the `.mcpb` file from [Releases](https://github.com/mathiswrong/Things-MCP/releases/latest) and open it. Claude offers to install it.
3. Want Claude to make changes? Settings > Extensions > Things MCP > Configure > turn on **Allow changes**.
4. Quit Claude (Cmd+Q), reopen, start a new chat: "Check my Things connection."

ChatGPT and other MCP clients: see [Other clients](#other-clients).

## What it can do

| Area | Examples |
| --- | --- |
| Find | Search to-dos, projects, areas, tags; Today, Upcoming, Logbook; date filters |
| Plan | Create Inbox to-dos, edit titles and notes, set deadlines and dates, complete or reopen |
| Organize | Move to-dos and projects, manage areas and tags, with a summary of what moved |
| Checklists and templates | Checklists, project templates, duplicates, reminders |
| Clean up | Trash, behind a separate permission, and restore from Trash |

## Safe by default

- Read-only on install. Writes need you to flip **Allow changes**.
- Every edit checks the item's revision first and is refused if the item changed, so Claude doesn't write over a change you just made.
- Trash and deletes need their own permission.
- No Things Cloud login, no database writes, no shell access.

## Bonus: automate it

Things MCP reads and edits your tasks. Pair it with Claude Desktop's scheduled tasks and a coding agent, and it keeps work moving without you.

- **Triage your Inbox.** Claude moves each to-do into the project it belongs to and lists the ones it couldn't place.
- **Triage your Today.** Claude files loose to-dos into their projects and tells you the one thing to do next.
- **Leave notes for your agent inside the task.** Write instructions in a to-do's notes, like "draft a reply, under 100 words." Claude reads them when it picks up the task.
- **Set up hourly runs so it can make progress on your tasks.** In Claude Desktop, create a scheduled task with your triage prompt and set it to run every hour. Runs happen while Claude Desktop is open and Things is running, with **Allow changes** on; a run missed while Claude Desktop was closed happens at next launch. Each run starts fresh, so put everything it needs in the prompt: which lists to check, what to file where, what to report. The schedule lives in Claude Desktop; Things MCP has no scheduler of its own.
- **Ask it to generate prompts you can copy and paste into your coding agents.** Claude turns a to-do and its notes into a ready-to-paste prompt.
- **Ask it to generate the prompts and hand them off to your coding agents.** In a client that can start coding sessions, such as Claude Code, Claude writes the prompt and starts the session itself. The handoff is the client's feature.

## What it looks like

The Gmail draft and the meeting notes in these examples come from Claude's other connectors. Things MCP handles everything inside Things.

### 1. Clear my Today list every hour

> **You:** Every hour, go through my Today list. File anything loose into its project, do the prep you can, and tell me the one thing I should do next.
>
> **Claude:** Filed 3 to-dos: "Improve the repo README" into Things MCP, "Book flights" into Travel, "Pay invoice 1095" into Finance. Prepped 2: a draft reply to a client is in Gmail, and a research note is in the to-do's notes. **Next: call the accountant (10 min).**

![Today list before and after triage](docs/img/before-after-today.svg)

### 2. Turn meetings into to-dos

> **You:** After each meeting, add my action items to my Things Inbox, tagged meeting, with the takeaways in the notes.
>
> **Claude:** Checked 2 meetings. Added 3 to-dos: "Send Sam the 2027 budget sheet", "Share the analytics login", "Book follow-up for Jan 8". Skipped 1 meeting already synced.

![A to-do created from a meeting, with takeaways in the notes](docs/img/meeting-todo.svg)

### 3. Clean up the Inbox

> **You:** Look at my Inbox. Move each to-do into the project it belongs to. Leave the unclear ones and list them.
>
> **Claude:** Moved 9 of 12. Left 3 for you: "call Jo", "1pm thing", "upload new". Here's why each was unclear...

### 4. Plan my morning

> **You:** What's due this week, what's overdue, and what can I knock out before noon?
>
> **Claude:** 2 overdue, 5 due by Friday. Before noon: 3 quick ones (15 min total)...

![Morning plan in Claude](docs/img/morning-plan.svg)

> **If Things MCP is useful to you, [buy me a coffee](https://buymeacoffee.com/paul2d).**

## Requirements

- A Mac with Things 3 installed and **running before you launch your LLM client**. Native checks used Things 3.23.3 and 3.23.4.
- A client that supports the chosen connection. The packaged local route uses Claude Desktop; remote use depends on your ChatGPT account's available plugin and tunnel features.
- macOS Automation permission to control Things when requested.
- For remote access, the Mac must remain awake, online, and signed in.

Things and client subscriptions are separate products. This repository does not include Things, a subscription, or a vendor runtime license grant.

## Other clients

### ChatGPT browser chats

1. **Open Things 3 on your Mac before opening ChatGPT.** Follow [ChatGPT setup](docs/CHATGPT.md) to connect a private tunnel on your Mac to your own account. First-time setup is currently an advanced installation.
2. Enable **Allow changes from remote connections** in the extension settings and select **Save** if you want to manage tasks through the tunnel.
3. Start a new conversation with the connection enabled and ask it to check the Things MCP connection. After setup, the background connection starts at login and does not need an open Terminal.

Other clients can use the standard local MCP transport. See [other MCP clients](docs/OTHER-CLIENTS.md). A model needs a client that supports tools; support for MCP alone does not guarantee compatibility with every host.

## Your data and permissions

Task content requested in a conversation is shared with that client and its provider. The bridge does not collect Things Cloud credentials, write to the Things database, or provide a shell tool. No telemetry destination is bundled.

Writes require your local grant. Moving a task to Things’ recoverable Trash requires an additional permission so you can allow editing without allowing deletion. Every mutation checks permission and uses a durable request ID. Native task edits verify the exposed result in Things. URL tools report dispatch separately and do not claim a verified result. Edits also require the current item revision. Uncertain writes are never automatically repeated with a new request ID. These checks reduce duplicate and stale edits; Things automation is not transactional and cannot promise automatic rollback.

Local and remote connections share the same permission store, write lock, and request journal. See [Security](SECURITY.md) for the trust boundary and private vulnerability reporting.

## Explore the project

| Guide | What you will find |
| --- | --- |
| [Installation](packaging/INSTALL.md) | Step-by-step setup, permissions, updates and removal |
| [Capabilities](docs/CAPABILITIES.md) · [Full scope](docs/FULL-SCOPE.md) | Available fields, read-back limits and unsupported operations |
| [Privacy](docs/PRIVACY.md) · [Security](SECURITY.md) | Data handling, trust boundaries and private vulnerability reporting |
| [Verification](VERIFICATION.md) · [Changelog](CHANGELOG.md) | Tested environments, remaining checks and release history |
| [Contributing](CONTRIBUTING.md) · [Maintainer wiki](almanac/README.md) | Development setup and architecture |

## Support and contribution

- For a bug or feature request, [open an issue](https://github.com/mathiswrong/Things-MCP/issues) with versions and a synthetic example. Keep task contents and credentials out of reports.
- To contribute, follow [Contributing](CONTRIBUTING.md). Developers can run the tests without Things, provider accounts, or personal configuration.
- Financial support is optional and does not unlock features.

> **If Things MCP is useful to you, [buy me a coffee](https://buymeacoffee.com/paul2d).**

Things MCP is an independent project. Product names identify compatibility; the project is not affiliated with or endorsed by the named vendors. Released under the [MIT License](LICENSE). You may use, modify, and redistribute the code, including commercially, provided you retain its copyright and license notice. The software is provided without warranty. Third-party notices apply to their respective dependencies.
