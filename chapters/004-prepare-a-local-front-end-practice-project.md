# Chapter 004 - Prepare a Local Front-End Practice Project

## In this chapter

We will make a tiny project that keeps markup, styles, and JavaScript separate. A tidy project makes it easier to find mistakes and to expand examples later.

## Create a simple folder layout

Create a folder such as `table-practice` with these files:

```text
table-practice/
  index.html
  styles.css
  app.js
```

`index.html` contains the page structure, `styles.css` contains visual rules, and `app.js` contains behavior. Keeping these responsibilities separate is easier to maintain than writing an entire application in one large file.

## Start with a regular HTML page

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Inventory practice</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <main>
    <h1>Inventory</h1>
    <table id="inventory">
      <thead>
        <tr><th>Item</th><th>Quantity</th></tr>
      </thead>
      <tbody>
        <tr><td>Markers</td><td>18</td></tr>
        <tr><td>Notebooks</td><td>6</td></tr>
      </tbody>
    </table>
  </main>
  <script src="app.js" defer></script>
</body>
</html>
```

The `defer` attribute tells the browser to download the script while parsing the page and run it after the document has been parsed. That means the table markup will exist when `app.js` runs.

In `styles.css`, add a small readable baseline:

```css
body {
  margin: 2rem auto;
  max-width: 52rem;
  padding: 0 1rem;
  font: 1rem/1.5 system-ui, sans-serif;
}

table {
  width: 100%;
  border-collapse: collapse;
}

th,
td {
  border: 1px solid #b8c0cc;
  padding: 0.6rem;
  text-align: left;
}
```

## Open and inspect the page

Open `index.html` in a modern browser. Confirm the heading and two rows appear before adding any JavaScript library. Then open the browser developer tools and inspect the Console. A red error often points to a filename typo, a missing script, or a syntax problem.

Examples of paths that must match the actual file names:

- `href="styles.css"` expects a sibling file named `styles.css`.
- `src="app.js"` expects a sibling file named `app.js`.
- `id="inventory"` must match the selector `'#inventory'`.

For projects that use package imports, a local development server or build tool may be required. Chapter 005 will cover choosing and loading DataTables files. Do not assume a module `import` works by opening a file directly with a `file:` address.

## A useful debugging checklist

1. Check spelling and capitalization of file names.
2. Confirm the table ID is unique on the page.
3. Read the first Console error; later errors can be consequences of the first one.
4. Check that your script runs after the table exists.
5. Temporarily remove custom CSS if it hides or compresses the table.

## Exercises with answers

### 1. Which file should hold the table's HTML?

**Answer:** `index.html`.

### 2. What does `defer` help with here?

**Answer:** It ensures the script runs after the document has been parsed, so the table markup is available.

### 3. If the browser says `app.js` failed to load, what should you check first?

**Answer:** Confirm the file exists beside `index.html` and that the `src` spelling and capitalization match it.

### 4. Should custom CSS be the first thing added before checking the plain table?

**Answer:** No. First confirm the regular HTML page works; then add styles and library behavior in small steps.

## Coding challenge - create a clean practice page

Create a page with a heading and a two-column table for `Task` and `Owner`, and link a separate script file using `defer`.

### Solved challenge

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Task practice</title>
</head>
<body>
  <main>
    <h1>Team tasks</h1>
    <table id="tasks">
      <thead><tr><th>Task</th><th>Owner</th></tr></thead>
      <tbody>
        <tr><td>Review layout</td><td>Asha</td></tr>
        <tr><td>Check labels</td><td>Kabir</td></tr>
      </tbody>
    </table>
  </main>
  <script src="app.js" defer></script>
</body>
</html>
```

The solution has two matching columns, two practice rows, a unique ID, and a deferred script reference.

## Key takeaways

- Keep HTML, CSS, and JavaScript in clearly named files.
- Confirm a plain HTML table works before adding interactive behavior.
- `defer` is a convenient way to run a script after document parsing.
- Use the browser Console and verify paths when something fails to load.

## References

- [DataTables installation](https://datatables.net/manual/installation)
