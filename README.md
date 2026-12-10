# Orca skill — teach your agent everything Orca can do

A drop-in skill that gives an AI coding agent (Claude Code and compatible agents) a complete, plain-English map of **Orca** — the agent development environment — plus recipes for using every part of it. One agent or a whole team, it works the same.

---

## Why this exists

Orca is genuinely powerful. A Kanban board, isolated task sandboxes (worktrees), multi-agent orchestration with real approval gates, a built-in scheduler, an embedded browser, mobile emulators, and shareable links, all of it driven by a command-line tool with **434 commands** (as of Orca 1.4.304).

That power comes with a catch: **the full surface is buried.** `orca --help` doesn't even list all of it (some of the best commands only show up in the machine schema). If you're a career developer, you'll dig through it. If you're not — if you're a self-taught builder who leans on an AI agent to do the heavy lifting — a lot of what Orca can do stays invisible, and you never use it.

This skill fixes that from the other end. Rather than asking *you* to learn 434 commands, it teaches **the agent** the full surface, so:

- **The agent can actually use all of Orca on your behalf** — not just the handful of features it stumbled into.
- **The agent can explain what Orca offers, in plain words, as it goes** — so you learn the tool by watching it work, instead of reading docs.
- **Orca becomes approachable for non-developers.** You describe what you want; the agent knows which Orca feature does it and drives it for you.

Yes, Orca already has a CLI. This isn't a replacement for it — it's the layer that makes the CLI *usable through an agent*, and keeps a human in the loop the whole time.

---

## What's inside

- **`SKILL.md`** — the guide the agent loads: the core pattern (dispatch work, then gate on human approval), the "always pull the live command list" rule, plain-English recipes for every job, and the high-value features people miss.
- **`reference/capability-map.md`**: the full map of all 434 commands, grouped by area, with one plain line each.

## How it works

- **It never goes stale.** The skill tells the agent to pull Orca's own live command schema (`orca agent-context --json`) rather than trust a snapshot. When Orca updates, the agent re-reads the real surface. The bundled map is a convenience snapshot; the live schema always wins.
- **Human stays in control.** The recommended pattern moves work across a board (Todo → In progress → In review → Done) and **nothing reaches Done without your explicit approval.** For multi-agent runs, it uses Orca's real built-in decision gates so an agent pauses and waits instead of pushing risky changes through unattended.
- **Scales down and up.** A single agent uses the board, worktrees, browser, emulators, automations, and sharing. Add more agents and you get the orchestration layer (task dependencies, dispatch, gates) on top. Solo users just skip that section.

## Install

Drop the folder into your agent's skills directory:

```bash
# Claude Code example
cp -r orca ~/.claude/skills/
```

The agent picks it up automatically and loads it when a session is working in Orca. That's it.

## Use

Once installed, just talk to your agent normally: "put this on the board," "spin up a room for this task," "schedule this to run every morning," "share this page as a link," "what can Orca actually do?" The agent knows the commands and drives them — and tells you what it's doing as it goes.

For the current, authoritative command list at any time:

```bash
orca agent-context --json     # every command Orca supports, live
orca skills list              # Orca's own bundled agent guides
```

---

## Credit & license

Built by mapping Orca's own `agent-context` schema and bundled agent guides into an agent-friendly reference. Shared as a community resource. Pull the live schema for the current truth.

MIT — use it, fork it, improve it.
