# Chapter 024 - Understand Ajax Responses and Data Paths

## In this chapter

JSON can nest arrays and objects. `dataSrc` tells DataTables where the row array lives; `columns.data` tells it where each cell value lives inside a row.

## Find the row array

Consider this response:

```json
{
  "success": true,
  "payload": {
    "items": [
      { "id": 17, "name": "Desk lamp", "category": "Home" },
      { "id": 18, "name": "Notebook", "category": "Stationery" }
    ]
  }
}
```

The records are at `payload.items`, so configure:

```js
new DataTable('#products', {
  ajax: {
    url: '/api/catalog',
    dataSrc: 'payload.items'
  },
  columns: [
    { data: 'id' },
    { data: 'name' },
    { data: 'category' }
  ]
});
```

The dotted path navigates through nested object properties. If the response instead has a top-level `data` property, use `dataSrc: 'data'` or omit the property when that is the default shape.

## Read nested values within a row

A row can contain a nested object:

```json
{
  "data": [
    {
      "name": "Asha",
      "contact": { "city": "Pune", "email": "asha@example.test" }
    }
  ]
}
```

Map a nested property with a dotted `columns.data` path:

```js
columns: [
  { data: 'name' },
  { data: 'contact.city' },
  { data: 'contact.email' }
]
```

The table headings must be in the same three-column order. Avoid returning email addresses if the current viewer is not allowed to see them.

## Transform an unusual response carefully

If the server response needs more than a property path, a `dataSrc` function can return the array:

```js
ajax: {
  url: '/api/catalog',
  dataSrc: (json) => {
    if (!json || !json.payload || !Array.isArray(json.payload.items)) {
      return [];
    }
    return json.payload.items;
  }
}
```

This defensive example returns an empty array when the expected shape is missing. In a real application, also show a useful error state; returning an empty array alone can make a broken response look like a genuinely empty catalog.

## Diagnose a blank table

When a request succeeds but no rows appear:

1. Inspect the network response in browser developer tools.
2. Confirm the response is valid JSON.
3. Locate the exact array of row objects.
4. Set `dataSrc` to that array path.
5. Check that each `columns.data` path exists on each row.
6. Check the Console for warnings about missing properties.

## Exercises with answers

### 1. Where is the row array in `{ "payload": { "items": [...] } }`?

**Answer:** At the path `payload.items`.

### 2. What does `columns: [{ data: 'contact.city' }]` read?

**Answer:** The `city` property inside the row's `contact` object.

### 3. When is a `dataSrc` function useful?

**Answer:** When the response needs validation or transformation beyond selecting a simple property path.

### 4. Why is returning an empty array for every malformed response not enough?

**Answer:** It can hide a server or contract error as though the dataset were simply empty. The interface should report request or response problems clearly.

## Coding challenge - map nested employee data

The endpoint returns `payload.people`. Each person has `name` and nested `office.city`. Configure the source and two columns.

### Solved challenge

```js
new DataTable('#people', {
  ajax: {
    url: '/api/people',
    dataSrc: 'payload.people'
  },
  columns: [
    { data: 'name' },
    { data: 'office.city' }
  ]
});
```

The response must contain an array at `payload.people`; each row object must contain `name` and an `office` object with `city`.

## Key takeaways

- `dataSrc` locates the array of rows in an Ajax response.
- `columns.data` locates each value inside a row object.
- Dotted paths can address nested JSON properties.
- Validate response shape and show errors instead of silently masking failures.

## References

- [DataTables ajax.dataSrc](https://datatables.net/reference/option/ajax.dataSrc)
