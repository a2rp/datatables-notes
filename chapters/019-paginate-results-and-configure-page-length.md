# Chapter 019 - Paginate Results and Configure Page Length

## In this chapter

Pagination splits a long result into smaller pages. We will set the starting page size, offer sensible choices, and understand how paging interacts with search.

## Choose a useful page size

`pageLength` sets the initial number of rows shown on each page:

```js
new DataTable('#orders', {
  pageLength: 10
});
```

Ten rows is a reasonable starting point for many tables, but the right value depends on the content and screen size. A page with very tall rows may need fewer; a compact numeric table may comfortably show more.

Let visitors choose another page size with `lengthMenu`:

```js
new DataTable('#orders', {
  pageLength: 10,
  lengthMenu: [10, 25, 50, 100]
});
```

Offer a few useful choices instead of a long list of arbitrary numbers. A very large “show all” option can be slow and difficult to use.

## Disable paging only for a short list

```js
new DataTable('#shortSchedule', {
  paging: false
});
```

This is appropriate for a handful of rows. With hundreds of rows, the page may become long, slow, and hard to navigate. For very large data, client-side paging still downloads the complete dataset; server-side processing is a separate option for large datasets.

## Paging works with filters

Searching and paging interact. If the table has 80 rows and the search leaves 12 matches with a page length of 10, the result has two pages. The table information and navigation update to reflect the filtered result.

When a filter changes, DataTables typically redraws and displays a page of matching results. Your code should let the library manage the filtered page state instead of manually hiding table rows behind its back.

## Move the paging control

The modern `layout` option positions the paging feature:

```js
new DataTable('#orders', {
  layout: {
    topStart: 'pageLength',
    topEnd: 'search',
    bottomStart: 'info',
    bottomEnd: 'paging'
  }
});
```

To show paging at the top right and remove it from the bottom right:

```js
layout: {
  topEnd: 'paging',
  bottomEnd: null
}
```

When moving a default feature, remove it from its original position to avoid showing it twice.

## Exercises with answers

### 1. What does `pageLength: 25` set?

**Answer:** The initial number of rows displayed on each page.

### 2. Does client-side pagination mean only one page of data is downloaded?

**Answer:** No. Client-side processing generally has the full dataset in the browser and only displays a page at a time.

### 3. When is `paging: false` a reasonable choice?

**Answer:** For a short fixed list where showing all rows is still easy to read and navigate.

### 4. What should you do if moving the paging control causes it to appear twice?

**Answer:** Set the old layout slot to `null` while placing paging in the new slot.

## Coding challenge - set an order history page size

Configure `#history` to start with 20 rows and offer 20, 40, or 80 rows per page.

### Solved challenge

```js
new DataTable('#history', {
  pageLength: 20,
  lengthMenu: [20, 40, 80]
});
```

The initial page size is one of the choices in the menu, so the control can represent the current setting.

## Key takeaways

- `pageLength` sets the initial rows per page.
- `lengthMenu` offers a few useful page-size choices.
- Client-side paging still loads all client-side data.
- Use layout slots to position controls and remove the old slot when relocating one.

## References

- [DataTables pageLength option](https://datatables.net/reference/option/pageLength)
