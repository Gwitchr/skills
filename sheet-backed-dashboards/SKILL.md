---
name: sheet-backed-dashboards
description: Build or review a data-heavy dashboard whose source of truth is a Google Sheet (or any human-edited spreadsheet or CSV export). Covers a fetch, parse, model, render pipeline; server-side ingestion with header-to-schema mapping and per-row validation that keeps empty cells null; stable row ids; a pure transformation layer; shared server caching under Sheets API quotas; choosing a plain list, pagination, or virtualization by row and cell counts; headless tables (typed sorting with nulls last, filters, sticky headers, frozen columns, number formatting, CSV formula-injection guards); validated URL state; loading, empty, error, partial, and stale states; accessibility; tests with blocking end-to-end runs; and a checklist. Framework-agnostic, with TanStack examples. Use when starting a dashboard fed by a spreadsheet, when a sheet edit breaks the page, when a table gets slow, when someone asks "should I paginate or virtualize", or when reviewing such a dashboard.
---

# sheet-backed-dashboards

This skill covers how to build a dashboard that reads its data from a Google Sheet that people keep editing, and how to keep it correct and fast as the sheet grows. It is for anyone writing or reviewing the fetch code, the data model, the tables and charts, or the tests of such a dashboard.

TRIGGER when: a new dashboard, report page, or internal tool reads a Google Sheet, a CSV export, or a publish-to-web link; a renamed column or a pasted value breaks the page; a table with thousands of rows feels slow; someone asks whether to paginate or virtualize; or a review touches sheet ingestion, table code, or dashboard state.

> **Stack assumed.** TypeScript with `strict`. A runtime schema library (Zod v4 in the examples). A framework with server-only code, such as route loaders or server functions: the examples use TanStack Start (`createServerFn`, validated search params), and the same shape fits Remix, Next.js, or a small API server in front of a single-page app. TanStack Query v5, TanStack Table v8, and TanStack Virtual v3 are the example libraries, as of 2026-12-07. Each rule states the principle first, so a different library only changes the API names.

> **Notation.** `<sheet>/`, `<model>/`, `<server>/`, and `<routes>/` are placeholder paths; resolve them to the project's layout. `Item` stands for whatever one sheet row represents. Numeric thresholds are starting points to measure against, not limits.

> **Precedence.** The project's own rules win: `AGENTS.md` or `CLAUDE.md`, lint configs, `tsconfig`, and framework conventions. Note a deviation in the pull request description when it helps the reviewer.

> **Related skills.** `zod-prisma-tanstack` owns query-key factories and server entry points, `smart-tanstack-query` owns what happens to the cache after a write, and `components-hierarchy` owns component structure and styling. This skill owns the sheet-specific pipeline and the dashboard's list, table, state, and test patterns.

## The pipeline

A sheet is a database that people edit by hand, with no schema, no types, no constraints, and no stable ids. People rename columns, leave cells empty, paste text into number columns, and insert rows in the middle. A dashboard that trusts the sheet breaks the first time someone tidies it, so the code treats sheet data as untrusted input and moves it through four stages:

1. **Fetch.** Get raw cell values (strings, numbers, empty cells) from the sheet, on the server.
2. **Parse.** Map headers to a schema, validate and coerce each row, and collect the problems.
3. **Model.** Normalize, derive fields, group, and aggregate into view models (objects shaped for one screen).
4. **Render.** Tables, charts, and filters that read view models only.

Each stage is a plain function with a typed input and a typed output. The UI never sees a raw cell and never knows the sheet exists, so every stage except render runs in unit tests without a browser, and the source can later move to a database or an API without touching components.

## Topics

Read a topic file only when the task touches that topic. This file holds the core rules, the list-size decision, and the checklist.

| Topic | Covers | File |
|---|---|---|
| Ingestion | Fetch options, header mapping, validation and coercion, stable ids | [ingestion.md](ingestion.md) |
| Model and cache | Transformation layer, aggregates, comparisons, caching, quotas | [model-and-cache.md](model-and-cache.md) |
| Lists and tables | List vs pagination vs virtualization, tables, charts, performance | [lists-and-tables.md](lists-and-tables.md) |
| URL and UI states | URL as state, loading, empty, error, partial, and stale screens | [url-and-ui-states.md](url-and-ui-states.md) |
| Accessibility and testing | Table semantics, keyboard and screen reader support, test layers | [accessibility-and-testing.md](accessibility-and-testing.md) |

## Core rules

**Ingestion.** Fetch on the server and keep the sheet id and credentials out of the browser bundle. Map headers to a schema in code through an alias table, never by column position, and stop with an error that names any missing required header. Validate every row at runtime, keep empty cells as `null` (never `0` or `""`), and return valid rows plus a list of problems with sheet row numbers. Give rows stable ids from an id column or a hash of named key columns; row numbers change when someone sorts the sheet.

**Transformation layer.** Keep it in its own module tree with no UI imports. Write pure functions (rows in, view models out, no fetching, no hidden `Date.now()`), one per concern, composed in a single `buildDashboardModel(rows, options)`. Keep numbers numeric and format them at render time. Define null handling and divide-by-zero behavior for every aggregate, and keep metric definitions (label, format, direction, formula) in one registry that tables, charts, and exports share.

**Caching.** Use a server-state cache (TanStack Query or router loader caching) instead of hand-written fetch effects. Put every input that changes the result in the query key, and set `staleTime` (how long cached data counts as fresh) from how often the sheet changes. Cache the parsed sheet on the server for 30 to 300 seconds so all viewers share one upstream call, which keeps the dashboard under the Sheets API read quotas. On a rate-limit error, serve the last good copy. Always show a "last updated" time and a Refresh button.

