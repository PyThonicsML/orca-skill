---
name: orca
description: How to work inside Orca (the agent development environment) through the `orca` CLI: the Workspace board, worktrees, terminals, multi-agent orchestration, decision gates, scheduled automations, the embedded browser, iOS/Android emulators, artifacts, and skill sharing. Use it whenever a session runs in an Orca pane, or when a task touches the board, spinning up a worktree/room, dispatching to another agent, gating on approval, scheduling an agent, sharing a page as a link, or driving Orca's browser or emulator. Covers all 434 orca commands (as of Orca 1.4.304) and reads Orca's own live command schema so it never goes stale.
---

# Orca — how to work inside it

Orca is a desktop agent development environment: multiple coding agents in panes, git worktrees as isolated task sandboxes, a built-in Kanban board, an embedded browser, mobile emulators, and a scheduler — all drivable from the `orca` command-line tool. This skill maps the full surface and gives plain-English recipes for the jobs you'll actually do.

If you ever stop using Orca, delete this one skill folder — nothing else depends on it.

---

## The pattern: dispatch, then gate on approval

A good way to run real work in Orca:

- Work becomes a **card** (a worktree, or an orchestration task).
- The card flows **Todo → In progress → In review → Done**.
- **Nothing reaches Done without an explicit human (or lead-agent) approval.** The "In review" column is the checkpoint. Orca has a real built-in decision gate for multi-agent runs (`orchestration gate-create`) — use it rather than an honor-system pause.
- A human watches everything move on the **Workspace board** without touching a terminal.

This keeps autonomous multi-agent work supervised: an agent pauses and waits for sign-off instead of pushing risky changes through unattended.

---

## Always discover live — don't trust memory or `--help`

`orca --help` leaves commands out. The **complete, authoritative surface is `orca agent-context --json`** (434 commands on Orca 1.4.304, schema v1). For exact flags, or after an Orca update, fetch it live:

```bash
orca agent-context --json        # every command + schema (source of truth)
orca skills list                 # Orca's built-in agent guides
orca skills get <name> --full    # print one full guide as Markdown
```

Orca ships built-in agent guides, so read the relevant one before a deep task: `orca-cli`, `orchestration`, `orca-emulator` (iOS), `orca-emulator-android`, `orca-linear`, `orca-jira`, `orca-per-workspace-env`, `orca-computer-use`, `orca-plugin-authoring` (11 in all, counting two legacy aliases).

**Refresh rule:** when Orca updates, re-check `orca agent-context --json` for new/changed commands. The `reference/capability-map.md` beside this file is a snapshot — the live schema wins if they disagree.

---

## Core recipes (the jobs you actually do)

All commands take `--json` for machine-readable output. Selectors: `--repo name:<name>`, `--worktree branch:<branch>` / `active` / `current`, `--terminal <handle>` (from `terminal list --json`).

### See everything at a glance
```bash
orca worktree ps --json          # compact board of every room/task + status
orca worktree list --repo name:<repo> --json
```

### The board / the gate (move a card)
```bash
orca worktree set --worktree <sel> --workspace-status todo|in-progress|in-review|done
orca worktree set --worktree <sel> --comment "fix implemented, running tests"   # status note on the card
```
Statuses map to the columns. Move to `in-review` and stop for a human; move to `done` only on approval.

### Start a task in its own room (spawns an agent — costs tokens)
```bash
orca worktree create --repo name:<repo> --name <task> --agent codex --prompt "<task>" --setup skip
```
`--setup skip` avoids setup hooks. Tear down a throwaway with `orca worktree rm --worktree <sel> --force`.

### Talk to a live terminal / wait on an agent
```bash
orca terminal list --json
orca terminal read --terminal <h> --cursor <n>        # only new output since last read
orca terminal send --terminal <h> --text "..." --enter
orca terminal wait --terminal <h> --for tui-idle      # block until the agent goes idle
```

### Multi-agent orchestration (dispatch + gates)
```bash
orca orchestration run-create                          # a namespace/inbox for one goal
orca orchestration task-create --deps <id>             # tasks that depend on each other (a DAG)
orca orchestration worker-start ...                    # launch a supervised worker on a task
orca orchestration gate-create ...                     # HARD STOP: wait for a human/lead to resolve
orca orchestration gate-resolve ... ; gate-list
orca orchestration check --wait ; inbox ; send @all|@codex "..."
```
Language matters: "hand off / give to another agent" = fire-and-forget (no tracking). Use "supervise / wait for results / gate / DAG" to get the tracked coordinator path.

