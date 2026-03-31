# SurveyJS MCP Server — Master Implementation Plan

**Version:** 1.0  
**Created:** March 30, 2026  
**Status:** Planning  
**Estimated Duration:** 4–5 weeks (single developer)

---

## Executive Summary

This document is the master plan for implementing an MCP (Model Context Protocol) server that exposes the SurveyJS Form Library (`survey-core`) as structured tools for AI agents. The server enables AI clients (VS Code Copilot, Claude Desktop, Cursor) to create, edit, validate, simulate, and manage surveys via natural language instructions translated into precise MCP tool calls.

The implementation is divided into **6 phases across 5 documents**, each covering a distinct workstream with step-by-step instructions, code evidence, verification criteria, and a progress tracker.

---

## Plan Documents Index

| # | Document | Phase | Description | Est. Duration |
|---|----------|-------|-------------|---------------|
| 1 | [01-ENVIRONMENT-SETUP.md](01-ENVIRONMENT-SETUP.md) | Phase 1 | Node.js, TypeScript, project scaffolding, dependencies | 2–3 days |
| 2 | [02-CORE-INFRASTRUCTURE.md](02-CORE-INFRASTRUCTURE.md) | Phase 2 | SurveyManager, MCP server bootstrap, transport, error handling | 3–4 days |
| 3 | [03-TOOL-IMPLEMENTATION.md](03-TOOL-IMPLEMENTATION.md) | Phase 3 | All 60 MCP tools across 9 categories | 8–10 days |
| 4 | [04-PERSISTENCE-AND-PREVIEW.md](04-PERSISTENCE-AND-PREVIEW.md) | Phase 4 | SQLite database, version history, live preview server | 4–5 days |
| 5 | [05-TESTING-AND-DEPLOYMENT.md](05-TESTING-AND-DEPLOYMENT.md) | Phase 5–6 | Unit/integration tests, client config, deployment | 4–5 days |
| 6 | [PROGRESS-TRACKER.md](PROGRESS-TRACKER.md) | — | Consolidated checklist with status tracking | Ongoing |

---

## System Overview

### What We Are Building

An MCP server that:
1. Accepts MCP tool calls from AI clients over **Streamable HTTP (SSE)** transport
2. Translates each tool call into **SurveyJS `survey-core` API** operations
3. Manages survey instances in memory with **LRU caching** and **SQLite persistence**
4. Pushes live updates to a **browser preview** via WebSocket after every mutation
5. Returns structured results to the AI agent confirming what was done

### Architecture (Verified Against Source)

```
  ┌──────────────────────────────┐
  │        AI Client(s)          │
  │  (VS Code, Claude Desktop,  │
  │   Cursor, custom)           │
  └─────────────┬────────────────┘
                │
                │  MCP Protocol over Streamable HTTP
                │  (JSON-RPC 2.0 + SSE)
                ▼
  ┌──────────────────────────────────────────────────────────┐
  │                  SurveyJS MCP Server                     │
  │                                                          │
  │   ┌────────────┐   ┌──────────────┐   ┌──────────────┐  │
  │   │ MCP Layer  │   │  Survey      │   │  Preview     │  │
  │   │ (Tools,    │──▶│  Manager     │──▶│  Server      │  │
  │   │  Sessions) │   │  (Core Logic)│   │  (HTTP + WS) │  │
  │   └────────────┘   └──────┬───────┘   └──────┬───────┘  │
  │                           │                   │          │
  │                    ┌──────▼───────┐           │          │
  │                    │  survey-core │           │          │
  │                    │  (SurveyJS)  │           │          │
  │                    └──────────────┘           │          │
  │                           │                   │          │
  │                    ┌──────▼───────┐           │          │
  │                    │   SQLite     │           │          │
  │                    │   Database   │           │          │
  │                    └──────────────┘           │          │
  └──────────────────────────────────────────────────────────┘
                                                  │
                                                  │ WebSocket push
                                                  ▼
                                        ┌──────────────────┐
                                        │   Web Browser    │
                                        │  (Live Preview)  │
                                        └──────────────────┘
```

### API Verification Summary

Every API referenced in this plan has been verified against the `survey-core` source code in this repository:

