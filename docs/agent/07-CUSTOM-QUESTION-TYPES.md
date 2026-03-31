# SurveyJS Custom Question Types

> **Audience:** AI agents and developers creating custom question types, widgets, renderers, and extending built-in properties.
> **Scope:** ComponentCollection, QuestionCustomModel, QuestionCompositeModel, custom widgets, RendererFactory, Serializer property extension.

---

## Table of Contents

- [1. Overview of Extension Mechanisms](#1-overview-of-extension-mechanisms)
- [2. ComponentCollection API](#2-componentcollection-api)
- [3. Specialized Question Types (QuestionCustomModel)](#3-specialized-question-types-questioncustommodal)
- [4. Composite Question Types (QuestionCompositeModel)](#4-composite-question-types-questioncompositemodel)
- [5. Lifecycle Hooks Reference](#5-lifecycle-hooks-reference)
- [6. Custom Widgets (Legacy API)](#6-custom-widgets-legacy-api)
- [7. RendererFactory](#7-rendererfactory)
- [8. Adding Custom Properties](#8-adding-custom-properties)

---

## 1. Overview of Extension Mechanisms

SurveyJS provides four ways to extend question functionality:

| Mechanism | Use Case | API |
|---|---|---|
| **Specialized types** | Wrap an existing question type with custom behavior | `ComponentCollection.Instance.add({ questionJSON: ... })` |
| **Composite types** | Combine multiple questions into one | `ComponentCollection.Instance.add({ elementsJSON: [...] })` |
| **Custom widgets** (legacy) | Integrate third-party UI libraries | `CustomWidgetCollection.Instance.addCustomWidget(...)` |
| **Custom renderers** | Override rendering for existing types | `RendererFactory.Instance.registerRenderer(...)` |
| **Custom properties** | Add properties to existing types | `Serializer.addProperty(...)` |

---

## 2. ComponentCollection API

Source: `packages/survey-core/src/question_custom.ts`

### Registration

```typescript
import { ComponentCollection } from "survey-core";

ComponentCollection.Instance.add({
  name: "mytype",        // required, lowercase
  title: "My Custom Type",
  // ... configuration
});
```

### ICustomQuestionTypeConfiguration

| Field | Type | Required | Description |
|---|---|---|---|
| `name` | `string` | **Yes** | Identifier for the type (lowercased automatically) |
| `title` | `string` | No | Display title. Falls back to `name`. |
| `iconName` | `string` | No | Icon name for toolbox |
| `internal` | `boolean` | No | If `true`, survives `clear()` unless `includeInternal` is passed |
| `showInToolbox` | `boolean` | No | Show in Creator toolbox. Default `true`. |
| `defaultQuestionTitle` | `any` | No | Default title for new instances. String or locale object. |
| `inheritBaseProps` | `false \| true \| string[]` | No | Inherit properties from base `questionJSON` type. Default `false`. |
| `questionJSON` | `object` | No* | JSON schema for base question (**specialized type**) |
| `createQuestion` | `function` | No* | Programmatic base question creation (**specialized type**) |
| `elementsJSON` | `array` | No* | JSON array of nested questions (**composite type**) |
| `createElements` | `(panel, question) => void` | No* | Programmatic element creation (**composite type**) |
| `numberQuestionsWithHiddenTitle` | `boolean` | No | Number questions with hidden titles |
| `valueToQuestion` | `(val) => any` | No | Transform value before setting into inner question |
| `valueFromQuestion` | `(val) => any` | No | Transform value when reading from inner question |

*One of `questionJSON`/`createQuestion` (specialized) or `elementsJSON`/`createElements` (composite) should be provided.

### Management Methods

```typescript
// Register
ComponentCollection.Instance.add(config);

// Unregister
ComponentCollection.Instance.remove("mytype");  // returns boolean

// Clear all (optionally including internal)
ComponentCollection.Instance.clear(includeInternal?: boolean);

// Lookup
ComponentCollection.Instance.getCustomQuestionByName("mytype");

// Get all registered
ComponentCollection.Instance.items;  // ComponentQuestionJSON[]
```

### Registration Process

When `add()` is called:

1. Validates `name` exists
2. Lowercases the name
3. Checks for duplicates (throws if name conflicts with existing serializer class or custom question)
4. Creates `ComponentQuestionJSON` internally which:
   - Calls `Serializer.addClass(name, [], creatorFn, "question")` — registers with serializer
   - Calls `onInit()` hook if defined
5. Fires `onAddingJson` callback (used by Creator)
6. Adds to internal array

---

## 3. Specialized Question Types (QuestionCustomModel)

A specialized type wraps a single existing question type with custom behavior.

### Basic Example

```typescript
ComponentCollection.Instance.add({
  name: "country-dropdown",
  title: "Country Selector",
  questionJSON: {
    type: "dropdown",
    choicesByUrl: {
      url: "https://restcountries.com/v3.1/all",
      valueName: "cca2",
      titleName: "name.common"
    },
    placeholder: "Select a country..."
  }
});
```

### JSON Usage

```json
{
  "type": "country-dropdown",
  "name": "birthCountry",
  "title": "Country of birth"
}
```

### How It Works

`QuestionCustomModel` extends `QuestionCustomModelBase` → extends `Question`:

1. **`createWrapper()`**: Creates inner question from `questionJSON` or `createQuestion()`
2. **`contentQuestion`**: Property exposing the wrapped inner question
3. **Property inheritance**: If `inheritBaseProps` is set, properties from the base type are proxied to the inner question
4. **Template**: Returns `"custom"` — framework renders the inner question
5. **Dynamic type**: Returns the inner question's type for rendering

### Data Flow

```
Survey value         →  valueToQuestion converter  →  Inner question value
Inner question value →  valueFromQuestion converter →  Survey value
```

- `setValue()`: Intercepts value changes, invokes `onValueChanging` hook, delegates to parent
- `getValueCore()`: Reads from `contentQuestion.value`, applies `valueFromQuestion` converter
- `validateElementCore()`: Validates inner question, copies errors, then runs own validators

### Inheriting Base Properties

```typescript
ComponentCollection.Instance.add({
  name: "enhanced-dropdown",
  questionJSON: { type: "dropdown" },
  inheritBaseProps: true,  // inherit ALL dropdown properties
  // OR: inheritBaseProps: ["choicesFromQuestionMode", "choicesOrder"]
});
```

When `inheritBaseProps` is set:
- Dynamic property getters/setters are created on the custom model
- They proxy to/from the inner `contentQuestion`
- Properties appear in the serializer as if native

---

## 4. Composite Question Types (QuestionCompositeModel)

A composite type creates an inner panel with multiple questions, whose values merge into a single object.

### Basic Example

```typescript
ComponentCollection.Instance.add({
  name: "fullname",
  title: "Full Name",
  elementsJSON: [
    { type: "text", name: "firstName", title: "First Name", isRequired: true },
    { type: "text", name: "lastName", title: "Last Name", isRequired: true }
  ],
  onInit() {
    Serializer.addProperty("fullname", {
      name: "showMiddleName:boolean",
      default: false
    });
  },
  onLoaded(question) {
    // Access inner questions
    const middleName = question.contentPanel.getQuestionByName("middleName");
    if (middleName) {
      middleName.visible = question.showMiddleName;
    }
  }
});
```

### JSON Usage

```json
{
  "type": "fullname",
  "name": "respondentName",
  "title": "Your Name"
}
```

### Output Value

Composite value is an object keyed by inner question names:

```json
{
  "respondentName": {
    "firstName": "Jane",
    "lastName": "Doe"
  }
}
```

### How It Works

`QuestionCompositeModel` extends `QuestionCustomModelBase`:

1. **`createPanel()`**: Creates `PanelModel`, loads `elementsJSON` or calls `createElements(panel, question)`
2. **`contentPanel`**: Property exposing the inner panel
3. **`isContainer`**: Returns `true`
4. **Template**: Returns `"composite"` — framework renders the inner panel

### Data Flow

```
Survey sets composite value (object)
  └── setValuesIntoQuestions(value)
        └── For each inner question: q.value = value[q.name]

Inner question changes value
  └── composite.setValue(name, newValue) [ISurveyData]
        ├── Calls onValueChanging hook
        ├── updateValueCoreWithPanelValue()
        ├── setNewValueIntoQuestion(name, newValue)
        └── super.setValue() → survey data
```

### Accessing Inner Questions

```typescript
// In lifecycle hooks:
onLoaded(question) {
  const panel = question.contentPanel;
  const innerQ = panel.getQuestionByName("firstName");
  innerQ.visible = false;
}
```

### Expression Context

Inner questions are exposed in expressions as `{compositeQuestion.innerName}`:

```json
{
  "visibleIf": "{respondentName.firstName} notempty"
}
```

---

## 5. Lifecycle Hooks Reference

| Hook | Signature | When Called |
|---|---|---|
| `onInit` | `() => void` | At registration time. Use to add custom properties via `Serializer`. |
| `onCreated` | `(question) => void` | After custom question instance created (in constructor) |
| `onLoaded` | `(question) => void` | After JSON load / survey initialization (once per question) |
| `onAfterRender` | `(question, htmlElement) => void` | After question DOM rendered |
| `onAfterRenderContentElement` | `(question, element, htmlElement) => void` | After nested question rendered (composite only) |
| `onPropertyChanged` | `(question, propertyName, newValue) => void` | When any property changes (not during JSON loading) |
| `onValueChanging` | `(question, name, newValue) => any` | Before value change. Return modified value or `undefined` to clear. |
| `onValueChanged` | `(question, name, newValue) => void` | After value changes in the UI |
| `onValueSet` | `(question, newValue) => void` | After value is set (UI and programmatic) |
| `onItemValuePropertyChanged` | `(question, options) => void` | When an `ItemValue` property changes (choices/rows) |
| `onUpdateQuestionCssClasses` | `(question, element, cssClasses) => void` | When nested question CSS classes update |
| `getDisplayValue` | `(keyAsText, value) => any` | Override display value rendering |
| `getErrorText` | `(question) => string` | Return custom error text |

### Hook Execution Order

```
Registration:  onInit()
Construction:  onCreated(question)
JSON Load:     onLoaded(question)
Rendering:     onAfterRender(question, htmlElement)
                 onAfterRenderContentElement(question, element, htmlElement)  [composite]
Runtime:       onPropertyChanged(question, propName, value)
               onValueChanging(question, name, value) → return accepted value
               onValueChanged(question, name, value)
               onValueSet(question, value)
Validation:    getErrorText(question)
Display:       getDisplayValue(keyAsText, value)
```

---

## 6. Custom Widgets (Legacy API)

Source: `packages/survey-core/src/questionCustomWidgets.ts`

**Note:** This is the legacy extension mechanism. For new development, prefer `ComponentCollection`.

### Registration

```typescript
import { CustomWidgetCollection } from "survey-core";

CustomWidgetCollection.Instance.addCustomWidget({
  name: "my-widget",
  
  isFit(question) {
    return question.getType() === "text" && question.myWidgetEnabled;
  },
  
  init() {
    // Load external libraries
  },
  
  afterRender(question, el) {
    // Initialize widget on the DOM element
  },
  
  willUnmount(question, el) {
    // Cleanup
  },
  
  htmlTemplate: "<div class='my-widget'></div>",
  
  getDisplayValue(question, value) {
    return formatValue(value);
  },
  
  validate(question) {
    if (!question.value) return "Value required";
    return null; // no error
  }
}, "property"); // activatedBy mode
```

### Widget Interface

| Method/Property | Description |
|---|---|
| `name` | Widget name |
| `htmlTemplate` | HTML template string |
| `init()` | Called once when widget is added |
| `afterRender(question, el)` | Called after DOM render (and on locale change) |
| `willUnmount(question, el)` | Called before unmounting/re-render |
| `getDisplayValue(question, value?)` | Custom display value |
| `validate(question)` | Custom validation. Return error string or null. |
| `isFit(question)` | Return `true` if this widget should handle the question |
| `widgetIsLoaded()` | Return `true` if external library is loaded |
| `showInToolbox` | Show in Creator toolbox |
| `isDefaultRender` | If `true`, use default rendering |
| `activatedByChanged(activatedBy)` | Called when activation mode changes |

### Activation Modes

| Mode | Description |
|---|---|
| `"property"` | Activated when question has a specific property |
| `"type"` | Activated for a specific question type |
| `"customtype"` | New custom type (shows in toolbox) |

### Management

```typescript
CustomWidgetCollection.Instance.getCustomWidget(question)     // finds matching widget
CustomWidgetCollection.Instance.getCustomWidgetByName(name)   // lookup by name
CustomWidgetCollection.Instance.setActivatedBy(name, mode)    // change activation
CustomWidgetCollection.Instance.getActivatedBy(name)          // get activation mode
CustomWidgetCollection.Instance.clear()                       // remove all
```

---

## 7. RendererFactory

Source: `packages/survey-core/src/rendererFactory.ts`

Allows overriding the rendering component for existing question types.

### API

```typescript
import { RendererFactory } from "survey-core";

// Register a custom renderer
RendererFactory.Instance.registerRenderer(
  "dropdown",           // questionType
  "pretty-dropdown",    // renderAs name
  MyDropdownComponent,  // component (React, Angular, Vue, etc.)
  false                 // useAsDefault? (optional)
);

// Unregister
RendererFactory.Instance.unregisterRenderer("dropdown", "pretty-dropdown");

// Lookup
RendererFactory.Instance.getRenderer("dropdown", "pretty-dropdown"); // returns component or "default"
RendererFactory.Instance.getRendererByQuestion(question); // uses question.getType() + question.renderAs

// Clear all
RendererFactory.Instance.clear();
```

### Usage

To activate a custom renderer, set `renderAs` on a question:

```json
{
  "type": "dropdown",
  "name": "q1",
  "renderAs": "pretty-dropdown"
}
```

Or programmatically:
```typescript
question.renderAs = "pretty-dropdown";
```

### Resolution Logic

1. Look up `renderersHash[questionType][renderAs]` — exact match
2. If not found, check `defaultHash[questionType]` for a default renderer
3. If nothing found, return `"default"` (framework uses built-in renderer)

---

## 8. Adding Custom Properties

Source: `packages/survey-core/src/jsonobject.ts`

### Serializer.addProperty()

```typescript
import { Serializer } from "survey-core";

// Full object syntax
Serializer.addProperty("question", {
  name: "myProp",
  type: "string",
  default: "",
  category: "general",
  visibleIndex: 100
});

// Shorthand string syntax
Serializer.addProperty("question", "myFlag:boolean");

// Add multiple
Serializer.addProperties("question", [
  { name: "prop1", type: "string" },
  { name: "prop2:boolean", default: true }
]);

// Remove
Serializer.removeProperty("question", "myProp");
```

### IJsonPropertyInfo (all fields)

| Field | Type | Description |
|---|---|---|
| `name` | `string` | **Required.** Property name. |
| `type` | `string` | `"string"`, `"boolean"`, `"number"`, `"text"`, `"html"`, `"switch"`, `"condition"`, `"expression"`, etc. |
| `default` | `any` | Default value |
| `defaultFunc` | `(obj) => any` | Dynamic default value function |
| `choices` | `any` | Fixed choices array or function returning choices |
| `isRequired` | `boolean` | Whether required |
| `isUnique` | `boolean` | Value must be unique |
| `uniqueProperty` | `string` | Property name for uniqueness in arrays |
| `isLocalizable` | `boolean` | Supports localization (creates `loc*` property) |
| `isSerializable` | `boolean` | Serialized to JSON (default: `true`) |
| `isLightSerializable` | `boolean` | Included in light serialization |
| `readOnly` | `boolean` | Read-only in Property Grid |
| `visible` | `boolean` | Visible in Property Grid |
| `visibleIf` | `(obj) => boolean` | Conditional visibility |
| `enableIf` | `(obj) => boolean` | Conditional enable |
| `isBindable` | `boolean` | Supports data binding |
| `isArray` | `boolean` | Array property |
| `className` | `string` | Class name for object-type properties |
| `baseClassName` | `string` | Base class for array items |
| `onGetValue` | `(obj) => any` | Custom getter |
| `onSetValue` | `(obj, value, jsonConv?) => any` | Custom setter |
| `onSettingValue` | `(obj, value) => any` | Transform before setting |
| `onSerializeValue` | `(obj) => any` | Custom serialization |
| `dependsOn` | `string[] \| string` | Properties this depends on |
| `alternativeName` | `string` | Alternative property name |
| `oldName` | `string` | Previous name (migration) |
| `category` | `string` | Property Grid category |
| `categoryIndex` | `number` | Category sort order |
| `visibleIndex` | `number` | Sort order within category |
| `nextToProperty` | `string` | Place next to another property |
| `overridingProperty` | `string` | Property that overrides this one |
| `displayName` | `string` | Display name in Property Grid |
| `maxLength` | `number` | Maximum string length |
| `maxValue` | `any` | Maximum numeric value |
| `minValue` | `any` | Minimum numeric value |
| `layout` | `string` | `"row"` layout hint |
| `showMode` | `string` | `"form"`, `"list"` |
| `availableInMatrixColumn` | `boolean` | Available in matrix column editor |

### Target Class Names

Properties can be added to any registered serializer class:

| Class Name | Applies To |
|---|---|
| `"question"` | All question types |
| `"survey"` | SurveyModel |
| `"page"` | PageModel |
| `"panel"` | PanelModel |
| `"text"` | QuestionTextModel |
| `"dropdown"` | QuestionDropdownModel |
| `"checkbox"` | QuestionCheckboxModel |
| `"radiogroup"` | QuestionRadiogroupModel |
| `"matrix"` | QuestionMatrixModel |
| `"matrixdropdown"` | QuestionMatrixDropdownModel |
| `"matrixdynamic"` | QuestionMatrixDynamicModel |
| `"paneldynamic"` | QuestionPanelDynamicModel |
| (any registered type) | Corresponding model class |

### Advanced Examples

```typescript
// Conditional dropdown choices
Serializer.addProperty("dropdown", {
  name: "customMode",
  choices: ["basic", "advanced"],
  default: "basic",
  onSetValue(obj, value) {
    obj.setPropertyValue("customMode", value);
    obj.placeholder = value === "advanced" ? "Type or select..." : "Select...";
  }
});

// Localizable property
Serializer.addProperty("question", {
  name: "customLabel",
  isLocalizable: true,
  serializationProperty: "locCustomLabel"
});
// Creates both `customLabel` (string getter/setter) and `locCustomLabel` (LocalizableString)

// Condition/expression property
Serializer.addProperty("question", {
  name: "customVisibleIf",
  type: "condition"
});

// Array of objects
Serializer.addProperty("survey", {
  name: "customItems",
  isArray: true,
  className: "itemvalue"
});
```

---

## Complete Custom Type Example

```typescript
import { ComponentCollection, Serializer, Question } from "survey-core";

ComponentCollection.Instance.add({
  name: "phone-number",
  title: "Phone Number",
  iconName: "icon-phone",
  
  // Based on text input
  questionJSON: {
    type: "text",
    inputType: "tel",
    placeholder: "(555) 000-0000",
    maskType: "pattern",
    maskSettings: {
      pattern: "(999) 999-9999"
    }
  },
  
  // Inherit base text properties
  inheritBaseProps: ["inputType", "placeholder", "maxLength"],
  
  // Add custom properties at registration
  onInit() {
    Serializer.addProperty("phone-number", {
      name: "countryCode",
      type: "string",
      default: "+1",
      choices: ["+1", "+44", "+49", "+33", "+81"],
      category: "general"
    });
  },
  
  // Configure after creation
  onCreated(question: Question) {
    question.titleLocation = "left";
  },
  
  // Configure after JSON load
  onLoaded(question: Question) {
    // Any post-load setup
  },
  
  // Transform value before storing
  valueFromQuestion(val: any): any {
    if (!val) return val;
    // Strip formatting, keep digits
    return val.replace(/\D/g, "");
  },
  
  // Transform value before displaying in input
  valueToQuestion(val: any): any {
    if (!val || val.length !== 10) return val;
    return `(${val.slice(0,3)}) ${val.slice(3,6)}-${val.slice(6)}`;
  },
  
  // Custom validation
  getErrorText(question: Question): string {
    const val = question.value;
    if (val && val.length !== 10) {
      return "Phone number must be 10 digits";
    }
    return "";
  },
  
  // Custom display value
  getDisplayValue(keyAsText: boolean, value: any): any {
    if (!value) return "";
    return `(${value.slice(0,3)}) ${value.slice(3,6)}-${value.slice(6)}`;
  }
});
```

**JSON usage:**
```json
{
  "pages": [{
    "elements": [{
      "type": "phone-number",
      "name": "mobile",
      "title": "Mobile Phone",
      "countryCode": "+1",
      "isRequired": true
    }]
  }]
}
```

---

## Related Documentation

| Document | Description |
|---|---|
| [02-ARCHITECTURE-AND-CORE-CONCEPTS.md](02-ARCHITECTURE-AND-CORE-CONCEPTS.md) | Serializer system, factories, property registration |
| [03-QUESTION-TYPES-REFERENCE.md](03-QUESTION-TYPES-REFERENCE.md) | Built-in question types to extend |
| [06-LOCALIZATION-AND-THEMING.md](06-LOCALIZATION-AND-THEMING.md) | CSS customization, themes |
