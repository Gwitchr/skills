# Ingestion

How to get rows out of a Google Sheet and turn them into validated, typed records: the fetch options, header-to-schema mapping, runtime validation and coercion, and stable row ids. This file covers the fetch and parse stages of the pipeline in [SKILL.md](SKILL.md).

## Fetch options

| Option | Good for | Main risk |
|---|---|---|
| Sheets values API, server side | Private sheets, typed values, several ranges per call | Credentials and quotas |
| API key on a link-readable sheet | Prototypes | Anyone with the key reads the sheet |
| CSV export or publish-to-web link | Read-only access with no setup | Every value is text; copies lag |
| Sync job into a database | Large sheets, history, many readers | One more service to run |

The values API needs credentials, which must stay on the server, and quotas apply to it. A CSV or published link turns every value into text, so locale formatting and dates become fragile, and a published copy can lag the sheet by several minutes. A sync job (a scheduled process that copies the sheet into a database) is worth its extra moving part once the sheet passes a few thousand rows or many people open the dashboard.

Rules for the values API:

- Ask for unformatted values, so numbers arrive as numbers, and for dates as serial numbers when you parse dates yourself. Formatted strings depend on the sheet's locale.
- The API omits trailing empty cells and trailing empty rows, so rows come back ragged (shorter than the header). Pad each row to the header length before mapping.
- Fetch the header row and the data rows in the same call so they cannot drift apart.
- Fetch a named range or a fixed tab, and fail with a clear error when it is missing.
- Spreadsheet date serials count days from 1899-12-30. Convert them in one helper and pick one time zone for the whole app.
- Keep the sheet id and credentials in server-only configuration. Anything in the browser bundle is public.

A TanStack Start server function keeps the fetch on the server; other frameworks use a loader or an API route the same way:

```ts
// <server>/sheet.ts
import { createServerFn } from '@tanstack/react-start';
import { readItemsRange } from '<sheet>/client'; // wraps the values API, server-only
import { mapHeaders, parseRows } from '<sheet>/parse';

export const getItems = createServerFn({ method: 'GET' }).handler(async () => {
  const { header, rows, firstDataRow } = await readItemsRange(); // one call for header and rows
  const { headerMap, unknownHeaders } = mapHeaders(header); // throws when a required header is missing
  return {
    ...parseRows(rows, headerMap, firstDataRow), // { valid, problems }
    unknownHeaders,
    fetchedAt: new Date().toISOString(),
  };
});
```

## Header-to-schema mapping

Define the schema in code and map sheet headers to it by name. Never index cells by position.

- Normalize headers before matching: trim, lowercase, collapse whitespace, and strip punctuation.
- Keep an alias table per field (for example "unit price", "price", "price (usd)") so small renames do not break ingestion.
- If a required header is missing, stop and show an error that names it. If an optional header is missing, use its default.
- Ignore unknown headers, and list them in a diagnostics panel so the sheet owner knows they are unused.
- For duplicate headers, either fail or take the first and warn. Pick one rule and document it.
- Make the header row position configuration, not an assumption. Some sheets have title rows above the header.

```ts
// <sheet>/parse.ts
const ALIASES = {
  id: ['id', 'item id'],
  name: ['name', 'item'],
  category: ['category', 'group'],
  price: ['price', 'unit price', 'price usd'],
  quantity: ['quantity', 'qty'],
  updatedAt: ['updated', 'updated at', 'last updated'],
} as const;
const REQUIRED = ['id', 'name'] as const;

const normalize = (h: unknown) =>
  String(h ?? '').trim().toLowerCase().replace(/[^\p{L}\p{N}\s]/gu, '').replace(/\s+/g, ' ');

export function mapHeaders(header: unknown[]) {
  const seen = header.map(normalize);
  const headerMap: Record<string, number> = {};
  for (const [field, aliases] of Object.entries(ALIASES)) {
    const col = seen.findIndex((h) => (aliases as readonly string[]).includes(h)); // first match wins
    if (col !== -1) headerMap[field] = col;
  }
  const missing = REQUIRED.filter((f) => !(f in headerMap));
  if (missing.length) throw new Error(`Sheet is missing required headers: ${missing.join(', ')}`);
  const used = new Set(Object.values(headerMap));
  const unknownHeaders = header.filter((_, i) => !used.has(i) && seen[i] !== '').map(String);
  return { headerMap, unknownHeaders };
}
```

