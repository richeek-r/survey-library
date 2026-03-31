# MCP Implementation Guide

> **Purpose:** Concrete implementation patterns, project scaffolding, and architecture for building the SurveyJS MCP server.
> **Prerequisites:** All tool definition documents (01–09).

---

## Table of Contents

1. [Project Setup](#1-project-setup)
2. [Architecture Overview](#2-architecture-overview)
3. [SurveyManager — State Management](#3-surveymanager--state-management)
4. [MCP Server Setup](#4-mcp-server-setup)
5. [Tool Handler Pattern](#5-tool-handler-pattern)
6. [Error Handling](#6-error-handling)
7. [Testing Strategy](#7-testing-strategy)
8. [Deployment & Configuration](#8-deployment--configuration)

---

## 1. Project Setup

### Directory Structure

```
survey-mcp-server/
├── package.json
├── tsconfig.json
├── src/
│   ├── index.ts                    # Entry point — MCP server bootstrap
│   ├── server.ts                   # MCP server configuration
│   ├── survey-manager.ts           # SurveyManager singleton — state management
│   ├── types.ts                    # Shared TypeScript types
│   ├── tools/
│   │   ├── index.ts                # Tool registry — exports all tool definitions
│   │   ├── survey-lifecycle.ts     # Tools 01: create, load, export, info, list, delete, clone, set-active
│   │   ├── structure.ts            # Tools 02: pages, panels, questions (structural)
│   │   ├── question-config.ts      # Tools 03: properties, choices, columns, rows
│   │   ├── logic.ts                # Tools 04: conditions, triggers, calculated values, expressions
│   │   ├── validation.ts           # Tools 05: validators, validation modes, validate
│   │   ├── localization.ts         # Tools 06: locale, translations, string overrides
│   │   ├── theming.ts              # Tools 07: themes, CSS variables
│   │   ├── simulation.ts          # Tools 08: set/get values, navigation, complete, state, reset
│   │   └── extensibility.ts       # Tools 09: custom types, custom properties, functions
│   └── utils/
│       ├── serializer-helpers.ts   # Serializer utility functions
│       ├── error-formatter.ts      # Error formatting utilities
│       └── validation-helpers.ts   # Input validation helpers
├── tests/
│   ├── survey-manager.test.ts
│   ├── tools/
│   │   ├── survey-lifecycle.test.ts
│   │   ├── structure.test.ts
│   │   └── ...
│   └── integration/
│       └── full-workflow.test.ts
└── README.md
```

### Dependencies

```json
{
  "name": "survey-mcp-server",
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
    "@modelcontextprotocol/sdk": "^1.0.0",
    "survey-core": "^2.5.3"
  },
  "devDependencies": {
    "typescript": "^5.3.0",
    "tsx": "^4.7.0",
    "vitest": "^1.2.0",
    "@types/node": "^20.0.0"
  }
}
```

### TypeScript Configuration

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "declaration": true,
    "sourceMap": true,
    "resolveJsonModule": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist", "tests"]
}
```

---

## 2. Architecture Overview

```
┌─────────────────────────────────────────────────────┐
│                    MCP Client                       │
│            (Claude, Cursor, etc.)                   │
└──────────┬──────────────────────────────────────────┘
           │  JSON-RPC over stdio/SSE
           ▼
┌──────────────────────────────────────────────────────┐
│                  MCP Server (src/server.ts)           │
│                                                      │
│  ┌──────────────────────────────────────────────┐    │
│  │            Tool Registry                      │    │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────────┐  │    │
│  │  │Lifecycle │ │Structure │ │Question Cfg  │  │    │
│  │  └──────────┘ └──────────┘ └──────────────┘  │    │
│  │  ┌──────┐ ┌──────────┐ ┌────────────┐       │    │
│  │  │Logic │ │Validation│ │Localization│       │    │
│  │  └──────┘ └──────────┘ └────────────┘       │    │
│  │  ┌───────┐ ┌──────────┐ ┌─────────────┐     │    │
│  │  │Theme  │ │Simulation│ │Extensibility│     │    │
│  │  └───────┘ └──────────┘ └─────────────┘     │    │
│  └──────────────────────────────────────────────┘    │
│                        │                              │
│                        ▼                              │
│  ┌──────────────────────────────────────────────┐    │
│  │           SurveyManager (Singleton)           │    │
│  │                                               │    │
│  │  surveys: Map<string, SurveyModel>            │    │
│  │  activeSurveyId: string | null                │    │
│  │                                               │    │
│  │  create(id?, json?) → SurveyModel             │    │
│  │  get(id) → SurveyModel                        │    │
│  │  getActive() → SurveyModel                    │    │
│  │  delete(id) → void                            │    │
│  │  list() → SurveyInfo[]                        │    │
│  └──────────────────────────────────────────────┘    │
│                        │                              │
│                        ▼                              │
│  ┌──────────────────────────────────────────────┐    │
│  │              survey-core Library              │    │
│  │     SurveyModel, Serializer, Question, etc.   │    │
│  └──────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────┘
```

---

## 3. SurveyManager — State Management

The `SurveyManager` is the core state container that manages survey instances.

```typescript
// src/survey-manager.ts
import { SurveyModel } from "survey-core";
import { randomUUID } from "crypto";

export interface SurveyInfo {
  id: string;
  title: string;
  pageCount: number;
  questionCount: number;
  state: string;
  createdAt: Date;
  isActive: boolean;
}

export class SurveyManager {
  private static instance: SurveyManager;
  private surveys = new Map<string, { model: SurveyModel; createdAt: Date }>();
  private activeSurveyId: string | null = null;

  static getInstance(): SurveyManager {
    if (!SurveyManager.instance) {
      SurveyManager.instance = new SurveyManager();
    }
    return SurveyManager.instance;
  }

  /**
   * Create a new survey, optionally from JSON.
   * Uses: new SurveyModel(json) — survey.ts, SurveyModel constructor
   *       survey.fromJSON(json) — survey.ts line 6998
   */
  create(id?: string, json?: any): { id: string; survey: SurveyModel } {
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
   */
  delete(id: string): void {
    const entry = this.surveys.get(id);
    if (!entry) {
      throw new Error(`Survey '${id}' not found`);
    }
    entry.model.dispose();
    this.surveys.delete(id);
    if (this.activeSurveyId === id) {
      this.activeSurveyId = this.surveys.size > 0
        ? this.surveys.keys().next().value!
        : null;
    }
  }

  /**
   * Clone a survey — exports JSON and creates new instance.
   * Uses: survey.toJSON() — survey.ts line 7021
   */
  clone(sourceId: string, newId?: string): { id: string; survey: SurveyModel } {
    const source = this.get(sourceId);
    const json = source.toJSON();
    return this.create(newId, json);
  }

  /**
   * List all surveys with summary info.
   * Uses: survey.getAllQuestions() — survey.ts line 6487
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
}
```

---

## 4. MCP Server Setup

```typescript
// src/server.ts
import { McpServer, StdioServerTransport } from "@modelcontextprotocol/sdk/server/index.js";
import { registerAllTools } from "./tools/index.js";

export function createServer(): McpServer {
  const server = new McpServer({
    name: "surveyjs-mcp",
    version: "1.0.0",
    description: "MCP server for SurveyJS Form Library — create, edit, and manage surveys",
  });

  // Register all tool categories
  registerAllTools(server);

  return server;
}
```

```typescript
// src/index.ts
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { createServer } from "./server.js";

async function main() {
  const server = createServer();
  const transport = new StdioServerTransport();
  await server.connect(transport);
  console.error("SurveyJS MCP Server running on stdio");
}

main().catch(console.error);
```

---

## 5. Tool Handler Pattern

Each tool file follows a consistent pattern:

```typescript
// src/tools/survey-lifecycle.ts
import { McpServer } from "@modelcontextprotocol/sdk/server/index.js";
import { z } from "zod";
import { SurveyManager } from "../survey-manager.js";
import { formatToolResult, formatError } from "../utils/error-formatter.js";

export function registerLifecycleTools(server: McpServer) {

  // --- create_survey ---
  server.tool(
    "create_survey",
    "Create a new empty survey or from JSON definition",
    {
      surveyId: z.string().optional().describe("Custom survey ID (auto-generated if omitted)"),
      json: z.any().optional().describe("Survey JSON definition"),
      title: z.string().optional().describe("Survey title"),
    },
    async (args) => {
      try {
        const manager = SurveyManager.getInstance();
        const { id, survey } = manager.create(args.surveyId, args.json);

        if (args.title && !args.json) {
          survey.title = args.title;
        }

        return formatToolResult({
          surveyId: id,
          title: survey.title || "(untitled)",
          pageCount: survey.pages.length,
          questionCount: survey.getAllQuestions().length,
          isActive: manager.getActiveSurveyId() === id,
        });
      } catch (error) {
        return formatError(error);
      }
    }
  );

  // --- export_survey_json ---
  server.tool(
    "export_survey_json",
    "Export the survey as a JSON definition",
    {
      surveyId: z.string().optional().describe("Survey ID (uses active if omitted)"),
    },
    async (args) => {
      try {
        const manager = SurveyManager.getInstance();
        const survey = manager.get(args.surveyId);

        // Source: packages/survey-core/src/survey.ts, line 7021
        const json = survey.toJSON();

        return formatToolResult({ surveyId: args.surveyId, json });
      } catch (error) {
        return formatError(error);
      }
    }
  );

  // ... more tools
}
```

### Tool Registry

```typescript
// src/tools/index.ts
import { McpServer } from "@modelcontextprotocol/sdk/server/index.js";
import { registerLifecycleTools } from "./survey-lifecycle.js";
import { registerStructureTools } from "./structure.js";
import { registerQuestionConfigTools } from "./question-config.js";
import { registerLogicTools } from "./logic.js";
import { registerValidationTools } from "./validation.js";
import { registerLocalizationTools } from "./localization.js";
import { registerThemingTools } from "./theming.js";
import { registerSimulationTools } from "./simulation.js";
import { registerExtensibilityTools } from "./extensibility.js";

export function registerAllTools(server: McpServer) {
  registerLifecycleTools(server);
  registerStructureTools(server);
  registerQuestionConfigTools(server);
  registerLogicTools(server);
  registerValidationTools(server);
  registerLocalizationTools(server);
  registerThemingTools(server);
  registerSimulationTools(server);
  registerExtensibilityTools(server);
}
```

---

## 6. Error Handling

### Error Formatter

```typescript
// src/utils/error-formatter.ts
export function formatToolResult(data: any): { content: Array<{ type: "text"; text: string }> } {
  return {
    content: [
      {
        type: "text" as const,
        text: JSON.stringify(data, null, 2),
      },
    ],
  };
}

export function formatError(error: unknown): { content: Array<{ type: "text"; text: string }>; isError: true } {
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
```

### Common Error Categories

| Category | Scenario | Response |
|----------|----------|----------|
| `NOT_FOUND` | Survey, question, page, panel not found | `{ error: "Question 'xyz' not found" }` |
| `ALREADY_EXISTS` | Duplicate survey ID | `{ error: "Survey 'abc' already exists" }` |
| `INVALID_TYPE` | Wrong question type for operation | `{ error: "Question 'q1' is type 'text', not a select-based question" }` |
| `INVALID_PROPERTY` | Property not found on type | `{ error: "Property 'xyz' not found on type 'dropdown'" }` |
| `VALIDATION_ERROR` | Invalid input values | `{ error: "minValue must be less than maxValue" }` |
| `STATE_ERROR` | Invalid state operation | `{ error: "Survey is already completed" }` |

---

## 7. Testing Strategy

### Unit Tests

```typescript
// tests/survey-manager.test.ts
import { describe, it, expect, beforeEach } from "vitest";
import { SurveyManager } from "../src/survey-manager.js";

describe("SurveyManager", () => {
  let manager: SurveyManager;

  beforeEach(() => {
    // Reset singleton for testing
    manager = new SurveyManager();
  });

  it("should create an empty survey", () => {
    const { id, survey } = manager.create();
    expect(id).toBeDefined();
    expect(survey).toBeDefined();
    expect(manager.list()).toHaveLength(1);
  });

  it("should create from JSON", () => {
    const json = {
      pages: [{ name: "p1", elements: [{ type: "text", name: "q1" }] }]
    };
    const { survey } = manager.create(undefined, json);
    expect(survey.getAllQuestions()).toHaveLength(1);
  });

  it("should set first survey as active", () => {
    const { id } = manager.create();
    expect(manager.getActiveSurveyId()).toBe(id);
  });

  it("should throw on duplicate ID", () => {
    manager.create("test-id");
    expect(() => manager.create("test-id")).toThrow("already exists");
  });
});
```

### Integration Tests

```typescript
// tests/integration/full-workflow.test.ts
import { describe, it, expect } from "vitest";
import { SurveyManager } from "../../src/survey-manager.js";

describe("Full Survey Workflow", () => {
  it("should create, populate, simulate, and complete a survey", () => {
    const manager = new SurveyManager();

    // 1. Create survey
    const { id, survey } = manager.create(undefined, {
      title: "Customer Feedback",
      pages: [
        {
          name: "info",
          elements: [
            { type: "text", name: "name", isRequired: true },
            { type: "text", name: "email", inputType: "email" }
          ]
        },
        {
          name: "feedback",
          elements: [
            { type: "rating", name: "satisfaction" },
            { type: "comment", name: "comments" }
          ]
        }
      ]
    });

    // 2. Verify structure
    expect(survey.pages).toHaveLength(2);
    expect(survey.getAllQuestions()).toHaveLength(4);

    // 3. Simulate answers
    survey.setValue("name", "Jane Doe");
    survey.setValue("email", "jane@example.com");
    survey.nextPage();
    survey.setValue("satisfaction", 4);
    survey.setValue("comments", "Great product!");

    // 4. Validate and complete
    const hasErrors = survey.validate();
    expect(hasErrors).toBe(false);

    survey.doComplete();
    expect(survey.state).toBe("completed");
    expect(survey.data).toEqual({
      name: "Jane Doe",
      email: "jane@example.com",
      satisfaction: 4,
      comments: "Great product!"
    });
  });
});
```

---

## 8. Deployment & Configuration

### MCP Client Configuration (Claude Desktop)

```json
{
  "mcpServers": {
    "surveyjs": {
      "command": "node",
      "args": ["path/to/survey-mcp-server/dist/index.js"],
      "env": {}
    }
  }
}
```

### MCP Client Configuration (VS Code / Cursor)

```json
{
  "mcp": {
    "servers": {
      "surveyjs": {
        "type": "stdio",
        "command": "node",
        "args": ["path/to/survey-mcp-server/dist/index.js"]
      }
    }
  }
}
```

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `SURVEYJS_MCP_LOG_LEVEL` | `"info"` | Logging level |
| `SURVEYJS_MCP_MAX_SURVEYS` | `100` | Maximum concurrent surveys |
| `SURVEYJS_MCP_TRANSPORT` | `"stdio"` | Transport: `"stdio"` or `"sse"` |

---

## API Cross-Reference: Tool → SurveyJS Source

Complete mapping of every MCP tool to its primary SurveyJS API call:

| Tool | Primary API | File | Line |
|------|------------|------|------|
| `create_survey` | `new SurveyModel(json)` | `survey.ts` | constructor |
| `load_survey_json` | `survey.fromJSON(json)` | `survey.ts` | 6998 |
| `export_survey_json` | `survey.toJSON()` | `survey.ts` | 7021 |
| `get_survey_info` | `survey.getAllQuestions()` | `survey.ts` | 6487 |
| `delete_survey` | `survey.dispose()` | `survey.ts` | — |
| `clone_survey` | `survey.toJSON()` + `new SurveyModel()` | `survey.ts` | 7021 |
| `add_page` | `survey.addNewPage(name, index)` | `survey.ts` | 6346 |
| `remove_page` | `survey.removePage(page)` | `survey.ts` | 6363 |
| `add_question` | `container.addNewQuestion(type, name)` | `panel.ts` | 1988 |
| `remove_question` | `container.removeElement(element)` | `panel.ts` | 2023 |
| `add_panel` | `container.addNewPanel(name)` | `panel.ts` | 2005 |
| `set_question_property` | `question[property] = value` | `base.ts` | inherited |
| `get_question_properties` | `Serializer.getProperties(type)` | `jsonobject.ts` | 1202 |
| `set_question_choices` | `question.choices = [...]` | `question_baseselect.ts` | — |
| `set_condition` | `element.visibleIf = expr` | `question.ts` | — |
| `add_trigger` | `survey.triggers = [...]` | `survey.ts` | 1526 |
| `add_calculated_value` | `survey.calculatedValues = [...]` | `survey.ts` | 1540 |
| `evaluate_expression` | `survey.runExpression(expr)` | `survey.ts` | 2621 |
| `add_validator` | `question.validators = [...]` | `question.ts` | 2748 |
| `set_validation_mode` | `survey.checkErrorsMode = mode` | `survey.ts` | 2026 |
| `validate_survey` | `survey.validate()` | `survey.ts` | 4609 |
| `set_locale` | `survey.locale = loc` | `survey.ts` | 2207 |
| `add_translation` | `locString.setLocaleText(loc, text)` | `localizablestring.ts` | — |
| `override_system_string` | `surveyLocalization.locales[loc][key]` | `surveyStrings.ts` | 6 |
| `apply_theme` | `survey.applyTheme(theme)` | `survey.ts` | 8662 |
| `set_css_variables` | `survey.applyTheme({cssVariables})` | `survey.ts` | 8662 |
| `set_value` | `survey.setValue(name, value)` | `survey.ts` | 7215 |
| `get_value` | `survey.getValue(name)` | `survey.ts` | 7197 |
| `set_survey_data` | `survey.data = data` / `mergeData()` | `survey.ts` | 3395/3407 |
| `navigate_page` | `survey.nextPage()` / `prevPage()` | `survey.ts` | 4471/4742 |
| `complete_survey` | `survey.doComplete()` | `survey.ts` | 5337 |
| `get_survey_state` | `survey.state`, `survey.data` | `survey.ts` | 3382 |
| `reset_survey` | `survey.clear(clearData, goToFirst)` | `survey.ts` | 4194 |
| `register_custom_question` | `ComponentCollection.Instance.add(json)` | `question_custom.ts` | 439 |
| `remove_custom_question` | `ComponentCollection.Instance.remove(name)` | `question_custom.ts` | 459 |
| `add_custom_property` | `Serializer.addProperty(cls, prop)` | `jsonobject.ts` | 1423 |
| `register_expression_function` | `FunctionFactory.Instance.register()` | `functionsfactory.ts` | 11 |

---

## Total Tool Count

| Category | File | Tools |
|----------|------|-------|
| Survey Lifecycle | `01-MCP-TOOLS-SURVEY-LIFECYCLE.md` | 8 |
| Structure Management | `02-MCP-TOOLS-STRUCTURE.md` | 12 |
| Question Configuration | `03-MCP-TOOLS-QUESTIONS.md` | 8 |
| Conditional Logic | `04-MCP-TOOLS-LOGIC.md` | 8 |
| Validation | `05-MCP-TOOLS-VALIDATION.md` | 5 |
| Localization | `06-MCP-TOOLS-LOCALIZATION.md` | 5 |
| Theming | `07-MCP-TOOLS-THEMING.md` | 3 |
| Simulation | `08-MCP-TOOLS-SIMULATION.md` | 7 |
| Extensibility | `09-MCP-TOOLS-EXTENSIBILITY.md` | 4 |
| **Total** | | **60** |
