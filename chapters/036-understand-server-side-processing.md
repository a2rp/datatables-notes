# Chapter 036 - Understand Server-Side Processing

## In this chapter

Client-side processing is convenient when the browser can receive and work with the complete dataset. Server-side processing moves searching, ordering, and paging work to the application server.

## Why use server-side processing?

If a dataset contains hundreds of thousands of records, sending every row to every browser can consume bandwidth and memory. The server can query only the requested page and return the total counts needed for the table controls.

With server-side mode, each table draw can produce a request. Paging, ordering, and searching may all require fresh server data. This means the endpoint must be efficient and reliable.

## Enable the mode in the browser

```js
new DataTable('#orders', {
  processing: true,
  serverSide: true,
  ajax: '/api/orders',
  columns: [
    { data: 'number' },
    { data: 'customer' },
    { data: 'createdAt' },
    { data: 'total' }
  ]
});
```

The browser sends paging, search, order, and draw information to `/api/orders`. The server returns the requested rows and counts.

## Understand the request and response

A request can include values conceptually like:

```json
{
  "draw": 4,
  "start": 20,
  "length": 10,
  "search": { "value": "lamp" },
  "order": [{ "column": 3, "dir": "desc" }]
}
```

The numbers mean: draw sequence 4, skip the first 20 matching rows, return up to 10, search for `lamp`, and order by column index 3 descending. DataTables sends additional parameters; the server should parse only the fields it supports.

A successful response has this general shape:

```json
{
  "draw": 4,
  "recordsTotal": 8250,
  "recordsFiltered": 27,
  "data": [
    { "number": "O-214", "customer": "Asha", "createdAt": "2026-04-02", "total": 129.5 }
  ]
}
```

`recordsTotal` is the count before the current search, and `recordsFiltered` is the count after it. The `data` array contains only the requested page. Return the draw value as a validated integer to avoid reflecting arbitrary request text.

## Browser and server responsibilities

The browser displays controls and sends a request. The server must:

- authenticate the user;
- authorize which records and fields they may access;
- validate page size, offset, search, and order input;
- map column indexes to an allow-list of database fields;
- use parameterized queries for values;
- return accurate record counts and a consistent JSON response.

Never trust a hidden column, disabled button, or client-supplied role as proof of permission.

## Decide when to switch modes

There is no single row count that works for every application. Measure response size, query time, browser memory, and interaction speed. A small dataset may be simpler client-side; a large or permission-filtered dataset may need server-side processing.

## Exercises with answers

### 1. What does `start: 20` represent?

**Answer:** The offset: skip the first 20 records in the filtered and ordered result.

### 2. What is the difference between `recordsTotal` and `recordsFiltered`?

**Answer:** `recordsTotal` counts all authorized records before the search; `recordsFiltered` counts records remaining after filters.

### 3. Why validate and cast `draw` to an integer?

**Answer:** It is a sequence value from the request and should not be reflected as arbitrary untrusted text in the response.

### 4. May the server use a column index directly as an SQL column name?

**Answer:** No. Map the index through a fixed allow-list of known database fields.

## Coding challenge - design a safe response contract

For the request draw `7`, all matching records are `120`, filtered records are `18`, and the requested page contains two rows. Write the response object.

### Solved challenge

```json
{
  "draw": 7,
  "recordsTotal": 120,
  "recordsFiltered": 18,
  "data": [
    { "id": 31, "name": "Asha" },
    { "id": 44, "name": "Ravi" }
  ]
}
```

The `data` array includes only the requested page. In a real endpoint, counts and rows must all be scoped to records the current user is authorized to see.

## Key takeaways

- Server-side mode sends a request for table draws and returns one page of data.
- The response includes draw, total count, filtered count, and page rows.
- Validate all request values and allow-list sortable/searchable fields.
- Authentication and authorization belong on the server.

## References

- [Server-side processing manual](https://datatables.net/manual/server-side), [serverSide option](https://datatables.net/reference/option/serverSide)
