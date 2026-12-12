# Chapter 005 - Add DataTables and Its Required Dependencies

## In this chapter

We will add DataTables to a local project and confirm that the browser can use it. We will use a package-based setup with a JavaScript bundler. This keeps dependency versions recorded in the project rather than relying on a remote script at runtime.

## What is a dependency?

A dependency is code your project uses but does not implement itself. DataTables is a dependency; its styling package can be another dependency. A package manager records the selected versions so a project can be installed consistently later.

The exact installation method depends on the project and DataTables version. Recent releases support direct JavaScript module usage. Older projects may use a jQuery integration. Follow one approach that matches the version already in your project instead of loading several copies.

## Install in a small module-based project

From the project folder, initialize package metadata if the project does not already have it, then add the DataTables styling package:

```sh
npm init -y
npm install datatables.net-dt
```

`npm init -y` creates a basic `package.json`. Skip it when your project already has one. `npm install` records the dependency and downloads it into the project's dependency folder.

Create or update the project's JavaScript entry file:

```js
import DataTable from 'datatables.net-dt';
import 'datatables.net-dt/css/dataTables.dataTables.css';

document.addEventListener('DOMContentLoaded', () => {
  const table = document.querySelector('#inventory');

  if (table) {
    new DataTable(table);
  }
});
```

The bundler resolves the package imports and includes the needed code in the application build. The CSS import supplies the default table styling. If your project uses a different styling integration, use its matching package and stylesheet instead.

## Add a script to the page

The page should load the project's entry file, not a second copy of DataTables:

```html
<table id="inventory">
  <thead><tr><th>Item</th><th>Quantity</th></tr></thead>
  <tbody>
    <tr><td>Markers</td><td>18</td></tr>
    <tr><td>Notebooks</td><td>6</td></tr>
  </tbody>
</table>

<script type="module" src="./src/main.js"></script>
```

The path is only an example; use the actual entry-file path and conventions of your build tool. A module import is not generally run correctly by opening the HTML file directly from the file system. Start the project's local development server.

## Verify the installation

1. Start the project's development server using its configured command.
2. Open the page in a browser.
3. Confirm the table gets controls and styling.
4. Check the Console for missing module or file errors.
5. Check the package manifest to confirm the dependency is recorded.

If the constructor is undefined, common causes are a missing import, an entry file that is not being loaded, or a mismatch between examples and the installed package version. If the controls appear unstyled, confirm the CSS import is processed by the build tool.

## Avoid common dependency mistakes

- Do not load two versions of DataTables on one page.
- Do not add jQuery unless the selected integration actually requires it.
- Do not commit a dependency folder; commit the manifest and lock file instead.
- Use the same package manager consistently so the lock file remains meaningful.
- Never use a package version blindly in a production project; verify compatibility with the framework and extensions you selected.

## Exercises with answers

### 1. What does `npm install datatables.net-dt` do?

**Answer:** It adds the package to the project and records it as a dependency in the package manifest.

### 2. Why import the CSS file?

**Answer:** The JavaScript provides behavior; the CSS provides the package's default visual styling for controls and table elements.

### 3. Should you add jQuery automatically to every new project?

**Answer:** No. Add it only when the selected integration or another project feature requires it.

### 4. What should you check if DataTables works but looks unstyled?

**Answer:** Confirm the correct stylesheet is imported and that the bundler includes it in the page output.

## Coding challenge - install and initialize the inventory table

Write the module entry file that imports DataTables and its styling, finds `#inventory`, and initializes it only when found.

### Solved challenge

```js
import DataTable from 'datatables.net-dt';
import 'datatables.net-dt/css/dataTables.dataTables.css';

const inventory = document.querySelector('#inventory');

if (inventory === null) {
  console.error('The inventory table is missing from this page.');
} else {
  new DataTable(inventory, {
    pageLength: 10
  });
}
```

This solution imports one instance, includes its CSS, guards against a missing element, and initializes the table once.

## Key takeaways

- Install dependencies in the project that owns the page.
- Modern module-based projects can import the constructor and stylesheet from the installed package.
- Use a development server and verify both behavior and styling.
- Keep dependency versions consistent and avoid duplicate library copies.

## References

- [DataTables installation](https://datatables.net/manual/installation)
