# SurveyJS SurveyModel & Lifecycle

> **Audience:** AI agents and developers building applications with SurveyJS.
> **Scope:** SurveyModel class, lifecycle, state machine, data flow, navigation, validation, complete event reference, and settings.

---

## Table of Contents

- [1. SurveyModel Overview](#1-surveymodel-overview)
- [2. State Machine](#2-state-machine)
- [3. Lifecycle Flow](#3-lifecycle-flow)
- [4. Data Flow](#4-data-flow)
- [5. Navigation Methods](#5-navigation-methods)
- [6. Validation System](#6-validation-system)
- [7. Complete Event Reference](#7-complete-event-reference)
- [8. Settings Object Reference](#8-settings-object-reference)
- [9. Key SurveyModel Properties](#9-key-surveymodel-properties)

---

## 1. SurveyModel Overview

`SurveyModel` is the central class of SurveyJS. It:

- Holds all pages, panels, and questions
- Stores all answer data (`valuesHash`) and variables (`variablesHash`)
- Manages navigation between pages
- Evaluates conditions, expressions, and triggers
- Handles validation, completion, and data serialization
- Exposes 100+ events for extensibility

**Class declaration** (in `packages/survey-core/src/survey.ts`):
```typescript
class SurveyModel extends SurveyElementCore
  implements ISurvey, ISurveyData, ISurveyImpl,
             ISurveyTriggerOwner, ISurveyErrorOwner, ISurveyTimerText
```

**Construction:**
```typescript
// From JSON
const survey = new SurveyModel(json);

// From JSON string
const survey = new SurveyModel('{ "pages": [...] }');

// Empty, then load later
const survey = new SurveyModel();
survey.fromJSON(json);
```

---

## 2. State Machine

The `state` property returns the current survey state:

```
"loading"  →  "starting"  →  "running"  →  "preview"  →  "completed"
                                                          "completedbefore"
                                     (if no pages)   →  "empty"
```

| State | Description |
|---|---|
| `"loading"` | Survey is being deserialized from JSON. |
| `"starting"` | Survey has a start page (`firstPageIsStartPage = true`). Waiting for user to click Start. |
| `"running"` | Survey is active. User can navigate pages and answer questions. |
| `"preview"` | Survey is in preview mode (read-only view of all answers before final submission). |
| `"completed"` | Survey has been completed. Shows the "thank you" page. |
| `"completedbefore"` | Survey was already completed (cookie check or `completedBeforeHtml`). |
| `"empty"` | Survey has no visible pages. |

---

## 3. Lifecycle Flow

### Phase 1: Creation

```
new SurveyModel(json)
├── onBeforeRunConstructor()
├── onBeforeCreating()
├── Create pages array (with add/remove callbacks)
├── Wire change handlers (CSS, visible indexes, etc.)
├── fromJSON(json)
│   ├── Parse JSON
│   ├── Create all pages, panels, questions from JSON
│   ├── Set up expression properties (visibleIf, enableIf, etc.)
│   └── Fire onEndLoadingFromJson
├── onCreating()
├── render(element)  (if DOM element provided)
│   └── Fire onAfterRenderSurvey
└── updateCss()
```

### Phase 2: Start (Optional)

If `firstPageIsStartPage = true`:
```
state = "starting"  →  Shows start page
User clicks Start
├── start()
│   ├── Validate start page questions
│   ├── isStartedState = false
│   ├── state → "running"
│   ├── Fire onStarted
│   └── currentPageNo = 0 (first real page)
```

### Phase 3: Running (Navigation)

```
nextPage()
├── Validate current page (if checkErrorsMode allows)
├── Fire onCurrentPageChanging (async - can cancel)
├── Run triggers
├── Run conditions on all questions
├── Set currentPage to next visible page
├── Fire onCurrentPageChanged
└── Scroll to top

prevPage()
├── Handle skipped pages
├── Set currentPage to previous
└── Fire onCurrentPageChanged
```

### Phase 4: Value Changes

```
setValue(name, newValue)
├── Fire onValueChanging → can modify value
├── Validate on value changing (if mode is "onValueChanging")
├── Check if value actually changed
├── Store in valuesHash (or delete if empty)
├── updateOnSetValue()
│   ├── Update question UI via updateQuestionValue()
│   ├── checkTriggersAndRunConditions()
│   │   ├── Evaluate all visibleIf, enableIf, requiredIf expressions
│   │   ├── Run all triggers
│   │   ├── Run calculated values
│   │   └── Update visible indexes
│   ├── Fire onValueChanged
│   └── tryGoNextPageAutomatic() (if goNextPageAutomatic = true)
```

### Phase 5: Preview (Optional)

```
showPreview()
├── Fire onShowingPreview → can cancel
├── state → "preview"
└── All questions become read-only
```

### Phase 6: Completion

```
tryComplete() / doComplete()
├── Validate current page (for tryComplete)
├── Fire onCompleting (EventAsync - can cancel, supports async)
├── stopTimer()
├── isCompleted = true → state = "completed"
├── clearUnusedValues()
├── Fire onComplete
│   └── Handler should save results (options.showSaveInProgress, showSaveError, showSaveSuccess)
├── Fire onNavigateToUrl
└── navigateTo(url) if specified and no save in progress
```

### Phase 7: Disposal

```
dispose()
├── Remove event listeners
├── Dispose all pages/questions
└── Clean up layout elements
```

---

## 4. Data Flow

### Internal Storage

| Store | Variable | Purpose |
|---|---|---|
| `valuesHash` | `HashTable<any>` | All question answer values |
| `variablesHash` | `HashTable<any>` | Variables and calculated values (not tied to questions) |

### Reading Data

```typescript
// Get a single question's value
const value = survey.getValue("questionName");

// Get all data (makes a copy)
const allData = survey.data;  // { q1: "answer1", q2: 42, ... }

// Get a variable
const v = survey.getVariable("myVar");

// Get plain data (deep copy, excludes calculated values)
const plain = survey.getPlainData();
```

### Writing Data

```typescript
// Set a single question's value (fires events, runs triggers)
survey.setValue("questionName", "newValue");

// Set all data at once (clears existing, runs conditions)
survey.data = { q1: "answer1", q2: 42 };

// Merge partial data into existing answers
survey.mergeData({ q3: "additional" });

// Set a variable (available in expressions as {variableName})
survey.setVariable("discount", 0.15);

// Clear all data
survey.clear();
```

### `data` Property Details

**Getter:** Builds a new object from `valuesHash` keys + `calculatedValues` with `includeIntoResult = true`.

**Setter:**
1. Clears `valuesHash`
2. Iterates over new data
3. Updates all question values
4. Runs conditions/triggers

### Built-In Expression Variables

Available in expressions via `{variableName}`:

| Variable | Description |
|---|---|
| `{pageno}` | Current page number (1-based) |
| `{pagecount}` | Total number of visible pages |
| `{correctedanswers}` | Number of correct answers (quiz mode) |
| `{incorrectanswers}` | Number of incorrect answers |
| `{questioncount}` | Total number of questions |
| `{locale}` | Current locale string |

---

## 5. Navigation Methods

| Method | Returns | Description |
|---|---|---|
| `start()` | `void` | Transitions from start page to first survey page. Fires `onStarted`. |
| `nextPage()` | `boolean` | Validates current page, then moves to next. Returns `false` if last page or validation errors. |
| `prevPage()` | `boolean` | Moves to previous page (respects skipped pages). Returns `false` if first page. |
| `tryComplete()` | `boolean` | Validates last page, then completes. Alias for `completeLastPage()`. |
| `doComplete(isCompleteOnTrigger?)` | `boolean` | Force-completes regardless of validation. Fires async `onCompleting` → `onComplete`. |
| `showPreview()` | `void` | Switches to preview mode. Fires `onShowingPreview`. |
| `cancelPreview()` | `void` | Returns to last page from preview mode. |

### Navigation Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `currentPage` | `PageModel` | First page | Active page. |
| `currentPageNo` | `number` | `0` | Zero-based page index. |
| `isFirstPage` | `boolean` | — | Whether on first page. |
| `isLastPage` | `boolean` | — | Whether on last page. |
| `visiblePages` | `PageModel[]` | — | Array of visible pages. |
| `visiblePageCount` | `number` | — | Count of visible pages. |
| `firstPageIsStartPage` | `boolean` | `false` | Treat first page as start page (not counted in progress). |
| `autoAdvanceEnabled` | `boolean` | `false` | Auto-advance when all questions on page are answered. (Replaces deprecated `goNextPageAutomatic`.) |
| `autoAdvanceAllowComplete` | `boolean` | `true` | Auto-complete when last page is fully answered (with `autoAdvanceEnabled`). (Replaces deprecated `allowCompleteSurveyAutomatic`.) |
| `showNavigationButtons` | `boolean` | `true` | Whether to show navigation buttons. (Accepts legacy string values for backward compatibility, which set `navigationButtonsLocation`.) |
| `navigationButtonsLocation` | `"top"` \| `"bottom"` \| `"topBottom"` | `"bottom"` | Navigation button placement. |
| `showPrevButton` | `boolean` | `true` | Show Previous button. |
| `showProgressBar` | `boolean` | `false` | Whether to show the progress bar. (Accepts legacy string values for backward compatibility, which set `progressBarLocation`.) |
| `progressBarLocation` | `"auto"` \| `"aboveheader"` \| `"belowheader"` \| `"bottom"` \| `"topbottom"` | `"auto"` | Progress bar position. |
| `progressBarType` | `"pages"` \| `"questions"` \| `"requiredQuestions"` \| `"correctQuestions"` | `"pages"` | What the progress bar tracks. |

---

## 6. Validation System

### Validation Modes

Controlled by `checkErrorsMode`:

| Mode | Behavior |
|---|---|
| `"onNextPage"` (default) | Validate when navigating to next page or completing. |
| `"onValueChanged"` | Validate each question when its value changes. |
| `"onComplete"` | Only validate on survey completion. |

### Validation Cascade

When validation runs, it cascades through these stages:

1. **Question Validators** — Built-in validators attached to questions (`validators` property)
2. **`onValidateQuestion` event** — Custom validation logic per question
3. **`onServerValidateQuestions` event** — Server-side async validation
4. **`onValidatePanel` event** — Panel-level custom validation
5. **`onValidatePage` event** — Page-level custom validation

### Built-In Validators

| Validator | Properties | Description |
|---|---|---|
| `NumericValidator` | `minValue`, `maxValue` | Value must be in numeric range. |
| `TextValidator` | `minLength`, `maxLength`, `allowDigits` | Text length constraints. |
| `EmailValidator` | — | Must be valid email format. |
| `RegexValidator` | `regex` | Must match regex pattern. |
| `ExpressionValidator` | `expression` | Expression must evaluate to true. |
| `AnswerCountValidator` | `minCount`, `maxCount` | Number of selected choices in checkbox. |

### Validator JSON Example

```json
{
  "type": "text",
  "name": "age",
  "inputType": "number",
  "validators": [
    {
      "type": "numeric",
      "minValue": 18,
      "maxValue": 120,
      "text": "Age must be between 18 and 120"
    }
  ]
}
```

---

## 7. Complete Event Reference

### Survey Lifecycle & Completion

| Event | Type | Options | Description |
|---|---|---|---|
| `onEndLoadingFromJson` | `EventBase` | — | After JSON deserialization completes |
| `onStarted` | `EventBase` | — | After `start()` transitions to "running" |
| `onCompleting` | **`EventAsync`** | `{ allow, isCompleteOnTrigger, completedByTriggerName }` | Before completion — **can cancel**, supports async handlers |
| `onComplete` | `EventBase` | `{ isCompleteOnTrigger, showSaveInProgress, showSaveError, showSaveSuccess, clearSaveMessages }` | After completion — save results here |
| `onShowingPreview` | `EventBase` | `{ allow, allowShowPreview }` | Before preview — can cancel |
| `onNavigateToUrl` | `EventBase` | `{ url, allow }` | Before URL redirect — can modify URL or cancel |
| `onPartialSend` | `EventBase` | — | For saving incomplete results (auto-save) |

### Navigation

| Event | Type | Options | Description |
|---|---|---|---|
| `onCurrentPageChanging` | **`EventAsync`** | `{ oldCurrentPage, newCurrentPage, isNextPage, isPrevPage, allow }` | Before page switch — **can cancel**, async |
| `onCurrentPageChanged` | `EventBase` | `{ oldCurrentPage, newCurrentPage, isNextPage, isPrevPage }` | After page switch |
| `onScrollToTop` | `EventBase` | `{ allow }` | Before scrolling to top — can cancel |

### Value & Data

| Event | Type | Options | Description |
|---|---|---|---|
| `onValueChanging` | `EventBase` | `{ name, question, value, oldValue }` | Before value change — can modify `value` |
| `onValueChanged` | `EventBase` | `{ name, question, value }` | After value change |
| `onVariableChanged` | `EventBase` | `{ name, value }` | After variable/calculated value changes |
| `onDynamicPanelValueChanged` | `EventBase` | `{ question, panelIndex, panelData, name, value }` | Value change inside dynamic panel |
| `onDynamicPanelValueChanging` | `EventBase` | `{ question, panelIndex, panelData, name, value, oldValue }` | Before value change in dynamic panel |
| `onMatrixCellValueChanged` | `EventBase` | `{ question, row, columnName, value, getCellQuestion }` | After matrix cell value change |
| `onMatrixCellValueChanging` | `EventBase` | `{ question, row, columnName, value, oldValue }` | Before matrix cell value change |

### Visibility

| Event | Type | Options | Description |
|---|---|---|---|
| `onQuestionVisibleChanged` | `EventBase` | `{ question, name, visible }` | Question visibility changed |
| `onPageVisibleChanged` | `EventBase` | `{ page, visible }` | Page visibility changed |
| `onPanelVisibleChanged` | `EventBase` | `{ panel, visible }` | Panel visibility changed |

### Element Lifecycle (Add/Remove/Create)

| Event | Type | Options | Description |
|---|---|---|---|
| `onQuestionCreated` | `EventBase` | `{ question }` | Question object instantiated |
| `onQuestionAdded` | `EventBase` | `{ question, name, index, page, parentPanel, rootPanel }` | Question added to container |
| `onQuestionRemoved` | `EventBase` | `{ question, name }` | Question removed |
| `onPanelAdded` | `EventBase` | `{ panel, name, index, page, parentPanel, rootPanel }` | Panel added |
| `onPanelRemoved` | `EventBase` | `{ panel, name }` | Panel removed |
| `onPageAdded` | `EventBase` | `{ page }` | Page added |
| `onMatrixColumnAdded` | `EventBase` | `{ question, column }` | Matrix column added |
| `onMultipleTextItemAdded` | `EventBase` | `{ question, item }` | Multiple text item added |

### Validation Events

| Event | Type | Options | Description |
|---|---|---|---|
| `onValidateQuestion` | `EventBase` | `{ question, name, value, error }` | Custom question validation. Set `error` to fail. |
| `onValidatePanel` | `EventBase` | `{ panel, name, error }` | Custom panel validation |
| `onValidatePage` | `EventBase` | `{ page, error }` | Custom page validation |
| `onServerValidateQuestions` | `EventBase` | `{ data, errors, complete }` | Server-side validation. Call `complete()` when done. |
| `onMatrixCellValidate` | `EventBase` | `{ question, row, columnName, value, error }` | Matrix cell validation |

### Rendering & CSS

| Event | Type | Options | Description |
|---|---|---|---|
| `onAfterRenderSurvey` | `EventBase` | `{ htmlElement, survey }` | Survey rendered to DOM |
| `onAfterRenderHeader` | `EventBase` | `{ htmlElement }` | Header rendered |
| `onAfterRenderPage` | `EventBase` | `{ page, htmlElement }` | Page rendered |
| `onAfterRenderQuestion` | `EventBase` | `{ question, htmlElement }` | Question rendered |
| `onAfterRenderQuestionInput` | `EventBase` | `{ question, htmlElement }` | Question input rendered |
| `onAfterRenderPanel` | `EventBase` | `{ panel, htmlElement }` | Panel rendered |
| `onAfterRenderMatrixCell` | `EventBase` | `{ question, cell, htmlElement }` | Matrix cell rendered |
| `onUpdateQuestionCssClasses` | `EventBase` | `{ question, cssClasses }` | Customize question CSS classes |
| `onUpdatePanelCssClasses` | `EventBase` | `{ panel, cssClasses }` | Customize panel CSS classes |
| `onUpdatePageCssClasses` | `EventBase` | `{ page, cssClasses }` | Customize page CSS classes |
| `onUpdateChoiceItemCss` | `EventBase` | `{ question, item, css }` | Customize choice item CSS |

### Title, Number & Text Formatting

| Event | Type | Options | Description |
|---|---|---|---|
| `onGetQuestionTitle` | `EventBase` | `{ question, title }` | Modify question title text |
| `onGetQuestionDisplayValue` | `EventBase` | `{ question, displayValue }` | Modify displayed answer value |
| `onGetTitleTagName` | `EventBase` | `{ element, tagName }` | Change HTML tag for titles |
| `onGetQuestionNumber` | `EventBase` | `{ question, number }` | Modify question number |
| `onGetPanelNumber` | `EventBase` | `{ panel, number }` | Modify panel number |
| `onGetPageNumber` | `EventBase` | `{ page, number }` | Modify page number |
| `onGetProgressText` | `EventBase` | `{ text }` | Modify progress bar text |
| `onTextMarkdown` | `EventBase` | `{ element, name, text, html }` | Convert Markdown to HTML |
| `onTextRenderAs` | `EventBase` | `{ element, name, renderAs }` | Custom text renderer |
| `onProcessHtml` | `EventBase` | `{ html, reason }` | Modify HTML before display |
| `onProcessDynamicText` | `EventBase` | `{ text, element, name }` | Process `{variable}` text piping |
| `onGetExpressionDisplayValue` | `EventBase` | `{ question, value, displayValue }` | Expression display value |

### Focus & Interaction

| Event | Type | Options | Description |
|---|---|---|---|
| `onFocusInQuestion` | `EventBase` | `{ question }` | Question element received focus |
| `onFocusInPanel` | `EventBase` | `{ panel }` | Panel element received focus |
| `onPopupVisibleChanged` | `EventBase` | `{ question, popup, visible }` | Popup became visible/hidden |
| `onOpenDropdownMenu` | `EventBase` | `{ question, menuType }` | Before dropdown menu opens |

### Choices

| Event | Type | Options | Description |
|---|---|---|---|
| `onShowingChoiceItem` | `EventBase` | `{ question, item, visible }` | Before choice displayed — set `visible` to hide |
| `onChoicesLazyLoad` | `EventBase` | `{ question, filter, skip, take, setItems }` | Lazy-load choices. Call `setItems(items, totalCount)`. |
| `onChoicesSearch` | `EventBase` | `{ question, filter, filteredChoices }` | Custom choice filtering |
| `onGetChoiceDisplayValue` | `EventBase` | `{ question, values, setItems }` | Load display text for stored values |
| `onChoicesLoaded` | `EventBase` | `{ question, choices }` | Choices loaded from REST |
| `onCreateCustomChoiceItem` | `EventBase` | `{ question, text }` | Custom choice item creation |

### File Operations

| Event | Type | Options | Description |
|---|---|---|---|
| `onOpenFileChooser` | `EventBase` | `{ question, element, elementType, callback }` | Open file select dialog |
| `onUploadFiles` | `EventBase` | `{ question, name, files, callback }` | Upload files. Call `callback("success", fileInfoArray)`. |
| `onDownloadFile` | `EventBase` | `{ question, name, content, fileValue, callback }` | Download file. Call `callback("success", url)`. |
| `onClearFiles` | `EventBase` | `{ question, name, value, fileName, callback }` | Delete files. Call `callback("success", value)`. |

### Matrix Events

| Event | Type | Options | Description |
|---|---|---|---|
| `onMatrixRowAdded` | `EventBase` | `{ question, row }` | After row added |
| `onMatrixRowAdding` | `EventBase` | `{ question, allow }` | Before row added — can cancel |
| `onMatrixRowRemoving` | `EventBase` | `{ question, row, rowIndex, allow }` | Before row removed — can cancel |
| `onMatrixRowRemoved` | `EventBase` | `{ question, row, rowIndex }` | After row removed |
| `onMatrixRenderRemoveButton` | `EventBase` | `{ question, row, rowIndex, allow }` | Control remove button visibility |
| `onMatrixDetailPanelVisibleChanged` | `EventBase` | `{ question, row, rowIndex, detailPanel, visible }` | Detail panel expanded/collapsed |
| `onMatrixCellCreating` | `EventBase` | `{ question, row, column, columnName, cellType }` | Before cell creation — change type |
| `onMatrixCellCreated` | `EventBase` | `{ question, row, column, columnName, cell, cellQuestion }` | After cell creation |
| `onMatrixRowDragOver` | `EventBase` | `{ question, fromIndex, toIndex }` | Matrix row drag event |

### Dynamic Panel Events

| Event | Type | Options | Description |
|---|---|---|---|
| `onDynamicPanelAdded` | `EventBase` | `{ question, panel, panelIndex }` | Panel added |
| `onDynamicPanelRemoved` | `EventBase` | `{ question, panel, panelIndex }` | Panel removed |
| `onDynamicPanelRemoving` | `EventBase` | `{ question, panel, panelIndex, allow }` | Before panel removed — can cancel |
| `onGetDynamicPanelTabTitle` | `EventBase` | `{ question, panel, panelIndex, title }` | Modify tab title |
| `onDynamicPanelCurrentIndexChanged` | `EventBase` | `{ question, panel, panelIndex }` | Active panel changed |

### Timer Events

| Event | Type | Options | Description |
|---|---|---|---|
| `onTimerTick` | `EventBase` | `{ seconds }` | Fired every second while timer runs |
| `onTimerPanelInfoText` | `EventBase` | `{ text }` | Modify timer display text |

### Title Actions

| Event | Type | Options | Description |
|---|---|---|---|
| `onGetQuestionTitleActions` | `EventBase` | `{ question, titleActions }` | Customize question title actions |
| `onGetPanelTitleActions` | `EventBase` | `{ panel, titleActions }` | Customize panel title actions |
| `onGetPageTitleActions` | `EventBase` | `{ page, titleActions }` | Customize page title actions |
| `onGetPanelFooterActions` | `EventBase` | `{ panel, actions, question }` | Customize panel footer actions |
| `onGetMatrixRowActions` | `EventBase` | `{ question, row, actions }` | Customize matrix row actions |

### Triggers & Expressions

| Event | Type | Options | Description |
|---|---|---|---|
| `onTriggerExecuted` | `EventBase` | `{ trigger }` | After a trigger executes |
| `onDragDropAllow` | `EventBase` | `{ draggedElement, target, isBottom, allow }` | Control drag-drop (design mode) |
| `onExpressionRunning` | `EventBase` | `{ expression, result, allow }` | Before expression evaluation |

### Miscellaneous

| Event | Type | Options | Description |
|---|---|---|---|
| `onLocaleChangedEvent` | `EventBase` | `{ locale }` | After locale changes |
| `onUIStateChanged` | `EventBase` | — | UI state changed (collapsed/expanded) |
| `onElementContentVisibilityChanged` | `EventBase` | `{ element }` | Element expanded/collapsed |
| `onElementWrapperComponentName` | `EventBase` | `{ element, componentName, reason }` | Custom wrapper component |
| `onElementWrapperComponentData` | `EventBase` | `{ element, componentData, reason }` | Custom wrapper data |

**Note:** Only two events are `EventAsync` (support async handlers that block progression): **`onCompleting`** and **`onCurrentPageChanging`**. All others are synchronous `EventBase`.

---

## 8. Settings Object Reference

The global `settings` object (`packages/survey-core/src/settings.ts`) controls library-wide behavior.

### Design Mode

| Setting | Type | Default | Description |
|---|---|---|---|
| `settings.designMode.showEmptyDescriptions` | `boolean` | `true` | Show placeholder for empty descriptions |
| `settings.designMode.showEmptyTitles` | `boolean` | `true` | Show placeholder for empty titles |

### Localization

| Setting | Type | Default | Description |
|---|---|---|---|
| `settings.localization.useLocalTimeZone` | `boolean` | `true` | Use local timezone for dates |
| `settings.localization.storeDuplicatedTranslations` | `boolean` | `false` | Store translations identical to default |
| `settings.localization.defaultLocaleName` | `string` | `"default"` | Key name for default locale |

### Web/REST

| Setting | Type | Default | Description |
|---|---|---|---|
| `settings.web.encodeUrlParams` | `boolean` | `true` | URL-encode REST parameters |
| `settings.web.cacheLoadedChoices` | `boolean` | `true` | Cache loaded choices |
| `settings.web.disableQuestionWhileLoadingChoices` | `boolean` | `false` | Disable question during load |
| `settings.web.onBeforeRequestChoices` | `function` | — | Hook before REST request |

### Triggers

| Setting | Type | Default | Description |
|---|---|---|---|
| `settings.triggers.changeNavigationButtonsOnComplete` | `boolean` | `true` | Update nav buttons after trigger completion |
| `settings.triggers.executeCompleteOnValueChanged` | `boolean` | `false` | Run complete trigger on every value change |
| `settings.triggers.executeSkipOnValueChanged` | `boolean` | `true` | Run skip trigger on value change |

### Serialization

| Setting | Type | Default | Description |
|---|---|---|---|
| `settings.serialization.itemValueSerializeAsObject` | `boolean` | `false` | Always serialize ItemValue as objects |
| `settings.serialization.itemValueSerializeDisplayText` | `boolean` | `false` | Include display text in serialization |
| `settings.serialization.localizableStringSerializeAsObject` | `boolean` | `false` | Serialize localizable strings as objects |

### Lazy Rendering

| Setting | Type | Default | Description |
|---|---|---|---|
| `settings.lazyRender.enabled` | `boolean` | `false` | Enable lazy rendering |
| `settings.lazyRender.firstBatchSize` | `number` | — | Number of elements in first render batch |

### Matrix Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| `settings.matrix.defaultCellType` | `string` | `"dropdown"` | Default cell question type |
| `settings.matrix.maxRowCount` | `number` | `1000` | Maximum rows in dynamic matrix |
| `settings.matrix.totalsSuffix` | `string` | `"-total"` | Suffix for totals row name |
| `settings.matrix.columnWidthsByType` | `object` | — | Default widths per cell type |
| `settings.matrix.rateSize` | `string` | `"small"` | Rating size in matrix cells |

### Panel Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| `settings.panel.maxPanelCount` | `number` | `100` | Maximum panels in dynamic panel |
| `settings.panel.maxPanelCountInCondition` | `number` | — | Max panels during condition evaluation |

### Read-Only Mode

| Setting | Type | Default | Description |
|---|---|---|---|
| `settings.readOnly.commentRenderMode` | `string` | `"textarea"` | How comments render in read-only |
| `settings.readOnly.textRenderMode` | `string` | `"input"` | How text renders in read-only |
| `settings.readOnly.enableValidation` | `boolean` | `false` | Enable validation in read-only mode |

### Numbering

| Setting | Type | Default | Description |
|---|---|---|---|
| `settings.numbering.includeQuestionsWithHiddenNumber` | `boolean` | `false` | Include hidden-number questions in count |
| `settings.numbering.includeQuestionsWithHiddenTitle` | `boolean` | `false` | Include hidden-title questions in count |

### Comparator

| Setting | Type | Default | Description |
|---|---|---|---|
| `settings.comparator.trimStrings` | `boolean` | `true` | Trim strings before comparison |
| `settings.comparator.caseSensitive` | `boolean` | `false` | Case-sensitive comparison |
| `settings.comparator.normalizeTextCallback` | `function` | — | Custom text normalization |

### Standalone Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| `settings.commentSuffix` | `string` | `"-Comment"` | Suffix for comment field data key |
| `settings.enterKeyAction` | `"default"` \| `"moveToNextEditor"` \| `"loseFocus"` | `"default"` | Enter key behavior |
| `settings.autoAdvanceDelay` | `number` | `300` | Delay (ms) before auto-advance |
| `settings.maxConditionRunCountOnValueChanged` | `number` | `10` | Guard against infinite loops |
| `settings.animationEnabled` | `boolean` | `true` | Enable UI animations |
| `settings.minWidth` | `string` | `"300px"` | Minimum survey width |
| `settings.maxWidth` | `string` | `"100%"` | Maximum survey width |
| `settings.confirmActionFunc` | `function` | — | Custom sync confirmation dialog |
| `settings.confirmActionAsync` | `function` | — | Custom async confirmation dialog |
| `settings.storeUtcDates` | `boolean` | `false` | Store dates as UTC |
| `settings.ratingMaximumRateValueCount` | `number` | `20` | Maximum rate values in rating |
| `settings.specialChoicesOrder` | `string[]` | — | Order of special choices (None, Other, etc.) |
| `settings.noneItemValue` | `string` | `"none"` | Value for "None" choice item |
| `settings.notifications.lifetime` | `number` | `2000` | Duration (ms) for toast notifications |

### Mask Settings

| Setting | Type | Default | Description |
|---|---|---|---|
| `settings.maskSettings.patternPlaceholderChar` | `string` | `"_"` | Placeholder character in pattern masks |
| `settings.maskSettings.patternEscapeChar` | `string` | `"\\"` | Escape character in patterns |
| `settings.maskSettings.patternDefinitions` | `object` | `{ "9": /[0-9]/, "a": /[a-zA-Z]/, "#": /[a-zA-Z0-9]/ }` | Pattern character definitions |

### Title Tags

| Setting | Type | Default | Description |
|---|---|---|---|
| `settings.titleTags.survey` | `string` | `"div"` | HTML tag for survey title |
| `settings.titleTags.page` | `string` | `"div"` | HTML tag for page title |
| `settings.titleTags.panel` | `string` | `"div"` | HTML tag for panel title |
| `settings.titleTags.question` | `string` | `"div"` | HTML tag for question title |

---

## 9. Key SurveyModel Properties

### Display & Mode

| Property | Type | Default | Description |
|---|---|---|---|
| `title` | `string` (localizable) | `""` | Survey title |
| `description` | `string` (localizable) | `""` | Survey description |
| `logo` | `string` | `""` | Logo image URL |
| `logoPosition` | `"left"` \| `"right"` \| `"top"` \| `"bottom"` | `"left"` | Logo position |
| `mode` | `"edit"` \| `"display"` | `"edit"` | Survey mode (edit = interactive, display = read-only) |
| `locale` | `string` | `""` | Active locale |
| `questionTitleLocation` | `"top"` \| `"bottom"` \| `"left"` | `"top"` | Default title position |
| `questionDescriptionLocation` | `"underTitle"` \| `"underInput"` | `"underTitle"` | Default description position |
| `questionsOnPageMode` | `"standard"` \| `"singlePage"` \| `"questionPerPage"` | `"standard"` | Page layout mode |
| `showQuestionNumbers` | `"on"` \| `"off"` \| `"onPage"` | `"on"` | Question numbering |
| `questionStartIndex` | `string` | `""` | Custom start index (e.g., `"A"`, `"1."`) |
| `requiredText` | `string` | `"*"` | Required indicator text |

### Completion

| Property | Type | Default | Description |
|---|---|---|---|
| `completedHtml` | `string` (localizable) | `""` | HTML shown after completion |
| `completedBeforeHtml` | `string` (localizable) | `""` | HTML shown if already completed |
| `completedHtmlOnCondition` | `HtmlConditionItem[]` | `[]` | Conditional "thank you" pages |
| `navigateToUrl` | `string` | `""` | URL to redirect after completion |
| `navigateToUrlOnCondition` | `UrlConditionItem[]` | `[]` | Conditional redirect URLs |
| `showCompletedPage` | `boolean` | `true` | Show completion page |

### Timer

| Property | Type | Default | Description |
|---|---|---|---|
| `showTimerPanel` | `"none"` \| `"top"` \| `"bottom"` | `"none"` | Timer panel position |
| `showTimerPanelMode` | `"all"` \| `"page"` \| `"survey"` | `"all"` | Timer scope |
| `maxTimeToFinish` | `number` | `0` | Max seconds for entire survey (0 = no limit) |
| `maxTimeToFinishPage` | `number` | `0` | Max seconds per page |

### Logic

| Property | Type | Default | Description |
|---|---|---|---|
| `triggers` | `SurveyTrigger[]` | `[]` | Survey-level triggers |
| `calculatedValues` | `CalculatedValue[]` | `[]` | Computed variables |

---

## Related Documentation

| Document | Description |
|---|---|
| [02-ARCHITECTURE-AND-CORE-CONCEPTS.md](02-ARCHITECTURE-AND-CORE-CONCEPTS.md) | Class hierarchy, event system classes |
| [03-QUESTION-TYPES-REFERENCE.md](03-QUESTION-TYPES-REFERENCE.md) | All question types and their properties |
| [05-EXPRESSION-AND-CONDITION-SYSTEM.md](05-EXPRESSION-AND-CONDITION-SYSTEM.md) | Expression language for conditions, triggers, calculated values |
| [06-LOCALIZATION-AND-THEMING.md](06-LOCALIZATION-AND-THEMING.md) | Localization system, themes, CSS customization |
