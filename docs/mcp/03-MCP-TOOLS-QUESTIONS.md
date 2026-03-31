# MCP Tools — Question Configuration

> **Category:** Configuring question properties, managing choices, columns, and items.
> **Sources:** `packages/survey-core/src/question.ts`, `packages/survey-core/src/question_baseselect.ts`, `packages/survey-core/src/itemvalue.ts`, `packages/survey-core/src/jsonobject.ts`.

---

## Tool Summary

| # | Tool Name | Description |
|---|-----------|-------------|
| 1 | `set_question_property` | Set any property on a question |
| 2 | `get_question_properties` | Get all properties for a question type |
| 3 | `set_question_choices` | Set/replace choices for select-based questions |
| 4 | `add_choice` | Add a single choice item |
| 5 | `remove_choice` | Remove a choice item by value |
| 6 | `set_matrix_columns` | Configure matrix columns |
| 7 | `set_matrix_rows` | Configure matrix rows |
| 8 | `configure_dynamic_panel` | Configure paneldynamic template elements |

---

## Tool Definitions

### 1. `set_question_property`

**Description:** Sets a property on an existing question. Supports all properties defined in the Serializer for the question's type, including inherited properties.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "surveyId": { "type": "string" },
    "questionName": { "type": "string", "description": "Target question name." },
    "property": { "type": "string", "description": "Property name to set." },
    "value": { "description": "Value to set. Type depends on the property." }
  },
  "required": ["questionName", "property", "value"]
}
```

**SurveyJS API Mapping:**
```typescript
// Source: packages/survey-core/src/base.ts — setPropertyValue
const question = survey.getQuestionByName(questionName);  // survey.ts line 6378

// Validate property exists for this type
const questionType = question.getType();
const properties = Serializer.getProperties(questionType);  // jsonobject.ts line 1202
const propInfo = properties.find(p => p.name === property);
if (!propInfo) throw new Error(`Property '${property}' not found on type '${questionType}'`);

// Set the property
question[property] = value;
// OR for programmatic access:
question.setPropertyValue(property, value);
```

**Common Properties by Question Type:**

All questions inherit from `"question"`:
| Property | Type | Example |
|----------|------|---------|
| `title` | `string` | `"What is your name?"` |
| `description` | `string` | `"Please enter your full name"` |
| `isRequired` | `boolean` | `true` |
| `visible` | `boolean` | `true` |
| `visibleIf` | `string` | `"{age} >= 18"` |
| `enableIf` | `string` | `"{consent} = true"` |
| `requiredIf` | `string` | `"{showField} = true"` |
| `defaultValue` | `any` | `"John"` |
| `defaultValueExpression` | `string` | `"today()"` |
| `readOnly` | `boolean` | `false` |
| `startWithNewLine` | `boolean` | `true` |
| `width` | `string` | `"50%"` |
| `titleLocation` | `string` | `"top"`, `"left"`, `"hidden"` |

Text-specific (`"text"`, `"comment"`):
| Property | Type | Example |
|----------|------|---------|
| `inputType` | `string` | `"email"`, `"number"`, `"date"` |
| `placeholder` | `string` | `"Enter value..."` |
| `maxLength` | `number` | `100` |
| `maskType` | `string` | `"pattern"`, `"numeric"` |

Select-specific (`"dropdown"`, `"checkbox"`, `"radiogroup"`, etc.):
| Property | Type | Example |
|----------|------|---------|
| `choices` | `array` | `["A", "B", "C"]` |
| `choicesOrder` | `string` | `"asc"`, `"random"` |
| `showOtherItem` | `boolean` | `true` |
| `showNoneItem` | `boolean` | `true` |
| `colCount` | `number` | `2` |

**Example Call:**
```json
{
  "tool": "set_question_property",
  "arguments": {
    "questionName": "email",
    "property": "visibleIf",
    "value": "{wantsNewsletter} = true"
  }
}
```

---

### 2. `get_question_properties`

**Description:** Returns all available properties for a given question type, including inherited properties from parent types in the Serializer hierarchy.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "questionType": {
      "type": "string",
      "description": "Question type to get properties for (e.g., 'dropdown', 'text', 'matrix')."
    },
    "questionName": {
      "type": "string",
      "description": "Alternatively, get properties for an existing question by name."
    }
  },
  "required": []
}
```

**SurveyJS API Mapping:**
```typescript
// Source: packages/survey-core/src/jsonobject.ts, line 1202
const properties = Serializer.getProperties(questionType);

// Returns Array<JsonObjectProperty> with:
// - name: string
// - type: string (e.g., "string", "boolean", "number", "itemvalue[]")
// - default: any
// - choices: any[] (if enum-like)
// - isRequired: boolean
// - isLocalizable: boolean
// - visible: boolean
// - category: string
```

