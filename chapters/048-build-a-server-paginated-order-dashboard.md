# Chapter 048 - Build a Server-Paginated Order Dashboard

## Project goal

Build a dashboard for a large order dataset. The browser will request one page at a time, send search and order information, and provide a status filter to the server.

## Step 1 - Create the dashboard layout

```html
<main>
  <h1>Practice order dashboard</h1>
  <label for="statusFilter">Order status</label>
  <select id="statusFilter">
    <option value="">All statuses</option>
    <option value="Open">Open</option>
    <option value="Shipped">Shipped</option>
    <option value="Cancelled">Cancelled</option>
  </select>
  <p id="dashboardStatus" role="status" aria-live="polite"></p>
  <table id="orders">
    <caption>Fictional order records</caption>
    <thead>
      <tr>
        <th scope="col">Order</th>
        <th scope="col">Customer</th>
        <th scope="col">Created</th>
        <th scope="col">Status</th>
        <th scope="col">Total</th>
      </tr>
    </thead>
  </table>
</main>
```

## Step 2 - Configure server-side mode

```js
const statusFilter = document.querySelector('#statusFilter');
const dashboardStatus = document.querySelector('#dashboardStatus');
const money = new Intl.NumberFormat('en-IN', {
  style: 'currency',
  currency: 'INR'
});

const orders = new DataTable('#orders', {
  processing: true,
  serverSide: true,
  pageLength: 25,
  lengthMenu: [25, 50, 100],
  ajax: {
    url: '/api/orders/table',
    type: 'POST',
    data: (request) => {
      request.status = statusFilter.value;
    }
  },
  order: [[2, 'desc']],
  columns: [
    { data: 'number', render: DataTable.render.text() },
    { data: 'customer', render: DataTable.render.text() },
    { data: 'createdAt' },
    { data: 'status', render: DataTable.render.text() },
    {
      data: 'total',
      render: (value, type) => {
        const amount = Number(value);
        if (!Number.isFinite(amount)) return type === 'display' ? '—' : '';
        return type === 'display' ? money.format(amount) : amount;
      }
    }
  ]
});

statusFilter.addEventListener('change', () => {
  orders.ajax.reload();
});
```

The custom `status` property is added to the request. The server must validate it and apply it with the other filters. The server-side response still needs the draw value, `recordsTotal`, `recordsFiltered`, and the requested page of `data`.

## Step 3 - Apply server rules

The endpoint should:

1. Authenticate the current user.
2. Scope records and counts to the user's authorized account or tenant.
3. Validate `start`, `length`, `draw`, search text, status, order index, and direction.
4. Map order indexes to a fixed list of permitted database columns.
5. Use parameterized queries for values.
6. Return only fields required by the dashboard.

The status selector is a filter request, not an authorization mechanism. A caller can change its value manually, so the endpoint must validate it independently.

## Step 4 - Verify the dashboard

- The first view shows the latest records according to the server's date ordering.
- Changing page sends a new request with a different offset.
- Searching reduces `recordsFiltered` and returns matching records.
- Choosing Open returns only open orders the user may access.
- The response count does not include another tenant's records.
- A failed request gives a useful error instead of pretending the dataset is empty.

## Exercises with answers

### 1. Why does the browser make multiple requests while using this table?

**Answer:** Server-side processing requests data for each draw, such as paging, searching, ordering, and changing filters.

### 2. What is the purpose of `request.status = statusFilter.value`?

**Answer:** It adds the selected status to the DataTables request so the endpoint can apply the custom filter.

### 3. Should `recordsTotal` include every account's orders?

**Answer:** No. The count must be scoped to the current user's authorized dataset.

### 4. Why does `ajax.reload()` run after status changes?

**Answer:** The server must return a new page using the newly selected status filter.

## Coding challenge - add a team filter

Add a team value to the request and reload when it changes.

### Solved challenge

```js
const teamFilter = document.querySelector('#teamFilter');

// In the existing DataTable ajax configuration, add the team value:
// data: (request) => {
//   request.status = statusFilter.value;
//   request.team = teamFilter.value;
// }

teamFilter.addEventListener('change', () => orders.ajax.reload());
```

Add a labeled `teamFilter` select to the page and update the existing `ajax.data` function as shown. Validate the chosen team on the server and make sure users only see teams they are authorized to access.

## Project review

This dashboard delegates filtering and paging to the server, sends a custom status filter, formats totals for display, and keeps data access on the server. Test query efficiency and authorization with realistic sample records before using the pattern in a real application.

## References

- [Server-side processing](https://datatables.net/manual/server-side), [paging API](https://datatables.net/reference/api/page())