| Source File | Verified APIs | Source Location |
|-------------|---------------|-----------------|
| `survey.ts` | `SurveyModel`, `fromJSON`, `toJSON`, `addNewPage`, `removePage`, `getPageByName`, `getQuestionByName`, `getAllQuestions`, `getAllPanels`, `setValue`, `getValue`, `nextPage`, `prevPage`, `doComplete`, `validate`, `runExpression`, `applyTheme`, `dispose`, `triggers`, `calculatedValues`, `locale` | `packages/survey-core/src/survey.ts` |
| `panel.ts` | `addNewQuestion`, `addNewPanel`, `removeElement` | `packages/survey-core/src/panel.ts` |
| `question_custom.ts` | `ComponentCollection.Instance.add()`, `.remove()` | `packages/survey-core/src/question_custom.ts` |
| `jsonobject.ts` | `Serializer.addProperty()`, `.getProperties()`, `.createClass()` | `packages/survey-core/src/jsonobject.ts` |
| `functionsfactory.ts` | `FunctionFactory.Instance.register()`, `.unregister()`, `.getAll()` | `packages/survey-core/src/functionsfactory.ts` |
| `global_variables_utils.ts` | `DomWindowHelper.isAvailable()` — confirms headless Node.js safety | `packages/survey-core/src/global_variables_utils.ts` |
| `validator.ts` | `SurveyValidator`, `NumericValidator`, `TextValidator`, `RegexValidator`, `EmailValidator`, `ExpressionValidator`, `AnswerCountValidator` | `packages/survey-core/src/validator.ts` |
| `trigger.ts` | `Trigger`, `SurveyTrigger`, all 6 trigger subtypes | `packages/survey-core/src/trigger.ts` |
| `calculatedValue.ts` | `CalculatedValue` class | `packages/survey-core/src/calculatedValue.ts` |
| `localizablestring.ts` | `LocalizableString`, `setLocaleText()` | `packages/survey-core/src/localizablestring.ts` |
| `surveyStrings.ts` | `surveyLocalization` singleton | `packages/survey-core/src/surveyStrings.ts` |

### Technology Stack

| Layer | Technology | Version | Justification |
|---|---|---|---|
| **Runtime** | Node.js | 20+ (LTS) | Required for `survey-core` (TypeScript library) |
| **Language** | TypeScript | 5.x | Shares type system with `survey-core`, compile-time safety |
| **MCP SDK** | `@modelcontextprotocol/sdk` | ^1.28 | Tier 1 SDK — 100% protocol conformance, best support SLA |
| **Schema** | Zod | ^3.24 | Input/output validation for MCP tools |
| **Survey** | `survey-core` | ^2.5.3 | The SurveyJS library — headless-safe via `DomWindowHelper` |
| **Database** | `better-sqlite3` | ^11.0 | Zero-config ACID persistence, native N-API |
| **HTTP** | Express | ^4.21 | Hosts Streamable HTTP transport |
| **WebSocket** | `ws` | ^8.18 | Pushes live preview updates to browser |
| **Preview** | `survey-js-ui` | ^2.5.3 | Vanilla JS survey renderer (browser-side) |
| **Build** | `tsc` (prod) / `tsx` (dev) | — | TypeScript compilation |
| **Testing** | Vitest | ^1.2 | Fast, ESM-native test runner |

### Why Each Technology Was Chosen

1. **TypeScript over Python/Go** — `survey-core` is a TypeScript library. Any other language would require IPC to a Node.js subprocess or re-implementing the SurveyJS API — unacceptable trade-offs.

2. **Streamable HTTP over stdio** — Supports multiple concurrent clients, remote deployment, session management, and SSE streaming. stdio is single-client only.

3. **SQLite over PostgreSQL** — Zero-config, single-file, ACID. Sufficient for Phase 1 (single team). The persistence layer is abstracted behind a repository interface, so PostgreSQL migration is a drop-in swap.

4. **`survey-core` headless safety** — Verified: `DomWindowHelper.isAvailable()` in `packages/survey-core/src/global_variables_utils.ts` guards all DOM access. `SurveyModel` works fully in Node.js without a browser.

---

## Implementation Phases

