# Chapter 051 - Use the DataTables and Table-Design Glossary

Use this glossary when reviewing the course or reading code examples.

## Core table terms

- **API:** Methods and properties used by code to interact with a library. Example: `table.search('Asha').draw()`.
- **Ajax:** A browser request for data from an application without replacing the whole page.
- **Array:** An ordered JavaScript collection, often used for rows. Example: `[{ name: 'Asha' }, { name: 'Kabir' }]`.
- **Caption:** A short description of a table's purpose, written with the HTML `<caption>` element.
- **Cell:** One value at the intersection of a row and a column.
- **Client-side processing:** The browser receives the full dataset and performs operations such as search and ordering.
- **Column:** A vertical set of values describing one field, such as `Status`.
- **Column definition:** Configuration that maps data and behavior for a particular column.
- **Data source:** Where the rows come from: existing HTML, JavaScript data, or an Ajax response.
- **DataTables instance:** The object returned when a table is initialized; it exposes methods for working with that table.
- **DOM:** The browser's object representation of the page's HTML elements.
- **Draw:** A table redraw that applies current data, paging, ordering, and searches to the display.
- **Empty state:** Message or presentation shown when a dataset has no records.
- **Extension:** An optional package that adds a feature such as responsive behavior, export, or row selection.
- **Global search:** A search term applied across searchable columns.
- **HTML table:** Markup that organizes data using table, row, heading, and cell elements.
- **JSON:** A text format for representing objects, arrays, strings, numbers, booleans, and null values.
- **Layout:** Configuration that positions table controls such as search, paging, and buttons.
- **Pagination:** Dividing a longer result into pages.
- **Page length:** The number of rows displayed on a page.
- **Renderer:** A function that prepares a value for display, sorting, filtering, or another table operation.
- **Row:** One record represented by a horizontal set of cells.
- **Search filter:** A condition that reduces the displayed set to matching rows.
- **Server-side processing:** The server handles paging, searching, and ordering, then returns the current page and counts.
- **State saving:** Remembering table interaction preferences such as page, ordering, or search.
- **Zero matches:** A non-empty dataset where the active filters find no rows.

## Data and configuration terms

- **Allow-list:** A fixed set of accepted values. Example: permit only `name`, `created_at`, and `status` for server-side sorting.
- **Authentication:** Checking who is making a request.
- **Authorization:** Checking what an authenticated user is allowed to do or view.
- **Callback:** A function provided to run at a particular event or lifecycle point.
- **Client-side data:** Values already loaded into the browser.
- **Column index:** A zero-based position. Index `0` means first column; index `2` means third column.
- **Configuration option:** A property passed to the constructor to change table behavior.
- **Data mapping:** Connecting a row object's property to a displayed column, such as `{ data: 'customer' }`.
- **Orthogonal data:** Different forms of the same value for display, sorting, filtering, or type detection.
- **Parameterized query:** A database query where user values are passed separately from the query text.
- **Processing indicator:** Feedback shown while table work or a request is underway.
- **Responsive design:** Layout behavior that adapts to different viewport sizes and devices.
- **Row identifier:** A stable key such as `id` used to identify a record even after sorting.
- **SearchBuilder:** An extension that lets users compose filter conditions.
- **SearchPanes:** An extension that displays selectable values for filtering categories.
- **Select:** An extension that tracks selected rows or items.
- **Server endpoint:** An application route that receives a request and returns data or performs an action.
- **Status message:** Short feedback for a state change, such as the number of matching rows.
- **Tenant scope:** A rule limiting records to the organization or account of the signed-in user.
- **Validation:** Checking that data and requests have acceptable types, shapes, and values.

## Common abbreviations in examples

- **API:** Application programming interface.
- **CSS:** Cascading Style Sheets, used to define visual presentation.
- **HTML:** HyperText Markup Language, used to describe page structure.
- **ID:** Identifier attribute intended to uniquely identify an element on a page.
- **SQL:** Structured Query Language, used to query relational databases.
- **UTC:** Coordinated Universal Time, a common reference time used in date handling.
- **XSS:** Cross-site scripting, a class of security problem where untrusted content is interpreted as executable page content.
- **CSRF:** Cross-site request forgery, a class of attack that tricks a browser into sending an unintended authenticated request.

## Exercises with answers

### 1. A row has `id`, `customer`, and `total`. Which is likely the row identifier?

**Answer:** `id`, because it should uniquely identify the record and remain stable when rows are sorted.

### 2. What is the difference between authentication and authorization?

**Answer:** Authentication establishes who the requester is. Authorization decides what that requester may access or change.

### 3. What does zero-based column indexing mean?

**Answer:** The first column is `0`, the second is `1`, and the third is `2`.

### 4. Which processing mode performs filtering in the browser?

**Answer:** Client-side processing.

### 5. What does orthogonal data separate?

**Answer:** Representations used for different operations, such as formatted display text versus a numeric sort value.

## Coding challenge - explain a configuration

Explain each part of this snippet in plain language:

```js
new DataTable('#orders', {
  pageLength: 20,
  order: [[2, 'desc']],
  columns: [
    { data: 'number' },
    { data: 'status' },
    { data: 'total' }
  ]
});
```

### Solved challenge

- `'#orders'` selects the table with ID `orders`.
- `pageLength: 20` shows up to 20 rows per page initially.
- `order: [[2, 'desc']]` sorts by the third column from highest to lowest where the data type supports that order.
- The three `columns` entries read `number`, `status`, and `total` from each row object in that order.

## Key takeaways

- Understand the difference between where data comes from and where it is processed.
- Use stable identifiers and explicit column mappings.
- Keep display formatting separate from sortable data.
- Security terms describe server responsibilities as well as browser behavior.

## References

- [DataTables glossary](https://datatables.net/manual/), [DataTables API reference](https://datatables.net/reference/api/)
