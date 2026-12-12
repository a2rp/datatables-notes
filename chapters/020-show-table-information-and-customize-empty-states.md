# Chapter 020 - Show Table Information and Customize Empty States

## In this chapter

Table information helps people understand how many records are visible. Clear empty messages explain whether there are no records or a search returned no matches.

## Understand the information control

DataTables can show a message such as “Showing 1 to 10 of 42 entries.” It reflects paging and filtering. If a search leaves six results, the information should describe the six matching rows, not only the original total.

The information feature can be placed in the layout:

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

To remove the information text, omit `info` from all layout positions. Some releases also support an `info` option to enable or disable it. Follow the API of the version installed in the project.

## Tell apart two empty states

- **No data:** the dataset contains no records.
- **No matches:** records exist, but the current search/filter did not match them.

These situations deserve different messages. “No products have been added yet” is helpful when there are no products. “No products match these filters” is helpful when the search removed all results.

Configure readable language strings:

```js
new DataTable('#products', {
  language: {
    emptyTable: 'No products have been added yet.',
    zeroRecords: 'No products match your search or filters.',
    info: 'Showing _START_ to _END_ of _TOTAL_ products',
    infoEmpty: 'Showing 0 products',
    lengthMenu: 'Show _MENU_ products per page'
  }
});
```

The uppercase tokens are placeholders that DataTables replaces with the current values. Keep the wording short and clear. If the table contains confidential data, do not include private details in these messages.

## Handle loading and errors separately

An empty table is not the same as a failed request. If Ajax fails, show an error state such as “Could not load products. Try again.” Do not tell users that there are no records when the application did not successfully retrieve them.

Likewise, a loading indicator should say that data is being loaded, not that the table is empty. A later Ajax chapter will cover request failures and loading feedback.

## Exercises with answers

### 1. What is the difference between `emptyTable` and `zeroRecords`?

**Answer:** `emptyTable` describes a dataset with no rows. `zeroRecords` describes a search or filter that matched no rows.

### 2. What do `_START_`, `_END_`, and `_TOTAL_` represent in an info message?

**Answer:** They are placeholders for the first displayed row, last displayed row, and total matching records.

### 3. Should an Ajax request failure be reported as “No results”?

**Answer:** No. A failed request means the result is unknown. Show an error and offer a retry when appropriate.

### 4. What does omitting `info` from the layout do?

**Answer:** It removes the visible information control from that layout. It does not change the underlying records.

## Coding challenge - write helpful messages for a task table

Configure clear messages for an empty task table and for a search with no matches.

### Solved challenge

```js
new DataTable('#tasks', {
  language: {
    emptyTable: 'There are no tasks yet.',
    zeroRecords: 'No tasks match the current filters.',
    info: 'Showing _START_ to _END_ of _TOTAL_ tasks',
    infoEmpty: 'Showing 0 tasks'
  }
});
```

The wording distinguishes an empty task list from a filter that produces no matches and names the unit being counted.

## Key takeaways

- Information text describes the visible result set.
- Empty data and zero search matches are different states.
- A request error is neither of those states.
- Use language strings to make table feedback specific and readable.

## References

- [DataTables language option](https://datatables.net/reference/option/language)
