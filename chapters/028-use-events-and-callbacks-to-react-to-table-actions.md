# Chapter 028 - Use Events and Callbacks to React to Table Actions

## In this chapter

Events let application code respond when a table is drawn, searched, or ordered. Callbacks let you provide code for a specific lifecycle point. Use them to coordinate the table with the rest of the page.

## Listen for a draw

A draw occurs when the table updates its displayed rows, such as after paging, searching, ordering, or adding data.

```js
const table = new DataTable('#tasks');
const resultMessage = document.querySelector('#resultMessage');

table.on('draw', () => {
  const visibleMatches = table.rows({ search: 'applied' }).count();
  resultMessage.textContent = `${visibleMatches} matching tasks are available.`;
});
```

The event handler reads the current filtered count and updates a separate page message. Ensure the message element exists before registering the handler.

## React to a search

```js
table.on('search', () => {
  console.log('The table search changed.');
});
```

A search event reports that the table's search state has changed. It can help update a surrounding filter summary. Avoid doing a second search inside the search handler; doing so can cause repeated redraws or a loop.

## Use callbacks for row setup

`createdRow` can run when a row node is created. It is useful for adding a class based on a trusted data value:

```js
new DataTable('#tickets', {
  data: tickets,
  columns: [
    { data: 'subject' },
    { data: 'priority' }
  ],
  createdRow: (row, data) => {
    if (data.priority === 'High') {
      row.classList.add('priority-high');
    }
  }
});
```

Style the class in CSS:

```css
.priority-high {
  font-weight: 700;
}
```

Use a callback for presentation decisions, not as a replacement for authorization. A CSS class that hides a row is not a security control.

## Keep handlers manageable

- Register a handler once, not after every redraw.
- Keep handler work small; large calculations can make interactions slow.
- Remove handlers when a component is permanently destroyed if the framework lifecycle requires it.
- Avoid changing the same table state inside an event that fires because that state changed.
- Do not insert untrusted values with `innerHTML` in callbacks.

For plain text, assign `textContent`:

```js
statusElement.textContent = `Current owner: ${ownerName}`;
```

This treats the value as text instead of interpreting it as markup.

## Exercises with answers

### 1. Name two actions that can cause a table draw.

**Answer:** Paging and searching. Ordering and row updates can also cause a draw.

### 2. Why should a draw handler not be registered inside another draw handler?

**Answer:** It would register repeated handlers, so one future draw could trigger the same work many times.

### 3. Is hiding a row with CSS an authorization check?

**Answer:** No. Data already sent to the browser can still be inspected. The server must enforce access.

### 4. Why use `textContent` for a user-provided owner name?

**Answer:** It inserts the value as plain text rather than interpreting it as HTML markup.

## Coding challenge - keep a result message in sync

After each table draw, show the number of rows matching the current search.

### Solved challenge

```html
<p id="matchCount" role="status" aria-live="polite"></p>
<table id="members">...</table>
```

```js
const members = new DataTable('#members');
const matchCount = document.querySelector('#matchCount');

members.on('draw', () => {
  const count = members.rows({ search: 'applied' }).count();
  matchCount.textContent = `${count} matching members`;
});
```

The message updates after search, ordering, or paging redraws. The status semantics make the changing count available to assistive technology.

## Key takeaways

- Events are useful for responding to table state changes.
- Callbacks help customize specific table lifecycle steps.
- Register handlers once and keep the work lightweight.
- Use text-safe DOM APIs and never mistake presentation for access control.

## References

- [DataTables events](https://datatables.net/reference/event/), [DataTables callbacks](https://datatables.net/reference/option/)
