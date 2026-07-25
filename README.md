# mybot

A build-it-from-scratch AI agent, developed in 18 incremental steps.

> **This project follows the [Build Your Own OpenClaw](https://build-your-own-openclaw.kiyo-n-zane.com/) tutorial by [Zane Chen](https://github.com/czl9707)** ([source repository](https://github.com/czl9707/build-your-own-openclaw), MIT). The 18 step issues in this repo are derived from that guide. This is a personal learning implementation — see [Acknowledgements](#acknowledgements).

`mybot` starts as a bare chat loop and grows — one reviewable step at a time — into a multi-agent, event-driven assistant with tools, skills, persistence, scheduled jobs, and multi-platform channels. The audience is engineers who want to understand *how* an agent runtime actually works rather than wire one together from a framework. Each step is tracked as a GitHub issue with a stated goal, the key components it introduces, and a runnable "try it out" check, so progress is measurable: **18 steps, 0 complete.**

> **Project status: pre-implementation.** The repository currently contains project scaffolding only (`uv` project metadata and a placeholder `main.py`). No agent code has been written yet. Everything under [Architecture](#architecture) describes the **target** design specified across the step issues; everything under [Getting Started](#getting-started) is explicit about what runs today versus what is planned.

---

## Roadmap

The full build is tracked in [GitHub Issues](https://github.com/rgoshen/mybot/issues). Steps are strictly sequential — each one builds on the last.

### Phase 1 — Core agent loop (Steps 00–06)

Take an LLM call and turn it into an agent that can act, remember, and reach the outside world.

| Step | Issue | What it adds |
|---|---|---|
| 00 | [#1 Just a Chat Loop](https://github.com/rgoshen/mybot/issues/1) | `ChatLoop`, `AgentSession`, `LLMProvider` — read input, send full history, print reply |
| 01 | [#2 Give your agent a tool](https://github.com/rgoshen/mybot/issues/2) | `BaseTool`, tool-calling loop branching on `stop_reason` (read/write/bash) |
| 02 | [#3 Skills](https://github.com/rgoshen/mybot/issues/3) | `SKILL.md` lazy-loaded capabilities via a dynamic `skill` tool |
| 03 | [#4 Persistence](https://github.com/rgoshen/mybot/issues/4) | `HistoryStore` — JSONL session index and per-session message logs |
| 04 | [#5 Slash Commands](https://github.com/rgoshen/mybot/issues/5) | `Command` / `CommandRegistry` — `/help`, `/skills`, `/session` |
| 05 | [#6 Compaction](https://github.com/rgoshen/mybot/issues/6) | `ContextGuard` — truncate tool results, summarize, roll over to a fresh session |
| 06 | [#7 Web Tools](https://github.com/rgoshen/mybot/issues/7) | `WebSearchProvider` / `WebReadProvider` and the `websearch` + `webread` tools |

### Phase 2 — Event-driven runtime (Steps 07–10)

The architectural pivot: decouple *where a message came from* from *how the agent runs*.

| Step | Issue | What it adds |
|---|---|---|
| 07 | [#8 Event-Driven Architecture](https://github.com/rgoshen/mybot/issues/8) | `EventBus`, `InboundEvent` / `OutboundEvent`, `AgentWorker` |
| 08 | [#9 Config Hot Reload](https://github.com/rgoshen/mybot/issues/9) | `ConfigReloader` (watchdog) and deep-merge of user over runtime config |
| 09 | [#10 Channels](https://github.com/rgoshen/mybot/issues/10) | `Channel` abstraction, `ChannelWorker`, `DeliveryWorker`, at-least-once outbound delivery |
| 10 | [#11 WebSocket](https://github.com/rgoshen/mybot/issues/11) | `WebSocketWorker` + FastAPI `/ws` endpoint for programmatic access |

> Steps 07 and 08 are deliberate refactors — user-visible behavior does not change. The issues note that impatient readers can skip ahead to Step 09.

### Phase 3 — Multi-agent & autonomy (Steps 11–15)

| Step | Issue | What it adds |
|---|---|---|
| 11 | [#12 Multi-Agent Routing](https://github.com/rgoshen/mybot/issues/12) | `AgentLoader`, `RoutingTable`, tiered regex `Binding`s, `/route` `/bindings` `/agents` |
| 12 | [#13 Cron + Heartbeat](https://github.com/rgoshen/mybot/issues/13) | `CronDef` / `CronWorker`, `DispatchEvent`, cron-ops implemented as a *skill* |
| 13 | [#14 Multi-Layer Prompts](https://github.com/rgoshen/mybot/issues/14) | `PromptBuilder` — identity, personality (`SOUL.md`), workspace, runtime, channel layers |
| 14 | [#15 Post Message Back](https://github.com/rgoshen/mybot/issues/15) | `post_message` tool — agent-initiated messages from cron context |
| 15 | [#16 Agent Dispatch](https://github.com/rgoshen/mybot/issues/16) | `subagent_dispatch` — agents delegate to agents over the event bus |

### Phase 4 — Production concerns (Steps 16–17)

| Step | Issue | What it adds |
|---|---|---|
| 16 | [#17 Concurrency Control](https://github.com/rgoshen/mybot/issues/17) | Per-agent `asyncio.Semaphore` gated by `AgentDef.max_concurrency` |
| 17 | [#18 Memory](https://github.com/rgoshen/mybot/issues/18) | Long-term memory via a dedicated memory agent reached through dispatch |

---

## Architecture

- **Pattern**: Layered core with an **event bus** seam introduced at Step 07. Domain logic (`core/`) never talks to a platform directly; adapters (`channel/`, `provider/`) and workers (`server/`) meet it through events. The rationale is testability and extensibility — adding Telegram, WebSocket, or cron in later steps requires no change to agent execution code.
- **Key modules / boundaries**:
  - **Domain** — `core/` : agent, sessions, prompts, routing, history, context management, event definitions
  - **Application** — `server/` workers and `cli/` : orchestration and lifecycle
  - **Infrastructure** — `provider/` (LLM, web search, web read), `channel/` (CLI, Telegram, …), `utils/config.py`
- **Configuration is data, not code** — agents, skills, crons, and memories live in a workspace directory as markdown files with YAML frontmatter, not in Python.

### Data flow (target, from Step 09)

```mermaid
flowchart LR
  USER[User: CLI / Telegram / WebSocket] --> CH[Channel]
  CH --> CW[ChannelWorker]
  CW -->|InboundEvent| BUS[(EventBus)]
  BUS --> AW[AgentWorker]
  AW --> AGENT[Agent / AgentSession]
  AGENT --> LLM[LLMProvider]
  AGENT --> TOOLS[Tools: read, write, bash, skill, websearch, webread]
  AW -->|OutboundEvent| BUS
  BUS --> DW[DeliveryWorker]
  DW --> CH
  BUS -.persist + ack.-> DISK[(pending/*.json)]
  CRON[CronWorker] -->|DispatchEvent| BUS
```

Outbound events are written to disk before subscribers are notified, and the file is deleted only once `DeliveryWorker` acks — so a crash mid-delivery replays instead of dropping the message.

### Target layout

```text
src/mybot/
├── cli/            # chat.py — ChatLoop
├── core/           # agent, agent_loader, prompt_builder, routing, history,
│                   # context_guard, eventbus, events, cron_loader, commands/
├── provider/       # llm/, web_search/, web_read/
├── tools/          # base.py + skill, websearch, webread, post_message, subagent
├── channel/        # base.py + platform adapters
├── server/         # app.py (FastAPI) + agent/channel/delivery/cron/websocket workers
└── utils/          # config.py

default_workspace/
├── config.example.yaml     # committed; copy to config.user.yaml (gitignored)
├── BOOTSTRAP.md            # workspace guide for the agent
├── AGENTS.md               # agent directory + dispatch patterns
├── agents/<id>/AGENT.md    # identity + frontmatter config
├── agents/<id>/SOUL.md     # personality layer
├── skills/<id>/SKILL.md
├── crons/<id>/CRON.md
└── memories/
```

### ADR index

No ADRs recorded yet. Decisions worth capturing as the build proceeds — each is called out as an explicit trade-off in its step issue:

- Skills as a dedicated tool vs. system-prompt injection ([#3](https://github.com/rgoshen/mybot/issues/3))
- Tools registered in Python vs. declared in `AGENT.md` frontmatter ([#2](https://github.com/rgoshen/mybot/issues/2))
- Whether slash commands enter LLM-visible session history ([#5](https://github.com/rgoshen/mybot/issues/5))
- File-based `HistoryStore` vs. SQLite/Postgres ([#4](https://github.com/rgoshen/mybot/issues/4))
- Concurrency limits by agent vs. by source vs. by priority ([#17](https://github.com/rgoshen/mybot/issues/17))
- Memory as a specialized agent vs. direct tools, skills, or a vector store ([#18](https://github.com/rgoshen/mybot/issues/18))

---

## Getting Started

### Prerequisites

- **Python 3.13.8** (pinned in `.python-version`)
- **[uv](https://docs.astral.sh/uv/)** for dependency and environment management
- An LLM provider API key (required from Step 00 onward; not needed to run the current placeholder)

### Setup

```bash
git clone https://github.com/rgoshen/mybot.git
cd mybot
uv sync
```

### Running today

The only executable code in the repository right now is a placeholder:

```bash
uv run main.py
# Hello from mybot!
```

### Running once Step 00 lands *(planned — not yet available)*

Each step issue documents this same flow. It requires a `[project.scripts]` entry point and a `default_workspace/`, neither of which exists yet.

```bash
cp default_workspace/config.example.yaml default_workspace/config.user.yaml
# edit config.user.yaml and add your API key

uv run my-bot chat     # interactive CLI (Step 00+)
uv run my-bot server   # event-driven server (Step 07+)
```

Later steps layer on additional configuration: web search credentials (Step 06), a Telegram bot token (Step 09), and the `api` section for WebSocket (Step 10).

### Testing

No test suite exists yet. Per the project engineering rules, implementation follows strict TDD — a failing test precedes each behavior — with unit tests as the majority, integration tests at service boundaries, and ≥ 80% coverage on changed code. The runner will be selected and documented when Step 00 is implemented.

```bash
# to be defined with the first implemented step
uv run pytest
```

---

## Contributing

- Work follows **GitFlow**: `feature/`, `release/`, `hotfix/`; no direct commits to `main` or `develop`.
- One branch and one pull request per step issue; keep commits small and atomic.
- Commit messages use [Conventional Commits](https://www.conventionalcommits.org/) — `feat:`, `fix:`, `refactor:`, `docs:`, `test:`, `chore:`.
- Every step is done when its issue's **"Try it out"** block reproduces as written, tests pass, and docs are updated.

## Security

- **No secrets in the repository.** `config.user.yaml` holds API keys and must stay gitignored; only `config.example.yaml` is committed.
- **Tool execution is the primary threat surface.** The agent gains `bash`, `write`, and web-fetch capabilities in Phase 1 — treat any workspace it can reach as untrusted-input territory and run it with least privilege.
- **Prompt injection via web content and skills** is in scope from Step 06 on; content fetched by `webread` reaches the model directly.
- **Channels widen exposure** at Step 09 — inbound platform messages are untrusted input and need validation before dispatch.

## Operations

- Config lives outside code (12-Factor): `config.example.yaml` → `config.user.yaml`, with `config.runtime.yaml` deep-merged on top for runtime state such as session bindings.
- Hot reload via `watchdog` (Step 08) — editing user config does not require a restart.
- Durable outbound delivery with disk persistence, startup recovery, and explicit ack (Step 09).
- Per-agent concurrency limits to prevent resource exhaustion (Step 16).

## Acknowledgements

This project is a personal learning implementation of **[Build Your Own OpenClaw](https://build-your-own-openclaw.kiyo-n-zane.com/)** — a step-by-step guide to building an AI agent, written by **Zane Chen** ([@czl9707](https://github.com/czl9707)).

| Resource | Link | License |
|---|---|---|
| Tutorial site | <https://build-your-own-openclaw.kiyo-n-zane.com/> | — |
| Tutorial source | <https://github.com/czl9707/build-your-own-openclaw> | MIT © 2026 Zane Chen |
| `pickle-bot` reference implementation | <https://github.com/czl9707/pickle-bot> | No license declared |
| OpenClaw (the project being modeled) | <https://github.com/openclaw/openclaw> | — |

The step structure, phase breakdown, architectural patterns, and the "Pickle" example agent all originate with that tutorial. The 18 issues in this repository restate its steps as a personal build checklist.

**Attribution requirements:**

- The tutorial repository is **MIT licensed**. MIT requires that its copyright notice and permission text be preserved in any copy or substantial portion. If code here is derived from that repository, include `Copyright (c) 2026 Zane Chen` alongside this project's own notice — a `NOTICE` file or a third-party section in `LICENSE` is the usual way to do this.
- The **`pickle-bot` repository declares no license**, which by default means all rights reserved. Treat it as read-only reference material and do not copy code from it.

## License

MIT — see [`LICENSE`](LICENSE).

> `LICENSE` has not been added to the repository yet. Use the MIT text with `Copyright (c) 2026 Rick Goshen`, and add the upstream attribution described above if any code is derived from the tutorial source.
