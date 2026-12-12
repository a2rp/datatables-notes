# Chapter 009 - Initialize a Table with Clear Options

## In this chapter

Initialization options let you tune a table's behavior without rewriting its markup. We will use a small, readable configuration and understand what each setting means.

## Options are properties in an object

The second argument to the constructor is a JavaScript object:

```js
new DataTable('#members', {
  pageLength: 10,
  searching: true,
  ordering: true,
  paging: true
});
```

The property name is the option, and its value configures the table. Here, the table uses ten rows per page and permits searching, ordering, and paging. These are also normal default behaviors, so explicit settings are most useful when they document an intentional choice.

## Combine options for a real requirement

Suppose a report should initially show highest score first, use 25 rows per page, and not allow a user to change the order:

```js
new DataTable('#scores', {
  pageLength: 25,
  order: [[2, 'desc']],
  ordering: false
});
```

This example contains a conflict: disabling `ordering` turns off interactive ordering, so an `order` setting may not produce the expected initial sort. A clearer setup is to keep ordering enabled but disable it only on columns that must not be sorted, which a later chapter covers. If the table must be completely static, set `ordering: false` and sort the source data before initialization.

For a regular sortable table with a chosen initial order:

```js
new DataTable('#scores', {
  pageLength: 25,
  order: [[2, 'desc']]
});
```

## Disable a feature deliberately

Boolean options commonly turn a feature on or off:

```js
new DataTable('#announcementList', {
  searching: false,
  paging: false,
  ordering: false
});
```

Use this for a short, fixed table where controls would add clutter. For a long table, turning off paging can make the page unwieldy.

Some controls can be placed or removed using the modern `layout` option:

```js
new DataTable('#members', {
  layout: {
    topStart: 'pageLength',
    topEnd: 'search',
    bottomStart: 'info',
    bottomEnd: 'paging'
  }
});
```

The layout names describe positions around the table. If a feature is omitted from all layout positions, its control is not displayed. This is different from disabling the underlying capability: for example, removing the search box does not necessarily disable searching through the API.

## Keep configuration maintainable

- Use a few meaningful options, not a long list of defaults.
- Put commas between object properties.
- Use `true` and `false` as booleans, not quoted strings.
- Keep comments near unusual decisions.
- Change one option at a time and observe the result.

Correct booleans:

```js
{ searching: false }
```

Incorrect string value:

```js
{ searching: 'false' }
```

The string `'false'` is text, not the boolean value `false`.

## Exercises with answers

### 1. What does `pageLength: 25` control?

**Answer:** The number of rows shown on one page initially.

### 2. What is the value type in `searching: false`?

**Answer:** Boolean. It disables the searching feature.

### 3. Is hiding a control always the same as disabling its capability?

**Answer:** No. Layout controls where controls appear. Feature options control capabilities. Some APIs may still be usable even if the visible control is omitted.

### 4. Why is `{ paging: 'false' }` a mistake?

**Answer:** It supplies a string instead of the boolean false.

## Coding challenge - configure a fixed short list

Initialize `#notices` as a short, fixed list with search, ordering, and paging disabled.

### Solved challenge

```js
new DataTable('#notices', {
  searching: false,
  ordering: false,
  paging: false
});
```

The options above communicate that this is a small static list. For a large dataset, leave paging enabled so visitors are not forced to scroll through every row.

## Key takeaways

- Pass options as the constructor's second argument.
- Use booleans rather than quoted strings for feature flags.
- Separate visible layout controls from the underlying feature behavior.
- Keep configuration consistent with the actual table use case.

## References

- [DataTables options](https://datatables.net/reference/option/)
