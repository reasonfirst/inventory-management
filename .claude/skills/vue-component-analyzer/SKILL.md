---
name: vue-component-analyzer
description: Analyze Vue 3 components in client/src for performance problems, missed code reuse, and violations of this repo's frontend conventions (i18n, shared filters, currency helpers, loading/error states), and report ranked findings with file:line and a suggested fix. Use this skill whenever the user asks to review, audit, analyze, refactor, clean up or optimize a .vue file or the views/components folder, asks why a page is slow or inconsistent with the others, or wants to know what to improve in the frontend, even if they don't say "analyze".
---

# Vue Component Analyzer

Produce a ranked, evidence-based report on one or more Vue components. The report is the deliverable: do not edit files. The user decides what to fix, and a fix proposal they can trust is worth more than a change they have to review blind.

## Scope

- **Input**: a single `.vue` file, several files, or a folder (usually `client/src/views/` or `client/src/components/`).
- For a folder, analyze every `.vue` file in it, then add a short cross-file section for patterns repeated across files (that is where most reuse findings come from).

## Workflow

1. **Load the conventions.** Read `references/checklist.md`. It lists what to check and the shared code that already exists in this repo. Then confirm the shared code still matches: list `client/src/composables/` and `client/src/utils/` and skim their exports, because a finding that recommends a helper which no longer exists is worse than no finding.
2. **Read each component fully**: template, script and style. Note line numbers as you go; every finding needs one.
3. **Compare against a reference page when judging repo conventions.** `client/src/views/Orders.vue` and `Dashboard.vue` show the intended patterns (useI18n, useFilters, watch on filters, loading/error states). Checking against real code keeps findings grounded in this codebase rather than generic Vue advice.
4. **Verify before reporting.** For each candidate finding, re-read the exact lines. Drop it if the code already handles it elsewhere (e.g. a timer that is cleared in `onUnmounted`, a hardcoded string that is a brand name, a `v-for` over a static list where index keys are harmless). A short, correct report beats a long, noisy one.
5. **Write the report** in the format below.

## Severity

Rank by user impact, not by how easy the fix is:

- **High**: visible wrong behavior. Wrong numbers or currency, untranslated UI in Japanese, filters ignored, memory leaks from listeners or timers, broken reactivity.
- **Medium**: performance or maintainability cost the user will feel soon. Heavy work in methods called from the template, duplicated logic across files, missing loading or error state.
- **Low**: style and consistency. Options API remnants, debug `console.log`, naming.

## Report format

Use this structure:

```markdown
# Vue component analysis: <file or folder>

**Summary**: <n> findings (<h> high, <m> medium, <l> low). <one sentence on the most important issue>

## Findings

| # | Severity | Category | Location | Issue | Suggested fix |
|---|----------|----------|----------|-------|---------------|
| 1 | High | Repo rule: currency | views/X.vue:63 | Prints `currencySymbol` + raw USD value, so JPY shows dollar amounts | Use `formatCurrencyWithDecimals(value, currentCurrency.value, 2)` from `utils/currency.js` |

## Cross-file patterns
<only for multi-file runs: repeated code that should move to a composable or util, with every location>

## Not flagged
<one line each for things you checked and deliberately did not flag, so the reader knows they were considered>
```

Categories: `Performance`, `User flow`, `Reuse`, `Repo rule: i18n`, `Repo rule: filters`, `Repo rule: currency`, `Repo rule: states`, `Repo rule: Composition API`.

Keep the suggested fix concrete: name the helper, composable or Vue API to use, and show a one-line snippet when it removes ambiguity.
