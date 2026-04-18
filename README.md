# Agentic Engineering

## Table of Contents

- [The AI Coding Ladder](#the-ai-coding-ladder)
  - [Stage 1 — Autocomplete Consumer](#stage-1--autocomplete-consumer)
  - [Stage 2 — Function Generation](#stage-2--function-generation)
  - [Stage 3 — Component & Single-Page Creation](#stage-3--component--single-page-creation)
  - [Stage 4 — Spec-from-Requirements + Supervised Implementation](#stage-4--spec-from-requirements--supervised-implementation)
  - [Stage 5 — Orchestrator-Driven Multi-Agent Workflows](#stage-5--orchestrator-driven-multi-agent-workflows)
  - [Stage 6 — The Dark Factory](#stage-6--the-dark-factory)
- [Models & Tools](#models--tools)
  - [The Claude Family](#the-claude-family)
    - [Claude Sonnet](#claude-sonnet)
    - [Claude Opus](#claude-opus)
    - [Thinking vs Non-Thinking Modes](#thinking-vs-non-thinking-modes)
  - [How Claude Compares](#how-claude-compares)
  - [AI Coding Agents — The Three Surfaces](#ai-coding-agents--the-three-surfaces)
    - [Tab (Autocomplete)](#tab-autocomplete)
    - [Chat (Conversational)](#chat-conversational)
    - [Agent (Autonomous)](#agent-autonomous)
  - [The IDEs Worth Knowing](#the-ides-worth-knowing)
    - [Cursor](#cursor)
    - [Claude Code](#claude-code)
    - [GitHub Copilot](#github-copilot)
    - [Google Antigravity](#google-antigravity)
  - [Context Management](#context-management)
  - [Anti-Patterns](#anti-patterns)
  - [Prompt Craft for Coders](#prompt-craft-for-coders)
- [AGENTS.md / CLAUDE.md](#agentsmd--claudemd)
  - [What Belongs in AGENTS.md](#what-belongs-in-agentsmd)
  - [Nearest-File-Wins in Monorepos](#nearest-file-wins-in-monorepos)
  - [AGENTS.md vs CLAUDE.md vs Copilot Instructions](#agentsmd-vs-claudemd-vs-copilot-instructions)
- [Rules & Instructions](#rules--instructions)
  - [The Four Cursor Rule Modes](#the-four-cursor-rule-modes)
  - [What Rules Are For](#what-rules-are-for)
  - [Project Rules vs User Rules](#project-rules-vs-user-rules)
- [Skills](#skills)
  - [Anatomy of a Good Skill](#anatomy-of-a-good-skill)
  - [Skill Scopes](#skill-scopes)
  - [Skills Across Tools — The Open Standard](#skills-across-tools--the-open-standard)
  - [Naive Prompt vs Skill](#naive-prompt-vs-skill)
- [MCP — Model Context Protocol](#mcp--model-context-protocol)
  - [Architecture](#architecture)
  - [The Three Primitives](#the-three-primitives)
  - [Servers Worth Having on Day One](#servers-worth-having-on-day-one)
  - [Security Discipline](#security-discipline)
- [Sub-Agents — The Trifecta](#sub-agents--the-trifecta)
- [Spec-First Development](#spec-first-development)
  - [The Spec-First Loop](#the-spec-first-loop)
  - [What a Good Spec Contains](#what-a-good-spec-contains)
  - [Reviewing the Spec — Your Highest-Leverage Moment](#reviewing-the-spec--your-highest-leverage-moment)
  - [Red Flags in an Agent-Written Spec](#red-flags-in-an-agent-written-spec)
- [Harness Engineering](#harness-engineering)
  - [Components of a Harness](#components-of-a-harness)
  - [The RESPECT Framework](#the-respect-framework)
  - [TDD with Agents](#tdd-with-agents)
- [Orchestration Patterns](#orchestration-patterns)
  - [Planner → Executor](#planner--executor)
  - [Parallel Workers + Reducer](#parallel-workers--reducer)
  - [Pipeline](#pipeline)
  - [When Orchestration is Overkill](#when-orchestration-is-overkill)
- [The Dark Factory](#the-dark-factory)
  - [The Flow](#the-flow)
  - [Prerequisites](#prerequisites)
  - [What Still Breaks](#what-still-breaks)
- [AI PR Review Agents](#ai-pr-review-agents)
- [A Real Day — My Full AI Dev Lifecycle](#a-real-day--my-full-ai-dev-lifecycle)
  - [My Agent Team Setup](#my-agent-team-setup)
  - [What I Had to Unlearn](#what-i-had-to-unlearn)

---

## The AI Coding Ladder

Agentic engineering applies AI agents to the entire software development lifecycle: from writing a single function to running fully automated ticket-to-PR pipelines. The **AI coding ladder** is a self-assessment framework — six stages that describe your actual workflow, not your aspirations.

The key insight: most engineers think they're one stage ahead of where they actually are. The fix is behavioural, not motivational — look at the last five pull requests you shipped. What stage was *each of them* actually produced at? Average that, not your peak.

```mermaid
graph LR
    subgraph " "
        direction LR
        S1["1. Autocomplete<br/>Consumer"] --> S2["2. Function<br/>Generation"]
        S2 --> S3["3. Component &<br/>Page Creation"]
        S3 --> S4["4. Spec +<br/>Supervised Impl"]
        S4 --> S5["5. Orchestrator-<br/>Driven Workflows"]
        S5 --> S6["6. Dark<br/>Factory"]
    end

    style S1 fill:#1e293b,stroke:#22d3ee,color:#e2e8f0
    style S2 fill:#1e293b,stroke:#22d3ee,color:#e2e8f0
    style S3 fill:#1e293b,stroke:#a78bfa,color:#e2e8f0
    style S4 fill:#1e293b,stroke:#a78bfa,color:#e2e8f0
    style S5 fill:#1e293b,stroke:#f472b6,color:#e2e8f0
    style S6 fill:#1e293b,stroke:#f472b6,color:#e2e8f0
```

For each stage, ask yourself three honest questions:

1. **What am I actually doing today** — not on my best day, on an average Tuesday?
2. **What's the one thing missing** that pins me at this stage?
3. **What's the single next move** that unlocks the next rung?

Career context matters: AI coding is not a nice-to-have anymore. Companies now run *AI‑coding interviews* — a dedicated round that tests whether you can drive these tools, not just recognise them. The delta between Stage 2 and Stage 5 is the delta between "another engineer" and "engineer with a team of agents." That difference shows up in offer letters.

### Stage 1 — Autocomplete Consumer

**What you do:**
- Type code, hit Tab when a suggestion looks right.
- Treat AI as a fancier IntelliSense.
- Never *ask* the model anything — context is whatever the cursor happens to see.

**What's missing:**
- No intentional interaction — you're accepting or rejecting, not conversing.
- No context management whatsoever.

**Level-up move:**
Open the chat panel once today. Ask it to explain a function you didn't write. That single action shifts you from "passive consumer" to "active user."

### Stage 2 — Function Generation

**What you do:**
- "Write me a function that…"
- Use inline prompts and Cursor chat for small, isolated code.
- Copy-paste into the chat, get code back.

**What's missing:**
- No context beyond the current file. The model has no idea what the rest of your codebase looks like.
- When output is wrong, you re-prompt from scratch instead of iterating in the same thread.

**Level-up move:**
Next time the output is wrong, **reply to the same thread** — describe exactly what's off. "Make it better" is the worst prompt ever written. "Make this function pure, remove the side-effect on line 23" is a prompt.

### Stage 3 — Component & Single-Page Creation

**What you do:**
- Build React components, scripts, or an entire page from a prompt or screenshot.
- Use agent mode casually — let it edit files and run commands.

**What's missing:**
- You type the prompt cold — no codebase context loaded. No `@folder`, no `@codebase`.
- No rules, no skills, no spec. The agent is doing its own thing every time.

**Level-up move:**
Add `@folder` or `@codebase` before you describe the task. Provide context about the existing patterns and the agent will follow them instead of inventing its own.

### Stage 4 — Spec-from-Requirements + Supervised Implementation

**What you do:**
- Ask the agent to *plan* before it codes — "draft a spec from this ticket."
- Review the spec, iterate on it, then approve.
- Run a harness (tests + lint + types) before accepting the code.

**What's missing:**
- Still a single agent — one goal at a time, one context window.

**Level-up move:**
Write one skill, one rules file, add one MCP server — the "trifecta" we cover in detail below.

### Stage 5 — Orchestrator-Driven Multi-Agent Workflows

**What you do:**
- A controller agent decomposes the job into sub-tasks.
- Specialist sub-agents handle spec, implementation, and review.
- You integrate and verify the results.

**What's missing:**
- It's still on your machine. You're still the trigger.

**Level-up move:**
Pick **one** repeated task (changelog generation, dependency bumps, release notes) and automate it end-to-end so it runs without you pressing a button.

### Stage 6 — The Dark Factory

**What you do:**
- Ticket → webhook → cloud agent → PR.
- Humans review the diff; no one types code.

**What's missing:**
- Honest answer: robust guardrails most teams haven't built yet.

**Level-up move:**
Start with one low-risk ticket type. Measure PR acceptance rate weekly. Iterate.

---

## Models & Tools

Before agents, skills, or MCP, get the **substrate** right. The substrate is two things: **which model reasons for you** and **which IDE surface you touch it through**. Get either wrong and nothing downstream works.

### The Claude Family

For coding in 2026, two Claude models do 95% of the work. The key is understanding their *shape* — what each is optimised for — rather than chasing benchmark numbers.

#### Claude Sonnet

The **everyday workhorse**. Best coding-to-cost ratio. Fast, responsive, excellent at implementation.

**Best for:**
- Feature implementation
- Code review & writing tests
- Refactors and migrations
- Quick chat interactions and inline edits
- Any task where a competent junior engineer would be enough

**Characteristics:**
- Fast response time
- Excellent instruction-following
- Lower cost per token
- Best coding-to-cost ratio in the market

#### Claude Opus

**Deep reasoning**. Slower and more expensive — you reach for it deliberately when the bottleneck is *thinking*, not typing.

**Best for:**
- Writing specs from vague requirements
- Architecture decisions and system design
- Tricky, intermittent bugs that need long-context reasoning
- Long-context planning across many files
- Reviewing large PRs
- Any task where you'd pull in a staff engineer

**Characteristics:**
- Significantly deeper reasoning capability
- Larger effective context utilisation
- Higher cost, slower response
- Best with thinking mode enabled

**The decision rule:**

> **Sonnet by default. Switch to Opus when you're reading before writing** — reviewing a large PR, planning a migration, writing a spec from fuzzy requirements, diagnosing an intermittent bug. If the bottleneck is *thinking*, pay for thinking.

```mermaid
graph TD
    Q{"What kind<br/>of work?"}
    Q -->|"Typing-heavy<br/>Implementation, tests,<br/>refactors"| S["Use Sonnet"]
    Q -->|"Thinking-heavy<br/>Specs, architecture,<br/>tricky bugs"| O["Use Opus"]
    Q -->|"Speed-critical<br/>Autocomplete,<br/>scaffolding"| H["Use Haiku"]

    style S fill:#1e293b,stroke:#a78bfa,color:#e2e8f0
    style O fill:#1e293b,stroke:#f472b6,color:#e2e8f0
    style H fill:#1e293b,stroke:#22d3ee,color:#e2e8f0
    style Q fill:#0f172a,stroke:#94a3b8,color:#e2e8f0
```

#### Thinking vs Non-Thinking Modes

Both Sonnet and Opus support **extended thinking** — a mode where the model reasons through a private scratchpad before answering. This is a toggle, not a separate model.

| Mode | When to use | When to skip |
|------|-------------|--------------|
| **Thinking ON** | Spec writing, code review, planning, debugging | Simple refactors, boilerplate |
| **Thinking OFF** | Implementation after spec is agreed, routine edits | Complex architecture decisions |

**Rule of thumb:** Thinking on for spec and review, off for implementation. If you're asking "what should we build?" — think. If you're asking "write this function to match that signature" — don't.

Ref: [docs.claude.com/en/docs/build-with-claude/extended-thinking](https://docs.claude.com/en/docs/build-with-claude/extended-thinking)

### How Claude Compares

A quick landscape read (opinion, based on daily use across all three):

| Model | Strength | Best For |
|-------|----------|----------|
| **Claude Sonnet/Opus** | Instruction-following discipline, best-in-class Skills/Rules/Sub-agent support | Pure coding, agentic workflows |
| **OpenAI Codex 5.3** | Strong general reasoning, excellent long tool-use chains | OpenAI agent SDK integrations |
| **Google Gemini 3.1 Pro** | Huge context window, strong multi-file comprehension | Large codebase understanding |

Pick one ecosystem and go deep. Model-hopping is a Stage 2 habit.

### AI Coding Agents — The Three Surfaces

Every modern AI IDE exposes three interaction surfaces. Using the wrong one for the job is the most common mistake engineers make.

#### Tab (Autocomplete)

- **What it is:** Inline completion suggestions as you type.
- **When to use:** Keystroke acceleration — boilerplate, repetitive patterns, finishing a line you've started.
- **When NOT to use:** Anything that requires understanding more than the current file.

#### Chat (Conversational)

- **What it is:** Side-panel conversation with the model.
- **When to use:** Questions, targeted edits, explaining code, refactoring a selected block.
- **When NOT to use:** Multi-file features. That's what Agent mode is for.

#### Agent (Autonomous)

- **What it is:** Multi-step autonomous mode. Can edit files, run commands, read terminal output, and iterate.
- **When to use:** Features, refactors, anything that spans multiple files. This is the surface you should be using for real work.
- **When NOT to use:** Quick one-line fixes where Tab is sufficient.

```mermaid
graph LR
    T["Tab<br/>⌨️ Autocomplete"] -->|"Evolves into"| C["Chat<br/>💬 Conversational"]
    C -->|"Evolves into"| A["Agent<br/>🤖 Autonomous"]

    style T fill:#0e4429,stroke:#4ade80,color:#e2e8f0
    style C fill:#1e1b4b,stroke:#a78bfa,color:#e2e8f0
    style A fill:#4c1d5e,stroke:#f472b6,color:#e2e8f0
```

**The common mistake:** People use Chat for things Agent should do (slow, manual back-and-forth) and Agent for things Tab should do (overkill, potentially rogue edits).

### The IDEs Worth Knowing

You don't need all four. Pick the one that matches where you work (terminal vs IDE, GitHub-heavy vs not) and master its rules/skills/MCP story before branching out.

#### Cursor

The category leader. Agent mode, `@`-context, rules (`.cursor/rules/*.mdc`), MCP support, and the most polished developer experience.

**Key features:**
- Three interaction surfaces (Tab, Chat, Agent)
- Rich `@`-context menu for file, folder, code, docs, web, git references
- Rules system with four trigger modes
- Built-in MCP server support
- Model picker — switch between Sonnet and Opus per task

Ref: [cursor.com/docs](https://cursor.com/docs)

#### Claude Code

Terminal-first Claude agent. The reference implementation for Skills, Sub-agents, Hooks, and Plugins. Best for engineers who live in the terminal.

**Key features:**
- `CLAUDE.md` for project memory
- Full Skills system with `SKILL.md`
- Sub-agent spawning with isolated context windows
- Hooks for pre/post tool-use automation
- Plugin ecosystem

Ref: [code.claude.com/docs/en/overview](https://code.claude.com/docs/en/overview)

#### GitHub Copilot

Deep GitHub integration. Custom instructions via `.github/copilot-instructions.md`. The new Copilot coding agent can take an issue and produce a PR autonomously.

**Key features:**
- Repository-level custom instructions
- Path-specific instructions (`*.instructions.md` with `applyTo` frontmatter)
- Copilot coding agent (issue → PR)
- Native GitHub integration for reviews

Ref: [docs.github.com/en/copilot](https://docs.github.com/en/copilot)

#### Google Antigravity

Google's new agentic IDE built around Gemini. Leverages Gemini's massive context window for whole-codebase understanding.

Ref: [antigravity.google](https://antigravity.google/)

**Comparison:**

| Feature | Cursor | Claude Code | GitHub Copilot | Antigravity |
|---------|--------|-------------|----------------|-------------|
| **Interface** | IDE (VS Code fork) | Terminal | IDE extension | IDE |
| **Agent Mode** | ✅ | ✅ | ✅ (coding agent) | ✅ |
| **Rules System** | ✅ (`.mdc` files) | ✅ (`CLAUDE.md`) | ✅ (`.instructions.md`) | ✅ |
| **Skills** | Via rules/prompts | ✅ Native | Limited | ✅ |
| **MCP** | ✅ | ✅ | Partial | ✅ |
| **Best For** | IDE-centric devs | Terminal power users | GitHub-heavy teams | Gemini ecosystem |

### Context Management

Every serious IDE has a context menu. The principle is the same everywhere: **the agent is only as smart as the context you hand it.**

In Cursor, the `@`-symbol menu provides:

| Symbol | What it attaches |
|--------|-----------------|
| `@file` | A specific file |
| `@folder` | An entire directory |
| `@code` | A symbol — function, class, type |
| `@docs` | Indexed documentation (React, Vue, your own) |
| `@web` | Live web search results |
| `@git` | Commit diffs, branch comparisons |

**The key insight:**

> The difference between "this is wrong" and "this is exactly what I needed" is almost always **one more `@`**.

A five-line prompt that says "use the pattern in `@src/api/auth.ts` and the types in `@types/user.d.ts`" outperforms a fifty-line prompt that describes those files in prose.

Ref: [cursor.com/docs/context/@-symbols](https://cursor.com/docs/context/@-symbols)

### Anti-Patterns

These are the habits I see cost engineers hours every week:

#### 1. Blind Tab Acceptance

The completion looks plausible, you accept, you move on. The bug ships two weeks later. **Read every completion before accepting**, especially for logic, not just syntax.

#### 2. Empty Context — Expecting Telepathy

Prompting an agent with no `@` references, hoping it finds the right file. It will find *a* file — probably the wrong one. Always attach relevant code, folders, and docs.

#### 3. The Mega-Prompt

14 requirements jammed into one message. The model satisfies 9 and subtly breaks 5. **One task per prompt.** If the requirements are too complex for one prompt, write a spec (see [Spec-First Development](#spec-first-development)).

#### 4. Re-Prompting Instead of Correcting

When the output is wrong, starting a new chat. This throws away all the context the model built. **Iterate in-thread.** Point to the exact line that's wrong. "This function should be pure — remove the side-effect on line 23" is better than "make it better."

#### 5. Model Mismatch

Using Opus for a rename (overkill, slow). Using Sonnet for an architecture decision (underpowered). Match the model to the cognitive load of the task.

### Prompt Craft for Coders

The minimum viable structure for any prompt longer than a sentence:

```
1. Role     — "You are a senior TypeScript engineer working in this repo."
2. Context  — the @-references, the relevant constraints, what's already been tried.
3. Task     — one concrete outcome, not a list of five things.
4. Format   — how you want the answer back (diff? file? explanation first?).
```

**Example — a well-structured prompt:**

```
You are reviewing a React PR.
Context: @components/Form.tsx
Task: find missing accessibility attributes.
Format: numbered list, severity tag per item.
```

**Example — a terrible prompt:**

```
Make it better.
```

And then: **iterate, don't restart.** Each follow-up message in the same thread carries forward all previous context. Restarting throws it all away.

---

## AGENTS.md / CLAUDE.md

`AGENTS.md` is an open standard for telling coding agents how *this particular project* works. It's a plain markdown file, committed to the repo, that any agent reads before it touches your code. It's backed by ~60,000 open-source projects and supported by Claude, Cursor, Copilot, Codex, Aider, Zed, Antigravity, and more.

> **Analogy:** AGENTS.md is a README written for your robot coworker. Same directory. Same markdown. Different reader.

`CLAUDE.md` is Claude Code's dialect of the same idea — loaded automatically at session start from the project root. GitHub Copilot reads `.github/copilot-instructions.md` for the same purpose.

### What Belongs in AGENTS.md

**Include:**
- **How to run the thing** — dev server, tests, lint, type-check commands.
- **Project-specific conventions** — "we don't use barrel files," "all API responses go through `lib/response.ts`," "no `any` types."
- **Testing expectations** — "every new function gets a test in the sibling `.test.ts` file."
- **Caveats** — "the `legacy/` dir is frozen; do not modify."
- **Where to find things** — a tiny map of the repo.

**Do NOT include:**
- Secrets or credentials — ever.
- Long design documents — link to them instead.
- Anything that changes weekly — the file should be stable and trustworthy.
- Anything over ~200 lines — if it's longer, it won't be followed.

**Example `AGENTS.md`:**

```markdown
# AGENTS.md

## Project

E-commerce platform. React 18 + TypeScript + Next.js 14.

## Dev Setup

- `pnpm install` then `pnpm dev`
- Tests: `pnpm test` (Vitest) — must pass before any PR
- Types: `pnpm typecheck` (`tsc --noEmit`)
- Lint: `pnpm lint` (ESLint + Prettier)

## Conventions

- No barrel files (`index.ts` re-exports). Import from the source.
- All API responses pass through `lib/response.ts`.
- Error shape: `{ ok: boolean; error?: string; data?: T }`.
- CSS Modules for all component styles. No global CSS.
- No `any` types. Use `unknown` and narrow.

## Testing

- Every new exported function gets a test in `__tests__/<filename>.test.ts`.
- Prefer `describe`/`it` with readable names.
- Mock external APIs with MSW, never `jest.fn()` on fetch.

## Caveats

- `src/legacy/` is frozen. Do not modify files in this directory.
- The payments module (`src/payments/`) requires manual review — never auto-approve.

## Repo Map

- `src/api/` — API route handlers
- `src/components/` — React components
- `src/lib/` — Shared utilities
- `src/hooks/` — Custom React hooks
- `src/types/` — TypeScript type definitions
```

### Nearest-File-Wins in Monorepos

In a monorepo, you can drop an `AGENTS.md` in any subdirectory. The nearest one to the file being edited takes precedence. This is how you give the `web/` app different rules from the `api/` service without writing one mega-file.

```
my-monorepo/
├── AGENTS.md              ← global defaults
├── apps/
│   ├── web/
│   │   ├── AGENTS.md      ← web-specific overrides
│   │   └── src/
│   ├── api/
│   │   ├── AGENTS.md      ← API-specific conventions
│   │   └── src/
│   └── mobile/
│       ├── AGENTS.md      ← mobile-specific setup
│       └── src/
└── packages/
    └── shared-ui/
        ├── AGENTS.md      ← component library rules
        └── src/
```

When editing a file in `apps/web/src/`, the agent reads `apps/web/AGENTS.md`. When editing `packages/shared-ui/`, it reads that directory's version. The root `AGENTS.md` serves as a fallback for any directory without its own.

### AGENTS.md vs CLAUDE.md vs Copilot Instructions

| Standard | File | Supported By | Scope |
|----------|------|-------------|-------|
| **AGENTS.md** | `AGENTS.md` (any dir) | Claude, Cursor, Copilot, Codex, Aider, Zed, Antigravity, +more | Open standard, ~60k repos |
| **CLAUDE.md** | `CLAUDE.md` (project root) | Claude Code | Claude-specific |
| **Copilot Instructions** | `.github/copilot-instructions.md` | GitHub Copilot | GitHub-specific |
| **Cursor Rules** | `.cursor/rules/*.mdc` | Cursor | Cursor-specific (see next section) |

The recommendation: write an `AGENTS.md` first (widest support), then add tool-specific files for features unique to that tool (e.g. Cursor's glob-based rule triggering).

Refs: [agents.md](https://agents.md/) · [code.claude.com/docs/en/memory](https://code.claude.com/docs/en/memory) · [docs.github.com/copilot](https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions)

---

## Rules & Instructions

Where `AGENTS.md` is "here's the project," **Rules are how the agent should behave while working in it.** They're always-on or situationally-on instructions that shape every move the agent makes. LLMs don't retain memory between completions — rules provide persistent, reusable context at the prompt level.

> **Analogy:** Rules are a team handbook pinned to the wall. Always visible. They shape every move. AGENTS.md tells the agent *what the project is*. Rules tell it *how to behave*.

Cursor's Rules system is the cleanest implementation: MDC files (markdown + YAML frontmatter) stored in `.cursor/rules/*.mdc`.

### The Four Cursor Rule Modes

| Mode | Trigger | Use for | Example |
|------|---------|---------|---------|
| **Always Apply** | Every request, unconditionally | Non-negotiable standards | "No `any` types. Always use typed returns." |
| **Apply Intelligently** | Agent decides based on description | Hints that are usually relevant | "Prefer composition over inheritance." |
| **File-Matched (globs)** | Path matches a pattern | Technology-specific rules | `**/*.test.ts` → "Use `describe`/`it`, prefer `toEqual`" |
| **Manual** (`@rule-name`) | You invoke it explicitly | Heavyweight rules used rarely | "@security-review — check for injection" |

### What Rules Are For

Rules handle things the linter can't express — behavioural constraints, workflow requirements, and architectural guardrails:

**Example — enforcing test-driven workflow:**

```markdown
---
description: Run tests and type-check before declaring done.
alwaysApply: true
---

Before you say "done" or propose a commit:
1. Run `pnpm test` — must pass.
2. Run `pnpm typecheck` — must pass.
3. Run `pnpm lint` — must pass.
If any step fails, fix it before reporting back.
```

**Example — constraining file mutations:**

```markdown
---
description: Protect sensitive files from unreviewed changes.
alwaysApply: true
---

- Never modify `prisma/schema.prisma` without explicitly asking the user first.
- Never modify files in `src/legacy/` — this code is frozen.
- Never delete test files.
```

**Example — enforcing coding style:**

```markdown
---
description: TypeScript conventions for this repo.
alwaysApply: false
globs: ["**/*.ts", "**/*.tsx"]
---

- Use `zod` for every external input validation.
- Prefer `const` + arrow functions; no `this` in utility modules.
- Error-return shape: `{ ok: boolean, error?: string }`.
- Never mock the database in tests — use the test container.
- Never use `useEffect` for data fetching — use React Query.
```

Rules prevent the agent from going rogue on long tasks. On a 15-minute agent run, the rule that fires on turn 12 is what saves you.

### Project Rules vs User Rules

| Type | Location | Shared with |
|------|----------|-------------|
| **Project rules** | `.cursor/rules/*.mdc` (committed to repo) | Whole team |
| **User rules** | Cursor Settings → Rules | Just you |

**Critical:** Don't put team standards in user rules — they die when someone new joins. User rules are for personal preferences (font size in snippets, preferred import ordering); project standards are always in-repo.

Ref: [cursor.com/docs/context/rules](https://cursor.com/docs/context/rules)

---

## Skills

A **Skill** is a reusable, documented capability module — a playbook the agent opens when the job calls for it. Unlike rules (always-on) and AGENTS.md (always-loaded), skills are **on-demand** — they load only when used, so long reference material costs nothing until it's needed.

> **Analogy:** A skill is a playbook kept in a drawer. The agent only opens it when the job calls for it. Rules are always on the wall; skills are in the drawer.

### Anatomy of a Good Skill

Every skill is a directory containing a `SKILL.md` (required) plus optional supporting files — reference docs, example files, scripts, templates.

```
my-skill/
├── SKILL.md         ← required — the main instructions
├── reference.md     ← loaded on demand
├── examples/
│   └── sample.md    ← good/bad examples
└── scripts/
    └── validate.sh  ← helper scripts
```

**A well-structured `SKILL.md`:**

```yaml
---
name: generate-pptx
description: >
  Produce a PPTX deck from a markdown outline using python-pptx.
  Use when the user asks for a .pptx file from a markdown outline.
allowed-tools: [Bash, Read, Write]
---

# When to Use
When the user asks for a .pptx file from a markdown or text outline.

# Steps
1. Parse the outline into a JSON intermediate format: `{ slides: [{ title, bullets }] }`.
2. Write the JSON to `tmp/outline.json`.
3. Run `scripts/build.py --input tmp/outline.json --output output.pptx`.
4. Verify the file exists and return the path to the generated file.

# Examples

## Good
User: "Create a slide deck from this outline: [outline]"
→ Parse, validate, generate via script, return path.

## Bad
User: "Create a slide deck from this outline"
→ Do NOT generate markdown or inline-render slides. Always use the script.

# Anti-patterns
- Do not inline-render markdown as HTML and pretend it's a PPTX.
- Do not skip the JSON intermediate — it's the validation layer.
- Do not install new pip packages — `python-pptx` is already available.
```

Five fields earn their keep:

1. **Description** — the trigger. This is what the model reads to decide whether to open the skill. Be specific — front-load the use case.
2. **When to use** — trigger conditions. When should this skill fire?
3. **Steps** — keep it procedural, not philosophical. Numbered, imperative.
4. **Examples** — one good, one bad. Show the agent what success and failure look like.
5. **Anti-patterns** — the most under-used section. Tell the agent what *not* to do. This prevents the most common failure mode: the agent doing something plausible but wrong.

Keep `SKILL.md` under 500 lines. If you need more detail, move it to sidecar files (reference docs, scripts, templates) that the agent loads on demand.

### Skill Scopes

| Scope | Path | Shared with |
|-------|------|-------------|
| **Personal** | `~/.claude/skills/<name>/` | Just you — personal playbooks |
| **Project** | `.claude/skills/<name>/` | Whole repo — team standards |
| **Plugin** | Packaged and distributed | Installable by anyone |

### Skills Across Tools — The Open Standard

Skills follow the **Agent Skills** open standard ([agentskills.io](https://agentskills.io)) — the same skill folder can power multiple agents. Claude Code has native skill support with auto-loading. The spec is open and ecosystem support is expanding — start writing skills now, even if your current agent doesn't natively support them.

| Agent | Skill Support |
|-------|--------------|
| **Claude Code** | ✅ Native — auto-loads by description, `/skill-name` to invoke manually |
| **Cursor** | Via rules and prompt references |
| **GitHub Copilot** | Via instruction files |
| **Antigravity** | ✅ Native |

### Naive Prompt vs Skill

The difference in reliability is enormous:

| Approach | Consistency | Maintainability | Reusability |
|----------|-------------|-----------------|------------|
| **Naive prompt** ("make me a PPTX from this outline") | Different result every time | None — lives in chat history | None |
| **Skill** (`SKILL.md` with steps, scripts, anti-patterns) | Same result every time | Version-controlled in repo | Use across projects |

A skill gives you the same result every time because the *procedure* is fixed — only the *content* varies. This is the difference between "AI-assisted" and "AI-automated."

Refs: [code.claude.com/docs/en/skills](https://code.claude.com/docs/en/skills) · [agentskills.io](https://agentskills.io)

---

## MCP — Model Context Protocol

**MCP is how agents get hands.** It's an open protocol — JSON-RPC 2.0 under the hood — that standardises how an AI application (the *host*) talks to external tools and data sources (the *servers*).

> **Analogy:** MCP is USB-C for AI. One port, any peripheral. Before USB-C, every device had its own cable. Before MCP, every agent had its own bespoke tool integration.

One protocol, any client, any server. Supported by Claude, Cursor, VS Code, ChatGPT, Antigravity, and many more.

Ref: [modelcontextprotocol.io/introduction](https://modelcontextprotocol.io/introduction)

### Architecture

```mermaid
graph LR
    subgraph Host["Host (Cursor / Claude Code / Antigravity)"]
        C1["Client 1"]
        C2["Client 2"]
        C3["Client 3"]
    end
    S1["Server: Filesystem<br/>(local, stdio)"]
    S2["Server: GitHub<br/>(local or remote)"]
    S3["Server: Jira<br/>(remote, HTTP)"]
    C1 --- S1
    C2 --- S2
    C3 --- S3

    style Host fill:#1e293b,stroke:#a78bfa,color:#e2e8f0
    style S1 fill:#0f172a,stroke:#22d3ee,color:#e2e8f0
    style S2 fill:#0f172a,stroke:#22d3ee,color:#e2e8f0
    style S3 fill:#0f172a,stroke:#22d3ee,color:#e2e8f0
```

The architecture has three roles:

- **Host** — your AI app (Cursor, Claude Code, Antigravity). The coordinator.
- **Client** — one per server. Maintains the connection. You usually don't interact with clients directly.
- **Server** — exposes capabilities to the agent. Each server is a separate process with its own permissions.

Ref: [modelcontextprotocol.io/docs/learn/architecture](https://modelcontextprotocol.io/docs/learn/architecture)

### The Three Primitives

Every MCP server exposes some combination of three primitives:

| Primitive | What it is | Examples |
|-----------|-----------|---------|
| **Tools** | Executable functions the agent can call | `github.create_pr`, `db.query`, `fs.write_file` |
| **Resources** | Readable context the agent can pull in | File contents, a database schema, a Jira ticket body |
| **Prompts** | Reusable prompt templates the server offers | "Summarize this PR", "Generate a changelog" |

**Under the hood — one tool call:**

```json
{
  "jsonrpc": "2.0",
  "method": "tools/call",
  "params": {
    "name": "weather_current",
    "arguments": {
      "location": "Bengaluru",
      "units": "metric"
    }
  }
}
```

JSON-RPC 2.0 over **stdio** (local servers) or **Streamable HTTP** (remote servers). You'll never write this by hand — the SDK handles it — but knowing the shape helps when debugging.

Ref: [modelcontextprotocol.io/docs/learn/server-concepts](https://modelcontextprotocol.io/docs/learn/server-concepts)

### Servers Worth Having on Day One

| Server | What it does | Protocol |
|--------|-------------|----------|
| **Filesystem** | Read/write files scoped to a directory | Local (stdio) |
| **GitHub** | Issues, PRs, reviews, diffs, actions | Local or remote |
| **Jira / Linear** | Ticket context in, status updates out | Remote (HTTP) |
| **Google Drive** | Specs, design docs, shared context | Remote |
| **Slack** | Notifications, standup digests, team context | Remote |
| **Postgres / SQLite** | Read-only query access for debugging | Local |
| **Browser / Playwright** | Web scraping and end-to-end test automation | Local |

**The power move — one prompt, three servers:**

The moment MCP clicks: you say *"read ticket PROJ-482, find the relevant files, open a PR with a good description."* The agent hits Jira (ticket), Filesystem (code), and GitHub (PR) in one turn. No tab-switching. No copy-paste.

Ref: [github.com/modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers)

### Security Discipline

This is the part people skip and regret. MCP servers hold real credentials and can take real actions.

1. **Scope permissions to the minimum.** Filesystem server rooted at `/project`, not `/`. GitHub token scoped to one repo, not your whole org.
2. **Prefer read-only where possible.** Database queries? Read replica only.
3. **Review what each server exposes.** A server you install can read anything it's scoped to. Treat it like `sudo`.
4. **Don't install random MCP servers from Twitter.** Same threat model as npm dependencies — worse, because they run with your credentials.
5. **Rotate secrets.** MCP servers hold real API keys. Rotate them on the same schedule as your other secrets.
6. **Audit.** Most hosts log every tool call. Review these logs periodically.

---

## Sub-Agents — The Trifecta

A **sub-agent** is a specialised Claude instance, handed three things:

1. A **Skill** — the playbook (how to do the job)
2. A set of **Rules** — the guardrails (how to behave)
3. **MCP** access — the hands (what tools to use)

Each sub-agent gets its own system prompt and its own context window. You can run several, from an orchestrator, without their contexts bleeding into each other.

> **Analogy:** Skills + Rules + MCP = tools + training + ground rules. That's everything a new contractor needs on their first day.

```mermaid
graph TD
    subgraph "Sub-Agent Assembly"
        direction TB
        MCP["🔌 MCP<br/>Hands to act"]
        SK["📘 Skills<br/>Playbooks to follow"]
        RU["📏 Rules<br/>Guardrails to obey"]
    end

    MCP --> SA["🤖 Sub-Agent"]
    SK --> SA
    RU --> SA

    style MCP fill:#1e1b4b,stroke:#a78bfa,color:#e2e8f0
    style SK fill:#0c4a6e,stroke:#22d3ee,color:#e2e8f0
    style RU fill:#14532d,stroke:#4ade80,color:#e2e8f0
    style SA fill:#4c1d5e,stroke:#f472b6,color:#e2e8f0
```

**Example — a `code-reviewer` sub-agent:**

```markdown
---
name: code-reviewer
description: Reviews a diff for correctness, security, perf, and style.
tools: [Read, Bash, mcp__github__get_pr]
---

You are a senior code reviewer. For a given PR:
1. Read the diff.
2. Check against project rules in AGENTS.md.
3. Run the harness (lint, tests, types).
4. Post a structured review: correctness, security, perf, style.
Never approve; always request changes or comment.
```

That's a complete sub-agent. It has a skill (the instructions), rules (the referenced AGENTS.md), and MCP tools (GitHub). You call it from the main agent with one line: *"have `code-reviewer` look at the current diff."*

**Why this trifecta unlocks Stage 5:**

Stage 5 — orchestrator-driven multi-agent workflows — sounds exotic, but it's just "an agent that calls other agents." The hard part isn't the orchestrator; it's having sub-agents that actually work. And the recipe for a sub-agent that works is always the same three ingredients. Get the trifecta right, and a Stage 3 engineer is doing Stage 5 work the same week.

Ref: [code.claude.com/docs/en/sub-agents](https://code.claude.com/docs/en/sub-agents)

---

## Spec-First Development

This is the single most underrated workflow shift in AI coding. Not because writing specs is new — we've always done it — but because the *leverage* of a good spec is now 10× what it used to be.

The spec is no longer a document you write for other humans who may or may not read it. It's a document you write for an agent who **will definitely read it and follow it literally.**

> Stage 2 thinking: *"write the code."*
> Stage 4 thinking: *"write the spec; let the agent write the code; review both."*

### The Spec-First Loop

```mermaid
graph LR
    A["Vague<br/>requirement"] --> B["Agent drafts<br/>spec (Opus)"]
    B --> C["You review<br/>the spec"]
    C -->|"Feedback"| B
    C -->|"Approved"| D["Agent implements<br/>(Sonnet)"]
    D --> E["Harness<br/>verifies"]
    E -->|"Fails"| D
    E -->|"Passes"| F["PR"]

    style A fill:#1e293b,stroke:#94a3b8,color:#e2e8f0
    style B fill:#1e293b,stroke:#f472b6,color:#e2e8f0
    style C fill:#1e293b,stroke:#fbbf24,color:#e2e8f0
    style D fill:#1e293b,stroke:#a78bfa,color:#e2e8f0
    style E fill:#1e293b,stroke:#22d3ee,color:#e2e8f0
    style F fill:#1e293b,stroke:#4ade80,color:#e2e8f0
```

Compare to the **code-first loop** — "prompt → code → debug → repeat" — which is fast in the first 10 minutes and catastrophic after an hour.

### What a Good Spec Contains

If you're looking at a spec and you can't write the tests from it, the spec isn't done.

| Section | What it covers |
|---------|---------------|
| **Scope** | What's in, what's out, in one paragraph. Links to related tickets. |
| **Interface Contracts** | Function signatures, API shapes, input/output types. Be literal. |
| **Behaviour** | Input → output mappings for the common paths. |
| **Edge Cases** | Null inputs, empty arrays, concurrent access, quota limits, huge payloads. |
| **Error Handling** | What throws, what returns a typed error, what retries. Every failure path. |
| **Test Plan** | The shape of the tests that will validate this — scenarios, assertions, acceptance criteria. |

**Example spec snippet:**

```markdown
## Scope
Add a `POST /api/users/invite` endpoint that sends email invitations.
Out of scope: invitation rate limiting, bulk invites.

## Interface
- Input: `{ email: string; role: "admin" | "member" }`
- Output (success): `{ ok: true; invitationId: string }`
- Output (error): `{ ok: false; error: string }`

## Edge Cases
- Email already registered → return `{ ok: false, error: "USER_EXISTS" }`
- Email malformed → 400 with zod validation error shape
- Role not in enum → 400 with zod validation error shape
- Two concurrent invites for same email → only one should succeed (idempotency key)

## Error Handling
- SMTP failure → retry 3x with exponential backoff, then return 503
- Database unavailable → return 503 immediately

## Test Plan
- Unit: invitation creation logic (pure function)
- Integration: POST endpoint with mocked SMTP, verify DB state
- Edge: concurrent invite test using Promise.all
```

### Reviewing the Spec — Your Highest-Leverage Moment

Your job at Stage 4 is no longer writing code. It is **being a sharp spec reviewer.** Five questions for every spec:

1. **Missing failure modes?** What happens when the API is down? When the user is logged out? When the network drops mid-request?
2. **Ambiguous interfaces?** Could two engineers implement this differently from the same spec? If yes, the spec is ambiguous.
3. **Unchecked assumptions?** Is there a "we assume X" that isn't actually true in production?
4. **Hidden coupling?** Does this silently change another system's contract? Does it depend on behaviour that isn't documented?
5. **Measurable acceptance?** Can a test prove we're done? If the acceptance criteria is "it works," the spec isn't done.

**Critical:** Give feedback *on the spec*. Do not rewrite it yourself — that's Stage 2 thinking wearing a spec-shaped hat. "This doesn't cover concurrent writes to the same user — add a section" is better than fixing it yourself.

### Red Flags in an Agent-Written Spec

When you ask Opus to draft a spec from fuzzy requirements, scan for:

| Red Flag | What it means |
|----------|--------------|
| **"We should consider…"** | Soft language masks a decision the agent didn't make. Force a commitment. |
| **No error shape** | Only happy paths are specified. The agent doesn't know what happens when things fail. |
| **Generic test plan** | "Add unit tests" without naming the specific scenarios. This will produce meaningless tests. |
| **Over-abstract** | Interface for a thing that has exactly one caller. The agent is pattern-matching on enterprise code. |
| **Matches a different framework** | The spec describes React patterns but you're using Vue. The agent pattern-matched on the wrong repo. |
| **Invented requirements** | Features you didn't ask for. The agent added a "nice to have." Cut it immediately. |

---

## Harness Engineering (The Environment)

A common phrase in modern AI development is: **Agent = Model + Harness.**

Harness Engineering is the discipline of designing the execution environment around an AI agent. If Prompt Engineering is how you talk to the model, and Context Engineering is what the model sees, Harness Engineering is the physical "world" the model operates in. It solves the problem of agents drifting off track, hallucinating, or failing during long-running tasks.

A harness typically provides:
- **Durable State & Memory:** Letting the agent read from and write to a shared filesystem or database so it can pick up where it left off after its context window resets.
- **Safe Execution Sandboxes:** Environments where the agent can run code, execute bash commands, or browse the web securely.
- **Verification Loops:** Automated guardrails (like linters or test runners) that force the agent to verify its own work before claiming a task is done.

A **harness** is the scaffolding that lets an agent run, test, and verify its own work — automatically, before it asks for your review. It's the difference between "the agent wrote code" and "the agent wrote code *and you can trust it*."

> **Analogy:** A harness is a trapeze net. The agent does acrobatics; the net decides what reaches production. Without a net, every flip is a potential broken neck.

### Components of a Harness

```mermaid
graph LR
    A["Agent<br/>writes code"] --> B["Type<br/>check"]
    B --> C["Linter"]
    C --> D["Unit<br/>tests"]
    D --> E["Integration<br/>tests"]
    E --> F{"All<br/>green?"}
    F -->|"❌ No"| A
    F -->|"✅ Yes"| G["Ready for<br/>human review"]

    style A fill:#1e293b,stroke:#a78bfa,color:#e2e8f0
    style B fill:#1e293b,stroke:#22d3ee,color:#e2e8f0
    style C fill:#1e293b,stroke:#22d3ee,color:#e2e8f0
    style D fill:#1e293b,stroke:#22d3ee,color:#e2e8f0
    style E fill:#1e293b,stroke:#22d3ee,color:#e2e8f0
    style F fill:#1e293b,stroke:#fbbf24,color:#e2e8f0
    style G fill:#1e293b,stroke:#4ade80,color:#e2e8f0
```

| Component | Purpose | Example |
|-----------|---------|---------|
| **Test runner** | Unit + integration, fast enough for every agent turn | `pnpm test`, `pytest`, `go test` |
| **Linter** | Style and simple-bug catching | ESLint, Ruff, Clippy |
| **Type checker** | Contracts the agent can't silently break | `tsc --noEmit`, `mypy` |
| **Build step** | Catches compile-time errors | Webpack build, `cargo build` |
| **Sandboxed execution** | Agent can `bash`, but scoped — no prod DB access | Docker containers, restricted shell |
| **Output validators** | Schema checks, snapshot diffs | Custom scripts, zod validation |
| **Pre-commit hooks** | Last line of defense before code leaves the machine | Husky + lint-staged |
| **CI mirror** | Local harness matches what runs on PR | Same config, same deps |

The agent must be able to run the harness autonomously and interpret the result. "Run tests, then tell me" is a harness interaction. "Here's the code, please review" is not.

**A real Cursor rule for harness enforcement:**

```markdown
---
description: Run tests and type-check before declaring done.
alwaysApply: true
---

After every code edit:
1. Run `pnpm test --related` — must pass.
2. If any test fails, read the output, fix the issue, retry.
3. Run `pnpm typecheck` — must pass.
4. Do not mark done until all checks are green.
5. Summarize what you changed and why.
```

That single rule, enforced, is the difference between Stage 3 and Stage 4.

**Harness quality directly determines how far up the ladder you can climb.** A Stage 6 dark factory is 80% harness, 20% agent. Without a robust harness, the dark factory is just a machine that generates bad PRs faster.

### The RESPECT Framework

A checklist for every AI-generated PR before it merges:

| Letter | Check | Question |
|--------|-------|----------|
| **R** | **Requirements** met | Every spec item checked? |
| **E** | **Edge cases** handled | Null, empty, huge, malformed, concurrent? |
| **S** | **Security** considered | Injection, auth bypass, secret leakage? |
| **P** | **Performance** acceptable | No N+1 queries, no unnecessary re-renders? |
| **E** | **Error handling** present | Every failure path has a plan? |
| **C** | **Code** readable | A human can maintain this in 6 months? |
| **T** | **Tests** passing | The harness is green? |

Paste this into your PR template. Let the review agent check boxes first, then a human reviews the diff.

### TDD with Agents

The loop that makes agent output trustable:

```mermaid
graph LR
    A["You write a<br/>failing test"] --> B["Agent<br/>implements"]
    B --> C["Harness<br/>runs"]
    C --> D{"Green?"}
    D -->|"❌"| E["Agent reads<br/>the failure"] --> B
    D -->|"✅"| F["You review<br/>the diff"]

    style A fill:#1e293b,stroke:#fbbf24,color:#e2e8f0
    style B fill:#1e293b,stroke:#a78bfa,color:#e2e8f0
    style C fill:#1e293b,stroke:#22d3ee,color:#e2e8f0
    style D fill:#1e293b,stroke:#f472b6,color:#e2e8f0
    style E fill:#1e293b,stroke:#f87171,color:#e2e8f0
    style F fill:#1e293b,stroke:#4ade80,color:#e2e8f0
```

**Train development:** Keep a fixed test suite. Run the agent against it on every iteration. You're not writing tests for the feature — you're writing tests for *the agent*. If the agent can pass your tests, the feature works. If it can't, you know exactly where it failed.

---

## Orchestration Patterns

At Stage 5, you stop being the agent's user and start being the agent's manager. You don't prompt the worker; you prompt the *tech lead*, and the tech lead prompts the workers.

An **orchestrator** is a controller agent that decomposes a task, delegates to specialist sub-agents, collects results, and synthesises an output.

> **Analogy:** The orchestrator is a tech lead running a standup with specialists. Assigns work. Reviews drafts. Integrates output. Doesn't write every line.

Three patterns cover 90% of real use:

### Planner → Executor

One agent plans, others execute. The planner has the context and judgment; the executors have the speed.

```mermaid
graph TB
    P["🧙 Planner (Opus)<br/>Drafts spec, decides approach"] --> E1["🏋️ Executor 1 (Sonnet)<br/>Implements module A"]
    P --> E2["🏋️ Executor 2 (Sonnet)<br/>Implements module B"]
    P --> E3["🏋️ Executor 3 (Sonnet)<br/>Writes tests"]

    style P fill:#1e293b,stroke:#f472b6,color:#e2e8f0
    style E1 fill:#1e293b,stroke:#a78bfa,color:#e2e8f0
    style E2 fill:#1e293b,stroke:#a78bfa,color:#e2e8f0
    style E3 fill:#1e293b,stroke:#a78bfa,color:#e2e8f0
```

**Example:** Opus drafts a spec from a ticket → Sonnet implements the code → another Sonnet writes tests against the spec.

### Parallel Workers + Reducer

N workers run the same task in parallel on different slices, then a reducer merges the results.

```mermaid
graph TB
    O["🎛️ Orchestrator"] --> W1["Worker 1<br/>Reviews auth module"]
    O --> W2["Worker 2<br/>Reviews API routes"]
    O --> W3["Worker 3<br/>Reviews UI components"]
    W1 --> R["📋 Reducer<br/>Merges all findings"]
    W2 --> R
    W3 --> R

    style O fill:#1e293b,stroke:#a78bfa,color:#e2e8f0
    style W1 fill:#1e293b,stroke:#22d3ee,color:#e2e8f0
    style W2 fill:#1e293b,stroke:#22d3ee,color:#e2e8f0
    style W3 fill:#1e293b,stroke:#22d3ee,color:#e2e8f0
    style R fill:#1e293b,stroke:#4ade80,color:#e2e8f0
```

**Example:** 4 review agents examine different parts of a codebase in parallel → 1 reducer merges findings into a single review document.

### Pipeline

Agent A's output feeds directly into Agent B's input. Each stage in the pipeline has a different skill and focus.

```mermaid
graph LR
    A["📋 Spec Agent"] --> B["💻 Impl Agent"]
    B --> C["🔍 Review Agent"]
    C --> D["📝 PR Agent"]

    style A fill:#1e293b,stroke:#f472b6,color:#e2e8f0
    style B fill:#1e293b,stroke:#a78bfa,color:#e2e8f0
    style C fill:#1e293b,stroke:#22d3ee,color:#e2e8f0
    style D fill:#1e293b,stroke:#4ade80,color:#e2e8f0
```

**Example:** Spec → Implementation → Code review → PR description generation. Each step has a different model and skill tuned for the job.

### When Orchestration is Overkill

Most tickets don't need orchestration. A 20-line bugfix needs one agent, not three. Reach for orchestration when:

- The task **decomposes cleanly** into independent sub-tasks.
- The sub-tasks need **different skills** or context windows.
- The **coordination cost is less** than the serial cost.

> If a single agent with the right skill can do it in one turn, **you don't need an orchestrator.**

If you're adding an orchestrator to feel sophisticated, delete it.

---

## The Dark Factory

The full end-state of agentic engineering. Named after lights-out manufacturing plants that run without humans on the floor.

> Humans inspect. They do not operate.

### The Flow

```mermaid
sequenceDiagram
    participant Ticket as Jira / Linear
    participant Hook as Webhook
    participant Agent as Cloud Agent
    participant Tools as MCP (code, tests, PR)
    participant Human as You

    Ticket->>Hook: Ticket created
    Hook->>Agent: Trigger agent run
    Agent->>Tools: Read spec, pull context via MCP
    Agent->>Tools: Write code, run harness
    Agent->>Tools: Open PR, post summary
    Tools-->>Human: PR ready for review
    Human->>Ticket: Approve / close
```

The human's job is reduced to one question: **ship or don't ship?**

### Prerequisites

You cannot run a dark factory safely without all of these. Missing any one turns it into a code-deletion factory:

| Prerequisite | Why it's non-negotiable |
|-------------|----------------------|
| **Robust harness** | Green means green. The tests must be trustworthy enough that passing them = safe to ship. |
| **Well-defined skills** | One per recurring task type. The agent needs a playbook, not improvisation. |
| **Hard rules** | Invariants you won't negotiate — files that must never be touched, patterns that must never be used. |
| **MCP with scoped permissions** | Least privilege for every server. The agent should not have access to anything it doesn't need. |
| **Review gate** | A human (or a high-confidence review agent) between PR and merge. No auto-merge until PR acceptance rate is proven over weeks. |
| **Observability** | Log every tool call, every file write, every test run. You need audit trails. |
| **Kill switch** | One command to halt all agent runs. When things go wrong, you need to stop fast. |
| **Ticket hygiene** | The input has to be clean. "Fix the checkout bug" with no repro is not a dark-factory-ready ticket. |

### What Still Breaks

The dark factory is a specialisation engine, not a generalist. These categories still need human attention:

| Failure Mode | Why |
|-------------|-----|
| **Ambiguous tickets** | "Improve the API" is not actionable. The agent will try anyway, often wrongly. |
| **Missing context** | A decision captured only in Slack 8 months ago. No MCP server will find it. |
| **Cross-service changes** | Touching `api`, `web`, and `mobile` in one ticket. The agent only sees one repo. |
| **Novel bugs** | No pattern match in training data. The agent needs a human's investigation. |
| **Security-sensitive paths** | Auth, payments, data deletion. Always human-reviewed, no exceptions. |

**Handling rule:** Deflect these to a human. The agent should comment on the ticket "I can't confidently handle this — here's why" and stop. Never guess.

---

## AI PR Review Agents

Third-party agents that sit in your CI/CD pipeline and review code before humans do. They're a useful layer between the dark-factory output and the human review gate.

| Tool | Strength | Link |
|------|----------|------|
| **CodeRabbit** | Detailed line-by-line AI review, diff summaries, fix suggestions | [coderabbit.ai](https://www.coderabbit.ai/) |
| **Greptile** | Deep codebase-aware reviews — understands patterns across the whole repo | [greptile.com](https://greptile.com/) |
| **GitHub Copilot Code Review** | Native GitHub integration, seamless PR workflow | [docs.github.com](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/request-a-code-review/use-code-review) |
| **Custom Agent** | Your own review agent with your company's specific skills and rules | Build your own |

**How to layer them:**
- Run **one off-the-shelf reviewer** (CodeRabbit or Greptile) for breadth — it catches the common patterns.
- Run a **custom agent** with your `code-review` skill for depth — it checks your specific conventions.
- **Don't stack three** — reviews conflict, signal dies, developers start ignoring all of them.

---

## A Real Day — My Full AI Dev Lifecycle

No abstractions. Here's what an actual day looks like. Treat it as one working example, not a prescription.

**The Setup:**
- **IDE:** Cursor (primary) + Claude Code in the terminal for anything agent-heavy.
- **CLIs:** `acli` (Atlassian CLI, for Jira in terminal) + `gh` (GitHub CLI).
- **Model defaults:** Sonnet 4.6 for implementation; Opus 4.7 for spec and review.

**The Day:**

| Phase | What happens | Tools |
|-------|-------------|-------|
| **Morning — Ticket** | Jira ticket opens in Cursor via MCP. No context switching — never open Jira in a browser. | `acli`, MCP (Jira) |
| **Spec** | Ask Opus (thinking ON) to write a spec from the ticket + relevant code context. ~2 min. Review in the IDE. | Opus, `@file`, `@folder` |
| **Spec Review** | Read the spec. Five review questions. 1-2 rounds of "expand the concurrency section" / "add the logged-out edge case." | Human judgment |
| **Implementation** | Hand the spec to Sonnet (thinking OFF) with skills + rules loaded. Agent writes code, runs harness, fixes failures, reports back. | Sonnet, Cursor Agent |
| **Harness** | `pnpm test`, `pnpm typecheck`, `pnpm lint` — all in the Cursor terminal, all run by the agent, all must be green. | Automated |
| **PR** | Agent writes the PR description, links to spec doc, tags reviewers. `gh pr create` from the terminal. | `gh` CLI |
| **AI Review** | CodeRabbit runs first (breadth). Custom review agent runs second (depth). Only then do I ping a human reviewer. | CodeRabbit, Custom Agent |
| **Deploy** | Pipeline triggered via `gh workflow run` or MCP server. Still in the terminal. Never leave the IDE. | `gh` CLI, MCP |

**Key principle:** I never leave the IDE. That's not a flex — it's the point. Every context switch is a tax on attention.

### My Agent Team Setup

| Agent | Model | Job |
|-------|-------|-----|
| **Orchestrator** (`feature-orchestrator`) | Opus | Reads ticket, decomposes, assigns, integrates results |
| **Spec Agent** | Opus (thinking ON) | Long-context planning, architecture, edge case identification |
| **Implementation Agent** | Sonnet (thinking OFF) | Writes and iterates code against the spec + harness |
| **Review Agent** | Sonnet | Runs `code-review` skill, custom GitHub reviewer, RESPECT checklist |

**Where human judgment is still essential:**
- **Picking which tickets** to send through the dark factory — not all of them.
- **Final diff read** — every time, no exceptions.
- **Architecture calls** on the ambiguous cases — when the spec can go two ways.
- **Resolving conflicts** between reviewers, human or AI.
- **Trade-offs and product intent** — the agent doesn't know your roadmap.

The tools got faster. The judgment work didn't go away; it moved up the stack.

### What I Had to Unlearn

- **Writing every line by hand.** I was proud of this for 15 years. Letting go was hard. I was faster than the AI on minute 1. I was slower on hour 1.
- **Not trusting the spec.** I used to write specs as documentation theatre, not execution plans. Now they're executed literally. A vague spec is worse than no spec.
- **Micromanaging the agent.** Reading each turn's output, interrupting, "reviewing as it types." That's Stage 2 in a trench coat. The harness is supposed to catch errors, not you watching the terminal.
- **"I'll just do it myself, it's faster."** Almost always wrong once the harness is in place. The first time is slower. Every subsequent time is 5× faster.
- **Confusing typing with engineering.** The work is the judgment, not the keystrokes. Letting go of the keyboard at the right moments is the whole game.

---

*Sources and further reading: All definitions are traceable to official documentation.*

| Category | References |
|----------|-----------|
| **Claude / Anthropic** | [Models](https://docs.claude.com/en/docs/about-claude/models) · [Extended thinking](https://docs.claude.com/en/docs/build-with-claude/extended-thinking) · [Skills](https://code.claude.com/docs/en/skills) · [Sub-agents](https://code.claude.com/docs/en/sub-agents) · [Memory](https://code.claude.com/docs/en/memory) |
| **MCP** | [Introduction](https://modelcontextprotocol.io/introduction) · [Architecture](https://modelcontextprotocol.io/docs/learn/architecture) · [Server concepts](https://modelcontextprotocol.io/docs/learn/server-concepts) · [Servers](https://github.com/modelcontextprotocol/servers) |
| **Cursor** | [Rules](https://cursor.com/docs/context/rules) · [Agent](https://cursor.com/docs/agent/overview) · [`@` symbols](https://cursor.com/docs/context/@-symbols) |
| **GitHub Copilot** | [Instructions](https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions) · [Code review](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/request-a-code-review/use-code-review) |
| **Standards** | [AGENTS.md](https://agents.md/) · [Agent Skills](https://agentskills.io) |
| **PR Review Agents** | [CodeRabbit](https://www.coderabbit.ai/) · [Greptile](https://greptile.com/) |
