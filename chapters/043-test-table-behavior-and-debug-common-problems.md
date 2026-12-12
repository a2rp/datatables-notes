# Chapter 043 - Test Table Behavior and Debug Common Problems

## In this chapter

Tables can fail because of invalid markup, incorrect property paths, missing assets, or server errors. A repeatable test checklist helps you identify the cause instead of guessing.

## Check the basic setup first

When a table does not work, verify these items in order:

1. The table element exists and its selector is correct.
2. The JavaScript entry file loaded without syntax errors.
3. The DataTables core is imported once.
4. The matching stylesheet is included.
5. The HTML header count agrees with the body and column definitions.
6. Every object property named by `columns.data` exists.
7. Ajax requests succeed and return the expected response shape.

Look at the first Console error and the failed network request. Later errors may simply be consequences of the first failure.

## Test a client-side table manually

Use a small, known dataset and check:

- headings appear in the correct order;
- one column sorts numerically and one sorts alphabetically;
- global search finds a known record;
- page length and navigation work;
- the empty table and no-match messages differ;
- responsive behavior keeps important information accessible;
- keyboard users can reach controls and see focus.

Record the expected result. For example, searching three rows for the unique name `Asha` should leave exactly one result.

## Add simple assertions during development

```js
const table = new DataTable('#learners', {
  data: [
    { name: 'Asha', score: 92 },
    { name: 'Kabir', score: 87 },
    { name: 'Meera', score: 96 }
  ],
  columns: [
    { data: 'name' },
    { data: 'score' }
  ]
});

console.assert(table.rows().count() === 3, 'Expected three learners');

table.search('Asha').draw();
console.assert(
  table.rows({ search: 'applied' }).count() === 1,
  'Expected one learner matching Asha'
);
```

Assertions are useful for development checks, but they are not a full test suite. Remove temporary diagnostics or move them into automated tests when the project grows.

## Debug Ajax separately from table mapping

First inspect the network response. If the request fails, fix the endpoint or authorization. If it succeeds, check whether the records are at `data`, `results`, or another path. Then verify each `columns.data` property.

Common symptoms:

- **No controls:** script did not run, selector is wrong, or core import failed.
- **Controls but no rows:** response path or column mapping is wrong, or data is empty.
- **Wrong sort:** numbers or dates are being treated as strings.
- **Unstyled controls:** stylesheet is missing or mismatched.
- **Repeated warning:** the same table was initialized twice.
- **Only one tenant's test data is wrong:** inspect the server authorization scope and query counts.

## Create a small test matrix

| Area | Test input | Expected result |
|---|---|---|
| Search | Unique name `Asha` | One matching row |
| Ordering | Numeric scores 9, 20, 100 | Numeric ascending order |
| Empty state | No records | Empty-table message |
| Filter state | Search with no match | No-match message |
| Ajax failure | Unavailable test endpoint | Clear error message and no crash |
| Keyboard | Tab through controls | Visible focus and operable controls |

## Exercises with answers

### 1. What should you inspect first when an Ajax table shows no records?

**Answer:** Check the network response and request status, then verify the array path and column property mappings.

### 2. Why does a table with controls but no rows need a different diagnosis than a table with no controls?

**Answer:** Controls indicate the library likely initialized; the issue may be data loading or mapping. No controls points more toward initialization, imports, or selector problems.

### 3. What do simple assertions help verify?

**Answer:** Expected conditions such as row counts and search results during development.

### 4. A numeric column sorts as 100, 20, 9. What should you check?

**Answer:** Confirm the values are numeric and the renderer returns a number for sorting, rather than formatted text.

## Coding challenge - diagnose a blank column

The records have property `fullName`, but the column uses `{ data: 'name' }`. Identify the problem and fix it.

### Solved challenge

```js
const people = [
  { fullName: 'Asha Sen', team: 'Blue' },
  { fullName: 'Kabir Das', team: 'Gold' }
];

new DataTable('#people', {
  data: people,
  columns: [
    { data: 'fullName' },
    { data: 'team' }
  ]
});
```

The earlier mapping requested a property that did not exist. Matching `fullName` exactly fixes the blank cells.

## Key takeaways

- Debug from the first Console or network error.
- Confirm structure, imports, response shape, and property paths separately.
- Test search, ordering, paging, empty states, failure states, and keyboard access.
- Use known sample data and clear expected outcomes.

## References

- [DataTables technical notes](https://datatables.net/manual/tech-notes), [DataTables troubleshooting](https://datatables.net/manual/tech-notes)