**Example Result:**
```json
{
  "questionType": "dropdown",
  "properties": [
    { "name": "name", "type": "string", "isRequired": true },
    { "name": "title", "type": "string", "isLocalizable": true },
    { "name": "choices", "type": "itemvalue[]", "default": [] },
    { "name": "placeholder", "type": "string", "isLocalizable": true, "default": "" },
    { "name": "allowClear", "type": "boolean", "default": true },
    { "name": "searchEnabled", "type": "boolean", "default": true },
    { "name": "choicesOrder", "type": "string", "choices": ["none", "asc", "desc", "random"] },
    { "name": "isRequired", "type": "boolean", "default": false },
    { "name": "visibleIf", "type": "condition", "default": "" }
  ],
  "inheritanceChain": ["dropdown", "selectbase", "question"]
}
```

---

### 3. `set_question_choices`

**Description:** Sets or replaces the choices array for select-based questions (dropdown, checkbox, radiogroup, tagbox, ranking, imagepicker).

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "surveyId": { "type": "string" },
    "questionName": { "type": "string", "description": "Target question name." },
    "choices": {
      "type": "array",
      "description": "Array of choices. Items can be strings, numbers, or objects with value/text.",
      "items": {
        "oneOf": [
          { "type": "string" },
          { "type": "number" },
          {
            "type": "object",
            "properties": {
              "value": { "description": "Choice value (stored in data)." },
              "text": { "type": "string", "description": "Display text." },
              "visibleIf": { "type": "string", "description": "Conditional visibility expression." },
              "enableIf": { "type": "string", "description": "Conditional enable expression." }
            },
            "required": ["value"]
          }
        ]
      }
    }
  },
  "required": ["questionName", "choices"]
}
```

**SurveyJS API Mapping:**
```typescript
// Source: packages/survey-core/src/question_baseselect.ts
// choices is a @propertyArray of ItemValue objects
const question = survey.getQuestionByName(questionName);

// Simple string choices — auto-wrapped as ItemValue
question.choices = ["Option A", "Option B", "Option C"];

// Object choices
question.choices = [
  { value: "us", text: "United States" },
  { value: "uk", text: "United Kingdom" }
];

// ItemValue class is defined in packages/survey-core/src/itemvalue.ts
// Each choice becomes an ItemValue with: value, text (localizable), visibleIf, enableIf
```

**Example Call:**
```json
{
  "tool": "set_question_choices",
  "arguments": {
    "questionName": "favoriteColor",
    "choices": [
      { "value": "red", "text": "Red" },
      { "value": "blue", "text": "Blue" },
      { "value": "green", "text": "Green", "visibleIf": "{showAllColors} = true" }
    ]
  }
}
```

---

### 4. `add_choice`

**Description:** Adds a single choice item to a select-based question without replacing existing choices.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "surveyId": { "type": "string" },
    "questionName": { "type": "string" },
    "value": { "description": "Choice value." },
    "text": { "type": "string", "description": "Display text (optional)." },
    "index": { "type": "number", "description": "Position to insert (-1 = end)." },
    "visibleIf": { "type": "string", "description": "Conditional visibility." },
    "enableIf": { "type": "string", "description": "Conditional enable." }
  },
  "required": ["questionName", "value"]
}
```

**SurveyJS API Mapping:**
```typescript
// Source: packages/survey-core/src/itemvalue.ts, packages/survey-core/src/question_baseselect.ts
const question = survey.getQuestionByName(questionName);
const item = new ItemValue(value, text);
if (visibleIf) item.visibleIf = visibleIf;
if (enableIf) item.enableIf = enableIf;

if (index >= 0) {
  question.choices.splice(index, 0, item);
} else {
  question.choices.push(item);
}
```

---

### 5. `remove_choice`

**Description:** Removes a choice item by its value from a select-based question.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "surveyId": { "type": "string" },
    "questionName": { "type": "string" },
    "value": { "description": "Value of the choice to remove." }
  },
  "required": ["questionName", "value"]
}
```

**SurveyJS API Mapping:**
```typescript
const question = survey.getQuestionByName(questionName);
const index = question.choices.findIndex(c => c.value === value);
if (index >= 0) {
  question.choices.splice(index, 1);
}
```

---

### 6. `set_matrix_columns`

**Description:** Sets column definitions for matrix questions (matrix, matrixdropdown, matrixdynamic).

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "surveyId": { "type": "string" },
    "questionName": { "type": "string" },
    "columns": {
      "type": "array",
      "description": "Column definitions.",
      "items": {
        "type": "object",
        "properties": {
          "name": { "type": "string", "description": "Column name." },
          "title": { "type": "string", "description": "Column title." },
          "cellType": {
            "type": "string",
            "description": "Cell question type for matrixdropdown/matrixdynamic.",
            "enum": ["dropdown", "checkbox", "radiogroup", "text", "comment", "boolean", "expression", "rating", "tagbox"]
          },
          "isRequired": { "type": "boolean" },
          "choices": { "type": "array", "description": "Choices for select-type cells." },
          "visibleIf": { "type": "string" },
          "enableIf": { "type": "string" },
          "totalType": { "type": "string", "enum": ["none", "sum", "count", "min", "max", "avg"] },
          "totalExpression": { "type": "string" }
        },
        "required": ["name"]
      }
    }
  },
  "required": ["questionName", "columns"]
}
```

