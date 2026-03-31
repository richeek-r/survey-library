# Phase 1: Environment Setup

**Phase:** 1 of 6  
**Estimated Duration:** 2–3 days  
**Prerequisites:** None  
**Outcome:** A buildable TypeScript project with all dependencies installed and verified working in Node.js

---

## Table of Contents

1. [Step 1.1 — Install Node.js 20+ LTS](#step-11--install-nodejs-20-lts)
2. [Step 1.2 — Create Project Directory](#step-12--create-project-directory)
3. [Step 1.3 — Initialize package.json](#step-13--initialize-packagejson)
4. [Step 1.4 — Configure TypeScript](#step-14--configure-typescript)
5. [Step 1.5 — Install Dependencies](#step-15--install-dependencies)
6. [Step 1.6 — Create Directory Structure](#step-16--create-directory-structure)
7. [Step 1.7 — Verify survey-core Works Headless](#step-17--verify-survey-core-works-headless)
8. [Step 1.8 — Verify MCP SDK Imports](#step-18--verify-mcp-sdk-imports)
9. [Step 1.9 — Create Shared Types](#step-19--create-shared-types)
10. [Step 1.10 — Phase 1 Verification Checklist](#step-110--phase-1-verification-checklist)

---

## Step 1.1 — Install Node.js 20+ LTS

### Action
Ensure Node.js version 20 or higher (LTS) is installed.

### Why
- `survey-core` is a TypeScript library requiring Node.js runtime
- MCP SDK `@modelcontextprotocol/sdk` requires Node.js 18+ (20 LTS recommended)
- `better-sqlite3` uses native N-API bindings compiled against Node.js

### Commands
```bash
# Check current version
node --version
# Expected: v20.x.x or v22.x.x

# If not installed or too old:
# Option A: nvm (recommended)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
nvm install 20
nvm use 20

# Option B: Direct download
# https://nodejs.org/en/download/

# Verify npm is available
npm --version
# Expected: 10.x.x
```

### Verification
```bash
node --version  # Must be >= 20.0.0
npm --version   # Must be >= 10.0.0
```

### Evidence
From `docs/mcp/ARCHITECTURE.md`, Technology Stack table:
> **Runtime:** Node.js 20+ (LTS) — Application runtime

---

## Step 1.2 — Create Project Directory

### Action
Create the `survey-mcp-server` project directory as a sibling to the `survey-library` repository, or inside it — whichever fits your workspace.

### Why
The MCP server is a standalone Node.js application that imports `survey-core` as a dependency. It does not modify the `survey-library` source.

### Commands
```bash
# Option A: As a sibling (recommended for clean separation)
mkdir -p ~/projects/survey-mcp-server
cd ~/projects/survey-mcp-server

# Option B: Inside the survey-library workspace
mkdir -p survey-mcp-server
cd survey-mcp-server
```

### Verification
```bash
pwd
# Should end in: /survey-mcp-server
```

---

## Step 1.3 — Initialize package.json

### Action
Create the `package.json` file with all required metadata, scripts, and dependency declarations.

### Why
This defines the project as an ES Module (`"type": "module"`), sets up build/dev/test scripts, and declares all runtime and development dependencies identified in the architecture document.

### Code
Create `package.json` with the following exact content:

```json
{
  "name": "surveyjs-mcp-server",
  "version": "1.0.0",
  "description": "MCP server for SurveyJS Form Library — create, edit, and manage surveys via AI agents",
  "type": "module",
  "main": "dist/index.js",
  "scripts": {
    "build": "tsc",
    "start": "node dist/index.js",
    "dev": "tsx src/index.ts",
    "test": "vitest",
    "test:run": "vitest run",
    "test:coverage": "vitest run --coverage",
    "lint": "tsc --noEmit",
    "clean": "rm -rf dist"
  },
  "dependencies": {
    "@modelcontextprotocol/sdk": "^1.28.0",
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
  },
  "engines": {
    "node": ">=20.0.0"
  },
  "license": "MIT"
}
```

### Evidence
From `docs/mcp/ARCHITECTURE.md`, Section 13 — Configuration Reference, Dependencies block:
> Lists exact same packages with same version ranges.

From `docs/mcp/10-MCP-IMPLEMENTATION-GUIDE.md`, Section 1 — Project Setup, Dependencies:
> Core deps: `@modelcontextprotocol/sdk`, `survey-core`  
> Dev deps: `typescript`, `tsx`, `vitest`

**Why each dependency:**

| Package | Purpose | Evidence |
|---------|---------|----------|
| `@modelcontextprotocol/sdk` | MCP protocol implementation (Tier 1 TypeScript SDK) | `ARCHITECTURE.md` Section 2.3 |
| `survey-core` | SurveyJS Form Library core engine | `ARCHITECTURE.md` Section 2.2 |
| `better-sqlite3` | SQLite persistence (synchronous, native N-API) | `ARCHITECTURE.md` Section 2.4 |
| `express` | HTTP server for Streamable HTTP transport | `ARCHITECTURE.md` Section 5.3 |
| `ws` | WebSocket server for live preview push | `ARCHITECTURE.md` Section 8.1 |
| `zod` | Input/output schema validation for MCP tools | `ARCHITECTURE.md` Section 6.2 |
| `tsx` | Direct TypeScript execution during development | `ARCHITECTURE.md` Section 3 |
| `vitest` | Unit and integration test runner | `ARCHITECTURE.md` Section 3 |

### Verification
```bash
cat package.json | head -5
# Should show: "name": "surveyjs-mcp-server"
```

---

## Step 1.4 — Configure TypeScript

### Action
Create `tsconfig.json` with the configuration specified in the implementation guide.

### Why
- `"target": "ES2022"` — uses modern JS features
- `"module": "ESNext"` — ESM modules (matches `"type": "module"` in package.json)
- `"moduleResolution": "bundler"` — supports both bare specifier and `.js` extension imports
- `"strict": true` — enables all strict type checks for safety

### Code
Create `tsconfig.json`:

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
    "resolveJsonModule": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist", "tests"]
}
```

### Evidence
From `docs/mcp/10-MCP-IMPLEMENTATION-GUIDE.md`, Section 1 — TypeScript Configuration:
> Exact match of `target`, `module`, `moduleResolution`, `outDir`, `rootDir`, `strict`, `esModuleInterop`, `declaration`, `sourceMap`, `resolveJsonModule`.

### Verification
```bash
# After npm install, run:
npx tsc --version
# Expected: Version 5.x.x

npx tsc --noEmit
# Expected: no errors (empty src at this point)
```

---

## Step 1.5 — Install Dependencies

### Action
Run `npm install` to install all declared dependencies.

### Why
This downloads and links all packages. `better-sqlite3` will compile native bindings against your Node.js version.

### Commands
```bash
npm install
```

### Expected Output
```
added ~X packages in Ys

# Key packages to verify:
# @modelcontextprotocol/sdk@1.28.x
# survey-core@2.5.x
# better-sqlite3@11.x.x
# express@4.21.x
# ws@8.18.x
# zod@3.24.x
```

### Verification
```bash
# Verify key packages installed
node -e "require('@modelcontextprotocol/sdk/server/mcp.js')" 2>/dev/null && echo "MCP SDK: OK" || echo "MCP SDK: FAIL"

# Check survey-core version
node -e "const s = require('survey-core'); console.log('survey-core loaded, SurveyModel:', typeof s.SurveyModel)"

# Check better-sqlite3 native bindings
node -e "const db = require('better-sqlite3')(':memory:'); console.log('SQLite:', db.pragma('journal_mode', { simple: true })); db.close()"

# List installed versions
npm ls --depth=0
```

### Troubleshooting

| Issue | Solution |
|-------|----------|
| `better-sqlite3` build failure | Install build tools: `sudo apt install build-essential python3` (Linux) or `xcode-select --install` (macOS) |
| `node-gyp` error | `npm install -g node-gyp` then retry |
| MCP SDK import fails | Ensure `"type": "module"` in package.json and use `.js` extensions in imports |

---

## Step 1.6 — Create Directory Structure

### Action
Create the complete directory structure as defined in the architecture document.

### Why
All subsequent implementation steps reference specific file paths. Creating the skeleton now ensures consistent structure.

### Commands
```bash
# Create all directories
mkdir -p src/tools
mkdir -p src/preview
mkdir -p src/utils
mkdir -p tests/tools
mkdir -p tests/integration

# Create placeholder files with headers
touch src/index.ts
touch src/server.ts
touch src/transport.ts
touch src/survey-manager.ts
touch src/database.ts
touch src/repository.ts
touch src/types.ts
touch src/tools/index.ts
touch src/tools/survey-lifecycle.ts
touch src/tools/structure.ts
touch src/tools/question-config.ts
touch src/tools/logic.ts
touch src/tools/validation.ts
touch src/tools/localization.ts
touch src/tools/theming.ts
touch src/tools/simulation.ts
touch src/tools/extensibility.ts
touch src/preview/preview-server.ts
touch src/preview/preview.html
touch src/utils/error-formatter.ts
touch src/utils/serializer-helpers.ts
touch src/utils/validation-helpers.ts
```

### Resulting Structure
```
survey-mcp-server/
├── package.json
├── tsconfig.json
├── src/
│   ├── index.ts                    # Entry point — start MCP + preview servers
│   ├── server.ts                   # McpServer construction + tool registration
│   ├── transport.ts                # Streamable HTTP transport setup (Express)
│   ├── survey-manager.ts           # SurveyModel lifecycle, LRU cache
│   ├── database.ts                 # SQLite connection, schema init
│   ├── repository.ts              # SurveyRepository interface + SQLite impl
│   ├── types.ts                   # Shared TypeScript types
│   ├── tools/
│   │   ├── index.ts               # Registers all tool categories
│   │   ├── survey-lifecycle.ts    # 8 lifecycle tools
│   │   ├── structure.ts          # 12 structure tools
│   │   ├── question-config.ts    # 8 question config tools
│   │   ├── logic.ts              # 8 logic/expression tools
│   │   ├── validation.ts         # 5 validation tools
│   │   ├── localization.ts       # 5 localization tools
│   │   ├── theming.ts            # 3 theming tools
│   │   ├── simulation.ts         # 7 simulation tools
│   │   └── extensibility.ts      # 4 extensibility tools
│   ├── preview/
│   │   ├── preview-server.ts     # HTTP + WebSocket server
│   │   └── preview.html          # Browser preview page
│   └── utils/
│       ├── error-formatter.ts    # Structured error responses
│       ├── serializer-helpers.ts # survey-core Serializer utilities
│       └── validation-helpers.ts # Input validation helpers
├── tests/
│   ├── tools/                    # Per-category tool tests
│   └── integration/              # End-to-end workflow tests
└── dist/                         # Compiled output (after build)
```

### Evidence
From `docs/mcp/ARCHITECTURE.md`, Section 12 — Project Structure:
> Exact directory layout with file descriptions.

From `docs/mcp/10-MCP-IMPLEMENTATION-GUIDE.md`, Section 1 — Directory Structure:
> Same structure with slight naming variations (both are aligned).

### Verification
```bash
find src -type f | sort
# Should list all 18 files created above
```

---

## Step 1.7 — Verify survey-core Works Headless

### Action
Write and run a verification script that confirms `survey-core` operates correctly in a headless Node.js environment (no browser, no DOM).

### Why
This is a critical assumption of the entire architecture. If `survey-core` doesn't work headless, the project cannot proceed. The architecture doc states this works because of `DomWindowHelper` guards, but we must verify.

### Code
Create `tests/verify-headless.ts`:

```typescript
/**
 * Verification: survey-core works in headless Node.js
 * 
 * This script tests the core operations we need:
 * 1. Create a SurveyModel
 * 2. Add pages and questions programmatically
 * 3. Set values (simulate answers)
 * 4. Run validation
 * 5. Export to JSON (toJSON)
 * 6. Import from JSON (fromJSON)
 * 7. Navigate pages
 * 8. Complete survey
 * 9. Use expressions
 * 10. Dispose survey
 * 
 * Evidence: packages/survey-core/src/global_variables_utils.ts
 * DomWindowHelper.isAvailable() returns false in Node.js,
 * so all DOM access is safely skipped.
 */

import { SurveyModel } from "survey-core";

function assert(condition: boolean, message: string): void {
  if (!condition) {
    console.error(`FAIL: ${message}`);
    process.exit(1);
  }
  console.log(`PASS: ${message}`);
}

// 1. Create empty survey
const survey = new SurveyModel();
assert(survey !== null, "SurveyModel instantiates without DOM");

// 2. Create from JSON
const surveyFromJson = new SurveyModel({
  title: "Test Survey",
  pages: [
    {
      name: "page1",
      elements: [
        { type: "text", name: "firstName", title: "First Name", isRequired: true },
        { type: "text", name: "email", title: "Email", inputType: "email" },
        {
          type: "dropdown",
          name: "country",
          title: "Country",
          choices: ["US", "UK", "CA"],
        },
      ],
    },
    {
      name: "page2",
      elements: [
        { type: "rating", name: "satisfaction", title: "Rate your experience" },
        { type: "comment", name: "feedback", title: "Additional comments" },
      ],
    },
  ],
});

assert(surveyFromJson.title === "Test Survey", "Title set from JSON");
assert(surveyFromJson.pages.length === 2, "Two pages created from JSON");
assert(surveyFromJson.getAllQuestions().length === 5, "Five questions created from JSON");

// 3. toJSON / fromJSON round-trip
const json = surveyFromJson.toJSON();
assert(json.title === "Test Survey", "toJSON preserves title");
assert(json.pages.length === 2, "toJSON preserves pages");

const roundTrip = new SurveyModel();
roundTrip.fromJSON(json);
assert(roundTrip.getAllQuestions().length === 5, "fromJSON restores all questions");

// 4. Programmatic page/question addition
const survey2 = new SurveyModel();
const page = survey2.addNewPage("myPage");
assert(page.name === "myPage", "addNewPage works");
const question = page.addNewQuestion("text", "q1");
assert(question.name === "q1", "addNewQuestion works");
assert(survey2.getAllQuestions().length === 1, "Question registered in survey");

// 5. Set values
surveyFromJson.setValue("firstName", "Jane");
surveyFromJson.setValue("email", "jane@example.com");
surveyFromJson.setValue("country", "US");
assert(surveyFromJson.getValue("firstName") === "Jane", "setValue/getValue works");
assert(surveyFromJson.data.firstName === "Jane", "survey.data reflects setValue");

// 6. Navigation
assert(surveyFromJson.currentPageNo === 0, "Starts on page 0");
surveyFromJson.nextPage();
assert(surveyFromJson.currentPageNo === 1, "nextPage advances to page 1");
surveyFromJson.prevPage();
assert(surveyFromJson.currentPageNo === 0, "prevPage returns to page 0");

// 7. Validation
surveyFromJson.setValue("firstName", ""); // Clear required field
const hasErrors = surveyFromJson.validate(true, false);
// Note: validate() returns true if there ARE errors
// This checks the method runs without throwing
assert(typeof hasErrors === "boolean", "validate() returns boolean without DOM");

// 8. Complete survey
surveyFromJson.setValue("firstName", "Jane");
surveyFromJson.setValue("satisfaction", 4);
surveyFromJson.doComplete();
assert(surveyFromJson.state === "completed", "doComplete sets state to completed");
assert(surveyFromJson.data.firstName === "Jane", "Data preserved after completion");

// 9. Expression evaluation
const survey3 = new SurveyModel({
  pages: [{ name: "p1", elements: [
    { type: "text", name: "price", inputType: "number" },
    { type: "text", name: "qty", inputType: "number" },
  ]}],
});
survey3.setValue("price", 10);
survey3.setValue("qty", 3);
const result = survey3.runExpression("{price} * {qty}");
assert(result === 30, "runExpression evaluates arithmetic correctly");

// 10. Dispose
survey.dispose();
assert(true, "dispose() completes without error");

console.log("\n✅ ALL HEADLESS VERIFICATION TESTS PASSED");
console.log("survey-core works fully in Node.js without a browser/DOM.");
```

### Run Command
```bash
npx tsx tests/verify-headless.ts
```

### Expected Output
```
PASS: SurveyModel instantiates without DOM
PASS: Title set from JSON
PASS: Two pages created from JSON
PASS: Five questions created from JSON
PASS: toJSON preserves title
PASS: toJSON preserves pages
PASS: fromJSON restores all questions
PASS: addNewPage works
PASS: addNewQuestion works
PASS: Question registered in survey
PASS: setValue/getValue works
PASS: survey.data reflects setValue
PASS: Starts on page 0
PASS: nextPage advances to page 1
PASS: prevPage returns to page 0
PASS: validate() returns boolean without DOM
PASS: doComplete sets state to completed
PASS: Data preserved after completion
PASS: runExpression evaluates arithmetic correctly
PASS: dispose() completes without error

✅ ALL HEADLESS VERIFICATION TESTS PASSED
survey-core works fully in Node.js without a browser/DOM.
```

### Evidence
This verification confirms the claim in `docs/mcp/ARCHITECTURE.md`, Section 2.5:
> SurveyJS is designed as a client-side form library, but its core engine (`survey-core`) is safe to run in Node.js. All DOM access is guarded by utility classes.

Source code evidence at `packages/survey-core/src/global_variables_utils.ts`:
```typescript
export class DomWindowHelper {
  public static isAvailable(): boolean {
    return typeof window !== "undefined";
  }
}
```

---

## Step 1.8 — Verify MCP SDK Imports

### Action
Write and run a verification script that confirms the MCP SDK imports work correctly.

### Why
The MCP server depends on specific imports from `@modelcontextprotocol/sdk`. These must resolve correctly under the ESM module system.

### Code
Create `tests/verify-mcp-sdk.ts`:

```typescript
/**
 * Verification: MCP SDK imports resolve correctly
 * 
 * Tests that all required MCP SDK classes can be imported.
 * These are the imports used in server.ts and transport.ts.
 */

// Core server class
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";

// Transport classes
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";

// Zod for schema validation
import { z } from "zod";

function assert(condition: boolean, message: string): void {
  if (!condition) {
    console.error(`FAIL: ${message}`);
    process.exit(1);
  }
  console.log(`PASS: ${message}`);
}

// Verify McpServer is constructable
assert(typeof McpServer === "function", "McpServer is a constructor");

// Verify StdioServerTransport is constructable
assert(typeof StdioServerTransport === "function", "StdioServerTransport is a constructor");

// Verify Zod works for schema definitions
const testSchema = z.object({
  name: z.string(),
  value: z.number().optional(),
});
const parsed = testSchema.parse({ name: "test", value: 42 });
assert(parsed.name === "test", "Zod schema parsing works");

// Verify McpServer can be instantiated
const server = new McpServer({
  name: "test-server",
  version: "0.0.1",
});
assert(server !== null, "McpServer instantiates successfully");

// Verify tool registration API exists
assert(typeof server.tool === "function", "server.tool() method exists");

// Register a test tool to verify the API
server.tool(
  "test_tool",
  "A test tool",
  {
    input: z.string().describe("Test input"),
  },
  async (args) => {
    return {
      content: [{ type: "text" as const, text: "OK" }],
    };
  }
);
assert(true, "Tool registration completes without error");

console.log("\n✅ ALL MCP SDK VERIFICATION TESTS PASSED");
console.log("MCP SDK imports and API work correctly.");
```

### Run Command
```bash
npx tsx tests/verify-mcp-sdk.ts
```

### Expected Output
```
PASS: McpServer is a constructor
PASS: StdioServerTransport is a constructor
PASS: Zod schema parsing works
PASS: McpServer instantiates successfully
PASS: server.tool() method exists
PASS: Tool registration completes without error

✅ ALL MCP SDK VERIFICATION TESTS PASSED
MCP SDK imports and API work correctly.
```

### Evidence
From `docs/mcp/ARCHITECTURE.md`, Section 2.3:
> The TypeScript SDK is Tier 1 — fully supported, 100% conformance.  
> Package: `@modelcontextprotocol/sdk` (v1.x stable).

From `docs/mcp/10-MCP-IMPLEMENTATION-GUIDE.md`, Section 4 — MCP Server Setup:
> ```typescript
> import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
> ```

---

## Step 1.9 — Create Shared Types

### Action
Implement `src/types.ts` with the TypeScript type definitions used across the project.

### Why
These types are referenced by SurveyManager, tool handlers, and the repository layer. Defining them first ensures consistent interfaces.

### Code
Create `src/types.ts`:

```typescript
/**
 * Shared TypeScript types for the SurveyJS MCP Server.
 * 
 * These types are used across:
 * - SurveyManager (survey-manager.ts)
 * - Tool handlers (tools/*.ts)
 * - Repository layer (repository.ts)
 * - Error formatting (utils/error-formatter.ts)
 * 
 * Evidence: docs/mcp/ARCHITECTURE.md Section 7, 
 *           docs/mcp/10-MCP-IMPLEMENTATION-GUIDE.md Section 3
 */

import type { SurveyModel } from "survey-core";

// ── Survey Info ──────────────────────────────────────────────

/**
 * Summary information about a survey instance.
 * Used by: list_surveys tool, SurveyManager.list()
 */
export interface SurveyInfo {
  id: string;
  title: string;
  pageCount: number;
  questionCount: number;
  state: string;
  createdAt: Date;
  isActive: boolean;
}

// ── Survey Registry Entry ────────────────────────────────────

/**
 * Internal registry entry — pairs a SurveyModel with metadata.
 * Used by: SurveyManager internal state
 */
export interface SurveyEntry {
  model: SurveyModel;
  createdAt: Date;
}

// ── Repository Interface ─────────────────────────────────────

/**
 * Abstract persistence layer for surveys.
 * Phase 1: SQLiteSurveyRepository
 * Phase 2: PostgresSurveyRepository (drop-in replacement)
 * 
 * Evidence: docs/mcp/ARCHITECTURE.md Section 11 — Scaling Strategy:
 * > The key design decision that enables this scaling path is 
 * > abstraction at the persistence and session boundaries.
 */
export interface SurveyRepository {
  create(id: string, json: object, title?: string): void;
  get(id: string): { id: string; json: object; title: string } | null;
  update(id: string, json: object): void;
  delete(id: string): void;
  list(): Array<{ id: string; title: string; createdAt: string; updatedAt: string }>;
  saveVersion(id: string, version: number, json: object): void;
  getVersions(id: string): Array<{ version: number; createdAt: string }>;
  getVersion(id: string, version: number): object | null;
}

// ── Tool Result Types ────────────────────────────────────────

/**
 * Standard MCP tool result format.
 * Evidence: docs/mcp/10-MCP-IMPLEMENTATION-GUIDE.md Section 6:
 * > formatToolResult returns { content: [{ type: "text", text: ... }] }
 */
export interface ToolResult {
  content: Array<{ type: "text"; text: string }>;
  isError?: boolean;
}

// ── Question State ───────────────────────────────────────────

/**
 * Per-question state snapshot.
 * Used by: get_survey_state tool (08-MCP-TOOLS-SIMULATION.md)
 */
export interface QuestionState {
  name: string;
  type: string;
  title: string;
  visible: boolean;
  enabled: boolean;
  required: boolean;
  hasErrors: boolean;
  value: unknown;
  isEmpty: boolean;
}

// ── Page Info ────────────────────────────────────────────────

/**
 * Page summary for tool responses.
 */
export interface PageInfo {
  name: string;
  title: string;
  index: number;
  questionCount: number;
  visible: boolean;
}

// ── Validation Error ─────────────────────────────────────────

/**
 * Validation error from validate_survey tool.
 * Evidence: docs/mcp/05-MCP-TOOLS-VALIDATION.md, validate_survey result format
 */
export interface ValidationError {
  questionName: string;
  errors: Array<{
    type: string;
    text: string;
  }>;
}

// ── Environment Configuration ────────────────────────────────

/**
 * Server configuration from environment variables.
 * Evidence: docs/mcp/ARCHITECTURE.md Section 13 — Configuration Reference
 */
export interface ServerConfig {
  /** MCP endpoint port (default: 3100) */
  port: number;
  /** Bind address (default: "127.0.0.1") */
  host: string;
  /** Preview server port (default: 9876) */
  previewPort: number;
  /** SQLite database file path (default: "~/.surveyjs-mcp/surveys.db") */
  dbPath: string;
  /** Max SurveyModel instances in LRU cache (default: 10) */
  maxCache: number;
  /** Log level (default: "info") */
  logLevel: "debug" | "info" | "warn" | "error";
  /** Auth token for remote deployments (default: none) */
  authToken?: string;
}
```

### Verification
```bash
npx tsc --noEmit
# Should produce no errors
```

### Evidence
From `docs/mcp/10-MCP-IMPLEMENTATION-GUIDE.md`, Section 3 — SurveyManager:
> `SurveyInfo` interface with `id`, `title`, `pageCount`, `questionCount`, `state`, `createdAt`, `isActive`

From `docs/mcp/ARCHITECTURE.md`, Section 11:
> Repository interface: `create`, `get`, `update`, `delete`, `list`, `saveVersion`

From `docs/mcp/ARCHITECTURE.md`, Section 13:
> Environment variables: `SURVEYJS_MCP_PORT`, `SURVEYJS_MCP_HOST`, `SURVEYJS_MCP_PREVIEW_PORT`, `SURVEYJS_MCP_DB_PATH`, `SURVEYJS_MCP_MAX_CACHE`, `SURVEYJS_MCP_LOG_LEVEL`, `SURVEYJS_MCP_AUTH_TOKEN`

---

## Step 1.10 — Phase 1 Verification Checklist

Before proceeding to Phase 2, confirm every item:

| # | Check | Command | Expected |
|---|-------|---------|----------|
| 1 | Node.js 20+ installed | `node --version` | `v20.x.x` or higher |
| 2 | npm available | `npm --version` | `10.x.x` or higher |
| 3 | package.json created | `cat package.json \| grep name` | `"surveyjs-mcp-server"` |
| 4 | tsconfig.json created | `cat tsconfig.json \| grep target` | `"ES2022"` |
| 5 | Dependencies installed | `npm ls --depth=0` | No missing/invalid packages |
| 6 | Directory structure created | `find src -type f \| wc -l` | `18` files |
| 7 | survey-core headless verified | `npx tsx tests/verify-headless.ts` | All PASS, no errors |
| 8 | MCP SDK imports verified | `npx tsx tests/verify-mcp-sdk.ts` | All PASS, no errors |
| 9 | TypeScript compiles | `npx tsc --noEmit` | No errors |
| 10 | types.ts has all interfaces | `grep "export interface" src/types.ts \| wc -l` | `8` interfaces |

### Summary Command
```bash
echo "=== Phase 1 Verification ===" && \
echo "Node: $(node --version)" && \
echo "npm: $(npm --version)" && \
npx tsx tests/verify-headless.ts 2>&1 | tail -1 && \
npx tsx tests/verify-mcp-sdk.ts 2>&1 | tail -1 && \
npx tsc --noEmit && echo "TypeScript: OK" && \
echo "=== Phase 1 Complete ==="
```

---

**✅ Phase 1 Complete → Proceed to [02-CORE-INFRASTRUCTURE.md](02-CORE-INFRASTRUCTURE.md)**
