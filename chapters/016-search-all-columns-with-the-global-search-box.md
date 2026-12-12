# Chapter 016 - Search All Columns with the Global Search Box

## In this chapter

The global search control looks across searchable columns and filters the rows to matching results. We will use the built-in control and call the search API from our own input.

## Use the built-in search

Searching is enabled by default in a standard DataTable layout. A person can type text and see rows that match across columns. For example, in a table of `Name`, `City`, and `Role`, entering `Ravi` can find Ravi's row even if the name is not the first column.

Smart search can match multiple words without requiring the same order. A query such as `blue team` can match a row where `Blue` and `Team` appear in different searchable cells.

Disable the capability only when the table should not be searchable:

```js
new DataTable('#announcements', {
  searching: false
});
```

Removing the search input from `layout` only changes the visible control placement. It is distinct from setting `searching: false`, which disables the search capability.

## Search through the API

The API can apply a search term programmatically:

```js
const table = new DataTable('#members');

document.querySelector('#applySearch').addEventListener('click', () => {
  const term = document.querySelector('#memberQuery').value.trim();
  table.search(term).draw();
});
```

Calling `.search(term)` sets a global search. `.draw()` asks the table to update the displayed rows. You can also clear the query with `table.search('').draw()`.

The corresponding HTML controls should have labels:

```html
<label for="memberQuery">Find a member</label>
<input id="memberQuery" type="search">
<button id="applySearch" type="button">Search</button>
```

For many interfaces, the built-in search box is sufficient. A separate form is useful when the search should run after a button click, when the page has other filters, or when you want a clearer label.

## Understand search scope

The global search considers columns that are searchable. A column can remain visible while being excluded from search:

```js
columns: [
  { data: 'name' },
  { data: 'email', searchable: false },
  { data: 'team' }
]
```

Do not include hidden confidential values in data sent to the browser just to make them searchable. If a value is private, do not return it to an unauthorized user.

## Exercises with answers

### 1. What does the global search control examine?

**Answer:** The data in searchable columns across the table.

### 2. What does `.draw()` do after `table.search(term)`?

**Answer:** It redraws the table so the updated search is reflected in the displayed rows.

### 3. Does `searching: false` merely hide the search input?

**Answer:** No. It disables search. Hiding or moving the visible control is a layout decision.

### 4. Should a private column be sent to the browser and then hidden from search?

**Answer:** No. Private data should not be sent to a user who is not permitted to receive it.

## Coding challenge - connect a custom search form

Build a labeled search input and button that filters the `#books` table when clicked.

### Solved challenge

```html
<label for="bookQuery">Search books</label>
<input id="bookQuery" type="search">
<button id="searchBooks" type="button">Find</button>
```

```js
const books = new DataTable('#books');
const queryInput = document.querySelector('#bookQuery');

document.querySelector('#searchBooks').addEventListener('click', () => {
  books.search(queryInput.value.trim()).draw();
});
```

The label explains the field purpose. The button reads its value, trims surrounding spaces, applies a global search, and redraws the table.

## Key takeaways

- The global search filters across searchable columns.
- Use `.search(value).draw()` for a programmatic query.
- Visible layout controls and search capability are separate concerns.
- Never send confidential data to the browser just to hide it there.

## References

- [DataTables search option](https://datatables.net/reference/option/search)
