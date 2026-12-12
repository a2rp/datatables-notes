# Chapter 045 - Build a Searchable Product Catalog

## Project goal

Build a small catalog with a global search, sortable prices, a category filter, and helpful empty-state messages. The sample records are fictional.

## Step 1 - Add accessible page markup

```html
<main>
  <h1>Practice product catalog</h1>

  <label for="categoryFilter">Filter by category</label>
  <select id="categoryFilter">
    <option value="">All categories</option>
    <option value="Home">Home</option>
    <option value="Kitchen">Kitchen</option>
    <option value="Stationery">Stationery</option>
  </select>

  <table id="catalog">
    <caption>Available practice products</caption>
    <thead>
      <tr>
        <th scope="col">Product</th>
        <th scope="col">Category</th>
        <th scope="col">Price</th>
        <th scope="col">Stock</th>
      </tr>
    </thead>
  </table>
  <p id="catalogStatus" role="status" aria-live="polite"></p>
</main>
```

The category selector has a label. The table has four headings in the same order as its data properties.

## Step 2 - Create sample records and initialize the table

```js
const products = [
  { id: 101, name: 'Desk lamp', category: 'Home', price: 24.5, stock: 'Available' },
  { id: 102, name: 'Travel mug', category: 'Kitchen', price: 12, stock: 'Low stock' },
  { id: 103, name: 'Notebook', category: 'Stationery', price: 3.25, stock: 'Available' },
  { id: 104, name: 'Storage basket', category: 'Home', price: 18, stock: 'Unavailable' }
];

const currency = new Intl.NumberFormat('en-IN', {
  style: 'currency',
  currency: 'INR'
});

const table = new DataTable('#catalog', {
  data: products,
  pageLength: 10,
  order: [[2, 'asc']],
  columns: [
    { data: 'name', render: DataTable.render.text() },
    { data: 'category', render: DataTable.render.text() },
    {
      data: 'price',
      render: (value, type) => {
        const amount = Number(value);
        if (!Number.isFinite(amount)) return type === 'display' ? '—' : '';
        return type === 'display' ? currency.format(amount) : amount;
      }
    },
    { data: 'stock', render: DataTable.render.text() }
  ],
  language: {
    emptyTable: 'No products are available.',
    zeroRecords: 'No products match the current search or filter.'
  }
});
```

The first order is the price column because its index is `2`. The renderer displays a formatted currency string but returns a number for ordering. Text rendering keeps product names and labels from being interpreted as markup.

## Step 3 - Connect the category filter and result message

```js
const categoryFilter = document.querySelector('#categoryFilter');
const status = document.querySelector('#catalogStatus');

categoryFilter.addEventListener('change', () => {
  table.column(1).search(categoryFilter.value).draw();
});

table.on('draw', () => {
  const count = table.rows({ search: 'applied' }).count();
  status.textContent = `${count} matching products`;
});
```

Column index `1` is Category. The table redraws when the user changes the selection, and the status message reports the number of matching client-side records.

To reset the category filter:

```js
categoryFilter.value = '';
table.column(1).search('').draw();
```

## Step 4 - Test the catalog

- Search for `mug`; expect Travel mug.
- Choose Home; expect Desk lamp and Storage basket.
- Sort Price ascending; expect Notebook before Travel mug.
- Search for an unknown product; expect the no-match message.
- Clear category and search; expect all four rows.
- Use Tab to reach the selector and search control, and check visible focus.

## Exercises with answers

### 1. What is the category column index?

**Answer:** `1`, because Product is index `0` and Category is index `1`.

### 2. Why does the price renderer return `amount` for ordering?

**Answer:** Numeric values sort numerically, whereas formatted currency text can sort incorrectly as strings.

### 3. How many products should the Home filter show?

**Answer:** Two: Desk lamp and Storage basket.

### 4. What should appear when a search has no matches?

**Answer:** The `zeroRecords` message, “No products match the current search or filter.”

## Coding challenge - add a stock filter

Add a labeled stock selector for `Available`, `Low stock`, and `Unavailable`; filter the fourth column.

### Solved challenge

```html
<label for="stockFilter">Filter by stock</label>
<select id="stockFilter">
  <option value="">All stock states</option>
  <option value="Available">Available</option>
  <option value="Low stock">Low stock</option>
  <option value="Unavailable">Unavailable</option>
</select>
```

```js
const stockFilter = document.querySelector('#stockFilter');

stockFilter.addEventListener('change', () => {
  table.column(3).search(stockFilter.value).draw();
});
```

The fourth column has index `3`. An empty selection clears the stock filter. Category and stock filters can both remain active at once.

## Project review

This catalog uses client-side data appropriate for a small practice dataset. A real catalog should load only fields the visitor may see, use server-side processing when appropriate, and enforce access on the server. Continue to the next project to practice Ajax-powered data.

## References

- [DataTables data sources](https://datatables.net/manual/data/), [Search API](https://datatables.net/reference/api/search())
