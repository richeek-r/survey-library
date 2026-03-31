# MCP Tools — Conditional Logic & Expressions

> **Category:** Managing conditions, triggers, calculated values, and expression evaluation.
> **Sources:** `packages/survey-core/src/trigger.ts`, `packages/survey-core/src/conditions.ts`, `packages/survey-core/src/calculatedValue.ts`, `packages/survey-core/src/functionsfactory.ts`, `packages/survey-core/src/survey.ts`.

---

## Tool Summary

| # | Tool Name | Description |
|---|-----------|-------------|
| 1 | `set_condition` | Set visibleIf / enableIf / requiredIf on any element |
| 2 | `add_trigger` | Add a trigger to the survey |
| 3 | `remove_trigger` | Remove a trigger by index or criteria |
| 4 | `list_triggers` | List all triggers in the survey |
| 5 | `add_calculated_value` | Add a calculated value expression |
| 6 | `remove_calculated_value` | Remove a calculated value by name |
| 7 | `evaluate_expression` | Evaluate an expression against survey data |
| 8 | `get_expression_info` | Get variables and functions used in an expression |

---

## Expression Language Reference

SurveyJS uses a PEG grammar-based expression engine. Key syntax:

| Feature | Syntax | Example |
|---------|--------|---------|
| Question reference | `{questionName}` | `{age}` |
| Comparison | `= != > < >= <=` | `{age} >= 18` |
| Logical AND/OR | `and or` | `{a} = 1 and {b} = 2` |
| Negation | `!` / `not` | `!{agreed}` |
| Contains | `contains` / `notcontains` | `{colors} contains 'red'` |
| Any/All of | `anyof` / `allof` | `{q} anyof ['a','b']` |
| Empty check | `empty` / `notempty` | `{name} notempty` |
| Functions | `functionName(args)` | `age({birthdate})` |
| Arithmetic | `+ - * /` | `{price} * {quantity}` |
| String concat | `+` | `{first} + ' ' + {last}` |
| Ternary | `iif(cond, true, false)` | `iif({a}>1, 'yes', 'no')` |
| Panel/row ref | `{panel.question}`, `{row.column}` | `{row.price} * {row.qty}` |

### Built-in Functions (30+)

| Function | Signature | Description |
|----------|-----------|-------------|
| `sum` | `sum(v1, v2, ...)` | Sum of values |
| `min` | `min(v1, v2, ...)` | Minimum value |
| `max` | `max(v1, v2, ...)` | Maximum value |
| `count` | `count(v1, v2, ...)` | Count of non-empty values |
| `avg` | `avg(v1, v2, ...)` | Average of values |
| `round` | `round(value, decimals?)` | Round number |
| `trunc` | `trunc(value)` | Truncate to integer |
| `iif` | `iif(condition, trueVal, falseVal)` | Conditional value |
| `age` | `age({birthdate})` | Age in years from date |
| `today` | `today()` | Today's date (midnight) |
| `currentDate` | `currentDate()` | Current date/time |
| `currentYear` | `currentYear()` | Current year number |
| `year` | `year(date)` | Year from date |
| `month` | `month(date)` | Month from date (1-12) |
| `day` | `day(date)` | Day from date |
| `weekday` | `weekday(date)` | Day of week (0=Sun) |
| `getDate` | `getDate(date)` | Parse date string |
| `dateDiff` | `dateDiff(d1, d2, unit?)` | Difference in units |
| `dateAdd` | `dateAdd(date, amount, unit?)` | Add to date |
| `diffDays` | `diffDays(d1, d2)` | Days between dates |
| `sumInArray` | `sumInArray({q}, 'col')` | Sum column in matrix |
| `minInArray` | `minInArray({q}, 'col')` | Min column in matrix |
| `maxInArray` | `maxInArray({q}, 'col')` | Max column in matrix |
| `countInArray` | `countInArray({q}, 'col')` | Count in matrix column |
| `avgInArray` | `avgInArray({q}, 'col')` | Avg in matrix column |
| `displayValue` | `displayValue({q})` | Display text of answer |
| `propertyValue` | `propertyValue({q}, 'prop')` | Property value of question |
| `substring` | `substring(str, start, len?)` | Substring extraction |
| `isContainerReady` | `isContainerReady({panel})` | Panel validation check |
| `isDisplayMode` | `isDisplayMode()` | Survey in display mode |
| `getComment` | `getComment({q})` | Comment/other value |

> **Source:** Built-in functions registered in `packages/survey-core/src/functionsfactory.ts`, lines 87–525.

---

## Tool Definitions

### 1. `set_condition`

