# Orca CLI — Full Capability Map

**Schema:** `orca agent-context --json` → schemaVersion 1, **234 commands** as of the September 2026 snapshot (434 as of 1.4.304, see the update at the bottom), grouped into
**~20 command areas** (worktrees, terminals, orchestration, browser automation, mobile
emulator, computer-use, linear, artifacts, automations, skills, environments/hosts/accounts,
projects/repos, files, per-workspace envs). Orca ships **8 built-in agent skill guides**:
`orca-cli`, `orchestration`, `orca-emulator` (iOS), `orca-emulator-android`, `orca-linear`
(= `linear-tickets`, legacy alias), `orca-per-workspace-env`, `computer-use`.

---

## 1. Worktrees — disposable git checkouts, each with its own agent

Orca manages git worktrees like "task folders." Each one is a full separate checkout with
its own branch, its own terminal(s), its own browser tabs, and a status card.

- `worktree create` — spin up a new checkout + branch, optionally with an agent (claude/codex/
  cursor/grok/etc.) already running in it and a starting prompt. This is "spawn an agent to
  work on X in its own sandboxed folder."
- `worktree list / show / current / ps` — see all your worktrees, what's in one, which one
  you're standing in, or a compact status board of everything at once (`ps` = quick health
  check across every parallel task).
- `worktree set` — update the card: display name, a short status comment ("fix implemented,
  running tests"), which Linear issue it's tied to, or its board column (todo/in-progress/
  in-review/completed — **this is a literal Kanban board built into Orca**).
  **Parent/child lineage** — worktrees can be marked as children of other worktrees or of a
  "folder" grouping, so related work stays visibly connected.
  **cardStatus board** — same thing, worked from the CLI as your board columns.
- `worktree rm` — tear it down (removes git worktree + branch if safely merged).

## 2. Terminals — controlling live shells/agents inside a worktree

- `terminal create/list/show` — spin up a new pane/tab, see what's running.
- `terminal read` — pull output. Supports `--screen` (rendered frame, not raw stream — matters
  for TUIs that repaint) and `--cursor` (only new output since last read, so you can poll
  cheaply).
- `terminal send` — type into a live terminal (with `--enter` to submit).
- `terminal wait --for exit|tui-idle` — block until a command finishes or an agent goes idle
  (waiting for input) — lets you script "wait for Claude to finish, then read its output."
- `terminal split/switch/rename/close` — pane management, same idea as tmux but Orca-native.

## 3. Orchestration — multi-agent coordination (30 commands, the deepest area)

This is Orca's system for running **several agents together on one goal** with real state
tracking, not just "open three terminals and hope."

- **Runs** — a namespace/inbox for a piece of work (`run-create`, `run-list`, `run-use`).
- **Tasks** — individual work items with statuses (`pending → ready → dispatched → completed/
  failed/blocked`), and they can **depend on each other** (`task-create --deps`), i.e. a real
  **task DAG** — "don't start B until A finishes."
- **Dispatch** — assign a task to a specific agent/terminal (`dispatch`, `worker-start`).
  `worker-start` is the "one command to launch a supervised sub-agent" — you say which task,
  which worktree, which agent/model, and Orca handles readiness + tracking.
- **Messaging** — agents can `send` typed messages to each other or groups (`@all`, `@codex`,
  `@worktree:<id>`), `ask` a blocking question and get a `reply`, send heartbeats, escalate
  problems, or report `worker_done` when finished.
- **Decision gates** (`gate-create` / `gate-resolve` / `gate-list`) — a coordinator can put a
  hard stop in the DAG: "don't proceed past this point until a human or lead agent explicitly
  resolves this question." This is a built-in approval checkpoint for multi-agent pipelines.
  Different from `ask` (agent-to-agent) — gates block a *task*, not just a message.
  supervision loop (`worker-start` → `check --wait` → `worker-release`), including remote
  execution on another paired machine (`--on <environment>`), model/effort selection per
  worker, and safe cleanup (`worker-release`/`worker-retain`/`worker-stop`/`worker-abandon`).
- **Nested workers** — a dispatched worker can itself dispatch sub-workers, up to a
  configurable depth (`Settings → Orchestration → Nested worker depth`, default 1 generation).

## 4. Automations — scheduled agent runs (cron for AI agents)

