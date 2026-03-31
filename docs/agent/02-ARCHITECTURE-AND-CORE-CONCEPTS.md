# SurveyJS Architecture & Core Concepts

> **Audience:** AI agents and developers needing deep understanding of SurveyJS internals.
> **Scope:** Class hierarchy, property system, serialization, event system, factories, and public API.

---

## Table of Contents

- [1. Class Inheritance Hierarchy](#1-class-inheritance-hierarchy)
- [2. Base Class Property System](#2-base-class-property-system)
- [3. Key Interfaces](#3-key-interfaces)
- [4. Serialization System (Serializer)](#4-serialization-system-serializer)
- [5. Class Registration Mechanisms](#5-class-registration-mechanisms)
- [6. Event System](#6-event-system)
- [7. Entry Points & Module Organization](#7-entry-points--module-organization)
- [8. Public API Surface](#8-public-api-surface)

---

## 1. Class Inheritance Hierarchy

All classes live in `packages/survey-core/src/`. The inheritance tree:

```
Base                                          (base.ts)
 │
 ├── SurveyElementCore (abstract)             (survey-element.ts)
 │    │
 │    ├── SurveyModel                         (survey.ts)
 │    │   └── implements ISurvey, ISurveyData, ISurveyImpl,
 │    │       ISurveyTriggerOwner, ISurveyErrorOwner, ISurveyTimerText
 │    │
 │    └── SurveyElement<E>                    (survey-element.ts)
 │         │
 │         ├── Question                       (question.ts)
 │         │    │
 │         │    ├── QuestionNonValue          (questionnonvalue.ts)
 │         │    │    ├── QuestionHtmlModel              type: "html"
 │         │    │    └── QuestionImageModel             type: "image"
 │         │    │
 │         │    ├── QuestionTextBase          (question_textbase.ts)
 │         │    │    ├── QuestionTextModel              type: "text"
 │         │    │    └── QuestionCommentModel           type: "comment"
 │         │    │
 │         │    ├── QuestionSelectBase        (question_baseselect.ts)
 │         │    │    ├── QuestionDropdownModel          type: "dropdown"
 │         │    │    └── QuestionCheckboxBase
 │         │    │         ├── QuestionCheckboxModel     type: "checkbox"
 │         │    │         │    ├── QuestionRankingModel type: "ranking"
 │         │    │         │    └── QuestionTagboxModel  type: "tagbox"
 │         │    │         ├── QuestionRadiogroupModel   type: "radiogroup"
 │         │    │         ├── QuestionImagePickerModel  type: "imagepicker"
 │         │    │         └── QuestionButtonGroupModel  type: "buttongroup"
 │         │    │
 │         │    ├── QuestionExpressionModel             type: "expression"
 │         │    ├── QuestionBooleanModel                type: "boolean"
 │         │    ├── QuestionRatingModel                 type: "rating"
 │         │    ├── QuestionSliderModel                 type: "slider"
 │         │    │
 │         │    ├── QuestionFileModelBase     (question_file.ts)
 │         │    │    ├── QuestionFileModel              type: "file"
 │         │    │    └── QuestionSignaturePadModel      type: "signaturepad"
 │         │    │
 │         │    ├── QuestionMultipleTextModel           type: "multipletext"
 │         │    ├── QuestionPanelDynamicModel           type: "paneldynamic"
 │         │    │
 │         │    ├── QuestionMatrixBaseModel<TRow,TCol>  (martixBase.ts)
 │         │    │    ├── QuestionMatrixModel            type: "matrix"
 │         │    │    └── QuestionMatrixDropdownModelBase
 │         │    │         ├── QuestionMatrixDropdownModel  type: "matrixdropdown"
 │         │    │         └── QuestionMatrixDynamicModel   type: "matrixdynamic"
 │         │    │
 │         │    ├── QuestionEmptyModel                  type: "empty"
 │         │    └── QuestionCustomModelBase (abstract)  (question_custom.ts)
 │         │         ├── QuestionCustomModel   (wraps single question)
 │         │         └── QuestionCompositeModel (wraps panel with elements)
 │         │
 │         └── PanelModelBase                 (panel.ts)
 │              ├── PanelModel                (panel.ts)
 │              │    ├── PageModel            (page.ts)
 │              │    └── FlowPanelModel        (flowpanel.ts)
 │
 ├── QuestionRowModel                         (panel.ts)
 ├── ItemValue                                (itemvalue.ts)
 ├── CalculatedValue                          (calculatedValue.ts)
 ├── Trigger / SurveyTrigger                  (trigger.ts)
 ├── SurveyValidator                          (validator.ts)
 └── (other non-element helpers)
```

### Key Relationships

- **`Base`** is the root — provides the property system, change notifications, computed dependencies, expression runners
- **`SurveyElementCore`** adds title and localization support to `Base`
- **`SurveyElement<E>`** adds survey-element capabilities: parent reference, survey reference, CSS classes, visibility, animations
- **`Question`** extends `SurveyElement` — base for all question types
- **`PanelModelBase`** extends `SurveyElement` — base for panels and pages
- **`PageModel extends PanelModel extends PanelModelBase`** — a page is a panel

---

## 2. Base Class Property System

The `Base` class (`base.ts`) provides the foundation for all SurveyJS objects.

### Property Storage

All properties are stored in an internal `propertyHash` dictionary on each `Base` instance:

```typescript
// Internal: stores property values
protected propertyHash: { [key: string]: any };

// Read a property
getPropertyValue(name: string, defaultVal?: any): any

// Write a property (fires change notifications)
setPropertyValue(name: string, val: any): void
```

### Property Decorators

Two TypeScript decorators create getter/setter pairs backed by `propertyHash`:

```typescript
// Single value property
@property({ defaultValue: "", onSet: (newVal, target) => { ... } })
public myProp: string;

// Array property with change tracking
@propertyArray({ onPush: ..., onRemove: ..., onSet: ... })
public myArray: ItemValue[];
```

**What `@property` does:**
1. Creates a getter that calls `getPropertyValue(name, defaultValue)`
2. Creates a setter that calls `setPropertyValue(name, value)` — which fires `onPropertyChanged`
3. Supports `onSet` callback for side effects after value changes

**What `@propertyArray` does:**
1. Creates a getter returning the tracked array
2. The array is wrapped with change tracking (push, splice, pop, etc. fire callbacks)
3. Supports `onPush`, `onRemove`, `onSet` callbacks

### ComputedUpdater

Reactive computed properties that auto-update when dependencies change:

```typescript
import { ComputedUpdater } from "survey-core";

// The function is re-evaluated when any accessed property changes
question.width = new ComputedUpdater(() => {
  return survey.isCompact ? "50%" : "100%";
});
```

### Change Notifications

```typescript
// Fires when ANY property changes on this object
base.onPropertyChanged: EventBase<Base> // options: { name, oldValue, newValue, arrayChanges, target }

// Fires when any property changes on this or nested objects  
base.onPropertyValueChangedCallback: (name, oldValue, newValue, sender, arrayChanges) => void
```

### Expression Runner Integration

`Base` has built-in support for running expressions tied to properties:

```typescript
// Register an expression property (e.g., visibleIf, enableIf)
protected addExpressionProperty(name: string, onExecute: (obj, result) => void, canRun?: (obj) => boolean): void

// Run all registered expression properties
protected runConditionCore(values: HashTable<any>, properties: HashTable<any>): void
```

---

## 3. Key Interfaces

Defined in `packages/survey-core/src/base-interfaces.ts`:

### ISurvey

The main survey contract. Key members:

| Member | Description |
|---|---|
| `currentPage` | Active page reference |
| `pages` | All page references |
| `isDesignMode` | Whether in design (editor) mode |
| `isDisplayMode` | Whether in read-only display mode |
| `getQuestionByName(name)` | Find question by name |
| `getPageByQuestion(question)` | Get page containing a question |
| `requiredText` | Text for required indicator |
| `questionTitlePattern` | Title numbering pattern |
| `getExpressionDisplayValue(question, value, displayValue)` | Process expression display values |
| `isLoadingFromJson` | Whether currently deserializing |
| `uploadFiles(question, name, files, callback)` | File upload handler |
| `downloadFile(question, name, content, callback)` | File download handler |
| `clearFiles(question, name, value, fileName, callback)` | File clear handler |
| `matrixCellCreated(question, options)` | Matrix cell lifecycle |
| `matrixCellValueChanged(question, options)` | Matrix cell change notification |

### ISurveyData

Data access contract:

| Member | Description |
|---|---|
| `getValue(name)` | Get a question's value |
| `setValue(name, newValue, locNotification, allowNotifyValueChanged)` | Set a question's value |
| `getComment(name)` | Get comment text for a question |
| `setComment(name, newValue, locNotification)` | Set comment text |
| `getAllValues()` | Get all survey values |
| `getFilteredValues()` | Get filtered values for expression evaluation |
| `getFilteredProperties()` | Get filtered properties for expression evaluation |

### ISurveyImpl

Wiring interface:

| Member | Description |
|---|---|
| `getSurveyData()` | Returns `ISurveyData` |
| `getSurvey()` | Returns `ISurvey` |
| `getTextProcessor()` | Returns `ITextProcessor` for text piping |

### ISurveyElement

Common element interface:

| Member | Description |
|---|---|
| `name` | Element name |
| `isVisible` | Visibility state |
| `getType()` | Returns type string (e.g., `"text"`, `"panel"`) |
| `setSurveyImpl(value)` | Wire to survey |
| `selectedElementInDesign` | Selected in design mode |

### IElement (extends ISurveyElement + IConditionRunner)

| Member | Description |
|---|---|
| `visible` | Visibility |
| `startWithNewLine` | Layout: start new line |
| `width` | CSS width |
| `colSpan` | Grid column span |
| `removeElement(element)` | Remove child element |
| `dispose()` | Cleanup |

### IQuestion (extends IElement)

| Member | Description |
|---|---|
| `hasTitle` | Whether has title |
| `isEmpty()` | Whether value is empty |
| `value` | Current value |
| `clearValue()` | Clear the value |
| `getDisplayValue(keysAsText, value)` | Get display representation |
| `isAnswerCorrect()` | Quiz: check correctness |

### IPanel (extends ISurveyElement + IParentElement)

| Member | Description |
|---|---|
| `elements` | Child elements array |
| `getQuestionByName(name)` | Find question in panel |
| `indexOf(element)` | Get element index |

### IPage (extends IPanel + IConditionRunner)

| Member | Description |
|---|---|
| `isStartPage` | Whether this is the start page |

### ITextProcessor

Text piping (variable substitution in titles, descriptions, etc.):

| Member | Description |
|---|---|
| `processText(text, returnDisplayValue)` | Process `{variable}` references in text |
| `processTextEx(text, returnDisplayValue)` | Extended: also returns `hasAllValuesOnLastRun` |

### IProgressInfo

Progress tracking:

| Member | Description |
|---|---|
| `questionCount` | Total questions |
| `answeredQuestionCount` | Answered questions |
| `requiredQuestionCount` | Required questions |
| `requiredAnsweredQuestionCount` | Required questions answered |

### ISaveToJSONOptions / ILoadFromJSONOptions

Options for serialization and deserialization:

```typescript
interface ISaveToJSONOptions {
  storeDefaults?: boolean;        // Include default values
  version?: string;               // Schema version
  isSavingToService?: boolean;    // Strip editor-only data
  locale?: string;                // Export specific locale
}

interface ILoadFromJSONOptions {
  validatePropertyValues?: boolean;  // Validate during load
}
```

---

## 4. Serialization System (Serializer)

The serialization system is in `packages/survey-core/src/jsonobject.ts` (~2124 lines). It provides JSON-to-object and object-to-JSON conversion with a metadata registry.

### Core Classes

| Class | Purpose |
|---|---|
| `JsonObjectProperty` | Describes a single property: name, type, default value, visibility, choices, validators, serialization rules |
| `JsonMetadataClass` | Describes a registered class: name, parent, properties array, creator function. Supports property inheritance from parent classes |
| `JsonMetadata` | **The metadata registry** — `addClass`, `removeClass`, `getProperties`, `findClass`, `getChildrenClasses` |
| `JsonObject` | **Serializer/Deserializer** — `toJsonObject()` (serialize), `toObject()` (deserialize) |

### The `Serializer` Singleton

```typescript
// The global singleton — alias for JsonObject.metaData
export var Serializer = JsonObject.metaData;  // type: JsonMetadata
```

All code uses `Serializer` to register and query class metadata.

### Property Registration

```typescript
Serializer.addClass(
  "typename",              // Unique type name string
  [                        // Properties array
    "propertyName",                              // Simple string property
    { name: "count", type: "number", default: 0 },  // Typed with default
    { name: "choices:itemvalue[]" },             // Array of itemvalue objects
    {
      name: "inputType",
      default: "text",
      choices: ["text", "number", "email", "date", ...],
      visibleIf: (obj) => obj.getType() === "text"
    }
  ],
  (json) => new MyClass(),  // Creator function (for deserialization)
  "parentType"              // Parent type name (for property inheritance)
);
```

### Property Definition Options

| Option | Type | Description |
|---|---|---|
| `name` | `string` | Property name. Format: `"name"`, `"name:type"`, or `"name:type[]"` |
| `type` | `string` | `"string"`, `"number"`, `"boolean"`, `"text"`, `"html"`, `"color"`, `"itemvalue[]"`, `"trigger[]"`, etc. |
| `default` | `any` | Default value (not serialized if value === default) |
| `isRequired` | `boolean` | Whether required |
| `visible` | `boolean` | Whether visible in property editors |
| `visibleIf` | `function` | Conditional visibility |
| `choices` | `any[]` or `function` | Allowed values |
| `choicesByUrl` | `object` | REST-based choices |
| `isSerializable` | `boolean` | Whether to include in JSON output |
| `isLightSerializable` | `boolean` | Whether to include in lightweight JSON |
| `readOnly` | `boolean` | Read-only in editors |
| `category` | `string` | Property category for grouping |
| `onSet` | `function` | Callback after setting value |
| `onGetValue` | `function` | Custom getter for serialization |
| `onSetValue` | `function` | Custom setter for deserialization |
| `maxValue` | `number` | Maximum numeric value |
| `minValue` | `number` | Minimum numeric value |
| `dependsOn` | `string[]` | Property dependencies |

### Serialization Flow

**Object → JSON (`toJsonObject`):**
1. Iterate all registered properties for the object's type
2. Get each property's current value
3. Compare to default — skip if equal
4. For nested objects/arrays: recursively serialize
5. Return the JSON object

**JSON → Object (`toObject`):**
1. Get the object's registered type from `Serializer`
2. For each key in JSON:
   a. Find the matching `JsonObjectProperty`
   b. If property type has a creator → `Serializer.createClass()` for nested objects
   c. For arrays: iterate and create each item via its `type` field
   d. Set the value on the object
3. Call `endLoadingFromJson()` on the object

### Adding Properties to Existing Types

```typescript
// Add a custom property to ALL questions
Serializer.addProperty("question", {
  name: "tag",
  type: "string",
  category: "general",
  visibleIndex: 3
});

// Add a custom property to a specific question type
Serializer.addProperty("dropdown", {
  name: "renderAs",
  default: "default",
  choices: ["default", "select", "custom"]
});
```

---

## 5. Class Registration Mechanisms

SurveyJS uses four parallel registration systems:

### A. Serializer (Type Metadata)

Registers class metadata for JSON serialization/deserialization:

```typescript
Serializer.addClass("page", [...props], (json) => new PageModel(), "panel");
Serializer.addClass("checkbox", [...props], null, "checkboxbase");
```

- Parent-child relationships enable property inheritance
- `Serializer.createClass("checkbox")` instantiates objects from JSON
- `Serializer.getChildrenClasses("question")` returns all question subtypes

### B. ElementFactory / QuestionFactory

Defined in `questionfactory.ts`. Maps type strings to creator functions:

```typescript
// Register a question type
QuestionFactory.Instance.registerQuestion("checkbox", (name) => {
  return new QuestionCheckboxModel(name);
});

// Register a non-question element
ElementFactory.Instance.registerElement("panel", (name) => {
  return new PanelModel(name);
});

// Create an element by type
const question = ElementFactory.Instance.createElement("checkbox", "q1");
```

- `QuestionFactory` delegates to `ElementFactory`
- `createElement()` falls back to `ComponentCollection` for custom components
- `getAllToolboxTypes()` returns types visible in the Survey Creator toolbox

### C. RendererFactory

Maps `(questionType, renderAs)` pairs to custom renderers:

```typescript
// Register a custom renderer for dropdown
RendererFactory.Instance.registerRenderer("dropdown", "select", SelectRenderer);

// Get renderer for a question
const renderer = RendererFactory.Instance.getRenderer("dropdown", "select");
```

This enables rendering the same question type with different UI components.

### D. ComponentCollection

Declarative registration of custom question types:

```typescript
ComponentCollection.Instance.add({
  name: "country-picker",
  title: "Country Picker",
  questionJSON: {
    type: "dropdown",
    choicesByUrl: { url: "https://api.example.com/countries" }
  },
  onCreated(question) { /* initialization */ },
  onValueChanged(question, name, newValue) { /* reaction */ }
});
```

See [07-CUSTOM-QUESTION-TYPES.md](07-CUSTOM-QUESTION-TYPES.md) for detailed coverage.

---

## 6. Event System

Defined in `base.ts`. Three event classes:

```
Event<CallbackFunction, Sender, Options>     # Generic base
 └── EventBase<Sender, Options>              # Typed: callback = (sender, options) => any
      └── EventAsync<Sender, Options>        # Supports async callbacks returning Promise
```

### Event API

```typescript
const survey = new SurveyModel(json);

// Subscribe
survey.onValueChanged.add((sender, options) => {
  console.log(`${options.name} changed to ${options.value}`);
});

// Subscribe with unique key (for later removal)
survey.onValueChanged.add((sender, options) => { ... }, "myHandler");

// Unsubscribe
survey.onValueChanged.remove(handlerFunction);
survey.onValueChanged.removeByKey("myHandler");

// Check if has handlers
survey.onValueChanged.isEmpty;  // boolean
survey.onValueChanged.length;   // number of handlers
```

### EventBase vs EventAsync

| Feature | EventBase | EventAsync |
|---|---|---|
| **Callback signature** | `(sender, options) => void` | `(sender, options) => void \| Promise<void>` |
| **Execution** | Synchronous, sequential | Collects Promises, `Promise.all`, then `onComplete` |
| **Use cases** | Most events | `onCompleting`, `onCurrentPageChanging` |
| **Can block progression** | Via `options.allow = false` | Yes — async validation before page change or completion |

### Event Lifecycle

```typescript
// Synchronous event flow
event.fire(sender, options);
// 1. Iterates all registered callbacks
// 2. Calls each callback(sender, options) sequentially
// 3. Returns (options may be mutated by handlers)

// Async event flow
event.fire(sender, options, onComplete, onFirstAsync);
// 1. Iterates all registered callbacks
// 2. Collects any returned Promises
// 3. If async functions found: calls onFirstAsync(), then Promise.all(promises), then onComplete()
// 4. If no async functions: calls onComplete() synchronously
```

### Base Class Event Infrastructure

The `Base` class maintains an `eventList` array:

```typescript
// Create and track an event (auto-disposed)
protected addEvent<T>(): EventBase<Base, T>

// Generic property change event
public onPropertyChanged: EventBase<Base, { name, newValue, oldValue }>
```

### Typed Event Options

SurveyJS defines ~80+ event option interfaces in `survey-events-api.ts`:

```typescript
// Example event option types
interface ValueChangedEvent {
  name: string;      // Question name
  question: Question;
  value: any;        // New value
}

interface CompleteEvent {
  isCompleteOnTrigger: boolean;
  completedByTriggerName: string;
  showSaveInProgress: (text?: string) => void;
  showSaveError: (text?: string) => void;
  showSaveSuccess: (text?: string) => void;
  clearSaveMessages: (text?: string) => void;
}

interface CurrentPageChangedEvent {
  oldCurrentPage: PageModel;
  newCurrentPage: PageModel;
  isNextPage: boolean;
  isPrevPage: boolean;
}
```

See [04-SURVEY-MODEL-AND-LIFECYCLE.md](04-SURVEY-MODEL-AND-LIFECYCLE.md) for the complete event reference on `SurveyModel`.

---

## 7. Entry Points & Module Organization

### Main Entry Point Chain

```
packages/survey-core/entries/index.ts          # Main entry
├── exports * from "./chunks/core-wo-model"    # Everything except SurveyModel constructor
│   ├── exports * from "./chunks/model"        # ALL model classes (~326 lines)
│   ├── SVG bundle, RendererFactory, responsivity
│   ├── Action system, animation, drag helpers
│   └── Popup, list, dropdown UI models
└── exports { SurveyModel as Model }           # The main survey class
```

### `model.ts` Barrel File

The `entries/chunks/model.ts` file is the comprehensive barrel exporting the entire public API. Exports are grouped:

1. **Version & License** — `Version`, `ReleaseDate`, `setLicenseKey`, `slk`, `hasLicense`, `checkLibraryVersion`
2. **Settings & Helpers** — `settings`, `Helpers`, `AnswerRequiredError`, `RequiredInAllRowsError`, etc.
3. **Validators** — `SurveyValidator`, `NumericValidator`, `TextValidator`, `EmailValidator`, `RegexValidator`, `ExpressionValidator`, `AnswerCountValidator`
4. **Core Data** — `ItemValue`, `Base`, `EventBase`, `EventAsync`, `ArrayChanges`, `ComputedUpdater`
5. **Interfaces** — All from `base-interfaces.ts`
6. **Serialization** — `Serializer`, `JsonMetadata`, `JsonMetadataClass`, `JsonObject`, `JsonObjectProperty`, `property`, `propertyArray`
7. **Expression Engine** — `ConditionRunner`, `ExpressionRunner`, `Operand`, `Const`, `Variable`, `BinaryOperand`, `FunctionOperand`, `UnaryOperand`, `FunctionFactory`, `ConditionsParser`
8. **Survey Element** — `SurveyElementCore`, `SurveyElement`, `CalculatedValue`
9. **Localization** — `LocalizableString`, `LocalizableStrings`, `surveyLocalization`, `surveyStrings`, `englishStrings`
10. **Question Models** — All 25+ question model classes
11. **Container Models** — `PanelModel`, `PanelModelBase`, `FlowPanelModel`, `PageModel`, `QuestionRowModel`
12. **SurveyModel** — The main class
13. **Event Types** — All ~80+ event option interfaces from `survey-events-api.ts`
14. **Triggers** — `Trigger`, `SurveyTrigger`, `SurveyTriggerComplete`, `SurveyTriggerSetValue`, `SurveyTriggerVisible`, `SurveyTriggerCopyValue`, `SurveyTriggerRunExpression`, `SurveyTriggerSkip`
15. **UI Infrastructure** — `PopupSurveyModel`, `TextPreProcessor`, `ComponentCollection`, `RendererFactory`, `QuestionFactory`, `ElementFactory`, `CustomWidgetCollection`
16. **Input Masks** — `InputMaskBase`, `InputMaskPattern`, `InputMaskNumeric`, `InputMaskDateTime`, `InputMaskCurrency`
17. **UI Models** — `PopupModel`, `ListModel`, `MultiSelectListModel`, `DropdownListModel`, `DropdownMultiSelectListModel`, `ActionContainer`, `AdaptiveActionContainer`, `Action`
18. **CSS & Themes** — `CssClassBuilder`, `surveyCss`, `defaultCss`, `ITheme`
19. **Drag & Drop** — `DragDropCore`, `DragDropChoices`
20. **Utilities** — Animation, responsivity, device detection

### Framework Package Entry Points

Each framework package is a thin rendering layer:

```typescript
// survey-react-ui/entries/index.ts
export * from "./react-ui-model";        // React components for all question types
export { SurveyModel as Model } from "survey-core";

// survey-js-ui/entries/index.ts  
import "preact/compat";                  // Alias React → Preact
export * from "survey-react-ui/entries/react-ui-model";  // Reuse React components

// survey-angular-ui — Angular components with templates
// survey-vue3-ui — Vue 3 SFCs
```

---

## 8. Public API Surface

### Core Infrastructure

| Export | Purpose |
|---|---|
| `Base` | Root class for all SurveyJS objects |
| `SurveyElementCore` | Abstract base with title/localization |
| `SurveyElement` | Element with survey/parent/CSS/visibility |
| `EventBase<S,O>` | Synchronous event class |
| `EventAsync<S,O>` | Async event class (supports Promise) |
| `ComputedUpdater` | Reactive computed property value |
| `ArrayChanges` | Array change notification details |
| `Serializer` | Global type metadata registry |
| `JsonObject` | Serialization/deserialization engine |
| `JsonObjectProperty` | Property metadata descriptor |
| `property` / `propertyArray` | TypeScript decorators |
| `settings` | Global settings object |
| `Helpers` | Utility functions |
| `Version` / `ReleaseDate` | Library version info |
| `setLicenseKey` | Set license key |

### Survey & Container Models

| Export | JSON Type | Description |
|---|---|---|
| `SurveyModel` / `Model` | — | The main survey container |
| `PageModel` | `"page"` | Survey page (extends PanelModel) |
| `PanelModel` | `"panel"` | Panel container for questions |
| `PanelModelBase` | — | Abstract panel base |
| `FlowPanelModel` | `"flowpanel"` | Flow-layout panel |
| `QuestionRowModel` | — | Row layout within panels |
| `PopupSurveyModel` | — | Survey displayed in a popup window |

### Question Models (25+)

| Export | JSON Type | Base Class |
|---|---|---|
| `Question` | `"question"` | Base for all questions |
| `QuestionNonValue` | `"nonvalue"` | Display-only base (html, image) |
| `QuestionSelectBase` | `"selectbase"` | Choice-based base |
| `QuestionCheckboxBase` | `"checkboxbase"` | Multi-choice base |
| `QuestionTextModel` | `"text"` | Single-line text input |
| `QuestionCommentModel` | `"comment"` | Multi-line text area |
| `QuestionDropdownModel` | `"dropdown"` | Single-select dropdown |
| `QuestionCheckboxModel` | `"checkbox"` | Multi-select checkboxes |
| `QuestionRadiogroupModel` | `"radiogroup"` | Single-select radio buttons |
| `QuestionTagboxModel` | `"tagbox"` | Multi-select dropdown (tag input) |
| `QuestionRankingModel` | `"ranking"` | Drag-to-rank items |
| `QuestionImagePickerModel` | `"imagepicker"` | Visual image selection |
| `QuestionBooleanModel` | `"boolean"` | Yes/No toggle |
| `QuestionRatingModel` | `"rating"` | Star/smiley/label rating |
| `QuestionSliderModel` | `"slider"` | Numeric slider (single/range) |
| `QuestionExpressionModel` | `"expression"` | Computed display value |
| `QuestionFileModel` | `"file"` | File upload |
| `QuestionSignaturePadModel` | `"signaturepad"` | Signature drawing |
| `QuestionHtmlModel` | `"html"` | Static HTML display |
| `QuestionImageModel` | `"image"` | Image/video display |
| `QuestionMultipleTextModel` | `"multipletext"` | Multiple text inputs |
| `QuestionPanelDynamicModel` | `"paneldynamic"` | Dynamic panel array |
| `QuestionMatrixModel` | `"matrix"` | Single-row matrix |
| `QuestionMatrixDropdownModel` | `"matrixdropdown"` | Multi-column matrix |
| `QuestionMatrixDynamicModel` | `"matrixdynamic"` | Dynamic-row matrix |
| `QuestionCustomModel` | (dynamic) | Wrapped single question |
| `QuestionCompositeModel` | (dynamic) | Wrapped panel |
| `QuestionButtonGroupModel` | `"buttongroup"` | Button selection (experimental) |
| `QuestionEmptyModel` | `"empty"` | Empty placeholder |

### Validation

| Export | Description |
|---|---|
| `SurveyValidator` | Base validator class |
| `NumericValidator` | Min/max numeric range |
| `TextValidator` | Min/max text length, pattern |
| `EmailValidator` | Email format |
| `RegexValidator` | Custom regex pattern |
| `ExpressionValidator` | Expression-based validation |
| `AnswerCountValidator` | Min/max selected choices |

### Expression Engine

| Export | Description |
|---|---|
| `ConditionRunner` | Evaluates expressions → boolean |
| `ExpressionRunner` | Evaluates expressions → any value |
| `FunctionFactory` | Registry of expression functions |
| `ConditionsParser` | Parses expression strings |
| `Operand` | AST node base class |
| `Const` | Literal value node |
| `Variable` | Variable reference node |
| `BinaryOperand` | Two-operand operation node |
| `UnaryOperand` | Single-operand operation node |
| `FunctionOperand` | Function call node |

### Factories

| Export | Description |
|---|---|
| `QuestionFactory` | Creates questions by type string |
| `ElementFactory` | Creates any element by type string |
| `RendererFactory` | Maps custom renderers to question types |
| `ComponentCollection` | Registry for custom question components |
| `CustomWidgetCollection` | Registry for custom widgets |

### Triggers

| Export | JSON Type | Description |
|---|---|---|
| `Trigger` | `"trigger"` | Base trigger class |
| `SurveyTrigger` | — | Survey-aware trigger base |
| `SurveyTriggerComplete` | `"completetrigger"` | Completes survey |
| `SurveyTriggerSetValue` | `"setvaluetrigger"` | Sets a question value |
| `SurveyTriggerVisible` | `"visibletrigger"` | Changes visibility |
| `SurveyTriggerCopyValue` | `"copyvaluetrigger"` | Copies value between questions |
| `SurveyTriggerRunExpression` | `"runexpressiontrigger"` | Runs expression, optionally stores result |
| `SurveyTriggerSkip` | `"skiptrigger"` | Navigates to a question |

### Data & Items

| Export | Description |
|---|---|
| `ItemValue` | Choice item (value + text pair) |
| `CalculatedValue` | Computed survey variable |
| `ChoicesRestful` | REST-based choices source |
| `LocalizableString` | Multi-locale string wrapper |
| `LocalizableStrings` | Collection of localizable strings |

### UI Models

| Export | Description |
|---|---|
| `PopupModel` | Popup container model |
| `ListModel` | Single-select list model |
| `MultiSelectListModel` | Multi-select list model |
| `DropdownListModel` | Dropdown with search |
| `DropdownMultiSelectListModel` | Multi-select dropdown |
| `ActionContainer` | Toolbar/action bar container |
| `AdaptiveActionContainer` | Responsive action container |
| `Action` | Individual action item |
| `Notifier` | Toast notification model |
| `Cover` | Advanced header/cover model |
| `TOCModel` | Table of contents navigation |
| `ProgressButtons` | Progress bar with buttons |

### CSS & Themes

| Export | Description |
|---|---|
| `CssClassBuilder` | Fluent CSS class string builder |
| `surveyCss` | CSS class registry |
| `defaultCss` | Default CSS class definitions |
| `ITheme` | Theme definition interface |

### Input Masks

| Export | Description |
|---|---|
| `InputMaskBase` | Base mask class |
| `InputMaskPattern` | Pattern-based mask (e.g., phone) |
| `InputMaskNumeric` | Numeric mask |
| `InputMaskDateTime` | Date/time mask |
| `InputMaskCurrency` | Currency mask |

---

## Related Documentation

| Document | Description |
|---|---|
| [01-PROJECT-OVERVIEW.md](01-PROJECT-OVERVIEW.md) | Repository structure, build system, development setup |
| [03-QUESTION-TYPES-REFERENCE.md](03-QUESTION-TYPES-REFERENCE.md) | All 25 question types with full property details |
| [04-SURVEY-MODEL-AND-LIFECYCLE.md](04-SURVEY-MODEL-AND-LIFECYCLE.md) | SurveyModel lifecycle, events, data flow |
| [05-EXPRESSION-AND-CONDITION-SYSTEM.md](05-EXPRESSION-AND-CONDITION-SYSTEM.md) | Expression language, conditions, triggers |
| [06-LOCALIZATION-AND-THEMING.md](06-LOCALIZATION-AND-THEMING.md) | Localization and theming systems |
| [07-CUSTOM-QUESTION-TYPES.md](07-CUSTOM-QUESTION-TYPES.md) | Custom component development |
| [08-TESTING-GUIDE.md](08-TESTING-GUIDE.md) | Testing infrastructure and patterns |