**Description:** Sets a conditional expression on a survey element. Supports `visibleIf`, `enableIf`, and `requiredIf` on questions, panels, and pages.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "surveyId": { "type": "string" },
    "elementName": { "type": "string", "description": "Name of question, panel, or page." },
    "conditionType": {
      "type": "string",
      "enum": ["visibleIf", "enableIf", "requiredIf"],
      "description": "Type of condition to set."
    },
    "expression": {
      "type": "string",
      "description": "Condition expression. Empty string removes the condition."
    }
  },
  "required": ["elementName", "conditionType", "expression"]
}
```

**SurveyJS API Mapping:**
```typescript
// visibleIf, enableIf, requiredIf are properties on Question, Panel, and Page
// Source: packages/survey-core/src/question.ts (inherits from SurveyElement)
const element = survey.getQuestionByName(elementName)
  || survey.getPageByName(elementName)
  || survey.getPanelByName(elementName);

element[conditionType] = expression;

// The framework internally creates ConditionRunner objects
// Source: packages/survey-core/src/conditions.ts line 245
// ConditionRunner.runValues(values, properties) => boolean
```

**Example Calls:**
```json
// Show email field only when user opts for newsletter
{
  "tool": "set_condition",
  "arguments": {
    "elementName": "email",
    "conditionType": "visibleIf",
    "expression": "{wantsNewsletter} = true"
  }
}

// Require address only for shipping orders
{
  "tool": "set_condition",
  "arguments": {
    "elementName": "shippingAddress",
    "conditionType": "requiredIf",
    "expression": "{deliveryType} = 'shipping'"
  }
}

// Disable discount field when total is zero
{
  "tool": "set_condition",
  "arguments": {
    "elementName": "discountCode",
    "conditionType": "enableIf",
    "expression": "{totalAmount} > 0"
  }
}
```

---

### 2. `add_trigger`

**Description:** Adds a trigger to the survey. Triggers fire when their expression evaluates to true. Six trigger types are supported.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "surveyId": { "type": "string" },
    "triggerType": {
      "type": "string",
      "enum": [
        "visibletrigger",
        "completetrigger",
        "setvaluetrigger",
        "skiptrigger",
        "runexpressiontrigger",
        "copyvaluetrigger"
      ],
      "description": "Type of trigger to create."
    },
    "expression": {
      "type": "string",
      "description": "Condition expression that activates the trigger."
    },
    "properties": {
      "type": "object",
      "description": "Trigger-type-specific properties.",
      "properties": {
        "pages": { "type": "array", "items": { "type": "string" }, "description": "For visibletrigger: page names." },
        "questions": { "type": "array", "items": { "type": "string" }, "description": "For visibletrigger: question names." },
        "setToName": { "type": "string", "description": "For setvaluetrigger/runexpressiontrigger/copyvaluetrigger: target question." },
        "setValue": { "description": "For setvaluetrigger: value to set." },
        "isVariable": { "type": "boolean", "description": "For setvaluetrigger: set as variable instead of question value." },
        "gotoName": { "type": "string", "description": "For skiptrigger: question to focus." },
        "runExpression": { "type": "string", "description": "For runexpressiontrigger: expression to evaluate." },
        "fromName": { "type": "string", "description": "For copyvaluetrigger: source question." },
        "copyDisplayValue": { "type": "boolean", "description": "For copyvaluetrigger: copy display text instead of value." }
      }
    }
  },
  "required": ["triggerType", "expression"]
}
```

**SurveyJS API Mapping:**
```typescript
// Source: packages/survey-core/src/trigger.ts
// Trigger class hierarchy: Trigger → SurveyTrigger → Specific types

// Use Serializer to create the trigger instance
// Source: packages/survey-core/src/jsonobject.ts, line 1362
const triggerJson = {
  type: triggerType,
  expression: expression,
  ...properties
};

// Add to survey's trigger array
// Source: packages/survey-core/src/survey.ts, line 1526
const triggers = survey.triggers.slice();
const trigger = Serializer.createClass(triggerType, triggerJson);
triggers.push(trigger);
survey.triggers = triggers;
```

**Trigger Type Details:**

| Type | Description | Key Properties | Source Line |
|------|-------------|----------------|-------------|
| `visibletrigger` | Toggle visibility of questions/pages | `pages: string[]`, `questions: string[]` | trigger.ts L232 |
| `completetrigger` | Auto-complete survey | *(none extra)* | trigger.ts L264 |
| `setvaluetrigger` | Set a question value | `setToName`, `setValue`, `isVariable` | trigger.ts L290 |
| `skiptrigger` | Skip to a question | `gotoName` | trigger.ts L338 |
| `runexpressiontrigger` | Evaluate expression, optionally store result | `setToName`, `runExpression` | trigger.ts L363 |
| `copyvaluetrigger` | Copy value between questions | `setToName`, `fromName`, `copyDisplayValue` | trigger.ts L401 |

