# Chapter 012 - Render Cell Values for Display, Sorting, and Filtering

## In this chapter

The value shown in a cell is not always the best value to sort or search. A render function can format display text while keeping useful values for other operations.

## Format a value for people

Suppose the data contains a numeric price such as `1299.5`. You may want to display it with two decimal places:

```js
const products = [
  { name: 'Desk lamp', price: 1299.5 },
  { name: 'Notebook', price: 49 }
];

new DataTable('#products', {
  data: products,
  columns: [
    { data: 'name' },
    {
      data: 'price',
      render: (value, type) => {
        if (type === 'display') {
          return `₹${Number(value).toFixed(2)}`;
        }
        return value;
      }
    }
  ]
});
```

When the type is `display`, the function returns formatted text. For other operations, it returns the original numeric value. This prevents the currency symbol or grouping punctuation from turning a number into awkward text for sorting.

## Understand orthogonal data

One record can have several useful representations:

- **Display:** `₹1,299.50`
- **Sort:** `1299.5`
- **Filter:** `1299.5` or a chosen searchable label
- **Type detection:** a numeric value

These are called different data types for different operations. A render function can branch on `type`:

```js
render: (value, type) => {
  if (type === 'display') return `${Number(value).toFixed(1)} kg`;
  return Number(value);
}
```

For `4.25`, people see `4.3 kg` if rounded to one decimal place, while ordering still uses the numeric value `4.25`.

## Return safe text

Data from a server or user should be treated as data, not as trusted HTML. If a cell contains a name like `<b>Asha</b>`, rendering it as raw HTML can cause the browser to interpret markup. Prefer plain text rendering for user-controlled strings. If HTML is necessary, encode or sanitize it using a deliberate, well-reviewed method before returning it.

Example of a safe display transformation that does not build HTML:

```js
render: (value, type) => {
  const text = String(value ?? '');
  return type === 'display' ? text.toUpperCase() : text;
}
```

This returns plain text. It does not concatenate tags such as `<span>` around untrusted input.

## Keep render functions predictable

A renderer may be called more than once for display, ordering, and filtering. Avoid changing application state or sending network requests from inside it. A renderer should calculate and return a value, not perform a side effect.

Also handle missing values intentionally:

```js
render: (value, type) => {
  if (value == null) return type === 'display' ? '—' : '';
  return value;
}
```

This gives an em dash for a missing display value and an empty string for a search/sort representation.

## Exercises with answers

### 1. Why return a number for sorting when showing a formatted price?

**Answer:** Numeric values sort numerically. Formatted strings that include currency symbols may be treated as text and sort incorrectly.

### 2. A render function runs repeatedly. Should it send an Ajax request every time?

**Answer:** No. Renderers should be predictable value transformations without network or state-changing side effects.

### 3. Is it safe to return raw HTML containing a customer-provided name?

**Answer:** No. The name may contain markup or script-like content. Return plain text or carefully encode/sanitize data when HTML is required.

### 4. What is an orthogonal value?

**Answer:** A representation of the same data chosen for a specific task, such as display, sorting, or filtering.

## Coding challenge - format a rating

Display a numeric rating as `4.5 / 5`, but keep its original number for ordering and filtering.

### Solved challenge

```js
const reviews = [
  { place: 'Garden Cafe', rating: 4.5 },
  { place: 'Corner Bakery', rating: 3.8 }
];

new DataTable('#reviews', {
  data: reviews,
  columns: [
    { data: 'place' },
    {
      data: 'rating',
      render: (value, type) => {
        const rating = Number(value);
        return type === 'display' ? `${rating.toFixed(1)} / 5` : rating;
      }
    }
  ]
});
```

The display branch adds a readable suffix. Other operations receive the numeric rating, so `4.5` correctly sorts above `3.8`.

## Key takeaways

- Render functions can provide different representations for display and data operations.
- Preserve number/date values for sorting instead of sorting formatted text.
- Keep renderers pure and predictable.
- Treat user-provided values as text unless HTML has been safely prepared.

## References

- [DataTables columns.render](https://datatables.net/reference/option/columns.render)
