# Chapter 010 - Select Tables Safely and Avoid Duplicate Initialization

## In this chapter

Reliable table code starts with a reliable selector and one clear initialization point. We will check elements before using them and learn how to avoid a common duplicate-initialization error.

## Select the intended table

An ID selector targets one specific element:

```js
const tableElement = document.querySelector('#orders');
```

The result is either the matching element or `null`. A null check prevents a confusing failure:

```js
if (tableElement === null) {
  console.error('The orders table is not on this page.');
} else {
  new DataTable(tableElement);
}
```

IDs should be unique. If a page has two tables, give them different IDs such as `#openOrders` and `#closedOrders`.

## Initialize a group of tables

If several tables share a class, `querySelectorAll` returns all matching elements:

```html
<table class="reportTable" id="sales"></table>
<table class="reportTable" id="returns"></table>
```

```js
document.querySelectorAll('.reportTable').forEach((element) => {
  new DataTable(element);
});
```

Each element gets its own DataTable instance. Only use a shared class when the tables should have the same base behavior. Different tables can still receive different options when the application needs that.

## Do not initialize twice

This pattern is a mistake if both functions run for the same table:

```js
function setupPage() {
  new DataTable('#orders');
}

function setupWidget() {
  new DataTable('#orders');
}
```

The second constructor call tries to enhance a table that is already enhanced. The correct design gives one component or page function ownership of initialization:

```js
function setupOrdersPage() {
  const element = document.querySelector('#orders');
  if (!element) return;

  return new DataTable(element, { pageLength: 10 });
}

const ordersTable = setupOrdersPage();
```

Returning the instance also gives the calling code one place to retain it. Prefer this lifecycle approach over repeatedly destroying and rebuilding the table.

## Check before initializing when a guard is necessary

Some applications mount a page more than once. A guard can check whether the element is already a DataTable:

```js
const selector = '#orders';
const element = document.querySelector(selector);

if (element && !DataTable.isDataTable(element)) {
  new DataTable(element);
}
```

Use this when the page lifecycle actually requires a defensive guard. It should not hide unclear ownership; ideally, the component that creates the table also controls when it is removed.

## Exercises with answers

### 1. What does `querySelector('#orders')` return if there is no matching element?

**Answer:** `null`.

### 2. What is the difference between `querySelector` and `querySelectorAll`?

**Answer:** `querySelector` returns the first matching element. `querySelectorAll` returns a collection of all matching elements.

### 3. Why is calling the constructor twice on one table a problem?

**Answer:** The table is already enhanced, so another initialization can trigger warnings or produce conflicting behavior.

### 4. What is a good place for table initialization?

**Answer:** One predictable page or component setup function that owns the table lifecycle.

## Coding challenge - initialize several report tables

Initialize all `.reportTable` elements, but skip any that are already initialized.

### Solved challenge

```js
document.querySelectorAll('.reportTable').forEach((element) => {
  if (!DataTable.isDataTable(element)) {
    new DataTable(element, {
      pageLength: 10
    });
  }
});
```

The code checks every matching element separately. The option is identical for all tables, and the guard avoids a duplicate constructor call.

## Key takeaways

- Use unique IDs for individual tables and classes for groups.
- Check a selector result before passing it to the constructor.
- Give one function or component ownership of each table instance.
- Use an initialization guard only when the application lifecycle needs it.

## References

- [DataTables isDataTable](https://datatables.net/reference/api/DataTable.isDataTable())
