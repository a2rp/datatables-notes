# Chapter 038 - Validate Requests and Protect Table Data

## In this chapter

Tables display data, send search and sort requests, and may offer edit or export actions. Protect every part of that flow: the browser, the network request, and the server query.

## Treat cell content as untrusted text

Names, comments, and labels can contain characters that look like HTML. If a renderer returns those values as raw HTML, the browser may interpret them as markup. For plain text columns, use the text renderer:

```js
new DataTable('#comments', {
  data: comments,
  columns: [
    { data: 'author', render: DataTable.render.text() },
    { data: 'message', render: DataTable.render.text() }
  ]
});
```

For example, the value `<b>hello</b>` should appear as text, not become a bold element. If a column intentionally contains limited HTML, use a well-reviewed sanitizer and a strict allow-list. Do not insert user-controlled values into HTML strings.

## Validate search, page, and order parameters

Client-side controls are under the user's control. A visitor can change requests manually, so the server must check:

- page size and offset are valid and within limits;
- search length and format are acceptable;
- order column is on a fixed allow-list;
- order direction is only ascending or descending;
- requested actions and records are authorized.

Use parameterized database queries for values. Never concatenate raw search text into SQL. A parameterized value prevents SQL syntax injection, but still apply length limits and query cost controls.

## Enforce access on every request

The server should authenticate the requester and determine which records they may view from trusted session or token context. Do not rely on a client-supplied `userId`, hidden column, CSS class, selected row, or disabled button.

For a tenant-based app, scope both the records and their counts to the authenticated tenant. Otherwise the table may leak information through total counts even when it hides the rows.

## Protect state-changing requests

Editing and deleting rows require a server request. Use the application's authentication and CSRF protections. Check the user's permission for the specific record and action. Validate the request body, reject invalid identifiers, and return a clear status code.

Example of a request with a CSRF token supplied by the application's page:

```js
await fetch('/api/tasks/17', {
  method: 'PATCH',
  headers: {
    'Content-Type': 'application/json',
    'X-CSRF-Token': csrfToken
  },
  body: JSON.stringify({ status: 'Complete' })
});
```

The server must validate the token and authorize the task update. Merely adding a header in the browser does not implement CSRF protection; the server must issue and verify the token according to its framework.

## Protect exports and error messages

Export only fields the viewer may access. Neutralize untrusted spreadsheet values that might be interpreted as formulas. Show users a simple error message and log technical details securely for maintainers; do not send stack traces or database errors to the table.

## Exercises with answers

### 1. What can `DataTable.render.text()` help prevent?

**Answer:** It renders cell values as text instead of interpreting HTML-like input as markup, helping prevent script injection through those cells.

### 2. Does a hidden column protect a private value?

**Answer:** No. If the value was sent to the browser, it can be inspected. Do not return fields the user is not authorized to receive.

### 3. What is an allow-list for ordering?

**Answer:** A fixed set of database columns that the server permits as sort keys.

### 4. Does sending a CSRF header from JavaScript alone secure a state-changing endpoint?

**Answer:** No. The server must issue, validate, and enforce the token and also authorize the operation.

## Coding challenge - render untrusted directory values safely

Configure a table's `name` and `comment` columns to display as text, not interpreted HTML.

### Solved challenge

```js
new DataTable('#directory', {
  data: directoryRows,
  columns: [
    { data: 'name', render: DataTable.render.text() },
    { data: 'comment', render: DataTable.render.text() }
  ]
});
```

The server must still authenticate the request, authorize which directory rows are returned, and validate any search or ordering parameters.

## Key takeaways

- Treat table data and request parameters as untrusted.
- Render ordinary user-controlled values as text.
- Validate and parameterize server queries; allow-list SQL identifiers.
- Apply authentication, authorization, and CSRF controls on the server.
- Protect exports and keep internal error details private.

## References

- [OWASP Input Validation Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html), [DataTables server-side processing](https://datatables.net/manual/server-side)
