# Session Conversation — 12 June 2026

**Topic:** Claude Code Skills Setup — Impeccable, Superpowers, Figma, UI UX Pro Max

---

## [Human]

```
npx impeccable skills install
```

---

## [Assistant]

Impeccable skills installed successfully into `.claude/`. You can now run `/impeccable init` to set up design context.

---

## [Human]

```
impeccable init
```

---

## [Assistant]

*(Ran `/impeccable init` skill — project setup flow initiated)*

---

## [Human]

Please analyze this codebase and create a CLAUDE.md file, which will be given to future instances of Claude Code to operate in this repository.

What to add:
1. Commands that will be commonly used, such as how to build, lint, and run tests.
2. High-level code architecture and structure so that future instances can be productive more quickly.

---

## [Assistant]

Created `CLAUDE.md` at the repo root. It covers:

- **What the repo is** — the Impeccable skill install location, not a standalone app
- **All 22 sub-commands** with descriptions, plus the allowed tool invocation pattern
- **Architecture in four layers**: context (PRODUCT.md/DESIGN.md), scripts (key entry points), reference files (per-command flow definitions), and live mode internals
- **Anti-pattern detection engine** — the four parallel analysis modes and WCAG thresholds
- **Design rules** — the absolute bans and the key constraints on color, typography, motion, and layout that future instances must not violate in generated code

---

## [Human]

Please find the repo named "superpower" in GitHub and install it.

---

## [Assistant]

Found several repos. Confirmed: **obra/superpowers** — *"An agentic skills framework & software development methodology that works."*

Cloned and installed all 14 Superpowers v5.1.0 skills into `.claude/skills/`:

| Skill | Purpose |
|---|---|
| `brainstorming` | Socratic design refinement before writing code |
| `writing-plans` | Detailed implementation plans with file paths & code |
| `subagent-driven-development` | Parallel subagents with two-stage review |
| `executing-plans` | Batch execution with human checkpoints |
| `test-driven-development` | RED-GREEN-REFACTOR cycle enforcement |
| `systematic-debugging` | 4-phase root cause process |
| `verification-before-completion` | Confirm fixes actually work |
| `requesting-code-review` | Pre-review checklist |
| `receiving-code-review` | Responding to feedback |
| `using-git-worktrees` | Isolated branches per task |
| `finishing-a-development-branch` | Merge/PR/discard decision workflow |
| `dispatching-parallel-agents` | Concurrent subagent workflows |
| `writing-skills` | Create new skills following best practices |
| `using-superpowers` | Introduction to the system |

---

## [Human]

Next go to this repo https://github.com/figma/mcp-server-guide/tree/main/skills and install them all.

---

## [Assistant]

Cloned `figma/mcp-server-guide` and installed all 9 Figma skills into `.claude/skills/`:

| Skill | Purpose |
|---|---|
| `figma-use` | General Figma MCP usage |
| `figma-generate-design` | Generate designs via Figma MCP |
| `figma-generate-diagram` | Create diagrams in Figma |
| `figma-generate-library` | Build component libraries |
| `figma-create-new-file` | Create new Figma files |
| `figma-code-connect` | Connect code to Figma components |
| `figma-swiftui` | SwiftUI code generation from Figma |
| `figma-use-figjam` | FigJam whiteboard workflows |
| `figma-use-slides` | Figma Slides workflows |

**Total: 24 skills** across Impeccable, Superpowers, and Figma.

---

## [Human]

Explain me please, if I need to use it, how can I do?

---

## [Assistant]

### How to use your installed skills

Skills are invoked by typing a slash command in this chat:

```
/impeccable [subcommand] [target]
/brainstorming
/test-driven-development
/figma-use
```

**Impeccable** (UI/UX design)
```
/impeccable craft       ← full design+build flow
/impeccable shape       ← discovery interview before coding
/impeccable init        ← set up PRODUCT.md + DESIGN.md
/impeccable live        ← interactive browser iteration
/impeccable audit       ← a11y, perf, responsive checks
/impeccable polish      ← final quality pass
```

**Superpowers** (dev workflow)
```
/brainstorming
/writing-plans
/subagent-driven-development
/test-driven-development
/systematic-debugging
/using-git-worktrees
/finishing-a-development-branch
```

**Figma** (design-to-code)
```
/figma-use
/figma-generate-design
/figma-code-connect
/figma-swiftui
/figma-generate-diagram
```

**Practical workflow example:**
1. `/brainstorming` — refine the idea
2. `/writing-plans` — break into tasks
3. `/subagent-driven-development` — execute with subagents
4. `/impeccable craft` — design & build UI
5. `/finishing-a-development-branch` — create PR

> The Figma skills require the Figma MCP server to be connected.

---

## [Human]

```
npm install figma mcp
```

---

## [Assistant]

There's no npm package — the Figma MCP is a remote HTTP server. Ran the correct setup:

```bash
claude mcp add --transport http figma https://mcp.figma.com/mcp
```

Added to local config. The Figma MCP server is now configured at `https://mcp.figma.com/mcp`.

**Rate limits:**
- Starter plan / View seats: 6 tool calls/month
- Dev or Full seat on Professional/Organization/Enterprise: standard API rate limits

---

## [Human]

I must type every time I need you to use any skills? I thought that you can decide from my context and auto select the skill to use it.

---

## [Assistant]

You're right — skills are designed to be used automatically. Claude Code reads the skill files and decides which ones apply based on your request context. You don't need to type `/brainstorming` or `/figma-use` manually.

For example:
- *"I want to build a new feature"* → automatically follows brainstorming → writing-plans → subagent-driven-development
- *"Turn this Figma file into code"* → automatically uses Figma skills
- *"Redesign this dashboard"* → automatically runs through Impeccable

The slash commands are an *override* — if I pick the wrong skill or you want to force a specific one, you can type it explicitly. In normal use, just describe what you want.

---

## [Human]

```
https://ui-ux-pro-max-skill.nextlevelbuilder.io/
```

Install this skill.

---

## [Assistant]

Fetched the URL — the page only returns a placeholder title: *"UI UX Pro Max - Design Intelligence for Claude Code"* with no files, download links, or install instructions accessible via fetch.

Could not install — URL appears to be a JavaScript-rendered SPA, a coming-soon page, or gated content.

---

## [Human]

```
$ uipro init --ai claude
```

---

## [Assistant]

Ran via `npx uipro-cli`:

```
UI/UX Pro Max Installer

info Installing for: Claude Code (.claude/skills/)
✔ Generated from templates!
success UI/UX Pro Max installed successfully!
```

`ui-ux-pro-max` skill is now live in `.claude/skills/`. Includes:

- **67 UI styles** (glassmorphism, brutalism, bento grid, etc.)
- **96 color palettes** + **57 font pairings**
- **25 chart types**
- **13 tech stacks** — React, Next.js, Vue, Svelte, SwiftUI, React Native, Flutter, Tailwind, shadcn/ui, and more
- **99 UX guidelines**

Activates automatically when working on UI.

---

## [Human]

Please write all this conversation in HTML file and Markdown file.

---

## [Assistant]

Writing full conversation to:
- `conversation_12-06-2026.md`
- `conversation_12-06-2026.html`

Both saved to `/Users/martinfranck/BuildupClaude/`.

---

*End of session — 12 June 2026*
