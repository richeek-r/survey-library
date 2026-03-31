# MCP Tools — Structure Management

> **Category:** Adding, removing, and reordering pages, panels, and questions.
> **Sources:** `packages/survey-core/src/survey.ts` (SurveyModel), `packages/survey-core/src/panel.ts` (PanelModelBase, PanelModel, PageModel), `packages/survey-core/src/page.ts` (PageModel).

---

## Tool Summary

| # | Tool Name | Description |
|---|-----------|-------------|
| 1 | `add_page` | Add a new page to the survey |
| 2 | `remove_page` | Remove a page from the survey |
| 3 | `get_page` | Get page details and its elements |
| 4 | `set_page_property` | Set a property on a page |
| 5 | `reorder_pages` | Reorder pages in the survey |
| 6 | `add_panel` | Add a panel to a page or another panel |
| 7 | `remove_panel` | Remove a panel |
| 8 | `set_panel_property` | Set a property on a panel |
| 9 | `add_question` | Add a question to a page or panel |
| 10 | `remove_question` | Remove a question |
| 11 | `move_question` | Move a question to a different page/panel |
| 12 | `get_question` | Get full details of a specific question |

---

## Tool Definitions

### 1. `add_page`

**Description:** Adds a new page to the survey at the specified position.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "surveyId": { "type": "string", "description": "Target survey ID." },
    "name": { "type": "string", "description": "Page name (unique within survey)." },
    "title": { "type": "string", "description": "Page title displayed to the user." },
    "description": { "type": "string", "description": "Page description." },
    "index": { "type": "number", "description": "Position to insert (-1 = end). Default: -1." }
  },
  "required": ["name"]
}
```

**SurveyJS API Mapping:**
```typescript
// Source: packages/survey-core/src/survey.ts, line 6346
const page = survey.addNewPage(name, index);
// Returns: PageModel

// Set optional properties
page.title = title;
page.description = description;
```

**Example Call:**
```json
{
  "tool": "add_page",
  "arguments": {
    "name": "personalInfo",
    "title": "Personal Information",
    "description": "Please provide your basic details"
  }
}
```

**Example Result:**
```json
{
  "success": true,
  "page": {
    "name": "personalInfo",
    "title": "Personal Information",
    "index": 0,
    "questionCount": 0
  }
}
```

---

### 2. `remove_page`

**Description:** Removes a page and all its contents from the survey.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "surveyId": { "type": "string" },
    "pageName": { "type": "string", "description": "Name of the page to remove." }
  },
  "required": ["pageName"]
}
```

**SurveyJS API Mapping:**
```typescript
// Source: packages/survey-core/src/survey.ts, line 6363
const page = survey.getPageByName(pageName);  // line 6463
survey.removePage(page);                       // line 6363
```

---

### 3. `get_page`

**Description:** Retrieves full details of a page including all its elements.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "surveyId": { "type": "string" },
    "pageName": { "type": "string", "description": "Name of the page." }
  },
  "required": ["pageName"]
}
```

**SurveyJS API Mapping:**
```typescript
// Source: packages/survey-core/src/survey.ts, line 6463
const page = survey.getPageByName(pageName);

// Build response from page properties
const result = {
  name: page.name,
  title: page.title,
  description: page.description,
  visible: page.visible,
  visibleIf: page.visibleIf,
  enableIf: page.enableIf,
  readOnly: page.readOnly,
  questionTitleLocation: page.questionTitleLocation,
  navigationButtonsVisibility: page.navigationButtonsVisibility,
  maxTimeToFinish: page.maxTimeToFinish,
  elements: page.elements.map(e => ({
    name: e.name,
    type: e.getType(),
    title: (e as any).title || "",
    isVisible: e.isVisible
  }))
};
```

---

### 4. `set_page_property`

**Description:** Sets a property on a page.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "surveyId": { "type": "string" },
    "pageName": { "type": "string", "description": "Target page name." },
    "property": { "type": "string", "description": "Property name to set." },
    "value": { "description": "Value to set. Type depends on the property." }
  },
  "required": ["pageName", "property", "value"]
}
```