**Example Calls:**
```json
// Auto-complete survey when user declines consent
{
  "tool": "add_trigger",
  "arguments": {
    "triggerType": "completetrigger",
    "expression": "{consent} = false"
  }
}

// Set total price when all items are entered
{
  "tool": "add_trigger",
  "arguments": {
    "triggerType": "setvaluetrigger",
    "expression": "{quantity} notempty and {unitPrice} notempty",
    "properties": {
      "setToName": "totalPrice",
      "setValue": null
    }
  }
}

// Run expression to calculate and store result
{
  "tool": "add_trigger",
  "arguments": {
    "triggerType": "runexpressiontrigger",
    "expression": "{price} notempty",
    "properties": {
      "runExpression": "{price} * {quantity} * (1 - {discount} / 100)",
      "setToName": "finalTotal"
    }
  }
}

// Skip to review page
{
  "tool": "add_trigger",
  "arguments": {
    "triggerType": "skiptrigger",
    "expression": "{fastTrack} = true",
    "properties": {
      "gotoName": "reviewSection"
    }
  }
}
```

---

### 3. `remove_trigger`

**Description:** Removes a trigger from the survey by index or matching criteria.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "surveyId": { "type": "string" },
    "index": { "type": "number", "description": "Zero-based trigger index." },
    "match": {
      "type": "object",
      "description": "Match criteria (used if index not provided).",
      "properties": {
        "triggerType": { "type": "string" },
        "expression": { "type": "string" }
      }
    }
  },
  "required": []
}
```

**SurveyJS API Mapping:**
```typescript
const triggers = survey.triggers.slice();
if (index !== undefined) {
  triggers.splice(index, 1);
} else {
  const idx = triggers.findIndex(t =>
    (!match.triggerType || t.getType() === match.triggerType) &&
    (!match.expression || t.expression === match.expression)
  );
  if (idx >= 0) triggers.splice(idx, 1);
}
survey.triggers = triggers;
```

---

### 4. `list_triggers`

**Description:** Lists all triggers currently defined on the survey.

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
// Source: packages/survey-core/src/survey.ts, line 1526
const result = survey.triggers.map((trigger, index) => ({
  index,
  type: trigger.getType(),
  expression: trigger.expression,
  // Type-specific properties
  ...(trigger.getType() === "setvaluetrigger" && {
    setToName: (trigger as SurveyTriggerSetValue).setToName,
    setValue: (trigger as SurveyTriggerSetValue).setValue
  }),
  ...(trigger.getType() === "skiptrigger" && {
    gotoName: (trigger as SurveyTriggerSkip).gotoName
  }),
  // etc.
}));
```

---

### 5. `add_calculated_value`

**Description:** Adds a calculated value to the survey. Calculated values are named expressions evaluated whenever their dependent values change. Results are stored as survey variables accessible via `{variableName}`.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "surveyId": { "type": "string" },
    "name": {
      "type": "string",
      "description": "Variable name for the calculated value."
    },
    "expression": {
      "type": "string",
      "description": "Expression to evaluate."
    },
    "includeIntoResult": {
      "type": "boolean",
      "default": false,
      "description": "Whether to include this value in survey results data."
    }
  },
  "required": ["name", "expression"]
}
```

**SurveyJS API Mapping:**
```typescript
// Source: packages/survey-core/src/calculatedValue.ts
// CalculatedValue class — line 16
// Constructor: constructor(name?: string, expression?: string) — line 20
// Properties: name (L47), expression (L64), includeIntoResult (L55)

const cv = new CalculatedValue(name, expression);
cv.includeIntoResult = includeIntoResult ?? false;

// Add to survey
// Source: packages/survey-core/src/survey.ts, line 1540
const calculatedValues = survey.calculatedValues.slice();
calculatedValues.push(cv);
survey.calculatedValues = calculatedValues;
```

**Example Calls:**
```json
// Calculate total price
{
  "tool": "add_calculated_value",
  "arguments": {
    "name": "totalPrice",
    "expression": "{quantity} * {unitPrice}",
    "includeIntoResult": true
  }
}

// Calculate age from birthdate
{
  "tool": "add_calculated_value",
  "arguments": {
    "name": "userAge",
    "expression": "age({birthdate})"
  }
}

