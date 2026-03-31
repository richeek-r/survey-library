# MCP Tools — Survey Simulation

> **Category:** Simulating survey interaction — setting values, navigating pages, completing surveys, and inspecting state.
> **Sources:** `packages/survey-core/src/survey.ts`.

---

## Tool Summary

| # | Tool Name | Description |
|---|-----------|-------------|
| 1 | `set_value` | Set a question's answer value |
| 2 | `get_value` | Get a question's current value |
| 3 | `set_survey_data` | Set multiple values at once |
| 4 | `navigate_page` | Navigate to next/previous/specific page |
| 5 | `complete_survey` | Complete the survey |
| 6 | `get_survey_state` | Get full survey runtime state |
| 7 | `reset_survey` | Clear data and restart |

---

## Tool Definitions

### 1. `set_value`

**Description:** Sets the answer value for a question, simulating user input.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "surveyId": { "type": "string" },
    "questionName": { "type": "string", "description": "Question name to set value for." },
    "value": { "description": "Value to set. Type depends on question type." }
  },
  "required": ["questionName", "value"]
}
```

**SurveyJS API Mapping:**
```typescript
// Source: packages/survey-core/src/survey.ts, line 7215
survey.setValue(questionName, value);

// Under the hood:
// 1. Sets the value in the survey data store
// 2. Fires onValueChanging / onValueChanged events
// 3. Re-evaluates conditions (visibleIf, enableIf, etc.)
// 4. Runs triggers (checkTriggers — line 6752)
// 5. Updates calculated values
```

**Value Types by Question:**

| Question Type | Value Type | Example |
|---------------|------------|---------|
| `text` | `string` / `number` / `Date` | `"John"`, `42`, `"2024-01-15"` |
| `comment` | `string` | `"Multi-line text..."` |
| `dropdown` | `string` / `number` | `"optionA"` |
| `checkbox` | `string[]` | `["opt1", "opt2"]` |
| `radiogroup` | `string` / `number` | `"yes"` |
| `tagbox` | `string[]` | `["tag1", "tag2"]` |
| `boolean` | `boolean` | `true` |
| `rating` | `number` | `4` |
| `ranking` | `string[]` | `["first", "second", "third"]` |
| `matrix` | `object` | `{"row1": "col2", "row2": "col1"}` |
| `matrixdropdown` | `object` | `{"row1": {"col1": "a", "col2": 5}}` |
| `matrixdynamic` | `object[]` | `[{"name": "John", "age": 30}]` |
| `multipletext` | `object` | `{"item1": "val1", "item2": "val2"}` |
| `file` | `object[]` | `[{"name": "doc.pdf", "type": "application/pdf", "content": "..."}]` |
| `signaturepad` | `string` | `"data:image/png;base64,..."` |
| `expression` | *(read-only)* | *(computed from expression)* |
| `paneldynamic` | `object[]` | `[{"q1": "a", "q2": "b"}, ...]` |

**Example Call:**
```json
{
  "tool": "set_value",
  "arguments": {
    "questionName": "satisfaction",
    "value": 4
  }
}
```

---

### 2. `get_value`

**Description:** Gets the current value of a question.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "surveyId": { "type": "string" },
    "questionName": { "type": "string" }
  },
  "required": ["questionName"]
}
```

**SurveyJS API Mapping:**
```typescript
// Source: packages/survey-core/src/survey.ts, line 7197
const value = survey.getValue(questionName);

// Also available:
// survey.getQuestionByName(questionName).displayValue — line 6378 + question property
// survey.getQuestionByName(questionName).isEmpty() — check if unanswered
```

**Example Result:**
```json
{
  "questionName": "satisfaction",
  "value": 4,
  "displayValue": "4",
  "isEmpty": false,
  "questionType": "rating"
}
```

---

### 3. `set_survey_data`

