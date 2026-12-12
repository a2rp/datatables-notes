# Chapter 013 - Format Dates, Numbers, and Status Labels in Cells

## In this chapter

Readable formatting helps users understand table values. We will format numbers and dates for display while keeping predictable source values for search and ordering.

## Format numbers with `Intl.NumberFormat`

JavaScript's `Intl.NumberFormat` can format numbers according to a locale and a currency:

```js
const money = new Intl.NumberFormat('en-IN', {
  style: 'currency',
  currency: 'INR'
});

console.log(money.format(1250.5));
```

The exact punctuation and grouping depend on locale rules. Keep the source value numeric; only format it when rendering for people.

```js
{
  data: 'total',
  render: (value, type) => {
    const amount = Number(value);
    if (!Number.isFinite(amount)) return type === 'display' ? '—' : '';
    return type === 'display' ? money.format(amount) : amount;
  }
}
```

`Number.isFinite` prevents values such as `NaN` from appearing as a misleading price.

## Format ISO dates for display

An ISO date like `2026-03-08` has a useful property: year, month, and day appear from largest to smallest, so text ordering matches chronological ordering when all values use that exact format.

```js
const dateFormatter = new Intl.DateTimeFormat('en-GB', {
  day: '2-digit',
  month: 'short',
  year: 'numeric',
  timeZone: 'UTC'
});

const dateColumn = {
  data: 'dueDate',
  render: (value, type) => {
    if (type !== 'display') return value ?? '';
    if (!value) return 'Not scheduled';

    const date = new Date(`${value}T00:00:00Z`);
    return Number.isNaN(date.getTime())
      ? 'Invalid date'
      : dateFormatter.format(date);
  }
};
```

The `T00:00:00Z` part makes the date parse as midnight UTC and the formatter uses UTC, avoiding a date shifting to the previous day in a different local time zone. For timestamps, choose a format and time-zone policy that matches the application.

## Make statuses consistent

Prefer clear values such as `Open`, `In progress`, and `Complete`. Avoid relying on color alone; the text should communicate the status even when color cannot be seen.

```js
{
  data: 'status',
  render: (value, type) => {
    const allowed = new Set(['Open', 'In progress', 'Complete']);
    const label = allowed.has(value) ? value : 'Unknown';
    return label;
  }
}
```

This returns plain text and substitutes a predictable label for unexpected values.

## Exercises with answers

### 1. Should a formatted currency string replace the numeric source value?

**Answer:** No. Keep a number for sorting and calculations; format it for display only.

### 2. Why choose a time-zone rule for date formatting?

**Answer:** A date or timestamp can appear on different calendar days in different time zones. A deliberate rule avoids accidental shifts.

### 3. Why should status not be communicated only by a red or green background?

**Answer:** Some users cannot distinguish the colors, and color may be absent in a printout or other display. Include a text label.

### 4. What should a renderer do with a missing due date?

**Answer:** Return an intentional fallback such as `Not scheduled`, rather than showing an invalid or confusing value.

## Coding challenge - format a due date and score

Create column definitions that display a date in a readable format and a score with one decimal place, while preserving raw values for ordering.

### Solved challenge

```js
const scoreFormatter = new Intl.NumberFormat('en-IN', {
  minimumFractionDigits: 1,
  maximumFractionDigits: 1
});

const columns = [
  {
    data: 'dueDate',
    render: (value, type) => {
      if (type !== 'display' || !value) return value ?? '';
      const date = new Date(`${value}T00:00:00Z`);
      return Number.isNaN(date.getTime())
        ? 'Invalid date'
        : dateFormatter.format(date);
    }
  },
  {
    data: 'score',
    render: (value, type) => {
      const score = Number(value);
      if (!Number.isFinite(score)) return type === 'display' ? '—' : '';
      return type === 'display' ? scoreFormatter.format(score) : score;
    }
  }
];
```

This solution expects ISO date strings such as `2026-04-15` and numeric scores. The display values are readable, while the score remains a number for ordering.

## Key takeaways

- Use locale-aware formatters for numbers and dates.
- Keep source values in a form suitable for sorting and filtering.
- Handle missing or invalid values deliberately.
- Make status understandable with text, not color alone.

## References

- [DataTables renderers](https://datatables.net/manual/data/renderers)
