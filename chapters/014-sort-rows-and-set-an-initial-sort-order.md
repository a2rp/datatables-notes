# Chapter 014 - Sort Rows and Set an Initial Sort Order

## In this chapter

Ordering lets a reader arrange rows by a column. We will set the initial order, understand ascending and descending, and sort by more than one column.

## Initial order uses zero-based column positions

```js
new DataTable('#members', {
  order: [[1, 'asc']]
});
```

This sorts by column index `1`, the second column, in ascending order. Text typically goes A to Z and numbers go low to high. Descending (`'desc'`) reverses that order.

For example, if the columns are `Name`, `Team`, and `Score`, then `[[2, 'desc']]` sorts highest score first.

## Sort by multiple columns

If multiple rows have the same primary value, a secondary sort can make the results more predictable:

```js
new DataTable('#members', {
  order: [
    [1, 'asc'],
    [0, 'asc']
  ]
});
```

This sorts by `Team` first, then alphabetically by `Name` among people on the same team. The array order expresses priority: first rule, then second rule.

## Choose a sensible default

Choose an initial order that helps a reader answer the page's main question:

- Recent activity list: newest date first.
- Product catalog: product name A to Z.
- Assessment results: highest score first.
- Invoice register: latest invoice date first.

An initial order is just the initial view. If ordering remains enabled, a visitor can choose a different column.

## Disable ordering only where needed

Some columns contain actions or decorative controls. Keep other columns sortable while disabling one column:

```js
new DataTable('#tickets', {
  columns: [
    { data: 'number' },
    { data: 'subject' },
    { data: 'status' },
    { data: 'actions', orderable: false }
  ],
  order: [[0, 'desc']]
});
```

Here the fourth column cannot be ordered, while the ticket number can. A click on an orderable header usually toggles ascending and descending order.

## Keep data orderable

If a column displays formatted values, preserve the raw value for the sort operation. A numeric price should sort numerically rather than as a text label such as `₹1,200`. The previous chapter shows how a render function can return different values for display and ordering.

## Exercises with answers

### 1. Which column does `order: [[0, 'desc']]` use?

**Answer:** The first column, in descending order.

### 2. How do you sort by team, then by name?

**Answer:** Use `order: [[teamIndex, 'asc'], [nameIndex, 'asc']]`, with indexes matching the table's actual column positions.

### 3. Why might an actions column be non-orderable?

**Answer:** Buttons are not useful sort values and may have identical or meaningless text.

### 4. The price column sorts `100`, `20`, `3` like words. What is likely wrong?

**Answer:** The values may be treated as text. Keep numeric source values and return numbers for the sort representation.

## Coding challenge - sort a due-date table

Create a default order for a table with columns `Task`, `Due date`, and `Owner`: soonest due dates first, then task name A to Z.

### Solved challenge

```js
new DataTable('#tasks', {
  order: [
    [1, 'asc'],
    [0, 'asc']
  ]
});
```

Column 1 is the date, so ascending order puts earlier ISO dates first. Column 0 provides a stable secondary order for tasks with the same date. Use a consistent sortable date format in the data.

## Key takeaways

- Column indexes start at zero.
- Use `'asc'` for ascending and `'desc'` for descending order.
- Multiple order rules run in the listed priority order.
- Keep numbers and dates in sort-friendly formats.

## References

- [DataTables order option](https://datatables.net/reference/option/order)