**Lists, pagination, and virtualization.** Pick the simplest approach that stays responsive on a mid-range laptop with CPU throttling, using the table below.

| Rows | Cells (rows x columns) | Approach |
|---|---|---|
| Up to 200 | Up to about 2,000 | Plain render |
| 200 to 1,000 | Up to about 10,000 | Plain render with memoized rows; client pagination if it feels slow |
| 1,000 to 10,000 | 10,000 to 100,000 | Client pagination or virtualization |
| Over 10,000, or a payload over a few MB | Any | Server-side filter, sort, and pagination |

Virtualization (rendering only the rows in view) breaks browser find, printing, and select-all for off-screen rows, and needs extra work for screen readers. Choose it only when users scroll continuously through one long ordered list; choose pagination when they search, sort, and scan. [lists-and-tables.md](lists-and-tables.md) has the deciding questions and the tradeoff table.

**Tables.** Use a headless table library (one that manages sorting, filtering, and pagination state and leaves the markup to you). Keep `columns` and `data` references stable and pass `getRowId` from the stable id. Sort on typed values, put nulls last in both directions, and break ties by row id. Filter, then sort, then paginate. Right-align numbers, format them with `Intl.NumberFormat`, and use one placeholder for missing values.

**URL state.** Put anything a user would share, bookmark, or restore with the back button in the URL: filters, search, sort, page, selected row id, and compared versions. Validate search params with a schema on the way in, omit defaults, and treat the URL as the only source of truth for that state.

**UI states.** Design every state as its own screen: idle (inputs incomplete, no fetch), loading (skeleton rows at final size), refreshing (data stays visible), empty (say whether the sheet has no rows or the filters removed them all), partial (valid rows plus a banner linking to the problem rows), error (plain cause, last good data if any, a Retry button), and stale (cached data with "data as of 10:42, refresh failed").

**Accessibility.** Use real table markup with a caption. Put sortable headers in a `button` with `aria-sort` on the `th`. Never use color as the only signal for good, bad, or selected. Announce result counts in a polite live region, and give virtualized tables `aria-rowcount` and `aria-rowindex`.

**Testing.** Unit-test the parse and model stages with ugly fixtures (empty cells, duplicate ids, text in number columns, ragged rows, a renamed header). Add component tests for every UI state and end-to-end tests for the main journeys against a fixed fixture, never a live sheet. Make end-to-end tests block the merge in continuous integration (CI).

## Checklist

Ingest
- [ ] The fetch runs on the server, and credentials stay out of the bundle.
- [ ] Headers map to a schema through aliases, and a missing required header gives a clear error.
- [ ] Every row is validated, empty cells stay `null`, and dates and numbers have explicit rules.
- [ ] Rows have stable ids, and duplicates are reported.
- [ ] Invalid rows are listed with sheet row numbers.

Model
- [ ] The transformation layer is pure, has no UI imports, and is unit-tested with ugly fixtures.
- [ ] Aggregates define null handling and divide-by-zero behavior.
- [ ] Derived fields and metric metadata live in one registry.

Fetch and cache
- [ ] Query keys cover every input, and `staleTime` matches how often the sheet changes.
- [ ] A shared server cache protects the quota, and a rate-limit error serves the last good data.
- [ ] "Last updated" and Refresh are visible.

Lists and tables
- [ ] The list approach was chosen from the threshold table and measured with CPU throttling.
- [ ] `columns`, `data`, and `getRowId` are stable.
- [ ] Sorting uses typed values, nulls last, and a row-id tiebreaker.
- [ ] Filters show removable chips, a result count, and Clear all.
- [ ] The sticky header works, and frozen columns have fixed widths and opaque backgrounds.
- [ ] Numbers are right-aligned and formatted with `Intl`, and missing values share one placeholder.
- [ ] Server pagination, if used, has a capped page size, a deterministic order, and a total or a has-more flag.
- [ ] CSV exports neutralize cells that start with `=`, `+`, `-`, or `@`.

State and UX
- [ ] Shareable state is in the URL, validated, with defaults omitted.
- [ ] Idle, loading, refreshing, empty, partial, error, and stale states are all designed.
- [ ] Comparisons use a pinned reference and mark pairs that are not comparable.
- [ ] Charts have titles, units, text alternatives, and color-blind-safe palettes.

Quality
- [ ] Table markup is semantic, with `aria-sort`, labels, and keyboard access.
- [ ] Color is never the only signal.
- [ ] Unit, component, and end-to-end layers exist, and end-to-end tests block the merge, run on fixed data, and keep traces on failure.
- [ ] A large-fixture performance smoke test guards render time and DOM size.

## Anti-patterns

- ❌ Indexing sheet cells by column position, so a new column breaks everything.
- ❌ A generic coercion helper that turns empty cells into zero and changes averages and totals without anyone noticing.
- ❌ Dropping invalid rows with no report.
- ❌ Row numbers used as ids.
- ❌ Every browser fetching the sheet directly, which hits quotas and puts credentials in the bundle.
- ❌ Formatting values in the model layer, then sorting or aggregating the strings.
- ❌ Sorting only the visible page when pagination is server-side.
- ❌ Offset pagination without a deterministic tiebreaker, so rows repeat or vanish between pages.
- ❌ Virtualizing 300 rows, or rendering 5,000 rich rows with neither pagination nor virtualization.
- ❌ State mirrored between the URL, a store, and component state with sync effects.
- ❌ A comparison that defaults to "latest", so numbers change while people read them.
- ❌ Evaluating user-entered formulas with `eval` or `new Function`.
- ❌ An error shown only in a toast, or silent retries with no Retry button.
- ❌ End-to-end tests that are optional in CI, use fixed sleeps, or depend on a live sheet.
