# SurveyJS MCP Server — Design Overview

> **Purpose:** Define an MCP (Model Context Protocol) server that exposes SurveyJS Form Library capabilities to AI agents, enabling programmatic creation, editing, validation, and management of surveys.

---

## Table of Contents

- [1. What This MCP Server Will Do](#1-what-this-mcp-server-will-do)
- [2. Architecture](#2-architecture)
- [3. Tool Categories](#3-tool-categories)
- [4. Design Principles](#4-design-principles)
- [5. Documentation Index](#5-documentation-index)

---

## 1. What This MCP Server Will Do

The SurveyJS MCP server will expose the `survey-core` library's programmatic API as MCP tools, allowing an AI agent to:

1. **Create surveys** from scratch or from JSON definitions
2. **Read/inspect** survey structure, questions, pages, panels, and their properties
3. **Edit surveys** — add/remove/modify pages, panels, questions, choices, validators, triggers, and expressions
4. **Validate** survey definitions and individual question configurations
5. **Manage conditional logic** — set up `visibleIf`, `enableIf`, `requiredIf`, triggers, and calculated values
6. **Configure localization** — set locale, override strings, add translations
7. **Apply themes** — apply built-in or custom themes
8. **Export/import** — serialize surveys to JSON and deserialize from JSON
9. **Simulate** survey execution — set values, navigate pages, trigger validation, and read results
10. **Register custom components** — add custom question types, properties, and expression functions

### Why MCP?

The Model Context Protocol allows AI agents to interact with structured tools. By wrapping SurveyJS in an MCP server, an agent can build and manage complex surveys through natural language instructions translated into precise tool calls — without needing to know the SurveyJS API internals.

---

## 2. Architecture

```
┌───────────────┐     MCP Protocol      ┌──────────────────────────┐
│   AI Agent    │ ◄──────────────────── │   SurveyJS MCP Server    │
│ (Claude, etc) │ ──────────────────► │                          │
└───────────────┘    Tool calls &       │  ┌────────────────────┐ │
                     Results            │  │   Tool Handlers    │ │
                                        │  │   (MCP Tools)      │ │
                                        │  └────────┬───────────┘ │
                                        │           │             │
                                        │  ┌────────▼───────────┐ │
                                        │  │   SurveyManager    │ │
                                        │  │   (State Manager)  │ │
                                        │  └────────┬───────────┘ │
                                        │           │             │
                                        │  ┌────────▼───────────┐ │
                                        │  │   survey-core      │ │
                                        │  │   (SurveyModel,    │ │
                                        │  │    Serializer,     │ │
                                        │  │    etc.)           │ │
                                        │  └────────────────────┘ │
                                        └──────────────────────────┘
```

### Key Components

| Component | Responsibility |
|-----------|----------------|
| **MCP Server** | Exposes tools via MCP protocol (stdio or SSE transport) |
| **Tool Handlers** | Map MCP tool calls to SurveyJS API operations |
| **SurveyManager** | Manages survey instances in memory, provides CRUD operations on surveys |
| **survey-core** | The SurveyJS library — provides `SurveyModel`, `Serializer`, `ComponentCollection`, etc. |

### State Management

The MCP server maintains an in-memory registry of active survey instances:

```typescript
// Conceptual state
interface SurveyRegistry {
  surveys: Map<string, SurveyModel>;  // surveyId → SurveyModel instance
  activeSurveyId: string | null;       // Currently active survey for context
}
```

Each survey is identified by a unique `surveyId` (generated or user-provided). Tools operate on either:
- The **active survey** (implicit context), or
- A specific survey by `surveyId` (explicit targeting)

---

## 3. Tool Categories

The MCP server exposes tools organized into 9 categories:

| # | Category | Tools | Description |
|---|----------|-------|-------------|
| 1 | [Survey Lifecycle](01-MCP-TOOLS-SURVEY-LIFECYCLE.md) | 8 | Create, load, export, clone, list, delete, activate surveys |
| 2 | [Structure Management](02-MCP-TOOLS-STRUCTURE.md) | 12 | Add/remove/reorder pages, panels, questions |
| 3 | [Question Configuration](03-MCP-TOOLS-QUESTIONS.md) | 8 | Configure question properties, choices, columns, items |
| 4 | [Conditional Logic](04-MCP-TOOLS-LOGIC.md) | 8 | Set conditions, triggers, calculated values, expressions |
| 5 | [Validation](05-MCP-TOOLS-VALIDATION.md) | 5 | Add validators, configure validation mode, validate survey |
| 6 | [Localization](06-MCP-TOOLS-LOCALIZATION.md) | 5 | Set locale, override strings, add translations |
| 7 | [Theming](07-MCP-TOOLS-THEMING.md) | 3 | Apply themes, get theme info, set CSS variables |
| 8 | [Survey Simulation](08-MCP-TOOLS-SIMULATION.md) | 7 | Set values, navigate, complete, read results, read state |
| 9 | [Extensibility](09-MCP-TOOLS-EXTENSIBILITY.md) | 4 | Register custom types, properties, expression functions |

**Total: ~60 tools**

---

## 4. Design Principles

### 4.1 JSON-First

All survey definitions flow as JSON. The MCP server handles `SurveyModel` instantiation internally — the agent works with JSON structures.

### 4.2 Idempotent Operations

Tools that set properties are idempotent — calling them twice with the same arguments produces the same result. This makes agent retry logic safe.

### 4.3 Granular Tools

Each tool does one thing well. Rather than a single "edit survey" tool, there are specific tools for "add question", "set question property", "add validator", etc. This gives the agent precise control and clear semantics.

### 4.4 Rich Return Values

Tools return structured results including the affected resource state, making it easy for the agent to verify its operations without extra reads.

### 4.5 Error Handling

Tools return clear error messages with context:
- Invalid survey ID → `"Survey not found: {id}"`
- Invalid question type → `"Unknown question type: {type}. Available types: text, dropdown, ..."`
- Invalid property → `"Property '{name}' does not exist on question type '{type}'"`
- Validation errors → structured error list

### 4.6 Source Code Alignment

Every tool maps directly to one or more verified `survey-core` API calls. The documentation includes exact source file references and method signatures.

---

## 5. Documentation Index

| Document | Description |
|----------|-------------|
| [00-MCP-OVERVIEW.md](00-MCP-OVERVIEW.md) | This document — architecture, design principles |
| [01-MCP-TOOLS-SURVEY-LIFECYCLE.md](01-MCP-TOOLS-SURVEY-LIFECYCLE.md) | Survey CRUD tools |
| [02-MCP-TOOLS-STRUCTURE.md](02-MCP-TOOLS-STRUCTURE.md) | Page/panel/question structural management tools |
| [03-MCP-TOOLS-QUESTIONS.md](03-MCP-TOOLS-QUESTIONS.md) | Question configuration and choice management tools |
| [04-MCP-TOOLS-LOGIC.md](04-MCP-TOOLS-LOGIC.md) | Conditional logic, triggers, and calculated value tools |
| [05-MCP-TOOLS-VALIDATION.md](05-MCP-TOOLS-VALIDATION.md) | Validation configuration and execution tools |
| [06-MCP-TOOLS-LOCALIZATION.md](06-MCP-TOOLS-LOCALIZATION.md) | Localization and translation tools |
| [07-MCP-TOOLS-THEMING.md](07-MCP-TOOLS-THEMING.md) | Theme and CSS customization tools |
| [08-MCP-TOOLS-SIMULATION.md](08-MCP-TOOLS-SIMULATION.md) | Survey runtime/simulation tools |
| [09-MCP-TOOLS-EXTENSIBILITY.md](09-MCP-TOOLS-EXTENSIBILITY.md) | Custom type and property registration tools |
| [10-MCP-IMPLEMENTATION-GUIDE.md](10-MCP-IMPLEMENTATION-GUIDE.md) | Implementation guide with code patterns |

---

## Related Repository Documentation

| Document | Path |
|----------|------|
| Project Overview | `docs/agent/01-PROJECT-OVERVIEW.md` |
| Architecture & Core Concepts | `docs/agent/02-ARCHITECTURE-AND-CORE-CONCEPTS.md` |
| Question Types Reference | `docs/agent/03-QUESTION-TYPES-REFERENCE.md` |
| Survey Model & Lifecycle | `docs/agent/04-SURVEY-MODEL-AND-LIFECYCLE.md` |
| Expression & Condition System | `docs/agent/05-EXPRESSION-AND-CONDITION-SYSTEM.md` |
| Localization & Theming | `docs/agent/06-LOCALIZATION-AND-THEMING.md` |
| Custom Question Types | `docs/agent/07-CUSTOM-QUESTION-TYPES.md` |
| Testing Guide | `docs/agent/08-TESTING-GUIDE.md` |
