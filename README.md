# ai-agent-workflows

> Installable pack of 33 custom AI agents, stack templates, and a skills library for Cursor, VS Code, and Claude Code.

## Problem

Using AI coding assistants across many projects means redefining the same agents (orchestrator, implementer, reviewer, tester) and the same stack templates every time. That is repetitive, drifts between projects, and makes it hard to keep a consistent quality bar. This pack installs a curated, versioned set into any project with one command.

## Goal

A published npm package / CLI (`ai-agent-pack-install`) that installs a curated agent / skill / template set into any project, backed by a multi-IDE adapter system and a template parity validator that stops framework variants from drifting.

## Approach

Node 20 + TypeScript CLI built on `@inquirer/prompts` and `ajv`. Agents are plain `.agent.md` files with YAML frontmatter defining handoffs. Ten stack templates (Next.js, SvelteKit, Angular, backend Node, .NET, Python, Go, Java, Rust, web) share a parity validator. IDE targets are pluggable via an adapter registry (`cli/tools.registry.json` + `cli/lib/adapters.ts`), currently with VS Code, Cursor, and Claude Code adapters.

## Implemented features

- 33 `*.agent.md` agent definitions covering orchestrator, implementers, reviewers, and specialists
- Embedded OpenSpec command workflow in the agent pipeline (`openspec propose` then `openspec apply`)
- 4 full stack scaffolds (Next.js, SvelteKit, NestJS, Python FastAPI) with real starter code, tests, and config
- 6 additional stack templates with standards and specs (Go, .NET, Java, Rust, Angular, web)
- Deduplicated skills library organized by category
- `ai-agent-pack-install` CLI with an interactive wizard and non-interactive `--yes` mode
- Tool registry and adapter system (`adapters.ts`, `paths.ts`, `pipeline.ts`, `registry.ts`)
- Template parity validator (`templates/tools/validate-parity.ts`) with its own test suite
- Companion docs folders (Database, Deploy, Design, Testing, Strategy, etc.)

## What's left to reach the goal

- [ ] Publish the package to npm
- [ ] Add cross-IDE integration test evidence
- [ ] Complete remaining stack scaffolds (Go, .NET, Java, Rust, Angular, web)

## Getting started

```bash
npm install

# Interactive (same CLI as above)
npm run pack:install

# Non-interactive
npm run pack:install -- --yes --targets vscode,cursor

# Validate template parity after editing templates/**
npm run templates:test-parity
npm run templates:validate-parity
```

## Two Modes: Install vs Create

This CLI operates in two distinct modes:

### Install Mode (Default)
Installs agents, skills, and templates into **existing** IDE configurations (VS Code, Cursor, Claude Code).

```bash
# Interactive install into VS Code / Cursor / Claude Code prompts folders
npm run pack:install

# Non-interactive install
npm run pack:install -- --yes --targets vscode,cursor
```

**What it does:** Copies agent definitions, skills, and template references into your IDE's prompts directory. No project files are created.

### Create Mode (Project Scaffolding)
Scaffolds new projects from templates. Projects include starter code, tests, and config.

```bash
# Interactive wizard
npm run pack:install -- create

# Scaffold specific project types (see examples below)
npm run pack:install -- create <archetype> <name> [options]
```

**What it does:** Creates a complete project directory with source code, tests, configuration, and generated standards artifacts (`AGENTS.md`, `.cursor/rules`, conventions).

### Generated Standards Artifacts

Create mode generates three **authoritative** project-local standards artifacts that AI agents use as the source of truth for stack conventions:

1. **`AGENTS.md`** - Defines the agent roles, handoffs, and recommended skill families for the project
   - Driven by template-spec.yaml data
   - Agents should consult this before starting work
   - Skills listed here are workspace-installable recommendations

2. **`.cursor/rules`** - Project-specific Cursor IDE rules encoding stack conventions
   - Marks **REQUIRED** vs optional conventions (state management, styling, testing, logging)
   - For Next.js/React stacks: enforces TanStack Query + Zustand + Tailwind CSS + structured logging
   - Template version traceable to source template-spec.yaml

3. **`docs/conventions.md`** - Human-readable engineering conventions document
   - Expanded version of .cursor/rules for onboarding and reference
   - Includes project structure, testing patterns, and code style guidelines
   - Also marks REQUIRED conventions

**Key principle:** These artifacts are generated from `template-spec.yaml` data, not hardcoded strings. When conventions are marked REQUIRED, they must not be changed without template version bump and team approval.

## Create Mode Examples

### Frontend Projects

```bash
# Next.js frontend (default)
npm run pack:install -- create frontend my-app

# SvelteKit frontend
npm run pack:install -- create frontend my-app --stack sveltekit

# With TanStack Tailwind preset (standardized defaults)
npm run pack:install -- create frontend my-app --stack nextjs --preset tanstack-tailwind --yes
```

