# Phase 2: Core Infrastructure

**Phase:** 2 of 6  
**Estimated Duration:** 3–4 days  
**Prerequisites:** Phase 1 complete (project builds, dependencies installed, headless verified)  
**Outcome:** A running MCP server with SurveyManager, transport, session management, and error handling — ready for tool registration

---

## Table of Contents

1. [Step 2.1 — Implement Error Formatter](#step-21--implement-error-formatter)
2. [Step 2.2 — Implement SurveyManager](#step-22--implement-surveymanager)
3. [Step 2.3 — Implement MCP Server (server.ts)](#step-23--implement-mcp-server-serverts)
4. [Step 2.4 — Implement Tool Registry (tools/index.ts)](#step-24--implement-tool-registry-toolsindexts)
5. [Step 2.5 — Implement Streamable HTTP Transport](#step-25--implement-streamable-http-transport)
6. [Step 2.6 — Implement Entry Point (index.ts)](#step-26--implement-entry-point-indexts)
7. [Step 2.7 — Implement Server Configuration](#step-27--implement-server-configuration)
8. [Step 2.8 — Test stdio Transport](#step-28--test-stdio-transport)
9. [Step 2.9 — Test Streamable HTTP Transport](#step-29--test-streamable-http-transport)
10. [Step 2.10 — Phase 2 Verification Checklist](#step-210--phase-2-verification-checklist)

---

## Step 2.1 — Implement Error Formatter

### Action
Implement `src/utils/error-formatter.ts` — the utility functions for creating standardized MCP tool responses.

### Why
Every tool handler needs to return results in MCP's expected format. Centralizing this avoids duplication and ensures consistent error reporting.

### Code
Create `src/utils/error-formatter.ts`:

```typescript
/**
 * Error formatting utilities for MCP tool responses.
 * 
 * MCP tools must return: { content: [{ type: "text", text: string }] }
 * Errors additionally include: { isError: true }
 * 
 * Evidence: docs/mcp/10-MCP-IMPLEMENTATION-GUIDE.md, Section 6
 */

/**
 * Format a successful tool result.
 * @param data - Any serializable data to return
 */
export function formatToolResult(
  data: unknown
): { content: Array<{ type: "text"; text: string }> } {
  return {
    content: [
      {
        type: "text" as const,
        text: JSON.stringify(data, null, 2),
      },
    ],
  };
}

/**
 * Format an error tool result.
 * @param error - Error object or string
 */
export function formatError(
  error: unknown
): { content: Array<{ type: "text"; text: string }>; isError: true } {
  const message = error instanceof Error ? error.message : String(error);
  return {
    content: [
      {
        type: "text" as const,
        text: JSON.stringify({ error: message }, null, 2),
      },
    ],
    isError: true,
  };
}

/**
 * Wrap a tool handler with automatic error formatting.
 * Catches any thrown errors and converts them to MCP error responses.
 * 
 * @param handler - The tool handler function
 * @returns Wrapped handler that never throws
 */
export function withErrorHandling<T>(
  handler: (args: T) => Promise<{ content: Array<{ type: "text"; text: string }> }>
): (args: T) => Promise<{ content: Array<{ type: "text"; text: string }>; isError?: true }> {
  return async (args: T) => {
    try {
      return await handler(args);
    } catch (error) {
      return formatError(error);
    }
  };
}
```

### Evidence
From `docs/mcp/10-MCP-IMPLEMENTATION-GUIDE.md`, Section 6 — Error Handling:
```typescript
export function formatToolResult(data: any): { content: Array<{ type: "text"; text: string }> } {
  return {
    content: [{ type: "text" as const, text: JSON.stringify(data, null, 2) }],
  };
}

export function formatError(error: unknown): { content: Array<{ type: "text"; text: string }>; isError: true } {
  const message = error instanceof Error ? error.message : String(error);
  return {
    content: [{ type: "text" as const, text: JSON.stringify({ error: message }, null, 2) }],
    isError: true,
  };
}
```

### Verification
```bash
npx tsc --noEmit
# No errors
```

---

## Step 2.2 — Implement SurveyManager

### Action
Implement `src/survey-manager.ts` — the singleton that manages all `SurveyModel` instances in memory.

### Why
The SurveyManager is the central state container. All tool handlers get/create/delete surveys through it. It:
- Maintains a `Map<string, SurveyEntry>` of survey instances
- Tracks the "active" survey (implicit context for tools)
- Provides CRUD operations
- Auto-sets the first survey as active

### Code
Create `src/survey-manager.ts`:

```typescript
/**
 * SurveyManager — Central state manager for SurveyModel instances.
 * 
 * Manages the lifecycle of survey instances:
 * - Create (empty or from JSON)
 * - Get (by ID or active survey)
 * - Delete (with dispose())
 * - Clone (JSON round-trip)
 * - List (summary info)
 * - Set active (implicit context)
 * 
 * Evidence: docs/mcp/10-MCP-IMPLEMENTATION-GUIDE.md, Section 3
 * Source: packages/survey-core/src/survey.ts — SurveyModel class
 */

import { SurveyModel } from "survey-core";
import { randomUUID } from "crypto";
import type { SurveyInfo, SurveyEntry } from "./types.js";

export class SurveyManager {
  private static instance: SurveyManager;
  private surveys = new Map<string, SurveyEntry>();
  private activeSurveyId: string | null = null;

  /**
   * Get the singleton instance.
   * Reset is available for testing.
   */
  static getInstance(): SurveyManager {
    if (!SurveyManager.instance) {
      SurveyManager.instance = new SurveyManager();
    }
    return SurveyManager.instance;
  }

  /**
   * Reset the singleton (for testing only).
   */
  static resetInstance(): void {
    if (SurveyManager.instance) {
      // Dispose all surveys
      for (const [, entry] of SurveyManager.instance.surveys) {
        entry.model.dispose();
      }
      SurveyManager.instance.surveys.clear();
      SurveyManager.instance.activeSurveyId = null;
    }
    SurveyManager.instance = undefined as any;
  }

  /**
   * Create a new survey, optionally from JSON.
   * 
   * API: new SurveyModel(json) — survey.ts constructor (line 1104)
   *      survey.fromJSON(json) — survey.ts line 6998
   */
  create(id?: string, json?: object): { id: string; survey: SurveyModel } {
    const surveyId = id || randomUUID();

    if (this.surveys.has(surveyId)) {
      throw new Error(`Survey '${surveyId}' already exists`);
    }

    const survey = json ? new SurveyModel(json) : new SurveyModel();
    this.surveys.set(surveyId, { model: survey, createdAt: new Date() });

    // Auto-set as active if first survey
    if (this.surveys.size === 1) {
      this.activeSurveyId = surveyId;
    }

    return { id: surveyId, survey };
  }

  /**
   * Get survey by ID, or active survey if no ID provided.
   * 
   * Throws if survey not found or no active survey.
   */
  get(id?: string): SurveyModel {
    const surveyId = id || this.activeSurveyId;
    if (!surveyId) {
      throw new Error("No survey ID provided and no active survey set");
    }
    const entry = this.surveys.get(surveyId);
    if (!entry) {
      throw new Error(`Survey '${surveyId}' not found`);
    }
    return entry.model;
  }

  /**
   * Get survey by ID, returning both the resolved ID and model.
   * Useful when caller needs the ID (e.g., for persistence).
   */
  getWithId(id?: string): { id: string; survey: SurveyModel } {
    const surveyId = id || this.activeSurveyId;
    if (!surveyId) {
      throw new Error("No survey ID provided and no active survey set");
    }
    const entry = this.surveys.get(surveyId);
    if (!entry) {
      throw new Error(`Survey '${surveyId}' not found`);
    }
    return { id: surveyId, survey: entry.model };
  }

  /**
   * Get the active survey.
   */
  getActive(): SurveyModel {
    return this.get(this.activeSurveyId || undefined);
  }

  /**
   * Set the active survey.
   */
  setActive(id: string): void {
    if (!this.surveys.has(id)) {
      throw new Error(`Survey '${id}' not found`);
    }
    this.activeSurveyId = id;
  }

  /**
   * Delete a survey, calling survey.dispose().
   * 
   * API: survey.dispose() — inherited from Base (base.ts)
   */
  delete(id: string): void {
    const entry = this.surveys.get(id);
    if (!entry) {
      throw new Error(`Survey '${id}' not found`);
    }
    entry.model.dispose();
    this.surveys.delete(id);

    // Update active survey if deleted
    if (this.activeSurveyId === id) {
      this.activeSurveyId = this.surveys.size > 0
        ? this.surveys.keys().next().value!
        : null;
    }
  }

  /**
   * Clone a survey — exports JSON and creates new instance.
   * 
   * API: survey.toJSON() — survey.ts line 7021
   */
  clone(sourceId: string, newId?: string): { id: string; survey: SurveyModel } {
    const source = this.get(sourceId);
    const json = source.toJSON();
    return this.create(newId, json);
  }

  /**
   * List all surveys with summary info.
   * 
   * API: survey.getAllQuestions() — survey.ts line 6487
   */
  list(): SurveyInfo[] {
    return Array.from(this.surveys.entries()).map(([id, entry]) => ({
      id,
      title: entry.model.title || "(untitled)",
      pageCount: entry.model.pages.length,
      questionCount: entry.model.getAllQuestions().length,
      state: entry.model.state,
      createdAt: entry.createdAt,
      isActive: id === this.activeSurveyId,
    }));
  }

  /**
   * Get the active survey ID.
   */
  getActiveSurveyId(): string | null {
    return this.activeSurveyId;
  }

  /**
   * Check if a survey exists.
   */
  has(id: string): boolean {
    return this.surveys.has(id);
  }

  /**
   * Get total number of surveys.
   */
  get count(): number {
    return this.surveys.size;
  }
}
```

### Evidence
Direct match with `docs/mcp/10-MCP-IMPLEMENTATION-GUIDE.md`, Section 3:
> The `SurveyManager` is the core state container that manages survey instances.

Every method maps to verified `survey-core` APIs:
- `new SurveyModel(json)` → `packages/survey-core/src/survey.ts` constructor (line 1104)
- `survey.toJSON()` → `packages/survey-core/src/survey.ts` line 7021
- `survey.getAllQuestions()` → `packages/survey-core/src/survey.ts` line 6487
- `survey.dispose()` → inherited from `Base` in `packages/survey-core/src/base.ts`

### Verification
```bash
npx tsc --noEmit
# No errors
```

---

## Step 2.3 — Implement MCP Server (server.ts)

### Action
Implement `src/server.ts` — creates the `McpServer` instance, configures server instructions, and registers all tools.

### Why
This is the central MCP server configuration. It creates the `McpServer` with name/version metadata and server instructions that help AI models understand how to use the tools.

### Code
Create `src/server.ts`:

```typescript
/**
 * MCP Server configuration and creation.
 * 
 * Creates the McpServer instance with server instructions
 * and registers all 60 tools from 9 categories.
 * 
 * Evidence: docs/mcp/ARCHITECTURE.md, Section 6.3 — Server Instructions
 *           docs/mcp/10-MCP-IMPLEMENTATION-GUIDE.md, Section 4
 */

import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { registerAllTools } from "./tools/index.js";

/**
 * Create and configure the MCP server.
 * 
 * @returns Configured McpServer with all tools registered
 */
export function createServer(): McpServer {
  const server = new McpServer(
    {
      name: "surveyjs-mcp",
      version: "1.0.0",
      description: "MCP server for SurveyJS Form Library — create, edit, and manage surveys via AI agents",
    },
    {
      instructions: `This server manages SurveyJS surveys. It provides 60 tools across 9 categories:
      
1. Survey Lifecycle (8 tools): create, load, export, clone, list, delete, activate surveys
2. Structure Management (12 tools): add/remove/reorder pages, panels, questions
3. Question Configuration (8 tools): set properties, choices, columns, rows
4. Conditional Logic (8 tools): conditions, triggers, calculated values, expressions
5. Validation (5 tools): validators, validation modes, run validation
6. Localization (5 tools): locale, translations, string overrides
7. Theming (3 tools): themes, CSS variables
8. Survey Simulation (7 tools): set values, navigate, complete, read state
9. Extensibility (4 tools): custom question types, properties, expression functions

Workflow:
- Always "create_survey" or "list_surveys" first before other operations.
- Use "export_survey_json" to inspect the current state of a survey at any time.
- After making changes, the live preview updates automatically in the browser.

Key rules:
- Question names must be unique within a survey.
- Page names must be unique within a survey.
- Use "set_condition" for visibleIf/enableIf/requiredIf expressions.
- Use "add_trigger" for side-effects (setValue, skip, complete).
- Call "validate_survey" to check for configuration errors before export.
- Most tools accept an optional "surveyId" — if omitted, the active survey is used.`,
    }
  );

  // Register all 60 tools from 9 categories
  registerAllTools(server);

  return server;
}
```

### Evidence
From `docs/mcp/ARCHITECTURE.md`, Section 6.3 — Server Instructions:
```typescript
const server = new McpServer(
  { name: "surveyjs", version: "1.0.0" },
  { instructions: `This server manages SurveyJS surveys...` }
);
```

From `docs/mcp/10-MCP-IMPLEMENTATION-GUIDE.md`, Section 4:
```typescript
export function createServer(): McpServer {
  const server = new McpServer({
    name: "surveyjs-mcp",
    version: "1.0.0",
    description: "MCP server for SurveyJS Form Library",
  });
  registerAllTools(server);
  return server;
}
```

### Verification
```bash
npx tsc --noEmit
# No errors (tools/index.ts is still a placeholder, that's OK — it will export an empty function)
```

---

## Step 2.4 — Implement Tool Registry (tools/index.ts)

### Action
Implement `src/tools/index.ts` — the registry that imports and registers all 9 tool categories.

### Why
Centralizes tool registration. Each category file exports a `register*Tools(server)` function. This file calls all of them.

### Code
Create `src/tools/index.ts`:

```typescript
/**
 * Tool Registry — registers all 60 MCP tools from 9 categories.
 * 
 * Each category file exports a function: register*Tools(server: McpServer)
 * This file calls all of them in order.
 * 
 * Evidence: docs/mcp/10-MCP-IMPLEMENTATION-GUIDE.md, Section 5 — Tool Registry
 * 
 * Tool counts by category:
 * - Survey Lifecycle:       8 tools  (01-MCP-TOOLS-SURVEY-LIFECYCLE.md)
 * - Structure Management:  12 tools  (02-MCP-TOOLS-STRUCTURE.md)
 * - Question Configuration: 8 tools  (03-MCP-TOOLS-QUESTIONS.md)
 * - Conditional Logic:      8 tools  (04-MCP-TOOLS-LOGIC.md)
 * - Validation:             5 tools  (05-MCP-TOOLS-VALIDATION.md)
 * - Localization:           5 tools  (06-MCP-TOOLS-LOCALIZATION.md)
 * - Theming:                3 tools  (07-MCP-TOOLS-THEMING.md)
 * - Simulation:             7 tools  (08-MCP-TOOLS-SIMULATION.md)
 * - Extensibility:          4 tools  (09-MCP-TOOLS-EXTENSIBILITY.md)
 * 
 * Total: 60 tools
 */

import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { registerLifecycleTools } from "./survey-lifecycle.js";
import { registerStructureTools } from "./structure.js";
import { registerQuestionConfigTools } from "./question-config.js";
import { registerLogicTools } from "./logic.js";
import { registerValidationTools } from "./validation.js";
import { registerLocalizationTools } from "./localization.js";
import { registerThemingTools } from "./theming.js";
import { registerSimulationTools } from "./simulation.js";
import { registerExtensibilityTools } from "./extensibility.js";

/**
 * Register all tool categories on the MCP server.
 */
export function registerAllTools(server: McpServer): void {
  registerLifecycleTools(server);         // 8 tools
  registerStructureTools(server);         // 12 tools
  registerQuestionConfigTools(server);    // 8 tools
  registerLogicTools(server);             // 8 tools
  registerValidationTools(server);        // 5 tools
  registerLocalizationTools(server);      // 5 tools
  registerThemingTools(server);           // 3 tools
  registerSimulationTools(server);        // 7 tools
  registerExtensibilityTools(server);     // 4 tools
}
```

**Also create initial stub files for each category** so the imports resolve:

For each file (`survey-lifecycle.ts`, `structure.ts`, `question-config.ts`, `logic.ts`, `validation.ts`, `localization.ts`, `theming.ts`, `simulation.ts`, `extensibility.ts`), add this stub pattern:

```typescript
// src/tools/survey-lifecycle.ts (STUB — will be implemented in Phase 3)
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";

export function registerLifecycleTools(server: McpServer): void {
  // TODO: Implement 8 lifecycle tools (Phase 3, Step 3.1)
}
```

Repeat for each category with appropriate function names:
- `registerStructureTools`
- `registerQuestionConfigTools`
- `registerLogicTools`
- `registerValidationTools`
- `registerLocalizationTools`
- `registerThemingTools`
- `registerSimulationTools`
- `registerExtensibilityTools`

### Evidence
From `docs/mcp/10-MCP-IMPLEMENTATION-GUIDE.md`, Section 5 — Tool Registry:
```typescript
export function registerAllTools(server: McpServer) {
  registerLifecycleTools(server);
  registerStructureTools(server);
  // ... all 9 categories
}
```

### Verification
```bash
npx tsc --noEmit
# No errors — all stubs compile
```

---

## Step 2.5 — Implement Streamable HTTP Transport

### Action
Implement `src/transport.ts` — sets up the Express HTTP server with Streamable HTTP transport for MCP and manages per-client sessions.

### Why
Streamable HTTP is the chosen transport (over stdio) for multi-user support, remote deployment, and session management. This implements:
- `POST /mcp` — tool calls (JSON-RPC)
- `GET /mcp` — SSE stream for server notifications
- `DELETE /mcp` — session cleanup
- Session tracking via `Mcp-Session-Id` header

### Code
Create `src/transport.ts`:

```typescript
/**
 * Streamable HTTP transport for the MCP server.
 * 
 * Sets up Express with:
 * - POST /mcp — handles JSON-RPC tool calls
 * - GET /mcp — SSE stream for server-initiated notifications
 * - DELETE /mcp — session cleanup
 * 
 * Each client session gets its own McpServer + Transport instance.
 * Sessions are tracked by Mcp-Session-Id header.
 * 
 * Evidence: docs/mcp/ARCHITECTURE.md, Section 5 — MCP Transport
 * SDK Reference: @modelcontextprotocol/sdk server/streamableHttp.js
 */

import express from "express";
import { randomUUID } from "crypto";
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StreamableHTTPServerTransport } from "@modelcontextprotocol/sdk/server/streamableHttp.js";
import { createServer } from "./server.js";
import type { ServerConfig } from "./types.js";

/**
 * Session tracking: maps session ID → transport instance.
 * 
 * Evidence: docs/mcp/ARCHITECTURE.md Section 5.3:
 * > const sessions = new Map<string, NodeStreamableHTTPServerTransport>();
 */
const sessions = new Map<string, {
  transport: StreamableHTTPServerTransport;
  server: McpServer;
}>();

/**
 * Start the Streamable HTTP transport server.
 * 
 * @param config - Server configuration
 * @returns Express app and HTTP server
 */
export async function startTransportServer(config: ServerConfig) {
  const app = express();
  app.use(express.json());

  /**
   * POST /mcp — Handle MCP JSON-RPC requests
   * 
   * Evidence: docs/mcp/ARCHITECTURE.md Section 5.1:
   * > POST /mcp — Client sends a JSON-RPC request. Server responds with
   * > either a JSON body or an SSE stream.
   */
  app.post("/mcp", async (req, res) => {
    const sessionId = req.headers["mcp-session-id"] as string | undefined;

    if (sessionId && sessions.has(sessionId)) {
      // Existing session — route to its transport
      const session = sessions.get(sessionId)!;
      await session.transport.handleRequest(req, res, req.body);
    } else if (!sessionId) {
      // New session — create server + transport
      const server = createServer();
      const transport = new StreamableHTTPServerTransport({
        sessionIdGenerator: () => randomUUID(),
      });

      transport.onclose = () => {
        const sid = transport.sessionId;
        if (sid) sessions.delete(sid);
      };

      await server.connect(transport);

      if (transport.sessionId) {
        sessions.set(transport.sessionId, { transport, server });
      }

      await transport.handleRequest(req, res, req.body);
    } else {
      // Invalid session ID
      res.status(400).json({ error: "Invalid session ID" });
    }
  });

  /**
   * GET /mcp — SSE stream for server-to-client notifications
   * 
   * Evidence: docs/mcp/ARCHITECTURE.md Section 5.1:
   * > GET /mcp — Client opens a long-lived SSE stream to receive
   * > server-initiated notifications.
   */
  app.get("/mcp", async (req, res) => {
    const sessionId = req.headers["mcp-session-id"] as string | undefined;
    if (sessionId && sessions.has(sessionId)) {
      const session = sessions.get(sessionId)!;
      await session.transport.handleRequest(req, res);
    } else {
      res.status(400).json({ error: "Invalid or missing session ID" });
    }
  });

  /**
   * DELETE /mcp — Session cleanup
   * 
   * Evidence: docs/mcp/ARCHITECTURE.md Section 5.1:
   * > DELETE /mcp — Client terminates its session.
   */
  app.delete("/mcp", async (req, res) => {
    const sessionId = req.headers["mcp-session-id"] as string | undefined;
    if (sessionId && sessions.has(sessionId)) {
      const session = sessions.get(sessionId)!;
      await session.transport.close();
      sessions.delete(sessionId);
    }
    res.status(200).end();
  });

  /**
   * Health check endpoint
   */
  app.get("/health", (req, res) => {
    res.json({
      status: "ok",
      sessions: sessions.size,
      timestamp: new Date().toISOString(),
    });
  });

  // Start listening
  const server = app.listen(config.port, config.host, () => {
    console.error(
      `SurveyJS MCP Server listening on http://${config.host}:${config.port}/mcp`
    );
  });

  return { app, server };
}

/**
 * Get active session count (for monitoring).
 */
export function getSessionCount(): number {
  return sessions.size;
}
```

### Evidence
From `docs/mcp/ARCHITECTURE.md`, Section 5.3 — Server Implementation Pattern:
```typescript
app.post("/mcp", async (req, res) => {
  const sessionId = req.headers["mcp-session-id"] as string;
  if (sessionId && sessions.has(sessionId)) {
    const transport = sessions.get(sessionId)!;
    await transport.handleRequest(req, res, req.body);
  } else {
    // New session — create server + transport
    ...
  }
});
```

### Verification
```bash
npx tsc --noEmit
# No errors
```

---

## Step 2.6 — Implement Entry Point (index.ts)

### Action
Implement `src/index.ts` — the application entry point that starts the MCP server with the configured transport.

### Why
This is the file run by `npm start` or `npm run dev`. It reads configuration, starts the transport server, and handles graceful shutdown.

### Code
Create `src/index.ts`:

```typescript
/**
 * Entry point for the SurveyJS MCP Server.
 * 
 * Supports two transport modes:
 * 1. stdio (default for MCP client compatibility)
 * 2. Streamable HTTP (for multi-user/remote deployment)
 * 
 * Evidence: docs/mcp/10-MCP-IMPLEMENTATION-GUIDE.md, Section 4
 *           docs/mcp/ARCHITECTURE.md, Section 10
 */

import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { createServer } from "./server.js";
import { startTransportServer } from "./transport.js";
import { loadConfig } from "./config.js";

async function main() {
  const config = loadConfig();
  const transport = process.env.SURVEYJS_MCP_TRANSPORT || "stdio";

  if (transport === "http" || transport === "sse") {
    // Streamable HTTP mode (multi-user, remote)
    await startTransportServer(config);
  } else {
    // stdio mode (default, single client)
    const server = createServer();
    const stdioTransport = new StdioServerTransport();
    await server.connect(stdioTransport);
    console.error("SurveyJS MCP Server running on stdio");
  }
}

main().catch((error) => {
  console.error("Fatal error:", error);
  process.exit(1);
});
```

### Evidence
From `docs/mcp/10-MCP-IMPLEMENTATION-GUIDE.md`, Section 4:
```typescript
async function main() {
  const server = createServer();
  const transport = new StdioServerTransport();
  await server.connect(transport);
  console.error("SurveyJS MCP Server running on stdio");
}
```

### Verification
```bash
npx tsc --noEmit
# This will fail until config.ts exists — create it in next step
```

---

## Step 2.7 — Implement Server Configuration

### Action
Implement `src/config.ts` — reads environment variables and provides server configuration.

### Why
Centralizes all configuration with defaults matching the architecture document.

### Code
Create `src/config.ts`:

```typescript
/**
 * Server configuration from environment variables.
 * 
 * Evidence: docs/mcp/ARCHITECTURE.md, Section 13 — Configuration Reference
 * 
 * | Variable                    | Default                        |
 * |-----------------------------|--------------------------------|
 * | SURVEYJS_MCP_PORT           | 3100                           |
 * | SURVEYJS_MCP_HOST           | 127.0.0.1                      |
 * | SURVEYJS_MCP_PREVIEW_PORT   | 9876                           |
 * | SURVEYJS_MCP_DB_PATH        | ~/.surveyjs-mcp/surveys.db     |
 * | SURVEYJS_MCP_MAX_CACHE      | 10                             |
 * | SURVEYJS_MCP_LOG_LEVEL      | info                           |
 * | SURVEYJS_MCP_AUTH_TOKEN      | (none)                         |
 */

import { join } from "path";
import { homedir } from "os";
import type { ServerConfig } from "./types.js";

export function loadConfig(): ServerConfig {
  return {
    port: parseInt(process.env.SURVEYJS_MCP_PORT || "3100", 10),
    host: process.env.SURVEYJS_MCP_HOST || "127.0.0.1",
    previewPort: parseInt(process.env.SURVEYJS_MCP_PREVIEW_PORT || "9876", 10),
    dbPath: process.env.SURVEYJS_MCP_DB_PATH || join(homedir(), ".surveyjs-mcp", "surveys.db"),
    maxCache: parseInt(process.env.SURVEYJS_MCP_MAX_CACHE || "10", 10),
    logLevel: (process.env.SURVEYJS_MCP_LOG_LEVEL || "info") as ServerConfig["logLevel"],
    authToken: process.env.SURVEYJS_MCP_AUTH_TOKEN || undefined,
  };
}
```

### Verification
```bash
npx tsc --noEmit
# No errors now — all imports resolve
```

---

## Step 2.8 — Test stdio Transport

### Action
Start the MCP server in stdio mode and verify it responds to MCP initialization.

### Why
stdio is the simplest transport and the default for MCP client connections. This verifies the server bootstraps and responds to the MCP handshake.

### Test Command
```bash
# Start server and send MCP initialize request via stdin
echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"test","version":"1.0.0"}}}' | npx tsx src/index.ts 2>/dev/null
```

### Expected Output (stdout)
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "protocolVersion": "2025-03-26",
    "capabilities": {
      "tools": {}
    },
    "serverInfo": {
      "name": "surveyjs-mcp",
      "version": "1.0.0"
    }
  }
}
```

### What to Check
- Server responds with `"result"` (not `"error"`)
- `serverInfo.name` is `"surveyjs-mcp"`
- `capabilities.tools` is present

---

## Step 2.9 — Test Streamable HTTP Transport

### Action
Start the server in HTTP mode and verify it accepts connections.

### Test Commands
```bash
# Terminal 1: Start server in HTTP mode
SURVEYJS_MCP_TRANSPORT=http npx tsx src/index.ts
# Expected stderr: SurveyJS MCP Server listening on http://127.0.0.1:3100/mcp

# Terminal 2: Test health endpoint
curl http://127.0.0.1:3100/health
# Expected: {"status":"ok","sessions":0,"timestamp":"..."}

# Terminal 2: Send MCP initialize request
curl -X POST http://127.0.0.1:3100/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"test","version":"1.0.0"}}}'
# Expected: JSON response with Mcp-Session-Id header and initialize result
```

### What to Check
- Health endpoint returns `status: "ok"`
- MCP initialize returns `serverInfo.name: "surveyjs-mcp"`
- Response includes `Mcp-Session-Id` header (for session tracking)

---

## Step 2.10 — Phase 2 Verification Checklist

| # | Check | How to Verify | Expected |
|---|-------|---------------|----------|
| 1 | `error-formatter.ts` compiles | `npx tsc --noEmit` | No errors |
| 2 | `SurveyManager` creates surveys | Run verification test (below) | PASS |
| 3 | `SurveyManager` CRUD works | Run verification test (below) | PASS |
| 4 | `server.ts` creates McpServer | `npx tsc --noEmit` | No errors |
| 5 | `tools/index.ts` registers all stubs | `npx tsc --noEmit` | No errors |
| 6 | `transport.ts` compiles | `npx tsc --noEmit` | No errors |
| 7 | `index.ts` compiles | `npx tsc --noEmit` | No errors |
| 8 | stdio transport responds | Send initialize request via stdin | Valid JSON-RPC response |
| 9 | HTTP transport responds | `curl http://127.0.0.1:3100/health` | `{"status":"ok"}` |
| 10 | MCP handshake works | Send initialize via HTTP POST | `serverInfo.name: "surveyjs-mcp"` |

### SurveyManager Verification Test

Create `tests/verify-survey-manager.ts`:

```typescript
import { SurveyManager } from "../src/survey-manager.js";

function assert(condition: boolean, message: string): void {
  if (!condition) { console.error(`FAIL: ${message}`); process.exit(1); }
  console.log(`PASS: ${message}`);
}

// Reset for clean state
SurveyManager.resetInstance();
const manager = SurveyManager.getInstance();

// Create empty survey
const { id: id1, survey: s1 } = manager.create();
assert(id1 !== undefined, "Create returns ID");
assert(s1 !== undefined, "Create returns SurveyModel");
assert(manager.getActiveSurveyId() === id1, "First survey is auto-active");

// Create from JSON
const { id: id2, survey: s2 } = manager.create(undefined, {
  title: "Test",
  pages: [{ name: "p1", elements: [{ type: "text", name: "q1" }] }]
});
assert(s2.title === "Test", "JSON survey has title");
assert(s2.getAllQuestions().length === 1, "JSON survey has question");

// Get by ID
const got = manager.get(id2);
assert(got === s2, "Get by ID returns same instance");

// Get active
const active = manager.getActive();
assert(active === s1, "getActive returns first survey");

// Set active
manager.setActive(id2);
assert(manager.getActiveSurveyId() === id2, "setActive changes active");

// List
const list = manager.list();
assert(list.length === 2, "List returns 2 surveys");
assert(list.find(s => s.id === id2)?.isActive === true, "Active flag correct");

// Clone
const { id: id3 } = manager.clone(id2);
assert(manager.get(id3).title === "Test", "Clone preserves title");
assert(manager.list().length === 3, "Clone adds to list");

// Delete
manager.delete(id1);
assert(manager.list().length === 2, "Delete removes survey");

// Duplicate ID error
try {
  manager.create(id2);
  assert(false, "Should throw on duplicate");
} catch (e: any) {
  assert(e.message.includes("already exists"), "Throws on duplicate ID");
}

// Not found error
try {
  manager.get("nonexistent");
  assert(false, "Should throw on not found");
} catch (e: any) {
  assert(e.message.includes("not found"), "Throws on not found");
}

console.log("\n✅ ALL SURVEY MANAGER TESTS PASSED");
```

Run:
```bash
npx tsx tests/verify-survey-manager.ts
```

---

**✅ Phase 2 Complete → Proceed to [03-TOOL-IMPLEMENTATION.md](03-TOOL-IMPLEMENTATION.md)**
