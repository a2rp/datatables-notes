# Chapter 015 - Create Custom Sorting Rules for Special Values

## In this chapter

Dates, labels, and formatted values sometimes need a clearer sort value than the text shown to the reader. A column renderer can provide that value without changing the display.

## Why custom sorting helps

Suppose a page shows dates as `07/04/2026`. Sorting this string alphabetically does not always give chronological order across different months and years. A stable source format such as `2026-04-07` is easier to sort. If the source must use `DD/MM/YYYY`, convert it into a numeric timestamp for the ordering operation.

```js
function dateToSortValue(value) {
  const match = /^(\d{2})\/(\d{2})\/(\d{4})$/.exec(String(value));
  if (!match) return 0;

  const day = Number(match[1]);
  const month = Number(match[2]);
  const year = Number(match[3]);
  return Date.UTC(year, month - 1, day);
}

const dateColumn = {
  data: 'dateLabel',
  render: (value, type) => {
    if (type === 'sort' || type === 'type') {
      return dateToSortValue(value);
    }
    return value ?? '';
  }
};
```

`Date.UTC` accepts a zero-based month, so subtract one from a calendar month. The displayed value stays in its original human-readable form, while ordering uses a number.

For real applications, validate impossible dates too. A regular expression checks the shape, not calendar validity; for instance, it can match a day number outside the month. Prefer storing a validated ISO date or timestamp at the source when possible.

## Sort labels by an explicit priority

Alphabetical order for `High`, `Low`, and `Medium` is not the same as urgency order. Assign a rank:

```js
const priorityRank = {
  Critical: 1,
  High: 2,
  Medium: 3,
  Low: 4
};

const priorityColumn = {
  data: 'priority',
  render: (value, type) => {
    if (type === 'sort' || type === 'type') {
      return priorityRank[value] ?? 99;
    }
    return value ?? 'Unknown';
  }
};
```

Now ascending order places Critical first and Low last. Unknown labels get rank `99`, so they appear after known categories.

## Keep display, sort, and filter responsibilities clear

A renderer can be called for several data types. Use the `type` argument to return the representation needed for that operation. Keep returned values consistent: numbers for numeric order, canonical dates for date order, and readable text for display.

If the table uses server-side processing, the browser does not perform the full ordering. The server must implement the corresponding sort rule using a safe, allow-listed field and sort direction.

## Exercises with answers

### 1. Why is the display string `07/04/2026` not always a good sort value?

**Answer:** Its text order does not reliably represent chronological order across months and years.

### 2. Why does `Date.UTC(year, month - 1, day)` subtract one from month?

**Answer:** Calendar months are numbered 1 through 12, while JavaScript's date constructor month argument is zero-based.

### 3. What rank should an unknown priority receive if known values range from 1 to 4 and unknowns should sort last?

**Answer:** A larger number such as `99`.

### 4. Does a client-side renderer control ordering when server-side mode is enabled?

**Answer:** No. The server performs ordering in server-side mode and must implement the intended rule.

## Coding challenge - sort support tickets by urgency

Show the priority text, but order it `Urgent`, `Normal`, `Low` when the user clicks the priority heading.

### Solved challenge

```js
const urgencyRank = { Urgent: 1, Normal: 2, Low: 3 };

new DataTable('#tickets', {
  data: [
    { title: 'Reset access', urgency: 'Normal' },
    { title: 'Service unavailable', urgency: 'Urgent' },
    { title: 'Update profile photo', urgency: 'Low' }
  ],
  columns: [
    { data: 'title' },
    {
      data: 'urgency',
      render: (value, type) =>
        type === 'sort' || type === 'type'
          ? urgencyRank[value] ?? 99
          : value
    }
  ]
});
```

Ascending order uses the rank, while the displayed cell contains the original urgency label.

## Key takeaways

- A special value may need a canonical sort representation.
- Use renderer data types to keep display text separate from sort values.
- Define an explicit rank for non-alphabetical categories.
- Implement equivalent rules on the server when server-side processing is used.

## References

- [DataTables ordering](https://datatables.net/manual/ordering)
