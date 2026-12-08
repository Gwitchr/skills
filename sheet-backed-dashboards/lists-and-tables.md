# Lists and tables

How to render many rows: choosing a plain list, pagination, or virtualization; building tables; server versus client pagination; charts versus tables; and performance. This file covers the render stage of the pipeline in [SKILL.md](SKILL.md).

## Plain list, pagination, or virtualization

Pick the simplest option that stays responsive. A rough guide for a desktop browser and a table of up to about ten columns:

| Rows | Cells (rows x columns) | Approach |
|---|---|---|
| Up to 200 | Up to about 2,000 | Plain render |
| 200 to 1,000 | Up to about 10,000 | Plain render with memoized rows |
| 1,000 to 10,000 | 10,000 to 100,000 | Client pagination (25 to 100 per page) or virtualization |
| Over 10,000, or a payload over a few MB | Any | Server-side filter, sort, and pagination |

In the 200 to 1,000 band, add client pagination if users read page by page or the page feels slow. Above 10,000 rows, virtualize on top of server pagination only if users scroll continuously.

Count DOM elements as well as rows. Page audit tools such as Lighthouse warn at about 800 elements on a page and flag about 1,400 [Unverified: the thresholds can change between Lighthouse versions]. A table row with ten cells is about 11 elements plus any wrappers, so 100 rich rows already sit near the warning line. Cells with images, menus, or charts count several times more than text cells. Measure on a mid-range laptop with CPU throttling, because row counts alone mislead.

These questions decide between pagination and virtualization:

- **Do users scan or read in order?** Scanning with sorting and filters favors pagination or short filtered lists. Continuous scrolling through one long ordered list favors virtualization.
- **Does browser find (Ctrl-F) matter?** Virtualization hides off-screen rows from it because they are not in the DOM, and pagination limits it to the current page. Provide an in-app search box that filters the full dataset in either case.
- **Do users link to or print a position?** Pagination gives a URL (`page=3`). Virtualization needs scroll-offset or row-id restoration.
- **Is the data printed or exported?** Print stylesheets and PDF export need all rows in the DOM, so build export from the data, not from the DOM.
- **Are rows tall and variable?** Measuring each row costs layout work and makes scrolling jump. Fixed-height rows are much simpler to virtualize.
- **Do screen readers need the full size?** A virtualized grid needs `aria-rowcount` and `aria-rowindex`, and absolutely positioned rows break native table semantics easily.

| | Plain | Client pagination | Virtualization |
|---|---|---|---|
| Ctrl-F finds all rows | Yes | Current page | Visible rows |
| Print and select-all | Yes | Current page | Visible rows |
| Deep link to a position | Row anchor | `page` param | Restore logic |
| Scroll restoration on back | Browser default | Top of page | Manual |
| Render time, large data | Slow | Fast | Fast |
| DOM memory | High | Low | Low |
| Implementation cost | Lowest | Low | Highest |
| Screen reader behavior | Best | Good | Needs care |

### Virtualization practice

- Use a maintained library such as TanStack Virtual. Do not write your own windowing.
- Choose the scroll container first. A fixed-height container with its own scrollbar is the most predictable. Window scrolling keeps the page scrollbar but needs a scroll-margin offset when content sits above the table.
- Set `estimateSize` close to the real row height. A bad estimate makes the scrollbar jump.
- Keep overscan (extra rows rendered beyond the viewport) at 5 to 10 for text rows. Overscan in the dozens renders most of the list anyway.
- Key rows by id, not index.
- With native `<table>` markup, keep the header sticky or outside the scroll region. Hold the scroll height with one technique: top and bottom spacer rows, or an explicit body height with absolutely positioned rows. Using both counts the height twice.
- Keep cell content cheap. Lazy-load images and do not mount a popover per cell.
- Set `aria-rowcount` on the table and `aria-rowindex` on each rendered row.

Card lists follow the same logic. A grid of cards virtualizes by rows of cards and needs the column count, which a resize observer recomputes.

## Tables

### Use a headless library

