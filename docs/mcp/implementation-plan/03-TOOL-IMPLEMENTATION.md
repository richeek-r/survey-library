# Phase 3: Tool Implementation

**Phase:** 3 of 6  
**Estimated Duration:** 8–10 days  
**Prerequisites:** Phase 2 complete (SurveyManager, server, transport working)  
**Outcome:** All 60 MCP tools implemented and callable via MCP protocol

---

## Table of Contents

1. [Tool Implementation Pattern](#tool-implementation-pattern)
2. [Step 3.1 — Survey Lifecycle Tools (8)](#step-31--survey-lifecycle-tools-8)
3. [Step 3.2 — Structure Management Tools (12)](#step-32--structure-management-tools-12)
4. [Step 3.3 — Question Configuration Tools (8)](#step-33--question-configuration-tools-8)
5. [Step 3.4 — Conditional Logic Tools (8)](#step-34--conditional-logic-tools-8)
6. [Step 3.5 — Validation Tools (5)](#step-35--validation-tools-5)
7. [Step 3.6 — Localization Tools (5)](#step-36--localization-tools-5)
8. [Step 3.7 — Theming Tools (3)](#step-37--theming-tools-3)
9. [Step 3.8 — Simulation Tools (7)](#step-38--simulation-tools-7)
10. [Step 3.9 — Extensibility Tools (4)](#step-39--extensibility-tools-4)
11. [Step 3.10 — Phase 3 Verification](#step-310--phase-3-verification)

---

## Tool Implementation Pattern

Every tool follows this consistent pattern. Understand this before implementing any tool.

### Pattern Template

```typescript
server.tool(
  "tool_name",                                    // 1. Tool name (snake_case)
  "Description of what the tool does",            // 2. Description for AI
  {                                                // 3. Input schema (Zod)
    param1: z.string().describe("Description"),
    param2: z.number().optional().describe("Optional param"),
  },
  async (args) => {                                // 4. Handler function
    try {
      const manager = SurveyManager.getInstance();
      const survey = manager.get(args.surveyId);   // Get survey (or active)
      
      // Execute SurveyJS API call
      const result = survey.someMethod(args.param1);
      
      return formatToolResult({                    // 5. Return structured result
        success: true,
        data: result,
      });
    } catch (error) {
      return formatError(error);                   // 6. Return error
    }
  }
);
```

### Standard Imports for Every Tool File

```typescript
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { z } from "zod";
import { SurveyManager } from "../survey-manager.js";
import { formatToolResult, formatError } from "../utils/error-formatter.js";
```

### Evidence
From `docs/mcp/10-MCP-IMPLEMENTATION-GUIDE.md`, Section 5 — Tool Handler Pattern

---

## Step 3.1 — Survey Lifecycle Tools (8)

### File: `src/tools/survey-lifecycle.ts`
### Reference: `docs/mcp/01-MCP-TOOLS-SURVEY-LIFECYCLE.md`

### Tools to Implement

| # | Tool Name | SurveyJS API | Source Line |
|---|-----------|-------------|-------------|
| 1 | `create_survey` | `new SurveyModel(json)` | survey.ts constructor |
| 2 | `load_survey_json` | `survey.fromJSON(json)` | survey.ts L6998 |
| 3 | `export_survey_json` | `survey.toJSON()` | survey.ts L7021 |
| 4 | `get_survey_info` | `survey.getAllQuestions()`, `survey.pages` | survey.ts L6487 |
| 5 | `list_surveys` | `SurveyManager.list()` | — |
| 6 | `delete_survey` | `survey.dispose()` | base.ts |
| 7 | `clone_survey` | `survey.toJSON()` + `new SurveyModel()` | survey.ts L7021 |
| 8 | `set_active_survey` | `SurveyManager.setActive(id)` | — |

### Implementation Code

```typescript
// src/tools/survey-lifecycle.ts
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { z } from "zod";
import { SurveyManager } from "../survey-manager.js";
import { formatToolResult, formatError } from "../utils/error-formatter.js";

export function registerLifecycleTools(server: McpServer) {

  // ─── 1. create_survey ────────────────────────────────────────
  server.tool(
    "create_survey",
    "Create a new empty survey or from a JSON definition. Returns the survey ID and summary.",
    {
      surveyId: z.string().optional().describe("Custom survey ID (auto-generated if omitted)"),
      json: z.any().optional().describe("SurveyJS JSON definition to load"),
      title: z.string().optional().describe("Survey title (used when json is not provided)"),
      description: z.string().optional().describe("Survey description"),
    },
    async (args) => {
      try {
        const manager = SurveyManager.getInstance();
        const { id, survey } = manager.create(args.surveyId, args.json);

        if (args.title && !args.json) survey.title = args.title;
        if (args.description && !args.json) survey.description = args.description;

        return formatToolResult({
          surveyId: id,
          title: survey.title || "(untitled)",
          description: survey.description || "",
          pageCount: survey.pages.length,
          questionCount: survey.getAllQuestions().length,
          state: survey.state,
          isActive: manager.getActiveSurveyId() === id,
        });
      } catch (error) {
        return formatError(error);
      }
    }
  );

  // ─── 2. load_survey_json ─────────────────────────────────────
  server.tool(
    "load_survey_json",
    "Load/replace a survey definition from JSON. Replaces the entire current definition.",
    {
      surveyId: z.string().optional().describe("Target survey ID (uses active if omitted)"),
      json: z.any().describe("Complete SurveyJS JSON definition"),
    },
    async (args) => {
      try {
        const manager = SurveyManager.getInstance();
        const survey = manager.get(args.surveyId);
        // API: survey.fromJSON(json) — survey.ts line 6998
        survey.fromJSON(args.json);
        return formatToolResult({
          surveyId: args.surveyId || manager.getActiveSurveyId(),
          title: survey.title || "(untitled)",
          pageCount: survey.pages.length,
          questionCount: survey.getAllQuestions().length,
        });
      } catch (error) {
        return formatError(error);
      }
    }
  );

  // ─── 3. export_survey_json ───────────────────────────────────
  server.tool(
    "export_survey_json",
    "Export the survey as a JSON definition.",
    {
      surveyId: z.string().optional().describe("Target survey ID (uses active if omitted)"),
    },
    async (args) => {
      try {
        const manager = SurveyManager.getInstance();
        const survey = manager.get(args.surveyId);
        // API: survey.toJSON() — survey.ts line 7021
        const json = survey.toJSON();
        return formatToolResult({
          surveyId: args.surveyId || manager.getActiveSurveyId(),
          json,
        });
      } catch (error) {
        return formatError(error);
      }
    }
  );

  // ─── 4. get_survey_info ──────────────────────────────────────
  server.tool(
    "get_survey_info",
    "Get survey metadata: title, pages, question count, state, configuration.",
    {
      surveyId: z.string().optional().describe("Target survey ID (uses active if omitted)"),
      includeQuestionList: z.boolean().optional().default(true)
        .describe("Include list of all questions"),
    },
    async (args) => {
      try {
        const manager = SurveyManager.getInstance();
        const survey = manager.get(args.surveyId);
        const allQuestions = survey.getAllQuestions();

        const info: Record<string, unknown> = {
          surveyId: args.surveyId || manager.getActiveSurveyId(),
          title: survey.title,
          description: survey.description,
          locale: survey.locale,
          state: survey.state,
          pageCount: survey.pages.length,
          questionCount: allQuestions.length,
          requiredQuestionCount: allQuestions.filter(q => q.isRequired).length,
          triggerCount: survey.triggers?.length || 0,
          calculatedValueCount: survey.calculatedValues?.length || 0,
          pages: survey.pages.map((p, i) => ({
            name: p.name,
            title: p.title,
            index: i,
            questionCount: p.questions.length,
          })),
        };

        if (args.includeQuestionList) {
          info.questions = allQuestions.map(q => ({
            name: q.name,
            type: q.getType(),
            title: q.title,
            isRequired: q.isRequired,
            page: q.page?.name,
          }));
        }

        return formatToolResult(info);
      } catch (error) {
        return formatError(error);
      }
    }
  );

  // ─── 5. list_surveys ────────────────────────────────────────
  server.tool(
    "list_surveys",
    "List all survey instances currently managed by the server.",
    {},
    async () => {
      try {
        const manager = SurveyManager.getInstance();
        return formatToolResult({ surveys: manager.list() });
      } catch (error) {
        return formatError(error);
      }
    }
  );

  // ─── 6. delete_survey ───────────────────────────────────────
  server.tool(
    "delete_survey",
    "Delete a survey instance and free its resources.",
    {
      surveyId: z.string().describe("ID of the survey to delete"),
    },
    async (args) => {
      try {
        const manager = SurveyManager.getInstance();
        manager.delete(args.surveyId);
        return formatToolResult({
          deleted: true,
          surveyId: args.surveyId,
          remainingCount: manager.count,
        });
      } catch (error) {
        return formatError(error);
      }
    }
  );

  // ─── 7. clone_survey ────────────────────────────────────────
  server.tool(
    "clone_survey",
    "Create a deep copy of an existing survey with a new ID.",
    {
      sourceSurveyId: z.string().describe("ID of the survey to clone"),
      newSurveyId: z.string().optional().describe("ID for the cloned survey"),
    },
    async (args) => {
      try {
        const manager = SurveyManager.getInstance();
        const { id, survey } = manager.clone(args.sourceSurveyId, args.newSurveyId);
        return formatToolResult({
          clonedSurveyId: id,
          sourceSurveyId: args.sourceSurveyId,
          title: survey.title || "(untitled)",
          pageCount: survey.pages.length,
          questionCount: survey.getAllQuestions().length,
        });
      } catch (error) {
        return formatError(error);
      }
    }
  );

  // ─── 8. set_active_survey ───────────────────────────────────
  server.tool(
    "set_active_survey",
    "Set the active survey. Subsequent tools will operate on this survey when surveyId is omitted.",
    {
      surveyId: z.string().describe("ID of the survey to make active"),
    },
    async (args) => {
      try {
        const manager = SurveyManager.getInstance();
        manager.setActive(args.surveyId);
        return formatToolResult({
          activeSurveyId: args.surveyId,
          message: `Survey '${args.surveyId}' is now active`,
        });
      } catch (error) {
        return formatError(error);
      }
    }
  );
}
```

### Verification
```bash
# Compile check
npx tsc --noEmit

# Smoke test: start server, create a survey via MCP
echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"test","version":"1.0.0"}}}
{"jsonrpc":"2.0","method":"notifications/initialized"}
{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"create_survey","arguments":{"title":"Test Survey"}}}' | npx tsx src/index.ts 2>/dev/null | jq .
```

---

## Step 3.2 — Structure Management Tools (12)

### File: `src/tools/structure.ts`
### Reference: `docs/mcp/02-MCP-TOOLS-STRUCTURE.md`

### Tools to Implement

| # | Tool Name | SurveyJS API | Source |
|---|-----------|-------------|--------|
| 1 | `add_page` | `survey.addNewPage(name, index)` | survey.ts L6346 |
| 2 | `remove_page` | `survey.removePage(page)` | survey.ts L6363 |
| 3 | `get_page` | `survey.getPageByName(name)` | survey.ts L6463 |
| 4 | `set_page_property` | `page[prop] = value` | base.ts |
| 5 | `reorder_pages` | JSON round-trip reorder | — |
| 6 | `add_panel` | `container.addNewPanel(name)` | panel.ts L2005 |
| 7 | `remove_panel` | `parent.removeElement(panel)` | panel.ts L2023 |
| 8 | `set_panel_property` | `panel[prop] = value` | base.ts |
| 9 | `add_question` | `container.addNewQuestion(type, name, index)` | panel.ts L1988 |
| 10 | `remove_question` | `parent.removeElement(question)` | panel.ts L2023 |
| 11 | `move_question` | Remove + add at target | — |
| 12 | `get_question` | `survey.getQuestionByName(name)` | survey.ts L6378 |

### Implementation Approach

Each tool follows the pattern from Step 3.1. Key implementation details:

**`add_question`** — The most complex structure tool. Must:
1. Find the target container (page or panel)
2. Call `container.addNewQuestion(type, name, index)` (panel.ts L1988)
3. Set title and additional properties
4. Handle nested properties (choices, validators) via `setPropertyValue` or JSON assignment

```typescript
// Key implementation for add_question
server.tool(
  "add_question",
  "Add a question to a page or panel. Supports all 20+ question types.",
  {
    surveyId: z.string().optional(),
    pageName: z.string().optional().describe("Target page name"),
    panelName: z.string().optional().describe("Target panel name (for nesting)"),
    type: z.string().describe("Question type: text, dropdown, checkbox, radiogroup, rating, comment, boolean, matrix, matrixdropdown, matrixdynamic, ranking, tagbox, imagepicker, file, signaturepad, html, image, multipletext, paneldynamic, expression, slider"),
    name: z.string().describe("Question name (unique within survey)"),
    title: z.string().optional().describe("Question title"),
    index: z.number().optional().describe("Position (-1 = end)"),
    properties: z.record(z.any()).optional().describe("Additional properties to set"),
  },
  async (args) => {
    try {
      const manager = SurveyManager.getInstance();
      const survey = manager.get(args.surveyId);

      // Find container
      let container: any;
      if (args.panelName) {
        const panels = survey.getAllPanels(); // survey.ts L6563
        container = panels.find((p: any) => p.name === args.panelName);
        if (!container) throw new Error(`Panel '${args.panelName}' not found`);
      } else {
        const pageName = args.pageName || survey.pages[0]?.name;
        if (!pageName) throw new Error("No page exists. Add a page first.");
        container = survey.getPageByName(pageName); // survey.ts L6463
        if (!container) throw new Error(`Page '${pageName}' not found`);
      }

      // Add question — panel.ts L1988
      const question = container.addNewQuestion(args.type, args.name, args.index);
      if (!question) throw new Error(`Failed to create question of type '${args.type}'`);

      if (args.title) question.title = args.title;

      // Set additional properties
      if (args.properties) {
        for (const [key, value] of Object.entries(args.properties)) {
          question.setPropertyValue(key, value);
        }
      }

      return formatToolResult({
        success: true,
        question: {
          name: question.name,
          type: question.getType(),
          title: question.title,
          page: question.page?.name,
        },
      });
    } catch (error) {
      return formatError(error);
    }
  }
);
```

**`move_question`** — No direct API. Uses serialize → remove → add approach:

```typescript
// Key implementation for move_question
const question = survey.getQuestionByName(args.questionName); // L6378
const json = question.toJSON();
const questionType = question.getType();
question.parent.removeElement(question); // panel.ts L2023

const targetPage = survey.getPageByName(args.targetPageName);
let container = targetPage;
if (args.targetPanelName) {
  container = survey.getAllPanels().find((p: any) => p.name === args.targetPanelName);
}
const newQuestion = container.addNewQuestion(questionType, json.name, args.index);
newQuestion.fromJSON(json);
```

**`reorder_pages`** — No direct API. Uses JSON round-trip:

```typescript
// Key implementation for reorder_pages
const json = survey.toJSON();
const orderedPages = args.pageNames.map((name: string) => {
  const page = json.pages.find((p: any) => p.name === name);
  if (!page) throw new Error(`Page '${name}' not found`);
  return page;
});
json.pages = orderedPages;
survey.fromJSON(json);
```

### Verification
```bash
npx tsc --noEmit
# Test: create survey → add page → add question → verify structure
```

---

## Step 3.3 — Question Configuration Tools (8)

### File: `src/tools/question-config.ts`
### Reference: `docs/mcp/03-MCP-TOOLS-QUESTIONS.md`

### Tools to Implement

| # | Tool Name | SurveyJS API | Source |
|---|-----------|-------------|--------|
| 1 | `set_question_property` | `question[prop] = value` | base.ts |
| 2 | `get_question_properties` | `Serializer.getProperties(type)` | jsonobject.ts L1202 |
| 3 | `set_question_choices` | `question.choices = [...]` | question_baseselect.ts |
| 4 | `add_choice` | `question.choices.push(item)` | itemvalue.ts |
| 5 | `remove_choice` | `question.choices.splice(idx, 1)` | — |
| 6 | `set_matrix_columns` | `matrixQ.columns = [...]` | question_matrixdropdownbase.ts |
| 7 | `set_matrix_rows` | `matrixQ.rows = [...]` | question_matrix.ts |
| 8 | `configure_dynamic_panel` | JSON update on paneldynamic | question_paneldynamic.ts |

### Key Implementation: `set_question_property`

```typescript
server.tool(
  "set_question_property",
  "Set any property on an existing question. Validates property exists for the question type.",
  {
    surveyId: z.string().optional(),
    questionName: z.string().describe("Target question name"),
    property: z.string().describe("Property name to set"),
    value: z.any().describe("Value to set"),
  },
  async (args) => {
    try {
      const manager = SurveyManager.getInstance();
      const survey = manager.get(args.surveyId);
      const question = survey.getQuestionByName(args.questionName); // L6378
      if (!question) throw new Error(`Question '${args.questionName}' not found`);

      // Validate property exists — jsonobject.ts L1202
      const questionType = question.getType();
      const { Serializer } = await import("survey-core");
      const properties = Serializer.getProperties(questionType);
      const propInfo = properties.find((p: any) => p.name === args.property);
      if (!propInfo) {
        throw new Error(
          `Property '${args.property}' not found on type '${questionType}'. ` +
          `Available: ${properties.map((p: any) => p.name).join(", ")}`
        );
      }

      question[args.property] = args.value;

      return formatToolResult({
        questionName: args.questionName,
        property: args.property,
        value: args.value,
        questionType,
      });
    } catch (error) {
      return formatError(error);
    }
  }
);
```

### Key Implementation: `get_question_properties`

```typescript
server.tool(
  "get_question_properties",
  "Get all available properties for a question type, including inherited properties.",
  {
    questionType: z.string().optional().describe("Question type (e.g., 'dropdown')"),
    questionName: z.string().optional().describe("Get properties for existing question"),
  },
  async (args) => {
    try {
      const { Serializer } = await import("survey-core");
      let type = args.questionType;

      if (args.questionName) {
        const manager = SurveyManager.getInstance();
        const survey = manager.get();
        const q = survey.getQuestionByName(args.questionName);
        if (!q) throw new Error(`Question '${args.questionName}' not found`);
        type = q.getType();
      }

      if (!type) throw new Error("Provide either questionType or questionName");

      // Serializer.getProperties — jsonobject.ts L1202
      const properties = Serializer.getProperties(type);
      return formatToolResult({
        questionType: type,
        propertyCount: properties.length,
        properties: properties.map((p: any) => ({
          name: p.name,
          type: p.type || "string",
          default: p.defaultValue,
          isRequired: p.isRequired || false,
          isLocalizable: p.isLocalizable || false,
          choices: p.choices || undefined,
          category: p.category || "general",
        })),
      });
    } catch (error) {
      return formatError(error);
    }
  }
);
```

### Verification
```bash
npx tsc --noEmit
```

---

## Step 3.4 — Conditional Logic Tools (8)

### File: `src/tools/logic.ts`
### Reference: `docs/mcp/04-MCP-TOOLS-LOGIC.md`

### Tools to Implement

| # | Tool Name | SurveyJS API | Source |
|---|-----------|-------------|--------|
| 1 | `set_condition` | `element.visibleIf = expr` | question.ts |
| 2 | `add_trigger` | `survey.triggers = [...]` | survey.ts L1526, trigger.ts |
| 3 | `remove_trigger` | `survey.triggers.splice()` | — |
| 4 | `list_triggers` | `survey.triggers` | survey.ts L1526 |
| 5 | `add_calculated_value` | `survey.calculatedValues = [...]` | survey.ts L1540, calculatedValue.ts L14 |
| 6 | `remove_calculated_value` | `survey.calculatedValues.filter()` | — |
| 7 | `evaluate_expression` | `survey.runExpression(expr)` | survey.ts L2622 |
| 8 | `get_expression_info` | `ExpressionExecutor` | conditions.ts L129 |

### Key Implementation: `set_condition`

```typescript
server.tool(
  "set_condition",
  "Set a conditional expression (visibleIf, enableIf, requiredIf) on a question, panel, or page.",
  {
    surveyId: z.string().optional(),
    elementName: z.string().describe("Name of question, panel, or page"),
    conditionType: z.enum(["visibleIf", "enableIf", "requiredIf"])
      .describe("Type of condition"),
    expression: z.string().describe("Condition expression. Empty string removes the condition."),
  },
  async (args) => {
    try {
      const manager = SurveyManager.getInstance();
      const survey = manager.get(args.surveyId);

      // Find element — could be question, page, or panel
      const element = survey.getQuestionByName(args.elementName)
        || survey.getPageByName(args.elementName)
        || (survey.getAllPanels() as any[]).find(p => p.name === args.elementName);

      if (!element) throw new Error(`Element '${args.elementName}' not found`);

      // Set condition property
      (element as any)[args.conditionType] = args.expression;

      return formatToolResult({
        elementName: args.elementName,
        conditionType: args.conditionType,
        expression: args.expression,
        elementType: element.getType ? element.getType() : "page",
      });
    } catch (error) {
      return formatError(error);
    }
  }
);
```

### Key Implementation: `add_trigger`

```typescript
server.tool(
  "add_trigger",
  "Add a trigger to the survey. Triggers fire when their expression evaluates to true.",
  {
    surveyId: z.string().optional(),
    triggerType: z.enum([
      "visibletrigger", "completetrigger", "setvaluetrigger",
      "skiptrigger", "runexpressiontrigger", "copyvaluetrigger"
    ]).describe("Type of trigger"),
    expression: z.string().describe("Condition expression"),
    properties: z.record(z.any()).optional().describe("Trigger-specific properties"),
  },
  async (args) => {
    try {
      const manager = SurveyManager.getInstance();
      const survey = manager.get(args.surveyId);
      const { Serializer } = await import("survey-core");

      // Create trigger — jsonobject.ts L1362
      const triggerJson = {
        type: args.triggerType,
        expression: args.expression,
        ...(args.properties || {}),
      };

      // Add to survey triggers — survey.ts L1526
      const triggers = survey.triggers.slice();
      const trigger = Serializer.createClass(args.triggerType, triggerJson);
      triggers.push(trigger);
      survey.triggers = triggers;

      return formatToolResult({
        success: true,
        triggerType: args.triggerType,
        expression: args.expression,
        totalTriggers: survey.triggers.length,
      });
    } catch (error) {
      return formatError(error);
    }
  }
);
```

### Key Implementation: `evaluate_expression`

```typescript
server.tool(
  "evaluate_expression",
  "Evaluate a SurveyJS expression against current survey data. Returns the result.",
  {
    surveyId: z.string().optional(),
    expression: z.string().describe("Expression to evaluate"),
  },
  async (args) => {
    try {
      const manager = SurveyManager.getInstance();
      const survey = manager.get(args.surveyId);

      // API: survey.runExpression(expr) — survey.ts L2622
      const result = survey.runExpression(args.expression);

      return formatToolResult({
        expression: args.expression,
        result,
        resultType: typeof result,
      });
    } catch (error) {
      return formatError(error);
    }
  }
);
```

### Verification
```bash
npx tsc --noEmit
```

---

## Step 3.5 — Validation Tools (5)

### File: `src/tools/validation.ts`
### Reference: `docs/mcp/05-MCP-TOOLS-VALIDATION.md`

### Tools to Implement

| # | Tool Name | SurveyJS API | Source |
|---|-----------|-------------|--------|
| 1 | `add_validator` | `question.validators.push(v)` | question.ts L2748, validator.ts |
| 2 | `remove_validator` | `question.validators.splice()` | — |
| 3 | `list_validators` | `question.validators` | question.ts L2748 |
| 4 | `set_validation_mode` | `survey.checkErrorsMode = mode` | survey.ts L2026 |
| 5 | `validate_survey` | `survey.validate()` | survey.ts L4609 |

### Key Implementation: `add_validator`

```typescript
server.tool(
  "add_validator",
  "Add a validator to a question. Supports: numericvalidator, textvalidator, regexvalidator, emailvalidator, expressionvalidator, answercountvalidator.",
  {
    surveyId: z.string().optional(),
    questionName: z.string().describe("Target question name"),
    validatorType: z.enum([
      "numericvalidator", "textvalidator", "answercountvalidator",
      "regexvalidator", "emailvalidator", "expressionvalidator"
    ]).describe("Validator type"),
    properties: z.record(z.any()).optional().describe("Validator properties (text, minValue, maxValue, regex, expression, etc.)"),
  },
  async (args) => {
    try {
      const manager = SurveyManager.getInstance();
      const survey = manager.get(args.surveyId);
      const question = survey.getQuestionByName(args.questionName);
      if (!question) throw new Error(`Question '${args.questionName}' not found`);

      const { Serializer } = await import("survey-core");
      const validatorJson = { type: args.validatorType, ...(args.properties || {}) };
      const validators = question.validators.slice();
      const validator = Serializer.createClass(args.validatorType, validatorJson);
      validators.push(validator);
      question.validators = validators;

      return formatToolResult({
        questionName: args.questionName,
        validatorType: args.validatorType,
        totalValidators: question.validators.length,
      });
    } catch (error) {
      return formatError(error);
    }
  }
);
```

### Key Implementation: `validate_survey`

```typescript
server.tool(
  "validate_survey",
  "Run validation on the survey and return all errors.",
  {
    surveyId: z.string().optional(),
    scope: z.enum(["all", "currentPage"]).optional().default("all"),
    pageName: z.string().optional().describe("Validate a specific page"),
  },
  async (args) => {
    try {
      const manager = SurveyManager.getInstance();
      const survey = manager.get(args.surveyId);

      let hasErrors: boolean;
      if (args.pageName) {
        const page = survey.getPageByName(args.pageName);
        if (!page) throw new Error(`Page '${args.pageName}' not found`);
        hasErrors = page.hasErrors(true, false);
      } else if (args.scope === "currentPage") {
        hasErrors = survey.validateCurrentPage();
      } else {
        // survey.validate() — survey.ts L4609
        hasErrors = survey.validate(true, false);
      }

      // Collect errors from questions
      const errors = survey.getAllQuestions().reduce((acc: any[], q: any) => {
        if (q.errors && q.errors.length > 0) {
          acc.push({
            questionName: q.name,
            errors: q.errors.map((e: any) => ({
              type: e.getErrorType ? e.getErrorType() : "custom",
              text: e.getText(),
            })),
          });
        }
        return acc;
      }, []);

      return formatToolResult({
        isValid: !hasErrors,
        errorCount: errors.reduce((sum: number, e: any) => sum + e.errors.length, 0),
        errors,
      });
    } catch (error) {
      return formatError(error);
    }
  }
);
```

### Verification
```bash
npx tsc --noEmit
```

---

## Step 3.6 — Localization Tools (5)

### File: `src/tools/localization.ts`
### Reference: `docs/mcp/06-MCP-TOOLS-LOCALIZATION.md`

### Tools to Implement

| # | Tool Name | SurveyJS API | Source |
|---|-----------|-------------|--------|
| 1 | `set_locale` | `survey.locale = loc` | survey.ts L2204 |
| 2 | `get_available_locales` | `surveyLocalization.getLocales()` | surveyStrings.ts L73 |
| 3 | `add_translation` | `locString.setLocaleText(loc, text)` | localizablestring.ts |
| 4 | `override_system_string` | `surveyLocalization.locales[loc][key]` | surveyStrings.ts L6 |
| 5 | `get_localization_info` | `survey.getUsedLocales()` | survey.ts L2228 |

### Key Implementation: `set_locale`

```typescript
server.tool(
  "set_locale",
  "Set the active locale for a survey. All localizable content switches to the specified language.",
  {
    surveyId: z.string().optional(),
    locale: z.string().describe("Locale code (e.g., 'en', 'fr', 'de', 'es', 'ar', 'zh-cn')"),
  },
  async (args) => {
    try {
      const manager = SurveyManager.getInstance();
      const survey = manager.get(args.surveyId);
      const previousLocale = survey.locale;
      // API: survey.locale = locale — survey.ts L2204
      survey.locale = args.locale;
      return formatToolResult({
        locale: args.locale,
        previousLocale,
        direction: survey.localeDir || "ltr",
      });
    } catch (error) {
      return formatError(error);
    }
  }
);
```

### Key Implementation: `add_translation`

```typescript
server.tool(
  "add_translation",
  "Add or update a translation for a localizable property on a survey element.",
  {
    surveyId: z.string().optional(),
    elementName: z.string().describe("Question, page, panel name, or 'survey' for survey-level"),
    property: z.string().describe("Localizable property (e.g., 'title', 'description', 'placeholder')"),
    locale: z.string().describe("Target locale code"),
    text: z.string().describe("Translated text"),
  },
  async (args) => {
    try {
      const manager = SurveyManager.getInstance();
      const survey = manager.get(args.surveyId);

      // Resolve element
      const element = (args.elementName === "survey")
        ? survey
        : survey.getQuestionByName(args.elementName)
          || survey.getPageByName(args.elementName)
          || (survey.getAllPanels() as any[]).find(p => p.name === args.elementName);

      if (!element) throw new Error(`Element '${args.elementName}' not found`);

      // Get LocalizableString — convention: "title" → "locTitle"
      const locPropName = "loc" + args.property.charAt(0).toUpperCase() + args.property.slice(1);
      const locString = (element as any)[locPropName];
      if (!locString || typeof locString.setLocaleText !== "function") {
        throw new Error(`Property '${args.property}' is not localizable on this element`);
      }

      // API: locString.setLocaleText(locale, text) — localizablestring.ts
      locString.setLocaleText(args.locale, args.text);

      return formatToolResult({
        elementName: args.elementName,
        property: args.property,
        locale: args.locale,
        text: args.text,
      });
    } catch (error) {
      return formatError(error);
    }
  }
);
```

---

## Step 3.7 — Theming Tools (3)

### File: `src/tools/theming.ts`
### Reference: `docs/mcp/07-MCP-TOOLS-THEMING.md`

### Tools to Implement

| # | Tool Name | SurveyJS API | Source |
|---|-----------|-------------|--------|
| 1 | `apply_theme` | `survey.applyTheme(theme)` | survey.ts L8662 |
| 2 | `get_theme_info` | `survey.themeVariables` | survey.ts L2508 |
| 3 | `set_css_variables` | `survey.applyTheme({cssVariables})` | survey.ts L8662 |

### Key Implementation: `apply_theme`

```typescript
server.tool(
  "apply_theme",
  "Apply a theme to the survey. Provide CSS variables, background settings, and layout options.",
  {
    surveyId: z.string().optional(),
    theme: z.object({
      cssVariables: z.record(z.string()).optional(),
      backgroundImage: z.string().optional(),
      backgroundImageFit: z.enum(["auto", "contain", "cover", "fill", "tile"]).optional(),
      backgroundOpacity: z.number().min(0).max(1).optional(),
      isPanelless: z.boolean().optional(),
    }).describe("Theme configuration"),
  },
  async (args) => {
    try {
      const manager = SurveyManager.getInstance();
      const survey = manager.get(args.surveyId);
      // API: survey.applyTheme(theme) — survey.ts L8662
      survey.applyTheme(args.theme as any);
      return formatToolResult({
        applied: true,
        cssVariableCount: Object.keys(args.theme.cssVariables || {}).length,
      });
    } catch (error) {
      return formatError(error);
    }
  }
);
```

---

## Step 3.8 — Simulation Tools (7)

### File: `src/tools/simulation.ts`
### Reference: `docs/mcp/08-MCP-TOOLS-SIMULATION.md`

### Tools to Implement

| # | Tool Name | SurveyJS API | Source |
|---|-----------|-------------|--------|
| 1 | `set_value` | `survey.setValue(name, value)` | survey.ts L7215 |
| 2 | `get_value` | `survey.getValue(name)` | survey.ts L7197 |
| 3 | `set_survey_data` | `survey.data = data` / `survey.mergeData(data)` | survey.ts L3395/L3407 |
| 4 | `navigate_page` | `survey.nextPage()` / `survey.prevPage()` | survey.ts L4471/L4742 |
| 5 | `complete_survey` | `survey.doComplete()` | survey.ts L5337 |
| 6 | `get_survey_state` | `survey.state`, `survey.data` | survey.ts L3382 |
| 7 | `reset_survey` | `survey.clear(clearData, goToFirst)` | survey.ts L4194 |

### Key Implementation: `set_value`

```typescript
server.tool(
  "set_value",
  "Set the answer value for a question, simulating user input. Triggers re-evaluation of conditions and triggers.",
  {
    surveyId: z.string().optional(),
    questionName: z.string().describe("Question name"),
    value: z.any().describe("Value to set (type depends on question type)"),
  },
  async (args) => {
    try {
      const manager = SurveyManager.getInstance();
      const survey = manager.get(args.surveyId);
      // API: survey.setValue(name, value) — survey.ts L7215
      survey.setValue(args.questionName, args.value);
      return formatToolResult({
        questionName: args.questionName,
        value: args.value,
        currentData: survey.data,
      });
    } catch (error) {
      return formatError(error);
    }
  }
);
```

### Key Implementation: `navigate_page`

```typescript
server.tool(
  "navigate_page",
  "Navigate to next, previous, first, last, or specific page.",
  {
    surveyId: z.string().optional(),
    direction: z.enum(["next", "prev", "first", "last"]).optional(),
    pageName: z.string().optional().describe("Navigate to specific page by name"),
    pageIndex: z.number().optional().describe("Navigate to specific page by index"),
  },
  async (args) => {
    try {
      const manager = SurveyManager.getInstance();
      const survey = manager.get(args.surveyId);

      if (args.pageName) {
        const page = survey.getPageByName(args.pageName);
        if (!page) throw new Error(`Page '${args.pageName}' not found`);
        survey.currentPage = page;
      } else if (args.pageIndex !== undefined) {
        if (args.pageIndex < 0 || args.pageIndex >= survey.pages.length) {
          throw new Error(`Page index ${args.pageIndex} out of range (0-${survey.pages.length - 1})`);
        }
        survey.currentPage = survey.pages[args.pageIndex];
      } else {
        switch (args.direction) {
          case "next": survey.nextPage(); break;     // L4471
          case "prev": survey.prevPage(); break;     // L4742
          case "first": survey.currentPage = survey.pages[0]; break;
          case "last": survey.currentPage = survey.pages[survey.pages.length - 1]; break;
          default: throw new Error("Provide direction, pageName, or pageIndex");
        }
      }

      return formatToolResult({
        currentPage: {
          name: survey.currentPage?.name,
          title: survey.currentPage?.title,
          index: survey.currentPageNo,
        },
        totalPages: survey.pages.length,
        isFirstPage: survey.isFirstPage,
        isLastPage: survey.isLastPage,
      });
    } catch (error) {
      return formatError(error);
    }
  }
);
```

### Key Implementation: `complete_survey`

```typescript
server.tool(
  "complete_survey",
  "Complete the survey, triggering final validation. Returns the collected data.",
  {
    surveyId: z.string().optional(),
  },
  async (args) => {
    try {
      const manager = SurveyManager.getInstance();
      const survey = manager.get(args.surveyId);
      // API: survey.doComplete() — survey.ts L5337
      survey.doComplete();
      return formatToolResult({
        completed: survey.state === "completed",
        state: survey.state,
        data: survey.data,
      });
    } catch (error) {
      return formatError(error);
    }
  }
);
```

---

## Step 3.9 — Extensibility Tools (4)

### File: `src/tools/extensibility.ts`
### Reference: `docs/mcp/09-MCP-TOOLS-EXTENSIBILITY.md`

### Tools to Implement

| # | Tool Name | SurveyJS API | Source |
|---|-----------|-------------|--------|
| 1 | `register_custom_question` | `ComponentCollection.Instance.add(json)` | question_custom.ts L439 |
| 2 | `remove_custom_question` | `ComponentCollection.Instance.remove(name)` | question_custom.ts L459 |
| 3 | `add_custom_property` | `Serializer.addProperty(cls, prop)` | jsonobject.ts L1423 |
| 4 | `register_expression_function` | `FunctionFactory.Instance.register()` | functionsfactory.ts L11 |

### Key Implementation: `register_custom_question`

```typescript
server.tool(
  "register_custom_question",
  "Register a custom question type (specialized or composite) that can be used like any built-in type.",
  {
    name: z.string().describe("Custom type name (e.g., 'yes-no', 'contact-info')"),
    title: z.string().optional().describe("Display title"),
    questionJSON: z.any().optional().describe("For specialized type: wrapped question JSON"),
    elementsJSON: z.array(z.any()).optional().describe("For composite type: array of question definitions"),
  },
  async (args) => {
    try {
      const { ComponentCollection } = await import("survey-core");

      const registration: any = { name: args.name };
      if (args.title) registration.title = args.title;
      if (args.questionJSON) registration.questionJSON = args.questionJSON;
      if (args.elementsJSON) registration.elementsJSON = args.elementsJSON;

      // API: ComponentCollection.Instance.add(json) — question_custom.ts L439
      ComponentCollection.Instance.add(registration);

      return formatToolResult({
        registered: true,
        name: args.name,
        type: args.elementsJSON ? "composite" : "specialized",
      });
    } catch (error) {
      return formatError(error);
    }
  }
);
```

### Key Implementation: `register_expression_function`

```typescript
server.tool(
  "register_expression_function",
  "Register a custom function for use in SurveyJS expressions.",
  {
    name: z.string().describe("Function name"),
    body: z.string().describe("JavaScript function body. Receives params array."),
    isAsync: z.boolean().optional().default(false),
    description: z.string().optional(),
  },
  async (args) => {
    try {
      const { FunctionFactory } = await import("survey-core");

      // Create function from body string
      // Security: runs in Node.js context, not in browser
      const fn = new Function("params", args.body);

      // API: FunctionFactory.Instance.register() — functionsfactory.ts L11
      FunctionFactory.Instance.register(args.name, fn, args.isAsync);

      return formatToolResult({
        registered: true,
        name: args.name,
        isAsync: args.isAsync,
      });
    } catch (error) {
      return formatError(error);
    }
  }
);
```

---

## Step 3.10 — Phase 3 Verification

### Complete Tool Count Check

After implementing all 9 category files:

```bash
# Count registered tools by grepping for server.tool( calls
grep -c 'server.tool(' src/tools/*.ts
# Expected:
# survey-lifecycle.ts: 8
# structure.ts: 12
# question-config.ts: 8
# logic.ts: 8
# validation.ts: 5
# localization.ts: 5
# theming.ts: 3
# simulation.ts: 7
# extensibility.ts: 4
# Total: 60
```

### Compile Check

```bash
npx tsc --noEmit
# Must produce zero errors
```

### MCP Tools List Check

```bash
# Verify all 60 tools are visible to MCP client
echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"test","version":"1.0.0"}}}
{"jsonrpc":"2.0","method":"notifications/initialized"}
{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}' | npx tsx src/index.ts 2>/dev/null | grep -o '"name":' | wc -l
# Expected: 60 (one for each tool)
```

### Smoke Test: Full Workflow

```bash
# Test create → add page → add question → set value → export
cat <<'EOF' | npx tsx src/index.ts 2>/dev/null
{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"test","version":"1.0.0"}}}
{"jsonrpc":"2.0","method":"notifications/initialized"}
{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"create_survey","arguments":{"title":"Smoke Test"}}}
{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"add_page","arguments":{"name":"page1","title":"First Page"}}}
{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"add_question","arguments":{"pageName":"page1","type":"text","name":"q1","title":"Your Name?"}}}
{"jsonrpc":"2.0","id":5,"method":"tools/call","params":{"name":"set_value","arguments":{"questionName":"q1","value":"Jane Doe"}}}
{"jsonrpc":"2.0","id":6,"method":"tools/call","params":{"name":"export_survey_json","arguments":{}}}
EOF
```

### Phase 3 Verification Checklist

| # | Check | Expected |
|---|-------|----------|
| 1 | `npx tsc --noEmit` | Zero errors |
| 2 | Lifecycle tools (8) | grep count = 8 |
| 3 | Structure tools (12) | grep count = 12 |
| 4 | Question config tools (8) | grep count = 8 |
| 5 | Logic tools (8) | grep count = 8 |
| 6 | Validation tools (5) | grep count = 5 |
| 7 | Localization tools (5) | grep count = 5 |
| 8 | Theming tools (3) | grep count = 3 |
| 9 | Simulation tools (7) | grep count = 7 |
| 10 | Extensibility tools (4) | grep count = 4 |
| 11 | Total tools | 60 |
| 12 | `tools/list` MCP call | Returns 60 tools |
| 13 | Smoke test workflow | Creates survey, exports JSON |

---

**✅ Phase 3 Complete → Proceed to [04-PERSISTENCE-AND-PREVIEW.md](04-PERSISTENCE-AND-PREVIEW.md)**
