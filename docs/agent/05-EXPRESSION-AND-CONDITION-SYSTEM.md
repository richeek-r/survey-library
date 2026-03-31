# SurveyJS Expression & Condition System

> **Audience:** AI agents and developers writing expressions, conditions, triggers, and calculated values in SurveyJS.
> **Scope:** Expression syntax, operators, built-in functions, condition/expression runners, triggers, calculated values, and expression properties.

---

## Table of Contents

- [1. Expression Syntax](#1-expression-syntax)
- [2. Operator Reference](#2-operator-reference)
- [3. Variables & Literals](#3-variables--literals)
- [4. Built-In Functions](#4-built-in-functions)
- [5. ConditionRunner vs ExpressionRunner](#5-conditionrunner-vs-expressionrunner)
- [6. Expression Properties on Questions](#6-expression-properties-on-questions)
- [7. Trigger Types](#7-trigger-types)
- [8. Calculated Values](#8-calculated-values)
- [9. Expression Evaluation Pipeline](#9-expression-evaluation-pipeline)

---

## 1. Expression Syntax

Expressions are strings evaluated at runtime. They are used in:
- **Conditions** (`visibleIf`, `enableIf`, `requiredIf`) — evaluate to boolean
- **Value expressions** (`defaultValueExpression`, `setValueExpression`) — evaluate to any type
- **Triggers** — `expression` (boolean), `runExpression` (any)
- **Calculated values** — evaluate to any type
- **Validators** — `ExpressionValidator.expression` (boolean)
- **Completion** — `completedHtmlOnCondition`, `navigateToUrlOnCondition`

### Grammar

The expression parser is generated from a PEG grammar (`packages/survey-core/src/expressions/grammar.pegjs`). Parsing is done by `ConditionsParser` in `conditionsParser.ts`, which delegates to the generated `expressionParser.ts`.

**Legacy syntax normalization** (applied before parsing):
| Legacy | Normalized |
|---|---|
| `=>` | `>=` |
| `=<` | `<=` |
| `<>` | `!=` |
| `equals` | `equal` |
| `notequals` | `notequal` |

---

## 2. Operator Reference

### Operator Precedence (lowest to highest)

| Prec. | Operators | Description |
|---|---|---|
| 1 | `\|\|`, `or` | Logical OR |
| 2 | `&&`, `and` | Logical AND |
| 3 | `<=`, `>=`, `==`, `=`, `!=`, `<`, `>` (+ keyword forms) | Comparison |
| 4 | `+`, `-` | Addition / Subtraction |
| 5 | `*`, `/`, `%` | Multiplication / Division / Modulo |
| 6 | `^`, `power` | Exponentiation |
| 7 | `contains`/`*=`, `notcontains`, `anyof`, `allof`, `noneof` | Collection operators |
| 8 | `!`/`negate`, `empty`, `notempty`, `()`, function calls | Unary / Atoms |

### Binary Operators

| Operator | Syntax | Type | Description |
|---|---|---|---|
| Logical OR | `\|\|`, `or` | `boolean` | True if either operand is truthy |
| Logical AND | `&&`, `and` | `boolean` | True if both operands are truthy |
| Equal | `==`, `=`, `equal` | `boolean` | Loose equality (supports date conversion) |
| Not Equal | `!=`, `notequal` | `boolean` | Inequality |
| Greater | `>`, `greater` | `boolean` | Greater than |
| Less | `<`, `less` | `boolean` | Less than |
| Greater/Equal | `>=`, `greaterorequal` | `boolean` | Greater than or equal |
| Less/Equal | `<=`, `lessorequal` | `boolean` | Less than or equal |
| Add | `+` | `number`/`string` | Numeric addition or string/array concatenation |
| Subtract | `-` | `number` | Subtraction |
| Multiply | `*` | `number` | Multiplication |
| Divide | `/` | `number` | Division (returns `null` if divisor is 0) |
| Modulo | `%` | `number` | Modulo (returns `null` if divisor is 0) |
| Power | `^`, `power` | `number` | Exponentiation (`Math.pow`) |
| Contains | `*=`, `contains`, `contain` | `boolean` | Left contains right (array membership or substring) |
| Not Contains | `notcontains`, `notcontain` | `boolean` | Left does NOT contain right |
| Any Of | `anyof` | `boolean` | Left array contains any element from right array |
| All Of | `allof` | `boolean` | Left array contains ALL elements from right array |
| None Of | `noneof` | `boolean` | Left array contains NONE of right array elements |

**Arithmetic behavior:** Empty values are automatically coerced to `0` (numeric), `""` (string), or `[]` (array) based on the other operand's type.

### Unary Operators

| Operator | Syntax | Position | Description |
|---|---|---|---|
| Empty | `empty` | Postfix (`{x} empty`) | True if value is empty (null, undefined, `""`, `[]`, `{}`) |
| Not Empty | `notempty` | Postfix (`{x} notempty`) | True if value is NOT empty |
| Negate | `!`, `negate` | Prefix (`!expr`, `negate expr`) | Logical NOT |

---

## 3. Variables & Literals

### Variable References

Variables are referenced with curly braces: `{variableName}`

```
{questionName}                    // Question value by name
{panel.questionName}              // Question inside a panel (by name)
{row.columnName}                  // Matrix column value (in row context)
{calcValueName}                   // Calculated value
{pageno}                          // Built-in: current page number
{pagecount}                       // Built-in: total visible pages
{correctedanswers}                // Built-in: correct answers count
{incorrectanswers}                // Built-in: incorrect answers count
{questioncount}                   // Built-in: total question count
{locale}                          // Built-in: current locale string
```

**Type conversion disable:** Prefix with `#` to prevent automatic type conversion: `{#questionName}`. The character is configurable via `settings.expressionDisableConversionChar`.

### Literals

| Type | Syntax | Examples |
|---|---|---|
| Boolean | `true`, `false` | Case-insensitive |
| Number (integer) | Digits | `123`, `0`, `-42` |
| Number (float) | Digits with `.` | `1.5`, `3.14` |
| Number (hex) | `0x` prefix | `0xFF` |
| String | Single or double quotes | `'hello'`, `"world"` |
| Null | `null`, `undefined` | Both parse to `null` |
| Array | Square brackets | `[1, 2, 3]`, `['a', 'b']` |

**String escaping:** Use backslash inside quotes: `'it\'s'`, `"say \"hello\""`.

**Auto-conversion of `Const` operands:**
- `"true"` / `"false"` → boolean
- Quoted strings → unquoted
- Numeric strings → numbers
- Bare words remain strings

---

## 4. Built-In Functions

### Aggregate Functions

| Function | Parameters | Returns | Description |
|---|---|---|---|
| `sum(...)` | `...values` | `number` | Sum of all arguments (arrays are flattened) |
| `min(...)` | `...values` | `number` | Minimum value |
| `max(...)` | `...values` | `number` | Maximum value |
| `count(...)` | `...values` | `number` | Count of all values (arrays flattened) |
| `avg(...)` | `...values` | `number` | Average (sum/count), returns 0 if empty |
| `round(n, p?)` | `number`, `precision?` | `number` | Round to `p` decimal places (default 0) |
| `trunc(n, p?)` | `number`, `precision?` | `number` | Truncate to `p` decimal places (default -1 = integer) |

### Array Aggregate Functions

For use with dynamic panels and matrix dynamic:

| Function | Parameters | Returns | Description |
|---|---|---|---|
| `sumInArray(arr, prop, cond?)` | `array`, `propName`, `conditionExpr?` | `number` | Sum property values from array objects, optional filter |
| `minInArray(arr, prop, cond?)` | `array`, `propName`, `conditionExpr?` | `number` | Minimum property value |
| `maxInArray(arr, prop, cond?)` | `array`, `propName`, `conditionExpr?` | `number` | Maximum property value |
| `countInArray(arr, prop, cond?)` | `array`, `propName`, `conditionExpr?` | `number` | Count of non-empty property values |
| `avgInArray(arr, prop, cond?)` | `array`, `propName`, `conditionExpr?` | `number` | Average = sumInArray/countInArray |

**Example:**
```
sumInArray({orderItems}, 'total')
countInArray({employees}, 'name', '{salary} > 50000')
```

### Conditional Function

| Function | Parameters | Returns | Description |
|---|---|---|---|
| `iif(cond, t, f?)` | `condition`, `trueVal`, `falseVal?` | `any` | If `condition` truthy → `trueVal`, else `falseVal` (or `undefined`) |

**Example:**
```
iif({age} >= 18, 'Adult', 'Minor')
```

### Date Functions

| Function | Parameters | Returns | Description |
|---|---|---|---|
| `getDate(str)` | `dateStr` | `Date` | Parse string to Date |
| `age(date, type?)` | `birthDate`, `type?` | `number` | Age calculation. Types: `"years"` (default), `"months"`, `"days"` |
| `dateDiff(d1, d2, type?)` | `date1`, `date2`, `type?` | `number` | Difference. Types: `"days"` (default), `"months"`, `"years"`, `"hours"`, `"minutes"`, `"seconds"` |
| `dateAdd(d, n, interval?)` | `date`, `amount`, `interval?` | `Date` | Add to date. Intervals: `"days"` (default), `"months"`, `"years"` |
| `currentDate()` | — | `Date` | Current date/time |
| `today(offset?)` | `offsetDays?` | `Date` | Today at midnight (optionally offset) |
| `getYear(str)` | `dateStr` | `number` | Year from date string |
| `currentYear()` | — | `number` | Current year |
| `diffDays(d1, d2)` | `date1`, `date2` | `number` | Absolute difference in days |
| `year(d?)` | `dateStr?` | `number` | Year from date or today |
| `month(d?)` | `dateStr?` | `number` | Month (1-12) from date or today |
| `day(d?)` | `dateStr?` | `number` | Day of month from date or today |
| `weekday(d?)` | `dateStr?` | `number` | Day of week (0=Sun..6=Sat) |

### String Functions

| Function | Parameters | Returns | Description |
|---|---|---|---|
| `substring(s, start, end?)` | `str`, `start`, `end?` | `string` | Substring extraction (like `String.substring`) |

### Survey Context Functions

| Function | Parameters | Returns | Description |
|---|---|---|---|
| `isContainerReady(name, idx?)` | `containerName`, `panelIndex?` | `boolean` | Validates all questions in a page/panel; `true` if all valid |
| `isDisplayMode()` | — | `boolean` | `true` if survey is in display (read-only) mode |
| `displayValue(qName, val?)` | `questionName`, `value?` | `string` | Display text for a value. **Async function** |
| `propertyValue(qName, prop)` | `questionName`, `propName` | `any` | Get a property from a question object |
| `getComment(qName, item?)` | `questionName`, `itemValue?` | `string` | Comment text for a question or specific choice item |

### Custom Function Registration

```typescript
import { FunctionFactory } from "survey-core";

// Sync function
FunctionFactory.Instance.register("myFunc", function(params: any[]) {
  const [a, b] = params;
  return a + b;
});

// Async function (3rd parameter = true)
FunctionFactory.Instance.register("myAsyncFunc", function(params: any[]) {
  const [url] = params;
  fetch(url).then(res => res.json()).then(data => {
    // Use this.returnResult to return async value
    this.returnResult(data.value);
  });
  return undefined; // sync return ignored for async
}, true);

// Unregister
FunctionFactory.Instance.unregister("myFunc");
```

---

## 5. ConditionRunner vs ExpressionRunner

Both live in `packages/survey-core/src/conditions.ts` and extend `ExpressionRunnerBase`.

### ExpressionRunnerBase (common base)

| Method/Property | Description |
|---|---|
| `expression` (setter) | Sets the expression string and parses it |
| `canRun()` | Returns `true` if expression parsed to valid operand |
| `getVariables()` | Returns all `{variable}` names in the expression |
| `hasFunction()` | Returns `true` if expression contains function calls |
| `isAsync` | `true` if any async function is used |

### ConditionRunner

**Purpose:** Evaluates expressions and returns **boolean**.  
**Used for:** `visibleIf`, `enableIf`, `requiredIf`, trigger conditions.

```typescript
const runner = new ConditionRunner("{age} >= 18");
const result: boolean = runner.run(values, properties);
// result: true or false

// Async (if async functions in expression):
runner.onRunComplete = (result: boolean) => {
  console.log("Condition result:", result);
};
runner.run(values);
// Returns false immediately; onRunComplete fires with actual result
```

- Coerces result to boolean (`res == true`)
- Sync: returns boolean directly
- Async: returns `false` initially, fires `onRunComplete(boolean)` when done

### ExpressionRunner

**Purpose:** Evaluates expressions and returns **any value** (number, string, date, etc.).  
**Used for:** `defaultValueExpression`, `setValueExpression`, calculated values, `runExpression` in triggers.

```typescript
const runner = new ExpressionRunner("{price} * {quantity}");
const result: any = runner.run(values, properties);
// result: 150 (number)

// Async:
runner.onRunComplete = (result: any) => {
  console.log("Value:", result);
};
runner.run(values);
// Returns undefined initially; onRunComplete fires with actual result
```

- Returns raw value without coercion
- Sync: returns result directly
- Async: returns `undefined` initially, fires `onRunComplete(any)` when done

### Async Execution Flow

1. Parser detects async functions in expression tree
2. `ExpressionExecutorRunner` collects all async `FunctionOperand`s into `asyncFuncList`
3. Each async function evaluates and calls `returnResult()` when done
4. When ALL async functions complete → full expression tree is evaluated
5. Result is passed to `onRunComplete` callback

---

## 6. Expression Properties on Questions

### How Expression Properties are Registered

`Base.addExpressionProperty(name, onExecute, canRun?)` registers a property name + callback. During condition evaluation:

1. Gets expression string from `this.getPropertyValue(propName)`
2. Checks `canRun` predicate if provided
3. Creates/reuses an `ExpressionRunner` (cached per property)
4. On completion, calls `onExecute(this, result)`

### Condition Properties (boolean result)

| Property | Applied To | Effect |
|---|---|---|
| `visibleIf` | Question, Panel, Page, ItemValue | If `true` → visible. If `false` → hidden. |
| `enableIf` | Question, Panel, ItemValue, Column | If `false` → read-only. If `true` → editable. |
| `requiredIf` | Question, Column | If `true` → required. If `false` → optional. |

### Value Expression Properties

| Property | Applied To | Effect |
|---|---|---|
| `defaultValueExpression` | Question, Column | Computes default value. Runs when question has no answer yet. |
| `setValueExpression` | Question, Column | Computes and sets value. Runs when `setValueIf` is `true` (or always if no `setValueIf`). |

### Trigger Properties (boolean condition + action)

| Property | Applied To | Effect |
|---|---|---|
| `resetValueIf` | Question, Column | Boolean. If `true` → resets question value to default. Only runs if question has value. |
| `setValueIf` | Question, Column | Boolean. If `true` → evaluates `setValueExpression` and sets result. If no expression, clears value. |

### JSON Examples

```json
{
  "type": "text",
  "name": "spouseAge",
  "visibleIf": "{maritalStatus} = 'married'",
  "requiredIf": "{maritalStatus} = 'married'",
  "defaultValueExpression": "{age}",
  "validators": [
    {
      "type": "expression",
      "expression": "{spouseAge} >= 18",
      "text": "Spouse must be at least 18"
    }
  ]
}
```

```json
{
  "type": "expression",
  "name": "total",
  "expression": "{price} * {quantity} * (1 - {discount} / 100)",
  "displayStyle": "currency",
  "currency": "USD"
}
```

```json
{
  "type": "text",
  "name": "discount",
  "setValueIf": "{loyalCustomer} = true",
  "setValueExpression": "iif({totalPurchases} > 1000, 15, 5)",
  "resetValueIf": "{loyalCustomer} = false"
}
```

### Evaluation on Other Elements

| Element | Expression Properties |
|---|---|
| Question | `visibleIf`, `enableIf`, `requiredIf`, `defaultValueExpression`, `setValueIf`, `setValueExpression`, `resetValueIf` |
| Panel / Page | `visibleIf`, `enableIf`, `requiredIf` |
| ItemValue (choices) | `visibleIf`, `enableIf` |
| MatrixDropdownColumn | `visibleIf`, `enableIf`, `requiredIf`, `defaultValueExpression`, `setValueIf`, `setValueExpression`, `resetValueIf` |
| `completedHtmlOnCondition` | `expression` (condition on HtmlConditionItem) |
| `navigateToUrlOnCondition` | `expression` (condition on UrlConditionItem) |

---

## 7. Trigger Types

Triggers fire actions when their `expression` evaluates to `true`. They are defined in `packages/survey-core/src/trigger.ts`.

### Base Trigger Properties

| Property | Type | Description |
|---|---|---|
| `expression` | `string` (condition) | The boolean expression to evaluate |
| `operator` | `string` | Legacy (hidden). Default `"equal"` |
| `value` | `any` | Legacy (hidden) |

### 1. `visibletrigger` — Show/Hide Elements

| Property | Type | Description |
|---|---|---|
| `pages` | `string[]` | Page names to show/hide |
| `questions` | `string[]` | Question names to show/hide |

**Expression → true:** Makes listed elements visible.  
**Expression → false:** Makes listed elements invisible.

```json
{
  "type": "visibletrigger",
  "expression": "{showDetails} = true",
  "questions": ["addressLine2", "phoneAlt"]
}
```

### 2. `completetrigger` — Complete Survey

No additional properties.

**Expression → true:** Completes the survey. Requires that the triggering question passes validation.

```json
{
  "type": "completetrigger",
  "expression": "{exitSurvey} = true"
}
```

### 3. `setvaluetrigger` — Set a Value

| Property | Type | Description |
|---|---|---|
| `setToName` | `string` | Target question or variable name |
| `setValue` | `any` | Value to assign |
| `isVariable` | `boolean` | If `true`, sets as variable instead of question value |

**Expression → true:** Sets `setValue` into `setToName`. Skips if the only changed value is `setToName` itself (loop prevention).

```json
{
  "type": "setvaluetrigger",
  "expression": "{country} = 'US'",
  "setToName": "currency",
  "setValue": "USD"
}
```

### 4. `skiptrigger` — Jump to Question

| Property | Type | Description |
|---|---|---|
| `gotoName` | `string` | Target question name to focus/scroll to |

**Expression → true:** Focuses and scrolls to the target question.

```json
{
  "type": "skiptrigger",
  "expression": "{skipSection} = true",
  "gotoName": "finalQuestion"
}
```

### 5. `runexpressiontrigger` — Run Expression & Optionally Store Result

| Property | Type | Description |
|---|---|---|
| `setToName` | `string` | Optional target for the result |
| `runExpression` | `string` | Expression to evaluate when trigger fires |

**Expression → true:** Evaluates `runExpression`. If `setToName` is set, stores result.

```json
{
  "type": "runexpressiontrigger",
  "expression": "{recalculate} = true",
  "runExpression": "{price} * {quantity} * (1 - {discount} / 100)",
  "setToName": "total"
}
```

### 6. `copyvaluetrigger` — Copy Value Between Questions

| Property | Type | Description |
|---|---|---|
| `setToName` | `string` | Destination question name |
| `fromName` | `string` | Source question name |
| `copyDisplayValue` | `boolean` | Copy display value instead of raw value |

**Expression → true:** Copies value from `fromName` to `setToName`.

```json
{
  "type": "copyvaluetrigger",
  "expression": "{useSameAddress} = true",
  "setToName": "shippingAddress",
  "fromName": "billingAddress"
}
```

---

## 8. Calculated Values

Calculated values are expressions that automatically compute and store results as survey variables. Defined in `packages/survey-core/src/calculatedValue.ts`.

### Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `name` | `string` | (required) | Variable name — accessible as `{name}` in expressions |
| `expression` | `string` | (required) | Expression to evaluate |
| `includeIntoResult` | `boolean` | `false` | If `true`, includes in `survey.data` output |

### How They Work

1. Survey stores them in `survey.calculatedValues: CalculatedValue[]`
2. Each `CalculatedValue` uses an `ExpressionRunner` internally
3. When any question value changes, survey calls `runCalculatedValues()`
4. Each calculated value resolves dependencies (other calculated values it references) and runs those first
5. Result is stored via `survey.setVariable(name, value)`
6. Prevents re-entrant evaluation with an internal lock

### JSON

```json
{
  "calculatedValues": [
    {
      "name": "subtotal",
      "expression": "{price} * {quantity}"
    },
    {
      "name": "tax",
      "expression": "{subtotal} * 0.08"
    },
    {
      "name": "total",
      "expression": "{subtotal} + {tax}",
      "includeIntoResult": true
    }
  ]
}
```

### Usage in Expressions

```json
{
  "type": "expression",
  "name": "displayTotal",
  "expression": "{total}",
  "displayStyle": "currency"
}
```

**Important:** Calculated values are stored as **variables** (not question values). They are accessible via `{name}` in expressions. If `includeIntoResult` is `true`, they also appear in `survey.data`.

---

## 9. Expression Evaluation Pipeline

### Full Evaluation Cycle

When a question value changes:

```
survey.setValue(name, newValue)
├── Fire onValueChanging (can modify value)
├── Store in valuesHash
├── checkTriggersAndRunConditions()
│   ├── 1. runConditions() for ALL questions/panels/pages
│   │   ├── For each element:
│   │   │   ├── Evaluate visibleIf → update visibility
│   │   │   ├── Evaluate enableIf → update readOnly
│   │   │   ├── Evaluate requiredIf → update isRequired
│   │   │   ├── Evaluate resetValueIf → reset value if true
│   │   │   ├── Evaluate setValueIf → run setValueExpression if true
│   │   │   └── Evaluate setValueExpression → set value (if standalone)
│   │   ├── For each choice item:
│   │   │   └── Evaluate visibleIf, enableIf
│   │   └── For completedHtmlOnCondition / navigateToUrlOnCondition:
│   │       └── Evaluate each item's expression
│   ├── 2. runTriggers() for ALL survey triggers
│   │   └── For each trigger: evaluate expression → fire action
│   ├── 3. runCalculatedValues()
│   │   └── For each calculated value: evaluate expression → set variable
│   └── 4. updateVisibleIndexes()
├── Fire onValueChanged
└── tryGoNextPageAutomatic() (if enabled)
```

### Optimization

- Expression runners are **cached** per property per element
- Runners track which `{variables}` they depend on
- If none of the changed values match a runner's dependencies, evaluation is **skipped**
- `settings.maxConditionRunCountOnValueChanged` (default: 10) guards against infinite loops when expressions change values that trigger other expressions

### Expression vs Condition Summary

| Aspect | Condition | Expression |
|---|---|---|
| Return type | `boolean` | Any (`number`, `string`, `Date`, etc.) |
| Runner class | `ConditionRunner` | `ExpressionRunner` |
| Used for | `visibleIf`, `enableIf`, `requiredIf`, `setValueIf`, `resetValueIf`, trigger `expression` | `defaultValueExpression`, `setValueExpression`, calculated values, trigger `runExpression` |
| Empty result | `false` | `undefined` |
| Async default | `false` | `undefined` |

---

## Related Documentation

| Document | Description |
|---|---|
| [04-SURVEY-MODEL-AND-LIFECYCLE.md](04-SURVEY-MODEL-AND-LIFECYCLE.md) | SurveyModel state machine, events, data flow |
| [03-QUESTION-TYPES-REFERENCE.md](03-QUESTION-TYPES-REFERENCE.md) | Question properties that accept expressions |
| [02-ARCHITECTURE-AND-CORE-CONCEPTS.md](02-ARCHITECTURE-AND-CORE-CONCEPTS.md) | Base class, property system, FunctionFactory |
