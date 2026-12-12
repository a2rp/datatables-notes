# Chapter 027 - Add, Update, Remove, and Find Rows with the API

## In this chapter

DataTables provides API methods for working with its rows. We will add records, read and update a row, remove a row, and understand why an API update is different from changing the page HTML.

## Add one or more rows

```js
const table = new DataTable('#tasks', {
  data: [{ title: 'Review labels', status: 'Open' }],
  columns: [
    { data: 'title' },
    { data: 'status' }
  ]
});

table.row.add({ title: 'Check contrast', status: 'In progress' }).draw();
```

For several records, use `rows.add()` and draw once:

```js
table.rows.add([
  { title: 'Test search', status: 'Open' },
  { title: 'Review phone view', status: 'Open' }
]).draw();
```

Each object must match the configured columns. Adding a row changes the table in the browser; it does not automatically save the new record to a database.

## Read and update a row

Read a selected row's data:

```js
const firstTask = table.row(0).data();
console.log(firstTask.title);
```

Update the row by setting a new data object and redrawing:

```js
const updatedTask = {
  ...firstTask,
  status: 'Complete'
};

table.row(0).data(updatedTask).draw(false);
```

`draw(false)` redraws while retaining the current paging position. Use a stable record identifier in real applications instead of relying on a row's current visual position, because sorting and searching can change what appears first.

For example, with a configured `rowId` and matching row IDs, a stable selector can address an ID-based row:

```js
const table = new DataTable('#tasks', {
  rowId: 'id',
  data: [{ id: 'task-17', title: 'Review labels', status: 'Open' }],
  columns: [
    { data: 'title' },
    { data: 'status' }
  ]
});

table.row('#task-17').data({
  id: 'task-17',
  title: 'Review labels',
  status: 'Complete'
}).draw(false);
```

## Remove a row

```js
table.row('#task-17').remove().draw(false);
```

This removes the row from the DataTable's current client-side data. For a real application, first send an authorized delete request to the server and only remove or refresh the row after the server confirms success.

## Read row data for a summary

```js
const rows = table.rows({ search: 'applied' }).data().toArray();
console.log(`There are ${rows.length} matching tasks.`);
```

The selector option `search: 'applied'` asks for rows that remain after the current search. Use API selections intentionally, because the full dataset and the currently displayed page are not always the same set of rows.

## Exercises with answers

### 1. Which method adds several records?

**Answer:** `table.rows.add(arrayOfRecords)`.

### 2. Does `table.row.add(record)` save data to a database?

**Answer:** No. It updates the table's client-side data. The application must separately send and confirm a server request.

### 3. Why prefer a stable ID over row index `0` for an edit?

**Answer:** Sorting and filtering can change which record appears at index zero.

### 4. What does `.draw(false)` help preserve?

**Answer:** It redraws the table without resetting the current paging position.

## Coding challenge - add and complete a task

Create a small task table, add a second task, then update the first task to `Complete`.

### Solved challenge

```js
const table = new DataTable('#tasks', {
  data: [{ id: 't1', title: 'Check headings', status: 'Open' }],
  rowId: 'id',
  columns: [
    { data: 'title' },
    { data: 'status' }
  ]
});

table.row.add({
  id: 't2',
  title: 'Test search',
  status: 'Open'
}).draw();

const first = table.row('#t1').data();
table.row('#t1').data({ ...first, status: 'Complete' }).draw(false);
```

The unique IDs let the code select each record reliably. These changes are still local to the browser until an application endpoint saves them.

## Key takeaways

- Use row and rows APIs to keep DataTables' data synchronized with its display.
- Draw after API updates to refresh the visible table.
- Use stable IDs for records that can be edited or removed.
- Treat database persistence as a separate, authorized server operation.

## References

- [DataTables API: rows.add()](https://datatables.net/reference/api/rows.add/), [row().data()](https://datatables.net/reference/api/row().data())
