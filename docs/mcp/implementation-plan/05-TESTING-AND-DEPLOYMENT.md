# Phase 5: Testing & Deployment

**Phase:** 5 of 6  
**Estimated Duration:** 4–5 days  
**Prerequisites:** Phases 1–4 complete (all tools, persistence, preview working)  
**Outcome:** Comprehensive test suite with >80% coverage, client configurations, deployment modes

---

## Table of Contents

1. [Step 5.1 — Testing Framework Setup](#step-51--testing-framework-setup)
2. [Step 5.2 — SurveyManager Unit Tests](#step-52--surveymanager-unit-tests)
3. [Step 5.3 — Repository Unit Tests](#step-53--repository-unit-tests)
4. [Step 5.4 — Tool Category Tests](#step-54--tool-category-tests)
5. [Step 5.5 — Integration Tests](#step-55--integration-tests)
6. [Step 5.6 — MCP Protocol Tests](#step-56--mcp-protocol-tests)
7. [Step 5.7 — Coverage & CI Configuration](#step-57--coverage--ci-configuration)
8. [Step 5.8 — MCP Client Configurations](#step-58--mcp-client-configurations)
9. [Step 5.9 — Deployment Modes](#step-59--deployment-modes)
10. [Step 5.10 — Phase 5 Verification](#step-510--phase-5-verification)

---

## Step 5.1 — Testing Framework Setup

### Vitest Configuration

### File: `vitest.config.ts`

```typescript
// vitest.config.ts
import { defineConfig } from "vitest/config";

export default defineConfig({
  test: {
    globals: true,
    environment: "node",
    include: ["tests/**/*.test.ts"],
    coverage: {
      provider: "v8",
      reporter: ["text", "html", "json-summary"],
      include: ["src/**/*.ts"],
      exclude: [
        "src/preview/preview.html",
        "src/**/*.d.ts",
      ],
      thresholds: {
        lines: 80,
        functions: 80,
        branches: 75,
        statements: 80,
      },
    },
    // Increase timeout for integration tests
    testTimeout: 10000,
    // Run tests sequentially (shared SurveyModel state)
    pool: "forks",
  },
});
```

### Update `package.json` scripts

```json
{
  "scripts": {
    "test": "vitest run",
    "test:watch": "vitest",
    "test:coverage": "vitest run --coverage",
    "test:unit": "vitest run tests/unit",
    "test:integration": "vitest run tests/integration"
  }
}
```

### Test Directory Structure

```
tests/
├── unit/
│   ├── survey-manager.test.ts
│   ├── repository.test.ts
│   ├── error-formatter.test.ts
│   └── tools/
│       ├── survey-lifecycle.test.ts
│       ├── structure.test.ts
│       ├── question-config.test.ts
│       ├── logic.test.ts
│       ├── validation.test.ts
│       ├── localization.test.ts
│       ├── theming.test.ts
│       ├── simulation.test.ts
│       └── extensibility.test.ts
├── integration/
│   ├── full-workflow.test.ts
│   ├── persistence.test.ts
│   └── mcp-protocol.test.ts
└── helpers/
    └── test-utils.ts
```

### Test Utilities

```typescript
// tests/helpers/test-utils.ts
import { SurveyManager } from "../../src/survey-manager.js";
import { SurveyModel } from "survey-core";

/**
 * Reset the SurveyManager singleton between tests.
 */
export function resetManager(): void {
  SurveyManager.resetInstance();
}

/**
 * Create a manager with a pre-built survey for testing.
 */
export function createTestSurvey(json?: any): {
  manager: SurveyManager;
  surveyId: string;
  survey: SurveyModel;
} {
  const manager = SurveyManager.getInstance();
  const defaultJson = json || {
    title: "Test Survey",
    pages: [
      {
        name: "page1",
        elements: [
          { type: "text", name: "q1", title: "Question 1" },
          {
            type: "dropdown",
            name: "q2",
            title: "Question 2",
            choices: ["A", "B", "C"],
          },
        ],
      },
      {
        name: "page2",
        elements: [
          { type: "rating", name: "q3", title: "Rating" },
          { type: "comment", name: "q4", title: "Comments" },
        ],
      },
    ],
  };

  const { id, survey } = manager.create(undefined, defaultJson);
  return { manager, surveyId: id, survey };
}

/**
 * In-memory repository for testing (no SQLite dependency).
 */
export class InMemoryRepository {
  private surveys = new Map<string, { json: object; title: string; createdAt: string; updatedAt: string }>();
  private versions = new Map<string, Array<{ version: number; json: object; createdAt: string }>>();
  private extensions = new Map<string, Map<string, object>>();

  create(id: string, json: object, title?: string): void {
    this.surveys.set(id, {
      json,
      title: title || "",
      createdAt: new Date().toISOString(),
      updatedAt: new Date().toISOString(),
    });
  }

  get(id: string): object | null {
    return this.surveys.get(id)?.json || null;
  }

  update(id: string, json: object): void {
    const existing = this.surveys.get(id);
    if (existing) {
      existing.json = json;
      existing.updatedAt = new Date().toISOString();
    }
  }

  delete(id: string): void {
    this.surveys.delete(id);
    this.versions.delete(id);
  }

  list() {
    return Array.from(this.surveys.entries()).map(([id, s]) => ({
      id,
      title: s.title,
      createdAt: s.createdAt,
      updatedAt: s.updatedAt,
    }));
  }

  exists(id: string): boolean {
    return this.surveys.has(id);
  }

  saveVersion(id: string, version: number, json: object): void {
    if (!this.versions.has(id)) this.versions.set(id, []);
    this.versions.get(id)!.push({ version, json, createdAt: new Date().toISOString() });
  }

  getLatestVersionNumber(id: string): number {
    const versions = this.versions.get(id) || [];
    return versions.length > 0 ? Math.max(...versions.map(v => v.version)) : 0;
  }

  getVersion(id: string, version: number): object | null {
    const versions = this.versions.get(id) || [];
    return versions.find(v => v.version === version)?.json || null;
  }

  listVersions(id: string) {
    return (this.versions.get(id) || []).map(v => ({
      version: v.version,
      createdAt: v.createdAt,
    }));
  }

  saveExtension(type: string, name: string, json: object): void {
    if (!this.extensions.has(type)) this.extensions.set(type, new Map());
    this.extensions.get(type)!.set(name, json);
  }

  getExtension(type: string, name: string): object | null {
    return this.extensions.get(type)?.get(name) || null;
  }

  listExtensions(type: string) {
    const map = this.extensions.get(type);
    if (!map) return [];
    return Array.from(map.entries()).map(([name, json]) => ({ name, json }));
  }

  removeExtension(type: string, name: string): void {
    this.extensions.get(type)?.delete(name);
  }
}
```

---

## Step 5.2 — SurveyManager Unit Tests

### File: `tests/unit/survey-manager.test.ts`

### Evidence
- `10-MCP-IMPLEMENTATION-GUIDE.md` Section 7 — Testing Strategy

```typescript
// tests/unit/survey-manager.test.ts
import { describe, it, expect, beforeEach } from "vitest";
import { SurveyManager } from "../../src/survey-manager.js";
import { resetManager } from "../helpers/test-utils.js";

describe("SurveyManager", () => {
  beforeEach(() => {
    resetManager();
  });

  describe("create()", () => {
    it("should create an empty survey", () => {
      const manager = SurveyManager.getInstance();
      const { id, survey } = manager.create();
      expect(id).toBeDefined();
      expect(id).toMatch(/^[0-9a-f-]{36}$/); // UUID format
      expect(survey).toBeDefined();
      expect(manager.count).toBe(1);
    });

    it("should create a survey with custom ID", () => {
      const manager = SurveyManager.getInstance();
      const { id } = manager.create("my-survey");
      expect(id).toBe("my-survey");
    });

    it("should create a survey from JSON", () => {
      const manager = SurveyManager.getInstance();
      const json = {
        pages: [{ name: "p1", elements: [{ type: "text", name: "q1" }] }],
      };
      const { survey } = manager.create(undefined, json);
      expect(survey.getAllQuestions()).toHaveLength(1);
      expect(survey.pages).toHaveLength(1);
    });

    it("should set first survey as active", () => {
      const manager = SurveyManager.getInstance();
      const { id } = manager.create();
      expect(manager.getActiveSurveyId()).toBe(id);
    });

    it("should throw on duplicate ID", () => {
      const manager = SurveyManager.getInstance();
      manager.create("test-id");
      expect(() => manager.create("test-id")).toThrow("already exists");
    });
  });

  describe("get()", () => {
    it("should get active survey when no ID provided", () => {
      const manager = SurveyManager.getInstance();
      const { id, survey } = manager.create();
      const retrieved = manager.get();
      expect(retrieved).toBe(survey);
    });

    it("should get survey by ID", () => {
      const manager = SurveyManager.getInstance();
      const { id, survey } = manager.create("s1");
      manager.create("s2");
      expect(manager.get("s1")).toBe(survey);
    });

    it("should throw when no active survey", () => {
      const manager = SurveyManager.getInstance();
      expect(() => manager.get()).toThrow("No active survey");
    });

    it("should throw when survey not found", () => {
      const manager = SurveyManager.getInstance();
      expect(() => manager.get("nonexistent")).toThrow("not found");
    });
  });

  describe("delete()", () => {
    it("should delete a survey", () => {
      const manager = SurveyManager.getInstance();
      const { id } = manager.create("s1");
      manager.delete("s1");
      expect(manager.count).toBe(0);
    });

    it("should clear active if active survey is deleted", () => {
      const manager = SurveyManager.getInstance();
      const { id } = manager.create("s1");
      expect(manager.getActiveSurveyId()).toBe("s1");
      manager.delete("s1");
      expect(manager.getActiveSurveyId()).toBeNull();
    });

    it("should switch active to next survey when active is deleted", () => {
      const manager = SurveyManager.getInstance();
      manager.create("s1");
      manager.create("s2");
      manager.setActive("s1");
      manager.delete("s1");
      // Should fall back to remaining survey
      expect(manager.getActiveSurveyId()).toBe("s2");
    });
  });

  describe("clone()", () => {
    it("should clone a survey with new ID", () => {
      const manager = SurveyManager.getInstance();
      const { id } = manager.create(undefined, {
        title: "Original",
        pages: [{ name: "p1", elements: [{ type: "text", name: "q1" }] }],
      });
      const { id: cloneId, survey: cloned } = manager.clone(id, "clone-1");
      expect(cloneId).toBe("clone-1");
      expect(cloned.title).toBe("Original");
      expect(cloned.getAllQuestions()).toHaveLength(1);
      expect(manager.count).toBe(2);
    });

    it("should produce independent copies", () => {
      const manager = SurveyManager.getInstance();
      const { id, survey } = manager.create(undefined, { title: "Source" });
      const { survey: cloned } = manager.clone(id);
      survey.title = "Modified";
      expect(cloned.title).toBe("Source");
    });
  });

  describe("setActive()", () => {
    it("should set the active survey", () => {
      const manager = SurveyManager.getInstance();
      manager.create("s1");
      manager.create("s2");
      manager.setActive("s1");
      expect(manager.getActiveSurveyId()).toBe("s1");
    });

    it("should throw if survey does not exist", () => {
      const manager = SurveyManager.getInstance();
      expect(() => manager.setActive("nonexistent")).toThrow();
    });
  });

  describe("list()", () => {
    it("should list all surveys", () => {
      const manager = SurveyManager.getInstance();
      manager.create("s1");
      manager.create("s2");
      manager.create("s3");
      const list = manager.list();
      expect(list).toHaveLength(3);
    });
  });
});
```

---

## Step 5.3 — Repository Unit Tests

### File: `tests/unit/repository.test.ts`

```typescript
// tests/unit/repository.test.ts
import { describe, it, expect, beforeEach, afterEach } from "vitest";
import Database from "better-sqlite3";
import { SQLiteSurveyRepository } from "../../src/repository.js";

describe("SQLiteSurveyRepository", () => {
  let db: Database.Database;
  let repo: SQLiteSurveyRepository;

  beforeEach(() => {
    // Use in-memory database for testing
    db = new Database(":memory:");
    db.pragma("foreign_keys = ON");
    db.exec(`
      CREATE TABLE surveys (
        id TEXT PRIMARY KEY, title TEXT DEFAULT '',
        json TEXT NOT NULL,
        created_at TEXT DEFAULT (datetime('now')),
        updated_at TEXT DEFAULT (datetime('now'))
      );
      CREATE TABLE survey_versions (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        survey_id TEXT NOT NULL REFERENCES surveys(id) ON DELETE CASCADE,
        version INTEGER NOT NULL, json TEXT NOT NULL,
        created_at TEXT DEFAULT (datetime('now'))
      );
      CREATE TABLE extensions (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        type TEXT NOT NULL, name TEXT NOT NULL, json TEXT NOT NULL,
        UNIQUE(type, name)
      );
      CREATE INDEX idx_versions_survey ON survey_versions(survey_id, version);
    `);
    repo = new SQLiteSurveyRepository(db);
  });

  afterEach(() => {
    db.close();
  });

  describe("CRUD", () => {
    it("should create and get a survey", () => {
      repo.create("s1", { title: "Test", pages: [] }, "Test");
      const json = repo.get("s1");
      expect(json).not.toBeNull();
      expect((json as any).title).toBe("Test");
    });

    it("should return null for nonexistent survey", () => {
      expect(repo.get("nonexistent")).toBeNull();
    });

    it("should update a survey", () => {
      repo.create("s1", { title: "V1", pages: [] }, "V1");
      repo.update("s1", { title: "V2", pages: [{ name: "p1" }] });
      const json = repo.get("s1") as any;
      expect(json.title).toBe("V2");
      expect(json.pages).toHaveLength(1);
    });

    it("should delete a survey", () => {
      repo.create("s1", { title: "Test", pages: [] });
      repo.delete("s1");
      expect(repo.get("s1")).toBeNull();
    });

    it("should list surveys", () => {
      repo.create("s1", { pages: [] }, "Survey 1");
      repo.create("s2", { pages: [] }, "Survey 2");
      const list = repo.list();
      expect(list).toHaveLength(2);
      expect(list[0].id).toBeDefined();
      expect(list[0].title).toBeDefined();
    });

    it("should check existence", () => {
      repo.create("s1", { pages: [] });
      expect(repo.exists("s1")).toBe(true);
      expect(repo.exists("s2")).toBe(false);
    });
  });

  describe("Versioning", () => {
    it("should save and retrieve versions", () => {
      repo.create("s1", { title: "V0", pages: [] });
      repo.saveVersion("s1", 1, { title: "V1", pages: [] });
      repo.saveVersion("s1", 2, { title: "V2", pages: [{ name: "p1" }] });

      const v1 = repo.getVersion("s1", 1) as any;
      expect(v1.title).toBe("V1");

      const v2 = repo.getVersion("s1", 2) as any;
      expect(v2.title).toBe("V2");
    });

    it("should track latest version number", () => {
      repo.create("s1", { pages: [] });
      expect(repo.getLatestVersionNumber("s1")).toBe(0);

      repo.saveVersion("s1", 1, { pages: [] });
      expect(repo.getLatestVersionNumber("s1")).toBe(1);

      repo.saveVersion("s1", 2, { pages: [] });
      expect(repo.getLatestVersionNumber("s1")).toBe(2);
    });

    it("should list versions", () => {
      repo.create("s1", { pages: [] });
      repo.saveVersion("s1", 1, { pages: [] });
      repo.saveVersion("s1", 2, { pages: [] });
      repo.saveVersion("s1", 3, { pages: [] });

      const versions = repo.listVersions("s1");
      expect(versions).toHaveLength(3);
      // Should be ordered by version DESC
      expect(versions[0].version).toBe(3);
    });

    it("should cascade delete versions when survey is deleted", () => {
      repo.create("s1", { pages: [] });
      repo.saveVersion("s1", 1, { pages: [] });
      repo.delete("s1");
      expect(repo.getVersion("s1", 1)).toBeNull();
    });
  });

  describe("Extensions", () => {
    it("should save and retrieve extensions", () => {
      repo.saveExtension("custom_question", "yes-no", { questionJSON: { type: "boolean" } });
      const ext = repo.getExtension("custom_question", "yes-no");
      expect(ext).not.toBeNull();
      expect((ext as any).questionJSON.type).toBe("boolean");
    });

    it("should list extensions by type", () => {
      repo.saveExtension("custom_question", "yes-no", { type: "boolean" });
      repo.saveExtension("custom_question", "nps", { type: "rating" });
      repo.saveExtension("expression_function", "custom_fn", { body: "return 1" });

      const questions = repo.listExtensions("custom_question");
      expect(questions).toHaveLength(2);

      const functions = repo.listExtensions("expression_function");
      expect(functions).toHaveLength(1);
    });

    it("should remove extensions", () => {
      repo.saveExtension("custom_question", "yes-no", { type: "boolean" });
      repo.removeExtension("custom_question", "yes-no");
      expect(repo.getExtension("custom_question", "yes-no")).toBeNull();
    });

    it("should upsert extensions (INSERT OR REPLACE)", () => {
      repo.saveExtension("custom_question", "yes-no", { version: 1 });
      repo.saveExtension("custom_question", "yes-no", { version: 2 });
      const ext = repo.getExtension("custom_question", "yes-no") as any;
      expect(ext.version).toBe(2);
      expect(repo.listExtensions("custom_question")).toHaveLength(1);
    });
  });
});
```

---

## Step 5.4 — Tool Category Tests

### Pattern for Tool Tests

Each category gets its own test file. Tests exercise the tool handler logic directly by calling the SurveyJS APIs the tool wraps.

### File: `tests/unit/tools/survey-lifecycle.test.ts` (example)

```typescript
// tests/unit/tools/survey-lifecycle.test.ts
import { describe, it, expect, beforeEach } from "vitest";
import { SurveyModel } from "survey-core";
import { SurveyManager } from "../../../src/survey-manager.js";
import { resetManager } from "../../helpers/test-utils.js";

describe("Survey Lifecycle Tools", () => {
  beforeEach(() => {
    resetManager();
  });

  describe("create_survey", () => {
    it("should create an empty survey", () => {
      const manager = SurveyManager.getInstance();
      const { id, survey } = manager.create();
      expect(survey.pages.length).toBeGreaterThanOrEqual(0);
      expect(survey.getAllQuestions()).toHaveLength(0);
    });

    it("should create from JSON", () => {
      const manager = SurveyManager.getInstance();
      const { survey } = manager.create(undefined, {
        title: "Test",
        pages: [{ name: "p1", elements: [{ type: "text", name: "q1" }] }],
      });
      expect(survey.title).toBe("Test");
      expect(survey.getAllQuestions()).toHaveLength(1);
    });
  });

  describe("load_survey_json", () => {
    it("should replace survey definition via fromJSON", () => {
      const manager = SurveyManager.getInstance();
      const { survey } = manager.create();
      // API: survey.fromJSON(json) — survey.ts L6998
      survey.fromJSON({
        title: "Loaded",
        pages: [{ name: "p1", elements: [{ type: "rating", name: "r1" }] }],
      });
      expect(survey.title).toBe("Loaded");
      expect(survey.getAllQuestions()[0].getType()).toBe("rating");
    });
  });

  describe("export_survey_json", () => {
    it("should export survey as JSON via toJSON", () => {
      const manager = SurveyManager.getInstance();
      const { survey } = manager.create(undefined, {
        title: "Export Test",
        pages: [{ name: "p1", elements: [{ type: "text", name: "q1" }] }],
      });
      // API: survey.toJSON() — survey.ts L7021
      const json = survey.toJSON();
      expect(json.title).toBe("Export Test");
      expect(json.pages).toBeDefined();
      expect(json.pages[0].elements[0].name).toBe("q1");
    });
  });

  describe("get_survey_info", () => {
    it("should return survey metadata", () => {
      const manager = SurveyManager.getInstance();
      const { survey } = manager.create(undefined, {
        title: "Info Test",
        pages: [
          { name: "p1", elements: [{ type: "text", name: "q1", isRequired: true }] },
          { name: "p2", elements: [{ type: "dropdown", name: "q2" }] },
        ],
      });
      // API: survey.getAllQuestions() — survey.ts L6487
      expect(survey.title).toBe("Info Test");
      expect(survey.pages).toHaveLength(2);
      expect(survey.getAllQuestions()).toHaveLength(2);
      expect(survey.getAllQuestions().filter(q => q.isRequired)).toHaveLength(1);
    });
  });

  describe("clone_survey", () => {
    it("should create independent copy via toJSON + fromJSON", () => {
      const manager = SurveyManager.getInstance();
      const { id: srcId, survey: source } = manager.create(undefined, {
        title: "Original",
        pages: [{ name: "p1", elements: [{ type: "text", name: "q1" }] }],
      });
      const { survey: cloned } = manager.clone(srcId);

      // Modify source — clone should NOT change
      source.title = "Modified";
      expect(cloned.title).toBe("Original");
    });
  });
});
```

### File: `tests/unit/tools/structure.test.ts` (example)

```typescript
// tests/unit/tools/structure.test.ts
import { describe, it, expect, beforeEach } from "vitest";
import { SurveyModel } from "survey-core";
import { resetManager } from "../../helpers/test-utils.js";

describe("Structure Management Tools", () => {
  let survey: SurveyModel;

  beforeEach(() => {
    resetManager();
    survey = new SurveyModel();
  });

  describe("add_page / remove_page", () => {
    it("should add pages", () => {
      // API: survey.addNewPage(name, index) — survey.ts L6346
      survey.addNewPage("page1");
      survey.addNewPage("page2");
      expect(survey.pages).toHaveLength(2);
      expect(survey.pages[0].name).toBe("page1");
    });

    it("should add page at specific index", () => {
      survey.addNewPage("page1");
      survey.addNewPage("page3");
      survey.addNewPage("page2", 1);
      expect(survey.pages[1].name).toBe("page2");
    });

    it("should remove pages", () => {
      survey.addNewPage("page1");
      const page = survey.addNewPage("page2");
      // API: survey.removePage(page) — survey.ts L6363
      survey.removePage(page);
      expect(survey.pages).toHaveLength(1);
    });
  });

  describe("add_question / remove_question", () => {
    it("should add a question to a page", () => {
      const page = survey.addNewPage("page1");
      // API: container.addNewQuestion(type, name, index) — panel.ts L1988
      const q = page.addNewQuestion("text", "q1");
      expect(q).toBeDefined();
      expect(q.name).toBe("q1");
      expect(q.getType()).toBe("text");
      expect(page.questions).toHaveLength(1);
    });

    it("should add different question types", () => {
      const page = survey.addNewPage("page1");
      const types = ["text", "dropdown", "checkbox", "radiogroup", "rating",
                      "comment", "boolean", "matrix", "ranking"];
      for (const type of types) {
        const q = page.addNewQuestion(type, `q_${type}`);
        expect(q.getType()).toBe(type);
      }
      expect(page.questions).toHaveLength(types.length);
    });

    it("should remove a question", () => {
      const page = survey.addNewPage("page1");
      const q = page.addNewQuestion("text", "q1");
      // API: container.removeElement(element) — panel.ts L2023
      page.removeElement(q);
      expect(page.questions).toHaveLength(0);
    });
  });

  describe("add_panel", () => {
    it("should add a panel to a page", () => {
      const page = survey.addNewPage("page1");
      // API: container.addNewPanel(name) — panel.ts L2005
      const panel = page.addNewPanel("panel1");
      expect(panel).toBeDefined();
      expect(panel.name).toBe("panel1");
    });

    it("should add questions inside a panel", () => {
      const page = survey.addNewPage("page1");
      const panel = page.addNewPanel("panel1");
      const q = panel.addNewQuestion("text", "q1");
      expect(q.parent).toBe(panel);
    });
  });
});
```

### File: `tests/unit/tools/simulation.test.ts` (example)

```typescript
// tests/unit/tools/simulation.test.ts
import { describe, it, expect, beforeEach } from "vitest";
import { SurveyModel } from "survey-core";
import { resetManager } from "../../helpers/test-utils.js";

describe("Simulation Tools", () => {
  let survey: SurveyModel;

  beforeEach(() => {
    resetManager();
    survey = new SurveyModel({
      pages: [
        { name: "p1", elements: [{ type: "text", name: "name" }] },
        { name: "p2", elements: [{ type: "rating", name: "score" }] },
      ],
    });
  });

  describe("set_value / get_value", () => {
    it("should set and get values", () => {
      // API: survey.setValue(name, value) — survey.ts L7215
      survey.setValue("name", "Jane");
      // API: survey.getValue(name) — survey.ts L7197
      expect(survey.getValue("name")).toBe("Jane");
    });
  });

  describe("navigate_page", () => {
    it("should navigate forward", () => {
      expect(survey.currentPageNo).toBe(0);
      // API: survey.nextPage() — survey.ts L4471
      survey.nextPage();
      expect(survey.currentPageNo).toBe(1);
    });

    it("should navigate backward", () => {
      survey.nextPage();
      // API: survey.prevPage() — survey.ts L4742
      survey.prevPage();
      expect(survey.currentPageNo).toBe(0);
    });
  });

  describe("complete_survey", () => {
    it("should complete the survey", () => {
      survey.setValue("name", "Test");
      survey.setValue("score", 5);
      // API: survey.doComplete() — survey.ts L5337
      survey.doComplete();
      expect(survey.state).toBe("completed");
    });
  });

  describe("reset_survey", () => {
    it("should clear data and reset", () => {
      survey.setValue("name", "Test");
      // API: survey.clear(clearData, goToFirst) — survey.ts L4194
      survey.clear(true, true);
      expect(survey.data).toEqual({});
      expect(survey.currentPageNo).toBe(0);
    });
  });
});
```

### Additional Category Test Files (create similarly)

Each follows the same pattern. Key APIs tested per category:

| Category | File | Key APIs to Test |
|---|---|---|
| Question Config | `question-config.test.ts` | `Serializer.getProperties()`, `question.choices`, `question[prop] = value` |
| Logic | `logic.test.ts` | `element.visibleIf`, `survey.triggers`, `survey.calculatedValues`, `survey.runExpression()` |
| Validation | `validation.test.ts` | `question.validators`, `survey.validate()`, `survey.checkErrorsMode` |
| Localization | `localization.test.ts` | `survey.locale`, `locString.setLocaleText()`, `surveyLocalization` |
| Theming | `theming.test.ts` | `survey.applyTheme()` |
| Extensibility | `extensibility.test.ts` | `ComponentCollection.Instance.add()`, `Serializer.addProperty()`, `FunctionFactory.Instance.register()` |

---

## Step 5.5 — Integration Tests

### File: `tests/integration/full-workflow.test.ts`

### Evidence
- `10-MCP-IMPLEMENTATION-GUIDE.md` Section 7 — Integration Tests

```typescript
// tests/integration/full-workflow.test.ts
import { describe, it, expect, beforeEach } from "vitest";
import { SurveyModel } from "survey-core";
import { resetManager } from "../helpers/test-utils.js";

describe("Full Survey Workflow", () => {
  beforeEach(() => {
    resetManager();
  });

  it("should build a complete customer feedback form end-to-end", () => {
    // Step 1: Create empty survey
    const survey = new SurveyModel();
    survey.title = "Customer Feedback";
    survey.description = "Help us improve our service";

    // Step 2: Add pages
    const infoPage = survey.addNewPage("info");           // L6346
    infoPage.title = "Your Information";

    const feedbackPage = survey.addNewPage("feedback");
    feedbackPage.title = "Your Feedback";

    // Step 3: Add questions
    const nameQ = infoPage.addNewQuestion("text", "name");     // panel.ts L1988
    nameQ.title = "Full Name";
    nameQ.isRequired = true;

    const emailQ = infoPage.addNewQuestion("text", "email");
    emailQ.title = "Email Address";
    emailQ.inputType = "email";

    const ratingQ = feedbackPage.addNewQuestion("rating", "satisfaction");
    ratingQ.title = "Overall Satisfaction";

    const commentsQ = feedbackPage.addNewQuestion("comment", "comments");
    commentsQ.title = "Additional Comments";
    commentsQ.visibleIf = "{satisfaction} <= 3";

    // Step 4: Verify structure
    expect(survey.pages).toHaveLength(2);
    expect(survey.getAllQuestions()).toHaveLength(4);

    // Step 5: Simulate — satisfied user (rating > 3)
    survey.setValue("name", "Jane Doe");
    survey.setValue("email", "jane@example.com");
    survey.nextPage();
    survey.setValue("satisfaction", 5);

    // Comments should be hidden when rating > 3
    expect(commentsQ.isVisible).toBe(false);

    // Step 6: Complete
    survey.doComplete();
    expect(survey.state).toBe("completed");
    expect(survey.data.name).toBe("Jane Doe");
    expect(survey.data.satisfaction).toBe(5);
  });

  it("should build a multi-language survey", () => {
    const survey = new SurveyModel({
      title: "Product Survey",
      pages: [{
        name: "p1",
        elements: [{ type: "text", name: "product", title: "Product Name" }],
      }],
    });

    // Add French translation
    const question = survey.getQuestionByName("product");
    question.locTitle.setLocaleText("fr", "Nom du produit");

    // Switch locale
    survey.locale = "fr";
    expect(question.title).toBe("Nom du produit");

    // Switch back
    survey.locale = "en";
    expect(question.title).toBe("Product Name");
  });

  it("should handle triggers and calculated values", () => {
    const survey = new SurveyModel({
      pages: [{
        name: "p1",
        elements: [
          { type: "text", name: "price", inputType: "number" },
          { type: "text", name: "quantity", inputType: "number" },
          { type: "expression", name: "total", expression: "{price} * {quantity}" },
        ],
      }],
    });

    survey.setValue("price", 10);
    survey.setValue("quantity", 3);

    // Expression question should calculate automatically
    const total = survey.getValue("total");
    expect(total).toBe(30);
  });
});
```

### File: `tests/integration/persistence.test.ts`

```typescript
// tests/integration/persistence.test.ts
import { describe, it, expect, beforeEach, afterEach } from "vitest";
import Database from "better-sqlite3";
import { SQLiteSurveyRepository } from "../../src/repository.js";
import { SurveyManager } from "../../src/survey-manager.js";
import { SurveyModel } from "survey-core";

describe("Persistence Integration", () => {
  let db: Database.Database;
  let repo: SQLiteSurveyRepository;

  beforeEach(() => {
    SurveyManager.resetInstance();
    db = new Database(":memory:");
    db.pragma("foreign_keys = ON");
    db.exec(`
      CREATE TABLE surveys (id TEXT PRIMARY KEY, title TEXT DEFAULT '',
        json TEXT NOT NULL, created_at TEXT DEFAULT (datetime('now')),
        updated_at TEXT DEFAULT (datetime('now')));
      CREATE TABLE survey_versions (id INTEGER PRIMARY KEY AUTOINCREMENT,
        survey_id TEXT NOT NULL REFERENCES surveys(id) ON DELETE CASCADE,
        version INTEGER NOT NULL, json TEXT NOT NULL,
        created_at TEXT DEFAULT (datetime('now')));
      CREATE TABLE extensions (id INTEGER PRIMARY KEY AUTOINCREMENT,
        type TEXT NOT NULL, name TEXT NOT NULL, json TEXT NOT NULL,
        UNIQUE(type, name));
      CREATE INDEX idx_versions_survey ON survey_versions(survey_id, version);
    `);
    repo = new SQLiteSurveyRepository(db);
  });

  afterEach(() => {
    SurveyManager.resetInstance();
    db.close();
  });

  it("should survive create → persist → hydrate cycle", () => {
    const manager = SurveyManager.getInstance();
    manager.setRepository(repo);

    // Create and modify
    const { id, survey } = manager.create("test-1", {
      title: "Persist Test",
      pages: [{ name: "p1", elements: [{ type: "text", name: "q1" }] }],
    });

    survey.addNewPage("p2");
    survey.getPageByName("p2").addNewQuestion("rating", "r1");
    manager.persist(id);

    // Verify DB has updated data
    const dbJson = repo.get(id) as any;
    expect(dbJson.pages).toHaveLength(2);

    // Evict from cache (simulate LRU eviction)
    SurveyManager.resetInstance();
    const manager2 = SurveyManager.getInstance();
    manager2.setRepository(repo);

    // Hydrate from DB
    const hydrated = manager2.get("test-1");
    expect(hydrated.pages).toHaveLength(2);
    expect(hydrated.getAllQuestions()).toHaveLength(2);
  });

  it("should maintain version history", () => {
    const manager = SurveyManager.getInstance();
    manager.setRepository(repo);

    const { id, survey } = manager.create("versioned", { title: "V1" });
    manager.persist(id);
    repo.saveVersion(id, 1, survey.toJSON());

    survey.title = "V2";
    survey.addNewPage("p1");
    manager.persist(id);
    repo.saveVersion(id, 2, survey.toJSON());

    // Verify versions
    expect(repo.getLatestVersionNumber(id)).toBe(2);
    const v1 = repo.getVersion(id, 1) as any;
    expect(v1.title).toBe("V1");
    const v2 = repo.getVersion(id, 2) as any;
    expect(v2.title).toBe("V2");
  });
});
```

---

## Step 5.6 — MCP Protocol Tests

### File: `tests/integration/mcp-protocol.test.ts`

Tests the MCP server end-to-end over stdio transport using the official SDK client.

```typescript
// tests/integration/mcp-protocol.test.ts
import { describe, it, expect, beforeAll, afterAll } from "vitest";
import { Client } from "@modelcontextprotocol/sdk/client/index.js";
import { StdioClientTransport } from "@modelcontextprotocol/sdk/client/stdio.js";

describe("MCP Protocol Integration", () => {
  let client: Client;
  let transport: StdioClientTransport;

  beforeAll(async () => {
    // Start the server as a child process
    transport = new StdioClientTransport({
      command: "npx",
      args: ["tsx", "src/index.ts"],
      env: {
        ...process.env,
        SURVEYJS_MCP_TRANSPORT: "stdio",
      },
    });

    client = new Client({ name: "test-client", version: "1.0.0" });
    await client.connect(transport);
  });

  afterAll(async () => {
    await client.close();
  });

  it("should list all 60 tools", async () => {
    const result = await client.listTools();
    expect(result.tools.length).toBe(60);
  });

  it("should create a survey via tool call", async () => {
    const result = await client.callTool({
      name: "create_survey",
      arguments: { title: "MCP Test Survey" },
    });

    expect(result.isError).toBeFalsy();
    const content = JSON.parse((result.content as any)[0].text);
    expect(content.surveyId).toBeDefined();
    expect(content.title).toBe("MCP Test Survey");
  });

  it("should add a page and question", async () => {
    const pageResult = await client.callTool({
      name: "add_page",
      arguments: { name: "page1", title: "First Page" },
    });
    expect(pageResult.isError).toBeFalsy();

    const questionResult = await client.callTool({
      name: "add_question",
      arguments: {
        pageName: "page1",
        type: "text",
        name: "q1",
        title: "Your Name?",
      },
    });
    expect(questionResult.isError).toBeFalsy();
  });

  it("should export survey JSON", async () => {
    const result = await client.callTool({
      name: "export_survey_json",
      arguments: {},
    });
    expect(result.isError).toBeFalsy();
    const content = JSON.parse((result.content as any)[0].text);
    expect(content.json).toBeDefined();
    expect(content.json.pages).toBeDefined();
  });

  it("should handle errors gracefully", async () => {
    const result = await client.callTool({
      name: "get_question",
      arguments: { questionName: "nonexistent_question" },
    });
    expect(result.isError).toBe(true);
  });
});
```

---

## Step 5.7 — Coverage & CI Configuration

### Running Tests

```bash
# Run all tests
npm test

# Run with coverage
npm run test:coverage

# Run unit tests only
npm run test:unit

# Run integration tests only
npm run test:integration

# Watch mode during development
npm run test:watch
```

### Coverage Thresholds

| Metric | Target | Rationale |
|--------|--------|-----------|
| Lines | ≥80% | Industry standard for library code |
| Functions | ≥80% | All public APIs tested |
| Branches | ≥75% | Error paths are critical |
| Statements | ≥80% | Consistent with lines |

### CI Configuration (GitHub Actions)

```yaml
# .github/workflows/test.yml
name: Test
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node-version: [20, 22]

    steps:
      - uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}

      - name: Install dependencies
        run: npm ci

      - name: Build
        run: npm run build

      - name: Run tests with coverage
        run: npm run test:coverage

      - name: Upload coverage
        if: matrix.node-version == 22
        uses: actions/upload-artifact@v4
        with:
          name: coverage-report
          path: coverage/
```

---

## Step 5.8 — MCP Client Configurations

### How MCP clients connect to the server, verified against `10-MCP-IMPLEMENTATION-GUIDE.md` Section 8.

### Claude Desktop (stdio)

```json
// ~/.config/claude-desktop/config.json (Linux)
// ~/Library/Application Support/Claude/claude_desktop_config.json (macOS)
{
  "mcpServers": {
    "surveyjs": {
      "command": "node",
      "args": ["/absolute/path/to/survey-mcp-server/dist/index.js"],
      "env": {
        "SURVEYJS_MCP_TRANSPORT": "stdio"
      }
    }
  }
}
```

### VS Code / GitHub Copilot (stdio)

```json
// .vscode/mcp.json
{
  "servers": {
    "surveyjs": {
      "type": "stdio",
      "command": "node",
      "args": ["${workspaceFolder}/survey-mcp-server/dist/index.js"],
      "env": {
        "SURVEYJS_MCP_TRANSPORT": "stdio"
      }
    }
  }
}
```

### Cursor (stdio)

```json
// .cursor/mcp.json
{
  "mcpServers": {
    "surveyjs": {
      "command": "node",
      "args": ["/absolute/path/to/survey-mcp-server/dist/index.js"],
      "env": {
        "SURVEYJS_MCP_TRANSPORT": "stdio"
      }
    }
  }
}
```

### Streamable HTTP (SSE) — Any Client

For clients that support HTTP transport:

```json
{
  "mcpServers": {
    "surveyjs": {
      "url": "http://localhost:3100/mcp",
      "transport": "streamable-http"
    }
  }
}
```

Start the server first:
```bash
# Start in HTTP mode
SURVEYJS_MCP_TRANSPORT=http node dist/index.js
```

### Development Mode (using tsx)

During development, use `tsx` for TypeScript execution without compilation:

```json
{
  "mcpServers": {
    "surveyjs": {
      "command": "npx",
      "args": ["tsx", "/path/to/survey-mcp-server/src/index.ts"],
      "env": {
        "SURVEYJS_MCP_TRANSPORT": "stdio"
      }
    }
  }
}
```

---

## Step 5.9 — Deployment Modes

### Evidence
- `ARCHITECTURE.md` Sections 10–11 — Deployment Architecture & Scaling Strategy

### Mode 1: Local Development (Default)

```bash
# Build
npm run build

# Start (stdio mode — for MCP client integration)
SURVEYJS_MCP_TRANSPORT=stdio node dist/index.js

# Start (HTTP mode — for browser testing + preview)
node dist/index.js
# MCP endpoint:  http://127.0.0.1:3100/mcp
# Preview:       http://127.0.0.1:9876
```

| Setting | Value |
|---------|-------|
| Transport | stdio or HTTP |
| Bind | 127.0.0.1 (localhost only) |
| Database | ~/.surveyjs-mcp/surveys.db |
| Auth | None |
| Preview | Embedded, port 9876 |

### Mode 2: Team Server (Remote)

```bash
# Environment
export SURVEYJS_MCP_HOST=0.0.0.0
export SURVEYJS_MCP_PORT=3100
export SURVEYJS_MCP_AUTH_TOKEN="your-secret-token"
export SURVEYJS_MCP_DB_PATH=/data/surveyjs/surveys.db

# Start
node dist/index.js
```

| Setting | Value |
|---------|-------|
| Transport | HTTP (Streamable HTTP) |
| Bind | 0.0.0.0 (all interfaces) |
| TLS | Terminated at reverse proxy |
| Database | Server-local SQLite path |
| Auth | Bearer token |
| Preview | Accessible via network |

### Reverse Proxy (Nginx)

```nginx
# /etc/nginx/sites-available/surveyjs-mcp
server {
    listen 443 ssl http2;
    server_name mcp.yourdomain.com;

    ssl_certificate     /etc/ssl/certs/mcp.crt;
    ssl_certificate_key /etc/ssl/private/mcp.key;

    # MCP endpoint
    location /mcp {
        proxy_pass http://127.0.0.1:3100;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header Connection '';
        proxy_buffering off;
        proxy_cache off;
        # SSE requires no buffering
        chunked_transfer_encoding on;
    }

    # Preview
    location / {
        proxy_pass http://127.0.0.1:9876;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
    }
}
```

### Mode 3: Multi-Instance (Future)

**Not in scope for initial implementation.** Documented for future scaling:

| Setting | Change from Mode 2 |
|---------|-------------------|
| Database | PostgreSQL (shared, replaces SQLite) |
| Sessions | Redis-backed session store |
| Load Balancer | Sticky sessions by Mcp-Session-Id |
| Preview | Separate service |
| Auth | OAuth 2.0 / SSO |

Migration path: Swap `SQLiteSurveyRepository` for `PostgresSurveyRepository` (same interface).

---

## Step 5.10 — Phase 5 Verification

### Phase 5 Verification Checklist

| # | Check | Command | Expected |
|---|-------|---------|----------|
| 1 | Tests pass | `npm test` | All tests green |
| 2 | Coverage meets thresholds | `npm run test:coverage` | ≥80% lines/functions |
| 3 | TypeScript compiles | `npx tsc --noEmit` | Zero errors |
| 4 | Build succeeds | `npm run build` | `dist/` populated |
| 5 | stdio mode works | Start with stdio, send initialize | Response received |
| 6 | HTTP mode works | `curl http://localhost:3100/mcp` (POST) | MCP response |
| 7 | Preview serves | `curl http://localhost:9876` | HTML page |
| 8 | Claude Desktop config | Add config, restart Claude | Tools show in Claude |
| 9 | VS Code config | Add .vscode/mcp.json | Tools in Copilot |
| 10 | Full workflow | Create → add → simulate → complete via MCP | JSON export correct |
| 11 | Persistence | Create, restart server, list | Survey persists |
| 12 | Preview updates | Modify survey, check browser | Live update renders |

### Smoke Test Script

```bash
#!/bin/bash
# smoke-test.sh — Run after deployment

set -e

echo "1. Building..."
npm run build

echo "2. Running unit tests..."
npm test

echo "3. Checking coverage..."
npm run test:coverage

echo "4. Starting in HTTP mode (background)..."
node dist/index.js &
SERVER_PID=$!
sleep 2

echo "5. Health check..."
curl -sf http://localhost:3100/mcp -X DELETE || true

echo "6. Preview health..."
curl -sf http://localhost:9876/health | jq .

echo "7. MCP initialize..."
RESPONSE=$(curl -sf -X POST http://localhost:3100/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"smoke-test","version":"1.0.0"}}}')
echo "$RESPONSE" | head -5

echo "8. Cleanup..."
kill $SERVER_PID 2>/dev/null || true

echo "✅ Smoke test passed!"
```

---

**✅ Phase 5 Complete → Proceed to [PROGRESS-TRACKER.md](PROGRESS-TRACKER.md)**
