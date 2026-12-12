# Chapter 022 - Arrange Table Controls and Configure the Layout

## In this chapter

Search, page length, information, and pagination controls should appear where people expect them. DataTables provides a layout configuration for placing these features around a table.

## Use the layout slots

The common default layout places page length and search above the table, and information and paging below it:

```js
new DataTable('#inventory', {
  layout: {
    topStart: 'pageLength',
    topEnd: 'search',
    bottomStart: 'info',
    bottomEnd: 'paging'
  }
});
```

`Start` and `End` adapt to left-to-right and right-to-left layouts. This makes the configuration clearer than hard-coding left and right positions.

## Place two features in one area

Use an array to request an explicit sequence:

```js
new DataTable('#inventory', {
  layout: {
    topStart: ['pageLength', 'search'],
    bottomStart: 'info',
    bottomEnd: 'paging'
  }
});
```

You can configure a feature by using an object:

```js
new DataTable('#inventory', {
  layout: {
    topEnd: {
      search: {
        placeholder: 'Search inventory'
      }
    }
  }
});
```

## Remove a control or move it

Set a layout slot to `null` to leave it empty. If you move search from the top right to the top left, explicitly clear the old slot:

```js
new DataTable('#inventory', {
  layout: {
    topStart: 'search',
    topEnd: null,
    bottomStart: 'info',
    bottomEnd: 'paging'
  }
});
```

Otherwise a feature may appear in both its original and new positions, depending on the other layout entries. Removing a visible control is not always the same as disabling its capability. For example, the API can still apply a search if searching is enabled even when no search input is placed in the layout.

## Prefer the current layout approach in new work

Older examples often use a `dom` string to position controls. Newer DataTables releases provide `layout`, which describes control positions with object keys and feature names. For a new project, use the API matching the installed release; do not configure the same controls through both systems without a clear migration reason.

## Keep the layout usable

- Keep search near the top of a table people need to filter.
- Keep pagination near the rows it controls.
- Avoid placing so many controls in one area that they become crowded.
- Check the layout at narrow screen widths and with long translated labels.
- Preserve a visible label and keyboard focus for custom controls.

## Exercises with answers

### 1. Which property places the search box at the top right in a left-to-right layout?

**Answer:** `topEnd`.

### 2. How do you place page length before search in one slot?

**Answer:** Use an array such as `topStart: ['pageLength', 'search']`.

### 3. What value empties a layout position?

**Answer:** `null`.

### 4. Does removing search from the layout always disable search through the API?

**Answer:** No. Layout controls the visible feature placement; `searching` controls whether searching is enabled.

## Coding challenge - put search above and paging below

Place the search control at the top left, information at the bottom left, and paging at the bottom right. Remove the top-right slot.

### Solved challenge

```js
new DataTable('#orders', {
  layout: {
    topStart: 'search',
    topEnd: null,
    bottomStart: 'info',
    bottomEnd: 'paging'
  }
});
```

The explicit `null` prevents the default top-right search from remaining alongside the moved control.

## Key takeaways

- Use `layout` to place controls with named slots.
- Use arrays when feature order within a slot matters.
- Set an old slot to `null` when relocating its control.
- Keep the layout responsive and easy to understand.

## References

- [DataTables layout option](https://datatables.net/reference/option/layout)