**Supported Properties (from Serializer registry for `"page"`):**

| Property | Type | Description |
|----------|------|-------------|
| `title` | `string` | Page title |
| `description` | `string` | Page description |
| `visible` | `boolean` | Visibility |
| `visibleIf` | `string` | Conditional visibility expression |
| `enableIf` | `string` | Conditional enable expression |
| `readOnly` | `boolean` | Read-only state |
| `questionTitleLocation` | `string` | Title location for questions on this page |
| `navigationButtonsVisibility` | `string` | `"inherit"`, `"show"`, `"hide"` |
| `maxTimeToFinish` | `number` | Timer limit in seconds for this page |
| `requiredIf` | `string` | Conditional required expression |

**SurveyJS API Mapping:**
```typescript
// Source: packages/survey-core/src/base.ts — setPropertyValue
const page = survey.getPageByName(pageName);
page.setPropertyValue(property, value);
// OR for known properties:
page[property] = value;
```

---

### 5. `reorder_pages`

**Description:** Reorder pages in the survey by specifying the desired page name order.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "surveyId": { "type": "string" },
    "pageNames": {
      "type": "array",
      "items": { "type": "string" },
      "description": "Page names in desired order."
    }
  },
  "required": ["pageNames"]
}
```

**SurveyJS API Mapping:**
```typescript
// No direct reorder API. Implementation:
// 1. Validate all page names exist
// 2. Build ordered array of PageModel references
// 3. Clear survey.pages
// 4. Re-add in order (or manipulate the internal pages array)

// Pages are stored in survey.pages (propertyArray with change tracking)
// Safer approach: serialize and reconstruct
const json = survey.toJSON();
const orderedPages = pageNames.map(name => json.pages.find(p => p.name === name));
json.pages = orderedPages;
survey.fromJSON(json);
```

---

### 6. `add_panel`

**Description:** Adds a panel container to a page or nested inside another panel.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "surveyId": { "type": "string" },
    "pageName": { "type": "string", "description": "Target page name." },
    "parentPanelName": { "type": "string", "description": "Parent panel name for nesting. If omitted, adds to page root." },
    "name": { "type": "string", "description": "Panel name (unique)." },
    "title": { "type": "string", "description": "Panel title." },
    "description": { "type": "string", "description": "Panel description." },
    "state": {
      "type": "string",
      "enum": ["default", "collapsed", "expanded"],
      "description": "Initial collapse/expand state."
    }
  },
  "required": ["pageName", "name"]
}
```

**SurveyJS API Mapping:**
```typescript
// Source: packages/survey-core/src/panel.ts, line 2005
const page = survey.getPageByName(pageName);
let container = page;

if (parentPanelName) {
  container = page.getElementByName(parentPanelName); // Find nested panel
}

const panel = container.addNewPanel(name);  // line 2005
panel.title = title;
panel.description = description;
panel.state = state;
```

---

### 7. `remove_panel`

**Description:** Removes a panel and all its contents.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "surveyId": { "type": "string" },
    "panelName": { "type": "string", "description": "Name of the panel to remove." }
  },
  "required": ["panelName"]
}
```

**SurveyJS API Mapping:**
```typescript
// Source: packages/survey-core/src/panel.ts, line 2023
// Find the panel first
const panels = survey.getAllPanels();  // survey.ts line 6563
const panel = panels.find(p => p.name === panelName);
const parent = panel.parent; // IPanel — the containing page or panel
parent.removeElement(panel); // line 2023
```

---

### 8. `set_panel_property`

**Description:** Sets a property on a panel.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "surveyId": { "type": "string" },
    "panelName": { "type": "string", "description": "Target panel name." },
    "property": { "type": "string", "description": "Property name." },
    "value": { "description": "Value to set." }
  },
  "required": ["panelName", "property", "value"]
}
```