### Phase 1: Environment Setup (Days 1–3)
**Document:** [01-ENVIRONMENT-SETUP.md](01-ENVIRONMENT-SETUP.md)

- [ ] Install Node.js 20+ LTS
- [ ] Initialize project with `package.json`
- [ ] Configure TypeScript (`tsconfig.json`)
- [ ] Install all dependencies
- [ ] Create project directory structure
- [ ] Verify `survey-core` works in Node.js (headless test)
- [ ] Verify MCP SDK imports

### Phase 2: Core Infrastructure (Days 4–7)
**Document:** [02-CORE-INFRASTRUCTURE.md](02-CORE-INFRASTRUCTURE.md)

- [ ] Implement `SurveyManager` singleton (state management)
- [ ] Implement `types.ts` (shared TypeScript types)
- [ ] Implement `error-formatter.ts` (structured error responses)
- [ ] Implement MCP server bootstrap (`server.ts`)
- [ ] Implement Streamable HTTP transport (`transport.ts`)
- [ ] Implement session management
- [ ] Implement tool registry pattern (`tools/index.ts`)
- [ ] Verify MCP client can connect and list tools

### Phase 3: Tool Implementation (Days 8–17)
**Document:** [03-TOOL-IMPLEMENTATION.md](03-TOOL-IMPLEMENTATION.md)

- [ ] **Category 1:** Survey Lifecycle (8 tools)
- [ ] **Category 2:** Structure Management (12 tools)
- [ ] **Category 3:** Question Configuration (8 tools)
- [ ] **Category 4:** Conditional Logic (8 tools)
- [ ] **Category 5:** Validation (5 tools)
- [ ] **Category 6:** Localization (5 tools)
- [ ] **Category 7:** Theming (3 tools)
- [ ] **Category 8:** Survey Simulation (7 tools)
- [ ] **Category 9:** Extensibility (4 tools)

### Phase 4: Persistence & Preview (Days 18–22)
**Document:** [04-PERSISTENCE-AND-PREVIEW.md](04-PERSISTENCE-AND-PREVIEW.md)

- [ ] Implement SQLite database layer (`database.ts`)
- [ ] Implement repository interface and SQLite implementation
- [ ] Implement LRU cache with hydration/dehydration
- [ ] Implement version history (survey_versions table)
- [ ] Implement live preview HTTP server
- [ ] Implement WebSocket push updates
- [ ] Implement `afterMutation()` hook
- [ ] Create preview HTML page

### Phase 5: Testing (Days 23–25)
**Document:** [05-TESTING-AND-DEPLOYMENT.md](05-TESTING-AND-DEPLOYMENT.md)

- [ ] Write SurveyManager unit tests
- [ ] Write tool handler unit tests (per category)
- [ ] Write repository/persistence tests
- [ ] Write integration tests (full workflow end-to-end)
- [ ] Run all tests, achieve >80% coverage

### Phase 6: Deployment & Configuration (Days 26–28)
**Document:** [05-TESTING-AND-DEPLOYMENT.md](05-TESTING-AND-DEPLOYMENT.md)

- [ ] Configure environment variables
- [ ] Set up MCP client configurations (VS Code, Claude Desktop, Cursor)
- [ ] Test end-to-end with real AI client
- [ ] Write deployment documentation
- [ ] Prepare for Phase 2 scaling (team server)

---

## Critical Path

```
Phase 1 ──▶ Phase 2 ──▶ Phase 3 ──▶ Phase 4 ──▶ Phase 5 ──▶ Phase 6
 Setup      Core       Tools       Persist     Test        Deploy
 (3 days)   (4 days)   (10 days)   (5 days)    (3 days)    (3 days)
```

**Blockers:**
- Phase 2 depends on Phase 1 (project must build)
- Phase 3 depends on Phase 2 (SurveyManager + server must exist)
- Phase 4 can partially overlap with late Phase 3 (DB layer is independent)
- Phase 5 can start as soon as each tool category is complete  
- Phase 6 requires all tests passing

---

## Risk Register

