# Chapter 018 - Build Useful Search Forms and Filter Controls

## In this chapter

Beyond the global search box, a page can provide focused filters such as a status selector or numeric range. Named fixed searches let these filters work alongside the visitor's ordinary search.

## Add a named filter

A regular global search is replaced when another regular search is applied. A named fixed search has its own name, so it can be updated independently and combined with the global search.

```js
const table = new DataTable('#cities');

table.search.fixed('cityFilter', 'Delhi');
table.draw();
```

If the user also types `Central` into the built-in global search, both filters apply. Remove a fixed filter by setting its value to `null`:

```js
table.search.fixed('cityFilter', null).draw();
```

Fixed searches are part of modern DataTables versions. If maintaining an older project, check which APIs its installed version supports before copying this example.

## Create a numeric range control

The table has a `score` property. The user can enter a minimum and maximum, and the filter keeps rows inside that range.

```html
<label for="minScore">Minimum score</label>
<input id="minScore" type="number" step="1">

<label for="maxScore">Maximum score</label>
<input id="maxScore" type="number" step="1">
```

```js
const minInput = document.querySelector('#minScore');
const maxInput = document.querySelector('#maxScore');
const table = new DataTable('#results');

table.search.fixed('scoreRange', (searchText, row) => {
  const score = Number(row.score);
  if (!Number.isFinite(score)) return false;

  const min = minInput.value === '' ? -Infinity : Number(minInput.value);
  const max = maxInput.value === '' ? Infinity : Number(maxInput.value);

  return score >= min && score <= max;
});

minInput.addEventListener('input', () => table.draw());
maxInput.addEventListener('input', () => table.draw());
```

This filter uses the original row object, not the formatted text shown in a cell. Empty fields act as open limits. The named search also coexists with the standard text search.

For a server-side table, a browser function cannot filter records the server did not return. Send the selected range to the server and validate and apply it there.

## Add a reset button

The reset action should clear the controls and remove the named filter:

```html
<button id="resetScoreFilter" type="button">Clear score filter</button>
```

```js
document.querySelector('#resetScoreFilter').addEventListener('click', () => {
  minInput.value = '';
  maxInput.value = '';
  table.search.fixed('scoreRange', null).draw();
});
```

The code clears the form fields as well as the active filter so the visible controls stay in sync with the results.

## Validate filter values

Check that a minimum is not greater than a maximum. A helpful message prevents the user from thinking the table is broken:

```js
const min = minInput.value === '' ? null : Number(minInput.value);
const max = maxInput.value === '' ? null : Number(maxInput.value);

if (min !== null && max !== null && min > max) {
  // Show: "Minimum score must not exceed maximum score."
}
```

In a real form, show a message near the fields and keep the table behavior predictable.

## Exercises with answers

### 1. Why use a named search rather than repeatedly replacing the global search?

**Answer:** A named filter can coexist with the built-in global search and can be changed or removed independently.

### 2. What value represents no maximum in the example?

**Answer:** `Infinity`, so every valid score greater than or equal to the minimum passes the upper-bound check.

### 3. Why read `row.score` instead of parsing a displayed value like `92 points`?

**Answer:** The row property is the original data and can be safely converted to a number; formatted text may contain units or punctuation.

### 4. Where should a numeric range be applied in server-side mode?

**Answer:** On the server. The browser should send the range values, and the server must validate and apply them to the queried records.

## Coding challenge - filter a catalog by price range

Add minimum and maximum inputs for a product table and keep rows whose numeric `price` is within the range.

### Solved challenge

```js
const minPrice = document.querySelector('#minPrice');
const maxPrice = document.querySelector('#maxPrice');
const products = new DataTable('#products');

products.search.fixed('priceRange', (searchText, row) => {
  const price = Number(row.price);
  if (!Number.isFinite(price)) return false;

  const min = minPrice.value === '' ? -Infinity : Number(minPrice.value);
  const max = maxPrice.value === '' ? Infinity : Number(maxPrice.value);
  return price >= min && price <= max;
});

minPrice.addEventListener('input', () => products.draw());
maxPrice.addEventListener('input', () => products.draw());
```

This assumes the row objects have numeric `price` properties and that the two inputs have been added and labeled in the page.

## Key takeaways

- Named fixed searches allow independent filters to work together.
- Use the original numeric property for range comparisons.
- Redraw after filter inputs change, and clear both values and filters on reset.
- Apply custom filtering on the server when using server-side processing.

## References

- [DataTables search API](https://datatables.net/manual/plug-ins/search)