- `automations create` — schedule a prompt to run against a repo or an existing worktree on a
  trigger: `hourly`, `daily`, `weekdays`, `weekly`, a cron expression, or an RRULE string.
  Can run on a fresh worktree each time or reuse an existing one/session.
  Supports a `--precheck` command (skip the run if some condition isn't met) and can target a
  remote/paired machine.
- `automations list/show/edit/remove/run/runs` — manage and inspect the schedule + run history.

This is literally "set an agent to check something every morning at 9am and report back" —
no external cron job, no separate script, built into Orca.

## 5. Artifacts & Skill Sharing — one-click public links

- `artifacts share/update/unshare/list/delete` — publish an HTML or Markdown file as a **public
  shareable link** through your signed-in Orca account (gated behind a device setting the
  human must turn on once). Good for sending a built report, dashboard, or doc to someone
  outside Orca without hosting anything yourself.
- `skills share` — bundle one or more of your **installed** skills and publish them behind
  **one unlisted link** other people can install from — a one-command way to hand your whole
  skill setup to a teammate (also gated behind an explicit permission toggle).
- `skills list/get/install/update/installed` — browse Orca's bundled skill guides, print one
  full guide as Markdown, or install/update skills globally via the community skills CLI.

## 6. Per-Workspace Environments — disposable cloud/VM sandboxes per task

Not just local worktrees — Orca can provision a **fresh, disposable remote runtime** (a cloud
sandbox, a VM, or SSH host) for each workspace, then tear it down when done. Configured via an
`environmentRecipes` entry in `orca.yaml` plus provider-specific lifecycle scripts.

- Four setup phases: prerequisites (cloud account/CLI/scope) → **base snapshot** (a reusable
  image with your tools + repo pre-built, snapshotted once) → **agent-auth snapshot** (log the
  coding agent into its account once, inside the sandbox, then snapshot again so every future
  workspace boots pre-authenticated) → a small state file threading ids between phases.
  after phases (create/suspend/resume/destroy) run fast off that pre-built, pre-authenticated
  image.
- `vm recipe doctor` — validate the recipe (dry-run by default; `--provision`/`--connect` to
  actually spin one up and self-test).
- Two connection modes: the sandbox runs its own `orca serve` and Orca pairs to it, or Orca
  dials in over plain SSH.

This means: "give every AI task its own throwaway cloud machine, pre-loaded with your repo
and already logged into Claude/Codex, that spins up in seconds and vanishes after."

## 7. Browser Automation — controlling Orca's embedded browser tabs

A full Playwright-style toolkit built into the CLI, scoped per-worktree:

- **Navigation/tabs:** `tab create/list/switch/close/show/current`, `goto`, `back/forward/
  reload`. **Profiles**: `tab profile create/list/set/show/clone/use-default/delete` — separate
  logged-in sessions per tab (e.g. one profile logged into a client's admin, another logged
  into your own) that can be cloned across tabs.
- **Inspect/interact:** `snapshot` (accessibility tree with stable element refs like `@e3`),
  `click/fill/type/select/check/uncheck/hover/focus/drag/upload/dblclick/scrollintoview`.
- **Reading results:** `get` (text/html/value/url/title/count/box), `is` (visible/enabled/
  checked), `find` (locate by role/text/label).
- **Waiting:** `wait` on element, text, URL substring, load state, or a JS condition —
  avoids brittle sleep-based scripts.
- **Diagnostics (not in `--help`, only in the full schema):** `capture start/stop`, `console`
  (captured console logs), `network` (captured requests), `intercept enable/disable/list`
  (pause and inspect requests before they complete). This is a real devtools-grade debugging
  surface most people don't know is there.
- **State/storage:** `cookie get/set/delete`, `storage local/session get/set/clear`.
- **Environment spoofing:** `set device` (emulate a phone), `set media` (dark mode/reduced
  motion), `set headers`, `set credentials` (HTTP auth), `set offline`, `geolocation` override.
- **Output:** `screenshot`, `full-screenshot` (full page, beyond viewport), `pdf` (export tab
  as PDF), `highlight` (visually mark an element), `download` (click something and save the
  file), `eval` (run raw JS), `exec` (raw passthrough command).
- **Mouse/keyboard primitives:** `mouse move/down/up/wheel`, `keypress`, `inserttext` (paste
  without firing key events — useful for inputs that fight normal typing), `select-all`.

## 8. Mobile Emulator — iOS + Android, driven from the CLI, watched live in Orca

Two parallel skills, same `orca emulator` command family:

- **iOS (`orca-emulator`, macOS only)** — wraps the open-source `serve-sim` tool. Streams the
  real simulator framebuffer into Orca's own pane (60fps H.264) while you drive it.
  `attach` (start/target a device), `tap` (normalized 0–1 coords), `type`, `gesture` (raw
  multi-point touch sequences — swipes, pinches, drags), `button` (home/side button/etc.),
  `rotate`, `ax` (accessibility tree dump), `exec` (raw serve-sim passthrough), `kill`.
  Also supports **camera injection** (feed a placeholder image, webcam, or looped video into
  the simulator's camera) and permission grant/revoke — genuinely useful for testing camera
  flows or permission-prompt UX without touching a real device.
- **Android (`orca-emulator-android`, cross-platform)** — shells out to the real Android SDK
  (`adb`/`emulator`/`avdmanager`). `devices` (list AVDs + physical devices), `install` (APK),
  `launch` (app by package), `permissions` (grant/revoke runtime perms), `logcat` (one-shot log
  dump), `ax` (uiautomator accessibility tree), plus the same tap/type/gesture/button/rotate
  primitives as iOS. Visual streaming pane is "in development" — for now you watch Android
  Studio's own emulator window while driving input from the CLI.

## 9. Computer-Use — native OS/window-level control (not Orca-scoped)

For apps *outside* Orca's own browser/editor — Chrome, Safari, other native apps.
`computer capabilities/permissions/list-apps/list-windows/get-app-state` (accessibility
snapshot of any app), `click/drag/scroll/hotkey/press-key/type-text/paste-text/set-value/
perform-secondary-action`. Distinct from the built-in browser tools — use this only when the
task needs true OS-level control (focus, menus, native dialogs, coordinates).

## 10. Linear — 27 commands, full ticket lifecycle from the terminal

Read, triage, and move Linear tickets without leaving the agent session:
`linear issue` (full context for the current/linked ticket), `linear list` / `list-issues`
(MCP-compatible filtered search with pagination), `linear search`, `linear create` /
`save-issue` (create or update, supports stdin for long bodies via `--body-file -`),
`linear comment add`, `linear attach` (link a PR/MR to a ticket), `linear status set`,
`linear assignee/priority/estimate/due-date/label set|clear`, `linear relation add/remove`
(link tickets to each other), `linear team list/labels/members/states`, `linear project list`.
This effectively makes Linear a native part of the agent's task loop — an agent can read its
own ticket, do the work, comment progress, attach the PR, and move the status, all from one
CLI.

## 11. Accounts, Hosts, Environments, Projects, Repos, Files — plumbing

- `account add/list` — sign in a managed Claude or Codex account on this Orca host (device-auth
  flow for Codex so sign-in can happen on a different machine — handy for headless boxes).
- `host list` — every machine this Orca install can target (local, paired SSH targets, paired
  Orca servers) and how to address each.
- `environment add/list/show/rm` — save a remote Orca runtime from a pairing code so you can
  target it later (`--host runtime:<id>` on other commands) — this is how multi-machine/
  multi-agent-farm setups get wired together.
- `project` / `repo` commands — register repos, set default base branches for new worktrees,
  search branch/tag refs, and manage "project host setups" (make a project available on a
  specific machine by cloning or importing an existing folder).
- `file open/diff/open-changed` — open a file or its diff directly in Orca's editor, or open
  every git-changed file at once (diff or edit mode) — handy for a quick "show me everything
  that changed" from the CLI.

---

# ⭐ High-value features often overlooked

Ranked by value vs. how often they go unused.

1. **Decision gates in orchestration** (`orchestration gate-create/resolve/list`) — a real
   approval checkpoint baked into a multi-agent task DAG: an agent can block on "wait for a
   human/lead to explicitly say go" mid-pipeline. Valuable because it turns "agent went off
   and did something risky unsupervised" into "agent paused and waited for sign-off" — a supervision checkpoint enforced in-tool for multi-agent runs.

2. **Automations = built-in agent cron** (`automations create` with hourly/daily/weekly/cron/
   RRULE triggers, `--precheck` gating, remote-machine targeting) — no external launchd/cron
   job needed; Orca itself can wake an agent, run a prompt against a repo, and log the run
   history (`automations runs`). Good for any recurring agent job you would otherwise run via external cron — schedule and run it from inside Orca instead.

3. **Per-workspace disposable cloud/VM environments** (`environmentRecipes` in `orca.yaml`,
   `vm recipe doctor`) — every task gets its own throwaway sandbox, pre-built with tools/repo
   AND pre-authenticated to the coding agent (login happens once during snapshot setup, never
   again). This is the difference between "run risky/parallel agent work on your primary machine"
   and "run it in a disposable box that vanishes after," with none of the per-run auth friction.

4. **Task DAGs + supervised worker loop** (`orchestration task-create --deps`, `worker-start`,
   `check --wait`) — real dependency-aware multi-agent coordination (B waits for A), with
   typed messages, heartbeats, and clean worker teardown (`worker-release`). This is the
   difference between "three terminals running in parallel, hoping" and an actual coordinator
   pattern with completion tracking and DAG ordering.

5. **Shareable artifacts** (`artifacts share`) — publish an HTML/Markdown file as a public link
   straight from the CLI through the signed-in Orca account, no separate hosting step. Useful
   for handing a finished report/dashboard to someone who isn't in Orca — one command instead
   of standing up a page elsewhere.

6. **Skill sharing behind one link** (`skills share`) — bundle installed skills and publish them
   as one unlisted install link. If a team ever wants to hand its skill stack to another
   machine, teammate, or a fresh install, this is a one-command distribution mechanism instead
   of manually copying files.

7. **Worktree comments + cardStatus board** (`worktree set --comment`, `--workspace-status`) —
   agents are expected to post short status updates at checkpoints ("fix implemented; running
   tests") and move a Kanban-style card through todo/in-progress/in-review/completed. A visible
   board of what every parallel agent is doing, for free, without a separate PM tool.

8. **Browser devtools surface hidden outside `--help`** (`capture start/stop`, `console`,
   `network`, `intercept enable/disable/list`) — request interception (pause requests before
   they complete) and full console/network capture on Orca's embedded browser. These commands
   don't even show up in `orca --help`'s browser section — only the full JSON schema reveals
   them. Real debugging power for agents driving the built-in browser.

9. **Remote/multi-machine orchestration** (`orchestration worker-start --on <environment>`,
   `environment add` from a pairing code) — dispatch a worker to run on a *different, paired*
   Orca machine, not just locally. Lets one coordinator fan work out across multiple physical/
   virtual machines while staying the single source of truth for the Run and its Tasks.

10. **iOS camera injection + permission testing** (`emulator exec "camera ..."`, `emulator
    permissions`) — feed a placeholder image, webcam, or looped video into a simulator's camera
    and grant/revoke permissions on demand. Niche but genuinely hard to replicate outside Orca;
    valuable the moment any project needs to test a camera or location-permission flow.

# Surprises

- **Hidden browser commands not listed in `--help` at all.** `capture`, `console`, `network`,
  `intercept`, `cookie`, `geolocation`, `full-screenshot`, `pdf`, `claude-teams` only appear in
  the full JSON schema (`agent-context --json`), not the human help text — the CLI is
  materially bigger than what `orca --help` advertises.
- **`orca claude-teams`** — a dedicated command to start Claude Code's native Agent Teams mode
  inside an Orca terminal, opening teammates as native Orca splits automatically. Not mentioned
  anywhere in `--help`'s command groups.
- **Legacy orchestration migration is a whole subsystem of its own** — Orca has a formal
  protocol for adopting pre-update orchestration state into the new Run/Task/Dispatch model
  (`[LEGACY COMPATIBILITY]`, `[LEGACY RECOVERY REPLAY]`, `run-use --takeover-legacy`), including
  a two-step commit/resume flow on packaged Windows. Shows this has been through at least one
  breaking architecture change and Orca cares a lot about not losing in-flight agent work
  across it.
- **Nested worker depth is a tunable setting, not a hard wall** — `Settings → Orchestration →
  Nested worker depth` controls how many generations of sub-dispatch are allowed (default 1: a
  coordinator's workers can't spawn their own workers). It's explicitly a guardrail, not a
  security boundary — a determined caller could route around it by declaring another
  terminal's handle.
- **Full ownership handoff vs. supervised orchestration is a hard-coded language distinction**
  the skill guides enforce: "hand off / give this to another agent" defaults to *fire-and-
  forget*, never creating tracked task/dispatch state, while only explicit words like
  "supervise / monitor / wait for results / DAG / decision gate" trigger the tracked
  orchestration path. Worth knowing so the team phrases requests deliberately.
- **`worker-release` is idempotent and safety-scoped** — it will never close a setup terminal,
  a configured default tab, a reused/pre-existing terminal, or a user-taken-over terminal, even
  by accident; only the exact terminal Orca itself created for that settled worker.
- **Codex device-auth is required in headless/VM contexts** — plain OAuth login binds a
  loopback callback port the remote host can't reach and just hangs; per-workspace-env setup
  explicitly calls this out and requires `codex login --device-auth` instead.

---

# Update: Orca 1.4.304 (December 2026), now **434 commands**

Source: `orca agent-context --json` on Orca 1.4.304 (schema v1), together with the release notes from 1.4.273 to 1.4.304.
Everything above still holds. The areas below are the ones that are new since the 234-command snapshot.
Built-in guides now number **11** (`orca skills list`). The new ones are `orca-computer-use` (was `computer-use`), `orca-jira`
(+ legacy `jira-tickets`) and `orca-plugin-authoring`.

## 12. Agents by session ID (12 commands)
- `agent list`: shows every agent, chat and terminal with its Orca session ID.
- `agent send <id> <text>` returns a request id → `agent wait <request-id>` → `agent read <id>`. Send a message, wait for that turn to finish, then read the reply.
- Note: an agent that runs as a plain terminal may show `orcaSessionId: null`. For those, keep using `terminal send` / `terminal read`.
- `agent launch` (starts an agent in a workspace, as a chat or terminal), along with `agent installed`, `agent models`, `agent hooks on|off|status`.
- You can switch a chat to another installed agent partway through the conversation, right from the composer.

## 13. Bots: standing agents with their own model, tools and chats (25 commands)
- `bot list`, `bot chats --bot <name>`, `bot chats open`.
- `bot create` only PROPOSES a bot as a card. It exists once the owner accepts.
- `bot set --bot <name> --model <id> --effort <level>`: sets the model and reasoning effort per bot.
- `bot tools` / `bot tools add <url|command> --bot <name>` / `connect` / `rm`: manage a bot's own MCP servers.
- `bot reply` (answers in the issue/PR/thread that woke the run), plus `bot connectors`, `bot google-setup …`, `bot composio …`,
  `bot import …` (brings bots over from other apps, leaving secrets out).
- A bot can be linked to a project. The Activity inbox (Settings → Experimental → Activity Center) gathers every "Needs you".

## 14. Google Workspace + Slack from the CLI (50 commands)
- `google connect|status|default|disconnect|bot`.
- `gmail search|read|draft|send|label|archive|mark-read` · `calendar list|get|create|update|delete|respond|suggest-time`
  · `drive search|list|read|upload|mkdir|move|share` · `docs create|read|append|replace|comment` · `sheets create|read|write|append|upsert`.
- `slack post|read|find|edit|delete|react|pin|attach|canvas|list|scheduled|check`: acts as a bot.
- These touch real accounts, so have the agent run them only when the person asks.

## 15. Background GUI control: `orca computer` (16 commands)
- Drives a native app window without taking the user's mouse or keyboard, and without bringing it forward (where the OS allows):
  `list-apps`, `get-app-state` (accessibility snapshot), `click`, `type-text`, `paste-text`, `hotkey`, `scroll`, `drag`, `set-value`, `wait`, `launch-app`.
- Guide: `orca skills get orca-computer-use --full`. Use it only when no CLI, API or file path can do the job.

## 16. Plugins: extend Orca itself (30 commands)
- `plugin create`, `plugin dev load|watch|reload|inspect`, `plugin check|test|shot|validate`, `plugin install|enable|update|uninstall`, catalogs, `plugin system on|off`.
- It covers themes, sidebar panels (HTML/TSX), palette commands, and Node workers that respond to workspace and agent events.
- `plugin enable` for code needs `--approve`. Both `check` and `test` run unsandboxed. Read third-party plugin code before you install it.

## 17. Accounts, servers and health
- `account add|list|select|rm`: managed agent accounts (claude/codex/opencode/devin). Automatic account switching on usage
  limits (Claude, then Codex + Antigravity terminals) is a Settings toggle and is off by default. If you have a spend or usage cap
  you care about, think before turning it on.
- `auth login|status|logout`, `host list|name|rm`, `pair` / `pair devices|revoke`.
- `serve` / `serve service install|status|uninstall`: a headless Orca server as a self-restarting background service, while
  `environment status|update|rollback|recover|stop` manage the remote servers.
- `terminal-daemon status|restart`, `diagnostics memory`, `profile state exports|rollback`: health and recovery.
- `workspace cleanup preview|run|report`: always preview before anything is removed.
- Also: `mcp list`, `speech openai-key …`, `file open|diff|open-changed`, `reference add|list|find|remove`, `chat rename`,
  `clipboard read|write`, `dialog accept|dismiss`, `capture start|stop`, `storage local|session …`, `extension list|reload`,
  `project setup-*`, `jira …` (21).

## Behavior changes worth knowing
- 1.4.300: if Homebrew or a Linux package manager replaces Orca while it runs, Orca restarts into the new version rather than showing a black window.
- 1.4.296: the Rust terminal host is on by default. 1.4.299: you can approve `orca.yaml` scripts in Project Settings.
- 1.4.300: workers on paired computers keep the permission setting you saved.
