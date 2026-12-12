# Chapter 050 - Check Understanding with a Solved Quiz

Try answering each question first, then compare your response with the answer and explanation.

## Questions and solved answers

### 1. What is DataTables primarily used for?

A. Storing database records permanently  
B. Enhancing HTML tables with interactive features  
C. Replacing the application server  
D. Granting access to private records

**Answer: B.** DataTables enhances an HTML table with controls such as search, ordering, and paging. It does not replace storage or authorization.

### 2. Which selector targets `<table id="users">`?

A. `'.users'`  
B. `'users'`  
C. `'#users'`  
D. `'table.users'`

**Answer: C.** `#` selects an element by ID.

### 3. What does `order: [[1, 'asc']]` mean?

A. Sort the first column descending  
B. Sort the second column ascending  
C. Show one row per page  
D. Search only the second column

**Answer: B.** Column indexes begin at zero, so index `1` is the second column.

### 4. What does `columns: [{ data: 'email' }]` do?

A. Makes a database field private  
B. Reads the `email` property from each row object  
C. Sends an email  
D. Creates an email input

**Answer: B.** It maps the row object's `email` property to that column. Do not include it if the visitor is not allowed to see it.

### 5. Does an Ajax data source automatically enable server-side processing?

A. Yes  
B. No

**Answer: B.** Ajax describes how data is loaded. Processing can still happen in the browser after the complete response is received.

### 6. What does `dataSrc: ''` mean for an Ajax response?

A. The JSON response itself is a row array  
B. Ignore the response  
C. Return an empty table  
D. Use only the first row

**Answer: A.** It tells DataTables that the response is a top-level array.

### 7. What does `pageLength: 20` set?

A. Total records stored on the server  
B. Initial rows per displayed page  
C. Number of columns  
D. Search character limit

**Answer: B.** It sets the page size.

### 8. How do you search a single column and redraw?

A. `table.search.column(2)`  
B. `table.column(2).search('Open').draw()`  
C. `table.order(2).draw()`  
D. `table.row(2).search('Open')`

**Answer: B.** The `column(index).search(value)` API sets the column filter; `draw()` applies it.

### 9. What should a renderer return for numeric ordering of a formatted price?

A. A currency string for every operation  
B. A number for sorting and formatted text for display  
C. HTML for every operation  
D. A random string

**Answer: B.** Keep the sort value numeric so the order is numerical.

### 10. What does `table.ajax.reload(null, false)` do?

A. Deletes every row  
B. Reloads data and keeps the current page  
C. Disables Ajax  
D. Reinitializes the table twice

**Answer: B.** The second argument prevents resetting to the first page.

### 11. Is a hidden browser column a security boundary?

A. Yes  
B. No

**Answer: B.** Data delivered to the browser can be inspected. Enforce access before sending data.

### 12. Why should SQL sort columns come from an allow-list?

A. To limit ordering to known database fields  
B. To translate the headings  
C. To create a table caption  
D. To change page length

**Answer: A.** SQL identifiers should not come directly from arbitrary user input.

### 13. Which message represents a search with no matches?

A. `emptyTable`  
B. `zeroRecords`  
C. `loadingRecords`  
D. `infoEmpty`

**Answer: B.** `zeroRecords` describes a filter that matches no rows. `emptyTable` describes no data in the table.

### 14. Why use `DataTable.render.text()` for user-provided names?

A. To treat values as text rather than HTML markup  
B. To make values private  
C. To sort by color  
D. To send them to the server

**Answer: A.** Text rendering helps prevent HTML-like values from being interpreted as markup.

### 15. Which extension lets users select one or more table rows?

A. Responsive  
B. Select  
C. RowGroup  
D. FixedHeader

**Answer: B.** Select provides row and item selection features.

### 16. What should happen when a server-side order request uses an unknown column index?

A. Use it directly in SQL  
B. Reject it or map to a safe default  
C. Return all private rows  
D. Disable authentication

**Answer: B.** Validate indexes and map only known fields.

### 17. Can a client-side custom range filter inspect rows that were never loaded into the browser?

A. Yes  
B. No

**Answer: B.** Client-side functions only see browser data. Server-side filtering must be implemented on the server.

### 18. What is the safest way to update local row data?

A. Manually replace the visible `<td>` text only  
B. Use the DataTables row or cell API and redraw  
C. Delete the table element  
D. Append raw HTML strings

**Answer: B.** API updates keep internal data and displayed values aligned.

### 19. What does state saving remember?

A. Passwords and access tokens  
B. Table preferences such as page, order, or search  
C. Server authorization  
D. Database backups

**Answer: B.** State saving is for interaction preferences, not secrets or access decisions.

### 20. What should a bulk-action endpoint do with every selected record ID?

A. Trust the browser selection  
B. Validate the ID and authorize the action on the server  
C. Hide the ID in CSS  
D. Skip authentication

**Answer: B.** Selection is client state. The server checks the user and each requested record.

## Coding challenge - identify and fix a configuration bug

The table has headings `Name`, `City`, `Score`; row objects use `name`, `city`, and `score`. The code sorts the city column instead of score and has an incorrect mapping. Fix it so highest score is first and Name is text-rendered safely.

### Solved challenge

```js
new DataTable('#learners', {
  data: learners,
  order: [[2, 'desc']],
  columns: [
    { data: 'name', render: DataTable.render.text() },
    { data: 'city', render: DataTable.render.text() },
    { data: 'score' }
  ]
});
```

Score is the third column, index `2`. The mappings now match the object properties, and the name is rendered as text.

## Scoring guide

- **18-20 correct:** You can move into the project and extension chapters confidently.
- **14-17 correct:** Review the questions you missed and redo the related exercises.
- **10-13 correct:** Revisit the foundations, data mapping, search, and server-side lessons.
- **Below 10:** Work through the early chapters again, typing each example into a practice project.

The score is a study aid, not a measure of professional readiness. Keep practicing on small, realistic examples.

## References

- [DataTables manual](https://datatables.net/manual/), [DataTables examples](https://datatables.net/examples/)
