# Chapter 025 - Handle Loading, Empty, and Error Responses

## In this chapter

An Ajax table can be loading, successfully empty, filtered to no matches, or unable to load. These are different states and should not look identical.

## Enable a processing message

For a table that may take a moment to load, enable the processing indicator and configure the loading text:

```js
new DataTable('#products', {
  processing: true,
  ajax: '/api/products',
  language: {
    loadingRecords: 'Loading products…',
    emptyTable: 'No products have been added.',
    zeroRecords: 'No products match your search.'
  },
  columns: [
    { data: 'name' },
    { data: 'price' }
  ]
});
```

`loadingRecords` describes the fetch in progress. `emptyTable` describes a successful response with no rows. `zeroRecords` describes a search or filter with no matching rows.

## Show request failures separately

The table library can show its own technical warning when a request fails. A user-facing page should also communicate a useful, non-technical status. A custom Ajax function gives the application control over the fetch and its error state:

```html
<p id="loadStatus" role="status" aria-live="polite"></p>
<table id="products">
  <thead><tr><th>Name</th><th>Price</th></tr></thead>
</table>
```

```js
const status = document.querySelector('#loadStatus');

new DataTable('#products', {
  processing: true,
  ajax: async (_request, callback) => {
    status.textContent = 'Loading products…';

    try {
      const response = await fetch('/api/products', {
        headers: { Accept: 'application/json' }
      });

      if (!response.ok) {
        throw new Error(`Request failed with status ${response.status}`);
      }

      const result = await response.json();
      const rows = Array.isArray(result.data) ? result.data : [];
      callback({ data: rows });
      status.textContent = '';
    } catch (error) {
      console.error('Could not load products.', error);
      status.textContent = 'Products could not be loaded. Try again later.';
      callback({ data: [] });
    }
  },
  columns: [
    { data: 'name' },
    { data: 'price' }
  ]
});
```

The `callback` gives the result back to DataTables. On an error, the status tells the visitor the request failed; the empty table alone does not pretend that there were simply no products. In production, log appropriate details for maintainers without exposing stack traces or internal server messages to visitors.

## Add a retry button

Keep the instance in a variable so the page can reload data:

```js
const productsTable = new DataTable('#products', {
  ajax: '/api/products',
  columns: [
    { data: 'name' },
    { data: 'price' }
  ]
});

document.querySelector('#retryLoad').addEventListener('click', () => {
  productsTable.ajax.reload();
});
```

The page should include a button with `id="retryLoad"`. For a custom fetch function, make sure the status message is also updated appropriately on reload.

## Exercises with answers

### 1. What does `emptyTable` describe?

**Answer:** A successful table dataset with no rows.

### 2. What does `zeroRecords` describe?

**Answer:** A search or filter that produced no matching rows.

### 3. Should an HTTP 500 error be shown as “No products have been added”?

**Answer:** No. The server failed to provide a result. Show an error state and, where useful, a retry action.

### 4. Why use `role="status"` and `aria-live="polite"` on a changing status message?

**Answer:** They allow assistive technologies to announce updates without forcing focus away from the user's current control.

## Coding challenge - report an Ajax failure

Build a DataTables Ajax function that reports loading and failure states while returning an empty result to the table on failure.

### Solved challenge

```js
const loadMessage = document.querySelector('#loadMessage');

new DataTable('#directory', {
  ajax: async (_request, callback) => {
    loadMessage.textContent = 'Loading directory…';
    try {
      const response = await fetch('/api/directory');
      if (!response.ok) throw new Error('Directory request failed');
      const json = await response.json();
      callback({ data: Array.isArray(json.data) ? json.data : [] });
      loadMessage.textContent = '';
    } catch (error) {
      console.error(error);
      loadMessage.textContent = 'Directory could not be loaded.';
      callback({ data: [] });
    }
  },
  columns: [
    { data: 'name' },
    { data: 'team' }
  ]
});
```

The callback is always called, so DataTables can finish the draw. The separate status message distinguishes request failure from a successful empty list.

## Key takeaways

- Loading, empty data, no matches, and request errors are different states.
- Give users a clear loading and failure message.
- Call the DataTables Ajax callback with a predictable result.
- Log technical details responsibly and keep internal errors out of public messages.

## References

- [DataTables Ajax errors](https://datatables.net/manual/tech-notes/7)
