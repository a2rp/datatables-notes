# Chapter 023 - Load JSON Data with Ajax

## In this chapter

Ajax lets a table request data from an application without embedding every record in the original HTML. We will configure a request, understand its response, and map JSON properties to columns.

## What happens during an Ajax load?

1. The page initializes a DataTable.
2. DataTables sends a request to the configured endpoint.
3. The application returns JSON.
4. DataTables reads the records and draws the table.

This can separate page layout from changing data. It does not automatically make processing server-side; by default, the browser can still process all records it receives.

## Return a predictable JSON object

A response can use a `data` array:

```json
{
  "data": [
    { "name": "Desk lamp", "category": "Home", "price": 24.5 },
    { "name": "Notebook", "category": "Stationery", "price": 3.25 }
  ]
}
```

Configure the table:

```js
new DataTable('#products', {
  ajax: '/api/products',
  columns: [
    { data: 'name' },
    { data: 'category' },
    { data: 'price' }
  ]
});
```

The response's `data` array is the default row property. The `columns` entries map each object field to the matching heading position.

## Read a top-level array

An endpoint might return a JSON array directly:

```json
[
  { "name": "Desk lamp", "category": "Home", "price": 24.5 },
  { "name": "Notebook", "category": "Stationery", "price": 3.25 }
]
```

Set `dataSrc` to an empty string to tell DataTables that the response itself is the array:

```js
new DataTable('#products', {
  ajax: {
    url: '/api/products',
    dataSrc: ''
  },
  columns: [
    { data: 'name' },
    { data: 'category' },
    { data: 'price' }
  ]
});
```

The response shape and `dataSrc` must agree. If the array is under `results`, use `dataSrc: 'results'`.

## Keep the server response safe

The endpoint should return only fields the current user is allowed to see. Treat values from the response as untrusted data. Prefer text rendering for names and descriptions; avoid returning executable markup as data.

When cookies or authentication protect an endpoint, ensure the request uses the application's intended same-origin and authorization rules. A table configuration is not a permission check.

## A local JSON file during practice

For a simple local exercise, a project can contain `data/products.json` and point to its served path. Use a local development server. Opening a page directly from disk can prevent browser requests from loading local JSON because browsers restrict file access.

## Exercises with answers

### 1. What is the default row property for an object response in the example?

**Answer:** `data`.

### 2. What value should `dataSrc` use if the server response is a top-level array?

**Answer:** An empty string: `dataSrc: ''`.

### 3. If the JSON array is in a property named `results`, what should `dataSrc` be?

**Answer:** `dataSrc: 'results'`.

### 4. Does loading JSON through Ajax enforce the user's data permissions?

**Answer:** No. The application endpoint must authenticate and authorize the request and return only permitted fields.

## Coding challenge - display JSON course data

Configure `#courses` to load a response whose objects are inside a `results` property and show `title`, `level`, and `weeks`.

### Solved challenge

```js
new DataTable('#courses', {
  ajax: {
    url: '/api/courses',
    dataSrc: 'results'
  },
  columns: [
    { data: 'title' },
    { data: 'level' },
    { data: 'weeks' }
  ]
});
```

The server response must have a shape like `{ "results": [{ "title": "Web Basics", "level": "Beginner", "weeks": 4 }] }`. Add matching headings to the HTML table.

## Key takeaways

- Ajax loads changing data from an application endpoint.
- Match `dataSrc` to the exact location of the JSON row array.
- Match each column definition to the row object's property.
- The server must apply access rules and return safe, authorized data.

## References

- [DataTables Ajax data source](https://datatables.net/manual/ajax)
