# Accessibility and testing

How to make dashboard tables and charts usable with a keyboard and a screen reader, and how to test the pipeline from parser to browser. Read it when building or reviewing table markup, controls, or the test suite.

## Accessibility

- Use real table markup for tabular data (`table`, `thead`, `tbody`, `th` with `scope`, `td`) and add a `caption` or `aria-label`.
- Put each sortable header's control in a `button` with an accessible name, and set `aria-sort` on the `th` (`ascending`, `descending`, or `none`). A click handler on a bare `th` cannot be reached by keyboard.
- Give icon-only buttons (sort, expand, page controls) an `aria-label`.
- Give clickable rows a real link or button inside them, or `tabIndex` plus key handlers and a visible focus ring. A whole-row click target alone fails keyboard users.
- In virtualized tables, set `aria-rowcount` and `aria-rowindex`, keep focus when rows unmount, and provide another way to reach any record (search, filter, or export).
- Never use color as the only signal for good, bad, or selected. Add an icon, text, or a sign.
- Meet contrast ratios of 4.5 to 1 for body text and 3 to 1 for large text and UI boundaries, as the Web Content Accessibility Guidelines (WCAG) 2.2 level AA require.
- After a page change or a filter, keep focus on the control that triggered it and announce the new result count in a live region.
- Respect `prefers-reduced-motion` for transitions and chart animations.
- Make controls on dense toolbars about 40 px tall and wide for touch.
- Add an accessibility lint rule (such as `eslint-plugin-jsx-a11y`) and an automated axe scan in the end-to-end suite. Automated tools catch only part of the problems, so also tab through each page once per release.

A sortable header:

```tsx
<th scope="col" aria-sort={sort === 'asc' ? 'ascending' : sort === 'desc' ? 'descending' : 'none'}>
  <button type="button" onClick={toggleSort}>
    Price (USD)
    <SortIcon direction={sort} aria-hidden="true" />
  </button>
</th>
```

## Testing

Test in layers, with most of the value in the fast ones.

- **Unit tests for the parse and model stages.** Cover header mapping, coercion, validation, grouping, aggregation, deltas, sorting, and URL parse and serialize. Use table-driven cases (one test body run over a list of inputs and expected outputs) and builder helpers that create a valid row with overrides, so each test states only what it cares about.
- **Component tests.** Mount a table or panel with mocked data and providers, and mock the network at the fetch boundary. Cover the empty, loading, error, partial, and large-data states, keyboard sorting, and the pagination controls.
- **End-to-end tests** with a browser driver such as Playwright. Cover a few journeys across the whole stack: load the dashboard, filter, sort, paginate or scroll, change the comparison, reload from the URL and confirm the same view, and export a file and check its headers.
- **Contract tests between fetch and parse.** Keep a small, anonymized sample of the sheet response and assert that the parser still accepts it. Add a scheduled check that reads the real sheet's headers and fails when a required header disappears.

End-to-end practices:

- Make end-to-end tests block the merge. A suite that can fail without stopping a merge gets ignored within weeks. Run it on every pull request against the main branch, and add a nightly run on main to catch drift in the real sheet and real services.
- Keep the suite reliable enough to block: wait on conditions (an element, a response, a network-idle signal) instead of fixed sleeps, avoid forced clicks, and select elements by accessible role or a stable `data-testid`.
- Seed deterministic data with a dedicated test sheet or a mocked sheet API serving a fixed fixture. Tests against a live, editable sheet fail for reasons unrelated to the code.
- Sign in once in a setup step and reuse the saved browser state across specs.
- Keep specs short with page objects or helper modules for tables and filters, and put reusable assertions (a table's total equals the sum of its rows) in shared helpers.
- Run specs in parallel shards, serialize runs that share one backend, keep retries at one or two in CI, and treat any pass that needed a retry as a flaky test to fix.
- Keep traces, screenshots, and video of failures as CI artifacts.
- Forbid focused tests (`test.only`) in CI.
- Run an axe accessibility check on the main views.
- Add a performance smoke test: load a large fixture (for example 5,000 rows), and assert the first render time and that the DOM node count stays under a ceiling.

Run locally what CI runs. A full local end-to-end pass before handing work over catches the failures unit tests cannot.

A builder helper for unit tests:

```ts
// <model>/__tests__/builders.ts
import type { ItemRow } from '<sheet>/parse';

let seq = 0;
export const buildItem = (overrides: Partial<ItemRow> = {}): ItemRow => ({
  id: `item-${++seq}`,
  name: 'Widget',
  category: 'tools',
  price: 10,
  quantity: 1,
  updatedAt: '2026-01-15T00:00:00.000Z',
  ...overrides,
});
```