**Description:** Sets multiple question values at once, useful for bulk data population.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "surveyId": { "type": "string" },
    "data": {
      "type": "object",
      "description": "Key-value pairs of question names and their values.",
      "additionalProperties": true
    },
    "merge": {
      "type": "boolean",
      "default": false,
      "description": "If true, merges with existing data. If false, replaces all data."
    }
  },
  "required": ["data"]
}
```

**SurveyJS API Mapping:**
```typescript
if (merge) {
  // Source: packages/survey-core/src/survey.ts, line 3407
  survey.mergeData(data);
} else {
  // Source: packages/survey-core/src/survey.ts, line 3395 (setter)
  survey.data = data;
}
```

**Example Call:**
```json
{
  "tool": "set_survey_data",
  "arguments": {
    "data": {
      "firstName": "Jane",
      "lastName": "Doe",
      "age": 28,
      "consent": true,
      "skills": ["javascript", "python"]
    },
    "merge": true
  }
}
```

---

### 4. `navigate_page`

**Description:** Navigates to a specific page, or moves to next/previous page.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "surveyId": { "type": "string" },
    "direction": {
      "type": "string",
      "enum": ["next", "prev", "first", "last"],
      "description": "Navigation direction."
    },
    "pageName": {
      "type": "string",
      "description": "Navigate to a specific page by name (overrides direction)."
    },
    "pageIndex": {
      "type": "number",
      "description": "Navigate to a specific page by zero-based index (overrides direction)."
    }
  },
  "required": []
}
```

**SurveyJS API Mapping:**
```typescript
// Source: packages/survey-core/src/survey.ts
if (pageName) {
  const page = survey.getPageByName(pageName);  // line 6463
  survey.currentPage = page;
} else if (pageIndex !== undefined) {
  survey.currentPage = survey.pages[pageIndex];
} else {
  switch (direction) {
    case "next":
      survey.nextPage();           // line 4471
      break;
    case "prev":
      survey.prevPage();           // line 4742
      break;
    case "first":
      survey.currentPage = survey.pages[0];
      break;
    case "last":
      survey.currentPage = survey.pages[survey.pages.length - 1];
      break;
  }
}
```

**Notes:**
- `nextPage()` triggers validation of the current page (unless `checkErrorsMode` is `"onComplete"`).
- If validation fails, navigation is blocked and errors are surfaced.
- `prevPage()` does not validate.

**Example Result:**
```json
{
  "currentPage": {
    "name": "page2",
    "title": "Personal Information",
    "index": 1
  },
  "totalPages": 4,
  "isFirstPage": false,
  "isLastPage": false,
  "canNavigateNext": true,
  "canNavigatePrev": true
}
```

---

### 5. `complete_survey`

**Description:** Completes the survey, triggering final validation and the completion event.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "surveyId": { "type": "string" }
  },
  "required": []
}
```

**SurveyJS API Mapping:**
```typescript
// Source: packages/survey-core/src/survey.ts, line 5337
survey.doComplete();

// doComplete flow:
// 1. Validates all pages (unless checkErrorsMode prevents it)
// 2. Fires onCompleting event (cancellable)
// 3. Sets state to "completed"
// 4. Fires onComplete event with survey.data
// 5. Shows completedHtml or completedHtmlOnCondition

// Also available:
// survey.showPreview() — line 4832 — shows preview before completion
// survey.cancelPreview(currentPage?) — line 4850 — goes back to editing
```

**Example Result:**
```json
{
  "completed": true,
  "data": {
    "firstName": "Jane",
    "lastName": "Doe",
    "age": 28,
    "satisfaction": 4
  },
  "state": "completed",
  "completedHtml": "<h3>Thank you!</h3>"
}
```

---

### 6. `get_survey_state`

**Description:** Returns a comprehensive snapshot of the survey's current runtime state.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "surveyId": { "type": "string" },
    "includeData": {
      "type": "boolean",
      "default": true,
      "description": "Include survey answer data."
    },
    "includeQuestionStates": {
      "type": "boolean",
      "default": false,
      "description": "Include per-question visibility and enabled states."
    }
  },
  "required": []
}
```

