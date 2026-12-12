# Chapter 007 - Choose Between DOM, JavaScript, and Ajax Data

## In this chapter

A DataTable can read existing HTML rows, a JavaScript array, or data loaded asynchronously from an application. Each source fits a different situation.

## 1. Read rows already in the page

Use the DOM source when the server has already rendered the table or when the page contains a small fixed list.

```html
<table id="supplies">
  <thead><tr><th>Name</th><th>Count</th></tr></thead>
  <tbody>
    <tr><td>Paper</td><td>40</td></tr>
    <tr><td>Pencils</td><td>25</td></tr>
  </tbody>
</table>
```

```js
new DataTable('#supplies');
```

This is easiest when the rows already exist in HTML. Each body row is read as a row of cell values.

## 2. Use a JavaScript array

An array is useful when data is already available in the page's JavaScript:

```js
const supplies = [
  ['Paper', 40],
  ['Pencils', 25]
];

new DataTable('#supplies', {
  data: supplies
});
```

For arrays of objects, map each column to its property:

```js
const supplies = [
  { name: 'Paper', count: 40 },
  { name: 'Pencils', count: 25 }
];

new DataTable('#supplies', {
  data: supplies,
  columns: [
    { data: 'name' },
    { data: 'count' }
  ]
});
```

Do not provide both populated HTML body rows and a second data array unless you intentionally want to replace or manage the initial data. Pick one clear source for the table.

## 3. Load data with Ajax

Ajax is useful when data should come from an application endpoint rather than be embedded in the page. A JSON response might look like:

```json
{
  "data": [
    { "name": "Paper", "count": 40 },
    { "name": "Pencils", "count": 25 }
  ]
}
```

The table can read its rows from the response:

```js
new DataTable('#supplies', {
  ajax: '/api/supplies',
  columns: [
    { data: 'name' },
    { data: 'count' }
  ]
});
```

The path is an example route in your own application. The server must return valid JSON in the shape the table expects. A failed request should be handled and explained to the user; the browser should not be assumed to have loaded the data successfully.

## Choose with simple questions

- Are the rows already in the HTML? Use the DOM source.
- Is a small dataset already available in JavaScript? Use `data`.
- Does the data come from an application endpoint or change over time? Use Ajax.
- Is the complete dataset too large to download? Consider server-side processing in a later chapter.

Ajax and server-side processing are different. Ajax can load all rows once for client-side interaction. Server-side mode makes requests as the user pages, searches, or orders.

## Exercises with answers

### 1. You have 12 static FAQ records already in the HTML. Which source is simplest?

**Answer:** The DOM source, because the rows already exist in the page.

### 2. What does `{ data: 'count' }` mean in a column definition?

**Answer:** Read that column's value from the `count` property of each row object.

### 3. Does an Ajax table always use server-side processing?

**Answer:** No. Ajax describes loading. Processing may still happen in the browser after all rows are received.

### 4. Why should an endpoint return a predictable JSON shape?

**Answer:** The table needs to know where the array of records is and which properties belong to each column.

## Coding challenge - render JavaScript object data

Create a DataTable configuration for two courses with `course`, `level`, and `weeks` fields.

### Solved challenge

```js
const courses = [
  { course: 'Web Basics', level: 'Beginner', weeks: 4 },
  { course: 'Data Skills', level: 'Intermediate', weeks: 6 }
];

new DataTable('#courses', {
  data: courses,
  columns: [
    { data: 'course' },
    { data: 'level' },
    { data: 'weeks' }
  ]
});
```

Add a `#courses` table with three matching headings. DataTables reads each object's three properties and displays one row per object.

## Key takeaways

- Use DOM data for existing markup, JavaScript data for local arrays, and Ajax for application-provided data.
- Object data needs column-to-property mapping.
- Use one deliberate source for the initial rows.
- Ajax loading does not automatically enable server-side processing.

## References

- [DataTables data sources](https://datatables.net/manual/data/)
