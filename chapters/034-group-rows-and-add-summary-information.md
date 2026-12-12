# Chapter 034 - Group Rows and Add Summary Information

## In this chapter

Grouping can make a long table easier to scan by placing related records under shared labels. The RowGroup extension groups rows using a selected data property.

## Group records by a field

Install and load the RowGroup extension that matches the table project. Each row object needs a grouping value:

```js
const products = [
  { name: 'Desk lamp', category: 'Home', price: 24.5 },
  { name: 'Notebook', category: 'Stationery', price: 3.25 },
  { name: 'Travel mug', category: 'Kitchen', price: 12 }
];

new DataTable('#products', {
  data: products,
  rowGroup: {
    dataSrc: 'category'
  },
  order: [[1, 'asc']],
  columns: [
    { data: 'name' },
    { data: 'category' },
    { data: 'price' }
  ]
});
```

The extension inserts group headings based on `category`. Sorting by category keeps like groups together. Your headings and data columns still need to match.

## Add a count to each group label

The group start renderer can add a count:

```js
rowGroup: {
  dataSrc: 'category',
  startRender: (rows, group) => `${group} (${rows.count()} products)`
}
```

For example, a group with two records may display `Home (2 products)`. Keep the label clear. If group values come from untrusted users and the renderer creates HTML, use a safe text strategy; do not inject raw values into HTML templates.

## Calculate a simple footer total

If a numeric `price` column is present, a footer callback can calculate a total for the currently filtered rows:

```js
footerCallback: function () {
  const api = this.api();
  const values = api.column(2, { search: 'applied' }).data().toArray();
  const total = values.reduce((sum, value) => sum + Number(value || 0), 0);
  api.column(2).footer().textContent = `Filtered total: ${total.toFixed(2)}`;
}
```

The table needs a footer cell for column 2. The `search: 'applied'` selector means the total follows the active search. For currency totals, format the result with `Intl.NumberFormat` and define whether rounding occurs per item or only after summing.

## Make group behavior predictable

- Use a stable grouping property such as category, team, or month.
- Sort by the grouping property so related rows are adjacent.
- Check how missing group values should be labeled.
- Recalculate summaries after filtering or data changes.
- Do not treat group labels or totals as permission rules.

## Exercises with answers

### 1. What does `rowGroup.dataSrc` identify?

**Answer:** The row property used to decide which records belong to each group.

### 2. Why sort by the same property used for grouping?

**Answer:** It keeps records with the same group value together in the display.

### 3. What does `rows.count()` return in the group renderer?

**Answer:** The number of rows in that group.

### 4. Should a group heading be used to decide whether a user can access records?

**Answer:** No. Grouping is presentation. The application server must enforce access.

## Coding challenge - group courses by level

Group a course table by `level` and show the number of courses in each group.

### Solved challenge

```js
new DataTable('#courses', {
  data: [
    { title: 'HTML Basics', level: 'Beginner' },
    { title: 'CSS Layout', level: 'Beginner' },
    { title: 'Async JavaScript', level: 'Intermediate' }
  ],
  order: [[1, 'asc']],
  rowGroup: {
    dataSrc: 'level',
    startRender: (rows, level) => `${level} (${rows.count()} courses)`
  },
  columns: [
    { data: 'title' },
    { data: 'level' }
  ]
});
```

Load the compatible RowGroup extension and create a table with matching headings. The group summary updates from the rows in each group.

## Key takeaways

- RowGroup organizes related records under a shared property.
- Grouping labels can show useful counts.
- Footer callbacks can summarize filtered numeric values.
- Recalculate summaries as the displayed data changes.

## References

- [RowGroup extension](https://datatables.net/extensions/rowgroup/), [rowGroup option](https://datatables.net/reference/option/rowGroup)
