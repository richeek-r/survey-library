# MCP Tools — Survey Lifecycle

> **Category:** Survey creation, loading, exporting, and management.
> **Source:** `packages/survey-core/src/survey.ts` — `SurveyModel` class.

---

## Tool Summary

| # | Tool Name | Description |
|---|-----------|-------------|
| 1 | `create_survey` | Create a new empty survey or from JSON |
| 2 | `load_survey_json` | Load/replace survey from a JSON definition |
| 3 | `export_survey_json` | Export current survey as JSON |
| 4 | `get_survey_info` | Get survey metadata and structure summary |
| 5 | `list_surveys` | List all active survey instances |
| 6 | `delete_survey` | Remove a survey instance from memory |
| 7 | `clone_survey` | Create a deep copy of an existing survey |
| 8 | `set_active_survey` | Set the active survey for subsequent operations |

---

## Tool Definitions

### 1. `create_survey`

**Description:** Creates a new survey instance, optionally from a JSON definition.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "surveyId": {
      "type": "string",
      "description": "Optional unique identifier. Auto-generated if not provided."
    },
    "json": {
      "type": "object",
      "description": "Optional SurveyJS JSON definition. If omitted, creates an empty survey."
    },
    "title": {
      "type": "string",
      "description": "Survey title. Used only when json is not provided."
    },
    "description": {
      "type": "string",
      "description": "Survey description. Used only when json is not provided."
    }
  },
  "required": []
}
```

**Output:** Returns the survey ID and a summary of the created survey.

**SurveyJS API Mapping:**
```typescript
// Source: packages/survey-core/src/survey.ts, line 6998
// Empty survey
const survey = new SurveyModel();
survey.title = title;
survey.description = description;

// From JSON
const survey = new SurveyModel(json);
// OR
const survey = new SurveyModel();
survey.fromJSON(json);  // line 6998
```

**Example Call:**
```json
{
  "tool": "create_survey",
  "arguments": {
    "title": "Customer Satisfaction Survey",
    "description": "Please rate your experience"
  }
}
```

**Example Result:**
```json
{
  "surveyId": "srv_1711800000000",
  "title": "Customer Satisfaction Survey",
  "description": "Please rate your experience",
  "pageCount": 0,
  "questionCount": 0,
  "state": "empty"
}
```

---

### 2. `load_survey_json`

**Description:** Loads a complete survey definition from JSON into an existing or new survey instance. Replaces the current definition entirely.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "surveyId": {
      "type": "string",
      "description": "Target survey ID. If omitted, uses active survey."
    },
    "json": {
      "type": "object",
      "description": "Complete SurveyJS JSON definition.",
      "required": true
    }
  },
  "required": ["json"]
}
```

**SurveyJS API Mapping:**
```typescript
// Source: packages/survey-core/src/survey.ts, line 6998
survey.fromJSON(json);
```

**Example Call:**
```json
{
  "tool": "load_survey_json",
  "arguments": {
    "json": {
      "title": "Feedback Form",
      "pages": [{
        "name": "page1",
        "elements": [{
          "type": "rating",
          "name": "satisfaction",
          "title": "How satisfied are you?",
          "rateType": "stars",
          "rateCount": 5
        }]
      }]
    }
  }
}
```

---

### 3. `export_survey_json`

**Description:** Exports the current survey definition as a JSON object.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "surveyId": {
      "type": "string",
      "description": "Target survey ID. If omitted, uses active survey."
    },
    "options": {
      "type": "object",
      "properties": {
        "storeDefaults": {
          "type": "boolean",
          "description": "Include properties set to their default values."
        }
      }
    }
  },
  "required": []
}
```

**SurveyJS API Mapping:**
```typescript
// Source: packages/survey-core/src/survey.ts, line 7021
const json = survey.toJSON(options);
// options: ISaveToJSONOptions { storeDefaults?, version?, isSavingToService?, locale? }
```

**Example Result:**
```json
{
  "surveyId": "srv_1711800000000",
  "json": {
    "title": "Customer Satisfaction Survey",
    "pages": [{
      "name": "page1",
      "elements": [
        { "type": "rating", "name": "satisfaction", "title": "How satisfied are you?" }
      ]
    }]
  }
}
```

---

### 4. `get_survey_info`

**Description:** Returns a summary of the survey's current state, structure, pages, question counts, and configuration.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "surveyId": {
      "type": "string",
      "description": "Target survey ID. If omitted, uses active survey."
    },
    "includeQuestionList": {
      "type": "boolean",
      "description": "Include a list of all questions with their types and names.",
      "default": true
    }
  },
  "required": []
}
```