| Risk | Impact | Likelihood | Mitigation |
|------|--------|------------|------------|
| `survey-core` API changes in minor version | Medium | Low | Pin exact version `2.5.3`. Source line references verified. |
| MCP SDK v2 breaking changes | Low | Low | v2 API surface (`McpServer`, `registerTool`) unchanged per docs. Package rename only. |
| SQLite write contention under load | Medium | Medium | LRU cache reduces writes. Phase 2 swaps to PostgreSQL via repository interface. |
| WebSocket disconnection during preview | Low | Medium | Client auto-reconnects. Preview is non-critical — tools still work. |
| Complex matrix question edge cases | Medium | Medium | Extensive tests for matrix types. Use JSON round-trip (`toJSON`/`fromJSON`) for safety. |

---

## Success Criteria

| Criterion | Metric |
|-----------|--------|
| All 60 tools registered and callable | `tools/list` returns 60 tools |
| MCP client connects successfully | VS Code Copilot/Claude Desktop can connect and call tools |
| Survey CRUD operations work | Create → Edit → Export → Delete cycle completes |
| Live preview renders | Browser at `:9876` shows survey after mutation |
| Persistence works | Server restart preserves surveys |
| Tests pass | >80% code coverage, 0 failures |
| Full workflow completes | AI agent can build a multi-page survey from natural language |

---

## How to Use This Plan

1. **Start with** [01-ENVIRONMENT-SETUP.md](01-ENVIRONMENT-SETUP.md) — set up your development environment
2. **Follow each phase sequentially** — complete verification steps before moving on
3. **Track progress** in [PROGRESS-TRACKER.md](PROGRESS-TRACKER.md) — update checkboxes as you go
4. **Each step includes:**
   - What to do (action)
   - Why (rationale linking to architecture docs)
   - Code to write (exact implementation)
   - How to verify (test commands, expected output)
   - Source evidence (links to `survey-core` source files)

---

## Reference Documentation

| Document | Path | Description |
|----------|------|-------------|
| MCP Overview | `docs/mcp/00-MCP-OVERVIEW.md` | Design overview, tool categories |
| Architecture | `docs/mcp/ARCHITECTURE.md` | Full system architecture, 1087 lines |
| Survey Lifecycle Tools | `docs/mcp/01-MCP-TOOLS-SURVEY-LIFECYCLE.md` | 8 lifecycle tools |
| Structure Tools | `docs/mcp/02-MCP-TOOLS-STRUCTURE.md` | 12 structure tools |
| Question Tools | `docs/mcp/03-MCP-TOOLS-QUESTIONS.md` | 8 question config tools |
| Logic Tools | `docs/mcp/04-MCP-TOOLS-LOGIC.md` | 8 logic/expression tools |
| Validation Tools | `docs/mcp/05-MCP-TOOLS-VALIDATION.md` | 5 validation tools |
| Localization Tools | `docs/mcp/06-MCP-TOOLS-LOCALIZATION.md` | 5 localization tools |
| Theming Tools | `docs/mcp/07-MCP-TOOLS-THEMING.md` | 3 theming tools |
| Simulation Tools | `docs/mcp/08-MCP-TOOLS-SIMULATION.md` | 7 simulation tools |
| Extensibility Tools | `docs/mcp/09-MCP-TOOLS-EXTENSIBILITY.md` | 4 extensibility tools |
| Implementation Guide | `docs/mcp/10-MCP-IMPLEMENTATION-GUIDE.md` | Code patterns, SurveyManager |
| Project Overview | `docs/agent/01-PROJECT-OVERVIEW.md` | SurveyJS project structure |
| Core Concepts | `docs/agent/02-ARCHITECTURE-AND-CORE-CONCEPTS.md` | SurveyJS internals |
| Question Types | `docs/agent/03-QUESTION-TYPES-REFERENCE.md` | All question types |
| Survey Model | `docs/agent/04-SURVEY-MODEL-AND-LIFECYCLE.md` | SurveyModel API details |
| Expressions | `docs/agent/05-EXPRESSION-AND-CONDITION-SYSTEM.md` | Expression engine |
| Localization/Theming | `docs/agent/06-LOCALIZATION-AND-THEMING.md` | Locale & theme API |
| Custom Types | `docs/agent/07-CUSTOM-QUESTION-TYPES.md` | Custom question registration |

---

*End of Master Plan. Proceed to [01-ENVIRONMENT-SETUP.md](01-ENVIRONMENT-SETUP.md).*