**SurveyJS API Mapping:**
```typescript
// Survey state properties
const state = {
  // Basic state
  surveyState: survey.state,   // "running" | "completed" | "loading" | "empty"
  locale: survey.locale,       // line 2204

  // Page navigation
  currentPage: {
    name: survey.currentPage?.name,
    title: survey.currentPage?.title,
    index: survey.currentPageNo
  },
  totalPages: survey.visiblePageCount,
  isFirstPage: survey.isFirstPage,
  isLastPage: survey.isLastPage,

  // Data
  data: includeData ? survey.data : undefined,     // line 3382
  questionCount: survey.getAllQuestions().length,    // line 6487
  answeredCount: survey.getAllQuestions().filter(q => !q.isEmpty()).length,

  // Progress
  progressValue: survey.progressValue,   // 0-100 percentage

  // Timing (if enabled)
  timeSpent: survey.timeSpent,

  // Question states (optional detailed breakdown)
  questions: includeQuestionStates
    ? survey.getAllQuestions().map(q => ({
        name: q.name,
        type: q.getType(),
        title: q.title,
        visible: q.isVisible,
        enabled: !q.readOnly,
        required: q.isRequired,
        hasErrors: q.errors?.length > 0,
        value: q.value,
        isEmpty: q.isEmpty()
      }))
    : undefined
};
```

---

### 7. `reset_survey`

**Description:** Clears all survey data and optionally restarts from the first page.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "surveyId": { "type": "string" },
    "clearData": {
      "type": "boolean",
      "default": true,
      "description": "Clear all answer data."
    },
    "goToFirstPage": {
      "type": "boolean",
      "default": true,
      "description": "Navigate to the first page."
    }
  },
  "required": []
}
```

**SurveyJS API Mapping:**
```typescript
// Source: packages/survey-core/src/survey.ts, line 4194
survey.clear(clearData, goToFirstPage);

// clear() resets:
// - All question values (if clearData = true)
// - Question errors and validation state
// - Survey state back to "running"
// - Current page to first page (if goToFirstPage = true)
// - Timer (if used)
// - Trigger state

// For starting a survey with firstPageIsStarted:
// survey.start() — line 5418
```

---

## Source Code References

| API | File | Line |
|-----|------|------|
| `survey.setValue(name, value)` | `packages/survey-core/src/survey.ts` | 7215 |
| `survey.getValue(name)` | `packages/survey-core/src/survey.ts` | 7197 |
| `survey.data` getter | `packages/survey-core/src/survey.ts` | 3382 |
| `survey.data` setter | `packages/survey-core/src/survey.ts` | 3395 |
| `survey.mergeData(data)` | `packages/survey-core/src/survey.ts` | 3407 |
| `survey.nextPage()` | `packages/survey-core/src/survey.ts` | 4471 |
| `survey.prevPage()` | `packages/survey-core/src/survey.ts` | 4742 |
| `survey.currentPage` | `packages/survey-core/src/survey.ts` | — |
| `survey.getPageByName(name)` | `packages/survey-core/src/survey.ts` | 6463 |
| `survey.doComplete()` | `packages/survey-core/src/survey.ts` | 5337 |
| `survey.showPreview()` | `packages/survey-core/src/survey.ts` | 4832 |
| `survey.cancelPreview()` | `packages/survey-core/src/survey.ts` | 4850 |
| `survey.clear(clearData, goToFirstPage)` | `packages/survey-core/src/survey.ts` | 4194 |
| `survey.start()` | `packages/survey-core/src/survey.ts` | 5418 |
| `survey.state` | `packages/survey-core/src/survey.ts` | — |
| `survey.getAllQuestions()` | `packages/survey-core/src/survey.ts` | 6487 |