## Runtime validation and coercion

TypeScript types disappear at runtime. Validate every row with a schema and return a result with two parts: the valid rows and a list of row-level problems.

Coercion rules for spreadsheet cells:

- **Empty cells** become `null`, never `0` and never `""`. Built-in coercion helpers often turn `""` into `0`, so write the empty check yourself.
- **Numbers.** Strip currency symbols, thousands separators, and percent signs only when you control the locale; otherwise prefer unformatted API values. Treat `NaN` as invalid, not as zero.
- **Percent cells.** Decide whether `12%` becomes `12` or `0.12`, and apply that rule everywhere.
- **Dates.** Accept serial numbers and ISO 8601 strings, reject everything else, and store ISO strings or epoch milliseconds in the model.
- **Booleans.** Map a fixed set of strings ("true", "yes", "1", "x") and reject the rest.
- **Enums** (columns with a fixed list of allowed values). Normalize case and whitespace, then check the allowed list. Put unknown values in a visible "unknown" bucket so they stay countable.
- **Strings.** Trim, and collapse internal whitespace in fields used for grouping.

An illustrative schema for an items sheet:

```ts
// <sheet>/parse.ts
import { z } from 'zod';

const SERIAL_EPOCH_MS = Date.UTC(1899, 11, 30);
const DAY_MS = 86_400_000;

const emptyToNull = (v: unknown) =>
  v === undefined || v === null || (typeof v === 'string' && v.trim() === '') ? null : v;

// Assumes unformatted values or a sheet locale with "." as the decimal separator.
const money = z.preprocess((v) => {
  const x = emptyToNull(v);
  return typeof x === 'string' ? Number(x.replace(/[^0-9.\-]/g, '')) : x;
}, z.number().finite().nullable());

// Accepts a date serial or an ISO 8601 string; anything else fails validation.
const sheetDate = z.preprocess((v) => {
  const x = emptyToNull(v);
  if (typeof x === 'number') return new Date(SERIAL_EPOCH_MS + x * DAY_MS).toISOString();
  return x;
}, z.iso.datetime({ offset: true }).or(z.iso.date()).nullable());

export const itemRowSchema = z.object({
  id: z.preprocess((v) => (v == null ? v : String(v).trim()), z.string().min(1)),
  name: z.string().trim().min(1),
  category: z.preprocess(emptyToNull, z.string().trim().nullable()).transform((c) => c ?? 'uncategorized'),
  price: money,
  quantity: z.preprocess(emptyToNull, z.number().int().nonnegative().nullable()),
  updatedAt: sheetDate,
});

export type ItemRow = z.infer<typeof itemRowSchema>;

export type RowProblem = { sheetRow: number; messages: string[] };

export function parseRows(rows: unknown[][], headerMap: Record<string, number>, firstDataRow: number) {
  const valid: ItemRow[] = [];
  const problems: RowProblem[] = [];
  rows.forEach((cells, i) => {
    const raw = Object.fromEntries(Object.entries(headerMap).map(([field, col]) => [field, cells[col]]));
    const result = itemRowSchema.safeParse(raw);
    if (result.success) valid.push(result.data);
    else problems.push({ sheetRow: firstDataRow + i, messages: result.error.issues.map((x) => `${x.path.join(".")}: ${x.message}`) });
  });
  return { valid, problems };
}
```

Show `problems` somewhere the sheet owner can reach, such as a "data quality" drawer with sheet row numbers, so they can fix the source. Bad rows dropped without a report make readers doubt every number on the page.

## Stable row ids

Row numbers change when someone sorts the sheet or inserts a row, so they make poor ids. In order of preference:

1. Use a dedicated id column that the sheet owner maintains. Validate uniqueness and report duplicates.
2. Use a hash of the natural key columns (for example category plus name), and document which columns form the key.
3. Use the row index only for read-only views that never persist selections, links, or notes.

Stable ids matter for React keys, selection state, links to a row, comparisons between two fetches, and any note stored outside the sheet.
