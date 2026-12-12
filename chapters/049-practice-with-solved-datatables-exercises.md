# Chapter 049 - Practice with Solved DataTables Exercises

## How to use this review

Try each problem before reading its solution. The exercises revisit markup, data mapping, search, ordering, Ajax, security, and accessibility.

## Exercise 1 - Select a table

You have `<table id="payments">`. What selector should initialize it?

**Answer:** `'#payments'`.

```js
new DataTable('#payments');
```

## Exercise 2 - Map object data

Each order has `number`, `customer`, and `total`. Write the column mappings.

**Answer:**

```js
columns: [
  { data: 'number' },
  { data: 'customer' },
  { data: 'total' }
]
```

The HTML header must contain the same three columns in that order.

## Exercise 3 - Choose an initial order

Columns are `Name`, `Department`, and `Score`. Sort the highest score first.

**Answer:**

```js
order: [[2, 'desc']]
```

The score column is the third column, index `2`.

## Exercise 4 - Filter one column

The Status column is the fourth column. Apply the `Open` filter.

**Answer:**

```js
table.column(3).search('Open').draw();
```

The fourth column's zero-based index is `3`.

## Exercise 5 - Format a number but preserve sorting

Display `1250.5` as currency, but keep it numeric for ordering.

**Answer:**

```js
const currency = new Intl.NumberFormat('en-IN', {
  style: 'currency',
  currency: 'INR'
});

const priceColumn = {
  data: 'price',
  render: (value, type) => {
    const price = Number(value);
    return type === 'display' ? currency.format(price) : price;
  }
};
```

## Exercise 6 - Read a nested JSON response

The response stores rows at `payload.records`. What is `dataSrc`?

**Answer:**

```js
ajax: {
  url: '/api/records',
  dataSrc: 'payload.records'
}
```

## Exercise 7 - Add one local record

Add `{ id: 8, name: 'Meera' }` to an existing table.

**Answer:**

```js
table.row.add({ id: 8, name: 'Meera' }).draw();
```

This updates browser data only. Persisting the record needs a server request.

## Exercise 8 - Keep the page during an Ajax refresh

What call reloads data without returning to the first page?

**Answer:**

```js
table.ajax.reload(null, false);
```

## Exercise 9 - Add an accessible status message

Write markup for a message that can announce a changing result count.

**Answer:**

```html
<p id="resultStatus" role="status" aria-live="polite"></p>
```

Update it with `textContent` so the message is treated as text.

## Exercise 10 - Protect server-side ordering

Why should the server map a client column index through an allow-list?

**Answer:** To ensure only known database column identifiers can be used in ordering. Values should be parameterized, and the user must be authorized for the requested records.

## Exercise 11 - Distinguish empty states

When should `zeroRecords` appear?

**Answer:** When data exists but the active search or filters match no rows. A truly empty dataset uses the empty-table message; a failed request needs a separate error message.

## Exercise 12 - Avoid a duplicate instance

How can you check before initializing a table that might already exist?

**Answer:**

```js
const element = document.querySelector('#orders');
if (element && !DataTable.isDataTable(element)) {
  new DataTable(element);
}
```

Prefer clear lifecycle ownership so this guard is only needed when the page can be mounted more than once.

## Coding challenge - build a filtered score table

Create a client-side table from objects with `name`, `group`, and `score`. Start with highest score first, make name values render as text, and provide a labeled group filter for the second column.

### Solved challenge

```html
<label for="groupFilter">Group</label>
<select id="groupFilter">
  <option value="">All groups</option>
  <option value="Blue">Blue</option>
  <option value="Gold">Gold</option>
</select>
<table id="scores">
  <thead><tr><th>Name</th><th>Group</th><th>Score</th></tr></thead>
</table>
```

```js
const scores = [
  { name: 'Asha', group: 'Blue', score: 92 },
  { name: 'Kabir', group: 'Gold', score: 87 },
  { name: 'Meera', group: 'Blue', score: 96 }
];

const table = new DataTable('#scores', {
  data: scores,
  order: [[2, 'desc']],
  columns: [
    { data: 'name', render: DataTable.render.text() },
    { data: 'group', render: DataTable.render.text() },
    { data: 'score' }
  ]
});

document.querySelector('#groupFilter').addEventListener('change', (event) => {
  table.column(1).search(event.currentTarget.value).draw();
});
```

Meera should appear first because `96` is the highest score. Selecting Blue leaves Asha and Meera.

## Review checklist

- Can you explain the difference between data source and processing mode?
- Can you map nested object properties to columns?
- Can you explain why server-side authorization cannot be replaced by hidden columns?
- Can you test empty, filtered, loading, and error states separately?
- Can you use the DataTables API instead of changing rendered table HTML directly?

## References

- [DataTables examples](https://datatables.net/examples/), [DataTables API reference](https://datatables.net/reference/api/)
