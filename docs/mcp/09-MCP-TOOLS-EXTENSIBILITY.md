# MCP Tools — Extensibility

> **Category:** Registering custom question types, adding custom properties, and registering expression functions.
> **Sources:** `packages/survey-core/src/question_custom.ts`, `packages/survey-core/src/jsonobject.ts`, `packages/survey-core/src/functionsfactory.ts`.

---

## Tool Summary

| # | Tool Name | Description |
|---|-----------|-------------|
| 1 | `register_custom_question` | Register a custom or composite question type |
| 2 | `remove_custom_question` | Remove a registered custom question type |
| 3 | `add_custom_property` | Add a custom property to an existing question type |
| 4 | `register_expression_function` | Register a custom expression function |

---

## Custom Question Types

SurveyJS supports two kinds of custom questions:

1. **Specialized (Single):** A custom type that wraps a single built-in question type with preset defaults.
2. **Composite:** A custom type composed of multiple questions that behaves as a single question.

Both are registered via `ComponentCollection.Instance.add(json)`.

---

## Tool Definitions

### 1. `register_custom_question`

**Description:** Registers a new custom question type that can be used like any built-in type.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "name": {
      "type": "string",
      "description": "Type name for the custom question (e.g., 'country-selector')."
    },
    "title": {
      "type": "string",
      "description": "Display title in toolbox."
    },
    "questionJSON": {
      "type": "object",
      "description": "For specialized type: JSON for underlying question.",
      "properties": {
        "type": { "type": "string", "description": "Built-in type to wrap." },
        "choices": { "type": "array" },
        "placeholder": { "type": "string" }
      }
    },
    "elementsJSON": {
      "type": "array",
      "description": "For composite type: array of question definitions.",
      "items": {
        "type": "object",
        "properties": {
          "type": { "type": "string" },
          "name": { "type": "string" },
          "title": { "type": "string" }
        },
        "required": ["type", "name"]
      }
    },
    "properties": {
      "type": "array",
      "description": "Custom properties for this question type.",
      "items": {
        "type": "object",
        "properties": {
          "name": { "type": "string" },
          "type": { "type": "string", "default": "string" },
          "default": { "description": "Default value." },
          "choices": { "type": "array", "description": "For dropdown-like properties." },
          "category": { "type": "string" },
          "isRequired": { "type": "boolean" }
        },
        "required": ["name"]
      }
    },
    "iconName": { "type": "string", "description": "Icon identifier." },
    "defaultQuestionTitle": { "type": "string", "description": "Default title for new instances." }
  },
  "required": ["name"]
}
```

**SurveyJS API Mapping:**
```typescript
// Source: packages/survey-core/src/question_custom.ts
// ComponentCollection.Instance.add(json) — line 439

// SPECIALIZED type — wraps single question
ComponentCollection.Instance.add({
  name: "country-selector",
  title: "Country Selector",
  questionJSON: {
    type: "dropdown",
    placeholder: "Select a country...",
    choicesByUrl: {
      url: "https://restcountries.com/v3.1/all",
      valueName: "cca2",
      titleName: "name.common"
    }
  }
});

// COMPOSITE type — multiple questions
ComponentCollection.Instance.add({
  name: "full-address",
  title: "Full Address",
  elementsJSON: [
    { type: "text", name: "street", title: "Street Address" },
    { type: "text", name: "city", title: "City" },
    { type: "dropdown", name: "state", title: "State",
      choices: ["CA", "NY", "TX", "FL"] },
    { type: "text", name: "zip", title: "ZIP Code",
      inputType: "number", maxLength: 5 }
  ]
});
```

**Example Calls:**

```json
// Register a specialized "yes-no" question
{
  "tool": "register_custom_question",
  "arguments": {
    "name": "yes-no",
    "title": "Yes/No Question",
    "questionJSON": {
      "type": "radiogroup",
      "choices": [
        { "value": "yes", "text": "Yes" },
        { "value": "no", "text": "No" }
      ],
      "colCount": 2
    }
  }
}

// Register a composite "contact-info" question
{
  "tool": "register_custom_question",
  "arguments": {
    "name": "contact-info",
    "title": "Contact Information",
    "elementsJSON": [
      { "type": "text", "name": "firstName", "title": "First Name", "isRequired": true },
      { "type": "text", "name": "lastName", "title": "Last Name", "isRequired": true },
      { "type": "text", "name": "email", "title": "Email", "inputType": "email" },
      { "type": "text", "name": "phone", "title": "Phone", "inputType": "tel" }
    ]
  }
}
```

---

### 2. `remove_custom_question`

**Description:** Removes a previously registered custom question type.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "name": { "type": "string", "description": "Custom question type name to remove." }
  },
  "required": ["name"]
}
```

**SurveyJS API Mapping:**
```typescript
// Source: packages/survey-core/src/question_custom.ts, line 459
ComponentCollection.Instance.remove(name);
```

---

### 3. `add_custom_property`

