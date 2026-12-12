# Chapter 001 - Start the DataTables Learning Roadmap

## In this chapter

You will learn what DataTables does, what it does not do, how its main parts fit together, and how to follow this course. The examples use fictional people and products.

## What is DataTables?

DataTables is a JavaScript table enhancement library. Start with a regular HTML table, then initialize it with DataTables to add useful table controls such as sorting, searching, page navigation, and a record count.

Imagine a school has a table of 500 students. Without controls, a visitor may have to scroll through every row to find one student. An interactive table can let the visitor type a name, sort by class, and move through smaller pages.

DataTables enhances the table in the browser. It is not a database, a server, or an access-control system. Your application still decides where data comes from, who is allowed to receive it, and how changes are saved.

## A normal table and an enhanced table

This is an ordinary HTML table:

```html
<table id="students">
  <thead>
    <tr><th>Name</th><th>Class</th><th>Score</th></tr>
  </thead>
  <tbody>
    <tr><td>Asha</td><td>Beginner</td><td>92</td></tr>
    <tr><td>Ravi</td><td>Intermediate</td><td>84</td></tr>
    <tr><td>Meera</td><td>Beginner</td><td>96</td></tr>
  </tbody>
</table>
```

After the library and its styling have been loaded, initialize the table:

```js
const studentsTable = new DataTable('#students', {
  pageLength: 5
});
```

The selector `#students` means “the element whose `id` is `students`.” The configuration object sets an option. Here, `pageLength: 5` asks the table to show up to five rows per page. With only three rows, all three remain visible.

In a small page, the script can run after the table markup, or after the browser reports that the document has loaded:

```js
document.addEventListener('DOMContentLoaded', () => {
  new DataTable('#students');
});
```

The setup chapter will explain how to load the required files in a real project. This first example assumes they are already available.

## The four familiar controls

- **Search** filters the displayed rows so you can find matching information.
- **Ordering** sorts rows, for example from the lowest price to the highest.
- **Paging** splits a long result into smaller pages.
- **Information** reports how many entries are displayed and how many match.

Example: in a product table, searching for `keyboard`, ordering the price column ascending, and choosing 10 rows per page are three separate actions.

## How the pieces fit together

1. HTML gives the page a table and column headings.
2. JavaScript selects that table and creates a DataTable instance.
3. Configuration options control features and presentation.
4. Data can come from the HTML, a JavaScript array, or an Ajax response.
5. DataTables draws the rows and responds to user actions.

For example, a small contact list may be written directly in HTML. A product list might be a JavaScript array. A changing order history might be loaded from an application endpoint as JSON.

## Browser processing and server processing

With **client-side processing**, the browser receives the whole dataset and performs searching, ordering, and paging. This is straightforward for a modest dataset.

With **server-side processing**, the browser asks the server for the current page and sends the current search and order information. The server performs the larger data operations and returns the requested rows. This is useful when sending every record to the browser would be slow or wasteful.

Example choice:

- A staff directory with 120 public entries can often be processed in the browser.
- A private transaction system with hundreds of thousands of records usually needs server-side filtering and strict server authorization.

The table control is never a substitute for server permission checks. Hiding a column in the browser does not make its value secret if the value was already sent to the browser.

## Course path

The early chapters review HTML tables and prepare a local project. Next, you will initialize tables, work with columns and data, add search and paging, load JSON, use the API, configure extensions, and build complete projects. The final chapters provide solved practice, a quiz, a glossary, and a study plan.

The code uses the `new DataTable(selector, options)` constructor style. DataTables APIs can differ by major version and by installed extensions, so keep your examples aligned with the version installed in your own project.

## Exercises with answers

### 1. What kind of problem does DataTables help solve?

**Answer:** It helps people view and interact with tabular data by adding features such as search, ordering, pagination, and table information.

### 2. Is DataTables a database?

**Answer:** No. It enhances a browser table. A database and server-side application are responsible for storing and authorizing data.

### 3. Which selector targets `<table id="orders">`?

**Answer:** `'#orders'`. The `#` prefix selects an element by its `id`.

### 4. What is the key difference between client-side and server-side processing?

**Answer:** Client-side processing handles the full dataset in the browser. Server-side processing asks the application server to handle operations and return the requested rows.

## Coding challenge - turn a static score table into an interactive table

Create the markup and initialization for a table with columns `Name`, `Subject`, and `Score`. Include two fictional learners and show 10 rows per page.

### Solved challenge

```html
<table id="scores">
  <thead>
    <tr>
      <th>Name</th>
      <th>Subject</th>
      <th>Score</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>Asha</td><td>Science</td><td>91</td></tr>
    <tr><td>Kabir</td><td>Mathematics</td><td>87</td></tr>
  </tbody>
</table>

<script>
  document.addEventListener('DOMContentLoaded', () => {
    new DataTable('#scores', {
      pageLength: 10
    });
  });
</script>
```

The table has a header and body, the `id` matches the selector, and the option sets a ten-row page size. This example assumes the DataTables files have already been added to the project.

## Key takeaways

- DataTables adds interactive behavior to an HTML table.
- Its common features include search, ordering, paging, and information.
- Data can come from markup, JavaScript, or a server response.
- Client-side and server-side processing suit different dataset sizes and needs.
- Security and data storage remain responsibilities of the application.

## References

- [DataTables manual](https://datatables.net/manual/)
