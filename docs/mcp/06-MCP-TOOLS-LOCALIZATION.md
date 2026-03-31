# MCP Tools — Localization

> **Category:** Managing survey locale, translations, and string overrides.
> **Sources:** `packages/survey-core/src/surveyStrings.ts`, `packages/survey-core/src/localizablestring.ts`, `packages/survey-core/src/survey.ts`.

---

## Tool Summary

| # | Tool Name | Description |
|---|-----------|-------------|
| 1 | `set_locale` | Set the active locale for a survey |
| 2 | `get_available_locales` | List all registered locales |
| 3 | `add_translation` | Add/update translated text for a survey element |
| 4 | `override_system_string` | Override a built-in UI string |
| 5 | `get_localization_info` | Get current locale info and used locales |

---

## Localization Architecture

SurveyJS uses a two-level localization system:

1. **System strings:** Button labels, error messages, built-in UI text — managed via `surveyLocalization` singleton.
2. **Survey content:** Question titles, descriptions, choices — each stored as `LocalizableString` objects that hold values per locale.

Locale fallback chain: `specific locale` → `currentLocale` → `defaultLocale` → `"en"`.

---

## Tool Definitions

### 1. `set_locale`

**Description:** Sets the active locale for a survey. All localizable content switches to the specified language.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "surveyId": { "type": "string" },
    "locale": {
      "type": "string",
      "description": "Locale code (e.g., 'en', 'fr', 'de', 'es', 'pt', 'ar', 'zh-cn', 'ja')."
    }
  },
  "required": ["locale"]
}
```

**SurveyJS API Mapping:**
```typescript
// Source: packages/survey-core/src/survey.ts, line 2204–2207
survey.locale = locale;
// Fires onLocaleChangedEvent (line 1002)
// Calls localeChanged() (line 2248) which propagates to all pages/questions
```

**Example Call:**
```json
{
  "tool": "set_locale",
  "arguments": {
    "locale": "fr"
  }
}
```

**Result:**
```json
{
  "locale": "fr",
  "localeName": "français",
  "direction": "ltr",
  "previousLocale": "en"
}
```

---

### 2. `get_available_locales`

**Description:** Lists all registered locales with their names and whether they are supported.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "includeAll": {
      "type": "boolean",
      "default": false,
      "description": "If true, returns all registered locales. If false, returns only supportedLocales."
    }
  },
  "required": []
}
```

**SurveyJS API Mapping:**
```typescript
// Source: packages/survey-core/src/surveyStrings.ts
// getLocales() — line 73
const allLocales = surveyLocalization.getLocales(false);

// supportedLocales — line 10
const supported = surveyLocalization.supportedLocales;

// localeNames — line 7
// localeNamesInEnglish — line 8
const result = locales.map(loc => ({
  code: loc,
  nativeName: surveyLocalization.localeNames[loc],
  englishName: surveyLocalization.localeNamesInEnglish[loc],
  direction: surveyLocalization.localeDirections[loc] || "ltr"
}));
```

**Example Result:**
```json
{
  "currentLocale": "en",
  "defaultLocale": "en",
  "locales": [
    { "code": "en", "nativeName": "English", "englishName": "English", "direction": "ltr" },
    { "code": "fr", "nativeName": "français", "englishName": "French", "direction": "ltr" },
    { "code": "de", "nativeName": "Deutsch", "englishName": "German", "direction": "ltr" },
    { "code": "ar", "nativeName": "العربية", "englishName": "Arabic", "direction": "rtl" },
    { "code": "zh-cn", "nativeName": "简体中文", "englishName": "Chinese (Simplified)", "direction": "ltr" }
  ]
}
```

---

### 3. `add_translation`

**Description:** Adds or updates a translated text for a localizable property on a survey element.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "surveyId": { "type": "string" },
    "elementName": {
      "type": "string",
      "description": "Name of question, page, panel, or 'survey' for survey-level properties."
    },
    "property": {
      "type": "string",
      "description": "Localizable property name (e.g., 'title', 'description', 'placeholder')."
    },
    "locale": {
      "type": "string",
      "description": "Target locale code."
    },
    "text": {
      "type": "string",
      "description": "Translated text."
    }
  },
  "required": ["elementName", "property", "locale", "text"]
}
```

**SurveyJS API Mapping:**
```typescript
// Every localizable property has a corresponding LocalizableString
// Access via locXxx pattern:
// Source: packages/survey-core/src/localizablestring.ts, line 27

const element = (elementName === "survey")
  ? survey
  : survey.getQuestionByName(elementName)
      || survey.getPageByName(elementName)
      || survey.getPanelByName(elementName);

// Get the LocalizableString for the property
// Convention: localized version of "title" is accessed via "locTitle"
const locPropName = "loc" + property.charAt(0).toUpperCase() + property.slice(1);
const locString: LocalizableString = element[locPropName];

