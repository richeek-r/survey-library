# SurveyJS Localization & Theming

> **Audience:** AI agents and developers configuring multilingual surveys and customizing visual themes.
> **Scope:** Localization system, locale management, string keys, LocalizableString, CSS/theme system, ITheme, CSS class categories.

---

## Table of Contents

- [1. Localization Architecture](#1-localization-architecture)
- [2. surveyLocalization Singleton](#2-surveylocalization-singleton)
- [3. LocalizableString Class](#3-localizablestring-class)
- [4. Available Locales](#4-available-locales)
- [5. Complete String Key Reference](#5-complete-string-key-reference)
- [6. CSS / Theme System](#6-css--theme-system)
- [7. ITheme Interface](#7-itheme-interface)
- [8. Applying Themes](#8-applying-themes)
- [9. CSS Class Categories](#9-css-class-categories)
- [10. CSS Customization Events](#10-css-customization-events)

---

## 1. Localization Architecture

SurveyJS uses a three-layer localization system:

```
Layer 1: surveyLocalization singleton
  └── Holds all registered locale dictionaries (55+ languages)
  └── Global getString() with fallback chain

Layer 2: Locale dictionary files
  └── One per language in packages/survey-core/src/localization/
  └── Maps ~112 string keys to translated text

Layer 3: LocalizableString class
  └── Per-property, per-element multi-locale string storage
  └── Handles text piping, markdown, and serialization
```

**Setting the locale:**
```typescript
// Global (affects all surveys)
import { surveyLocalization } from "survey-core";
surveyLocalization.currentLocale = "de";

// Per-survey
survey.locale = "de";
```

---

## 2. surveyLocalization Singleton

Exported from `packages/survey-core/src/surveyStrings.ts`. A plain object (not a class).

### Properties

| Property | Type | Description |
|---|---|---|
| `currentLocale` | `string` | Active locale (getter/setter). Normalizes legacy codes. |
| `defaultLocale` | `string` | Default locale. Initially `"en"`. |
| `locales` | `{ [code: string]: object }` | Registered locale string dictionaries. |
| `localeNames` | `{ [code: string]: string }` | Native display names per locale. |
| `localeNamesInEnglish` | `{ [code: string]: string }` | English display names per locale. |
| `localeDirections` | `{ [code: string]: string }` | RTL/LTR direction per locale. |
| `supportedLocales` | `string[]` | When non-empty, restricts `getLocales()` to only these. |
| `useEnglishNames` | `boolean` | Controls `getLocaleName()` output language. |

### Methods

| Method | Description |
|---|---|
| `setupLocale(config)` | Registers a locale. Config: `{ localeCode, strings, nativeName, englishName, rtl? }` |
| `getString(strName, locale?)` | Looks up string with fallback chain: locale → dialect root → currentLocale → defaultLocale → `"en"` → `onGetExternalString()` |
| `getLocaleStrings(loc)` | Returns entire string dictionary for a locale |
| `getLocales(removeDefaultLoc?)` | Returns sorted locale codes (or only `supportedLocales`) |
| `getLocaleName(loc, inEnglish?)` | Display name for a locale |
| `getCorrectLocaleName(loc)` | Maps legacy codes: `"cz"→"cs"`, `"gr"→"el"`, `"rs"→"sr"`, `"ua"→"uk"` |
| `onGetExternalString(name, locale)` | Hook for custom external string resolution |

### Registering a Custom Locale

```typescript
import { setupLocale } from "survey-core";

setupLocale({
  localeCode: "xx",
  strings: {
    pagePrevText: "Back",
    pageNextText: "Forward",
    completeText: "Done",
    // ... override any of the ~112 string keys
  },
  nativeName: "Xxish",
  englishName: "Xxish Language",
  rtl: false  // optional, default false
});
```

### Overriding Individual Strings

```typescript
import { surveyLocalization } from "survey-core";

// Override a single string for English
surveyLocalization.locales["en"].completeText = "Submit";

// Override for German
surveyLocalization.locales["de"].completeText = "Absenden";
```

---

## 3. LocalizableString Class

Located in `packages/survey-core/src/localizablestring.ts`. Used for every translatable property on every element (title, description, placeholder text, etc.).

### Construction

```typescript
new LocalizableString(
  owner: ILocalizableOwner,  // element that owns this string
  useMarkdown?: boolean,     // process markdown via owner
  name?: string,             // property name (e.g. "title")
  locName?: string           // fallback key into surveyLocalization
)
```

### Text Resolution Order

The `pureText` getter resolves text in this order:

1. `values[currentLocale]` — current locale text
2. `values[dialectRoot]` — if locale is a dialect (e.g., `"pt-br"` → tries `"pt"`)
3. `values["default"]` — default locale text
4. `values[surveyLocalization.defaultLocale]` — e.g., `"en"` text
5. `surveyLocalization.getString(localizationName, locale)` — built-in UI string fallback
6. `defaultValue` or `""`

### Text Piping

If `pureText` contains `{`, the `calcText()` method calls `owner.getProcessedText(text)` to substitute variables:

```
"Hello, {respondentName}! Page {pageno} of {pagecount}"
→ "Hello, Jane! Page 2 of 5"
```

### Markdown Support

If `useMarkdown = true` and `owner.getMarkdownHtml(text, name)` returns HTML:
- `hasHtml` → `true`
- `html` → the rendered HTML
- `textOrHtml` / `renderedHtml` → HTML output

Cached per locale in `htmlValues`.

### Serialization

```typescript
// Single locale → plain string
locStr.getJson()  // "My Title"

// Multiple locales → object
locStr.getJson()  // { "default": "My Title", "de": "Mein Titel", "fr": "Mon Titre" }

// Setting from JSON
locStr.setJson("My Title")  // sets default locale
locStr.setJson({ "default": "My Title", "de": "Mein Titel" })  // sets multiple
```

Deduplication: Locale values identical to the default are not stored unless `settings.localization.storeDuplicatedTranslations = true`.

### Key Properties

| Property | Description |
|---|---|
| `text` | Get/set text for current locale |
| `pureText` | Resolved text (without piping) |
| `calculatedText` | Resolved text with piping applied |
| `hasHtml` / `html` | Markdown rendering |
| `textOrHtml` / `renderedHtml` | HTML if markdown, otherwise calculated text |
| `isEmpty` | True if no locale values set |
| `sharedData` | Optional reference to another LocalizableString for shared storage |
| `disableLocalization` | Forces default locale only |
| `renderAs` | Component name: `"sv-string-viewer"` or `"sv-string-editor"` |

---

## 4. Available Locales

55 locale files in `packages/survey-core/src/localization/`:

| Code | Language | Native Name | RTL |
|---|---|---|---|
| `ar` | Arabic | العربية | **Yes** |
| `bg` | Bulgarian | български | |
| `ca` | Catalan | català | |
| `cs` | Czech | čeština | |
| `cy` | Welsh | cymraeg | |
| `da` | Danish | dansk | |
| `de` | German | deutsch | |
| `el` | Greek | ελληνικά | |
| `en` | English | english | |
| `es` | Spanish | español | |
| `et` | Estonian | eesti keel | |
| `eu` | Basque | euskara | |
| `fa` | Persian | فارْسِى | **Yes** |
| `fi` | Finnish | suomi | |
| `fil` | Filipino | filipino | |
| `fr` | French | français | |
| `he` | Hebrew | עברית | **Yes** |
| `hi` | Hindi | हिन्दी | |
| `hr` | Croatian | hrvatski | |
| `ht` | Haitian Creole | Kreyòl ayisyen | |
| `hu` | Hungarian | magyar | |
| `id` | Indonesian | bahasa indonesia | |
| `is` | Icelandic | íslenska | |
| `it` | Italian | italiano | |
| `ja` | Japanese | 日本語 | |
| `ka` | Georgian | ქართული | |
| `kk` | Kazakh | kazakh | |
| `ko` | Korean | 한국어 | |
| `lt` | Lithuanian | lietuvių | |
| `lv` | Latvian | latviešu | |
| `mk` | Macedonian | македонски | |
| `mm` | Burmese | မြန်မာ | |
| `ms` | Malay | melayu | |
| `nl` | Dutch | nederlands | |
| `nl-BE` | Flemish | vlaams | |
| `no` | Norwegian | norsk | |
| `pl` | Polish | polski | |
| `pt` | Portuguese | português | |
| `pt-br` | Brazilian Portuguese | português brasileiro | |
| `ro` | Romanian | română | |
| `ru` | Russian | русский | |
| `sk` | Slovak | Slovenčina | |
| `sl` | Slovenian | slovenščina | |
| `sr` | Serbian | srpski | |
| `sv` | Swedish | svenska | |
| `sw` | Swahili | swahili | |
| `tg` | Tajik | тоҷикӣ | |
| `tel` | Telugu | తెలుగు | |
| `th` | Thai | ไทย | |
| `tr` | Turkish | türkçe | |
| `uk` | Ukrainian | українська | |
| `ur` | Urdu | urdu | |
| `vi` | Vietnamese | việt nam | |
| `zh-cn` | Simplified Chinese | 简体中文 | |
| `zh-tw` | Traditional Chinese | 繁體中文 | |

**Legacy code mappings:** `"cz"→"cs"`, `"gr"→"el"`, `"rs"→"sr"`, `"ua"→"uk"`

---

## 5. Complete String Key Reference

All ~112 string keys defined in the default English locale:

### Navigation & Buttons

| Key | Default |
|---|---|
| `pagePrevText` | `"Previous"` |
| `pageNextText` | `"Next"` |
| `completeText` | `"Complete"` |
| `previewText` | `"Preview"` |
| `editText` | `"Edit"` |
| `startSurveyText` | `"Start"` |

### Choice Items

| Key | Default |
|---|---|
| `commentText` | `"Please leave a comment"` |
| `otherItemText` | `"Other (describe)"` |
| `noneItemText` | `"None"` |
| `refuseItemText` | `"Refuse to answer"` |
| `dontKnowItemText` | `"Don't know"` |
| `selectAllItemText` | `"Select All"` |
| `deselectAllItemText` | `"Deselect all"` |

### Progress

| Key | Default |
|---|---|
| `progressText` | `"Page {0} of {1}"` |
| `indexText` | `"{0} of {1}"` |
| `panelDynamicProgressText` | `"{0} of {1}"` |
| `panelDynamicTabTextFormat` | `"Panel {panelIndex}"` |
| `questionsProgressText` | `"Answered {0}/{1} questions"` |

### Survey States

| Key | Default |
|---|---|
| `emptySurvey` | `"The survey doesn't contain any visible elements."` |
| `completingSurvey` | `"Thank you for completing the survey"` |
| `completingSurveyBefore` | `"You have already completed this survey."` |
| `loadingSurvey` | `"Loading Survey..."` |

### Placeholders

| Key | Default |
|---|---|
| `placeholder` | `"Select..."` |
| `ratingOptionsCaption` | `"Select..."` |
| `buttongroupOptionsCaption` | `"Select..."` |
| `value` | `"value"` |
| `filterStringPlaceholder` | `"Type to search..."` |
| `emptyMessage` | `"No data to display"` |
| `loadingPage` | `"Loading..."` |
| `loadingData` | `"Loading..."` |

### Validation Errors

| Key | Default |
|---|---|
| `requiredError` | `"Response required."` |
| `requiredErrorInPanel` | `"Response required: answer at least one question."` |
| `requiredInAllRowsError` | `"Response required: answer questions in all rows."` |
| `eachRowUniqueError` | `"Each row must have a unique value."` |
| `numericError` | `"The value should be numeric."` |
| `minError` | `"The value should not be less than {0}"` |
| `stepError` | `"Please enter a value that matches the step size of {0}."` |
| `maxError` | `"The value should not be greater than {0}"` |
| `textNoDigitsAllow` | `"Numbers are not allowed."` |
| `textMinLength` | `"Please enter at least {0} character(s)."` |
| `textMaxLength` | `"Please enter no more than {0} character(s)."` |
| `textMinMaxLength` | `"Please enter at least {0} and no more than {1} characters."` |
| `minRowCountError` | `"Please fill in at least {0} row(s)."` |
| `minSelectError` | `"Please select at least {0} option(s)."` |
| `maxSelectError` | `"Please select no more than {0} option(s)."` |
| `numericMinMax` | `"The '{0}' should be at least {1} and at most {2}"` |
| `numericMin` | `"The '{0}' should be at least {1}"` |
| `numericMax` | `"The '{0}' should be at most {1}"` |
| `invalidEmail` | `"Please enter a valid e-mail address."` |
| `invalidExpression` | `"The expression: {0} should return 'true'."` |
| `urlRequestError` | `"The request returned error '{0}'. {1}"` |
| `urlGetChoicesError` | `"The request returned empty data or the 'path' property is incorrect"` |
| `otherRequiredError` | `"Response required: enter another value."` |
| `keyDuplicationError` | `"This value should be unique."` |

### File Upload

| Key | Default |
|---|---|
| `exceedMaxSize` | `"The file size should not exceed {0}."` |
| `exceedMaxFiles` | `"The maximum number of files you can upload is {0}."` |
| `noUploadFilesHandler` | `"Files cannot be uploaded. Please add a handler for the 'onUploadFiles' event."` |
| `uploadingFile` | `"Your file is uploading. Please wait several seconds and try again."` |
| `loadingFile` | `"Loading..."` |
| `chooseFile` | `"Choose file(s)..."` |
| `noFileChosen` | `"No file selected"` |
| `filePlaceholder` | `"Drag and drop a file here or click the button below..."` |
| `chooseFileCaption` | `"Select File"` |
| `takePhotoCaption` | `"Take Photo"` |
| `photoPlaceholder` | `"Click the button below to take a photo using the camera."` |
| `fileOrPhotoPlaceholder` | `"Drag and drop or select a file to upload or take a photo..."` |
| `replaceFileCaption` | `"Replace file"` |
| `removeFileCaption` | `"Remove this file"` |
| `confirmRemoveFile` | `"Are you sure that you want to remove this file: {0}?"` |
| `confirmRemoveAllFiles` | `"Are you sure that you want to remove all files?"` |

### Matrix / Table

| Key | Default |
|---|---|
| `addColumn` | `"Add Column"` |
| `addRow` | `"Add Row"` |
| `removeRow` | `"Remove"` |
| `noRowsText` | `"There are no rows."` |
| `rowIndexTemplateTitle` | `"Row {rowIndex}"` |
| `rowNameTemplateTitle` | `"{rowTitle}"` |
| `matrix_column` | `"Column"` |
| `matrix_row` | `"Row"` |

### Dynamic Panel

| Key | Default |
|---|---|
| `addPanel` | `"Add new"` |
| `removePanel` | `"Remove"` |
| `showDetails` | `"Show Details"` |
| `hideDetails` | `"Hide Details"` |
| `noEntriesText` | `"No entries yet.\nClick the button below to add a new entry."` |
| `noEntriesReadonlyText` | `"No entries"` |
| `tabTitlePlaceholder` | `"New Panel"` |

### Data Saving

| Key | Default |
|---|---|
| `savingData` | `"The results are being saved on the server..."` |
| `savingDataError` | `"An error occurred and we could not save the results."` |
| `savingDataSuccess` | `"The results were saved successfully!"` |
| `savingExceedSize` | `"Your response exceeds 64KB..."` |
| `saveAgainButton` | `"Try again"` |

### Timer

| Key | Default |
|---|---|
| `timerMin` | `"min"` |
| `timerSec` | `"sec"` |
| `timerSpentAll` | `"You have spent {0} on this page and {1} in total."` |
| `timerSpentPage` | `"You have spent {0} on this page."` |
| `timerSpentSurvey` | `"You have spent {0} in total."` |
| `timerLimitAll` | `"You have spent {0} of {1} on this page and {2} of {3} in total."` |
| `timerLimitPage` | `"You have spent {0} of {1} on this page."` |
| `timerLimitSurvey` | `"You have spent {0} of {1} in total."` |

### Miscellaneous

| Key | Default |
|---|---|
| `clearCaption` | `"Clear"` |
| `selectCaption` | `"Select"` |
| `signaturePlaceHolder` | `"Sign here"` |
| `signaturePlaceHolderReadOnly` | `"No signature"` |
| `booleanCheckedLabel` | `"Yes"` |
| `booleanUncheckedLabel` | `"No"` |
| `confirmDelete` | `"Are you sure you want to delete this record?"` |
| `choices_Item` | `"item"` |
| `choices_Choice` | `"Choice option"` |
| `multipletext_itemname` | `"text"` |
| `questionTitlePatternText` | `"Question Title"` |
| `modalCancelButtonText` | `"Cancel"` |
| `modalApplyButtonText` | `"Apply"` |
| `more` | `"More"` |
| `tagboxDoneButtonCaption` | `"OK"` |
| `selectToRankEmptyRankedAreaText` | `"All choices are selected for ranking"` |
| `selectToRankEmptyUnrankedAreaText` | `"Drag choices here to rank them"` |
| `ok` | `"OK"` |
| `cancel` | `"Cancel"` |
| `createCustomItem` | `"Create \"{0}\" item..."` |
| `toc` | `"Table of contents"` |
| `progressbar` | `"Progress bar"` |

---

## 6. CSS / Theme System

### surveyCss Object

Located in `packages/survey-core/src/defaultCss/defaultCss.ts`. Acts as a registry of named CSS class sets.

```typescript
import { surveyCss } from "survey-core";

// Get current active CSS
const css = surveyCss.getCss();

// Switch CSS theme
surveyCss.currentType = "myTheme";

// Register a custom theme
surveyCss["myTheme"] = { /* CSS class map */ };

// List available themes
surveyCss.getAvailableThemes(); // ["default", "myTheme"]
```

**Single built-in theme:** `"default"` — uses `sd-` prefixed BEM-style classes. The v2 design is the current default (detected via `variables.themeMark: "--sv-defaultV2-mark"`).

### SurveyModel CSS Properties

| Property | Type | Description |
|---|---|---|
| `survey.css` | `object` | Lazily initialized CSS class map (copied from `surveyCss.getCss()`) |
| `survey.setCss(value, merge?)` | method | Merge or replace CSS classes. Triggers `updateElementCss()`. |

```typescript
// Merge custom CSS classes
survey.setCss({
  question: {
    mainRoot: "my-question-root",
    title: "my-question-title"
  }
});

// Replace entirely
survey.setCss(myFullCssObject, false);
```

---

## 7. ITheme Interface

Defined in `packages/survey-core/src/themes.ts`:

```typescript
interface ITheme {
  themeName?: string;                       // Theme name identifier
  colorPalette?: string;                    // "light" | "dark"
  isPanelless?: boolean;                    // Questions without panel frames
  backgroundImage?: string;                 // URL or data URI for background
  backgroundImageFit?: ImageFit;            // "auto" | "contain" | "cover"
  backgroundImageAttachment?: ImageAttachment; // "fixed" | "scroll"
  backgroundOpacity?: number;               // 0–1 transparency for background
  header?: IHeader;                         // Advanced header configuration
  headerView?: "advanced" | "basic";        // Header display mode
  cssVariables?: { [index: string]: string }; // CSS custom properties
}
```

### IHeader Interface

```typescript
interface IHeader {
  height?: number;                           // Header height in px (default 256)
  mobileHeight?: number;                     // Mobile header height (default 0 = auto)
  inheritWidthFrom?: "survey" | "container"; // Width source
  textAreaWidth?: number;                    // Title/description area width (default 512)
  overlapEnabled?: boolean;                  // Header overlaps survey content
  backgroundImage?: string;                  // Header background image
  backgroundImageOpacity?: number;           // 0–1
  backgroundImageFit?: "cover" | "fill" | "contain" | "tile";
  logoPositionX?: "left" | "right" | "center";
  logoPositionY?: "top" | "bottom" | "middle";
  titlePositionX?: "left" | "right" | "center";
  titlePositionY?: "top" | "bottom" | "middle";
  descriptionPositionX?: "left" | "right" | "center";
  descriptionPositionY?: "top" | "bottom" | "middle";
}
```

---

## 8. Applying Themes

### survey.applyTheme(theme)

```typescript
import { SurveyModel, ITheme } from "survey-core";

const theme: ITheme = {
  themeName: "custom",
  colorPalette: "dark",
  isPanelless: true,
  backgroundOpacity: 0.9,
  cssVariables: {
    "--sjs-primary-backcolor": "#1ab394",
    "--sjs-primary-forecolor": "#ffffff",
    "--sjs-base-unit": "8px",
    "--sjs-font-size": "16px"
  }
};

const survey = new SurveyModel(json);
survey.applyTheme(theme);
```

**What `applyTheme()` does:**

1. Copies all `ITheme` properties onto the SurveyModel
   - `isPanelless` maps to `survey.isCompact`
   - `header` is handled separately
2. If `header` present but `headerView` not set → defaults to `"advanced"`
3. For advanced headers: creates a `Cover` layout element from theme config
4. Calls `themeChanged(theme)` → propagates to all questions via `q.themeChanged(theme)`

### Theme-Related SurveyModel Properties

| Property | Type | Set From | Description |
|---|---|---|---|
| `themeName` | `string` | `ITheme.themeName` | Active theme name |
| `colorPalette` | `string` | `ITheme.colorPalette` | `"light"` or `"dark"` |
| `isCompact` | `boolean` | `ITheme.isPanelless` | Compact/panelless mode |
| `backgroundImage` | `string` | `ITheme.backgroundImage` | Background image URL |
| `backgroundImageFit` | `ImageFit` | `ITheme.backgroundImageFit` | Background sizing |
| `backgroundImageAttachment` | `ImageAttachment` | `ITheme.backgroundImageAttachment` | Background scroll |
| `backgroundOpacity` | `number` | `ITheme.backgroundOpacity` | Background transparency |
| `headerView` | `string` | `ITheme.headerView` | `"basic"` or `"advanced"` |
| `themeVariables` | `object` | `ITheme.cssVariables` | CSS custom properties (read-only getter) |

---

## 9. CSS Class Categories

The `defaultCss` object defines CSS classes organized into these categories:

### Survey Root

| Category | Key Classes |
|---|---|
| Root | `root`, `rootMobile`, `rootReadOnly`, `rootCompact`, `rootFitToContainer`, `rootAnimationDisabled` |
| Container | `container`, `bodyContainer`, `body`, `bodyWithTimer`, `bodyEmpty`, `bodyLoading` |
| Header/Footer | `header`, `footer`, `title`, `description`, `logo`, `completedPage` |
| Timer | `clockTimerRoot`, `clockTimerProgress`, `clockTimerTextContainer` |

### Navigation

| Category | Key Classes |
|---|---|
| Buttons | `navigation.complete`, `navigation.prev`, `navigation.next`, `navigation.start`, `navigation.preview`, `navigation.edit` |
| Progress | `progress`, `progressTop`, `progressBottom`, `progressBar`, `progressText` |
| Progress Buttons | `progressButtons*` (full set for button-style progress) |

### Page & Row

| Category | Key Classes |
|---|---|
| Page | `page.root`, `page.title`, `page.description`, `page.number`, `page.errorsContainer` |
| Row | `row`, `rowMultiple`, `rowCompact`, `pageRow` |

### Panel

~30 classes: `panel.container`, `panel.content`, `panel.header`, `panel.title`, `panel.titleExpandable`, `panel.titleCollapsed`, `panel.description`, `panel.number`, `panel.footer`, `panel.collapsed`, `panel.expanded`, `panel.nested`, `panel.compact`, `panel.errorsContainer`

### Question (Common)

~60+ classes: `question.mainRoot`, `question.withFrame`, `question.answered`, `question.header`, `question.headerLeft/Top/Bottom`, `question.content`, `question.title*`, `question.number`, `question.description`, `question.comment`, `question.required`, `question.footer`, `question.hasError*`, `question.collapsed/expanded/expandable`, `question.disabled`, `question.readOnly`, `question.preview`

### Per-Question-Type (Selected)

| Type | Key Classes |
|---|---|
| `text` | `root`, `small`, `controlDisabled`, `controlReadOnly`, `onError`, `characterCounter` |
| `checkbox` | `root`, `item`, `itemChecked`, `itemDisabled`, `label`, `itemControl`, `column` |
| `radiogroup` | Same structure as checkbox with radio-specific classes |
| `dropdown` | `root`, `control`, `controlValue`, `filterStringInput`, `chevronButton*`, `popup` |
| `tagbox` | Extends dropdown with `cleanItemButton*`, `controlValueItems`, `placeholderInput` |
| `boolean` | 40+ classes covering switch, radio, and checkbox display modes |
| `matrix` | `tableWrapper`, `root`, `cell`, `row`, `headerCell`, `label`, `cellText*` |
| `matrixdropdown` | Extends matrix with `detailButton*`, `detailPanel*`, `actionsCell`, `footerCell*` |
| `matrixdynamic` | Extends matrixdropdown with `buttonAdd`, `buttonRemove`, `dragElement*`, `ghostRow` |
| `rating` | `root`, `item*`, `itemStar*`, `itemSmiley*`, `minText`, `maxText` |
| `slider` | `root`, `rangeTrack`, `inverseTrack*`, `thumbContainer`, `thumb*`, `tooltip*` |
| `file` | 30+ classes: `root`, `dragArea*`, `fileDecorator`, `previewItem`, `removeFile*` |
| `signaturepad` | `root`, `controls`, `placeholder`, `canvas`, `clearButton` |
| `ranking` | `root*`, `item*`, `itemContent`, `itemIndex`, `itemIcon*`, `container*` |
| `image` | `root`, `image`, `adaptive`, `noImage`, `withFrame` |
| `html` | `root`, `withFrame`, `nested` |
| `expression` | Single string class |
| `comment` | `root`, `small`, `controlDisabled/ReadOnly`, `remainingCharacterCounter` |
| `paneldynamic` | ~40 classes: `mainRoot`, `navigation`, `headerTab`, `buttonAdd/Remove`, `tabs`, etc. |

### Utility Categories

| Category | Key Classes |
|---|---|
| Error | `error.root`, `error.warningMode`, `error.infoMode`, `error.icon`, `error.item` |
| List | `list.root`, `list.item`, `list.itemSelected`, `list.itemFocused` |
| ActionBar | `actionBar.root`, `actionBar.item`, `actionBar.itemPressed`, `actionBar.itemIcon` |
| SaveData | `saveData.root`, `saveData.info`, `saveData.error`, `saveData.success`, `saveData.button` |
| Window | `window.root`, `window.body`, `window.header.*` |

### CSS Variables

| Variable Key | Default Value | Description |
|---|---|---|
| `variables.mobileWidth` | `"--sd-mobile-width"` | CSS variable for mobile breakpoint |
| `variables.themeMark` | `"--sv-defaultV2-mark"` | Used to detect v2 theme |

---

## 10. CSS Customization Events

Events on `SurveyModel` for dynamic CSS modification:

| Event | Options | Description |
|---|---|---|
| `onUpdateQuestionCssClasses` | `{ question, cssClasses }` | Modify CSS classes for a specific question |
| `onUpdatePanelCssClasses` | `{ panel, cssClasses }` | Modify CSS classes for a specific panel |
| `onUpdatePageCssClasses` | `{ page, cssClasses }` | Modify CSS classes for a specific page |
| `onUpdateChoiceItemCss` | `{ question, item, css }` | Modify CSS for a specific choice item |

**Example:**
```typescript
survey.onUpdateQuestionCssClasses.add((sender, options) => {
  if (options.question.getType() === "rating") {
    options.cssClasses.root += " my-custom-rating";
  }
});
```

---

## Related Documentation

| Document | Description |
|---|---|
| [04-SURVEY-MODEL-AND-LIFECYCLE.md](04-SURVEY-MODEL-AND-LIFECYCLE.md) | SurveyModel properties, settings object |
| [02-ARCHITECTURE-AND-CORE-CONCEPTS.md](02-ARCHITECTURE-AND-CORE-CONCEPTS.md) | Serializer, property system, LocalizableString usage |
| [07-CUSTOM-QUESTION-TYPES.md](07-CUSTOM-QUESTION-TYPES.md) | Custom components and rendering |