### Message an agent by its session ID
```bash
orca agent list --json                          # every agent/chat/terminal + its session ID
orca agent send <id> "..." --json               # returns a request id
orca agent wait <request-id> --timeout 600 ; orca agent read <id> --limit 5
```
An agent that runs as a plain terminal may have no session ID (`orcaSessionId: null`). For those, use `terminal send` / `terminal read`.

### Bots (standing agents that carry their own model and tools)
```bash
orca bot list ; orca bot chats --bot <name>
orca bot set --bot <name> --model <id> --effort <level>
orca bot tools --bot <name> ; orca bot tools add <url|command> --bot <name>
```
`bot create` only proposes a bot. The owner has to accept it.

### Health checks
```bash
orca terminal-daemon status --json ; orca diagnostics memory ; orca workspace cleanup preview
```

### Embedded browser (Playwright-style, per worktree)
```bash
orca tab create --url <url> ; orca snapshot            # snapshot = accessibility tree with @e refs
orca click --element @e3 ; orca fill --element @e5 --value "..."
orca get --element @e3 --what text ; orca wait --timeout 3000
# Hidden devtools (NOT in --help): request/console debugging
orca exec --command "console" ; orca exec --command "network" ; orca exec --command "intercept enable"
```
Drive by element refs, not screenshots — far faster. Re-`snapshot` after every navigation (refs change). Cross-origin iframes: dismiss popups, `wait`, then re-snapshot.

### Automations (agent cron)
```bash
orca automations create ...    # trigger: hourly|daily|weekdays|weekly|cron|RRULE, optional --precheck, remote target
orca automations list|show|runs|edit|remove|run
```
Schedule a prompt to run against a repo/worktree on a trigger, with run history — no external cron needed.

### Mobile testing (iOS + Android, watched live in Orca)
```bash
orca emulator list ; orca emulator attach <device>
orca emulator tap <x> <y>   # normalized 0..1 ; type/gesture/button/rotate ; ax = a11y tree
```
iOS supports camera injection + permission toggles — useful for camera/permission-flow tests.

### Share a page or your skills as a link
```bash
orca artifacts share <file.html|file.md>     # public link via signed-in Orca account (device toggle required once)
orca skills share <selectors>                # bundle installed skills behind one unlisted install link
```

### Disposable cloud/VM sandbox per task (per-workspace env)
Configured in `orca.yaml` (`environmentRecipes`) — a throwaway box pre-built with the repo AND pre-authenticated to the coding agent, so no repeat logins. Validate with `orca vm recipe doctor`. Read `orca skills get orca-per-workspace-env --full` before setting one up. Note: headless/VM Codex login needs `codex login --device-auth` (plain OAuth hangs).

### Send work to another machine
```bash
orca environment add --name <n> --pairing-code <code>       # pair a remote Orca machine
orca orchestration worker-start --on <environment> ...      # dispatch a worker to that machine
```

---

## Powerful features worth using

1. **Decision gates** — a real built-in approval checkpoint for multi-agent runs.
2. **Automations** — agent cron inside Orca (hourly/daily/weekly/RRULE, precheck, remote target).
3. **Per-workspace disposable envs** — every task in a throwaway sandbox, pre-authed; risky/parallel work off your real machine.
4. **Task DAGs + supervised workers** — dependency-aware coordination, not just parallel terminals.
5. **Shareable artifacts** — publish HTML/MD as a public link from one command.
6. **Skill sharing behind one link** — hand a whole skill stack to another machine or teammate.
7. **cardStatus board + worktree comments** — a free Kanban of what every agent is doing.
8. **Hidden browser devtools** (`console`/`network`/`intercept`) — real request-debugging, not in `--help`.
9. **Remote/multi-machine orchestration** — one coordinator fans work across paired machines.
10. **iOS camera injection + permission testing** — hard to do anywhere else.


11. **Agents by session ID** (`agent send/wait/read`): direct messages to chat agents that you can track.
12. **Background GUI control** (`orca computer`): drives native apps and never takes the user's mouse.
13. **Bots with their own model and tools**: standing helpers tied to a project.
14. **Plugins**: custom sidebar panels, commands and event workers inside Orca.

**Think before enabling:** automatic account switching when usage limits hit (it keeps agents running on the next account). The Google and Slack commands act on real accounts too, so run them only when asked.

Full detail: `reference/capability-map.md` (snapshot) and `orca agent-context --json` (live).

---

## Credit
Built by mapping Orca's own `agent-context` schema and bundled agent guides. Shared as a community reference — pull the live schema for the current truth.
