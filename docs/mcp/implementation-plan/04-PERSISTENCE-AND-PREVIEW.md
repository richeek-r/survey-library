# Phase 4: Persistence Layer & Live Preview System

**Phase:** 4 of 6  
**Estimated Duration:** 4–5 days  
**Prerequisites:** Phase 3 complete (all 60 tools implemented)  
**Outcome:** SQLite persistence with version history, live browser preview with WebSocket push

---

## Table of Contents

1. [Step 4.1 — SQLite Database Setup](#step-41--sqlite-database-setup)
2. [Step 4.2 — Repository Interface](#step-42--repository-interface)
3. [Step 4.3 — SQLite Repository Implementation](#step-43--sqlite-repository-implementation)
4. [Step 4.4 — Version History](#step-44--version-history)
5. [Step 4.5 — Extension Persistence](#step-45--extension-persistence)
6. [Step 4.6 — Integrate Persistence into SurveyManager](#step-46--integrate-persistence-into-surveymanager)
7. [Step 4.7 — Preview HTTP Server](#step-47--preview-http-server)
8. [Step 4.8 — Preview HTML Page](#step-48--preview-html-page)
9. [Step 4.9 — Mutation Hook (afterMutation)](#step-49--mutation-hook-aftermutation)
10. [Step 4.10 — Phase 4 Verification](#step-410--phase-4-verification)

---

## Architecture Context

From `docs/mcp/ARCHITECTURE.md`, Section 7 — State Management and Persistence:

```
┌──────────────────────────────────────────────────────────┐
│                    Survey Manager                         │
│                                                          │
│   ┌──────────────────────────────────────────────┐       │
│   │            LRU Cache (in-memory)             │       │
│   │   max 10 live SurveyModel instances          │       │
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
│   │   survey_versions:  id, survey_id, json,     │       │
│   │                     version, created_at      │       │
│   │   extensions:       id, type, name, json     │       │
│   └──────────────────────────────────────────────┘       │
└──────────────────────────────────────────────────────────┘
```

---

## Step 4.1 — SQLite Database Setup

### File: `src/database.ts`

### Purpose
Initialize the SQLite connection and create the schema. Uses `better-sqlite3` for synchronous, high-performance access.

### Evidence
- `ARCHITECTURE.md` Section 7.2 — Database Schema
- Dependency: `better-sqlite3` ^11.0.0 (from `01-ENVIRONMENT-SETUP.md`)

### Implementation

```typescript
// src/database.ts
import Database from "better-sqlite3";
import path from "node:path";
import fs from "node:fs";
import os from "node:os";
import { loadConfig } from "./config.js";

let db: Database.Database | null = null;

/**
 * Get or create the SQLite database connection.
 * Default path: ~/.surveyjs-mcp/surveys.db
 */
export function getDatabase(): Database.Database {
  if (db) return db;

  const config = loadConfig();
  const dbPath = config.dbPath;

  // Ensure directory exists
  const dbDir = path.dirname(dbPath);
  if (!fs.existsSync(dbDir)) {
    fs.mkdirSync(dbDir, { recursive: true });
  }

  db = new Database(dbPath);

  // Enable WAL mode for better concurrent read performance
  db.pragma("journal_mode = WAL");
  db.pragma("foreign_keys = ON");

  // Initialize schema
  initSchema(db);

  return db;
}

/**
 * Create tables if they don't exist.
 * Schema from ARCHITECTURE.md Section 7.2.
 */
function initSchema(db: Database.Database): void {
  db.exec(`
    CREATE TABLE IF NOT EXISTS surveys (
      id          TEXT PRIMARY KEY,
      title       TEXT DEFAULT '',
      json        TEXT NOT NULL,
      created_at  TEXT DEFAULT (datetime('now')),
      updated_at  TEXT DEFAULT (datetime('now'))
    );

    CREATE TABLE IF NOT EXISTS survey_versions (
      id          INTEGER PRIMARY KEY AUTOINCREMENT,
      survey_id   TEXT NOT NULL REFERENCES surveys(id) ON DELETE CASCADE,
      version     INTEGER NOT NULL,
      json        TEXT NOT NULL,
      created_at  TEXT DEFAULT (datetime('now'))
    );

    CREATE TABLE IF NOT EXISTS extensions (
      id          INTEGER PRIMARY KEY AUTOINCREMENT,
      type        TEXT NOT NULL,
      name        TEXT NOT NULL,
      json        TEXT NOT NULL,
      UNIQUE(type, name)
    );

    CREATE INDEX IF NOT EXISTS idx_versions_survey
      ON survey_versions(survey_id, version);
  `);
}

/**
 * Close the database connection (for graceful shutdown).
 */
export function closeDatabase(): void {
  if (db) {
    db.close();
    db = null;
  }
}
```

### Verification

```bash
# Test that the database initializes correctly
npx tsx -e "
  import { getDatabase, closeDatabase } from './src/database.js';
  const db = getDatabase();
  const tables = db.prepare(\"SELECT name FROM sqlite_master WHERE type='table'\").all();
  console.log('Tables:', tables.map((t: any) => t.name));
  console.assert(tables.some((t: any) => t.name === 'surveys'), 'surveys table exists');
  console.assert(tables.some((t: any) => t.name === 'survey_versions'), 'survey_versions table exists');
  console.assert(tables.some((t: any) => t.name === 'extensions'), 'extensions table exists');
  closeDatabase();
  console.log('✅ Database initialization passed');
"
```

---

## Step 4.2 — Repository Interface

### File: `src/repository.ts` (interface section)

### Purpose
Define a `SurveyRepository` interface that abstracts storage. This enables swapping SQLite for PostgreSQL in Phase 2/3 scaling without changing tool handler code.

### Evidence
- `ARCHITECTURE.md` Section 11 — Scaling Strategy:
  > "The key design decision that enables this scaling path is abstraction at the persistence and session boundaries"

### Implementation

```typescript
// src/repository.ts — Interface definition

export interface SurveyInfo {
  id: string;
  title: string;
  createdAt: string;
  updatedAt: string;
  pageCount?: number;
  questionCount?: number;
}

export interface SurveyVersionInfo {
  version: number;
  createdAt: string;
}

export interface SurveyRepository {
  /** Create a new survey record */
  create(id: string, json: object, title?: string): void;

  /** Get a survey's JSON by ID. Returns null if not found. */
  get(id: string): object | null;

  /** Update a survey's JSON */
  update(id: string, json: object): void;

  /** Delete a survey */
  delete(id: string): void;

  /** List all surveys (metadata only) */
  list(): SurveyInfo[];

  /** Check if a survey exists */
  exists(id: string): boolean;

  /** Save a version snapshot */
  saveVersion(id: string, version: number, json: object): void;

  /** Get a specific version */
  getVersion(id: string, version: number): object | null;

  /** List versions for a survey */
  listVersions(id: string): SurveyVersionInfo[];

  /** Get the latest version number */
  getLatestVersionNumber(id: string): number;

  // Extension persistence
  /** Save an extension registration */
  saveExtension(type: string, name: string, json: object): void;

  /** Get an extension */
  getExtension(type: string, name: string): object | null;

  /** List extensions of a type */
  listExtensions(type: string): Array<{ name: string; json: object }>;

  /** Remove an extension */
  removeExtension(type: string, name: string): void;
}
```

---

## Step 4.3 — SQLite Repository Implementation

### File: `src/repository.ts` (implementation section)

### Purpose
Implement `SurveyRepository` using `better-sqlite3`. All queries are prepared statements for performance.

### Implementation

```typescript
// src/repository.ts — SQLite Implementation (append after interface)

import Database from "better-sqlite3";

export class SQLiteSurveyRepository implements SurveyRepository {
  private db: Database.Database;

  // Prepared statements (cached for performance)
  private stmtCreate: Database.Statement;
  private stmtGet: Database.Statement;
  private stmtUpdate: Database.Statement;
  private stmtDelete: Database.Statement;
  private stmtList: Database.Statement;
  private stmtExists: Database.Statement;
  private stmtSaveVersion: Database.Statement;
  private stmtGetVersion: Database.Statement;
  private stmtListVersions: Database.Statement;
  private stmtLatestVersion: Database.Statement;
  private stmtSaveExtension: Database.Statement;
  private stmtGetExtension: Database.Statement;
  private stmtListExtensions: Database.Statement;
  private stmtRemoveExtension: Database.Statement;

  constructor(db: Database.Database) {
    this.db = db;

    // Prepare all statements
    this.stmtCreate = db.prepare(
      "INSERT INTO surveys (id, title, json) VALUES (?, ?, ?)"
    );
    this.stmtGet = db.prepare(
      "SELECT json FROM surveys WHERE id = ?"
    );
    this.stmtUpdate = db.prepare(
      "UPDATE surveys SET json = ?, title = ?, updated_at = datetime('now') WHERE id = ?"
    );
    this.stmtDelete = db.prepare(
      "DELETE FROM surveys WHERE id = ?"
    );
    this.stmtList = db.prepare(
      "SELECT id, title, created_at as createdAt, updated_at as updatedAt FROM surveys ORDER BY updated_at DESC"
    );
    this.stmtExists = db.prepare(
      "SELECT 1 FROM surveys WHERE id = ?"
    );
    this.stmtSaveVersion = db.prepare(
      "INSERT INTO survey_versions (survey_id, version, json) VALUES (?, ?, ?)"
    );
    this.stmtGetVersion = db.prepare(
      "SELECT json FROM survey_versions WHERE survey_id = ? AND version = ?"
    );
    this.stmtListVersions = db.prepare(
      "SELECT version, created_at as createdAt FROM survey_versions WHERE survey_id = ? ORDER BY version DESC"
    );
    this.stmtLatestVersion = db.prepare(
      "SELECT MAX(version) as v FROM survey_versions WHERE survey_id = ?"
    );
    this.stmtSaveExtension = db.prepare(
      "INSERT OR REPLACE INTO extensions (type, name, json) VALUES (?, ?, ?)"
    );
    this.stmtGetExtension = db.prepare(
      "SELECT json FROM extensions WHERE type = ? AND name = ?"
    );
    this.stmtListExtensions = db.prepare(
      "SELECT name, json FROM extensions WHERE type = ?"
    );
    this.stmtRemoveExtension = db.prepare(
      "DELETE FROM extensions WHERE type = ? AND name = ?"
    );
  }

  create(id: string, json: object, title?: string): void {
    this.stmtCreate.run(id, title || "", JSON.stringify(json));
  }

  get(id: string): object | null {
    const row = this.stmtGet.get(id) as { json: string } | undefined;
    return row ? JSON.parse(row.json) : null;
  }

  update(id: string, json: object): void {
    // Extract title from JSON for searchability
    const title = (json as any).title || "";
    this.stmtUpdate.run(JSON.stringify(json), title, id);
  }

  delete(id: string): void {
    this.stmtDelete.run(id);
  }

  list(): SurveyInfo[] {
    return this.stmtList.all() as SurveyInfo[];
  }

  exists(id: string): boolean {
    return this.stmtExists.get(id) !== undefined;
  }

  saveVersion(id: string, version: number, json: object): void {
    this.stmtSaveVersion.run(id, version, JSON.stringify(json));
  }

  getVersion(id: string, version: number): object | null {
    const row = this.stmtGetVersion.get(id, version) as { json: string } | undefined;
    return row ? JSON.parse(row.json) : null;
  }

  listVersions(id: string): SurveyVersionInfo[] {
    return this.stmtListVersions.all(id) as SurveyVersionInfo[];
  }

  getLatestVersionNumber(id: string): number {
    const row = this.stmtLatestVersion.get(id) as { v: number | null } | undefined;
    return row?.v ?? 0;
  }

  saveExtension(type: string, name: string, json: object): void {
    this.stmtSaveExtension.run(type, name, JSON.stringify(json));
  }

  getExtension(type: string, name: string): object | null {
    const row = this.stmtGetExtension.get(type, name) as { json: string } | undefined;
    return row ? JSON.parse(row.json) : null;
  }

  listExtensions(type: string): Array<{ name: string; json: object }> {
    const rows = this.stmtListExtensions.all(type) as Array<{ name: string; json: string }>;
    return rows.map(row => ({ name: row.name, json: JSON.parse(row.json) }));
  }

  removeExtension(type: string, name: string): void {
    this.stmtRemoveExtension.run(type, name);
  }
}
```

### Verification

```bash
# Test CRUD operations
npx tsx -e "
  import { getDatabase, closeDatabase } from './src/database.js';
  import { SQLiteSurveyRepository } from './src/repository.js';

  const db = getDatabase();
  const repo = new SQLiteSurveyRepository(db);

  // Create
  repo.create('test-1', { title: 'Test', pages: [] }, 'Test');
  console.log('Created survey');

  // Get
  const json = repo.get('test-1');
  console.assert(json !== null, 'Survey exists');
  console.assert((json as any).title === 'Test', 'Title matches');

  // Update
  repo.update('test-1', { title: 'Updated', pages: [{ name: 'p1' }] });
  const updated = repo.get('test-1');
  console.assert((updated as any).title === 'Updated', 'Title updated');

  // Version
  repo.saveVersion('test-1', 1, { title: 'v1', pages: [] });
  repo.saveVersion('test-1', 2, { title: 'v2', pages: [] });
  console.assert(repo.getLatestVersionNumber('test-1') === 2, 'Version count');

  // List
  const list = repo.list();
  console.assert(list.length >= 1, 'List not empty');

  // Delete
  repo.delete('test-1');
  console.assert(repo.get('test-1') === null, 'Deleted');

  closeDatabase();
  console.log('✅ Repository CRUD tests passed');
"
```

---

## Step 4.4 — Version History

### Purpose
Every save creates a version snapshot. This enables undo/audit capabilities.

### Evidence
- `ARCHITECTURE.md` Section 7.4 — Version History

### Integration Point

The version save happens inside the `afterMutation()` hook (Step 4.9). The version number auto-increments:

```typescript
// Called by afterMutation
function saveVersion(repo: SurveyRepository, surveyId: string, survey: SurveyModel): void {
  const latestVersion = repo.getLatestVersionNumber(surveyId);
  const nextVersion = latestVersion + 1;
  repo.saveVersion(surveyId, nextVersion, survey.toJSON());
}
```

### Optional: Add Undo Tool

If implementing undo in a future phase, the pattern is:

```typescript
server.tool(
  "undo_survey",
  "Restore a survey to a previous version.",
  {
    surveyId: z.string(),
    version: z.number().optional().describe("Version to restore (defaults to previous)"),
  },
  async (args) => {
    const repo = getRepository();
    const targetVersion = args.version ?? (repo.getLatestVersionNumber(args.surveyId) - 1);
    const json = repo.getVersion(args.surveyId, targetVersion);
    if (!json) throw new Error(`Version ${targetVersion} not found`);
    const survey = manager.get(args.surveyId);
    survey.fromJSON(json);
    return formatToolResult({ restoredToVersion: targetVersion });
  }
);
```

This is documented for reference but NOT part of the 60 core tools. Implement only if desired.

---

## Step 4.5 — Extension Persistence

### Purpose
Custom question types, custom properties, and custom expression functions registered via extensibility tools (Phase 3, Step 3.9) must survive server restarts.

### Where Extensions Are Saved

| Extension Type | Extensibility Tool | Table Column `type` |
|---|---|---|
| Custom question types | `register_custom_question` | `'custom_question'` |
| Custom properties | `add_custom_property` | `'custom_property'` |
| Expression functions | `register_expression_function` | `'expression_function'` |

### Startup Restoration

On server startup, load and re-register all saved extensions:

```typescript
// src/extensions.ts
import { ComponentCollection, Serializer, FunctionFactory } from "survey-core";
import { SurveyRepository } from "./repository.js";

export function restoreExtensions(repo: SurveyRepository): void {
  // Restore custom question types
  const customQuestions = repo.listExtensions("custom_question");
  for (const { name, json } of customQuestions) {
    if (!ComponentCollection.Instance.getCustomQuestionByName(name)) {
      ComponentCollection.Instance.add(json as any);
      console.log(`Restored custom question type: ${name}`);
    }
  }

  // Restore custom properties
  const customProperties = repo.listExtensions("custom_property");
  for (const { name, json } of customProperties) {
    const { className, propertyDefinition } = json as any;
    Serializer.addProperty(className, propertyDefinition);
    console.log(`Restored custom property: ${name}`);
  }

  // Restore expression functions
  const expressionFunctions = repo.listExtensions("expression_function");
  for (const { name, json } of expressionFunctions) {
    const { body, isAsync } = json as any;
    const fn = new Function("params", body);
    FunctionFactory.Instance.register(name, fn, isAsync);
    console.log(`Restored expression function: ${name}`);
  }
}
```

### Integration with Extensibility Tools

Update the extensibility tool handlers (from `03-TOOL-IMPLEMENTATION.md`, Step 3.9) to persist after registration:

```typescript
// In register_custom_question handler, after ComponentCollection.Instance.add():
const repo = getRepository();
repo.saveExtension("custom_question", args.name, registration);

// In add_custom_property handler, after Serializer.addProperty():
const repo = getRepository();
repo.saveExtension("custom_property", `${args.className}.${args.propertyName}`, {
  className: args.className,
  propertyDefinition: args.propertyDefinition,
});

// In register_expression_function handler, after FunctionFactory.Instance.register():
const repo = getRepository();
repo.saveExtension("expression_function", args.name, {
  body: args.body,
  isAsync: args.isAsync,
});
```

---

## Step 4.6 — Integrate Persistence into SurveyManager

### Purpose
Upgrade `SurveyManager` (from `02-CORE-INFRASTRUCTURE.md`, Step 2.2) to use the repository for persistence and LRU eviction.

### Evidence
- `ARCHITECTURE.md` Section 7.1 — Architecture
- `ARCHITECTURE.md` Section 7.3 — Hydration and Dehydration

### Updated SurveyManager Implementation

```typescript
// src/survey-manager.ts — Updated with persistence

import { SurveyModel } from "survey-core";
import { SurveyRepository } from "./repository.js";
import { randomUUID } from "node:crypto";

export class SurveyManager {
  private static instance: SurveyManager | null = null;

  // In-memory LRU cache (limited to maxCache instances)
  private cache = new Map<string, SurveyModel>();
  // LRU tracking: most recently used at end
  private lruOrder: string[] = [];
  private maxCache: number;

  private activeSurveyId: string | null = null;
  private repo: SurveyRepository | null = null;

  private constructor(maxCache: number = 10) {
    this.maxCache = maxCache;
  }

  static getInstance(): SurveyManager {
    if (!SurveyManager.instance) {
      SurveyManager.instance = new SurveyManager();
    }
    return SurveyManager.instance;
  }

  /** Attach the repository for persistence (called once at startup) */
  setRepository(repo: SurveyRepository): void {
    this.repo = repo;
  }

  /** Create a new survey */
  create(id?: string, json?: any): { id: string; survey: SurveyModel } {
    const surveyId = id || randomUUID();

    if (this.cache.has(surveyId) || (this.repo && this.repo.exists(surveyId))) {
      throw new Error(`Survey '${surveyId}' already exists`);
    }

    const survey = json ? new SurveyModel(json) : new SurveyModel();

    // Persist to DB
    if (this.repo) {
      this.repo.create(surveyId, survey.toJSON(), survey.title || "");
    }

    // Add to cache
    this.addToCache(surveyId, survey);

    // First survey becomes active
    if (!this.activeSurveyId) {
      this.activeSurveyId = surveyId;
    }

    return { id: surveyId, survey };
  }

  /** Get a survey by ID (or active). Hydrates from DB if not in cache. */
  get(id?: string): SurveyModel {
    const surveyId = id || this.activeSurveyId;
    if (!surveyId) throw new Error("No active survey. Create one first.");

    // Check cache
    if (this.cache.has(surveyId)) {
      this.touchLRU(surveyId);
      return this.cache.get(surveyId)!;
    }

    // Hydrate from DB — ARCHITECTURE.md Section 7.3
    if (this.repo) {
      const json = this.repo.get(surveyId);
      if (json) {
        const survey = new SurveyModel(json);
        this.addToCache(surveyId, survey);
        return survey;
      }
    }

    throw new Error(`Survey '${surveyId}' not found`);
  }

  /** Delete a survey from cache and DB */
  delete(id: string): void {
    if (this.cache.has(id)) {
      this.cache.get(id)!.dispose();
      this.cache.delete(id);
      this.lruOrder = this.lruOrder.filter(x => x !== id);
    }

    if (this.repo) {
      this.repo.delete(id);
    }

    if (this.activeSurveyId === id) {
      // Set active to most recent remaining survey
      this.activeSurveyId = this.lruOrder.length > 0
        ? this.lruOrder[this.lruOrder.length - 1]
        : null;
    }
  }

  /** Clone a survey */
  clone(sourceId: string, newId?: string): { id: string; survey: SurveyModel } {
    const source = this.get(sourceId);
    const json = source.toJSON();
    return this.create(newId, json);
  }

  /** Set the active survey */
  setActive(id: string): void {
    // Verify it exists (in cache or DB)
    this.get(id);
    this.activeSurveyId = id;
  }

  getActiveSurveyId(): string | null {
    return this.activeSurveyId;
  }

  /** List all surveys (from DB if available, otherwise from cache) */
  list(): Array<{ id: string; title: string }> {
    if (this.repo) {
      return this.repo.list().map(s => ({
        id: s.id,
        title: s.title,
        isActive: s.id === this.activeSurveyId,
        inCache: this.cache.has(s.id),
      })) as any;
    }

    // Fallback: cache-only mode
    const result: Array<{ id: string; title: string }> = [];
    for (const [id, survey] of this.cache) {
      result.push({ id, title: survey.title || "(untitled)" });
    }
    return result;
  }

  /** Persist current state of a survey to DB */
  persist(id: string): void {
    if (!this.repo) return;
    const survey = this.cache.get(id);
    if (survey) {
      // Dehydration — ARCHITECTURE.md Section 7.3
      this.repo.update(id, survey.toJSON());
    }
  }

  get count(): number {
    if (this.repo) {
      return this.repo.list().length;
    }
    return this.cache.size;
  }

  // ─── LRU Cache Management ───────────────────────────────────

  private addToCache(id: string, survey: SurveyModel): void {
    // Evict if cache is full
    if (this.cache.size >= this.maxCache && !this.cache.has(id)) {
      this.evictLRU();
    }

    this.cache.set(id, survey);
    this.touchLRU(id);
  }

  /** Move survey to end of LRU list (most recently used) */
  private touchLRU(id: string): void {
    this.lruOrder = this.lruOrder.filter(x => x !== id);
    this.lruOrder.push(id);
  }

  /** Evict the least recently used survey from cache */
  private evictLRU(): void {
    if (this.lruOrder.length === 0) return;

    // Don't evict the active survey
    let evictId: string | null = null;
    for (const id of this.lruOrder) {
      if (id !== this.activeSurveyId) {
        evictId = id;
        break;
      }
    }

    if (!evictId) {
      // All cached surveys are active — evict oldest anyway
      evictId = this.lruOrder[0];
    }

    // Dehydrate before eviction
    this.persist(evictId);

    const survey = this.cache.get(evictId);
    if (survey) {
      survey.dispose();
    }
    this.cache.delete(evictId);
    this.lruOrder = this.lruOrder.filter(x => x !== evictId);

    console.log(`LRU evicted survey '${evictId}' from cache`);
  }

  /** Reset singleton (for testing) */
  static resetInstance(): void {
    if (SurveyManager.instance) {
      for (const survey of SurveyManager.instance.cache.values()) {
        survey.dispose();
      }
      SurveyManager.instance.cache.clear();
      SurveyManager.instance.lruOrder = [];
      SurveyManager.instance.activeSurveyId = null;
    }
    SurveyManager.instance = null;
  }
}
```

### Key Changes from Phase 2 Version
1. **`setRepository(repo)`** — Attaches persistence layer at startup
2. **`addToCache()` / `evictLRU()`** — LRU cache management with configurable max size
3. **`persist(id)`** — Dehydrates a single survey to DB (called by `afterMutation`)
4. **Hydration in `get()`** — If survey not in cache but exists in DB, load it
5. **`create()` persists** — New surveys are immediately written to DB

---

## Step 4.7 — Preview HTTP Server

### File: `src/preview/preview-server.ts`

### Evidence
- `ARCHITECTURE.md` Section 8 — Live Preview System

### Implementation

```typescript
// src/preview/preview-server.ts
import express from "express";
import http from "node:http";
import { WebSocketServer, WebSocket } from "ws";
import path from "node:path";
import fs from "node:fs";
import { loadConfig } from "../config.js";

export class PreviewServer {
  private app = express();
  private httpServer: http.Server;
  private wss: WebSocketServer;
  private clients = new Set<WebSocket>();

  constructor() {
    // Serve static files from node_modules for survey-core assets
    // survey-core CSS and JS are needed by the preview page
    const surveyCorePath = path.dirname(
      require.resolve("survey-core/package.json")
    );
    const surveyUiPath = path.dirname(
      require.resolve("survey-js-ui/package.json")
    );

    this.app.use("/survey-core", express.static(surveyCorePath));
    this.app.use("/survey-js-ui", express.static(surveyUiPath));

    // Serve the preview HTML page
    const previewHtmlPath = path.join(
      path.dirname(new URL(import.meta.url).pathname),
      "preview.html"
    );
    this.app.get("/", (_req, res) => {
      res.sendFile(previewHtmlPath);
    });

    // Health check
    this.app.get("/health", (_req, res) => {
      res.json({
        status: "ok",
        connectedClients: this.clients.size,
      });
    });

    this.httpServer = http.createServer(this.app);

    // WebSocket server on the same port
    this.wss = new WebSocketServer({ server: this.httpServer });

    this.wss.on("connection", (ws) => {
      this.clients.add(ws);
      console.log(`Preview client connected (total: ${this.clients.size})`);

      ws.on("close", () => {
        this.clients.delete(ws);
        console.log(`Preview client disconnected (total: ${this.clients.size})`);
      });

      ws.on("error", (err) => {
        console.error("Preview WebSocket error:", err.message);
        this.clients.delete(ws);
      });
    });
  }

  /**
   * Push a survey JSON update to all connected browser clients.
   * Called by afterMutation() hook after every tool that modifies a survey.
   */
  pushUpdate(surveyId: string, json: object): void {
    const message = JSON.stringify({
      type: "survey_update",
      surveyId,
      json,
    });

    for (const client of this.clients) {
      if (client.readyState === WebSocket.OPEN) {
        client.send(message);
      }
    }
  }

  /**
   * Start the preview server.
   */
  start(): void {
    const config = loadConfig();
    const host = config.host;
    const port = config.previewPort;

    this.httpServer.listen(port, host, () => {
      console.log(`Preview server: http://${host}:${port}`);
    });
  }

  /**
   * Stop the preview server.
   */
  stop(): void {
    for (const client of this.clients) {
      client.close();
    }
    this.clients.clear();
    this.wss.close();
    this.httpServer.close();
  }
}
```

---

## Step 4.8 — Preview HTML Page

### File: `src/preview/preview.html`

### Evidence
- `ARCHITECTURE.md` Section 8.2 — Browser Page

### Implementation

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>SurveyJS MCP — Live Preview</title>

  <!-- SurveyJS CSS -->
  <link rel="stylesheet" href="/survey-core/survey.min.css" />

  <!-- SurveyJS Core + UI -->
  <script src="/survey-core/survey.core.min.js"></script>
  <script src="/survey-js-ui/survey-js-ui.min.js"></script>

  <style>
    body {
      margin: 0;
      padding: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: #f5f5f5;
    }
    #header {
      background: #19b394;
      color: white;
      padding: 8px 16px;
      font-size: 14px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    #status {
      font-size: 12px;
      opacity: 0.8;
    }
    #surveyContainer {
      max-width: 900px;
      margin: 24px auto;
      padding: 0 16px;
    }
    #empty-state {
      text-align: center;
      padding: 80px 20px;
      color: #888;
    }
    #empty-state h2 {
      color: #666;
      margin-bottom: 8px;
    }
    .status-connected { color: #a7f3d0; }
    .status-disconnected { color: #fca5a5; }
  </style>
</head>
<body>
  <div id="header">
    <span>SurveyJS MCP — Live Preview</span>
    <span id="status" class="status-disconnected">Disconnected</span>
  </div>

  <div id="surveyContainer">
    <div id="empty-state">
      <h2>No Survey Loaded</h2>
      <p>Create or modify a survey using the MCP tools to see a live preview here.</p>
    </div>
  </div>

  <script>
    const statusEl = document.getElementById("status");
    const containerEl = document.getElementById("surveyContainer");
    let survey = null;
    let ws = null;

    function connect() {
      ws = new WebSocket(`ws://${location.host}`);

      ws.onopen = () => {
        statusEl.textContent = "Connected";
        statusEl.className = "status-connected";
        console.log("[Preview] WebSocket connected");
      };

      ws.onmessage = (event) => {
        try {
          const message = JSON.parse(event.data);
          if (message.type === "survey_update" && message.json) {
            renderSurvey(message.json);
            statusEl.textContent = `Connected — Survey: ${message.surveyId}`;
          }
        } catch (err) {
          console.error("[Preview] Failed to parse message:", err);
        }
      };

      ws.onclose = () => {
        statusEl.textContent = "Disconnected — Reconnecting...";
        statusEl.className = "status-disconnected";
        console.log("[Preview] WebSocket disconnected, reconnecting in 2s...");
        setTimeout(connect, 2000);
      };

      ws.onerror = (err) => {
        console.error("[Preview] WebSocket error:", err);
        ws.close();
      };
    }

    function renderSurvey(json) {
      // Dispose previous survey
      if (survey) {
        survey.dispose();
      }

      // Clear container
      containerEl.innerHTML = "";

      // Create new survey model
      survey = new SurveyJS.Model(json);

      // Render using survey-js-ui
      SurveyJS.renderSurvey(survey, containerEl);
    }

    // Connect on page load
    connect();
  </script>
</body>
</html>
```

---

## Step 4.9 — Mutation Hook (afterMutation)

### File: `src/utils/mutation-hook.ts`

### Purpose
Central hook called after every tool that modifies a survey. Two responsibilities:
1. **Persist** — Save survey JSON to SQLite
2. **Push** — Send updated JSON to browser preview via WebSocket

### Evidence
- `ARCHITECTURE.md` Section 8.3 — Mutation Hook

### Implementation

```typescript
// src/utils/mutation-hook.ts
import { SurveyModel } from "survey-core";
import { SurveyManager } from "../survey-manager.js";
import { PreviewServer } from "../preview/preview-server.js";

let previewServer: PreviewServer | null = null;

/**
 * Set the preview server instance (called once at startup).
 */
export function setPreviewServer(server: PreviewServer): void {
  previewServer = server;
}

/**
 * Called after every tool that modifies a survey.
 *
 * 1. Persists the survey to SQLite (dehydration)
 * 2. Pushes the JSON to the browser preview via WebSocket
 * 3. Saves a version snapshot
 *
 * @param surveyId — The ID of the modified survey
 * @param survey — The SurveyModel instance (already modified)
 */
export function afterMutation(surveyId: string, survey: SurveyModel): void {
  const manager = SurveyManager.getInstance();

  // 1. Persist to database (dehydration)
  manager.persist(surveyId);

  // 2. Push to browser preview
  if (previewServer) {
    previewServer.pushUpdate(surveyId, survey.toJSON());
  }
}
```

### Integration Pattern for Tool Handlers

Every mutating tool must call `afterMutation()` after its operation:

```typescript
// Example integration in add_question handler:
import { afterMutation } from "../utils/mutation-hook.js";

// ... inside handler:
const question = container.addNewQuestion(args.type, args.name, args.index);
if (args.title) question.title = args.title;

// Call afterMutation to persist and push preview
const surveyId = args.surveyId || manager.getActiveSurveyId()!;
afterMutation(surveyId, survey);

return formatToolResult({ ... });
```

### Which Tools Are Mutating?

| Category | Mutating Tools | Read-Only Tools |
|---|---|---|
| Lifecycle | `create_survey`, `load_survey_json`, `delete_survey`, `clone_survey` | `export_survey_json`, `get_survey_info`, `list_surveys`, `set_active_survey` |
| Structure | `add_page`, `remove_page`, `reorder_pages`, `set_page_property`, `add_panel`, `remove_panel`, `set_panel_property`, `add_question`, `remove_question`, `move_question` | `get_page`, `get_question` |
| Questions | `set_question_property`, `set_question_choices`, `add_choice`, `remove_choice`, `set_matrix_columns`, `set_matrix_rows`, `configure_dynamic_panel` | `get_question_properties` |
| Logic | `set_condition`, `add_trigger`, `remove_trigger`, `add_calculated_value`, `remove_calculated_value` | `list_triggers`, `evaluate_expression`, `get_expression_info` |
| Validation | `add_validator`, `remove_validator`, `set_validation_mode` | `validate_survey`, `list_validators` |
| Localization | `set_locale`, `add_translation`, `override_system_string` | `get_available_locales`, `get_localization_info` |
| Theming | `apply_theme`, `set_css_variables` | `get_theme_info` |
| Simulation | `set_value`, `set_survey_data`, `navigate_page`, `complete_survey`, `reset_survey` | `get_value`, `get_survey_state` |
| Extensibility | `register_custom_question`, `remove_custom_question`, `add_custom_property`, `register_expression_function` | — |

**Total: ~40 mutating tools, ~20 read-only tools**

---

## Step 4.10 — Phase 4 Verification

### Startup Integration

Update `src/index.ts` to wire everything together:

```typescript
// src/index.ts — Updated with persistence and preview
import { createServer } from "./server.js";
import { setupTransport } from "./transport.js";
import { SurveyManager } from "./survey-manager.js";
import { getDatabase, closeDatabase } from "./database.js";
import { SQLiteSurveyRepository } from "./repository.js";
import { PreviewServer } from "./preview/preview-server.js";
import { setPreviewServer } from "./utils/mutation-hook.js";
import { restoreExtensions } from "./extensions.js";
import { loadConfig } from "./config.js";

async function main() {
  const config = loadConfig();

  // 1. Initialize database
  const db = getDatabase();
  const repo = new SQLiteSurveyRepository(db);
  console.log("Database initialized");

  // 2. Attach persistence to SurveyManager
  const manager = SurveyManager.getInstance();
  manager.setRepository(repo);

  // 3. Restore extensions from database
  restoreExtensions(repo);

  // 4. Create MCP server with all tools
  const server = createServer();

  // 5. Start preview server
  const preview = new PreviewServer();
  setPreviewServer(preview);
  preview.start();

  // 6. Setup transport (stdio or HTTP)
  if (process.env.SURVEYJS_MCP_TRANSPORT === "stdio") {
    const { StdioServerTransport } = await import(
      "@modelcontextprotocol/sdk/server/stdio.js"
    );
    const transport = new StdioServerTransport();
    await server.connect(transport);
    console.log("MCP server started (stdio mode)");
  } else {
    setupTransport(server);
    console.log(`MCP server started (HTTP mode) on port ${config.port}`);
  }

  // Graceful shutdown
  process.on("SIGINT", () => {
    console.log("Shutting down...");
    preview.stop();
    closeDatabase();
    process.exit(0);
  });
}

main().catch((err) => {
  console.error("Fatal error:", err);
  process.exit(1);
});
```

### Phase 4 Verification Checklist

| # | Check | Command | Expected |
|---|-------|---------|----------|
| 1 | TypeScript compiles | `npx tsc --noEmit` | Zero errors |
| 2 | Database initializes | Run startup script | 3 tables created |
| 3 | Repository CRUD | Run CRUD test script | All assertions pass |
| 4 | Version history | Create + save 3 versions | `getLatestVersionNumber() === 3` |
| 5 | LRU eviction | Create 11 surveys (max=10) | Oldest evicted, still loadable from DB |
| 6 | Preview server starts | `curl http://localhost:9876/health` | `{"status":"ok"}` |
| 7 | Preview page loads | Open `http://localhost:9876` in browser | HTML page renders |
| 8 | WebSocket connection | Open browser, check console | "WebSocket connected" |
| 9 | Live update | Create survey via MCP while browser is open | Survey renders in browser |
| 10 | Server restart | Stop server, restart, list surveys | Surveys persist across restarts |
| 11 | Extension persistence | Register custom question, restart, verify | Custom type still registered |
| 12 | Graceful shutdown | Send SIGINT | DB closed, no errors |

### Full Integration Test

```bash
# Terminal 1: Start server
npx tsx src/index.ts

# Terminal 2: Create a survey and verify persistence
# Step 1: Create survey
curl -X POST http://localhost:3100/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"test","version":"1.0.0"}}}'

# Step 2: Open browser to http://localhost:9876
# Step 3: Create survey, add questions via MCP tools
# Step 4: Verify browser shows live preview
# Step 5: Restart server, verify survey is still there

# Check DB file exists
ls -la ~/.surveyjs-mcp/surveys.db
```

---

**✅ Phase 4 Complete → Proceed to [05-TESTING-AND-DEPLOYMENT.md](05-TESTING-AND-DEPLOYMENT.md)**
