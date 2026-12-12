# Chapter 008 - Write Accessible and Well-Structured Table Markup

## In this chapter

DataTables works best when the original HTML describes the data clearly. Strong markup also helps keyboard users, screen-reader users, and people reading the page without custom styles.

## Give the table a purpose

Use a caption or a nearby heading to explain what the rows represent. A caption is part of the table and is announced with its content by many assistive technologies.

```html
<table id="payments">
  <caption>Practice payments for the current month</caption>
  <thead>
    <tr>
      <th scope="col">Reference</th>
      <th scope="col">Date</th>
      <th scope="col">Amount</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>P-104</td><td>2026-03-02</td><td>18.00</td></tr>
    <tr><td>P-105</td><td>2026-03-04</td><td>42.50</td></tr>
  </tbody>
</table>
```

Each `<th scope="col">` labels a column. For a table where the first cell identifies a row, use a row heading:

```html
<tr>
  <th scope="row">P-104</th>
  <td>2026-03-02</td>
  <td>18.00</td>
</tr>
```

This lets a reader understand that the date and amount belong to payment P-104.

## Keep the structure predictable

- Put column labels in `<thead>`.
- Put records in `<tbody>`.
- Use one data value per cell.
- Keep the number and order of columns consistent across rows.
- Use a real table for relationships between row and column values; do not use a table just to position page content.

DataTables maps values by column position or by configured object property. If one row has an extra cell, values can shift into the wrong columns or initialization can fail.

## Avoid ambiguous headings

Prefer `Order date` over `Date` if the table also includes a delivery date. Prefer `Available quantity` over `Count` if the meaning might be unclear. Headings should be short but specific enough to make sense outside the surrounding code.

For a value that is understandable only with a unit, put the unit in the heading or the displayed value. Example: `Weight (kg)` with `4.2`, or `Weight` with `4.2 kg`. Keep a consistent format in the column.

## Table controls need context too

When adding custom controls, give each input a label. A placeholder such as `Filter by status` is a hint, not a replacement for a proper accessible label. Keep focus visible and make sure controls remain usable when the page is zoomed or narrow.

## Exercises with answers

### 1. What does `<th scope="col">Amount</th>` communicate?

**Answer:** `Amount` is a heading for the cells in its column.

### 2. When might `scope="row"` be useful?

**Answer:** When a cell identifies the record for the other values in the same row, such as an order number or a person's name.

### 3. One body row contains four cells, but the header has three. What should you do?

**Answer:** Correct the markup so every record row follows the same three-column structure, or deliberately redesign the table with a consistent schema.

### 4. Is a placeholder enough to label a custom search input?

**Answer:** No. Add a visible label or an appropriate programmatic label so the purpose remains available after the placeholder disappears.

## Coding challenge - build an accessible task table

Create a table with a caption and columns `Task`, `Owner`, and `Due date`. Use `scope` correctly.

### Solved challenge

```html
<table id="tasks">
  <caption>Open practice tasks</caption>
  <thead>
    <tr>
      <th scope="col">Task</th>
      <th scope="col">Owner</th>
      <th scope="col">Due date</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">Check page labels</th>
      <td>Asha</td>
      <td>2026-04-12</td>
    </tr>
    <tr>
      <th scope="row">Review sample data</th>
      <td>Kabir</td>
      <td>2026-04-15</td>
    </tr>
  </tbody>
</table>
```

The caption identifies the table, the header row labels columns, and each task name labels its own row.

## Key takeaways

- Semantic table markup communicates relationships, not just appearance.
- Captions and explicit headings provide useful context.
- Keep each row aligned with the same column structure.
- Give custom table controls proper labels and visible keyboard focus.

## References

- [DataTables accessibility](https://datatables.net/manual/accessibility)