**Generated artifacts:**
- Complete Next.js or SvelteKit app with App Router / SvelteKit routing
- Zustand + TanStack Query state management (Next.js) or Svelte stores + TanStack Query (SvelteKit)
- Sample features: reports, admin/feature-flags
- Vitest unit tests + Playwright e2e tests
- `AGENTS.md` with stack-specific agents
- `.cursor/rules` encoding state management conventions

### Backend Projects

```bash
# NestJS backend (default)
npm run pack:install -- create backend api-service

# FastAPI Python backend
npm run pack:install -- create backend api-service --stack python
```

**Generated artifacts:**
- Complete backend service with health, reports, and admin endpoints
- TypeORM (NestJS) or Pydantic (FastAPI)
- Unit and e2e tests
- `AGENTS.md` with backend-specific agents
- `.cursor/rules` with API conventions

### Fullstack Projects

```bash
# Next.js frontend + FastAPI backend
npm run pack:install -- create fullstack customer-portal --frontend nextjs --backend python

# SvelteKit frontend + NestJS backend
npm run pack:install -- create fullstack customer-portal --frontend sveltekit --backend node_nestjs
```

**Generated artifacts:**
- Both frontend and backend scaffolds in one project
- Shared `AGENTS.md` referencing both frontend and backend agents
- Unified `.cursor/rules` with full-stack conventions

### Presets

Presets provide curated, opinionated defaults for specific use cases. Presets work as **overlays** that fill gaps and document standards without replacing or downgrading existing scaffold dependencies.

**How Presets Work:**
- **Fill-gaps-only**: Presets add missing dependencies but never replace or downgrade existing scaffold versions
- **Document opinions**: Standards are documented in `AGENTS.md`, `.cursor/rules`, and `conventions.md`
- **Preserve scaffold configs**: No config file duplication or overwriting

**`tanstack-tailwind`** — Standardized defaults for Next.js and SvelteKit projects
- **State Management:** TanStack Query (server state) + Zustand (Next.js client) or Svelte stores (SvelteKit client)
- **Styling:** Tailwind CSS
- **Testing:** Vitest (unit) + Playwright (E2E)
- **Next.js**: Adds Tailwind 3 tooling; scaffold already has Query ^5.59, Zustand ^5, Vitest ^2.1, Playwright ^1.48
- **SvelteKit**: Adds nothing; scaffold already has Query ^5.59, Tailwind 4, Vitest ^2.1, Playwright ^1.48
- **Generated artifacts:** Project-local AGENTS.md, .cursor/rules, and conventions.md document these standards

### Available Stacks

**Frontend:**
- ✅ `nextjs` — Next.js 15 with Zustand + TanStack Query (full scaffold)
- ✅ `sveltekit` — SvelteKit 2 with Skeleton UI + TanStack Query (full scaffold)
- ⏳ `angular` — Angular 17+ with NgRx (standards defined)
- ⏳ `web` — Vanilla web (standards defined)

**Backend:**
- ✅ `node_nestjs` — NestJS with TypeORM (full scaffold)
- ✅ `python` — FastAPI with Pydantic (full scaffold)
- ⏳ `go` — Fiber framework (standards defined)
- ⏳ `dotnet` — ASP.NET Core (standards defined)
- ⏳ `java` — Spring Boot (standards defined)
- ⏳ `rust` — Axum framework (standards defined)

Stacks with ✅ have complete scaffolds with starter code, tests, and config. Stacks with ⏳ have standards defined but scaffold implementation is planned.

### Stack Catalog Contract

Available stack options are loaded from `templates/shared/stack-catalog.yaml` (the single source of truth). A stack appears in the CLI **only if** it has complete standards and templates in this repo.

**To add a new stack:**
1. Create templates and standards in `templates/{stack}/`
2. Add catalog entry in `templates/shared/stack-catalog.yaml`
3. CLI automatically picks up the new option

See `docs/create-project-catalog-contract.md` for the complete contract.

Generated projects never contain API keys, credentials, or model/provider settings.

### Current Status

✅ Command surface (issue #32)  
✅ Template materialization engine (issue #33)  
✅ Real scaffold starters for nextjs, sveltekit, node_nestjs, python (issues #48, #51)  
✅ Template variable rendering and generated standards artifacts  
✅ TanStack Tailwind preset system (issue #35)  
✅ Documentation and e2e tests (issue #36)

Projects include starter code, tests, and config. The preset system applies opinionated defaults (state management, styling, testing) and documents them in generated project-local artifacts.

## Composition

Agents can compose with other agent frameworks and tools. See [Design/composition.md](./Design/composition.md) for integration patterns and handoff points.

## Status

Core installer, agents, templates, and tests are in place. Create-project scaffolding with template materialization engine, real scaffold starters, and preset system functional (issues #32-#33, #35, #36, #48). Primary remaining work is npm publication and completing the remaining stack scaffolds.
