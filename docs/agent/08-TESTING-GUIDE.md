# SurveyJS Testing Guide

> **Audience:** AI agents and developers writing, running, and maintaining tests for SurveyJS.
> **Scope:** Testing architecture, unit tests (QUnit/Karma), E2E tests (Playwright), accessibility tests (axe-core), visual regression tests (TestCafe), functional tests (TestCafe), CI/CD pipelines.

---

## Table of Contents

- [1. Testing Architecture Overview](#1-testing-architecture-overview)
- [2. Unit Tests (QUnit / Karma)](#2-unit-tests-qunit--karma)
- [3. E2E Tests (Playwright)](#3-e2e-tests-playwright)
- [4. Accessibility Tests (Playwright + axe-core)](#4-accessibility-tests-playwright--axe-core)
- [5. Visual Regression Tests (TestCafe)](#5-visual-regression-tests-testcafe)
- [6. Functional Tests (TestCafe)](#6-functional-tests-testcafe)
- [7. Playwright Configuration](#7-playwright-configuration)
- [8. Test NPM Scripts](#8-test-npm-scripts)
- [9. CI/CD Test Pipelines](#9-cicd-test-pipelines)
- [10. Test File Inventory](#10-test-file-inventory)

---

## 1. Testing Architecture Overview

SurveyJS uses a 5-layer testing strategy:

| Layer | Framework | Location | Purpose |
|---|---|---|---|
| **Unit tests** | QUnit + Karma | `packages/survey-core/tests/` | Core logic, models, serialization, expressions |
| **E2E tests** | Playwright | `e2e/` | Cross-framework functional behavior |
| **Accessibility tests** | Playwright + axe-core | `accessibilityTests/` | WCAG compliance |
| **Visual regression tests** | TestCafe + screenshot comparer | `visualRegressionTests/` | UI appearance consistency |
| **Functional tests** | TestCafe | `functionalTests/` | Legacy cross-framework integration tests |

### Supported Frameworks for E2E/VRT

- **E2E (Playwright):** Angular, React, Vue3 (configurable via `env` environment variable)
- **Accessibility:** Knockout, React, Vue (default)
- **Functional/VRT (TestCafe):** Multiple frameworks via `initSurvey` helpers

---

## 2. Unit Tests (QUnit / Karma)

### Setup

| Item | Detail |
|---|---|
| Framework | QUnit |
| Runner | Karma |
| Config | `packages/survey-core/karma.conf.js` |
| Entry point | `packages/survey-core/tests/entries/test.ts` (barrel file) |
| Browser | ChromeHeadless (no sandbox) |
| Bundling | Webpack preprocessor for `.ts` files |

### Running

```bash
# Single run
cd packages/survey-core && npm test

# Watch mode
cd packages/survey-core && npm run test:watch

# From root
npm run pre-push-check
```

### Test Structure

~85 test files in `packages/survey-core/tests/`. Each file uses QUnit's module/test pattern:

```typescript
import { SurveyModel } from "../src/survey";

QUnit.module("SurveyModel");

QUnit.test("Survey basic properties", function(assert) {
  const survey = new SurveyModel({ pages: [{ elements: [{ type: "text", name: "q1" }] }] });
  assert.equal(survey.getAllQuestions().length, 1);
  assert.equal(survey.currentPageNo, 0);
});
```

### Test Categories

| Category | Files | Covers |
|---|---|---|
| Survey core | `surveytests.ts`, `surveyElementTests.ts`, `surveyserializationtests.ts`, etc. | SurveyModel, serialization, localization, state, timer, validators, triggers, TOC |
| Questions | `surveyquestiontests.ts`, `questionDropdownTests.ts`, `questionFileTests.ts`, etc. | All 25+ question types individually |
| Expressions | `expressions/expressionsTest.ts`, `expressions/expressionParserTest.ts` | Parser, evaluation, functions |
| Input masks | `mask/*.ts` (9 files) | Pattern, number, currency, datetime masks |
| Components | `components/*.ts` (3 files) | Popup, action bar, list |
| Serialization | `jsonobjecttests.ts`, `jsonSchemaTests.ts`, `choicesRestfultests.ts` | JSON object, schema, REST choices |
| Drag & Drop | `dragdropcoretests.ts`, `dragdrophelpertests.ts`, `dragDropMatrixTests.ts` | DnD core, helpers, matrix |
| UI/Layout | `paneltests.ts`, `elementslayouttests.ts`, `layout_tests.ts`, `responsivityTests.ts`, etc. | Panel, layout, responsiveness, CSS builder |
| Other | `a11y.ts`, `basetests.ts`, `helperstests.ts`, `utilstests.ts`, etc. | Base class, helpers, utils, localization |

---

## 3. E2E Tests (Playwright)

### Setup

| Item | Detail |
|---|---|
| Framework | Playwright (`@playwright/test` 1.52.0) |
| Directory | `e2e/` |
| Server URL | `http://localhost:8080` |
| Parallelism | Fully parallel |
| Retries | 3 in CI, 0 locally |

### Test Structure

Tests are organized by domain:

| Folder | Spec Count | Covers |
|---|---|---|
| `e2e/components/` | 2 | List, popup |
| `e2e/questions/` | ~35 | All question types, input masks, progress buttons |
| `e2e/survey/` | ~37 | Survey, navigation, page, responsiveness, localization, CSS, preview, data |
| `e2e/conditionsAndTriggers/` | 5 | Complete trigger, requiredIf, setValue trigger, visibleIf, visible trigger |
| `e2e/validation/` | 5 | Custom validators, focus errors, standard validators, validate events, server validation |

### Key Helpers (`e2e/helper.ts`)

| Helper | Description |
|---|---|
| `frameworks` | Configurable list: defaults to `["angular", "react", "vue3"]` (via `env` env var) |
| `initSurvey(page, framework, json, ...)` | Creates SurveyModel and renders in the correct framework |
| `compareScreenshot(page, selector, name)` | Visual comparison using `toHaveScreenshot()` |
| `getSurveyData()` / `getSurveyResult()` | Read survey data from the page |
| `getQuestionValue(name)` / `setData(data)` | Get/set question values |
| `doDrag()` / `doDragDrop()` | Drag-and-drop simulation |
| `waitUntilAllImagesLoad()` | Wait for all images to finish loading |
| `resetFocusToBody()` | Reset focus to body element |
| `visibleInViewport()` | Check element visibility in viewport |
| `test` (extended) | Custom fixture that fails on `pageerror` events (unless `skipJSErrors` is set) |

### Writing E2E Tests

```typescript
import { test, frameworks, initSurvey } from "../helper";

const json = {
  pages: [{
    elements: [{
      type: "dropdown",
      name: "q1",
      choices: ["A", "B", "C"]
    }]
  }]
};

frameworks.forEach(framework => {
  test.describe(`${framework}: Dropdown`, () => {
    test("should select a value", async ({ page }) => {
      await initSurvey(page, framework, json);
      // ... Playwright assertions
      await page.click(".sd-dropdown");
      await page.click("text=B");
      const result = await page.evaluate(() => {
        return (window as any).survey.getValue("q1");
      });
      expect(result).toBe("B");
    });
  });
});
```

---

## 4. Accessibility Tests (Playwright + axe-core)

### Setup

| Item | Detail |
|---|---|
| Framework | Playwright + `axe-playwright` (axe-core) |
| Directory | `accessibilityTests/` |
| Spec count | 20 spec files |
| Default frameworks | `["knockout", "react", "vue"]` |

### axe Configuration

| Setting | Value |
|---|---|
| `axeTags` | `["wcag2a", "wcag2aa", "wcag21a", "wcag21aa", "best-practice", "section508", "wcag412"]` |
| `axeContext` | `".sd-page"` (scopes to survey page element) |
| Disabled rules | `color-contrast`, `document-title`, `landmark-one-main`, `page-has-heading-one`, `region` |

### Spec Files

`buttongroup.spec.ts`, `dropdown.spec.ts`, `expression.spec.ts`, `image.spec.ts`, `imagepicker.spec.ts`, `matrices.spec.ts`, `multipletext.spec.ts`, `navigation.spec.ts`, `panel.spec.ts`, `paneldynamic.spec.ts`, `questions.spec.ts`, `ranks.spec.ts`, `rating.spec.ts`, `selectbase.spec.ts`, `signature.spec.ts`, `slider.spec.ts`, `surveyToc.spec.ts`, `tagbox.spec.ts`, `textbase.spec.ts`

### Writing Accessibility Tests

```typescript
import { frameworks, initSurvey } from "./helper";
import { test, expect } from "@playwright/test";
import { AxeBuilder } from "@axe-core/playwright";

frameworks.forEach(framework => {
  test.describe(`${framework}: Dropdown a11y`, () => {
    test("should have no violations", async ({ page }) => {
      await initSurvey(page, framework, {
        elements: [{ type: "dropdown", name: "q1", choices: ["A", "B"] }]
      });
      
      const results = await new AxeBuilder({ page })
        .withTags(["wcag2a", "wcag2aa"])
        .include(".sd-page")
        .analyze();
      
      expect(results.violations).toEqual([]);
    });
  });
});
```

---

## 5. Visual Regression Tests (TestCafe)

### Setup

| Item | Detail |
|---|---|
| Framework | TestCafe + `devextreme-screenshot-comparer` |
| Directory | `visualRegressionTests/` |
| Reference screenshots | `visualRegressionTests/tests/defaultV2/` |
| Spec count | ~31 test files |

### Key Helpers (`visualRegressionTests/helper.ts`)

| Helper | Description |
|---|---|
| `wrapVisualTest(settings, testBody)` | Creates a screenshot comparer with tolerance settings |
| `takeElementScreenshot(selector, name, options?)` | Captures element screenshot with anti-aliasing/text masking |
| `initSurvey` | Re-exported from `functionalTests/helper` |

### Test Files

`advancedHeader.ts`, `boolean.ts`, `buttongroup.ts`, `complex.ts`, `dropdown.ts`, `expression.ts`, `file.ts`, `html.ts`, `image.ts`, `imagepicker.ts`, `layout.ts`, `matrix.ts`, `matrixdynamic.ts`, `multipletext.ts`, `panel.ts`, `paneldynamic.ts`, `popup.ts`, `progress.ts`, `question.ts`, `ranking.ts`, `rating.ts`, `readonly-preview.ts`, `responsiveness.ts`, `selectbase.ts`, `signaturepad.ts`, `survey-popup.ts`, `survey.ts`, `tagbox.ts`, `themes.ts`

---

## 6. Functional Tests (TestCafe)

### Setup

| Item | Detail |
|---|---|
| Framework | TestCafe (`ClientFunction`, `Selector`) |
| Directory | `functionalTests/` |

### Test Structure

| Folder | Files | Covers |
|---|---|---|
| `components/` | `list.ts`, `popup.ts` | List, popup components |
| `questions/` | ~30 files | All question types (`.js`/`.ts` mix) |
| `survey/` | ~38 files | Survey, navigation, page, responsiveness, localization, lazy rendering, etc. |
| `conditionsAndTriggers/` | 5 files | Complete trigger, requiredIf, setValue trigger, visibleIf, visible trigger |
| `validation/` | 5 files | Custom validators, focus errors, standard validators, validate events, server validation |
| `customWidgets/` | `sortablejs.js` | SortableJS widget integration |
| `dxService/` | 4 files | getSurveyResult, loadSurvey, runSurveyOneTime, saveSurveyResult |

---

## 7. Playwright Configuration

From `playwright.config.ts`:

| Setting | Value |
|---|---|
| Fully parallel | `true` |
| Retries | 3 in CI (`process.env.CI`), 0 locally |
| Web server base URL | `http://localhost:8080` |
| Snapshot naming | `{testDir}/{testFilePath}-snapshots/{arg}{ext}` |
| Reporters | JUnit XML (`test-results/e2e-junit-results.xml`) + HTML (never auto-open) |

### Projects

| Project | Test Directory | Purpose |
|---|---|---|
| `a11y` | `accessibilityTests/` | Accessibility testing |
| `vrt` | `screenshots/` | Visual regression testing |
| `e2e` | `e2e/` | End-to-end testing |

---

## 8. Test NPM Scripts

### Root `package.json`

| Script | Command | Description |
|---|---|---|
| `pre-push-check` | `npm run test --prefix packages/survey-core` | Unit tests before push |
| `postinstall` | `playwright install chromium` | Install Playwright browser |

### `packages/survey-core/package.json`

| Script | Command | Description |
|---|---|---|
| `test` | `karma start ./karma.conf.js --single-run` | Single-run unit tests |
| `test:watch` | `karma start ./karma.conf.js` | Continuous unit tests |
| `test:postcss` | PostCSS compatibility check | Validate built CSS |

### Framework Packages

Each framework package (`survey-react-ui`, `survey-angular-ui`, `survey-vue3-ui`, `survey-js-ui`) typically has:

| Script | Description |
|---|---|
| `test` | Framework-specific unit/markup tests |
| `e2e` / `e2e:ci` | E2E tests (Playwright) |

---

## 9. CI/CD Test Pipelines

All pipelines use **Azure DevOps YAML** with a common pattern:

```
Core builds first → artifacts published → 
framework-specific jobs download core artifact → 
build framework → run tests → publish JUnit results
```

### Pipeline Summary

| Pipeline | Trigger | Pool | What It Tests |
|---|---|---|---|
| `devops-pull-requests-parallel-jobs.yml` | PRs (non-master) | Ubuntu 22.04 | **Core**: lint, build, unit tests, postcss check. **Per framework** (React/Angular/Vue3): markup tests, E2E tests. Parallel. |
| `accessibility-tests.yml` | `master` (batch) | Windows latest | **Per framework**: Playwright a11y tests with axe-core |
| `visual-regression-tests.yml` | `master` (batch) | Windows latest | **Per framework**: Playwright + Puppeteer VRT |
| `templates-test.yml` | Various | Ubuntu + Windows | Cross-platform template tests |

### PR Pipeline Detail (`devops-pull-requests-parallel-jobs.yml`)

1. **Core job**: `npm run lint`, `npm run build`, `npm test`, `npm run test:postcss`
2. **React job**: Downloads core artifact, builds `survey-react-ui`, runs markup tests, runs `npm run e2e:ci`, publishes JUnit results
3. **Angular job**: Same pattern for `survey-angular-ui`
4. **Vue3 job**: Same pattern for `survey-vue3-ui`

All framework jobs run in **parallel** after the core job completes.

---

## 10. Test File Inventory

### Unit Test Files (~85 in `packages/survey-core/tests/`)

**Survey Core:**
- `surveytests.ts`, `surveyElementTests.ts`, `surveyserializationtests.ts`
- `surveyLocalizationTests.ts`, `surveyWindowTests.ts`, `surveywidthmodetests.ts`
- `surveyShowPreviewTests.ts`, `surveyProgressButtonsTest.ts`, `surveyStateTests.ts`
- `surveySeparateLocalesTests.ts`, `surveyServiceRemovingTests.ts`
- `surveytimertests.ts`, `surveyvalidatortests.ts`, `surveytriggertests.ts`, `surveyTOCTests.ts`

**Questions:**
- `surveyquestiontests.ts`, `questionDropdownTests.ts`, `questionFileTests.ts`
- `questionBooleanTests.ts`, `questionImagepicker.ts`, `question_baseselecttests.ts`
- `question_imagetests.ts`, `question_imagepickertests.ts`, `question_ratingtests.ts`
- `question_slider_tests.ts`, `question_texttests.ts`, `question_customtests.ts`
- `question_ranking_tests.ts`, `question_signaturepadtests.ts`
- `question_multipletexttests.ts`, `question_expressiontests.ts`
- `question_matrix_tests.ts`, `question_matrix_base_tests.ts`
- `question_matrixdynamictests.ts`, `question_matrixdropdownbasetests.ts`
- `question_paneldynamic_tests.ts`, `question_tagbox_tests.ts`, `question_comment_tests.ts`

**Expressions:**
- `expressions/expressionsTest.ts`, `expressions/expressionParserTest.ts`

**Input Masks:**
- `mask/input_mask_tests.ts`, `mask/mask_pattern_tests.ts`, `mask/mask_number_tests.ts`
- `mask/mask_currency_tests.ts`, `mask/mask_datetime_tests.ts`, `mask/mask_settings_tests.ts`
- `mask/multipletext_mask_settings_tests.ts`, `mask/lexical_analyzer_tests.ts`, `mask/syntactic_analyzer_tests.ts`

**Components:**
- `components/popuptests.ts`, `components/actionbartests.ts`, `components/liststests.ts`

**Serialization:**
- `jsonobjecttests.ts`, `jsonSchemaTests.ts`, `choicesRestfultests.ts`

**Drag & Drop:**
- `dragdropcoretests.ts`, `dragdrophelpertests.ts`, `dragDropMatrixTests.ts`

**UI/Layout:**
- `paneltests.ts`, `elementslayouttests.ts`, `layout_tests.ts`
- `responsivityTests.ts`, `headerTests.ts`, `cssClassBuilderTests.ts`
- `listModelTests.ts`, `dropdown_list_model_test.ts`
- `multi_select_list_model_tests.ts`, `dropdown_multi_select_list_model_test.ts`

**Other:**
- `a11y.ts`, `basetests.ts`, `helperstests.ts`, `utilstests.ts`
- `textPreprocessorTests.ts`, `localizablestringtests.ts`, `calculatedvaluestests.ts`
- `bindablePropertiesTests.ts`, `editingObjectTests.ts`, `renderFactoryTests.ts`
- `notifier_tests.ts`, `lowercasetests.ts`, `inputPerPageTests.ts`, `oldTheme.ts`
- `icons/icons.ts`, `icons/svgRegistryTests.ts`

---

## Related Documentation

| Document | Description |
|---|---|
| [01-PROJECT-OVERVIEW.md](01-PROJECT-OVERVIEW.md) | Build scripts, NPM commands, CI/CD overview |
| [02-ARCHITECTURE-AND-CORE-CONCEPTS.md](02-ARCHITECTURE-AND-CORE-CONCEPTS.md) | Core architecture that tests verify |
| [03-QUESTION-TYPES-REFERENCE.md](03-QUESTION-TYPES-REFERENCE.md) | Question types tested in unit/E2E tests |
