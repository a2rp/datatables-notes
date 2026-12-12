# Chapter 026 - Refresh Data and Reload the Table Safely

## In this chapter

When table data changes on the server, you may need to request a fresh response. When it changes in the browser, use the table API rather than editing rendered rows directly.

## Reload an Ajax source

Keep the table instance, then call its Ajax API:

```js
const orders = new DataTable('#orders', {
  ajax: '/api/orders',
  columns: [
    { data: 'number' },
    { data: 'status' },
    { data: 'total' }
  ]
});

document.querySelector('#refreshOrders').addEventListener('click', () => {
  orders.ajax.reload();
});
```

`ajax.reload()` loads a new response and redraws the table. By default, it returns to the first page. Pass `null` for the completion callback and `false` as the second argument to keep the current page:

```js
orders.ajax.reload(null, false);
```

This is useful after an update when the visitor should stay in roughly the same part of the list.

## Avoid unnecessary repeated requests

Do not reload the table on every keystroke if the user is typing into an unrelated text field. Use an explicit refresh button, refresh after a completed action, or debounce a filter request. Too many requests can slow the page and the server.

Example: reload only after a successful save:

```js
async function saveStatus(orderId, newStatus) {
  const saved = await updateOrderStatus(orderId, newStatus);
  if (saved) {
    orders.ajax.reload(null, false);
  }
}
```

`updateOrderStatus` represents an application function that sends an authorized request and reports whether it succeeded.

## Update local data through the API

When the table uses local data, modify it with DataTables API methods so the internal data and display remain synchronized:

```js
const table = new DataTable('#tasks', {
  data: [
    { title: 'Check labels', status: 'Open' }
  ],
  columns: [
    { data: 'title' },
    { data: 'status' }
  ]
});

table.row.add({ title: 'Review contrast', status: 'Open' }).draw();
```

For a batch of records, add several rows and draw once:

```js
table.rows.add([
  { title: 'Test keyboard use', status: 'Open' },
  { title: 'Check phone layout', status: 'In progress' }
]).draw();
```

Directly changing a cell node with `textContent` may update what appears temporarily without updating the data DataTables uses for ordering and searching. Use an API setter and redraw instead.

## Exercises with answers

### 1. What does `ajax.reload()` do?

**Answer:** It requests data again from the configured Ajax source and redraws the table.

### 2. How do you reload while keeping the current page?

**Answer:** `table.ajax.reload(null, false);`.

### 3. Why should API methods be used instead of manually changing visible cell text?

**Answer:** DataTables maintains internal data for display, search, and ordering. Direct DOM changes can leave that data stale.

### 4. When is a good time to reload after an edit?

**Answer:** After the server confirms the authorized update succeeded.

## Coding challenge - add a task and refresh a remote list

Show how to add a local row through the API and how to reload a remote `#orders` table without resetting its page.

### Solved challenge

```js
const tasks = new DataTable('#tasks', {
  data: [],
  columns: [
    { data: 'title' },
    { data: 'status' }
  ]
});

tasks.row.add({ title: 'Review keyboard flow', status: 'Open' }).draw();

const orders = new DataTable('#orders', {
  ajax: '/api/orders',
  columns: [
    { data: 'number' },
    { data: 'status' }
  ]
});

orders.ajax.reload(null, false);
```

The task addition updates local table data. The order reload asks the server for fresh data and keeps the current page position.

## Key takeaways

- Use `ajax.reload()` when the remote source has changed.
- Pass `false` to preserve the current page during a reload.
- Use API methods to change local table data.
- Avoid unnecessary fetches and reload after successful application actions.

## References

- [DataTables API: ajax.reload](https://datatables.net/reference/api/ajax.reload())
