# MCP Tools — Theming & Appearance

> **Category:** Applying themes, customizing CSS variables, and configuring visual appearance.
> **Sources:** `packages/survey-core/src/survey.ts`, `packages/survey-core/src/defaultCss/defaultCss.ts`.

---

## Tool Summary

| # | Tool Name | Description |
|---|-----------|-------------|
| 1 | `apply_theme` | Apply a full theme to the survey |
| 2 | `get_theme_info` | Get current theme and available themes |
| 3 | `set_css_variables` | Set individual CSS custom properties |

---

## Theming Architecture

SurveyJS theming has two layers:

1. **CSS class names:** Defined in `surveyCss` object (defaultCss.ts line 1). Each theme provides a mapping from logical roles (e.g., `root`, `title`, `question.content`) to CSS class names.

2. **CSS custom properties (variables):** Set via `applyTheme()` or directly on `cssVariables`. Control colors, fonts, spacing, border-radius, etc.

The `ITheme` interface (from `survey.ts`) defines:
- `cssVariables`: CSS custom properties object
- `backgroundImage`, `backgroundImageFit`, `backgroundImageAttachment`, `backgroundOpacity`
- `isPanelless`: compact mode flag
- `header`: advanced header configuration
- Standard survey properties (colors, fonts, etc.)

---

## Tool Definitions

### 1. `apply_theme`

**Description:** Applies a complete theme to the survey. Can use a predefined theme or a custom theme object.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "surveyId": { "type": "string" },
    "theme": {
      "type": "object",
      "description": "Theme object implementing ITheme interface.",
      "properties": {
        "cssVariables": {
          "type": "object",
          "description": "CSS custom properties. Keys are CSS variable names.",
          "additionalProperties": { "type": "string" }
        },
        "backgroundImage": { "type": "string", "description": "URL for background image." },
        "backgroundImageFit": {
          "type": "string",
          "enum": ["auto", "contain", "cover", "fill", "tile"],
          "description": "Background image sizing."
        },
        "backgroundImageAttachment": {
          "type": "string",
          "enum": ["scroll", "fixed"],
          "description": "Background image scroll behavior."
        },
        "backgroundOpacity": {
          "type": "number",
          "minimum": 0,
          "maximum": 1,
          "description": "Background opacity."
        },
        "isPanelless": {
          "type": "boolean",
          "description": "If true, renders in compact panelless mode."
        }
      }
    }
  },
  "required": ["theme"]
}
```

**SurveyJS API Mapping:**
```typescript
// Source: packages/survey-core/src/survey.ts, line 8662
survey.applyTheme(theme);

// applyTheme iterates theme keys and sets matching survey properties.
// Handles special cases:
//   - isPanelless → survey.isCompact (line 2529)
//   - cssVariables → survey.cssVariables (line 2507)
//   - header → creates Cover object for advanced header
// Then calls themeChanged(theme) — line 8686
// themeChanged propagates to all questions via question.themeChanged(theme)
```

**Example Call:**
```json
{
  "tool": "apply_theme",
  "arguments": {
    "theme": {
      "cssVariables": {
        "--sjs-primary-backcolor": "#1976D2",
        "--sjs-primary-backcolor-light": "rgba(25, 118, 210, 0.1)",
        "--sjs-primary-backcolor-dark": "#1565C0",
        "--sjs-primary-forecolor": "#FFFFFF",
        "--sjs-base-unit": "8px",
        "--sjs-corner-radius": "4px",
        "--sjs-font-size": "16px",
        "--sjs-font-family": "'Inter', sans-serif",
        "--sjs-general-backcolor": "#FFFFFF",
        "--sjs-general-backcolor-dim": "#F3F3F3",
        "--sjs-general-forecolor": "#161616",
        "--sjs-general-forecolor-light": "rgba(0, 0, 0, 0.45)",
        "--sjs-shadow-small": "0px 1px 2px rgba(0, 0, 0, 0.15)",
        "--sjs-shadow-medium": "0px 2px 6px rgba(0, 0, 0, 0.1)",
        "--sjs-border-default": "rgba(0, 0, 0, 0.16)",
        "--sjs-border-light": "rgba(0, 0, 0, 0.09)"
      },
      "backgroundImage": "",
      "backgroundOpacity": 1,
      "isPanelless": false
    }
  }
}
```

**Common CSS Variables:**

| Variable | Purpose | Example |
|----------|---------|---------|
| `--sjs-primary-backcolor` | Primary accent color | `#1976D2` |
| `--sjs-primary-backcolor-light` | Primary color light variant | `rgba(25, 118, 210, 0.1)` |
| `--sjs-primary-backcolor-dark` | Primary color dark variant | `#1565C0` |
| `--sjs-primary-forecolor` | Text on primary background | `#FFFFFF` |
| `--sjs-general-backcolor` | Main background | `#FFFFFF` |
| `--sjs-general-backcolor-dim` | Dimmed background areas | `#F3F3F3` |
| `--sjs-general-forecolor` | Main text color | `#161616` |
| `--sjs-general-forecolor-light` | Secondary text color | `rgba(0,0,0,0.45)` |
| `--sjs-base-unit` | Base spacing unit | `8px` |
| `--sjs-corner-radius` | Border radius | `4px` |
| `--sjs-font-size` | Base font size | `16px` |
| `--sjs-font-family` | Font family | `"Inter", sans-serif` |
| `--sjs-shadow-small` | Small shadow | `0px 1px 2px ...` |
| `--sjs-shadow-medium` | Medium shadow | `0px 2px 6px ...` |
| `--sjs-border-default` | Default border color | `rgba(0,0,0,0.16)` |
| `--sjs-border-light` | Light border color | `rgba(0,0,0,0.09)` |
| `--sjs-editor-background` | Input background | `rgba(0,0,0,0.04)` |

