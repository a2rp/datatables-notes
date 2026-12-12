# Chapter 041 - Integrate DataTables with Forms and Page Components

## In this chapter

Tables often share a page with filters, refresh buttons, forms, and summary text. We will connect these controls through the DataTables API and keep the page state consistent.

## Connect a filter form

HTML:

```html
<form id="ticketFilters">
  <label for="ticketStatus">Status</label>
  <select id="ticketStatus">
    <option value="">All statuses</option>
    <option value="Open">Open</option>
    <option value="Complete">Complete</option>
  </select>
  <label for="ticketSearch">Search</label>
  <input id="ticketSearch" type="search">
  <button type="submit">Apply filters</button>
  <button id="clearFilters" type="button">Clear</button>
</form>
<table id="tickets">...</table>
```

JavaScript:

```js
const tickets = new DataTable('#tickets');
const form = document.querySelector('#ticketFilters');
const status = document.querySelector('#ticketStatus');
const search = document.querySelector('#ticketSearch');

form.addEventListener('submit', (event) => {
  event.preventDefault();
  tickets.search(search.value.trim());
  tickets.column(2).search(status.value);
  tickets.draw();
});

document.querySelector('#clearFilters').addEventListener('click', () => {
  form.reset();
  tickets.search('');
  tickets.column(2).search('').draw();
});
```

This assumes the third table column is Status. The form submit handler prevents a page reload and applies both filters before one draw. The clear button resets the HTML controls and the DataTables API state.

## Keep summary text in sync

```js
const summary = document.querySelector('#ticketSummary');

function updateSummary() {
  const count = tickets.rows({ search: 'applied' }).count();
  summary.textContent = `${count} matching tickets`;
}

tickets.on('draw', updateSummary);
updateSummary();
```

Use `textContent` for plain text. In server-side mode, the browser may only have one page, so obtain the filtered count from the server response rather than counting locally loaded rows.

## Keep one owner for the table lifecycle

Initialize the table once when the page or component is mounted. Do not create a new DataTable each time a filter value changes; update the existing instance through its API.

When a component is removed, unregister application-level event listeners and destroy the DataTable if the framework lifecycle requires it. Cleanup prevents duplicate handlers and leftover table controls when navigating between views.

## Avoid conflicting state

Do not maintain two unrelated copies of the same filter values. If a framework component owns the inputs, treat its state as the source of truth and update the DataTable when that state changes. If plain DOM owns the form, read values from those controls and update the table API.

## Exercises with answers

### 1. Why call `preventDefault()` when applying the filter form?

**Answer:** It stops the browser's default form submission and page reload so JavaScript can update the table in place.

### 2. Why call `draw()` after setting both filters?

**Answer:** It applies the updated search state and refreshes the displayed rows.

### 3. Should a new DataTable be created every time a filter changes?

**Answer:** No. Reuse the existing instance and call its API methods.

### 4. Why is `rows({ search: 'applied' }).count()` unsuitable as a server-side total?

**Answer:** The browser may only hold the current page, not every matching server record. Use the filtered count returned by the server.

## Coding challenge - reset a directory page

Use one form with a department filter and global search. Apply both on submit and clear both on reset.

### Solved challenge

```js
const directory = new DataTable('#directory');
const form = document.querySelector('#directoryFilters');
const department = document.querySelector('#department');
const query = document.querySelector('#query');

form.addEventListener('submit', (event) => {
  event.preventDefault();
  directory.search(query.value.trim());
  directory.column(2).search(department.value);
  directory.draw();
});

form.addEventListener('reset', () => {
  directory.search('');
  directory.column(2).search('').draw();
});
```

This assumes Department is column index 2 and that the form has `department` and `query` controls. The reset handler clears the table filters as well as the visible inputs.

## Key takeaways

- Connect forms to an existing DataTable instance through its API.
- Apply related filter changes together, then draw once.
- Keep input state and table state synchronized.
- Initialize once and clean up handlers when a component is removed.

## References

- [DataTables events](https://datatables.net/reference/event/), [DataTables API](https://datatables.net/reference/api/)