**SurveyJS API Mapping:**
```typescript
// For "matrix" type: columns are ItemValue[] (simple answer options)
// Source: packages/survey-core/src/question_matrix.ts
const matrixQ = survey.getQuestionByName(questionName);
matrixQ.columns = columns.map(c => ({ value: c.name || c.value, text: c.title || c.text }));

// For "matrixdropdown" / "matrixdynamic": columns are MatrixDropdownColumn[]
// Source: packages/survey-core/src/question_matrixdropdownbase.ts
// Columns are complex objects with cellType, choices, validators, etc.
// Best approach: set via JSON
const json = matrixQ.toJSON();
json.columns = columns;
matrixQ.fromJSON(json);
```

**Example Call:**
```json
{
  "tool": "set_matrix_columns",
  "arguments": {
    "questionName": "employees",
    "columns": [
      { "name": "name", "title": "Full Name", "cellType": "text", "isRequired": true },
      { "name": "department", "title": "Department", "cellType": "dropdown",
        "choices": ["Engineering", "Marketing", "Sales", "HR"] },
      { "name": "salary", "title": "Annual Salary", "cellType": "text",
        "inputType": "number" },
      { "name": "total", "title": "Total", "cellType": "expression",
        "expression": "{row.salary} * 12", "totalType": "sum" }
    ]
  }
}
```

---

### 7. `set_matrix_rows`

**Description:** Sets row definitions for matrix and matrixdropdown questions.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "surveyId": { "type": "string" },
    "questionName": { "type": "string" },
    "rows": {
      "type": "array",
      "description": "Row definitions.",
      "items": {
        "oneOf": [
          { "type": "string" },
          {
            "type": "object",
            "properties": {
              "value": { "description": "Row value/key." },
              "text": { "type": "string", "description": "Row display text." },
              "visibleIf": { "type": "string" }
            },
            "required": ["value"]
          }
        ]
      }
    }
  },
  "required": ["questionName", "rows"]
}
```

**SurveyJS API Mapping:**
```typescript
// Source: packages/survey-core/src/question_matrix.ts
const matrixQ = survey.getQuestionByName(questionName);
matrixQ.rows = rows;
// rows are ItemValue[] — can be strings or {value, text} objects
```

---

### 8. `configure_dynamic_panel`

**Description:** Configures the template elements and properties of a paneldynamic question.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "surveyId": { "type": "string" },
    "questionName": { "type": "string", "description": "paneldynamic question name." },
    "templateElements": {
      "type": "array",
      "description": "Questions inside each dynamic panel instance.",
      "items": {
        "type": "object",
        "description": "Question JSON definition.",
        "properties": {
          "type": { "type": "string" },
          "name": { "type": "string" },
          "title": { "type": "string" }
        },
        "required": ["type", "name"]
      }
    },
    "panelCount": { "type": "number", "description": "Initial panel count." },
    "minPanelCount": { "type": "number" },
    "maxPanelCount": { "type": "number" },
    "templateTitle": { "type": "string", "description": "Title template (supports {panelIndex})." },
    "displayMode": { "type": "string", "enum": ["list", "carousel", "tab"] }
  },
  "required": ["questionName", "templateElements"]
}
```

**SurveyJS API Mapping:**
```typescript
// Source: packages/survey-core/src/question_paneldynamic.ts
const pdQ = survey.getQuestionByName(questionName);

// Set template elements via JSON
const json = pdQ.toJSON();
json.templateElements = templateElements;
if (templateTitle) json.templateTitle = templateTitle;
if (panelCount !== undefined) json.panelCount = panelCount;
if (minPanelCount !== undefined) json.minPanelCount = minPanelCount;
if (maxPanelCount !== undefined) json.maxPanelCount = maxPanelCount;
if (displayMode) json.displayMode = displayMode;
pdQ.fromJSON(json);
```

**Example Call:**
```json
{
  "tool": "configure_dynamic_panel",
  "arguments": {
    "questionName": "contacts",
    "templateTitle": "Contact #{panelIndex}",
    "templateElements": [
      { "type": "text", "name": "contactName", "title": "Name", "isRequired": true },
      { "type": "text", "name": "phone", "title": "Phone", "inputType": "tel" },
      { "type": "dropdown", "name": "relationship", "title": "Relationship",
        "choices": ["Spouse", "Parent", "Sibling", "Friend"] }
    ],
    "panelCount": 1,
    "minPanelCount": 1,
    "maxPanelCount": 5
  }
}
```

---

## Source Code References

| API | File | Line |
|-----|------|------|
| `Serializer.getProperties(className)` | `packages/survey-core/src/jsonobject.ts` | 1202 |
| `question.setPropertyValue(name, val)` | `packages/survey-core/src/base.ts` | inherited |
| `question.choices` (setter) | `packages/survey-core/src/question_baseselect.ts` | `@propertyArray` |
| `ItemValue` class | `packages/survey-core/src/itemvalue.ts` | — |
| `MatrixDropdownColumn` | `packages/survey-core/src/question_matrixdropdowncolumn.ts` | — |
| `QuestionPanelDynamicModel` | `packages/survey-core/src/question_paneldynamic.ts` | — |
