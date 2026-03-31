# MCP Tools — Validation

> **Category:** Adding validators, configuring validation modes, and running validation.
> **Sources:** `packages/survey-core/src/validator.ts`, `packages/survey-core/src/question.ts`, `packages/survey-core/src/survey.ts`.

---

## Tool Summary

| # | Tool Name | Description |
|---|-----------|-------------|
| 1 | `add_validator` | Add a validator to a question |
| 2 | `remove_validator` | Remove a validator from a question |
| 3 | `list_validators` | List validators on a question |
| 4 | `set_validation_mode` | Set survey-wide validation mode |
| 5 | `validate_survey` | Run validation and get errors |

---

## Validator Types Reference

SurveyJS provides 6 built-in validator types, all extending `SurveyValidator` (line 50 of `validator.ts`):

| Validator Type | Class | Line | Properties |
|----------------|-------|------|------------|
| `numericvalidator` | `NumericValidator` | 174 | `minValue: number`, `maxValue: number` |
| `textvalidator` | `TextValidator` | 242 | `minLength: number`, `maxLength: number`, `allowDigits: boolean` |
| `answercountvalidator` | `AnswerCountValidator` | 318 | `minCount: number`, `maxCount: number` |
| `regexvalidator` | `RegexValidator` | 378 | `regex: string`, `caseInsensitive: boolean` |
| `emailvalidator` | `EmailValidator` | 436 | *(none — uses built-in regex)* |
| `expressionvalidator` | `ExpressionValidator` | 459 | `expression: string` (condition expression) |

All validators share: `text: string` (error message), `notificationType: string` (`"error"` | `"warning"` | `"info"`).

---

## Tool Definitions

### 1. `add_validator`

**Description:** Adds a validator to a question. Multiple validators can be stacked on a single question.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "surveyId": { "type": "string" },
    "questionName": { "type": "string", "description": "Target question name." },
    "validatorType": {
      "type": "string",
      "enum": [
        "numericvalidator",
        "textvalidator",
        "answercountvalidator",
        "regexvalidator",
        "emailvalidator",
        "expressionvalidator"
      ],
      "description": "Type of validator to add."
    },
    "properties": {
      "type": "object",
      "description": "Validator-specific properties.",
      "properties": {
        "text": { "type": "string", "description": "Custom error message." },
        "notificationType": {
          "type": "string",
          "enum": ["error", "warning", "info"],
          "default": "error"
        },
        "minValue": { "type": "number", "description": "For numericvalidator." },
        "maxValue": { "type": "number", "description": "For numericvalidator." },
        "minLength": { "type": "number", "description": "For textvalidator." },
        "maxLength": { "type": "number", "description": "For textvalidator." },
        "allowDigits": { "type": "boolean", "description": "For textvalidator." },
        "minCount": { "type": "number", "description": "For answercountvalidator." },
        "maxCount": { "type": "number", "description": "For answercountvalidator." },
        "regex": { "type": "string", "description": "For regexvalidator." },
        "caseInsensitive": { "type": "boolean", "description": "For regexvalidator." },
        "expression": { "type": "string", "description": "For expressionvalidator." }
      }
    }
  },
  "required": ["questionName", "validatorType"]
}
```

**SurveyJS API Mapping:**
```typescript
// Source: packages/survey-core/src/question.ts, line 2748
const question = survey.getQuestionByName(questionName);

// Create validator via Serializer
// Source: packages/survey-core/src/validator.ts, Serializer registrations at lines 540-571
const validatorJson = {
  type: validatorType,
  ...properties
};

// Push to validators array
const validators = question.validators.slice();
const validator = Serializer.createClass(validatorType, validatorJson);
validators.push(validator);
question.validators = validators;
```

**Example Calls:**
```json
// Numeric range validation
{
  "tool": "add_validator",
  "arguments": {
    "questionName": "age",
    "validatorType": "numericvalidator",
    "properties": {
      "minValue": 18,
      "maxValue": 120,
      "text": "Age must be between 18 and 120"
    }
  }
}

// Regex validation for phone number
{
  "tool": "add_validator",
  "arguments": {
    "questionName": "phone",
    "validatorType": "regexvalidator",
    "properties": {
      "regex": "^\\+?[1-9]\\d{1,14}$",
      "text": "Please enter a valid phone number"
    }
  }
}

// Email validation
{
  "tool": "add_validator",
  "arguments": {
    "questionName": "email",
    "validatorType": "emailvalidator",
    "properties": {
      "text": "Please enter a valid email address"
    }
  }
}

// Expression-based cross-question validation
{
  "tool": "add_validator",
  "arguments": {
    "questionName": "endDate",
    "validatorType": "expressionvalidator",
    "properties": {
      "expression": "{endDate} > {startDate}",
      "text": "End date must be after start date"
    }
  }
}

// Text length validation with warning
{
  "tool": "add_validator",
  "arguments": {
    "questionName": "bio",
    "validatorType": "textvalidator",
    "properties": {
      "minLength": 10,
      "maxLength": 500,
      "text": "Bio should be 10-500 characters",
      "notificationType": "warning"
    }
  }
}