// Dynamic greeting message
{
  "tool": "add_calculated_value",
  "arguments": {
    "name": "greeting",
    "expression": "iif({gender} = 'male', 'Mr.', iif({gender} = 'female', 'Ms.', '')) + ' ' + {lastName}"
  }
}
```

---

### 6. `remove_calculated_value`

**Description:** Removes a calculated value by its name.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "surveyId": { "type": "string" },
    "name": { "type": "string", "description": "Name of the calculated value to remove." }
  },
  "required": ["name"]
}
```

**SurveyJS API Mapping:**
```typescript
const calculatedValues = survey.calculatedValues.filter(cv => cv.name !== name);
survey.calculatedValues = calculatedValues;
```

---

### 7. `evaluate_expression`

**Description:** Evaluates a SurveyJS expression against the current survey data and returns the result. Useful for testing expressions before assigning them.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "surveyId": { "type": "string" },
    "expression": {
      "type": "string",
      "description": "Expression to evaluate."
    },
    "data": {
      "type": "object",
      "description": "Optional: data context to evaluate against (overrides survey data)."
    }
  },
  "required": ["expression"]
}
```

**SurveyJS API Mapping:**
```typescript
// Option 1: Use survey.runExpression()
// Source: packages/survey-core/src/survey.ts, line 2621
const result = survey.runExpression(expression);

// Option 2: Use survey.runCondition() for boolean conditions
// Source: packages/survey-core/src/survey.ts, line 2649
const condResult = survey.runCondition(expression);

// Option 3: Direct ExpressionRunner for custom data context
// Source: packages/survey-core/src/conditions.ts, line 259
const runner = new ExpressionRunner(expression);
const result = runner.runValues(data || survey.getFilteredValues(), survey.getFilteredProperties());
```

**Example Call:**
```json
{
  "tool": "evaluate_expression",
  "arguments": {
    "expression": "{price} * {quantity} * (1 + {taxRate} / 100)",
    "data": { "price": 25.99, "quantity": 3, "taxRate": 8.5 }
  }
}
// Returns: 84.6
```

---

### 8. `get_expression_info`

**Description:** Analyzes an expression and returns the variables it references and any functions it uses. Useful for understanding dependencies.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "expression": {
      "type": "string",
      "description": "Expression to analyze."
    }
  },
  "required": ["expression"]
}
```

**SurveyJS API Mapping:**
```typescript
// Source: packages/survey-core/src/conditions.ts
// ExpressionExecutor — line 129
const executor = new ExpressionExecutor(expression);

// getVariables() — line 157
const variables = executor.getVariables();  // e.g., ["price", "quantity", "taxRate"]

// hasFunction() — line 164
const usesFunction = executor.hasFunction();  // true if expression uses any function

// isAsync — line 167
const isAsync = executor.isAsync;  // true if expression uses async functions

// canRun() — line 171
const valid = executor.canRun();  // true if expression parsed successfully
```

**Example Result:**
```json
{
  "expression": "{price} * {quantity} * (1 + {taxRate} / 100)",
  "variables": ["price", "quantity", "taxRate"],
  "hasFunction": false,
  "isAsync": false,
  "isValid": true
}
```

---

## Source Code References

| API | File | Line |
|-----|------|------|
| `Trigger` base class | `packages/survey-core/src/trigger.ts` | 15 |
| `SurveyTrigger` | `packages/survey-core/src/trigger.ts` | 204 |
| `SurveyTriggerVisible` | `packages/survey-core/src/trigger.ts` | 232 |
| `SurveyTriggerComplete` | `packages/survey-core/src/trigger.ts` | 264 |
| `SurveyTriggerSetValue` | `packages/survey-core/src/trigger.ts` | 290 |
| `SurveyTriggerSkip` | `packages/survey-core/src/trigger.ts` | 338 |
| `SurveyTriggerRunExpression` | `packages/survey-core/src/trigger.ts` | 363 |
| `SurveyTriggerCopyValue` | `packages/survey-core/src/trigger.ts` | 401 |
| `survey.triggers` | `packages/survey-core/src/survey.ts` | 1526 |
| `survey.calculatedValues` | `packages/survey-core/src/survey.ts` | 1540 |
| `survey.runExpression()` | `packages/survey-core/src/survey.ts` | 2621 |
| `survey.runCondition()` | `packages/survey-core/src/survey.ts` | 2649 |
| `ConditionRunner` | `packages/survey-core/src/conditions.ts` | 245 |
| `ExpressionRunner` | `packages/survey-core/src/conditions.ts` | 259 |
| `ExpressionExecutor` | `packages/survey-core/src/conditions.ts` | 129 |
| `CalculatedValue` | `packages/survey-core/src/calculatedValue.ts` | 14 |
| `FunctionFactory.Instance` | `packages/survey-core/src/functionsfactory.ts` | 7 |