A headless table library such as TanStack Table manages sorting, filtering, grouping, pagination, selection, column visibility, and sizing as state, and leaves the markup to you, so you keep control of accessibility and styling.

- Define columns once per table, outside the component or in `useMemo`, so references stay stable. Unstable `columns` or `data` references recompute everything on every render.
- Give each column an `id`, a typed accessor, a header, a cell renderer, and metadata (alignment, format, sortable, frozen).
- Pass `getRowId` from the stable id so selection and expansion survive sorting and refreshes.
- Keep cell renderers small and pure, and put formatting in shared formatter functions so exports and tooltips match the table.
- Build table options with plain functions. Do not mutate the options object across helper layers, and keep every hook call at the top level of the component.
- Prefer a small base table plus composition over one generic table component with dozens of optional props.

### Sorting

- Sort on the typed value, never the formatted string: dates as dates, numbers as numbers.
- Put nulls last in both directions, or empty cells float to the top of a descending sort.
- Break ties by row id so equal values keep a stable order between renders and between pages.
- Sort codes in natural order (`item2` before `item10`) with `Intl.Collator` and its `numeric` option.
- Support multi-sort (shift-click) for analysts; it costs little.
- When readers care about a derived value such as absolute change, sort on it and label it.
- Keep sort state in the URL ([url-and-ui-states.md](url-and-ui-states.md)).

### Filtering and searching

- Offer per-column filters that match the type: number range, date range, multi-select for enums, and text contains.
- Add one global search box, debounced by about 150 to 300 ms when it filters thousands of rows.
- Fuzzy ranking (the match-sorter approach) suits names but can surprise users on codes, so offer exact match for identifier columns.
- Show active filters as removable chips with a Clear all action and the result count ("128 of 2,431 rows").
- Filter, then sort, then paginate. Table libraries apply their row models in this order by default.

### Grouping and expansion

- Group by a column with aggregated group rows (count, sum, mean). Take group totals from the model layer so they match the charts.
- With nested rows, paginate on parent rows and expand children inline.
- Key expanded state by row id, and keep it in the URL or app state if it must survive a reload.
- Offer expand all and collapse all.

### Sticky headers and frozen columns

- Make the header sticky with `position: sticky; top: 0` on the header cells inside the scroll container, an opaque background, and a `z-index` above body cells. An ancestor with `overflow: hidden` stops a sticky header from working, so check ancestors when it fails.
- Freeze leading columns with `position: sticky; left: <width of earlier frozen columns>`. This needs explicit column widths.
- Give frozen cells an opaque background, a higher `z-index` than their neighbors, and a border or shadow on the last frozen column.
- Use `table-layout: fixed` with explicit widths when you freeze columns or virtualize horizontally. Automatic layout reflows as rows mount and unmount.
- Let users pin and unpin columns from a header menu, and persist the choice.
- Provide a column visibility menu. Wide sheets often have 30 or more columns, and most readers need five.

### Cell rendering and number formatting

- Format with `Intl.NumberFormat` and `Intl.DateTimeFormat` instances created once and reused; constructing them in a loop is slow.
- Right-align numbers and use tabular numerals (`font-variant-numeric: tabular-nums`) so digits line up.
- Use one precision per column. Use compact notation (1.2K, 3.4M) only in tight spaces, with the full value in a tooltip.
- Show negative values and deltas with a sign and a text cue, not color alone.
- Render missing values with one placeholder, such as "n/a" or a hyphen, everywhere. A blank cell reads as a bug.
- Put the unit (percent, currency, kg) in the header and keep cell text short.
- Truncate long text with a CSS ellipsis and show the full text in a tooltip or an expandable row.
- Pick one locale and time zone policy. Show relative time ("3 days ago") with the absolute time on hover.
- Export raw values, not display strings: ISO dates and no thousands separators. Before writing a CSV that someone will open in a spreadsheet, prefix cells that start with `=`, `+`, `-`, or `@` (for example with a single quote) so the spreadsheet does not run them as formulas.

## Server versus client pagination

Client-side pagination keeps all rows in memory and the table slices them. It is the simplest option, supports instant sort, filter, and search across everything, and is right for most sheet-fed dashboards. Payload size and parse time limit it.

