# Chapter 040 - Improve Performance for Large Tables

## In this chapter

Large tables can be slow to download, process, and draw. We will measure the bottleneck and choose improvements that match the data size and user needs.

## Measure before changing settings

Check the user-visible delay and use browser developer tools to inspect:

- network response size and time;
- JavaScript time during initialization and redraw;
- number of DOM rows created;
- slow render functions or repeated calculations;
- server query and response time.

A slow table may be waiting for the server rather than struggling to draw. Measure each part before optimizing.

## Keep the page's data set reasonable

For moderate datasets, client-side processing can provide fast local search and paging after a single load. Avoid returning large fields the table does not show. A 20,000-row response with long descriptions wastes bandwidth if the page only needs a name and status.

For much larger or frequently changing data, server-side processing can return only the current page. The server still needs efficient indexes and queries; moving work server-side does not automatically make it fast.

## Defer creation of row elements

DataTables can defer creating row nodes until they are needed for display:

```js
new DataTable('#products', {
  deferRender: true,
  pageLength: 25,
  ajax: '/api/products',
  columns: [
    { data: 'name' },
    { data: 'category' },
    { data: 'price' }
  ]
});
```

This can reduce initial DOM work for Ajax- or JavaScript-sourced data. Verify whether it is already enabled by default in the installed release; setting it explicitly may still make the performance intention clear.

## Keep rendering inexpensive

Render functions may run often for display, search, ordering, and redraw. Avoid expensive repeated work inside them:

- do not make network requests from a renderer;
- do not repeatedly parse the same large data structure;
- precompute stable values on the server or when preparing the dataset;
- return the simplest value that supports the required operation.

Example: create a preformatted display field once while preparing local data, while keeping the numeric `price` value for sorting.

## Use a virtual scrolling extension only when needed

For some large client-side datasets, Scroller can create a virtual scrolling experience, drawing only the rows around the visible area. It is an extension with additional setup and behavior to test. It is not a replacement for server-side processing when downloading all records is itself the bottleneck.

## Avoid overloading each draw

Keep event handlers and footer calculations small. A heavy callback that recalculates the entire dataset on every keystroke can make search feel laggy. Debounce expensive external requests, or apply filters on the server when that better fits the dataset.

## Exercises with answers

### 1. What should you measure before enabling performance options?

**Answer:** Network time and size, initialization and redraw time, DOM work, renderer cost, and server query time.

### 2. What can `deferRender` reduce?

**Answer:** The number of row DOM nodes created up front for data-sourced tables.

### 3. Does virtual scrolling solve a very large download?

**Answer:** No. It can reduce rendered DOM work, but the data may still need to be downloaded. Server-side processing addresses transferring only the current result page.

### 4. Why should renderers avoid network requests?

**Answer:** They can run many times during draws and ordering, causing repeated requests and unpredictable performance.

## Coding challenge - tune a moderate Ajax table

Configure a 25-row Ajax table with deferred row rendering and three focused columns.

### Solved challenge

```js
new DataTable('#catalog', {
  ajax: '/api/catalog',
  deferRender: true,
  pageLength: 25,
  columns: [
    { data: 'name' },
    { data: 'category' },
    { data: 'price' }
  ]
});
```

The endpoint should return only the fields needed by the table. Measure the result before deciding whether server-side processing or a virtual scrolling extension is needed.

## Key takeaways

- Measure network, server, JavaScript, and DOM work separately.
- Return only fields the table needs.
- Deferred rendering can reduce DOM creation for data-sourced tables.
- Use server-side processing when dataset transfer or client processing is too expensive.
- Keep renderers and draw callbacks lightweight.

## References

- [DataTables performance manual](https://datatables.net/manual/tech-notes/3), [deferRender option](https://datatables.net/reference/option/deferRender)