---

### 2. `get_theme_info`

**Description:** Returns the current theme configuration and available theme types.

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
// themeVariables getter — line 2508
const currentVariables = survey.themeVariables;

// isCompact — line 2529
const isCompact = survey.isCompact;

// backgroundImage — line 2547
const bgImage = survey.backgroundImage;

// Source: packages/survey-core/src/defaultCss/defaultCss.ts, line 1
// surveyCss.getAvailableThemes() — returns available theme names
const availableThemes = surveyCss.getAvailableThemes?.() || Object.keys(surveyCss);
```

**Example Result:**
```json
{
  "currentCssType": "default",
  "isCompact": false,
  "backgroundImage": "",
  "cssVariables": {
    "--sjs-primary-backcolor": "#1976D2",
    "--sjs-general-backcolor": "#FFFFFF"
  },
  "availableThemes": ["default"]
}
```

---

### 3. `set_css_variables`

**Description:** Sets individual CSS custom properties without replacing the entire theme.

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "surveyId": { "type": "string" },
    "variables": {
      "type": "object",
      "description": "CSS variable name-value pairs.",
      "additionalProperties": { "type": "string" }
    }
  },
  "required": ["variables"]
}
```

**SurveyJS API Mapping:**
```typescript
// Apply theme with only the specified variables merged
// Source: packages/survey-core/src/survey.ts, line 8662
const currentVars = survey.themeVariables;  // line 2508
const mergedVars = { ...currentVars, ...variables };
survey.applyTheme({ cssVariables: mergedVars });
```

**Example Call:**
```json
{
  "tool": "set_css_variables",
  "arguments": {
    "variables": {
      "--sjs-primary-backcolor": "#E91E63",
      "--sjs-primary-backcolor-dark": "#C2185B",
      "--sjs-corner-radius": "12px"
    }
  }
}
```

---

## CSS Class Structure

The `surveyCss` object (defaultCss.ts) maps logical roles to CSS class names. The default theme uses `sd-` prefixed classes. Key sections:

| Section | Description | Example Classes |
|---------|-------------|-----------------|
| `root` | Survey root container | `sd-root-modern` |
| `body` | Survey body | `sd-body` |
| `page` | Page container | `sd-page` |
| `question` | Question wrapper | `sd-question`, `sd-question__content` |
| `panel` | Panel container | `sd-panel`, `sd-panel__content` |
| `navigation` | Navigation buttons | `sd-btn`, `sd-navigation__complete-btn` |
| `boolean` | Boolean question | `sd-boolean`, `sd-boolean__switch` |
| `checkbox` | Checkbox question | `sd-checkbox`, `sd-checkbox__item` |
| `dropdown` | Dropdown question | `sd-dropdown` |
| `matrix` | Matrix question | `sd-matrix`, `sd-matrix__cell` |
| `rating` | Rating question | `sd-rating`, `sd-rating__item` |
| `ranking` | Ranking question | `sd-ranking`, `sd-ranking-item` |

> **Source:** Full CSS mapping in `packages/survey-core/src/defaultCss/defaultCss.ts`, lines 13–953.

---

## Source Code References

| API | File | Line |
|-----|------|------|
| `survey.applyTheme(theme)` | `packages/survey-core/src/survey.ts` | 8662 |
| `survey.themeChanged(theme)` | `packages/survey-core/src/survey.ts` | 8686 |
| `survey.themeVariables` | `packages/survey-core/src/survey.ts` | 2508 |
| `survey.cssVariables` | `packages/survey-core/src/survey.ts` | 2507 |
| `survey.css` | `packages/survey-core/src/survey.ts` | 1338 |
| `survey.isCompact` | `packages/survey-core/src/survey.ts` | 2529 |
| `survey.backgroundImage` | `packages/survey-core/src/survey.ts` | 2547 |
| `surveyCss` | `packages/survey-core/src/defaultCss/defaultCss.ts` | 1 |
| `defaultCss` | `packages/survey-core/src/defaultCss/defaultCss.ts` | 13 |
