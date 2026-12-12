# Chapter 030 - Make Tables Adapt to Small Screens with Responsive Features

## In this chapter

Wide tables can be difficult to use on a phone. The Responsive extension can adapt visible columns to available space and provide access to lower-priority values.

## Add the matching extension package

Responsive is an extension, so the project needs its JavaScript and styling integration. In a package-based project, install the Responsive styling package that matches the DataTables styling integration:

```sh
npm install datatables.net-responsive-dt
```

Import its module and stylesheet in the project entry file:

```js
import 'datatables.net-responsive-dt';
import 'datatables.net-responsive-dt/css/responsive.dataTables.css';
```

Package names can vary with the chosen styling integration. Keep extension and core versions compatible and avoid loading the same extension twice.

## Enable responsive behavior

```js
new DataTable('#orders', {
  responsive: true,
  columns: [
    { data: 'number' },
    { data: 'customer' },
    { data: 'date' },
    { data: 'status' },
    { data: 'total' }
  ]
});
```

Responsive behavior adapts the table to the current viewport. Test with real content: a long customer name or status can take more space than a short sample value.

## Prioritize important information

Responsive priorities can guide which columns remain visible when space is limited:

```js
new DataTable('#orders', {
  responsive: true,
  columnDefs: [
    { targets: 0, responsivePriority: 1 },
    { targets: 1, responsivePriority: 2 },
    { targets: 4, responsivePriority: 3 }
  ]
});
```

Lower priority numbers indicate more important columns that should be retained sooner. Choose based on the user's task. For an order list, the order number and status may matter more than a secondary note.

Responsive behavior may hide a column from the main row and expose it through a details display. Hiding a column visually does not make its data private. Only send values the current user may access.

## Add a basic CSS fallback

Even with a responsive extension, the page should avoid forcing the whole viewport wider than the device:

```css
.table-shell {
  max-width: 100%;
  overflow-x: auto;
}
```

Wrap the table in `<div class="table-shell">` when a fallback horizontal scroll is useful. Ensure users can still discover and reach all important content.

## Exercises with answers

### 1. Is Responsive included automatically in every DataTables installation?

**Answer:** No. It is an extension and must be added using a compatible package or asset set.

### 2. What should receive the highest responsive priority?

**Answer:** The columns most important to the user's task, such as an order identifier or status.

### 3. If a column is hidden on a phone, is its data secret?

**Answer:** No. If it was sent to the browser, a user may inspect it. Do not send data the viewer is not allowed to see.

### 4. Why test with realistic values?

**Answer:** Long labels and values can change which columns fit and reveal layout problems that short sample values hide.

## Coding challenge - prioritize a course list

Enable Responsive for `#courses`. Keep the course name first priority, level second, and optional duration third.

### Solved challenge

```js
new DataTable('#courses', {
  responsive: true,
  columnDefs: [
    { targets: 0, responsivePriority: 1 },
    { targets: 1, responsivePriority: 2 },
    { targets: 2, responsivePriority: 3 }
  ]
});
```

The name remains most important. Verify the actual mobile details behavior and adjust priorities to match what learners need to see.

## Key takeaways

- Responsive is an extension with its own assets.
- Set priorities according to the user's task, not arbitrary column order.
- Test at narrow widths with realistic content.
- A hidden browser column is not a security boundary.

## References

- [DataTables Responsive extension](https://datatables.net/extensions/responsive/), [Responsive manual](https://datatables.net/extensions/responsive/)
