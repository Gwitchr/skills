# URL and UI states

How to keep shareable dashboard state in the URL, and how to design the loading, empty, error, partial, and stale screens. Read it when adding a filter, a sort, a tab, or a comparison picker, or when building any screen that waits on data.

## URL as state

Put anything a user would share, bookmark, or restore with the back button in the URL: filters, search text, sort, page, selected row id, compared versions, grouping, and tab. Keep transient UI (hover, open menus), large blobs, and secrets out of it.

- Validate on the way in with the router's search-param validation and a schema, so malformed or hostile values fall back to defaults. TanStack Router and TanStack Start have this built in.
- Use flat, readable keys for simple values (`?category=tools&sort=price.desc&page=2`), and encode lists as repeated keys or with a delimiter. A JSON object in one parameter is unreadable, brittle, and long.
- Omit defaults, so the clean URL means the default view.
- Cap list-valued params (for example at most three compared items) and de-duplicate them while parsing.
- Use `replace` for rapid changes such as typing in a search box, and `push` for discrete navigation such as changing a tab or page. Otherwise the back button replays every keystroke.
- Debounce text input before writing it to the URL.
- Treat the URL as the source of truth: derive component state from it and write changes to it. Mirroring it into a second store with a sync effect causes loops and stale values.
- Let server loaders read the same validated params and prefetch the data, so the first paint already has content.
- Keep parse and serialize symmetric, and unit-test the round trip (parse, serialize, parse) with empty and invalid input.
- Store ids for selections that must survive a reload, never row indexes.

A TanStack Start route with validated search params and defaults stripped from the URL:

```ts
// <routes>/items.tsx
import { createFileRoute, stripSearchParams } from '@tanstack/react-router';
import { z } from 'zod';
import { itemsQueryOptions } from '<queries>/items';

const defaults = { q: '', category: [] as string[], sort: 'name.asc', page: 1, pageSize: 25 as const };

const itemsSearchSchema = z.object({
  q: z.string().trim().max(100).default(defaults.q).catch(defaults.q),
  category: z.array(z.string()).max(10).default(defaults.category).catch(defaults.category),
  sort: z.string().regex(/^[a-zA-Z]+\.(asc|desc)$/).default(defaults.sort).catch(defaults.sort),
  page: z.coerce.number().int().min(1).default(defaults.page).catch(defaults.page),
  pageSize: z.union([z.literal(25), z.literal(50), z.literal(100)]).default(defaults.pageSize).catch(defaults.pageSize),
});

export const Route = createFileRoute('/items')({
  validateSearch: itemsSearchSchema,
  search: { middlewares: [stripSearchParams(defaults)] },
  loader: ({ context }) => context.queryClient.ensureQueryData(itemsQueryOptions()),
  component: ItemsPage,
});

// Inside ItemsPage: read with Route.useSearch(), write with navigate.
// navigate({ search: (prev) => ({ ...prev, q, page: 1 }), replace: true });
```

TanStack Router's default serializer writes arrays and objects as JSON inside one parameter. If you want repeated keys or a delimiter for `category`, pass custom `parseSearch` and `stringifySearch` functions to the router.

The sheet is fetched whole and filtered on the client, so the loader does not depend on the search params. With server-side filtering, add `loaderDeps: ({ search }) => search` and pass the params into the query key.

## Loading, empty, and error states

Treat each state as its own screen. Model query status as a small union so every case is handled explicitly:

- **Idle** (inputs incomplete). Explain what to choose ("Pick a date range to load data") and do not fetch.
- **Loading** (first load). Show skeleton rows at the final layout size so content does not jump, after a delay of about 300 ms to avoid a flicker on fast responses. Plain "Loading..." text is the minimum.
- **Refreshing** (data present, refetching). Keep the data visible and show a small inline indicator.
- **Empty** (loaded, zero rows). Say why. "No items match these filters" with a Clear filters button is a different screen from "The sheet has no data rows".
- **Partial** (some rows failed validation). Render the valid rows and show a banner with the count and a link to the problem list.
- **Error.** Say what failed in plain language, show the last good data if you have it, and offer Retry. Map error types to messages: network failure, rate limited, permission denied (the sheet is not shared with the service account, the Google account the server reads as), range or tab not found, and schema mismatch (missing headers).
- **Stale** (a refresh failed, cached data exists). Keep the data on screen with "Data as of 10:42. Refresh failed."

Implementation notes:

- A single wrapper component that takes `{ status, hasData, error, onRetry }` and renders the right shell keeps behavior consistent across pages.
- Put error boundaries around independent widgets, so one failing chart does not blank the page.
- Announce loading and result counts to assistive technology through a polite live region.
- Never show an error only in a toast; toasts vanish.
- Log errors with the range and the pipeline stage that failed, and never log credentials.

```ts
// <model>/status.ts
export type ViewStatus =
  | { kind: 'idle'; reason: string }
  | { kind: 'loading' }
  | { kind: 'refreshing' }
  | { kind: 'empty'; cause: 'no-rows' | 'filtered-out' }
  | { kind: 'partial'; invalidCount: number }
  | { kind: 'error'; error: DashboardError; hasLastGood: boolean }
  | { kind: 'stale'; asOf: string }
  | { kind: 'ready' };

export type DashboardError =
  | { type: 'network' }
  | { type: 'rate-limited'; retryAfterSeconds?: number }
  | { type: 'permission-denied' }
  | { type: 'range-not-found'; range: string }
  | { type: 'schema-mismatch'; missingHeaders: string[] };
```
