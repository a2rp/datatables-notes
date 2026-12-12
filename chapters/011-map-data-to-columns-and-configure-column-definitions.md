# Chapter 011 - Map Data to Columns and Configure Column Definitions

## In this chapter

When rows are JavaScript objects, DataTables needs to know which property supplies each column. We will map properties, configure individual columns, and keep the mapping aligned with the header.

## Map object properties to headings

Suppose each order is an object:

```js
const orders = [
  { number: 'A-104', customer: 'Asha', total: 125.5 },
  { number: 'A-105', customer: 'Ravi', total: 82 }
];
```

The matching table needs three headings and three column definitions:

```html
<table id="orders">
  <thead>
    <tr><th>Order</th><th>Customer</th><th>Total</th></tr>
  </thead>
</table>
```

```js
new DataTable('#orders', {
  data: orders,
  columns: [
    { data: 'number' },
    { data: 'customer' },
    { data: 'total' }
  ]
});
```

The first column reads `number`, the second `customer`, and the third `total`. The display heading can use readable text; it does not need to match the property name.

## Configure a particular column

Each column definition can include behavior such as whether a column is searchable or orderable:

```js
new DataTable('#orders', {
  data: orders,
  columns: [
    { data: 'number' },
    { data: 'customer' },
    { data: 'total', searchable: false }
  ]
});
```

This leaves the total visible but excludes it from text search. Another property can prevent users from ordering by a column:

```js
{ data: 'actions', orderable: false, searchable: false }
```

An actions column often contains buttons rather than data worth sorting or searching.

## Use `columnDefs` for shared rules

`columnDefs` can apply a rule to a column index or set of indexes:

```js
new DataTable('#orders', {
  data: orders,
  columns: [
    { data: 'number' },
    { data: 'customer' },
    { data: 'total' }
  ],
  columnDefs: [
    { targets: 2, className: 'numeric', searchable: false }
  ]
});
```

Here, `targets: 2` refers to the third column. A rule can target several indexes, such as `[0, 2]`. Use explicit `columns` when every column has a different data source, and use `columnDefs` for additional reusable behavior.

## Match the shape carefully

The table header, each row's data, and the column configuration need to agree. If a table has three headings but only two mappings for object data, the third column has no source. If an object uses `total` but the mapping says `amount`, the result may be blank or produce a warning.

Check exact spelling and capitalization: `customerName` and `customername` are different property names.

## Exercises with answers

### 1. Which property feeds the second column in the example?

**Answer:** `customer`, because the second entry in `columns` is `{ data: 'customer' }`.

### 2. What does `targets: 2` mean?

**Answer:** The third column, since positions start at zero.

### 3. Why might an actions column use `orderable: false`?

**Answer:** Buttons such as Edit and Remove are controls, not meaningful values to sort alphabetically.

### 4. The table's last column is blank. What mapping detail should you verify first?

**Answer:** Check that the corresponding `columns` entry names a property that exists with the same spelling and case in every row object.

## Coding challenge - configure a student score table

Map `student`, `group`, and `score` object fields to three columns. Keep the score visible but exclude it from global search.

### Solved challenge

```js
const scores = [
  { student: 'Meera', group: 'Blue', score: 96 },
  { student: 'Kabir', group: 'Gold', score: 88 }
];

new DataTable('#scores', {
  data: scores,
  columns: [
    { data: 'student' },
    { data: 'group' },
    { data: 'score', searchable: false }
  ]
});
```

Create three table headings in the same order. The score is displayed and can still be ordered; only text searching for its value is disabled.

## Key takeaways

- The order of `columns` entries follows the order of the table headings.
- `data` maps an object property to one column.
- Per-column options control search, ordering, and other behavior.
- Verify property spelling and column counts when values are missing.

## References

- [DataTables columns.data](https://datatables.net/reference/option/columns.data)
