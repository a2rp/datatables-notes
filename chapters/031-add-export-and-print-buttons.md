# Chapter 031 - Add Export and Print Buttons

## In this chapter

Buttons can let visitors copy, export, or print table data. The Buttons extension must be installed and loaded with assets that match the project's DataTables and styling versions.

## Add Buttons to the table layout

After loading the Buttons extension and the desired button modules, place the feature in the layout:

```js
new DataTable('#orders', {
  layout: {
    topStart: {
      buttons: ['copy', 'csv', 'print']
    },
    topEnd: 'search',
    bottomStart: 'info',
    bottomEnd: 'paging'
  }
});
```

The exact imports depend on the installed package integration and the button types. Basic copy and CSV features use the Buttons extension; Excel and PDF exports may require additional libraries. If a button is missing or errors, confirm its specific module and dependency were loaded.

## Understand what gets exported

An export can include the full dataset or only the currently selected or filtered rows depending on the button configuration. Decide deliberately:

- Should export follow the current search?
- Should it include only selected records?
- Should hidden columns be included?
- Does the user have permission to download these fields?

The server should enforce data permissions before the browser receives exportable data. Hiding a column or button in the page is not authorization.

## Name and customize an export

Button options can set a readable label and file name:

```js
buttons: [
  {
    extend: 'csv',
    text: 'Download CSV',
    filename: 'practice-orders'
  }
]
```

Use clear labels that tell users what will happen. Do not use a vague button such as “Go.” If the export contains sensitive personal data, consider whether it should be available at all and whether it needs auditing.

## Watch for spreadsheet formula interpretation

CSV files are plain text, but spreadsheet applications may interpret some cell values beginning with characters such as `=`, `+`, `-`, or `@` as formulas. User-controlled text can therefore become dangerous when opened in a spreadsheet. Before exporting untrusted values, use an export strategy that neutralizes formula-like cells for the target spreadsheet tools. Do not assume that quoting a CSV field alone prevents formula interpretation.

Never export secrets or fields that the user is not authorized to access.

## Exercises with answers

### 1. What additional feature package provides export buttons?

**Answer:** The Buttons extension, plus any button-specific modules or libraries needed for the chosen export type.

### 2. Does hiding an export button prevent a user from accessing data already sent to the browser?

**Answer:** No. Data access must be controlled by the server, not by hiding controls.

### 3. Why can CSV values beginning with `=` be risky?

**Answer:** Spreadsheet applications may interpret such values as formulas when the file is opened.

### 4. Should an export always include every column and row?

**Answer:** No. Decide based on user need and permission; include only appropriate data and records.

## Coding challenge - add a clearly named CSV export

After loading the Buttons extension and CSV export module, add a button labeled “Download current orders” with a predictable filename.

### Solved challenge

```js
new DataTable('#orders', {
  layout: {
    topStart: {
      buttons: [
        {
          extend: 'csv',
          text: 'Download current orders',
          filename: 'current-orders'
        }
      ]
    },
    topEnd: 'search',
    bottomStart: 'info',
    bottomEnd: 'paging'
  }
});
```

The example configures the user-facing control. The project must also load the compatible Buttons and CSV export assets, and exported values should be checked for sensitive fields and spreadsheet formula risks.

## Key takeaways

- Buttons is an extension and export types may need extra modules.
- Choose whether exports contain filtered, selected, hidden, or all rows.
- Authorization must be enforced before data reaches the browser.
- Protect CSV exports from formula interpretation and avoid exporting secrets.

## References

- [Buttons extension](https://datatables.net/extensions/buttons/), [HTML5 export buttons](https://datatables.net/extensions/buttons/examples/html5/)
