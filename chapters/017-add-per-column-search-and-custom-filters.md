# Chapter 017 - Add Per-Column Search and Custom Filters

## In this chapter

Sometimes users know which field they want to search. Column search filters one column, and a custom control can make that filter easy to use.

## Search one column through the API

Suppose the table has `Ticket`, `Subject`, `Status`, and `Owner`. Column index 2 is `Status`:

```js
const tickets = new DataTable('#tickets');

// Find rows whose status matches the search term.
tickets.column(2).search('Open').draw();
```

The column index is zero-based. Search is normally treated as a text filter; a search for `Open` may also match a longer value containing that text. Call `.draw()` to show the filtered result.

Clear one column's filter while keeping other filters:

```js
tickets.column(2).search('').draw();
```

This only clears the status-column term. A global search or a different column search can remain active.

## Connect a select control

An HTML select can filter a status column:

```html
<label for="statusFilter">Filter by status</label>
<select id="statusFilter">
  <option value="">All statuses</option>
  <option value="Open">Open</option>
  <option value="In progress">In progress</option>
  <option value="Complete">Complete</option>
</select>
```

```js
const tickets = new DataTable('#tickets');
const statusFilter = document.querySelector('#statusFilter');

statusFilter.addEventListener('change', () => {
  tickets.column(2).search(statusFilter.value).draw();
});
```

An empty value clears this column's search. The label gives the select a clear purpose.

## Exact matching for fixed options

If `Open` should match only the complete cell value, a regular expression can anchor the search:

```js
tickets.column(2).search('^Open$', true, false).draw();
```

The `^` means start of the value, `$` means end, the second argument enables regular-expression matching, and the third disables smart search. This fixed expression is safe because it is authored by the application. Do not insert arbitrary user text into a regular expression without escaping it.

## Combine filters

Column filters and global search can be active together. For example, a user can search globally for `printer` and choose the `Open` status. The displayed rows must satisfy both filters.

```js
tickets.search('printer');
tickets.column(2).search('Open');
tickets.draw();
```

Calling `draw` once after setting both filters avoids redrawing between each update.

## Exercises with answers

### 1. Which index is the third column?

**Answer:** `2`.

### 2. How do you clear only the owner-column filter when Owner is column 3?

**Answer:** `tickets.column(3).search('').draw();`.

### 3. What does the empty `All statuses` option do in the example?

**Answer:** It passes an empty string, clearing the status column search.

### 4. Why should arbitrary user text not be inserted into a regular expression directly?

**Answer:** Special characters can change the meaning of the expression or cause errors. Escape input or use ordinary text search when exact regex behavior is not needed.

## Coding challenge - filter a product table by category

Add a labeled category selector and filter the second column when the selection changes.

### Solved challenge

```html
<label for="categoryFilter">Category</label>
<select id="categoryFilter">
  <option value="">All categories</option>
  <option value="Home">Home</option>
  <option value="Kitchen">Kitchen</option>
</select>
```

```js
const products = new DataTable('#products');
const categoryFilter = document.querySelector('#categoryFilter');

categoryFilter.addEventListener('change', () => {
  products.column(1).search(categoryFilter.value).draw();
});
```

The second column has index `1`. Its values should use the same category labels as the options for consistent matching.

## Key takeaways

- Use `column(index).search(value).draw()` to filter one column.
- Clear a column filter with an empty string.
- External selects and inputs need labels and event listeners.
- Combine filter updates before drawing when possible.

## References

- [DataTables search() API](https://datatables.net/reference/api/search())