**Supported Properties (from Serializer `"panel"`):**

| Property | Type | Description |
|----------|------|-------------|
| `title` | `string` | Panel title |
| `description` | `string` | Panel description |
| `visible` | `boolean` | Visibility |
| `visibleIf` | `string` | Conditional visibility |
| `enableIf` | `string` | Conditional enable |
| `readOnly` | `boolean` | Read-only state |
| `state` | `string` | `"default"`, `"collapsed"`, `"expanded"` |
| `isRequired` | `boolean` | Require at least one question answered |
| `requiredIf` | `string` | Conditional requirement |
| `startWithNewLine` | `boolean` | Start on new line |
| `width` | `string` | CSS width |
| `innerIndent` | `number` | Inner indentation level |
| `showNumber` | `boolean` | Show panel number |
| `showQuestionNumbers` | `string` | Question numbering within panel |
| `questionTitleLocation` | `string` | Title location for child questions |

---

### 9. `add_question`

**Description:** Adds a question to a page or panel. This is the primary tool for building survey content.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "surveyId": { "type": "string" },
    "pageName": { "type": "string", "description": "Target page name. Required unless panelName uniquely identifies the container." },
    "panelName": { "type": "string", "description": "Target panel name (for adding inside a panel)." },
    "type": {
      "type": "string",
      "description": "Question type.",
      "enum": ["text", "comment", "dropdown", "checkbox", "radiogroup", "tagbox", "ranking",
               "imagepicker", "boolean", "matrix", "matrixdropdown", "matrixdynamic",
               "rating", "expression", "file", "signaturepad", "html", "image",
               "multipletext", "paneldynamic", "slider"]
    },
    "name": { "type": "string", "description": "Question name (unique within survey)." },
    "title": { "type": "string", "description": "Question title." },
    "index": { "type": "number", "description": "Position within the container. -1 = end." },
    "properties": {
      "type": "object",
      "description": "Additional properties to set on the question (type-specific).",
      "additionalProperties": true
    }
  },
  "required": ["type", "name"]
}
```

**SurveyJS API Mapping:**
```typescript
// Source: packages/survey-core/src/panel.ts, line 1988
const page = survey.getPageByName(pageName);  // survey.ts line 6463
let container = page;

if (panelName) {
  const panels = survey.getAllPanels();
  container = panels.find(p => p.name === panelName);
}

const question = container.addNewQuestion(type, name, index);  // panel.ts line 1988
// Returns: Question

// Set title
question.title = title;

// Set additional properties
if (properties) {
  for (const [key, value] of Object.entries(properties)) {
    question.setPropertyValue(key, value);  // base.ts — setPropertyValue
    // OR for complex nested properties like choices:
    // question.fromJSON({ ...question.toJSON(), ...properties });
  }
}
```

**Example Call — Text Question:**
```json
{
  "tool": "add_question",
  "arguments": {
    "pageName": "page1",
    "type": "text",
    "name": "email",
    "title": "Email Address",
    "properties": {
      "inputType": "email",
      "isRequired": true,
      "placeholder": "you@example.com",
      "validators": [{ "type": "email" }]
    }
  }
}
```

**Example Call — Dropdown with Choices:**
```json
{
  "tool": "add_question",
  "arguments": {
    "pageName": "page1",
    "type": "dropdown",
    "name": "country",
    "title": "Country",
    "properties": {
      "choices": [
        { "value": "us", "text": "United States" },
        { "value": "uk", "text": "United Kingdom" },
        { "value": "ca", "text": "Canada" }
      ],
      "placeholder": "Select a country",
      "isRequired": true
    }
  }
}
```

**Example Call — Matrix Dynamic:**
```json
{
  "tool": "add_question",
  "arguments": {
    "pageName": "page1",
    "type": "matrixdynamic",
    "name": "employees",
    "title": "Team Members",
    "properties": {
      "columns": [
        { "name": "name", "title": "Name", "cellType": "text", "isRequired": true },
        { "name": "role", "title": "Role", "cellType": "dropdown", "choices": ["Developer", "Designer", "Manager"] }
      ],
      "rowCount": 1,
      "addRowText": "Add Team Member"
    }
  }
}
```

---

### 10. `remove_question`

**Description:** Removes a question from the survey.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "surveyId": { "type": "string" },
    "questionName": { "type": "string", "description": "Name of the question to remove." }
  },
  "required": ["questionName"]
}
```

