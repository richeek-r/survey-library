# SurveyJS Question Types Reference

> **Audience:** AI agents and developers building surveys with SurveyJS.
> **Scope:** Complete reference for all 25 question types, their properties, inheritance hierarchy, and JSON configuration.

---

## Table of Contents

- [1. Question Type Summary Table](#1-question-type-summary-table)
- [2. Serializer Hierarchy (Property Inheritance)](#2-serializer-hierarchy-property-inheritance)
- [3. Properties Common to All Questions](#3-properties-common-to-all-questions)
- [4. Intermediate Base Properties](#4-intermediate-base-properties)
- [5. Per-Question-Type Properties](#5-per-question-type-properties)
- [6. JSON Examples](#6-json-examples)

---

## 1. Question Type Summary Table

| # | JSON `"type"` | Class Name | Source File | Serializer Parent | Factory Registered |
|---|---|---|---|---|---|
| 1 | `"text"` | `QuestionTextModel` | `question_text.ts` | `textbase` | Yes |
| 2 | `"comment"` | `QuestionCommentModel` | `question_comment.ts` | `textbase` | Yes |
| 3 | `"dropdown"` | `QuestionDropdownModel` | `question_dropdown.ts` | `selectbase` | Yes |
| 4 | `"checkbox"` | `QuestionCheckboxModel` | `question_checkbox.ts` | `checkboxbase` | Yes |
| 5 | `"radiogroup"` | `QuestionRadiogroupModel` | `question_radiogroup.ts` | `checkboxbase` | Yes |
| 6 | `"tagbox"` | `QuestionTagboxModel` | `question_tagbox.ts` | `checkbox` | Yes |
| 7 | `"ranking"` | `QuestionRankingModel` | `question_ranking.ts` | `checkbox` | Yes |
| 8 | `"imagepicker"` | `QuestionImagePickerModel` | `question_imagepicker.ts` | `checkboxbase` | Yes |
| 9 | `"boolean"` | `QuestionBooleanModel` | `question_boolean.ts` | `question` | Yes |
| 10 | `"matrix"` | `QuestionMatrixModel` | `question_matrix.ts` | `matrixbase` | Yes |
| 11 | `"matrixdropdown"` | `QuestionMatrixDropdownModel` | `question_matrixdropdown.ts` | `matrixdropdownbase` | Yes |
| 12 | `"matrixdynamic"` | `QuestionMatrixDynamicModel` | `question_matrixdynamic.ts` | `matrixdropdownbase` | Yes |
| 13 | `"rating"` | `QuestionRatingModel` | `question_rating.ts` | `question` | Yes |
| 14 | `"expression"` | `QuestionExpressionModel` | `question_expression.ts` | `question` | Yes |
| 15 | `"file"` | `QuestionFileModel` | `question_file.ts` | `question` | Yes |
| 16 | `"signaturepad"` | `QuestionSignaturePadModel` | `question_signaturepad.ts` | `question` | Yes |
| 17 | `"html"` | `QuestionHtmlModel` | `question_html.ts` | `nonvalue` | Yes |
| 18 | `"image"` | `QuestionImageModel` | `question_image.ts` | `nonvalue` | Yes |
| 19 | `"multipletext"` | `QuestionMultipleTextModel` | `question_multipletext.ts` | `question` | Yes |
| 20 | `"paneldynamic"` | `QuestionPanelDynamicModel` | `question_paneldynamic.ts` | `question` | Yes |
| 21 | `"slider"` | `QuestionSliderModel` | `question_slider.ts` | `question` | Yes |
| 22 | `"buttongroup"` | `QuestionButtonGroupModel` | `question_buttongroup.ts` | `checkboxbase` | No (experimental) |
| 23 | `"empty"` | `QuestionEmptyModel` | `question_empty.ts` | `question` | No |
| 24 | *(dynamic)* | `QuestionCustomModel` | `question_custom.ts` | `question` | Via ComponentCollection |
| 25 | *(dynamic)* | `QuestionCompositeModel` | `question_custom.ts` | `question` | Via ComponentCollection |

All source files are in `packages/survey-core/src/`.

---

## 2. Serializer Hierarchy (Property Inheritance)

Properties are inherited down each branch. A `"checkbox"` question inherits properties from `"checkboxbase"` → `"selectbase"` → `"question"`.

```
"question"                        ← common properties for ALL questions
 │
 ├── "nonvalue"                   ← display-only (hides most question properties)
 │    ├── "html"
 │    └── "image"
 │
 ├── "textbase"                   ← text input base
 │    ├── "text"
 │    └── "comment"
 │
 ├── "selectbase"                 ← choice-based questions base
 │    ├── "dropdown"
 │    └── "checkboxbase"          ← multi-choice base (adds colCount)
 │         ├── "checkbox"
 │         │    ├── "ranking"
 │         │    └── "tagbox"
 │         ├── "radiogroup"
 │         ├── "imagepicker"
 │         └── "buttongroup"
 │
 ├── "matrixbase"                 ← matrix questions base
 │    ├── "matrix"
 │    └── "matrixdropdownbase"    ← multi-column matrix base
 │         ├── "matrixdropdown"
 │         └── "matrixdynamic"
 │
 ├── "boolean"
 ├── "rating"
 ├── "expression"
 ├── "file"
 ├── "signaturepad"
 ├── "multipletext"
 ├── "paneldynamic"
 ├── "slider"
 ├── "empty"
 └── (custom types via ComponentCollection)
```

---

## 3. Properties Common to All Questions

These properties are defined on the `"question"` serializer type. Every question type inherits them.

### Identity & Data

| Property | Type | Default | Description |
|---|---|---|---|
| `name` | `string` | (required) | Unique question identifier. Used as the key in survey data. |
| `valueName` | `string` | `""` | Alternative key name for data storage. If set, `valueName` is used instead of `name`. |
| `title` | `string` (localizable) | `""` | Display title. If empty, `name` is shown. |
| `description` | `string` (localizable) | `""` | Description text displayed below the title. |
| `defaultValue` | `any` | — | Default value set when survey starts. |
| `defaultValueExpression` | `string` | `""` | Expression to compute the default value dynamically. |
| `correctAnswer` | `any` | — | Correct answer for quiz mode. |

### Visibility & State

| Property | Type | Default | Description |
|---|---|---|---|
| `visible` | `boolean` | `true` | Whether the question is visible. |
| `visibleIf` | `string` | `""` | Expression that controls visibility. Evaluated as boolean. |
| `readOnly` | `boolean` | `false` | Whether the question is read-only. |
| `enableIf` | `string` | `""` | Expression that controls the enabled state. |
| `state` | `"default"` \| `"collapsed"` \| `"expanded"` | `"default"` | Collapse/expand state. |

### Validation

| Property | Type | Default | Description |
|---|---|---|---|
| `isRequired` | `boolean` | `false` | Whether an answer is required. |
| `requiredIf` | `string` | `""` | Expression that conditionally makes the question required. |
| `requiredErrorText` | `string` (localizable) | `""` | Custom error text when required validation fails. |
| `validators` | `SurveyValidator[]` | `[]` | Array of validator objects. |
| `errorLocation` | `"default"` \| `"top"` \| `"bottom"` | `"default"` | Where error messages appear. |

### Layout

| Property | Type | Default | Description |
|---|---|---|---|
| `startWithNewLine` | `boolean` | `true` | Whether to start on a new line. |
| `width` | `string` | `""` | CSS width (e.g., `"50%"`, `"300px"`). |
| `minWidth` | `string` | `""` | Minimum CSS width. |
| `maxWidth` | `string` | `""` | Maximum CSS width. |
| `colSpan` | `number` | — | Number of grid columns to span. |
| `indent` | `number` (0-3) | `0` | Left indentation level. |

### Title & Numbering

| Property | Type | Default | Description |
|---|---|---|---|
| `titleLocation` | `"default"` \| `"top"` \| `"bottom"` \| `"left"` \| `"hidden"` | `"default"` | Title position relative to input. |
| `descriptionLocation` | `"default"` \| `"underInput"` \| `"underTitle"` | `"default"` | Description position. |
| `showNumber` | `boolean` | `true` | Whether to show the question number. |
| `page` | `string` | `""` | Page name to assign the question to. |

### Comment Area

| Property | Type | Default | Description |
|---|---|---|---|
| `showCommentArea` | `boolean` | `false` | Show an additional comment text area. |
| `commentText` | `string` (localizable) | `""` | Label for the comment area. |
| `commentPlaceholder` | `string` (localizable) | `""` | Placeholder for the comment area. |

### Value Behavior

| Property | Type | Default | Description |
|---|---|---|---|
| `clearIfInvisible` | `"default"` \| `"none"` \| `"onComplete"` \| `"onHidden"` \| `"onHiddenContainer"` | `"default"` | When to clear value if question becomes invisible. |
| `resetValueIf` | `string` | `""` | Condition expression to reset value. |
| `setValueIf` | `string` | `""` | Condition expression to set value. |
| `setValueExpression` | `string` | `""` | Expression to compute the value when `setValueIf` is true. |
| `useDisplayValuesInDynamicTexts` | `boolean` | `true` | Use display values in text piping. |

### Miscellaneous

| Property | Type | Default | Description |
|---|---|---|---|
| `renderAs` | `string` | `"default"` | Custom rendering mode (used with RendererFactory). |
| `bindings` | `object` | `{}` | Data bindings to other questions. |

---

## 4. Intermediate Base Properties

### `"textbase"` (inherited by `"text"`, `"comment"`)

| Property | Type | Default | Description |
|---|---|---|---|
| `placeholder` | `string` (localizable) | `""` | Placeholder text. |
| `maxLength` | `number` | `-1` | Maximum character count (-1 = unlimited). |
| `textUpdateMode` | `"default"` \| `"onBlur"` \| `"onTyping"` | `"default"` | When to update the value. |
| `autoGrow` | `boolean` | — | Auto-expand textarea height. |
| `allowResize` | `boolean` | — | Allow manual resize. |

### `"selectbase"` (inherited by dropdown, all checkbox-based types)

| Property | Type | Default | Description |
|---|---|---|---|
| `choices` | `ItemValue[]` | `[]` | Static choice items. Each item has `value` (required) and `text` (optional). |
| `choicesFromQuestion` | `string` | `""` | Name of another question to copy choices from. |
| `choicesFromQuestionMode` | `"all"` \| `"selected"` \| `"unselected"` | `"all"` | Which choices to use from the source question. |
| `choiceValuesFromQuestion` | `string` | `""` | Question name providing choice values. |
| `choiceTextsFromQuestion` | `string` | `""` | Question name providing choice texts. |
| `choicesOrder` | `"none"` \| `"asc"` \| `"desc"` \| `"random"` | `"none"` | Sort order for choices. |
| `choicesByUrl` | `ChoicesRestful` | — | Configuration for loading choices from a REST endpoint. |
| `hideIfChoicesEmpty` | `boolean` | `false` | Hide question when no choices are available. |
| `choicesVisibleIf` | `string` | `""` | Expression to filter which choices are visible. |
| `choicesEnableIf` | `string` | `""` | Expression to filter which choices are enabled. |
| `showOtherItem` | `boolean` | `false` | Show "Other" choice with text input. |
| `showNoneItem` | `boolean` | `false` | Show "None" choice. |
| `showRefuseItem` | `boolean` | `false` | Show "Refuse to answer" choice. |
| `showDontKnowItem` | `boolean` | `false` | Show "Don't know" choice. |
| `otherText` | `string` (localizable) | `""` | Custom text for "Other" item. |
| `otherPlaceholder` | `string` (localizable) | `""` | Placeholder for "Other" text input. |
| `otherErrorText` | `string` (localizable) | `""` | Error text when "Other" is selected but text is empty. |
| `noneText` | `string` (localizable) | `""` | Custom text for "None" item. |
| `refuseText` | `string` (localizable) | `""` | Custom text for "Refuse" item. |
| `dontKnowText` | `string` (localizable) | `""` | Custom text for "Don't know" item. |
| `separateSpecialChoices` | `boolean` | `false` | Visually separate special choices (None, Other, etc.) |
| `storeOthersAsComment` | `"default"` \| `true` \| `false` | `"default"` | Whether "Other" text is stored as a comment. |

### `"checkboxbase"` (inherited by checkbox, radiogroup, imagepicker, buttongroup)

| Property | Type | Default | Description |
|---|---|---|---|
| `colCount` | `number` (0-5) | `1` | Number of columns for layout. 0 = all in one row. |

### `"matrixbase"` (inherited by matrix, matrixdropdown, matrixdynamic)

| Property | Type | Default | Description |
|---|---|---|---|
| `columnsVisibleIf` | `string` | `""` | Expression to filter visible columns. |
| `rowsVisibleIf` | `string` | `""` | Expression to filter visible rows. |
| `columnMinWidth` | `string` | `""` | Minimum width for columns. |
| `showHeader` | `boolean` | `true` | Show column header row. |
| `verticalAlign` | `"top"` \| `"middle"` | `"middle"` | Vertical alignment of cell content. |
| `alternateRows` | `boolean` | `false` | Alternate row styling. |
| `displayMode` | `"auto"` \| `"table"` \| `"list"` | `"auto"` | Display mode on narrow screens. |

### `"matrixdropdownbase"` (inherited by matrixdropdown, matrixdynamic)

| Property | Type | Default | Description |
|---|---|---|---|
| `columns` | `MatrixDropdownColumn[]` | `[]` | Column definitions with cell types. |
| `cellType` | `string` | `"dropdown"` | Default cell question type. |
| `columnColCount` | `number` | `0` | Columns per row for choice-type cells. |
| `columnMinWidth` | `string` | `""` | Min width for columns. |
| `transposeData` | `boolean` | `false` | Transpose rows/columns. |
| `detailElements` | `IElement[]` | `[]` | Elements showing in expanded row detail. |
| `detailPanelMode` | `"none"` \| `"underRow"` \| `"underRowSingle"` | `"none"` | Detail panel display mode. |
| `cellErrorLocation` | `"default"` \| `"top"` \| `"bottom"` | `"default"` | Cell error position. |
| `detailErrorLocation` | `"default"` \| `"top"` \| `"bottom"` | `"default"` | Detail panel error position. |
| `horizontalScroll` | `boolean` | `false` | Enable horizontal scrolling. |
| `choices` | `ItemValue[]` | `[]` | Shared choices for all columns. |
| `placeholder` | `string` (localizable) | `""` | Shared placeholder text for cells. |
| `keyDuplicationError` | `string` (localizable) | `""` | Error for duplicate key column values. |
| `allowAdaptiveActions` | `boolean` | — | Enable adaptive actions on narrow screens. |

### `"nonvalue"` (inherited by html, image)

Hides most `"question"` properties: `title`, `description`, `valueName`, `enableIf`, `defaultValue`, `correctAnswer`, `isRequired`, `requiredErrorText`, `readOnly`, `validators`, `titleLocation`, `showCommentArea`, etc. These questions don't store values.

---

## 5. Per-Question-Type Properties

### `"text"` — Single-Line Text Input

| Property | Type | Default | Description |
|---|---|---|---|
| `inputType` | `string` | `"text"` | HTML input type. Choices: `"text"`, `"number"`, `"password"`, `"email"`, `"url"`, `"tel"`, `"color"`, `"date"`, `"datetime-local"`, `"month"`, `"week"`, `"time"`, `"range"` |
| `inputSize` | `number` | — | HTML input size attribute. |
| `textUpdateMode` | `"default"` \| `"onBlur"` \| `"onTyping"` | `"default"` | When the value updates. |
| `autocomplete` | `string` | `""` | HTML autocomplete attribute. |
| `min` | `string` | `""` | Minimum value (for date/number types). |
| `max` | `string` | `""` | Maximum value. |
| `minValueExpression` | `string` | `""` | Expression for dynamic minimum. |
| `maxValueExpression` | `string` | `""` | Expression for dynamic maximum. |
| `minErrorText` | `string` (localizable) | `""` | Error text for minimum violation. |
| `maxErrorText` | `string` (localizable) | `""` | Error text for maximum violation. |
| `inputTextAlignment` | `"auto"` \| `"left"` \| `"right"` | `"auto"` | Text alignment. |
| `maskType` | `"none"` \| `"pattern"` \| `"numeric"` \| `"datetime"` \| `"currency"` | `"none"` | Input mask type. |
| `maskSettings` | `InputMask*` | — | Mask configuration object (depends on `maskType`). |
| `step` | `string` | `""` | Step increment for number/range inputs. |
| `maxLength` | `number` | `-1` | Maximum character count. |
| `placeholder` | `string` (localizable) | `""` | Placeholder text. |
| `dataList` | `string[]` | `[]` | Datalist suggestions. |

### `"comment"` — Multi-Line Text Area

| Property | Type | Default | Description |
|---|---|---|---|
| `maxLength` | `number` | `-1` | Maximum character count. |
| `rows` | `number` | `4` | Number of visible rows. |
| `cols` | `number` | `50` | Number of visible columns. |
| `placeholder` | `string` (localizable) | `""` | Placeholder text. |
| `textUpdateMode` | `"default"` \| `"onBlur"` \| `"onTyping"` | `"default"` | When value updates. |
| `autoGrow` | `boolean` | `false` | Auto-expand height with content. |
| `allowResize` | `boolean` | `true` | Allow manual resizing. |
| `acceptCarriageReturn` | `boolean` | `true` | Allow Enter key (newlines). |

### `"dropdown"` — Single-Select Dropdown

Inherits all `"selectbase"` properties plus:

| Property | Type | Default | Description |
|---|---|---|---|
| `placeholder` | `string` (localizable) | `""` | Placeholder text when nothing selected. |
| `allowClear` | `boolean` | `true` | Show clear button to remove selection. |
| `choicesMin` | `number` | `0` | Auto-generated numeric choices start. |
| `choicesMax` | `number` | `0` | Auto-generated numeric choices end. |
| `choicesStep` | `number` | `1` | Step for auto-generated choices. |
| `autocomplete` | `string` | `""` | HTML autocomplete attribute. |
| `textWrapEnabled` | `boolean` | `true` | Wrap long choice text. |
| `searchEnabled` | `boolean` | `true` | Enable search/filter in dropdown. |
| `allowCustomChoices` | `boolean` | `false` | Allow typing custom values. |
| `searchMode` | `"contains"` \| `"startsWith"` | `"contains"` | Search matching mode. |
| `choicesLazyLoadEnabled` | `boolean` | `false` | Enable lazy loading of choices. |
| `choicesLazyLoadPageSize` | `number` | `25` | Page size for lazy loading. |
| `inputFieldComponent` | `string` | `""` | Custom component for input field. |
| `itemComponent` | `string` | `""` | Custom component for choice items. |

### `"checkbox"` — Multi-Select Checkboxes

Inherits `"checkboxbase"` → `"selectbase"` properties plus:

| Property | Type | Default | Description |
|---|---|---|---|
| `showSelectAllItem` | `boolean` | `false` | Show "Select All" checkbox. |
| `separateSpecialChoices` | `boolean` | `false` | Visually separate special items. |
| `maxSelectedChoices` | `number` | `0` | Maximum selectable items (0 = unlimited). |
| `minSelectedChoices` | `number` | `0` | Minimum required selections. |
| `selectAllText` | `string` (localizable) | `""` | Text for "Select All" item. |
| `valuePropertyName` | `string` | `""` | Property name to use as value from choice objects. |
| `itemComponent` | `string` | `""` | Custom component for items. |

### `"radiogroup"` — Single-Select Radio Buttons

Inherits `"checkboxbase"` → `"selectbase"` properties plus:

| Property | Type | Default | Description |
|---|---|---|---|
| `allowClear` | `boolean` | `false` | Allow deselecting the current choice. |
| `separateSpecialChoices` | `boolean` | `false` | Visually separate special items. |
| `itemComponent` | `string` | `""` | Custom component for items. |

### `"tagbox"` — Multi-Select Dropdown (Tag Input)

Inherits from `"checkbox"` plus:

| Property | Type | Default | Description |
|---|---|---|---|
| `placeholder` | `string` (localizable) | `""` | Placeholder text. |
| `allowClear` | `boolean` | `true` | Show clear button. |
| `searchEnabled` | `boolean` | `true` | Enable search. |
| `allowCustomChoices` | `boolean` | `false` | Allow typing custom values. |
| `textWrapEnabled` | `boolean` | `true` | Wrap long text in tags. |
| `choicesLazyLoadEnabled` | `boolean` | `false` | Lazy load choices. |
| `choicesLazyLoadPageSize` | `number` | `25` | Page size for lazy loading. |
| `hideSelectedItems` | `boolean` | `false` | Hide already selected items from dropdown. |
| `closeOnSelect` | `boolean` | — | Close dropdown after selection. |
| `searchMode` | `"contains"` \| `"startsWith"` | `"contains"` | Search matching mode. |
| `itemComponent` | `string` | `""` | Custom component for items. |

### `"ranking"` — Drag-to-Rank

Inherits from `"checkbox"` but hides many inherited properties (`showOtherItem`, `showNoneItem`, `showSelectAllItem`, `colCount`, etc.). Unique properties:

| Property | Type | Default | Description |
|---|---|---|---|
| `selectToRankEnabled` | `boolean` | `false` | Two-area mode: unranked → ranked. |
| `selectToRankSwapAreas` | `boolean` | `false` | Swap ranked/unranked area positions. |
| `selectToRankAreasLayout` | `"horizontal"` \| `"vertical"` | `"horizontal"` | Layout of the two areas. |
| `selectToRankEmptyRankedAreaText` | `string` (localizable) | `""` | Placeholder text for empty ranked area. |
| `selectToRankEmptyUnrankedAreaText` | `string` (localizable) | `""` | Placeholder text for empty unranked area. |
| `maxSelectedChoices` | `number` | `0` | Max items to rank. |
| `minSelectedChoices` | `number` | `0` | Min items to rank. |
| `itemComponent` | `string` | `""` | Custom component for items. |

### `"imagepicker"` — Visual Image Selection

Inherits `"checkboxbase"` → `"selectbase"` plus:

| Property | Type | Default | Description |
|---|---|---|---|
| `contentMode` | `"image"` \| `"video"` | `"image"` | Content type. |
| `imageFit` | `"contain"` \| `"cover"` \| `"fill"` \| `"none"` | `"contain"` | Image fitting mode. |
| `imageHeight` | `number` | — | Image height in pixels. |
| `imageWidth` | `number` | — | Image width in pixels. |
| `minImageWidth` | `string` | `""` | Minimum image width. |
| `minImageHeight` | `string` | `""` | Minimum image height. |
| `maxImageWidth` | `string` | `""` | Maximum image width. |
| `maxImageHeight` | `string` | `""` | Maximum image height. |
| `showLabel` | `boolean` | `false` | Show text labels on images. |
| `colCount` | `number` | `0` | Columns layout. |
| `multiSelect` | `boolean` | `false` | Allow multiple selection. |

### `"boolean"` — Yes/No Toggle

| Property | Type | Default | Description |
|---|---|---|---|
| `labelTrue` | `string` (localizable) | `""` | Label for the "true" option. |
| `labelFalse` | `string` (localizable) | `""` | Label for the "false" option. |
| `valueTrue` | `any` | `true` | Value stored when true. |
| `valueFalse` | `any` | `false` | Value stored when false. |
| `swapOrder` | `boolean` | `false` | Swap true/false display order. |
| `renderAs` | `string` | `"default"` | Custom rendering mode. |

### `"matrix"` — Single-Row Matrix (Radio per Row)

Inherits `"matrixbase"` plus:

| Property | Type | Default | Description |
|---|---|---|---|
| `columns` | `ItemValue[]` | `[]` | Column definitions (answer options). |
| `rows` | `ItemValue[]` | `[]` | Row definitions (questions). |
| `cells` | `object` | `{}` | Custom cell text overrides. |
| `rowOrder` | `"initial"` \| `"random"` | `"initial"` | Row display order. |
| `eachRowRequired` | `boolean` | `false` | Require answer for each row. |
| `eachRowUnique` | `boolean` | `false` | Each row must have unique answer. |
| `hideIfRowsEmpty` | `boolean` | `false` | Hide if no rows. |
| `cellComponent` | `string` | `""` | Custom cell component. |
| `cellType` | `"radio"` \| `"checkbox"` | `"radio"` | Cell input type. |
| `rowTitleWidth` | `string` | `""` | Width for the row title column. |

### `"matrixdropdown"` — Multi-Column Matrix (Fixed Rows)

Inherits `"matrixdropdownbase"` plus:

| Property | Type | Default | Description |
|---|---|---|---|
| `rows` | `ItemValue[]` | `[]` | Row definitions. |
| `rowsVisibleIf` | `string` | `""` | Expression to filter visible rows. |
| `rowTitleWidth` | `string` | `""` | Width for row title column. |
| `totalText` | `string` (localizable) | `""` | Text for totals row. |
| `hideIfRowsEmpty` | `boolean` | `false` | Hide when no rows. |

### `"matrixdynamic"` — Dynamic-Row Matrix (Add/Remove Rows)

Inherits `"matrixdropdownbase"` plus:

| Property | Type | Default | Description |
|---|---|---|---|
| `allowAddRows` | `boolean` | `true` | Allow adding rows. |
| `allowRemoveRows` | `boolean` | `true` | Allow removing rows. |
| `rowCount` | `number` | `2` | Initial row count. |
| `minRowCount` | `number` | `0` | Minimum rows. |
| `maxRowCount` | `number` | `1000` | Maximum rows. |
| `keyName` | `string` | `""` | Column name for unique key. |
| `defaultRowValue` | `any` | — | Default values for new rows. |
| `copyDefaultValueFromLastEntry` | `boolean` | `false` | Copy values from previous row for new row. |
| `confirmDelete` | `boolean` | `false` | Show confirmation before deleting rows. |
| `confirmDeleteText` | `string` (localizable) | `""` | Confirmation dialog text. |
| `addRowButtonLocation` | `"default"` \| `"top"` \| `"bottom"` \| `"topBottom"` | `"default"` | Add row button position. |
| `addRowText` | `string` (localizable) | `""` | Custom "Add Row" button text. |
| `removeRowText` | `string` (localizable) | `""` | Custom "Remove Row" button text. |
| `hideColumnsIfEmpty` | `boolean` | `false` | Hide columns when empty. |
| `noRowsText` | `string` (localizable) | `""` | Text shown when no rows exist. |
| `detailPanelShowOnAdding` | `boolean` | `false` | Auto-expand detail panel on new row. |
| `allowRowReorder` | `boolean` | `false` | Allow drag to reorder rows. |

### `"rating"` — Star/Smiley/Label Rating

| Property | Type | Default | Description |
|---|---|---|---|
| `rateType` | `"labels"` \| `"stars"` \| `"smileys"` | `"labels"` | Rating visualization type. |
| `scaleColorMode` | `"monochrome"` \| `"colored"` | `"monochrome"` | Color variation across scale. |
| `rateColorMode` | `"default"` \| `"scale"` | `"default"` | Color mode for selected rating. |
| `autoGenerate` | `boolean` | `true` | Auto-generate rate values from min/max/step. |
| `rateCount` | `number` | `5` | Number of rate items (when autoGenerate). |
| `rateValues` | `ItemValue[]` | `[]` | Custom rate values (overrides auto-generate). |
| `rateMin` | `number` | `1` | Minimum rate value. |
| `rateMax` | `number` | `5` | Maximum rate value. |
| `rateStep` | `number` | `1` | Step between rate values. |
| `minRateDescription` | `string` (localizable) | `""` | Label for minimum rate. |
| `maxRateDescription` | `string` (localizable) | `""` | Label for maximum rate. |
| `displayRateDescriptionsAsExtremeItems` | `boolean` | `false` | Display min/max descriptions as items. |
| `rateDescriptionLocation` | `"leftRight"` \| `"top"` \| `"bottom"` \| `"topBottom"` | `"leftRight"` | Where rate descriptions appear. |
| `displayMode` | `"auto"` \| `"buttons"` \| `"dropdown"` | `"auto"` | Display mode. |
| `itemComponent` | `string` | `""` | Custom item component. |

### `"expression"` — Computed Display Value

| Property | Type | Default | Description |
|---|---|---|---|
| `expression` | `string` | `""` | The expression to evaluate. |
| `format` | `string` (localizable) | `""` | Display format (e.g., `"{0} items"`). |
| `displayStyle` | `"none"` \| `"decimal"` \| `"currency"` \| `"percent"` \| `"date"` | `"none"` | Number formatting style. |
| `currency` | `string` | `"USD"` | Currency code (when `displayStyle: "currency"`). |
| `maximumFractionDigits` | `number` | `-1` | Max decimal places. |
| `minimumFractionDigits` | `number` | `-1` | Min decimal places. |
| `useGrouping` | `boolean` | `true` | Use grouping separators (e.g., thousands). |
| `precision` | `number` | `-1` | Decimal precision for calculation. |

**Note:** Expression questions hide: `enableIf`, `isRequired`, `readOnly`, `defaultValue`, `correctAnswer`, `requiredErrorText`, `validators`.

### `"file"` — File Upload

| Property | Type | Default | Description |
|---|---|---|---|
| `showPreview` | `boolean` | `true` | Show file preview. |
| `allowMultiple` | `boolean` | `false` | Allow multiple files. |
| `allowImagesPreview` | `boolean` | `true` | Show image thumbnails. |
| `imageHeight` | `string` | `""` | Preview image height. |
| `imageWidth` | `string` | `""` | Preview image width. |
| `acceptedCategories` | `string[]` | `[]` | Allowed file categories. |
| `acceptedTypes` | `string` | `""` | Allowed MIME types / extensions. |
| `storeDataAsText` | `boolean` | `true` | Store as Base64 data URI. |
| `waitForUpload` | `boolean` | `false` | Block survey progress until upload completes. |
| `maxSize` | `number` | `0` | Maximum file size in bytes (0 = unlimited). |
| `maxFiles` | `number` | `1000` | Maximum number of files. |
| `needConfirmRemoveFile` | `boolean` | `false` | Show confirmation before deleting. |
| `sourceType` | `"file"` \| `"camera"` \| `"file-camera"` | `"file"` | Input source. |
| `fileOrPhotoPlaceholder` | `string` (localizable) | `""` | Placeholder for file-camera mode. |
| `photoPlaceholder` | `string` (localizable) | `""` | Placeholder for camera mode. |
| `filePlaceholder` | `string` (localizable) | `""` | Placeholder for file mode. |
| `allowCameraAccess` | `boolean` | — | Enable camera access. |

### `"signaturepad"` — Signature Drawing

| Property | Type | Default | Description |
|---|---|---|---|
| `signatureWidth` | `number` | `300` | Canvas width in pixels. |
| `signatureHeight` | `number` | `200` | Canvas height in pixels. |
| `signatureAutoScaleEnabled` | `boolean` | `true` | Auto-scale to container. |
| `penMinWidth` | `number` | `0.5` | Minimum pen stroke width. |
| `penMaxWidth` | `number` | `2.5` | Maximum pen stroke width. |
| `allowClear` | `boolean` | `true` | Show clear button. |
| `showPlaceholder` | `boolean` | `true` | Show placeholder text. |
| `placeholder` | `string` (localizable) | `""` | Placeholder text. |
| `placeholderReadOnly` | `string` (localizable) | `""` | Placeholder in read-only mode. |
| `backgroundImage` | `string` | `""` | Background image URL. |
| `penColor` | `string` | — | Pen/stroke color (runtime fallback: `"#1ab394"`). |
| `backgroundColor` | `string` | — | Background color (runtime fallback: `"#ffffff"`). |
| `dataFormat` | `"png"` \| `"jpeg"` \| `"svg"` | `"png"` | Image output format. |
| `storeDataAsText` | `boolean` | `true` | Store as Base64. |
| `waitForUpload` | `boolean` | `false` | Block until upload completes. |

### `"html"` — Static HTML Content

| Property | Type | Default | Description |
|---|---|---|---|
| `html` | `string` (localizable) | `""` | HTML content to display. Supports `{variable}` text piping. |

**Non-value question** — does not collect data. Most base question properties are hidden.

### `"image"` — Image/Video Display

| Property | Type | Default | Description |
|---|---|---|---|
| `imageLink` | `string` (localizable) | `""` | URL to image or video. |
| `altText` | `string` (localizable) | `""` | Alternative text for accessibility. |
| `contentMode` | `"auto"` \| `"image"` \| `"video"` \| `"youtube"` | `"auto"` | Content type. |
| `imageFit` | `"contain"` \| `"cover"` \| `"fill"` \| `"none"` | `"contain"` | Image fitting mode. |
| `imageHeight` | `string` | `"150"` | Image height. |
| `imageWidth` | `string` | `"200"` | Image width. |

**Non-value question** — does not collect data.

### `"multipletext"` — Multiple Text Inputs

| Property | Type | Default | Description |
|---|---|---|---|
| `items` | `MultipleTextItemModel[]` | `[]` | Array of text input definitions. |
| `inputSize` | `number` | — | HTML input size for all items. |
| `colCount` | `number` (1-5) | `1` | Number of columns. |
| `itemErrorLocation` | `"default"` \| `"top"` \| `"bottom"` | `"default"` | Error message position. |
| `itemTitleWidth` | `string` | `""` | Width for item title labels. |

**MultipleTextItemModel properties:** `name`, `title`, `isRequired`, `inputType`, `maxLength`, `placeholder`, `requiredErrorText`, `validators`, `defaultValue`, `size`

### `"paneldynamic"` — Dynamic Panel Array

| Property | Type | Default | Description |
|---|---|---|---|
| `templateElements` | `IElement[]` | `[]` | Questions/panels within each panel instance. |
| `templateTitle` | `string` (localizable) | `""` | Title template for panels (`{panelIndex}` supported). |
| `templateTabTitle` | `string` (localizable) | `""` | Tab title template (in tab mode). |
| `tabTitlePlaceholder` | `string` (localizable) | `""` | Tab title placeholder. |
| `templateDescription` | `string` (localizable) | `""` | Description template. |
| `noEntriesText` | `string` (localizable) | `""` | Text when no panels exist. |
| `allowAddPanel` | `boolean` | `true` | Allow adding panels. |
| `allowRemovePanel` | `boolean` | `true` | Allow removing panels. |
| `newPanelPosition` | `"next"` \| `"last"` | `"last"` | Where new panels are inserted. |
| `panelCount` | `number` | `0` | Initial panel count. |
| `minPanelCount` | `number` | `0` | Minimum panels. |
| `maxPanelCount` | `number` | `100` | Maximum panels. |
| `defaultPanelValue` | `any` | — | Default values for new panels. |
| `copyDefaultValueFromLastEntry` | `boolean` | `false` | Copy values from the last panel for new panel. |
| `panelsState` | `"default"` \| `"collapsed"` \| `"expanded"` \| `"firstExpanded"` | `"default"` | Initial collapse state. |
| `keyName` | `string` | `""` | Question name for unique key validation. |
| `keyDuplicationError` | `string` (localizable) | `""` | Error for duplicate key values. |
| `confirmDelete` | `boolean` | `false` | Show delete confirmation. |
| `confirmDeleteText` | `string` (localizable) | `""` | Confirmation text. |
| `addPanelText` | `string` (localizable) | `""` | Custom "Add panel" button text. |
| `removePanelText` | `string` (localizable) | `""` | Custom "Remove panel" button text. |
| `prevPanelText` | `string` (localizable) | `""` | Previous panel button text (carousel mode). |
| `nextPanelText` | `string` (localizable) | `""` | Next panel button text (carousel mode). |
| `showQuestionNumbers` | `"off"` \| `"onPanel"` \| `"onSurvey"` | `"off"` | Question numbering. |
| `questionStartIndex` | `string` | `""` | Starting index for numbering. |
| `displayMode` | `"list"` \| `"carousel"` \| `"tab"` | `"list"` | Panel display mode. |
| `showProgressBar` | `boolean` | `false` | Show progress bar (carousel/tab mode). |
| `progressBarLocation` | `"top"` \| `"bottom"` \| `"both"` | `"top"` | Progress bar position. |
| `tabAlign` | `"left"` \| `"center"` \| `"right"` | `"left"` | Tab alignment (tab mode). |
| `templateQuestionTitleLocation` | `"default"` \| `"top"` \| `"bottom"` \| `"left"` | `"default"` | Title position within panels. |
| `templateQuestionTitleWidth` | `string` | `""` | Title width within panels. |
| `templateErrorLocation` | `"default"` \| `"top"` \| `"bottom"` | `"default"` | Error position within panels. |
| `templateVisibleIf` | `string` | `""` | Visibility condition for panel template. |
| `removePanelButtonLocation` | `"bottom"` \| `"right"` | `"bottom"` | Remove button position. |

### `"slider"` — Numeric Slider

| Property | Type | Default | Description |
|---|---|---|---|
| `sliderType` | `"single"` \| `"range"` | `"single"` | Single value or range selection. |
| `min` | `number` | `0` | Minimum value. |
| `max` | `number` | `100` | Maximum value. |
| `step` | `number` | `1` | Step increment. |
| `minValueExpression` | `string` | `""` | Dynamic minimum expression. |
| `maxValueExpression` | `string` | `""` | Dynamic maximum expression. |
| `minRangeLength` | `number` | `0` | Minimum range length (range mode). |
| `maxRangeLength` | `number` | `0` | Maximum range length (range mode). |
| `customLabels` | `object[]` | `[]` | Custom label positions. |
| `showLabels` | `boolean` | `false` | Show value labels. |
| `tooltipVisibility` | `"always"` \| `"onHover"` \| `"never"` | `"onHover"` | Tooltip display mode. |
| `labelFormat` | `string` | `"{0}"` | Label format string. |
| `tooltipFormat` | `string` | `"{0}"` | Tooltip format string. |
| `allowDragRange` | `boolean` | `true` | Allow dragging the range (range mode). |
| `allowSwap` | `boolean` | `true` | Allow swapping range handles. |
| `labelCount` | `number` | `-1` | Number of auto-generated labels (-1 = auto-calculated). |
| `allowClear` | `boolean` | `false` | Allow clearing the value. |

### `"buttongroup"` — Button Selection (Experimental)

Inherits `"checkboxbase"` → `"selectbase"`. Currently **not registered** in QuestionFactory (experimental/internal).

| Property | Type | Default | Description |
|---|---|---|---|
| `choices` | `ButtonGroupItemValue[]` | `[]` | Button group items with optional icons. |

---

## 6. JSON Examples

### Basic Text Question

```json
{
  "type": "text",
  "name": "firstName",
  "title": "First Name",
  "isRequired": true,
  "placeholder": "Enter your first name"
}
```

### Dropdown with Choices

```json
{
  "type": "dropdown",
  "name": "country",
  "title": "Country",
  "choices": [
    { "value": "us", "text": "United States" },
    { "value": "uk", "text": "United Kingdom" },
    { "value": "ca", "text": "Canada" }
  ],
  "placeholder": "Select a country",
  "searchEnabled": true,
  "allowClear": true
}
```

### Matrix with Radio Buttons

```json
{
  "type": "matrix",
  "name": "quality",
  "title": "Rate the following",
  "columns": [
    { "value": 1, "text": "Poor" },
    { "value": 2, "text": "Fair" },
    { "value": 3, "text": "Good" },
    { "value": 4, "text": "Excellent" }
  ],
  "rows": [
    { "value": "speed", "text": "Speed" },
    { "value": "quality", "text": "Quality" },
    { "value": "support", "text": "Support" }
  ],
  "eachRowRequired": true
}
```

### Dynamic Matrix

```json
{
  "type": "matrixdynamic",
  "name": "employees",
  "title": "Team Members",
  "columns": [
    { "name": "name", "title": "Name", "cellType": "text", "isRequired": true },
    { "name": "role", "title": "Role", "cellType": "dropdown", "choices": ["Developer", "Designer", "Manager"] },
    { "name": "experience", "title": "Years", "cellType": "text", "inputType": "number" }
  ],
  "rowCount": 1,
  "minRowCount": 1,
  "maxRowCount": 10,
  "addRowText": "Add Team Member"
}
```

### Dynamic Panel

```json
{
  "type": "paneldynamic",
  "name": "contacts",
  "title": "Emergency Contacts",
  "templateTitle": "Contact #{panelIndex}",
  "templateElements": [
    { "type": "text", "name": "contactName", "title": "Name", "isRequired": true },
    { "type": "text", "name": "phone", "title": "Phone", "inputType": "tel" },
    { "type": "dropdown", "name": "relationship", "title": "Relationship",
      "choices": ["Spouse", "Parent", "Sibling", "Friend", "Other"] }
  ],
  "panelCount": 1,
  "minPanelCount": 1,
  "maxPanelCount": 5,
  "displayMode": "list"
}
```

### Conditional Visibility

```json
{
  "type": "comment",
  "name": "otherDetails",
  "title": "Please specify",
  "visibleIf": "{mainQuestion} = 'other'",
  "isRequired": true,
  "requiredIf": "{mainQuestion} = 'other'"
}
```

### Rating with Stars

```json
{
  "type": "rating",
  "name": "satisfaction",
  "title": "How satisfied are you?",
  "rateType": "stars",
  "rateCount": 5,
  "minRateDescription": "Very Unsatisfied",
  "maxRateDescription": "Very Satisfied"
}
```

### File Upload

```json
{
  "type": "file",
  "name": "resume",
  "title": "Upload your resume",
  "acceptedTypes": ".pdf,.doc,.docx",
  "maxSize": 5242880,
  "storeDataAsText": false,
  "waitForUpload": true
}
```

---

## Related Documentation

| Document | Description |
|---|---|
| [02-ARCHITECTURE-AND-CORE-CONCEPTS.md](02-ARCHITECTURE-AND-CORE-CONCEPTS.md) | Class hierarchy and serialization system |
| [04-SURVEY-MODEL-AND-LIFECYCLE.md](04-SURVEY-MODEL-AND-LIFECYCLE.md) | Survey lifecycle and events |
| [05-EXPRESSION-AND-CONDITION-SYSTEM.md](05-EXPRESSION-AND-CONDITION-SYSTEM.md) | Expression syntax for visibleIf, enableIf, etc. |
| [07-CUSTOM-QUESTION-TYPES.md](07-CUSTOM-QUESTION-TYPES.md) | Creating custom question types |