// Answer count for checkbox
{
  "tool": "add_validator",
  "arguments": {
    "questionName": "skills",
    "validatorType": "answercountvalidator",
    "properties": {
      "minCount": 2,
      "maxCount": 5,
      "text": "Please select 2 to 5 skills"
    }
  }
}
```

---

### 2. `remove_validator`

**Description:** Removes a validator from a question by index or matching criteria.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "surveyId": { "type": "string" },
    "questionName": { "type": "string" },
    "index": { "type": "number", "description": "Zero-based validator index." },
    "validatorType": { "type": "string", "description": "Remove first validator matching this type (if index not provided)." }
  },
  "required": ["questionName"]
}
```

**SurveyJS API Mapping:**
```typescript
const question = survey.getQuestionByName(questionName);
const validators = question.validators.slice();

if (index !== undefined) {
  validators.splice(index, 1);
} else if (validatorType) {
  const idx = validators.findIndex(v => v.getType() === validatorType);
  if (idx >= 0) validators.splice(idx, 1);
}

question.validators = validators;
```

---

### 3. `list_validators`

**Description:** Lists all validators on a question with their configuration.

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
// Source: packages/survey-core/src/question.ts, line 2748
const question = survey.getQuestionByName(questionName);
const validators = question.validators.map((v, i) => ({
  index: i,
  type: v.getType(),
  text: v.text,
  notificationType: v.notificationType || "error",
  // Serialize type-specific properties
  ...v.toJSON()
}));
```

**Example Result:**
```json
{
  "questionName": "age",
  "validators": [
    {
      "index": 0,
      "type": "numericvalidator",
      "text": "Age must be between 18 and 120",
      "notificationType": "error",
      "minValue": 18,
      "maxValue": 120
    }
  ]
}
```

---

### 4. `set_validation_mode`

**Description:** Configures when the survey performs validation.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "surveyId": { "type": "string" },
    "checkErrorsMode": {
      "type": "string",
      "enum": ["onNextPage", "onValueChanged", "onComplete"],
      "description": "When to validate: on page navigation, on value change, or only on completion."
    },
    "validateVisitedEmptyFields": {
      "type": "boolean",
      "description": "Whether to validate required fields that user visited but left empty."
    }
  },
  "required": ["checkErrorsMode"]
}
```

**SurveyJS API Mapping:**
```typescript
// Source: packages/survey-core/src/survey.ts
// checkErrorsMode — line 2026
survey.checkErrorsMode = checkErrorsMode;

// validateVisitedEmptyFields — line 2049
if (validateVisitedEmptyFields !== undefined) {
  survey.validateVisitedEmptyFields = validateVisitedEmptyFields;
}
```

**Validation Modes:**
| Mode | Behavior |
|------|----------|
| `"onNextPage"` | Validates when navigating to the next page (default) |
| `"onValueChanged"` | Validates immediately when a value changes |
| `"onComplete"` | Validates only when completing the survey |

---

### 5. `validate_survey`

**Description:** Explicitly runs validation on the survey or a specific page and returns any errors.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "surveyId": { "type": "string" },
    "scope": {
      "type": "string",
      "enum": ["all", "currentPage"],
      "default": "all",
      "description": "Validate all pages or just the current page."
    },
    "pageName": {
      "type": "string",
      "description": "Validate a specific page by name."
    }
  },
  "required": []
}
```

**SurveyJS API Mapping:**
```typescript
// Source: packages/survey-core/src/survey.ts
let hasErrors: boolean;

if (pageName) {
  // Validate specific page
  const page = survey.getPageByName(pageName);
  hasErrors = page.hasErrors(true, false);
} else if (scope === "currentPage") {
  // validateCurrentPage — line 4570
  hasErrors = survey.validateCurrentPage();
} else {
  // validate all — line 4609
  hasErrors = survey.validate(true, false);
}

// Collect errors from questions
const errors = survey.getAllQuestions().reduce((acc, q) => {
  if (q.errors && q.errors.length > 0) {
    acc.push({
      questionName: q.name,
      errors: q.errors.map(e => ({
        type: e.getErrorType ? e.getErrorType() : "custom",
        text: e.getText()
      }))
    });
  }
  return acc;
}, []);
```

**Example Result:**
```json
{
  "isValid": false,
  "errorCount": 2,
  "errors": [
    {
      "questionName": "email",
      "errors": [
        { "type": "requirederror", "text": "Please answer the question." }
      ]
    },
    {
      "questionName": "age",
      "errors": [
        { "type": "custom", "text": "Age must be between 18 and 120" }
      ]
    }
  ]
}
```

---

## Source Code References

| API | File | Line |
|-----|------|------|
| `SurveyValidator` base class | `packages/survey-core/src/validator.ts` | 50 |
| `NumericValidator` | `packages/survey-core/src/validator.ts` | 174 |
| `TextValidator` | `packages/survey-core/src/validator.ts` | 242 |
| `AnswerCountValidator` | `packages/survey-core/src/validator.ts` | 318 |
| `RegexValidator` | `packages/survey-core/src/validator.ts` | 378 |
| `EmailValidator` | `packages/survey-core/src/validator.ts` | 436 |
| `ExpressionValidator` | `packages/survey-core/src/validator.ts` | 459 |
| Serializer registrations | `packages/survey-core/src/validator.ts` | 540–571 |
| `question.validators` | `packages/survey-core/src/question.ts` | 2748 |
| `question.validate()` | `packages/survey-core/src/question.ts` | 2824 |
| `survey.checkErrorsMode` | `packages/survey-core/src/survey.ts` | 2026 |
| `survey.validateCurrentPage()` | `packages/survey-core/src/survey.ts` | 4570 |
| `survey.validate()` | `packages/survey-core/src/survey.ts` | 4609 |