**Description:** Adds a custom property to an existing question type (built-in or custom). The property becomes available on all questions of that type.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "className": {
      "type": "string",
      "description": "Target class name (e.g., 'question', 'dropdown', 'survey', 'page')."
    },
    "property": {
      "type": "object",
      "description": "Property definition.",
      "properties": {
        "name": { "type": "string", "description": "Property name." },
        "type": {
          "type": "string",
          "description": "Property type.",
          "enum": ["string", "boolean", "number", "text", "html", "condition", "expression", "itemvalue[]", "color"]
        },
        "default": { "description": "Default value." },
        "choices": {
          "type": "array",
          "description": "Enumerated choices for the property."
        },
        "isRequired": { "type": "boolean" },
        "isLocalizable": { "type": "boolean", "description": "Supports localization." },
        "category": { "type": "string", "description": "Property category for editor." },
        "visibleIndex": { "type": "number", "description": "Display order in editor." }
      },
      "required": ["name"]
    }
  },
  "required": ["className", "property"]
}
```

**SurveyJS API Mapping:**
```typescript
// Source: packages/survey-core/src/jsonobject.ts, line 1423
Serializer.addProperty(className, property);

// Examples:
Serializer.addProperty("question", {
  name: "score",
  type: "number",
  default: 0,
  category: "scoring"
});

// Add a tag property to all questions
Serializer.addProperty("question", {
  name: "tag:string",
  default: ""
});

// Add choices to a string property
Serializer.addProperty("survey", {
  name: "purpose",
  choices: ["feedback", "assessment", "registration", "quiz"],
  default: "feedback"
});
```

**Scope of `className`:**

| className | Affects |
|-----------|---------|
| `"question"` | All question types |
| `"selectbase"` | All select-based questions (dropdown, checkbox, radiogroup, tagbox, ranking, imagepicker) |
| `"dropdown"` | Only dropdown questions |
| `"text"` | Only text questions |
| `"survey"` | The survey itself |
| `"page"` | All pages |
| `"panel"` | All panels |
| `"itemvalue"` | Choice items |

**Example Call:**
```json
{
  "tool": "add_custom_property",
  "arguments": {
    "className": "question",
    "property": {
      "name": "helpUrl",
      "type": "string",
      "default": "",
      "category": "general"
    }
  }
}
```

---

### 4. `register_expression_function`

**Description:** Registers a custom function that can be used in SurveyJS expressions (visibleIf, calculated values, expression questions, etc.).

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "name": {
      "type": "string",
      "description": "Function name to use in expressions."
    },
    "body": {
      "type": "string",
      "description": "JavaScript function body. Receives (params) array. Must return a value."
    },
    "isAsync": {
      "type": "boolean",
      "default": false,
      "description": "Whether the function is async."
    },
    "description": {
      "type": "string",
      "description": "Description for documentation."
    }
  },
  "required": ["name", "body"]
}
```

**SurveyJS API Mapping:**
```typescript
// Source: packages/survey-core/src/functionsfactory.ts
// FunctionFactory.Instance.register(name, func, isAsync?) — line 11
// func signature: (params: any[], originalParams?: any[]) => any

// Example: register a BMI calculator function
FunctionFactory.Instance.register("bmi", function(params) {
  const weight = params[0]; // kg
  const height = params[1]; // meters
  if (!weight || !height) return undefined;
  return Math.round(weight / (height * height) * 10) / 10;
});
// Usage in expression: bmi({weight}, {height})

// Example: text transform function
FunctionFactory.Instance.register("uppercase", function(params) {
  return params[0] ? String(params[0]).toUpperCase() : "";
});
// Usage: uppercase({name})

// List all registered functions:
// FunctionFactory.Instance.getAll() — line 33

// Check if function exists:
// FunctionFactory.Instance.hasFunction(name) — line 22

// Unregister:
// FunctionFactory.Instance.unregister(name) — line 18
```

**Security Note:** The `body` parameter contains executable JavaScript. The MCP implementation should:
1. Sandbox function execution
2. Validate function body doesn't access dangerous APIs
3. Consider using `new Function("params", body)` with a restricted scope

**Example Calls:**
```json
// BMI calculator
{
  "tool": "register_expression_function",
  "arguments": {
    "name": "bmi",
    "body": "var w = params[0]; var h = params[1]; if (!w || !h) return undefined; return Math.round(w / (h * h) * 10) / 10;",
    "description": "Calculates BMI from weight (kg) and height (m)"
  }
}

// Score calculator
{
  "tool": "register_expression_function",
  "arguments": {
    "name": "scorePercent",
    "body": "var correct = params[0]; var total = params[1]; if (!total) return 0; return Math.round(correct / total * 100);",
    "description": "Calculates score as percentage"
  }
}
```

---

## Source Code References

| API | File | Line |
|-----|------|------|
| `ComponentCollection.Instance` | `packages/survey-core/src/question_custom.ts` | — |
| `ComponentCollection.Instance.add(json)` | `packages/survey-core/src/question_custom.ts` | 439 |
| `ComponentCollection.Instance.remove(name)` | `packages/survey-core/src/question_custom.ts` | 459 |
| `Serializer.addProperty(className, propertyInfo)` | `packages/survey-core/src/jsonobject.ts` | 1423 |
| `Serializer.removeProperty(className, name)` | `packages/survey-core/src/jsonobject.ts` | 1438 |
| `Serializer.getProperties(className)` | `packages/survey-core/src/jsonobject.ts` | 1202 |
| `Serializer.addClass(name, props, creator, parent)` | `packages/survey-core/src/jsonobject.ts` | 1157 |
| `FunctionFactory.Instance.register()` | `packages/survey-core/src/functionsfactory.ts` | 11 |
| `FunctionFactory.Instance.unregister()` | `packages/survey-core/src/functionsfactory.ts` | 18 |
| `FunctionFactory.Instance.getAll()` | `packages/survey-core/src/functionsfactory.ts` | 33 |
| `FunctionFactory.Instance.hasFunction()` | `packages/survey-core/src/functionsfactory.ts` | 22 |
