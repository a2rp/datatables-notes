# Chapter 047 - Build an Admin Table with Selection and Export

## Project goal

Create a fictional admin table where staff can select records, see the selected count, and export an approved CSV. The server remains responsible for access checks and changes.

## Step 1 - Load the needed extensions

This project needs the Select and Buttons extensions. Install and load versions compatible with the DataTables core and styling package. The CSV button module must also be available. Do not load multiple copies of core or an extension.

## Step 2 - Add the page controls

```html
<main>
  <h1>Practice request queue</h1>
  <p id="selectionStatus" role="status" aria-live="polite">0 requests selected</p>
  <button id="archiveSelected" type="button">Archive selected</button>
  <table id="requests">
    <caption>Fictional service requests</caption>
    <thead>
      <tr>
        <th scope="col">Request</th>
        <th scope="col">Team</th>
        <th scope="col">Status</th>
      </tr>
    </thead>
  </table>
</main>
```

## Step 3 - Configure selection and CSV export

```js
const requests = new DataTable('#requests', {
  ajax: '/api/requests',
  rowId: 'id',
  select: {
    style: 'multi'
  },
  layout: {
    topStart: {
      buttons: [
        {
          extend: 'csv',
          text: 'Export current requests',
          filename: 'practice-requests'
        }
      ]
    },
    topEnd: 'search',
    bottomStart: 'info',
    bottomEnd: 'paging'
  },
  columns: [
    { data: 'number', render: DataTable.render.text() },
    { data: 'team', render: DataTable.render.text() },
    { data: 'status', render: DataTable.render.text() }
  ]
});
```

The code assumes the Select and Buttons extensions and CSV export module have been imported. The data endpoint should return only fields the signed-in user may view.

## Step 4 - Report selection and submit an action

```js
const selectionStatus = document.querySelector('#selectionStatus');

function updateSelectionStatus() {
  const count = requests.rows({ selected: true }).count();
  selectionStatus.textContent = `${count} requests selected`;
}

requests.on('select', updateSelectionStatus);
requests.on('deselect', updateSelectionStatus);

document.querySelector('#archiveSelected').addEventListener('click', async () => {
  const ids = requests
    .rows({ selected: true })
    .data()
    .toArray()
    .map((request) => request.id);

  if (ids.length === 0) {
    selectionStatus.textContent = 'Select at least one request first.';
    return;
  }

  if (!window.confirm(`Archive ${ids.length} selected requests?`)) return;

  const response = await fetch('/api/requests/archive', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ ids })
  });

  if (!response.ok) {
    selectionStatus.textContent = 'The requests could not be archived.';
    return;
  }

  requests.ajax.reload(null, false);
});
```

This is a client example. A real application must include its CSRF protection, authentication, and authorization rules. The server must verify each ID and confirm the current user may archive each request. Never trust the selected IDs as permission.

## Step 5 - Review export safety

CSV export can include the current view depending on its configuration. Confirm which rows and columns are included. Do not export private fields merely because the browser has them. Treat values from users as untrusted; spreadsheet applications can interpret formula-like cell values as formulas. Neutralize such values using an export strategy appropriate to your users' spreadsheet tools.

## Exercises with answers

### 1. How does the code get selected IDs?

**Answer:** It reads selected row objects with `rows({ selected: true }).data()` and maps them to each object's `id` property.

### 2. Does Select authorize the archive action?

**Answer:** No. The server must authenticate the request and check access to each record and action.

### 3. What extension provides row selection?

**Answer:** The Select extension.

### 4. Why should CSV output be reviewed for formula-like values?

**Answer:** Spreadsheet programs may interpret values beginning with certain characters as formulas when the CSV is opened.

## Coding challenge - export a clear filename and report selected count

Add a CSV export called `team-requests` and update a status paragraph when rows are selected or deselected.

### Solved challenge

```js
layout: {
  topStart: {
    buttons: [{ extend: 'csv', filename: 'team-requests' }]
  }
}
```

```js
function showCount() {
  const count = requests.rows({ selected: true }).count();
  document.querySelector('#selectionStatus').textContent = `${count} selected`;
}

requests.on('select', showCount);
requests.on('deselect', showCount);
```

Load the Buttons and Select extensions before creating `requests`. The status text is feedback only; it does not change records or permissions.

## Project review

The page now supports selection, a status message, export, and a bulk action flow. The server must enforce permissions and data safety for both archive requests and exports.

## References

- [Select extension](https://datatables.net/extensions/select/), [Buttons extension](https://datatables.net/extensions/buttons/)
