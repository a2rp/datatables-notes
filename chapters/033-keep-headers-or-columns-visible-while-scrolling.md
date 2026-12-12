# Chapter 033 - Keep Headers or Columns Visible While Scrolling

## In this chapter

For long or wide tables, a reader can lose track of column headings or the record they are viewing. FixedHeader and FixedColumns extensions can keep selected table parts in view.

## Keep the header visible

Install and load the FixedHeader extension that matches the project's core and styling integration. Then enable it:

```js
new DataTable('#transactions', {
  fixedHeader: true
});
```

The heading remains visible as the visitor scrolls through a long table. To fix both the header and footer:

```js
fixedHeader: {
  header: true,
  footer: true
}
```

Do not enable a fixed footer unless the table has a useful footer and the page design needs it.

## Keep identifier columns visible

FixedColumns is useful with a wide, horizontally scrollable table. Load the FixedColumns extension and configure the number of columns to keep at the start:

```js
new DataTable('#wideReport', {
  scrollX: true,
  fixedColumns: {
    start: 1,
    end: 1
  }
});
```

This example keeps the first and last columns visible while the middle columns scroll. For a right-to-left interface, `start` and `end` adapt to the direction of the table.

Use fixed columns sparingly. Too many pinned columns leave little room for the data that should scroll.

## Check sticky offsets and layout

If the page has a fixed navigation bar, a sticky table header may appear underneath it. Adjust the extension's header offset using the option supported by the installed release. Test at different viewport sizes and page scroll positions.

Also check interactions with responsive behavior and horizontal scrolling. Fixed elements should not cover filters, trap focus, or make the page wider than the viewport.

## Exercises with answers

### 1. Which extension keeps a table header visible during page scroll?

**Answer:** FixedHeader.

### 2. Which extension can pin columns in a horizontally scrollable table?

**Answer:** FixedColumns.

### 3. Why combine `fixedColumns` with `scrollX` in a wide table example?

**Answer:** Horizontal scrolling allows the middle columns to move while the selected start/end columns remain in view.

### 4. What happens if too many columns are fixed on a small screen?

**Answer:** There may be too little space for the scrollable columns, making the table difficult to read.

## Coding challenge - pin a case number in a wide table

Enable horizontal scrolling for `#cases` and keep its first column visible.

### Solved challenge

```js
new DataTable('#cases', {
  scrollX: true,
  fixedColumns: {
    start: 1
  }
});
```

Load the compatible FixedColumns extension. The first column should contain a short, useful identifier such as a case number.

## Key takeaways

- FixedHeader keeps headings visible while scrolling vertically.
- FixedColumns pins selected columns in a wide, horizontally scrollable table.
- Load extensions that match the core version and styling package.
- Check offsets, responsive behavior, and small-screen usability.

## References

- [FixedHeader extension](https://datatables.net/extensions/fixedheader/), [FixedColumns extension](https://datatables.net/extensions/fixedcolumns/)
