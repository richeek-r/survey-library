# SurveyJS MCP Platform — System Architecture Document

**Version:** 1.0  
**Date:** March 30, 2026  
**Status:** Proposed  
**Audience:** Senior Leadership, Engineering, DevOps

---

## Executive Summary

This document defines the architecture for a platform that enables AI agents to create, edit, and manage surveys built on the SurveyJS Form Library. The system uses the **Model Context Protocol (MCP)** — an open standard for connecting AI models to external tools — to expose survey operations as structured API calls that any compatible AI client can invoke.

The platform consists of three components:

1. **MCP Server** — processes tool calls from AI agents and translates them into SurveyJS API operations.
2. **Live Preview Server** — renders surveys in real time in a browser as the agent makes changes.
3. **Persistence Layer** — stores survey definitions and version history in a database for durability and multi-user access.

The system uses **Streamable HTTP (SSE)** as its MCP transport, enabling multiple concurrent clients and laying the foundation for multi-user and remote deployment scenarios.

---

## Table of Contents

1. [System Context](#1-system-context)
2. [Design Decisions](#2-design-decisions)
3. [Technology Stack](#3-technology-stack)
4. [Component Architecture](#4-component-architecture)
5. [MCP Transport — Streamable HTTP](#5-mcp-transport--streamable-http)
6. [Tool Design](#6-tool-design)
7. [State Management and Persistence](#7-state-management-and-persistence)
8. [Live Preview System](#8-live-preview-system)
9. [Security Model](#9-security-model)
10. [Deployment Architecture](#10-deployment-architecture)
11. [Scaling Strategy](#11-scaling-strategy)
12. [Project Structure](#12-project-structure)
13. [Configuration Reference](#13-configuration-reference)
14. [Appendix — Tool Inventory](#appendix--tool-inventory)

---

## 1. System Context

```
  ┌──────────────────────────────┐
  │        AI Client(s)          │
  │  (VS Code Copilot, Claude    │
  │   Desktop, Cursor, custom)   │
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

**How it works:**

1. A user asks an AI agent (e.g., "Create a customer satisfaction survey with a rating question and a comments field").
2. The AI agent translates the request into one or more MCP tool calls (e.g., `create_survey`, `add_question`).
3. The MCP server executes each tool call against the SurveyJS `survey-core` library.
4. After each mutation, the updated survey JSON is pushed over WebSocket to the browser preview.
5. The survey definition is persisted to SQLite for durability.
6. The agent receives a structured result confirming what was done.

---

## 2. Design Decisions

### 2.1 Why Streamable HTTP (SSE) over stdio

| Consideration | stdio | Streamable HTTP (SSE) |
|---|---|---|
| **Multi-user support** | Single client only; process dies with client | Multiple concurrent clients and sessions |
| **Remote deployment** | Local process only | Accessible over network; cloud-deployable |
| **Session management** | Implicit (process lifecycle) | Explicit session IDs enable per-user isolation |
| **Client compatibility** | Claude Desktop, VS Code, Cursor | Same clients plus browser-based and custom clients |
| **Scaling path** | None — one process, one user | Horizontal scaling behind a load balancer |
| **Operational model** | Client manages lifecycle | Server runs independently; survives client disconnects |
| **Server-initiated messages** | Limited | Full SSE streaming for notifications |

**Decision:** Use Streamable HTTP as the primary transport. This aligns with the stated requirement for multi-user scaling and enables remote deployment without architectural changes.

The MCP specification defines Streamable HTTP as an HTTP-based transport where:
- Clients send JSON-RPC messages via **HTTP POST** to a single MCP endpoint.
- The server can respond with **plain JSON** or open an **SSE stream** for long-running requests.
- Server-to-client notifications flow over SSE (via either POST response streams or a standalone GET-based SSE stream).
- Sessions are tracked via an `Mcp-Session-Id` header.

### 2.2 Why TypeScript

SurveyJS (`survey-core`) is a TypeScript library. Using TypeScript for the MCP server means:

- **Direct API access** — `import { SurveyModel } from "survey-core"` with full type safety. No inter-process communication or serialization boundary.
- **Shared type system** — the MCP server and survey-core share the same type definitions, eliminating type-mapping bugs.
- **One runtime** — everything runs on Node.js. No polyglot deployment.

Any other language (Python, Go, Java) would require either running survey-core in a Node.js subprocess and communicating over IPC, or replicating the SurveyJS API in another language — both unacceptable trade-offs.

### 2.3 Why the Official MCP TypeScript SDK

The Model Context Protocol publishes official SDKs in 10 languages, classified into three tiers:

| Tier | SDKs | Conformance | Support SLA |
|---|---|---|---|
| **Tier 1** | TypeScript, Python, C#, Go | 100% protocol conformance | Critical bugs in 7 days |
| **Tier 2** | Java, Rust | 80%+ conformance | Critical bugs in 2 weeks |
| **Tier 3** | Swift, Ruby, PHP | No minimum | No timeline |

The TypeScript SDK is **Tier 1** — fully supported, 100% conformance, comprehensive documentation, and the fastest bug-fix SLA.

**Package:** `@modelcontextprotocol/sdk` (v1.x stable). The SDK provides `McpServer`, `StdioServerTransport`, and Streamable HTTP transport classes. When v2 reaches stable (expected Q2 2026), migration is a package rename — the API surface (`McpServer`, `registerTool`) is unchanged.

### 2.4 Why SQLite for Persistence

| Option | Pros | Cons |
|---|---|---|
| **In-memory only** | Simplest | Data lost on restart; no history |
| **SQLite** | Zero-config, single-file, ACID, serverless, fast reads | Single-writer (sufficient for our load) |
| **PostgreSQL** | Multi-writer, full SQL, production-proven | Requires separate server, ops burden, overkill for local/small-team use |

**Decision:** SQLite via `better-sqlite3` (synchronous, native N-API bindings). For the initial deployment serving a single team, SQLite provides durability, version history, and fast reads without infrastructure overhead. If/when the system scales to many concurrent writers, migration to PostgreSQL is straightforward — the persistence layer is abstracted behind a repository interface.

### 2.5 Why survey-core Works on the Server

SurveyJS is designed as a client-side form library, but its core engine (`survey-core`) is safe to run in Node.js. All DOM access is guarded by utility classes:

```typescript
// packages/survey-core/src/global_variables_utils.ts
export class DomWindowHelper {
  public static isAvailable(): boolean {
    return typeof window !== "undefined";
  }
  // Every DOM method checks isAvailable() before access
}
```

This means `SurveyModel` — creation, JSON serialization/deserialization, validation, expression evaluation, data management — all work in a headless Node.js environment. Rendering (React, Angular, Vue) is handled separately by the preview server serving `survey-js-ui` in the browser.

---

## 3. Technology Stack

| Layer | Technology | Version | Purpose |
|---|---|---|---|
| **Runtime** | Node.js | 20+ (LTS) | Application runtime |
| **Language** | TypeScript | 5.x | Type-safe development |
| **MCP SDK** | `@modelcontextprotocol/sdk` | ^1.28 | MCP protocol implementation |
| **Schema validation** | Zod | ^3.24 | Input/output schema for tools |
| **Survey engine** | `survey-core` | ^2.5.3 | SurveyJS Form Library core |
| **Database** | `better-sqlite3` | ^11.0 | SQLite persistence |
| **Preview HTTP** | Node.js built-in `http` | — | Serves preview page |
| **Preview WebSocket** | `ws` | ^8.x | Pushes live updates to browser |
| **Survey renderer** | `survey-js-ui` | ^2.5.3 | Vanilla JS survey renderer (browser) |
| **Build (production)** | `tsc` | — | TypeScript compilation |
| **Build (development)** | `tsx` | ^4.7 | Direct TS execution |
| **Testing** | Vitest | ^1.2 | Unit and integration tests |

---

## 4. Component Architecture

### 4.1 Component Diagram

```
┌──────────────────────────────────────────────────────────────────────────┐
│                           MCP Server Process                            │
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────┐         │
│  │                 MCP Protocol Layer                          │         │
│  │                                                             │         │
│  │   ┌──────────────────────────────────────────────────────┐  │         │
│  │   │  Streamable HTTP Transport                           │  │         │
│  │   │  (Express + NodeStreamableHTTPServerTransport)       │  │         │
│  │   │  POST /mcp — tool calls, notifications              │  │         │
│  │   │  GET /mcp  — SSE stream for server notifications    │  │         │
│  │   └──────────────────────────────────────────────────────┘  │         │
│  │                          │                                  │         │
│  │   ┌──────────────────────▼──────────────────────────────┐  │         │
│  │   │  Session Manager                                    │  │         │
│  │   │  • Per-client session tracking (Mcp-Session-Id)     │  │         │
│  │   │  • Session ↔ User mapping                           │  │         │
│  │   │  • Transport lifecycle management                   │  │         │
│  │   └──────────────────────────────────────────────────────┘  │         │
│  └─────────────────────────────────────────────────────────────┘         │
│                          │                                               │
│  ┌───────────────────────▼─────────────────────────────────────┐         │
│  │                  Tool Layer (60 tools)                       │         │
│  │                                                             │         │
│  │   ┌───────────┐ ┌───────────┐ ┌──────────────┐             │         │
│  │   │ Lifecycle  │ │ Structure │ │ Question Cfg │             │         │
│  │   │ (8 tools)  │ │ (12 tools)│ │ (8 tools)    │             │         │
│  │   └───────────┘ └───────────┘ └──────────────┘             │         │
│  │   ┌───────────┐ ┌───────────┐ ┌──────────────┐             │         │
│  │   │   Logic   │ │Validation │ │Localization  │             │         │
│  │   │ (8 tools)  │ │ (5 tools) │ │ (5 tools)    │             │         │
│  │   └───────────┘ └───────────┘ └──────────────┘             │         │
│  │   ┌───────────┐ ┌───────────┐ ┌──────────────┐             │         │
│  │   │  Theming  │ │Simulation │ │Extensibility │             │         │
│  │   │ (3 tools)  │ │ (7 tools) │ │ (4 tools)    │             │         │
│  │   └───────────┘ └───────────┘ └──────────────┘             │         │
│  └─────────────────────────────────────────────────────────────┘         │
│                          │                                               │
│  ┌───────────────────────▼─────────────────────────────────────┐         │
│  │                Survey Manager                                │         │
│  │                                                              │         │
│  │   • SurveyModel instance lifecycle (create, get, delete)     │         │
│  │   • LRU cache — max N live SurveyModel instances in memory   │         │
│  │   • Hydration: load from DB on cache miss                    │         │
│  │   • Dehydration: toJSON() + persist on eviction              │         │
│  │   • Auto-save after every mutation                           │         │
│  └───────────────────────┬──────────────────────────────────────┘         │
│                          │                                               │
│         ┌────────────────┼──────────────────┐                            │
│         ▼                ▼                  ▼                            │
│  ┌────────────┐  ┌──────────────┐  ┌──────────────────┐                 │
│  │survey-core │  │  SQLite DB   │  │  Preview Server  │                 │
│  │ (headless) │  │ (persistent) │  │  (HTTP + WS)     │                 │
│  └────────────┘  └──────────────┘  └───────┬──────────┘                 │
│                                            │                            │
└────────────────────────────────────────────┼────────────────────────────┘
                                             │ WebSocket
                                             ▼
                                    ┌──────────────────┐
                                    │   Web Browser    │
                                    │  (survey-js-ui)  │
                                    └──────────────────┘
```

### 4.2 Component Responsibilities

| Component | Responsibility | Failure Impact |
|---|---|---|
| **Streamable HTTP Transport** | Accept HTTP requests, manage SSE streams, route JSON-RPC messages | Clients cannot connect |
| **Session Manager** | Track per-client sessions, map sessions to user contexts | Users cannot maintain state |
| **Tool Layer** | Validate inputs (via Zod), execute survey operations, return structured results | Individual tool calls fail gracefully |
| **Survey Manager** | Manage SurveyModel instances, handle caching and persistence | Survey operations unavailable |
| **survey-core** | Execute survey logic — validation, expressions, serialization | Core functionality unavailable |
| **SQLite Database** | Persist survey definitions and version history | Data not durable (cached data still available) |
| **Preview Server** | Serve preview HTML page and push updates via WebSocket | Preview unavailable (tool calls still work) |

### 4.3 Component Interactions

```
Agent Request Flow (tool call):
────────────────────────────────

  Client                Transport          Tools           SurveyManager       survey-core       DB          Preview
    │                      │                 │                  │                  │              │              │
    │── POST /mcp ────────▶│                 │                  │                  │              │              │
    │   (JSON-RPC)         │── route ───────▶│                  │                  │              │              │
    │                      │                 │── get/create ───▶│                  │              │              │
    │                      │                 │                  │── hydrate ──────▶│              │              │
    │                      │                 │                  │   (if cache miss)│◀── load ────│              │
    │                      │                 │                  │◀─ SurveyModel ──│              │              │
    │                      │                 │── mutate ────────────────────────────▶│             │              │
    │                      │                 │◀─ result ────────────────────────────│             │              │
    │                      │                 │── auto-save ────▶│                  │              │              │
    │                      │                 │                  │── persist ───────────────────────▶│              │
    │                      │                 │                  │── push update ──────────────────────────────────▶│
    │                      │◀─ response ────│                  │                  │              │              │
    │◀─ SSE/JSON ─────────│                 │                  │                  │              │              │
```

---

## 5. MCP Transport — Streamable HTTP

### 5.1 How It Works

The MCP Streamable HTTP transport operates over a single HTTP endpoint (`/mcp`):

| HTTP Method | Purpose |
|---|---|
| **POST /mcp** | Client sends a JSON-RPC request (tool call, notification). Server responds with either a JSON body or an SSE stream. |
| **GET /mcp** | Client opens a long-lived SSE stream to receive server-initiated notifications. |
| **DELETE /mcp** | Client terminates its session. |

### 5.2 Session Lifecycle

```
  Client                                    Server
    │                                          │
    │── POST /mcp (InitializeRequest) ────────▶│
    │◀─ InitializeResponse ───────────────────│
    │   (Mcp-Session-Id: abc123)               │
    │                                          │
    │── POST /mcp (tool call) ────────────────▶│  All subsequent requests
    │   Mcp-Session-Id: abc123                 │  include session header
    │◀─ SSE or JSON response ─────────────────│
    │                                          │
    │── GET /mcp ─────────────────────────────▶│  Optional: open SSE
    │   Mcp-Session-Id: abc123                 │  for server notifications
    │◀─ SSE stream (notifications) ───────────│
    │                                          │
    │── DELETE /mcp ──────────────────────────▶│  Session cleanup
    │   Mcp-Session-Id: abc123                 │
    │◀─ 200 OK ───────────────────────────────│
```

### 5.3 Server Implementation Pattern

```typescript
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { NodeStreamableHTTPServerTransport } from "@modelcontextprotocol/sdk/server/streamableHttp.js";
import { createMcpExpressApp } from "@modelcontextprotocol/express";
import { randomUUID } from "crypto";

// Create Express app with DNS rebinding protection
const app = createMcpExpressApp();

// Session → Transport mapping
const sessions = new Map<string, NodeStreamableHTTPServerTransport>();

app.post("/mcp", async (req, res) => {
  const sessionId = req.headers["mcp-session-id"] as string;

  if (sessionId && sessions.has(sessionId)) {
    // Existing session — route to its transport
    const transport = sessions.get(sessionId)!;
    await transport.handleRequest(req, res, req.body);
  } else {
    // New session — create server + transport
    const server = createSurveyMcpServer();
    const transport = new NodeStreamableHTTPServerTransport({
      sessionIdGenerator: () => randomUUID(),
    });

    transport.onclose = () => {
      const sid = transport.sessionId;
      if (sid) sessions.delete(sid);
    };

    await server.connect(transport);
    sessions.set(transport.sessionId!, transport);
    await transport.handleRequest(req, res, req.body);
  }
});

app.get("/mcp", async (req, res) => {
  const sessionId = req.headers["mcp-session-id"] as string;
  const transport = sessions.get(sessionId);
  if (transport) {
    await transport.handleRequest(req, res);
  } else {
    res.status(400).json({ error: "Invalid session" });
  }
});

app.delete("/mcp", async (req, res) => {
  const sessionId = req.headers["mcp-session-id"] as string;
  const transport = sessions.get(sessionId);
  if (transport) {
    await transport.close();
    sessions.delete(sessionId);
  }
  res.status(200).end();
});

app.listen(3100, "127.0.0.1", () => {
  console.error("SurveyJS MCP Server listening on http://127.0.0.1:3100/mcp");
});
```

### 5.4 Client Configuration

**VS Code / Copilot / Cursor:**
```json
{
  "mcp": {
    "servers": {
      "surveyjs": {
        "type": "sse",
        "url": "http://127.0.0.1:3100/mcp"
      }
    }
  }
}
```

**Claude Desktop:**
```json
{
  "mcpServers": {
    "surveyjs": {
      "type": "sse",
      "url": "http://127.0.0.1:3100/mcp"
    }
  }
}
```

---

## 6. Tool Design

### 6.1 Tool Categories

The MCP server exposes **60 tools** organized into 9 functional categories:

| # | Category | Tool Count | Description |
|---|---|---|---|
| 1 | **Survey Lifecycle** | 8 | Create, load, export, clone, list, delete, activate surveys |
| 2 | **Structure Management** | 12 | Add, remove, reorder pages, panels, and questions |
| 3 | **Question Configuration** | 8 | Set question properties, choices, columns, rows |
| 4 | **Conditional Logic** | 8 | Set visibility/enable/required conditions, triggers, calculated values |
| 5 | **Validation** | 5 | Add validators, configure validation mode, run validation |
| 6 | **Localization** | 5 | Set locale, add translations, override system strings |
| 7 | **Theming** | 3 | Apply themes, set CSS variables |
| 8 | **Survey Simulation** | 7 | Set values, navigate, complete, read state and results |
| 9 | **Extensibility** | 4 | Register custom question types, properties, expression functions |

Detailed tool specifications are in the companion documents (`01-MCP-TOOLS-SURVEY-LIFECYCLE.md` through `09-MCP-TOOLS-EXTENSIBILITY.md`).

### 6.2 Tool Registration Pattern

Every tool follows a consistent structure using Zod schemas for input validation:

```typescript
server.registerTool(
  "create_survey",
  {
    title: "Create Survey",
    description: "Create a new survey, optionally from a JSON definition",
    inputSchema: {
      title: z.string().optional().describe("Survey title"),
      json: z.any().optional().describe("Full survey JSON definition"),
    },
    outputSchema: z.object({
      surveyId: z.string(),
      title: z.string(),
      pageCount: z.number(),
      questionCount: z.number(),
    }),
  },
  async ({ title, json }, ctx) => {
    const manager = SurveyManager.getInstance();
    const { id, survey } = manager.create(undefined, json);

    if (title && !json) survey.title = title;

    const output = {
      surveyId: id,
      title: survey.title || "(untitled)",
      pageCount: survey.pages.length,
      questionCount: survey.getAllQuestions().length,
    };

    return {
      content: [{ type: "text", text: JSON.stringify(output) }],
      structuredContent: output,
    };
  }
);
```

Key patterns:

- **Zod schemas** for input validation — the SDK rejects malformed requests before the handler runs.
- **Output schemas** — enable clients and LLMs to parse structured results reliably.
- **`structuredContent`** — returns typed output alongside the text representation for backward compatibility.
- **Error handling** — tool execution errors return `{ isError: true }` with a descriptive message.

### 6.3 Server Instructions

The MCP specification supports an `instructions` field that helps the AI model understand how to use the tools effectively:

```typescript
const server = new McpServer(
  { name: "surveyjs", version: "1.0.0" },
  {
    instructions: `This server manages SurveyJS surveys.
    
Workflow: Always "create_survey" or "list_surveys" first before other operations.
Use "export_survey_json" to inspect the current state of a survey at any time.
After making changes, the live preview updates automatically in the browser.

Key rules:
- Question names must be unique within a survey.
- Use "set_condition" for visibleIf/enableIf/requiredIf expressions.
- Use "add_trigger" for side-effects (setValue, skip, complete).
- Call "validate_survey" to check for configuration errors before export.`
  }
);
```

---

## 7. State Management and Persistence

### 7.1 Architecture

```
┌──────────────────────────────────────────────────────────┐
│                    Survey Manager                         │
│                                                          │
│   ┌──────────────────────────────────────────────┐       │
│   │            LRU Cache (in-memory)             │       │
│   │                                              │       │
│   │   max 10 live SurveyModel instances          │       │
│   │                                              │       │
│   │   ┌──────────┐ ┌──────────┐ ┌──────────┐    │       │
│   │   │ Survey A │ │ Survey B │ │ Survey C │    │       │
│   │   │(active)  │ │(recent)  │ │(recent)  │    │       │
│   │   └──────────┘ └──────────┘ └──────────┘    │       │
│   │                                              │       │
│   │   Eviction: LRU survey → toJSON() → persist  │       │
│   │   Hydration: cache miss → load from DB       │       │
│   └──────────────────────────────────────────────┘       │
│                         │                                │
│                         ▼                                │
│   ┌──────────────────────────────────────────────┐       │
│   │          SQLite Database                     │       │
│   │          ~/.surveyjs-mcp/surveys.db          │       │
│   │                                              │       │
│   │   surveys:          id, json, title,         │       │
│   │                     created_at, updated_at   │       │
│   │                                              │       │
│   │   survey_versions:  id, survey_id, json,     │       │
│   │                     version, created_at      │       │
│   │                                              │       │
│   │   extensions:       id, type, name, json     │       │
│   │                                              │       │
│   └──────────────────────────────────────────────┘       │
└──────────────────────────────────────────────────────────┘
```

### 7.2 Database Schema

```sql
CREATE TABLE surveys (
    id          TEXT PRIMARY KEY,
    title       TEXT DEFAULT '',
    json        TEXT NOT NULL,               -- Full survey JSON (toJSON output)
    created_at  TEXT DEFAULT (datetime('now')),
    updated_at  TEXT DEFAULT (datetime('now'))
);

CREATE TABLE survey_versions (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    survey_id   TEXT NOT NULL REFERENCES surveys(id) ON DELETE CASCADE,
    version     INTEGER NOT NULL,
    json        TEXT NOT NULL,
    created_at  TEXT DEFAULT (datetime('now'))
);

CREATE TABLE extensions (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    type        TEXT NOT NULL,                -- 'custom_question' | 'custom_property' | 'expression_function'
    name        TEXT NOT NULL,
    json        TEXT NOT NULL,                -- Registration payload
    UNIQUE(type, name)
);

CREATE INDEX idx_versions_survey ON survey_versions(survey_id, version);
```

### 7.3 Hydration and Dehydration

```typescript
// Hydration (cache miss → load from DB)
function hydrate(surveyId: string): SurveyModel {
  const row = db.prepare("SELECT json FROM surveys WHERE id = ?").get(surveyId);
  if (!row) throw new Error(`Survey '${surveyId}' not found`);
  return new SurveyModel(JSON.parse(row.json));
}

// Dehydration (persist current state)
function dehydrate(surveyId: string, survey: SurveyModel): void {
  const json = JSON.stringify(survey.toJSON());
  db.prepare("UPDATE surveys SET json = ?, updated_at = datetime('now') WHERE id = ?")
    .run(json, surveyId);
}

// Auto-save after every mutation (called by tool handlers)
function afterMutation(surveyId: string, survey: SurveyModel): void {
  dehydrate(surveyId, survey);
  previewServer.pushUpdate(surveyId, survey.toJSON());  // Push to browser
}
```

### 7.4 Version History

Every save creates a version snapshot, enabling undo:

```typescript
function saveVersion(surveyId: string, survey: SurveyModel): void {
  const lastVersion = db.prepare(
    "SELECT MAX(version) as v FROM survey_versions WHERE survey_id = ?"
  ).get(surveyId);

  const nextVersion = (lastVersion?.v ?? 0) + 1;

  db.prepare(
    "INSERT INTO survey_versions (survey_id, version, json) VALUES (?, ?, ?)"
  ).run(surveyId, nextVersion, JSON.stringify(survey.toJSON()));
}
```

---

## 8. Live Preview System

### 8.1 Architecture

The preview system runs inside the same Node.js process as the MCP server. It consists of:

1. **HTTP server** on `localhost:9876` — serves a static HTML page that loads `survey-js-ui`.
2. **WebSocket server** on the same port — pushes survey JSON to the browser after every mutation.

```
┌──────────────────────┐                    ┌──────────────────────────┐
│   MCP Tool Handler   │                    │      Web Browser         │
│                      │                    │                          │
│   afterMutation() ───┼── WebSocket push ──▶  survey.fromJSON(data)  │
│                      │   (survey JSON)    │  → re-renders survey    │
└──────────────────────┘                    └──────────────────────────┘
                                                        ▲
                                                        │
                                            HTTP GET localhost:9876
                                                        │
                                            ┌───────────┴──────────┐
                                            │   Preview HTTP       │
                                            │   Server             │
                                            │                      │
                                            │   Serves:            │
                                            │   • index.html       │
                                            │   • survey.core.js   │
                                            │   • survey-js-ui.js  │
                                            │   • survey.css       │
                                            └──────────────────────┘
```

### 8.2 Browser Page

The preview page is a single HTML file that:
1. Loads `survey-js-ui` (vanilla JavaScript, no build step required).
2. Opens a WebSocket connection to `ws://localhost:9876`.
3. On each message, calls `survey.fromJSON(data)` to re-render.

```html
<!DOCTYPE html>
<html>
<head>
  <title>SurveyJS Live Preview</title>
  <link rel="stylesheet" href="/survey-core/survey.min.css" />
  <script src="/survey-core/survey.core.min.js"></script>
  <script src="/survey-js-ui/survey-js-ui.min.js"></script>
</head>
<body>
  <div id="surveyContainer"></div>
  <script>
    const ws = new WebSocket(`ws://${location.host}`);
    let survey = null;

    ws.onmessage = (event) => {
      const json = JSON.parse(event.data);
      if (survey) survey.dispose();
      survey = new SurveyJS.Model(json);
      document.getElementById("surveyContainer").innerHTML = "";
      SurveyJS.renderSurvey(survey, document.getElementById("surveyContainer"));
    };
  </script>
</body>
</html>
```

### 8.3 Mutation Hook

After every mutating tool call, the tool handler calls `afterMutation()`:

```typescript
// In every tool that modifies a survey:
const survey = manager.get(surveyId);
survey.addNewPage("page2");           // Mutation
afterMutation(surveyId, survey);      // Persist + push preview
```

This ensures the browser preview stays in sync without the agent needing to explicitly trigger a refresh.

---

## 9. Security Model

### 9.1 Transport Security

| Threat | Mitigation |
|---|---|
| **DNS rebinding** | Use `createMcpExpressApp()` which validates the `Host` header by default. When binding to `127.0.0.1`, rejects requests from external domains. |
| **Unauthorized access** | In local mode, bind to `127.0.0.1` only. For remote deployment, add authentication (Bearer token or OAuth). |
| **Session hijacking** | Session IDs are cryptographically random UUIDs. Transmitted over HTTPS in production. |
| **Input injection** | All tool inputs validated by Zod schemas before execution. Invalid inputs rejected at the protocol level. |

### 9.2 Local Deployment (Default)

```
Bind: 127.0.0.1:3100       ← MCP endpoint, localhost only
Bind: 127.0.0.1:9876       ← Preview server, localhost only
Auth: None required         ← Process-level isolation is sufficient
```

### 9.3 Remote Deployment (Scaled)

```
Bind: 0.0.0.0:3100         ← Behind reverse proxy (Nginx/Caddy)
TLS:  Terminated at proxy   ← HTTPS required
Auth: Bearer token or OAuth  ← Required for all MCP requests
CORS: Configured for known origins
```

---

## 10. Deployment Architecture

### 10.1 Local (Single User)

The simplest deployment — one developer, one machine:

```
┌─────────────────────────────────────────────┐
│              Developer Machine              │
│                                             │
│   ┌───────────┐       ┌─────────────────┐   │
│   │ VS Code / │       │ SurveyJS MCP    │   │
│   │ Claude    │◀─────▶│ Server          │   │
│   │ Desktop   │ :3100 │                 │   │
│   └───────────┘       │ ┌─────────────┐ │   │
│                       │ │Preview :9876│ │   │
│   ┌───────────┐       │ └──────┬──────┘ │   │
│   │ Browser   │◀──────┼───────┘         │   │
│   └───────────┘  WS   │ ┌─────────────┐ │   │
│                       │ │surveys.db   │ │   │
│                       │ └─────────────┘ │   │
│                       └─────────────────┘   │
└─────────────────────────────────────────────┘
```

**Start command:**
```bash
node dist/index.js
# or during development:
npx tsx src/index.ts
```

### 10.2 Team / Remote (Multiple Users)

```
                    ┌──────────────────────────────┐
                    │       Reverse Proxy           │
                    │    (Nginx / Caddy / ALB)      │
                    │    TLS termination            │
                    └──────────┬───────────────────┘
                               │
              ┌────────────────┼────────────────┐
              ▼                ▼                ▼
  ┌───────────────┐ ┌───────────────┐ ┌───────────────┐
  │ MCP Server    │ │ MCP Server    │ │ MCP Server    │
  │ Instance 1    │ │ Instance 2    │ │ Instance 3    │
  │ (User A,B)    │ │ (User C,D)    │ │ (User E,F)    │
  └───────┬───────┘ └───────┬───────┘ └───────┬───────┘
          │                 │                 │
          └────────────────┬┘────────────────┘
                           ▼
                  ┌──────────────────┐
                  │   PostgreSQL     │
                  │   (shared DB)    │
                  └──────────────────┘
```

In this mode:
- Each server instance handles multiple sessions (multiple users).
- SQLite is replaced by PostgreSQL for concurrent writes.
- The preview server can be split into its own service if needed.
- A load balancer routes requests; sticky sessions ensure a client reaches the instance holding its session.

---

## 11. Scaling Strategy

### Phase 1 — Local / Single Team (Current)

| Aspect | Choice |
|---|---|
| Deployment | Single Node.js process on local machine |
| Database | SQLite (file-based) |
| Users | 1–5 concurrent |
| Preview | Embedded in same process |
| Auth | None (localhost binding) |

### Phase 2 — Team Server

| Aspect | Change |
|---|---|
| Deployment | Single server, remote access via VPN or HTTPS |
| Database | SQLite → PostgreSQL (swap repository implementation) |
| Users | 5–20 concurrent |
| Preview | Same process, accessible via network |
| Auth | Bearer token authentication |

### Phase 3 — Multi-Instance

| Aspect | Change |
|---|---|
| Deployment | Multiple instances behind load balancer |
| Database | PostgreSQL (shared) |
| Users | 20–100+ concurrent |
| Preview | Separate service with its own WebSocket gateway |
| Auth | OAuth 2.0 / SSO |
| Sessions | Redis-backed session store for cross-instance routing |

### Migration Path

The key design decision that enables this scaling path is **abstraction at the persistence and session boundaries**:

```typescript
// Repository interface — swap SQLite for PostgreSQL without changing tool code
interface SurveyRepository {
  create(id: string, json: object): void;
  get(id: string): object | null;
  update(id: string, json: object): void;
  delete(id: string): void;
  list(): SurveyInfo[];
  saveVersion(id: string, version: number, json: object): void;
}

// Phase 1: SQLiteSurveyRepository implements SurveyRepository
// Phase 2: PostgresSurveyRepository implements SurveyRepository
```

The tool layer, survey manager, and MCP protocol layer remain unchanged across all phases.

---

## 12. Project Structure

```
survey-mcp-server/
├── package.json
├── tsconfig.json
├── README.md
│
├── src/
│   ├── index.ts                        # Entry point — start MCP + preview servers
│   ├── server.ts                       # McpServer construction + tool registration
│   ├── transport.ts                    # Streamable HTTP transport setup (Express)
│   ├── survey-manager.ts              # SurveyModel lifecycle, LRU cache
│   ├── database.ts                    # SQLite connection, schema init, migrations
│   ├── repository.ts                  # SurveyRepository interface + SQLite implementation
│   ├── types.ts                       # Shared TypeScript types
│   │
│   ├── tools/
│   │   ├── index.ts                   # Registers all tool categories
│   │   ├── survey-lifecycle.ts        # create, load, export, info, list, delete, clone, activate
│   │   ├── structure.ts              # Pages, panels, questions — add, remove, reorder, move
│   │   ├── question-config.ts        # Properties, choices, columns, rows, dynamic panel templates
│   │   ├── logic.ts                  # Conditions, triggers, calculated values, expression eval
│   │   ├── validation.ts            # Validators, validation mode, validate survey
│   │   ├── localization.ts          # Locale, translations, string overrides
│   │   ├── theming.ts               # Themes, CSS variables
│   │   ├── simulation.ts            # Set/get values, navigate, complete, state, reset
│   │   └── extensibility.ts         # Custom question types, properties, expression functions
│   │
│   ├── preview/
│   │   ├── preview-server.ts         # HTTP + WebSocket server
│   │   └── preview.html              # Browser page (survey-js-ui)
│   │
│   └── utils/
│       ├── error-formatter.ts        # Structured error responses
│       ├── serializer-helpers.ts     # survey-core serializer utilities
│       └── validation-helpers.ts     # Input validation helpers
│
├── tests/
│   ├── survey-manager.test.ts
│   ├── repository.test.ts
│   ├── tools/
│   │   ├── survey-lifecycle.test.ts
│   │   ├── structure.test.ts
│   │   ├── logic.test.ts
│   │   └── ...
│   └── integration/
│       └── full-workflow.test.ts
│
└── dist/                              # Compiled output (tsc)
```

---

## 13. Configuration Reference

### Environment Variables

| Variable | Default | Description |
|---|---|---|
| `SURVEYJS_MCP_PORT` | `3100` | Port for the MCP Streamable HTTP endpoint |
| `SURVEYJS_MCP_HOST` | `127.0.0.1` | Bind address (`0.0.0.0` for remote access) |
| `SURVEYJS_MCP_PREVIEW_PORT` | `9876` | Port for the live preview server |
| `SURVEYJS_MCP_DB_PATH` | `~/.surveyjs-mcp/surveys.db` | SQLite database file path |
| `SURVEYJS_MCP_MAX_CACHE` | `10` | Maximum SurveyModel instances in LRU cache |
| `SURVEYJS_MCP_LOG_LEVEL` | `info` | Logging level (`debug`, `info`, `warn`, `error`) |
| `SURVEYJS_MCP_AUTH_TOKEN` | _(none)_ | Bearer token for remote deployments |

### Dependencies

```json
{
  "name": "surveyjs-mcp-server",
  "version": "1.0.0",
  "type": "module",
  "main": "dist/index.js",
  "scripts": {
    "build": "tsc",
    "start": "node dist/index.js",
    "dev": "tsx src/index.ts",
    "test": "vitest"
  },
  "dependencies": {
    "@modelcontextprotocol/sdk": "^1.28.0",
    "@modelcontextprotocol/express": "^1.0.0",
    "survey-core": "^2.5.3",
    "better-sqlite3": "^11.0.0",
    "express": "^4.21.0",
    "ws": "^8.18.0",
    "zod": "^3.24.0"
  },
  "devDependencies": {
    "@types/better-sqlite3": "^7.6.0",
    "@types/express": "^4.17.0",
    "@types/node": "^20.0.0",
    "@types/ws": "^8.5.0",
    "tsx": "^4.7.0",
    "typescript": "^5.3.0",
    "vitest": "^1.2.0"
  }
}
```

---

## Appendix — Tool Inventory

Complete list of all 60 MCP tools, grouped by category.

### Survey Lifecycle (8 tools)

| Tool | Description |
|---|---|
| `create_survey` | Create a new survey (empty or from JSON) |
| `load_survey_json` | Replace active survey from JSON |
| `export_survey_json` | Export survey as JSON |
| `get_survey_info` | Get summary: pages, questions, title, state |
| `list_surveys` | List all surveys in the system |
| `delete_survey` | Delete a survey |
| `clone_survey` | Clone a survey to a new ID |
| `set_active_survey` | Set which survey is currently active |

### Structure Management (12 tools)

| Tool | Description |
|---|---|
| `add_page` | Add a new page |
| `remove_page` | Remove a page |
| `reorder_pages` | Change page order |
| `set_page_property` | Set page-level properties |
| `add_panel` | Add a panel to a page or panel |
| `remove_panel` | Remove a panel |
| `add_question` | Add a question to a page or panel |
| `remove_question` | Remove a question |
| `move_question` | Move a question between containers |
| `get_structure` | Get full page/panel/question tree |
| `get_page` | Get page details |
| `get_question` | Get question details |

### Question Configuration (8 tools)

| Tool | Description |
|---|---|
| `set_question_property` | Set any property on a question |
| `get_question_properties` | Get all properties for a question type |
| `set_question_choices` | Set choices for select-based questions |
| `add_matrix_columns` | Add columns to matrix questions |
| `add_matrix_rows` | Add rows to matrix questions |
| `set_matrix_cells` | Set cell values in matrix questions |
| `set_panel_dynamic_template` | Set template for dynamic panels |
| `get_question_types` | List all available question types |

### Conditional Logic (8 tools)

| Tool | Description |
|---|---|
| `set_condition` | Set visibleIf, enableIf, or requiredIf |
| `remove_condition` | Remove a condition |
| `add_trigger` | Add a trigger (setValue, skip, complete, etc.) |
| `remove_trigger` | Remove a trigger |
| `add_calculated_value` | Add a calculated value |
| `remove_calculated_value` | Remove a calculated value |
| `evaluate_expression` | Evaluate an expression in the survey context |
| `get_expression_functions` | List available expression functions |

### Validation (5 tools)

| Tool | Description |
|---|---|
| `add_validator` | Add a validator to a question |
| `remove_validator` | Remove a validator |
| `set_validation_mode` | Set when validation runs |
| `validate_survey` | Run validation and return errors |
| `get_validator_types` | List available validator types |

### Localization (5 tools)

| Tool | Description |
|---|---|
| `set_locale` | Set the active locale |
| `get_locale_info` | Get current locale and available locales |
| `add_translation` | Add a translation for a string |
| `override_system_string` | Override a built-in UI string |
| `get_translatable_strings` | List all translatable strings |

### Theming (3 tools)

| Tool | Description |
|---|---|
| `apply_theme` | Apply a built-in or custom theme |
| `get_theme_info` | Get current theme details |
| `set_css_variables` | Set CSS variable overrides |

### Survey Simulation (7 tools)

| Tool | Description |
|---|---|
| `set_value` | Set a question's answer value |
| `get_value` | Get a question's current value |
| `set_survey_data` | Set or merge all survey data |
| `navigate_page` | Go to next, previous, or specific page |
| `complete_survey` | Complete the survey and get results |
| `get_survey_state` | Get current state (page, data, errors) |
| `reset_survey` | Clear all data and reset to first page |

### Extensibility (4 tools)

| Tool | Description |
|---|---|
| `register_custom_question` | Register a custom question type |
| `remove_custom_question` | Remove a custom question type |
| `add_custom_property` | Add a custom property to a question class |
| `register_expression_function` | Register a custom expression function |

---

## Document References

| Document | Description |
|---|---|
| `01` through `09-MCP-TOOLS-*.md` | Detailed tool specifications with input schemas, output formats, and source code references |
| `10-MCP-IMPLEMENTATION-GUIDE.md` | Implementation patterns, SurveyManager code, tool handler templates |
| `00-MCP-OVERVIEW.md` | Original design overview |

---

*End of document.*
