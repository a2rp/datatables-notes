# Chapter 006 - Build Your First Interactive DataTable

## In this chapter

We will take a regular table, initialize it, and learn how to tell whether the setup worked.

## Start with valid markup

The following page has a heading row and three sample records. DataTables will use the existing rows as its starting data.

```html
<table id="books" class="display">
  <caption>Practice book collection</caption>
  <thead>
    <tr>
      <th scope="col">Title</th>
      <th scope="col">Author</th>
      <th scope="col">Year</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>The River Map</td><td>Nila Sen</td><td>2021</td></tr>
    <tr><td>Small Signals</td><td>Dev Rao</td><td>2023</td></tr>
    <tr><td>Cloud Garden</td><td>Mira Das</td><td>2020</td></tr>
  </tbody>
</table>
```

Add the initialization to the JavaScript entry file after importing the constructor and the CSS in the project setup:

```js
const books = new DataTable('#books', {
  pageLength: 2,
  order: [[2, 'desc']]
});
```

With three records and a page length of two, the user can move to a second page. The `order` option sorts by the third column (`2`) from newest year to oldest (`'desc'`).

## What initialization means

Creating a DataTable instance reads the table and enhances it with controls and interaction. Keep the instance in a variable if later code needs to call its API. For example, `books` refers to the created instance.

Initialize only once. If code runs twice and tries to initialize the same table again, the library may warn that the table already has an instance. Avoid this by putting initialization in one predictable place, such as a page entry point or component mount function.

## Confirm that it worked

- The search input appears.
- Column headings can be ordered when ordering is enabled.
- The page length is limited to two rows in this example.
- The information and page navigation controls appear for three rows.
- No constructor, selector, or missing stylesheet errors appear in the Console.

If there are no controls, check that the JavaScript file ran and the selector matches. If there are controls but no styling, check the stylesheet import. If the page has a different number of columns in one row, fix the markup first.

## Add a simple option

Options are JavaScript object properties. For example, this turns off ordering while keeping the other defaults:

```js
new DataTable('#books', {
  ordering: false
});
```

This changes behavior for all columns. Later, you will learn how to disable ordering for just one column.

## Exercises with answers

### 1. What does `pageLength: 2` mean?

**Answer:** Show up to two matching rows on each page.

### 2. In `order: [[2, 'desc']]`, which column is sorted?

**Answer:** The third column, because indexes begin at zero.

### 3. The search input does not appear. Name two things to inspect.

**Answer:** Confirm initialization ran and the table selector is correct; also check the Console for errors and confirm the DataTables JavaScript was imported.

### 4. Why should the same table not be initialized in two separate scripts?

**Answer:** Duplicate initialization can cause warnings and conflicting state. One part of the application should own the instance.

## Coding challenge - initialize a staff table

Initialize `#staff` with 3 rows per page and sort the first column alphabetically.

### Solved challenge

```js
const staffTable = new DataTable('#staff', {
  pageLength: 3,
  order: [[0, 'asc']]
});
```

The first column has index `0`. Ascending order arranges text from A to Z. The HTML must contain a table with `id="staff"` before this code runs.

## Key takeaways

- Start with a structurally correct HTML table.
- Create one DataTable instance for the table.
- Use options to adjust page size and initial order.
- Check the rendered controls and browser Console to verify the setup.

## References

- [DataTables manual](https://datatables.net/manual/)