**SurveyJS API Mapping:**
```typescript
// Source: packages/survey-core/src/survey.ts
const info = {
  surveyId: id,
  title: survey.title,                              // SurveyElementCore
  description: survey.description,                   // SurveyElementCore
  locale: survey.locale,                             // line ~3200
  state: survey.state,                               // line ~3100
  mode: survey.mode,                                 // "edit" | "display"
  pageCount: survey.pages.length,
  visiblePageCount: survey.visiblePageCount,
  currentPageNo: survey.currentPageNo,               // line ~4400
  questionCount: survey.getAllQuestions().length,      // line 6487
  requiredQuestionCount: survey.getAllQuestions().filter(q => q.isRequired).length,
  
  // Progress info
  progressInfo: survey.getProgressInfo(),             // IProgressInfo

  // Pages summary
  pages: survey.pages.map(p => ({
    name: p.name,
    title: p.title,
    visible: p.visible,
    questionCount: p.questions.length,
    questions: p.questions.map(q => ({
      name: q.name,
      type: q.getType(),
      title: q.title,
      isRequired: q.isRequired,
      visible: q.visible
    }))
  })),

  // Configuration
  showProgressBar: survey.showProgressBar,
  checkErrorsMode: survey.checkErrorsMode,
  showNavigationButtons: survey.showNavigationButtons,
  firstPageIsStartPage: survey.firstPageIsStartPage,
  completedHtml: survey.completedHtml,
  
  // Logic counts
  triggerCount: survey.triggers?.length || 0,
  calculatedValueCount: survey.calculatedValues?.length || 0
};
```

---

### 5. `list_surveys`

**Description:** Lists all survey instances currently managed by the MCP server.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {},
  "required": []
}
```

**Output:** Array of survey summaries (ID, title, question count, state).

---

### 6. `delete_survey`

**Description:** Removes a survey instance and frees its resources.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "surveyId": {
      "type": "string",
      "description": "ID of the survey to delete.",
      "required": true
    }
  },
  "required": ["surveyId"]
}
```

**SurveyJS API Mapping:**
```typescript
// Source: packages/survey-core/src/survey.ts — dispose is inherited from Base
survey.dispose();  // Cleans up event listeners, disposes all pages/questions
registry.delete(surveyId);
```

---

### 7. `clone_survey`

**Description:** Creates a deep copy of an existing survey with a new ID.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "sourceSurveyId": {
      "type": "string",
      "description": "ID of the survey to clone."
    },
    "newSurveyId": {
      "type": "string",
      "description": "Optional ID for the cloned survey."
    }
  },
  "required": ["sourceSurveyId"]
}
```

**SurveyJS API Mapping:**
```typescript
// Clone via JSON round-trip
const json = sourceSurvey.toJSON();     // line 7021
const cloned = new SurveyModel();
cloned.fromJSON(json);                   // line 6998
```

---

### 8. `set_active_survey`

**Description:** Sets the active survey that subsequent tools will operate on when `surveyId` is not explicitly provided.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "surveyId": {
      "type": "string",
      "description": "ID of the survey to make active."
    }
  },
  "required": ["surveyId"]
}
```

---

## Source Code References

| API | File | Line |
|-----|------|------|
| `new SurveyModel(json?)` | `packages/survey-core/src/survey.ts` | Constructor |
| `survey.fromJSON(json, options?)` | `packages/survey-core/src/survey.ts` | 6998 |
| `survey.toJSON(options?)` | `packages/survey-core/src/survey.ts` | 7021 |
| `survey.clear(clearData?, goToFirstPage?)` | `packages/survey-core/src/survey.ts` | 4194 |
| `survey.getAllQuestions(visibleOnly?)` | `packages/survey-core/src/survey.ts` | 6487 |
| `survey.state` | `packages/survey-core/src/survey.ts` | ~3100 |
| `survey.dispose()` | Inherited from `Base` in `packages/survey-core/src/base.ts` |
