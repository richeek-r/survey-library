# SurveyJS Form Library — Project Overview

> **Audience:** AI agents and developers working with the SurveyJS codebase.
> **Scope:** Repository structure, monorepo layout, build system, scripts, CI/CD, and development setup.

---

## Table of Contents

- [1. Project Identity](#1-project-identity)
- [2. Repository Structure](#2-repository-structure)
- [3. Monorepo Packages](#3-monorepo-packages)
- [4. Source Code Layout (survey-core)](#4-source-code-layout-survey-core)
- [5. Build System](#5-build-system)
- [6. NPM Scripts Reference](#6-npm-scripts-reference)
- [7. TypeScript Configuration](#7-typescript-configuration)
- [8. CI/CD Pipeline](#8-cicd-pipeline)
- [9. Development Setup](#9-development-setup)
- [10. Contribution Conventions](#10-contribution-conventions)

---

## 1. Project Identity

| Field | Value |
|---|---|
| **Name** | `survey-library` (root monorepo) |
| **Core package** | `survey-core` v2.5.3 |
| **Root version** | 1.12.17 |
| **License** | MIT |
| **Author** | DevSoft Baltic OU (`info@devsoftbaltic.com`) |
| **Repository** | `https://github.com/surveyjs/surveyjs.git` |
| **Description** | Free, open-source client-side form/survey library that renders dynamic JSON-based forms with native support for React, Angular, Vue 3, and vanilla JS (Knockout/Preact). |

**Key capabilities:**
- JSON-driven survey/form definition
- 25+ built-in question types (text, dropdown, matrix, file upload, signature pad, slider, rating, ranking, etc.)
- Expression engine for conditional logic (`visibleIf`, `enableIf`, `requiredIf`, calculated values)
- Multi-page navigation with progress tracking
- Client-side and server-side validation
- 55+ locale translations
- Theming/CSS customization with CSS custom properties
- Quiz mode with scoring
- Custom question type extensibility
- Drag-and-drop support
- Accessibility (WCAG 2.1 AA) compliance
- Input masking (pattern, numeric, datetime, currency)

---

## 2. Repository Structure

```
survey-library/                          # Root monorepo
├── package.json                         # Root workspace config, lint/husky/playwright setup
├── tsconfig.json                        # Root TypeScript config (ES5 target, ES2015 modules)
├── playwright.config.ts                 # Shared Playwright config (3 projects: a11y, vrt, e2e)
├── commitlint.config.mjs               # Conventional commits enforcement
├── index.html                           # Dev entry page
│
├── packages/                            # === MONOREPO PACKAGES ===
│   ├── survey-core/                     # Platform-agnostic core library
│   ├── survey-react-ui/                 # React rendering components
│   ├── survey-angular-ui/               # Angular rendering components
│   ├── survey-vue3-ui/                  # Vue 3 rendering components
│   └── survey-js-ui/                    # Vanilla JS (Preact-based) rendering
│
├── e2e/                                 # End-to-end Playwright tests (~83 spec files)
│   ├── helper.ts                        # Core E2E helper (initSurvey, getSurveyResult, etc.)
│   ├── surveyHelper.ts                  # Survey page object class
│   ├── questionHelper.ts               # Question page object classes
│   ├── questions/                       # Question-specific E2E tests (34 files)
│   ├── survey/                          # Survey-level E2E tests (37 files)
│   ├── components/                      # UI component E2E tests (2 files)
│   ├── conditionsAndTriggers/           # Logic E2E tests (5 files)
│   └── validation/                      # Validation E2E tests (5 files)
│
├── accessibilityTests/                  # Playwright + axe-core accessibility tests (19 spec files)
│   └── helper.ts                        # Accessibility test helpers (axeTags, axeContext, axeOptions)
│
├── visualRegressionTests/              # Visual regression infrastructure
├── screenshots/                         # Screenshot comparison tests (vrt project)
├── functionalTests/                     # Legacy TestCafe-based functional tests
│
├── tests/                               # Shared test infrastructure
│   └── markup/                          # HTML markup golden snapshot tests
│
├── docs/                                # User-facing documentation (~30 markdown guides)
│   └── agent/                           # Agent-facing documentation (this directory)
│
├── build-scripts/                       # Webpack plugins
│   ├── webpack-camel-name.js            # Converts chunk names to CamelCase in output filenames
│   └── webpack-dashed-name.js           # Converts dots to dashes in output filenames
│
├── resources/                           # Static assets (logo.jpg, starry-sky.jpg, stub.txt)
├── templates/                           # Azure DevOps YAML templates
├── utils/                               # CLI tools (json_obfuscator.js for safe bug reports)
│
├── build-packages.yml                   # CI: Main build pipeline
├── accessibility-tests.yml              # CI: Accessibility test pipeline
├── visual-regression-tests.yml          # CI: Visual regression pipeline
├── devops-pull-requests-parallel-jobs.yml   # CI: PR parallel build
├── devops-accessibility-tests.yml       # CI: PR accessibility tests
└── devops-visual-regression-tests.yml   # CI: PR visual regression tests
```

---

## 3. Monorepo Packages

All packages are in `packages/` and currently at **version 2.5.3**.

### survey-core (Platform-Independent Core)

| Property | Value |
|---|---|
| **Path** | `packages/survey-core/` |
| **npm name** | `survey-core` |
| **Main entry** | `survey.core.js` |
| **Build** | Webpack 5.98 + Rollup 4.34 |
| **Tests** | Karma + QUnit |
| **Purpose** | Contains ALL model classes, serialization, expression engine, validation, triggers, localization strings, themes, icons, CSS. Every other package depends on this. |

**Build artifacts:**
- `build/survey-core.js` (UMD, dev)
- `build/survey-core.min.js` (UMD, prod)
- `build/survey-core.css` / `build/survey-core.min.css`
- FESM modules for tree-shaking
- Separate bundles for i18n, themes, and icons

### survey-react-ui (React)

| Property | Value |
|---|---|
| **Path** | `packages/survey-react-ui/` |
| **npm name** | `survey-react-ui` |
| **Main entry** | `survey-react-ui.js` |
| **Build** | Webpack 5.98 + Rollup 4.34 |
| **Tests** | Karma + QUnit (markup), Playwright (e2e, a11y, VRT) |
| **React version** | 17.x (devDep), compatible with 16+ |

### survey-angular-ui (Angular)

| Property | Value |
|---|---|
| **Path** | `packages/survey-angular-ui/` |
| **npm name** | `survey-angular-ui` |
| **Build** | Angular CLI (`ng build`) + ng-packagr |
| **Tests** | Karma + Jasmine (unit), Playwright (e2e, a11y, VRT) |
| **Angular version** | 12.x (dev), peerDep on `@angular/core *` |

### survey-vue3-ui (Vue 3)

| Property | Value |
|---|---|
| **Path** | `packages/survey-vue3-ui/` |
| **npm name** | `survey-vue3-ui` |
| **Build** | Vite 4.5 + vue-tsc |
| **Tests** | Vitest (unit), Playwright (e2e, a11y, VRT) |
| **Vue version** | 3.4.19 |

### survey-js-ui (Vanilla JS / Preact)

| Property | Value |
|---|---|
| **Path** | `packages/survey-js-ui/` |
| **npm name** | `survey-js-ui` |
| **Build** | Webpack 5.98 + Rollup 4.34 |
| **Tests** | Karma + QUnit (markup), Playwright (e2e, a11y, VRT) |
| **Foundation** | Uses Preact 10.27 with `preact/compat` to reuse React rendering components |

---

## 4. Source Code Layout (survey-core)

The core source is in `packages/survey-core/src/` with ~100+ TypeScript files:

```
src/
├── survey.ts                    # SurveyModel — the main survey container class
├── base.ts                      # Base class — property system, change notifications, events
├── base-interfaces.ts           # Key interfaces (ISurvey, IQuestion, IElement, etc.)
├── question.ts                  # Question base class — common to all question types
├── questionnonvalue.ts          # QuestionNonValue — base for display-only questions
├── question_textbase.ts         # QuestionTextBase — base for text/comment
├── question_baseselect.ts       # QuestionSelectBase/QuestionCheckboxBase — choice questions
├── question_text.ts             # QuestionTextModel ("text")
├── question_comment.ts          # QuestionCommentModel ("comment") 
├── question_checkbox.ts         # QuestionCheckboxModel ("checkbox")
├── question_radiogroup.ts       # QuestionRadiogroupModel ("radiogroup")
├── question_dropdown.ts         # QuestionDropdownModel ("dropdown")
├── question_tagbox.ts           # QuestionTagboxModel ("tagbox")
├── question_ranking.ts          # QuestionRankingModel ("ranking")
├── question_imagepicker.ts      # QuestionImagePickerModel ("imagepicker")
├── question_boolean.ts          # QuestionBooleanModel ("boolean")
├── question_rating.ts           # QuestionRatingModel ("rating")
├── question_expression.ts       # QuestionExpressionModel ("expression")
├── question_file.ts             # QuestionFileModel ("file")
├── question_signaturepad.ts     # QuestionSignaturePadModel ("signaturepad")
├── question_html.ts             # QuestionHtmlModel ("html")
├── question_image.ts            # QuestionImageModel ("image")
├── question_multipletext.ts     # QuestionMultipleTextModel ("multipletext")
├── question_paneldynamic.ts     # QuestionPanelDynamicModel ("paneldynamic")
├── question_matrix.ts           # QuestionMatrixModel ("matrix")
├── question_matrixdropdownbase.ts # QuestionMatrixDropdownModelBase
├── question_matrixdropdown.ts   # QuestionMatrixDropdownModel ("matrixdropdown")
├── question_matrixdynamic.ts    # QuestionMatrixDynamicModel ("matrixdynamic")
├── question_slider.ts           # QuestionSliderModel ("slider")
├── question_buttongroup.ts      # QuestionButtonGroupModel ("buttongroup" — experimental)
├── question_custom.ts           # QuestionCustomModel, QuestionCompositeModel, ComponentCollection
├── question_empty.ts            # QuestionEmptyModel ("empty" — placeholder)
│
├── panel.ts                     # PanelModelBase, PanelModel, FlowPanelModel, QuestionRowModel
├── page.ts                      # PageModel (extends PanelModel)
├── survey-element.ts            # SurveyElementCore, SurveyElement<E>
│
├── jsonobject.ts                # Serializer, JsonMetadata, JsonObject, property decorators
├── itemvalue.ts                 # ItemValue — choice items
├── validator.ts                 # All validator types
├── error.ts                     # Error types
├── conditions.ts                # ConditionRunner, ExpressionRunner, ExpressionExecutor
├── conditionsParser.ts          # ConditionsParser (PEG frontend)
├── trigger.ts                   # All trigger types
├── calculatedValue.ts           # CalculatedValue for survey variables
├── functionsfactory.ts          # FunctionFactory — built-in expression functions
├── textPreProcessor.ts          # Text piping / variable substitution
├── localizablestring.ts         # LocalizableString — multi-locale text wrapper
├── surveyStrings.ts             # surveyLocalization — locale string registry
├── settings.ts                  # Global settings object
├── helpers.ts                   # Utility helpers
├── questionfactory.ts           # QuestionFactory, ElementFactory
├── rendererFactory.ts           # RendererFactory — custom renderers
├── choicesRestful.ts            # ChoicesRestful — REST-based choices loading
│
├── actions/                     # Action/toolbar system
│   ├── action.ts                # Action class
│   ├── container.ts             # ActionContainer
│   └── adaptive-container.ts    # AdaptiveActionContainer (responsive)
│
├── dragdrop/                    # Drag-and-drop subsystem
│   ├── core.ts                  # DragDropCore
│   ├── choices.ts               # DragDropChoices
│   ├── ranking-*.ts             # Ranking-specific D&D
│   ├── engine.ts                # D&D engine
│   └── dom-adapter.ts           # DOM event adapter
│
├── expressions/                 # Expression AST & parser
│   ├── expressions.ts           # Operand classes (Const, Variable, BinaryOperand, etc.)
│   ├── expressionParser.ts      # Generated PEG parser (4855 lines)
│   └── grammar.pegjs            # PEG grammar source (175 lines)
│
├── localization/                # 55+ locale translation files
│   ├── english.ts               # English strings
│   ├── french.ts                # French strings
│   ├── german.ts                # German strings
│   └── ... (50+ more)
│
├── mask/                        # Input masking
│   ├── mask_base.ts             # InputMaskBase
│   ├── mask_pattern.ts          # InputMaskPattern
│   ├── mask_numeric.ts          # InputMaskNumeric
│   ├── mask_datetime.ts         # InputMaskDateTime
│   └── mask_currency.ts         # InputMaskCurrency
│
├── utils/                       # Shared utilities
│   ├── animation.ts             # Animation helpers
│   ├── cssClassBuilder.ts       # CssClassBuilder
│   ├── devices.ts               # Device detection
│   ├── utils.ts                 # General utilities
│   ├── text-area.ts             # TextArea model
│   └── camera.ts                # Camera access utilities
│
├── defaultCss/                  # Default CSS class definitions
├── default-theme/               # Default theme data
├── themes/                      # Theme runtime support
├── themes.ts                    # ITheme interface, theme registration
├── images/                      # SVG icon assets
├── images-v1/                   # Icon set v1
└── images-v2/                   # Icon set v2
```

### Entry Points

The build entry point chain:

```
entries/index.ts                 # Main entry: re-exports core-wo-model + SurveyModel as Model
├── entries/chunks/core-wo-model.ts  # Core exports + UI utilities, SVG, actions, animation
│   └── entries/chunks/model.ts      # ALL model exports (~326 lines of re-exports)
├── entries/i18n.ts              # Localization entry (all locale files)
├── entries/themes.ts            # Themes entry
└── entries/icons.ts             # Icons entry (if separate bundle)
```

---

## 5. Build System

### survey-core

**Dual build:** Webpack (UMD bundles + CSS) + Rollup (FESM/ESM for tree-shaking).

| Build Target | Tool | Config |
|---|---|---|
| Core UMD | Webpack | `webpack.config.js` |
| Core FESM | Rollup | `rollup.config.js` |
| i18n bundles | Webpack + Rollup | `webpack.i18n.config.js` + `rollup.i18n.config.js` |
| Theme bundles | Webpack + Rollup | `webpack.themes.config.js` + `rollup.themes.config.js` |
| Icon bundles | Webpack + Rollup | `webpack.icons.config.js` + `rollup.icons.config.js` |

**Full build command:** `npm run build:all` runs all four build targets sequentially.

### Framework Packages

| Package | Build Tool | Command |
|---|---|---|
| survey-react-ui | Webpack + Rollup | `npm run build` |
| survey-angular-ui | Angular CLI (ng-packagr) | `ng build` |
| survey-vue3-ui | Vite + vue-tsc | `vite build` + type declarations |
| survey-js-ui | Webpack + Rollup | `npm run build` |

### Custom Webpack Plugins

- **`webpack-camel-name.js`** — Replaces `[camelname]` placeholder in output filenames with CamelCase chunk names (e.g., `survey-core` → `SurveyCore`)
- **`webpack-dashed-name.js`** — Replaces `[dashedname]` placeholder, converting dots to dashes

---

## 6. NPM Scripts Reference

### Root Scripts

| Script | Command | Purpose |
|---|---|---|
| `lint` | `eslint . --ext .vue,.js,.jsx,.cjs,.mjs,.ts,.tsx,.cts,.mts --max-warnings=0` | Lint all files across monorepo |
| `lint:fix` | Same with `--fix` | Auto-fix lint issues |
| `pre-push-check` | `npm run test --prefix packages/survey-core` | Run core unit tests (git pre-push hook) |
| `prepare` | `husky install` | Install Husky git hooks |
| `postinstall` | `playwright install chromium` | Install Playwright browser |

### survey-core Scripts

| Script | Purpose |
|---|---|
| `build` | Webpack dev + prod + Rollup |
| `build:i18n` | Build localization bundles |
| `build:themes` | Build theme bundles |
| `build:icons` | Build icon bundles |
| `build:all` | All build targets |
| `watch:dev` | Concurrent Webpack watch + Rollup watch |
| `test` | `karma start --single-run` (QUnit unit tests) |
| `test:watch` | Karma in watch mode |
| `test:postcss` | PostCSS compatibility check on built CSS |
| `doc_gen` | Generate API documentation from source |
| `doc_update` | Push generated docs |
| `release` | `commit-and-tag-version` |

### Framework Package Scripts (common pattern)

Each framework package has this standard set:

| Script | Purpose |
|---|---|
| `build` | Build the package |
| `test` | Unit/markup tests |
| `accessibility-tests` | Playwright a11y tests (interactive UI) |
| `accessibility-tests:ci` | Playwright a11y tests (CI mode, dot reporter) |
| `e2e` | Playwright E2E tests (interactive UI) |
| `e2e:ci` | Playwright E2E tests (CI mode) |
| `scr` | Playwright visual regression tests (interactive UI) |
| `scr:ci` | Playwright visual regression tests (CI mode) |
| `release` | Version bump + git tag |

Framework-specific environment: `cross-env env=react|angular|vue3|survey-js-ui`

---

## 7. TypeScript Configuration

### Root `tsconfig.json`

```json
{
  "compilerOptions": {
    "target": "ES5",
    "module": "ES2015",
    "lib": ["DOM", "ES5", "ES6", "ES2015.Promise"],
    "jsx": "react",
    "moduleResolution": "node",
    "experimentalDecorators": true,
    "noImplicitAny": true,
    "sourceMap": true,
    "paths": {
      "survey-core": ["./src/entries/core.ts"],
      "@coreIconsV1": ["packages/survey-core/src/iconsV1"],
      "@coreIconsV2": ["packages/survey-core/src/iconsV2"]
    }
  }
}
```

### Per-Package TypeScript Configs

| Config File | Purpose |
|---|---|
| `tsconfig.json` | Main compilation |
| `tsconfig.fesm.json` | FESM output (ES2015 modules for tree-shaking) |
| `tsconfig.i18n.json` | Localization file compilation |
| `tsconfig.themes.json` | Theme compilation |
| `tsconfig.icons.json` | Icon bundle compilation |
| `tsconfig.tests.json` | Test compilation |

---

## 8. CI/CD Pipeline

The project uses **Azure DevOps Pipelines** with YAML definitions.

### Main Build: `build-packages.yml` (~925 lines)

**Trigger:** `master` branch pushes (batch mode)
**VM:** Ubuntu 22.04, Node 16.x

**Job dependency chain:**
```
NPMCache → Core → React, Angular, Vue3, JS-UI (parallel) → Tag/Publish
```

**Core job:**
1. Lint all source
2. Install `survey-core` dependencies
3. Bump version from release pipeline artifact
4. `npm run build:all` (core + i18n + themes + icons)
5. Run unit tests
6. PostCSS compatibility check
7. Generate API documentation
8. Publish core build artifact
9. Push generated docs to `surveyjs/service` repo

**Framework jobs (parallel):**
1. Download core build artifact
2. Build UI package
3. Run markup tests
4. Publish to npm feed

### Accessibility Tests: `accessibility-tests.yml` (~346 lines)

**VM:** Windows latest

Build Core → parallel per-framework builds → `accessibility-tests:ci` (Playwright + axe-core)

### Visual Regression Tests: `visual-regression-tests.yml` (~539 lines)

**VM:** Windows latest

Build Core → parallel per-framework builds → `scr:ci` (Playwright screenshot comparison)

---

## 9. Development Setup

### Prerequisites

- Node.js 16.x+
- npm

### Initial Setup

```bash
# Clone the repository
git clone https://github.com/surveyjs/surveyjs.git survey-library
cd survey-library

# Install root dependencies (also triggers playwright install)
npm install

# Install and build core
cd packages/survey-core
npm install
npm run build:all

# Install and build a framework package (e.g., React)
cd ../survey-react-ui
npm install
npm run build
```

### Development Workflow

```bash
# Watch mode for core (auto-rebuilds on changes)
cd packages/survey-core
npm run watch:dev

# Run core unit tests
npm test

# Run core unit tests in watch mode
npm run test:watch

# Run E2E tests for React (interactive)
cd packages/survey-react-ui
npm run e2e

# Run accessibility tests for Angular (CI mode)
cd packages/survey-angular-ui
npm run accessibility-tests:ci
```

### Linting

```bash
# Lint entire repository
npm run lint

# Lint with auto-fix
npm run lint:fix
```

---

## 10. Contribution Conventions

### Git Workflow
- **GitHub Flow:** Fork → branch from `master` → PR
- **Commit convention:** `@commitlint/config-conventional` enforced via `commitlint.config.mjs`
  - Format: `type(scope): description` (e.g., `fix(dropdown): resolve selection bug`)
  - Types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `chore`, `ci`, `build`, `revert`
- **Pre-push hook:** Automatically runs `survey-core` unit tests via Husky
- **Lint-staged:** ESLint runs on all staged `.ts`, `.tsx`, `.js`, `.vue` files

### Code Style
- **Airbnb JavaScript Style Guide** as base
- ESLint with TypeScript, React, and Vue plugins
- Custom `eslint-plugin-surveyjs` for project-specific rules
- Zero warnings policy (`--max-warnings=0`)

### Cross-Framework Requirement
Contributors implementing UI features must provide implementations for **all four frameworks**: React, Angular, Vue 3, and vanilla JS (survey-js-ui).

### Release Process
- Releases use `commit-and-tag-version` (generates CHANGELOG.md, bumps version, creates git tag)
- Release cadence: approximately **weekly**
- Version format: semver (e.g., `2.5.3`)

---

## Related Documentation

| Document | Description |
|---|---|
| [02-ARCHITECTURE-AND-CORE-CONCEPTS.md](02-ARCHITECTURE-AND-CORE-CONCEPTS.md) | Class hierarchy, serialization, event system, public API |
| [03-QUESTION-TYPES-REFERENCE.md](03-QUESTION-TYPES-REFERENCE.md) | All 25 question types with properties |
| [04-SURVEY-MODEL-AND-LIFECYCLE.md](04-SURVEY-MODEL-AND-LIFECYCLE.md) | SurveyModel lifecycle, events, data flow, settings |
| [05-EXPRESSION-AND-CONDITION-SYSTEM.md](05-EXPRESSION-AND-CONDITION-SYSTEM.md) | Expression language, conditions, triggers, calculated values |
| [06-LOCALIZATION-AND-THEMING.md](06-LOCALIZATION-AND-THEMING.md) | Localization system, themes, CSS customization |
| [07-CUSTOM-QUESTION-TYPES.md](07-CUSTOM-QUESTION-TYPES.md) | Custom components, widgets, third-party integration |
| [08-TESTING-GUIDE.md](08-TESTING-GUIDE.md) | Testing infrastructure, patterns, helper utilities |