Server-side pagination is needed when the full dataset does not fit in the browser or when sort and filter must run in a database. Sorting and filtering then move to the server too, or you only sort the current page. Put the table in manual mode and drive it from query state.

Offset pagination (`page` and `pageSize`, or `skip` and `take`) supports jumping to page N and showing "page 3 of 40". Its cost grows with the offset, and inserts while the user pages cause duplicate or skipped rows. Always add a deterministic secondary order (for example created time, then id), cap the page size on the server (100 to 200), validate it, and return a `total` with each page or a has-more flag when counting is too slow.

Cursor pagination (an opaque token pointing after the last row seen) stays stable under inserts and is fast at any depth. It gives previous, next, and infinite scroll, but no jump to an arbitrary page and no cheap total. The cursor encodes the sort key values, so reset to the first page whenever sort or filters change.

Use offset for admin-style tables with page numbers and modest depth, and cursor for feeds, logs, and large or fast-changing data. A sheet rarely needs either: start with client pagination and move up only when measurements require it.

Pagination controls:

- Show the range and total ("1 to 25 of 2,431").
- Offer page sizes (25, 50, 100) and remember the choice.
- Reset to page 1 when filters or sort change, and clamp the page when the data shrinks.
- Keep the previous page visible while the next loads, with a small pending indicator.
- Give first, previous, next, and last controls text labels for assistive technology.
- Prefetch the next page when idle if the API is fast and pages are small.

## Charts versus tables

A table answers "what is the value for X": lookup, exact values, many dimensions, sorting, and export. A chart answers "what is the shape" or "what changed": trend, distribution, composition, outliers, and a few series compared. Most dashboards need both, a chart for the overview and a linked table for detail, where clicking a bar or point filters the table and writes the filter to the URL.

- Use a line chart for time series, a bar chart for category comparison (axis starting at zero), a histogram for distributions, a stacked bar for composition over a few categories, and a scatter plot for relationships. Avoid pie charts with more than a few slices, and avoid dual axes.
- Place summary cards (one number with its delta) above the charts, and keep to the few that matter.
- Give charts the same states as tables: loading skeleton, empty message, and error with Retry.
- Thousands of SVG nodes get slow. Above roughly 2,000 points, downsample, aggregate (daily instead of hourly), or render to canvas.
- Give every chart a text title, axis labels with units, a legend or direct labels, and an accessible table alternative or text summary.
- Use a color-blind-safe palette, and add patterns, labels, or shapes so color is not the only signal.
- Code-split heavy chart libraries and load them when the first chart renders.
- Give a heatmap of pairwise statistics a clear scale and legend, and hide cells with too few samples.

## Performance and memoization

- Measure first with the React Profiler and the browser performance panel under CPU throttling, and optimize what the profile shows.
- Stabilize the references that feed the table: `data`, `columns`, and handler callbacks. Create columns outside the component when they do not depend on props.
- Use `useMemo` for expensive derivations (grouping, statistics, large filters), not for trivial work. If the project runs the React Compiler, follow its memoization rules instead.
- Wrap rows and cells of long lists in `React.memo` with a cheap comparison on row id plus a data version. A deep-equality comparator on large props can cost more than the render it saves.
- Subscribe narrowly. In TanStack Query use `select` and `notifyOnChangeProps`; split large contexts or use a selector-based context so a filter change does not re-render everything.
- Debounce search input, and filter large lists inside `useDeferredValue` or a transition so typing stays responsive.
- Move heavy work (parsing a large CSV, building an export workbook, pairwise statistics) to a Web Worker. Comlink keeps the call interface small.
- Parse CSV files larger than a few MB with a streaming parser such as PapaParse.
- Avoid per-cell components with their own state and effects; a thousand cells with effects cost far more than a thousand plain cells.
- Lazy-load images with fixed dimensions so they reserve space and do not shift the layout.
- Code-split routes and heavy widgets.
- Do not create `Intl` formatters, `RegExp` objects, or date parsers inside cell renderers.
- Aggregate once when data arrives and cache the result, so tab switches do not recompute it.
