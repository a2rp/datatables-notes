# Chapter 002 - Understand DataTables and Interactive Tables

## In this chapter

We will look more closely at what an interactive data table is, what DataTables manages for you, and what your application must still do.

## A table is a small data grid

A table organizes records into rows and fields into columns. For example, one product record might contain an ID, a name, a category, a price, and whether it is in stock.

| ID | Product | Category | Price | In stock |
|---:|---|---|---:|---|
| 101 | Desk lamp | Home | 24.50 | Yes |
| 102 | Notebook | Stationery | 3.25 | Yes |
| 103 | Travel mug | Kitchen | 12.00 | No |

DataTables can enhance a regular HTML table with controls for finding, sorting, and browsing records. The table still has a normal HTML structure underneath, which helps keep the content understandable and lets the browser present it as a table.

## The table's moving parts

- The **header** names the fields.
- Each **body row** represents one record.
- Each **cell** contains one field value.
- **Configuration** describes how the table should behave.
- **Controls** let the user search, choose a page size, and move between pages.
- The **API** lets your JavaScript inspect or change table data after setup.

A compact example of the configuration idea:

```js
const products = new DataTable('#products', {
  pageLength: 10,
  order: [[3, 'asc']],
  searching: true
});
```

The array `[3, 'asc']` means sort the fourth column in ascending order; column positions start at zero, so `3` is the fourth column. Later chapters explain ordering and options in detail.

## Data source is different from processing mode

Beginners often mix up two questions:

1. **Where does the table get its starting data?** The data source can be HTML markup, a JavaScript array, or an Ajax response.
2. **Where does filtering and ordering happen?** Processing can happen in the browser or on the server.

These are independent choices. For example, an Ajax request can load a modest JSON dataset that is then processed entirely in the browser. Ajax does not automatically mean server-side processing.

### HTML source example

```html
<tbody>
  <tr><td>101</td><td>Desk lamp</td><td>24.50</td></tr>
  <tr><td>102</td><td>Notebook</td><td>3.25</td></tr>
</tbody>
```

### JavaScript source example

```js
const rows = [
  { id: 101, product: 'Desk lamp', price: 24.50 },
  { id: 102, product: 'Notebook', price: 3.25 }
];

new DataTable('#products', {
  data: rows,
  columns: [
    { data: 'id' },
    { data: 'product' },
    { data: 'price' }
  ]
});
```

Each `columns` entry tells DataTables which object property supplies that column's value.

## What it handles and what it does not

DataTables can present records and let a user interact with them. Your application remains responsible for loading the library, choosing a safe data source, defining columns, validating server input, checking user permissions, and persisting edits.

For instance, removing a row from the browser display does not delete its database record. A separate authorized server request is needed for a real delete operation.

Likewise, `columns: [{ data: 'email' }]` means the browser receives and displays email data. If a viewer should not see an email address, the server must not send it to that viewer.

## When to use a table

Tables work well when readers need to compare values across records, such as:

- invoice number, date, customer, and total;
- student name, class, and score;
- product name, stock status, and price;
- support ticket, priority, owner, and last update.

If the data is mainly a set of stories or images, cards may communicate it better. If each record has many long paragraphs, a table can become difficult to scan, especially on a phone.

## Exercises with answers

### 1. In a table of support tickets, what does one row usually represent?

**Answer:** One ticket. Its cells could hold the ticket number, subject, priority, and current status.

### 2. Does loading rows through Ajax require server-side processing?

**Answer:** No. Ajax describes how data is loaded. The browser can still process all loaded rows client-side.

### 3. What does column index `2` refer to?

**Answer:** The third column, because column indexes start at zero.

### 4. A user clicks a Delete button and the row disappears. Has the database record necessarily been deleted?

**Answer:** No. The row may only have been removed from the browser view. The application must send a valid request to an authorized server endpoint and save the change.

## Coding challenge - model a small book list

Create two fictional book objects and describe which object property will supply each table column.

### Solved challenge

```js
const books = [
  { title: 'The River Map', author: 'Nila Sen', year: 2021 },
  { title: 'Small Signals', author: 'Dev Rao', year: 2023 }
];

new DataTable('#books', {
  data: books,
  columns: [
    { data: 'title' },
    { data: 'author' },
    { data: 'year' }
  ],
  pageLength: 5
});
```

The first column reads `title`, the second reads `author`, and the third reads `year`. The HTML page must contain a table whose ID is `books` and a matching header with three columns.

## Key takeaways

- A row is a record; a column is a field.
- Data source and processing mode are separate decisions.
- DataTables manages the interactive table view, not database storage or permissions.
- Choose a table when readers benefit from comparing values across records.

## References

- [DataTables manual](https://datatables.net/manual/)