**SurveyJS API Mapping:**
```typescript
// Source: packages/survey-core/src/panel.ts, line 2023
const question = survey.getQuestionByName(questionName);  // survey.ts line 6378
const parent = question.parent;  // IPanel
parent.removeElement(question);   // panel.ts line 2023
```

---

### 11. `move_question`

**Description:** Moves a question to a different page or panel, optionally at a specific index.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "surveyId": { "type": "string" },
    "questionName": { "type": "string", "description": "Question to move." },
    "targetPageName": { "type": "string", "description": "Target page." },
    "targetPanelName": { "type": "string", "description": "Target panel (optional)." },
    "index": { "type": "number", "description": "Position in target container. -1 = end." }
  },
  "required": ["questionName", "targetPageName"]
}
```

**SurveyJS API Mapping:**
```typescript
// No direct move API. Implementation:
const question = survey.getQuestionByName(questionName);
const json = question.toJSON();   // Serialize the question
const questionType = question.getType();

// Remove from source
question.parent.removeElement(question);

// Add to target
const targetPage = survey.getPageByName(targetPageName);
let container = targetPage;
if (targetPanelName) {
  container = survey.getAllPanels().find(p => p.name === targetPanelName);
}
const newQuestion = container.addNewQuestion(questionType, json.name, index);
newQuestion.fromJSON(json);
```

---

### 12. `get_question`

**Description:** Gets the full property details of a specific question.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "surveyId": { "type": "string" },
    "questionName": { "type": "string", "description": "Question name." }
  },
  "required": ["questionName"]
}
```

**SurveyJS API Mapping:**
```typescript
// Source: packages/survey-core/src/survey.ts, line 6378
const question = survey.getQuestionByName(questionName);
const json = question.toJSON();  // Full serialized form

const result = {
  name: question.name,
  type: question.getType(),
  title: question.title,
  description: question.description,
  visible: question.visible,
  isRequired: question.isRequired,
  readOnly: question.readOnly,
  value: question.value,
  defaultValue: question.defaultValue,
  page: question.page?.name,
  parentPanel: question.parent?.name,
  // Full JSON for detailed inspection
  json: json
};
```

---

## Source Code References

| API | File | Line |
|-----|------|------|
| `survey.addNewPage(name, index)` | `packages/survey-core/src/survey.ts` | 6346 |
| `survey.removePage(page)` | `packages/survey-core/src/survey.ts` | 6363 |
| `survey.getPageByName(name)` | `packages/survey-core/src/survey.ts` | 6463 |
| `survey.getQuestionByName(name, caseInsensitive?)` | `packages/survey-core/src/survey.ts` | 6378 |
| `survey.getAllQuestions(visibleOnly?)` | `packages/survey-core/src/survey.ts` | 6487 |
| `survey.getAllPanels(visibleOnly?)` | `packages/survey-core/src/survey.ts` | 6563 |
| `container.addNewQuestion(type, name, index)` | `packages/survey-core/src/panel.ts` | 1988 |
| `container.addNewPanel(name)` | `packages/survey-core/src/panel.ts` | 2005 |
| `container.addElement(element, index)` | `packages/survey-core/src/panel.ts` | 1913 |
| `container.removeElement(element)` | `packages/survey-core/src/panel.ts` | 2023 |
