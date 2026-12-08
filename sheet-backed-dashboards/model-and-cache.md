# Model and cache

How to turn validated rows into view models, compute aggregates and comparisons, and cache the result without exceeding the Sheets API quotas. This file covers the model stage of the pipeline in [SKILL.md](SKILL.md) and the caching around the fetch stage.

## The transformation layer

Keep the transformation layer in its own module tree (`<model>/`) with no UI imports.

- Write pure functions: rows in, view models out. They do no fetching, read no global state, and take the current time as an argument instead of calling `Date.now()`.
- Write one function per concern (`normalizeItems`, `groupByCategory`, `computeTotals`, `toTableRows`) and compose them in a single `buildDashboardModel(rows, options)`.
- Shape view models for the screen: display-ready labels, numeric fields kept numeric (format at render time), explicit `null` for missing values, and a stable `id`.
- When a source field has changed name or unit over time, read it through one small accessor that tries the current location first and falls back to the old ones, converting units in one place. Remove each fallback once the old data is gone, because fallbacks pile up.
- Turning identifiers into labels (`snake_case` to Title Case, with an acronym table) belongs in this layer and gets unit tests.
- Keep derived formulas in a registry of `{ id, label, direction, format, compute }` entries so tables, charts, and exports share one definition.
- Build the model once per data version and pass it down. [lists-and-tables.md](lists-and-tables.md) covers memoization.

Test this layer with plain unit tests and small fixtures that include ugly cases: empty cells, duplicate ids, text in number columns, ragged rows, unknown enum values, and a header renamed to an alias.

## Derived and aggregated data

- Compute aggregates in the browser, inside the model layer, for a few thousand rows. Beyond that, precompute them on the server or in a sync job.
- Label which total you show ("Total for current filters" or "Total, all rows"). A total that ignores the active filters without saying so confuses readers.
- For each aggregate, define whether a null counts as zero, is skipped, or makes the result unavailable. An average divides by the number of non-null values.
- Group in one pass with a `Map` keyed by a normalized key. A separate `filter` call per group turns into quadratic work (cost that grows with the square of the row count).
- Guard ratios and percentages against division by zero: return `null` and render the missing-value placeholder.
- Compute fields that depend on the whole dataset (rank, percentile, z-score, share of total) after validation and before sorting, and store them on the view model so sort and filter can use them.
- If users can define computed columns, parse their formulas with a small expression parser or a sandboxed evaluator. Building functions from user text with `eval` or `new Function` runs arbitrary code in the page, which is unsafe even in an internal tool.
- Pairwise statistics (correlations, matrices) cost rows times columns squared. Compute them once per data version, memoize them, and move them to a Web Worker (a background thread) if the sheet grows.

## Comparing two versions of the data

Dashboards often compare this week with last week, current with a reference, or scenario A with scenario B.

- Define the comparison as data: `{ current, reference }` pairs produced by one function that joins on stable ids.
- Join only comparable things. If two snapshots differ in schema, unit, or scope, mark the pair "not comparable" and say why.
- Offer an automatic reference (the previous snapshot or a pinned default) and a manual override. Show which one is active and what happens to rows that do not match it.
- Default to an explicit, pinned reference and let the user opt into "latest". A "latest" default makes numbers change while people read them.
- Give each metric metadata: a direction (higher is better, lower is better, or neutral), a format, and a tolerance. Delta color and wording come from that metadata, not from the sign alone.
- Compute absolute and relative change. Relative change against a zero or null reference is `null`.
- Treat differences inside the tolerance as "same", so floating-point noise does not color everything red or green.
- Sort by absolute delta with unavailable deltas last to show what changed most.
- Cap the number of items compared at once (three or four read well) and enforce the cap in the URL parser too.
- Show both values next to the delta, never the delta alone.
- Show rows present on one side only as added or removed, not as zero.

## Caching, refresh, and rate limits

Use a server-state cache, such as TanStack Query or router loader caching, instead of hand-written fetch effects.

- Put every input that changes the result in the query key: sheet id, range, and any server-side filters, as stable, serializable values.
- Set `staleTime` (how long cached data counts as fresh) from how often the sheet changes: 30 to 60 seconds for a sheet people edit all day, several minutes for a weekly report.
- Turn off refetch-on-window-focus for heavy payloads, or every tab switch reloads everything.
- Gate a query with `enabled` while required inputs are missing, so it never fires a request that must come back empty.
- Pass the abort signal to `fetch` so superseded requests are cancelled.
- Keep the previous data on screen while a new query loads (`placeholderData: keepPreviousData`) so tables do not flash empty when filters or pages change.
- Retry network errors and 5xx responses with exponential backoff and jitter (growing, randomized waits). Do not retry 4xx responses, which include auth failures. Show a manual Retry button in every error state.
- Persisting user preferences (column visibility, saved filters) in local storage is fine. Version the storage key, validate what you read with a schema, and fall back to defaults on a mismatch.

The Sheets API enforces read quotas per project and per user. Check the current numbers in Google's documentation; they have been in the low hundreds of reads per minute per project and far lower per user [Unverified: confirm against the current quota page]. A dashboard where each browser calls the API reaches them quickly, so:

- Fetch on the server and cache the parsed result in memory or a small store for 30 to 300 seconds. All viewers share one upstream call.
- Read several ranges with one `batchGet` call.
- When the file's modified time is available from file metadata, check it first and skip the refetch when nothing changed.
- On HTTP 429 (too many requests), back off, serve the last good copy, and show "data as of HH:MM".

Always display a "last updated" time and a Refresh button. Readers trust a dashboard more when they can see how fresh it is.

A query options function for the server function in [ingestion.md](ingestion.md):

```ts
// <queries>/items.ts
import { queryOptions } from '@tanstack/react-query';
import { getItems } from '<server>/sheet';

export const itemsQueryOptions = () =>
  queryOptions({
    queryKey: ['items', 'sheet'],
    queryFn: () => getItems(),
    staleTime: 60_000,
    refetchOnWindowFocus: false,
  });
```