// Set locale-specific text
// Source: packages/survey-core/src/localizablestring.ts, setLocaleText method
locString.setLocaleText(locale, text);
```

**Example Calls:**
```json
// Translate question title to French
{
  "tool": "add_translation",
  "arguments": {
    "elementName": "fullName",
    "property": "title",
    "locale": "fr",
    "text": "Quel est votre nom complet ?"
  }
}

// Translate survey title
{
  "tool": "add_translation",
  "arguments": {
    "elementName": "survey",
    "property": "title",
    "locale": "de",
    "text": "Kundenzufriedenheitsumfrage"
  }
}

// Translate placeholder
{
  "tool": "add_translation",
  "arguments": {
    "elementName": "email",
    "property": "placeholder",
    "locale": "es",
    "text": "Ingrese su correo electrónico"
  }
}
```

**Note on Choice Translations:**

For select-based questions, choices can also be translated. Choices use the JSON format:
```json
{
  "choices": [
    {
      "value": "yes",
      "text": {
        "default": "Yes",
        "fr": "Oui",
        "de": "Ja"
      }
    }
  ]
}
```
This is best handled via `set_question_choices` or by operating on the survey JSON directly.

---

### 4. `override_system_string`

**Description:** Overrides a built-in UI string (button labels, error messages, etc.) for a specific locale or the default locale.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "stringName": {
      "type": "string",
      "description": "System string key to override.",
      "enum": [
        "pagePrevText", "pageNextText", "completeText", "startSurveyText",
        "otherItemText", "noneItemText", "refuseItemText", "dontKnowItemText",
        "selectAllItemText", "progressText", "panelDynamicProgressText",
        "requiredError", "requiredErrorInPanel", "requiredInAllRowsError",
        "numericError", "textMinLength", "textMaxLength",
        "minError", "maxError", "minSelectError", "maxSelectError",
        "emptyMessage", "noEntriesText", "confirmDelete",
        "savingData", "savingDataError", "savingDataSuccess",
        "timerMin", "timerSec", "timerSpentAll", "timerSpentPage",
        "timerLimitAll", "timerLimitPage"
      ]
    },
    "locale": {
      "type": "string",
      "description": "Locale to override for. Empty string for default locale."
    },
    "text": {
      "type": "string",
      "description": "Override text."
    }
  },
  "required": ["stringName", "text"]
}
```

**SurveyJS API Mapping:**
```typescript
// Source: packages/survey-core/src/surveyStrings.ts
// locales — line 6. Each locale is an object with string keys.
const loc = locale || surveyLocalization.defaultLocale;
surveyLocalization.locales[loc][stringName] = text;

// Alternatively, for a custom locale setup:
// setupLocale() — line 15
surveyLocalization.setupLocale({
  localeCode: loc,
  strings: { [stringName]: text },
  nativeName: surveyLocalization.localeNames[loc],
  englishName: surveyLocalization.localeNamesInEnglish[loc]
});
```

**Example Call:**
```json
{
  "tool": "override_system_string",
  "arguments": {
    "stringName": "completeText",
    "locale": "en",
    "text": "Submit Survey"
  }
}
```

---

### 5. `get_localization_info`

**Description:** Returns localization information for the survey, including current locale, used locales, and element translation status.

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
// Source: packages/survey-core/src/survey.ts
// locale — line 2204
const currentLocale = survey.locale;

// getUsedLocales() — line 2228
const usedLocales = [];
survey.getUsedLocales(usedLocales);

// localeDir — line 2218
const direction = survey.localeDir;
```

**Example Result:**
```json
{
  "currentLocale": "en",
  "direction": "ltr",
  "usedLocales": ["en", "fr", "de"],
  "totalTranslatableStrings": 42,
  "translationCoverage": {
    "en": 42,
    "fr": 38,
    "de": 35
  }
}
```

---

## Source Code References

| API | File | Line |
|-----|------|------|
| `surveyLocalization` object | `packages/survey-core/src/surveyStrings.ts` | 3 |
| `surveyLocalization.setupLocale()` | `packages/survey-core/src/surveyStrings.ts` | 15 |
| `surveyLocalization.getString()` | `packages/survey-core/src/surveyStrings.ts` | 44 |
| `surveyLocalization.getLocales()` | `packages/survey-core/src/surveyStrings.ts` | 73 |
| `LocalizableString` class | `packages/survey-core/src/localizablestring.ts` | 27 |
| `LocalizableString.setLocaleText()` | `packages/survey-core/src/localizablestring.ts` | — |
| `survey.locale` | `packages/survey-core/src/survey.ts` | 2204 |
| `survey.getUsedLocales()` | `packages/survey-core/src/survey.ts` | 2228 |
| `survey.localeDir` | `packages/survey-core/src/survey.ts` | 2218 |
