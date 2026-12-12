# Chapter 003 - Review HTML Tables, JavaScript, and jQuery Basics

## In this chapter

Before enhancing a table, make sure its HTML and JavaScript foundations are clear. These skills make DataTables easier to set up and debug.

## Build a meaningful HTML table

Use `<table>` for tabular data, `<thead>` for its headings, and `<tbody>` for its records. A caption can tell readers what the table describes. Use `<th>` for headings and `<td>` for ordinary data cells.

```html
<table id="inventory">
  <caption>Current practice inventory</caption>
  <thead>
    <tr>
      <th scope="col">Item</th>
      <th scope="col">Quantity</th>
      <th scope="col">Status</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>Markers</td><td>18</td><td>Available</td></tr>
    <tr><td>Notebooks</td><td>6</td><td>Reorder soon</td></tr>
  </tbody>
</table>
```

`scope="col"` states that a heading describes its column. This helps assistive technology connect a cell with the right heading. Keep each body row aligned with the same number of columns as the header.

Avoid using spaces or punctuation in IDs when a simple name works. The `inventory` ID can be selected as `#inventory` in CSS or JavaScript.

## JavaScript selectors and objects

JavaScript can find a page element with `document.querySelector`:

```js
const tableElement = document.querySelector('#inventory');
console.log(tableElement); // the table element, or null if it is missing
```

The `const` keyword creates a binding that cannot be reassigned. The element itself can still be modified by APIs. Always confirm the selector matches the actual markup.

Data may be represented as objects:

```js
const item = {
  name: 'Markers',
  quantity: 18,
  available: true
};

console.log(item.name);      // Markers
console.log(item.quantity); // 18
```

An array can hold several records:

```js
const items = [
  { name: 'Markers', quantity: 18 },
  { name: 'Notebooks', quantity: 6 }
];

console.log(items[0].name); // Markers; array indexes start at zero
```

## Run code after the document is ready

If a script runs before its table has been parsed, the selector may return `null`. Put the script after the table, or wait for the document event:

```js
document.addEventListener('DOMContentLoaded', () => {
  const table = document.querySelector('#inventory');
  if (!table) {
    console.error('The inventory table was not found.');
    return;
  }

  new DataTable(table);
});
```

This uses a DOM element directly instead of a selector string. The check gives a helpful message rather than trying to initialize a missing element.

## A note about jQuery

Many older DataTables examples use jQuery syntax such as `$('#inventory').DataTable()`. Existing projects may use that style. Modern DataTables usage can also use the `DataTable` constructor, as shown in these notes. Do not mix the two initialization styles on the same table; initialize it once and keep the project consistent with its installed version.

## Exercises with answers

### 1. What is the usual purpose of `<thead>`?

**Answer:** It groups the table's heading rows, usually containing column labels.

### 2. What does `document.querySelector('#inventory')` search for?

**Answer:** The first element whose `id` attribute is `inventory`.

### 3. What value does `items[0].name` produce in the example?

**Answer:** `Markers`. The first array item has index zero.

### 4. Why should a table be initialized after its markup is available?

**Answer:** Otherwise the selector might not find the element, so DataTables would have no table to enhance.

## Coding challenge - safely initialize a table

Write code that finds `#orders`, prints a clear error if it is missing, and otherwise creates a DataTable.

### Solved challenge

```js
document.addEventListener('DOMContentLoaded', () => {
  const ordersElement = document.querySelector('#orders');

  if (ordersElement === null) {
    console.error('Cannot initialize DataTables: #orders was not found.');
    return;
  }

  new DataTable(ordersElement);
});
```

The early `return` stops the callback when the table is missing. When it exists, the constructor runs exactly once.

## Key takeaways

- Use table headings and body sections to give data a clear structure.
- Use unique, simple IDs to select table elements.
- JavaScript objects and arrays are common data shapes for table records.
- Wait until markup exists before initializing a table.
- Keep one initialization style per table and follow the installed version.

## References

- [DataTables installation](https://datatables.net/manual/installation)
