# Chapter 035 - Build Advanced Filters with Search Extensions

## In this chapter

Built-in search and custom inputs cover common needs. SearchPanes and SearchBuilder extensions provide richer interfaces for exploring categories and combining conditions.

## SearchPanes: choose values from categories

SearchPanes presents available values as selectable panes. It can be useful for fields such as office, status, or category. Install and load the SearchPanes extension and its styling integration, then add the feature to the layout:

```js
new DataTable('#employees', {
  layout: {
    top1: 'searchPanes',
    topEnd: 'search',
    bottomStart: 'info',
    bottomEnd: 'paging'
  },
  searchPanes: {
    cascadePanes: true
  },
  columns: [
    { data: 'name' },
    { data: 'office' },
    { data: 'role' }
  ]
});
```

The exact extension assets and supported options depend on the installed release. SearchPanes works best when columns have a manageable set of distinct values. A pane with thousands of unique names is harder to use than a pane of a few statuses.

## SearchBuilder: combine conditions

SearchBuilder lets users build conditions such as “Status is Open” and “Priority is High.” Add its feature in the layout:

```js
new DataTable('#tickets', {
  layout: {
    top1: 'searchBuilder',
    topEnd: 'search',
    bottomStart: 'info',
    bottomEnd: 'paging'
  },
  columns: [
    { data: 'subject' },
    { data: 'status' },
    { data: 'priority' }
  ]
});
```

The visitor can create one or more conditions and combine them according to the interface options. Test whether the available operators make sense for each column type.

## Choose the simplest useful control

- Use a select for a short, known list such as status.
- Use SearchPanes when browsing several category values is useful.
- Use SearchBuilder when visitors need to build multi-condition queries.
- Use custom application filters when the business rule is specific, such as a score range.

Too many filters can overwhelm visitors. Start with the most common task and add advanced controls only when they solve a real problem.

## Validate and authorize on the server

Client-side filters operate on data already in the browser. With server-side processing, the application must translate supported filter conditions into safe query logic. Use allow-listed fields and operators; never concatenate arbitrary filter text into SQL. Always apply authorization independently of the requested filters.

## Exercises with answers

### 1. Which extension is suited to selecting from category values in panes?

**Answer:** SearchPanes.

### 2. Which extension helps users compose multiple conditions?

**Answer:** SearchBuilder.

### 3. Is a pane with thousands of unique values always a helpful design?

**Answer:** No. A huge list is difficult to browse; use a search field or another focused filter.

### 4. Why should a server allow-list fields and operators?

**Answer:** It prevents arbitrary user-supplied filter input from becoming unsafe query logic and restricts filtering to supported fields.

## Coding challenge - add an advanced ticket filter

After loading the SearchBuilder extension, place its condition builder above a table and keep the global search at the upper right.

### Solved challenge

```js
new DataTable('#tickets', {
  layout: {
    top1: 'searchBuilder',
    topEnd: 'search',
    bottomStart: 'info',
    bottomEnd: 'paging'
  },
  columns: [
    { data: 'subject' },
    { data: 'status' },
    { data: 'priority' }
  ]
});
```

Load the matching SearchBuilder JavaScript and styles, and confirm the extension version supports the layout feature name shown here.

## Key takeaways

- SearchPanes is useful for exploring a small set of categorical values.
- SearchBuilder helps combine multiple conditions.
- Choose the lightest filter interface that solves the user's task.
- Validate and authorize every server-side filter independently.

## References

- [SearchBuilder extension](https://datatables.net/extensions/searchbuilder/), [SearchPanes extension](https://datatables.net/extensions/searchpanes/)
