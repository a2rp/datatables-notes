# Chapter 032 - Select Rows and Build Bulk Actions

## In this chapter

The Select extension lets a visitor select one or more rows. A bulk action can then operate on the selected records, but the server must still confirm that the user may perform that action.

## Install and enable Select

Install the Select package that matches the project's DataTables styling integration, then load its JavaScript and stylesheet. The exact package setup depends on the project's bundler.

```js
new DataTable('#tickets', {
  select: {
    style: 'multi'
  },
  columns: [
    { data: 'id' },
    { data: 'subject' },
    { data: 'status' }
  ]
});
```

With multi-select enabled, a user can select several rows. Other selection styles may allow only one row or select rows by clicking a checkbox-like control, depending on configuration and extension version.

## Read selected records

```js
const table = new DataTable('#tickets', {
  select: { style: 'multi' },
  rowId: 'id',
  data: tickets,
  columns: [
    { data: 'id' },
    { data: 'subject' },
    { data: 'status' }
  ]
});

const selectedRows = table.rows({ selected: true }).data().toArray();
const selectedIds = selectedRows.map((ticket) => ticket.id);
console.log(selectedIds);
```

The IDs identify which records the visitor selected. A selection is just browser state; it does not grant permission to change those records.

## Build a bulk action safely

Before sending a bulk request, confirm the intended action with the user and ensure at least one row is selected:

```js
document.querySelector('#closeSelected').addEventListener('click', async () => {
  const selectedIds = table
    .rows({ selected: true })
    .data()
    .toArray()
    .map((ticket) => ticket.id);

  if (selectedIds.length === 0) {
    alert('Select at least one ticket.');
    return;
  }

  const confirmed = window.confirm(`Close ${selectedIds.length} selected tickets?`);
  if (!confirmed) return;

  const response = await fetch('/api/tickets/close', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ ids: selectedIds })
  });

  if (!response.ok) {
    alert('The tickets could not be updated.');
    return;
  }

  table.ajax.reload(null, false);
});
```

This is an instructional outline. A real application must include its authentication, CSRF protection where applicable, request validation, and server-side permission checks. The server must validate every ID and ensure the current user may close each requested ticket.

## Exercises with answers

### 1. What does `rows({ selected: true })` select?

**Answer:** The rows currently selected by the Select extension.

### 2. Does a selected row prove the user may edit it?

**Answer:** No. The server must check authorization for every record and operation.

### 3. Why check that `selectedIds.length` is greater than zero?

**Answer:** It avoids sending a meaningless bulk request and gives the user a clear instruction.

### 4. What should the application do if the bulk request fails?

**Answer:** Show a useful error and preserve or clearly refresh the selection so the user can retry or adjust it.

## Coding challenge - select and report rows

Enable multi-selection for `#members` and show the count after a user selects or deselects rows.

### Solved challenge

```js
const members = new DataTable('#members', {
  select: { style: 'multi' }
});
const selectedCount = document.querySelector('#selectedCount');

function updateSelectedCount() {
  const count = members.rows({ selected: true }).count();
  selectedCount.textContent = `${count} members selected`;
}

members.on('select', updateSelectedCount);
members.on('deselect', updateSelectedCount);
```

The page needs an element such as `<p id="selectedCount" role="status"></p>`. The handler updates a message; it does not change any server data.

## Key takeaways

- Select is an extension for row selection.
- Read selected records through the DataTables API.
- Confirm bulk actions and handle request failures.
- The server must authorize every bulk operation independently.

## References

- [Select extension](https://datatables.net/extensions/select/), [selected() API](https://datatables.net/reference/api/rows().selected())
