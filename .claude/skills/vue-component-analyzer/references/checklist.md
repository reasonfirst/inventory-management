# Checklist and shared code

## Shared code that already exists

Recommend these before suggesting anything new.

| Need | Use | Notes |
|------|-----|-------|
| Translated text | `const { t } = useI18n()` from `composables/useI18n.js` | Keys live in `locales/en.js` and `locales/ja.js`; both must get the key |
| Product, customer, warehouse names | `translateProductName`, `translateCustomerName`, `translateWarehouse` from `useI18n` | |
| Current language / currency | `currentLocale`, `currentCurrency` from `useI18n` | |
| Money | `formatCurrency(amount, currency)` and `formatCurrencyWithDecimals(amount, currency, decimals)` from `utils/currency.js` | Data is stored in USD; these convert to JPY. `convertAmount` converts without formatting |
| Global filters | `useFilters()` from `composables/useFilters.js`: `selectedPeriod`, `selectedLocation`, `selectedCategory`, `selectedStatus`, `getCurrentFilters()` | Pages pass `getCurrentFilters()` to `api.*` and `watch` the four refs to reload |
| API calls | `api` from `client/src/api.js` | Components should not call axios directly |

## Performance

- Derived data computed in a method that the template calls (runs every render) instead of a `computed`.
- `v-for` keyed by index, or with no key, on lists that change (filtered, sorted, appended). Use a stable id such as `sku`, `id`, `order_number`.
- `v-if` and `v-for` on the same element.
- `v-if` on something toggled often (tabs, dropdowns) where `v-show` avoids re-mounting.
- `setInterval`, `setTimeout`, `addEventListener` or observers without cleanup in `onUnmounted`.
- Watchers that fire API calls on every keystroke or slider move without debounce.
- Large static data declared inside `setup()` (recreated per instance) instead of module scope.

## Reuse

- The same function in several files, typically `formatDate`, currency formatting, or status-to-badge-class maps. Suggest a util or composable and list every location.
- Local re-implementations of shared code from the table above, e.g. a local `currencySymbol` computed plus `toLocaleString()` instead of the currency helpers.
- A composable called inside a function rather than once at the top of `setup()` (e.g. `useI18n()` inside `formatDate`).
- Template blocks over ~100 lines or script over ~150 lines with a distinct responsibility that could become a component.

## User-flow correctness

Category `User flow`. These are easy to miss when reading code top to bottom, so walk through what the user does on the page:

- Out-of-order async responses: a slower, older request overwriting a newer one (filters changed quickly, slider dragged). Suggest a request counter or `AbortController`.
- Actions enabled while the screen shows stale data, e.g. a submit button usable during a debounce window or while a reload is in flight.
- Repeat submission: a create/submit action that can be clicked again after success and produces duplicates.
- Empty states that give the wrong reason (e.g. "budget too small" when there is simply nothing to show).
- A refresh failure that replaces the whole page with the error view instead of showing an inline error the user can recover from.

## Repo rules

- **i18n**: user-visible strings hardcoded in the template or script (titles, labels, button text, `alert`/error messages, chart titles) instead of `t('...')`. Product/customer names shown raw instead of through the translate helpers.
- **Currency**: any `currencySymbol + value` or `'$' + value` pattern. It shows the dollar amount with a yen sign in Japanese. This is a real bug in this codebase, so rank it High.
- **Filters**: a data page that loads once on mount and does not use `useFilters` / `getCurrentFilters()` or watch the filter refs, so the global filter bar has no effect.
- **States**: async loads without `loading` and `error` refs and the `v-if="loading"` / `v-else-if="error"` / `v-else` template pattern.
- **Composition API**: Options API (`data()`, `methods:`, `computed:` objects, `mounted()`), or a mix of both, in one component. The repo's prescribed style is `export default { name, setup() { ... return {...} } }` (see `client/CLAUDE.md`), and every view uses it. Do not recommend converting to `<script setup>`; that contradicts the project convention and would make one file the odd one out.
- **Debug output**: `console.log` left in components (`console.error` in a catch block is fine).
