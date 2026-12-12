# Chapter 021 - Localize Labels, Dates, and Table Messages

## In this chapter

Localization adapts text and value presentation for the people using a page. We will translate table controls, format dates and numbers, and keep the source data usable for sorting.

## Translate control labels

DataTables language settings can replace default control text:

```js
new DataTable('#students', {
  language: {
    search: 'Search students:',
    lengthMenu: 'Show _MENU_ students per page',
    info: 'Showing _START_ to _END_ of _TOTAL_ students',
    infoEmpty: 'No students to display',
    zeroRecords: 'No students match this search',
    paginate: {
      first: 'First',
      last: 'Last',
      next: 'Next',
      previous: 'Previous'
    }
  }
});
```

For a Hindi interface, for example:

```js
language: {
  search: 'विद्यार्थी खोजें:',
  lengthMenu: 'प्रति पृष्ठ _MENU_ विद्यार्थी दिखाएँ',
  info: '_TOTAL_ में से _START_ से _END_ तक दिखा रहे हैं',
  zeroRecords: 'इस खोज से कोई विद्यार्थी नहीं मिला',
  paginate: {
    first: 'पहला',
    last: 'अंतिम',
    next: 'अगला',
    previous: 'पिछला'
  }
}
```

The `_MENU_`, `_START_`, `_END_`, and `_TOTAL_` placeholders remain intact so the library can insert current values.

## Format numbers for the audience

Use `Intl.NumberFormat` to format a number with a chosen locale and currency:

```js
const formatter = new Intl.NumberFormat('en-IN', {
  style: 'currency',
  currency: 'INR'
});

formatter.format(1250.5);
```

The `en-IN` locale controls grouping and punctuation; `INR` specifies the currency. Keep the record's original `1250.5` numeric value for sorting and calculations, and format it only for display.

## Format dates deliberately

```js
const formatter = new Intl.DateTimeFormat('en-IN', {
  day: '2-digit',
  month: 'short',
  year: 'numeric',
  timeZone: 'UTC'
});

const date = new Date('2026-04-15T00:00:00Z');
formatter.format(date);
```

The language of labels and the formatting of dates are separate concerns. Choose a locale and time zone that match the application's audience and business rules. Do not silently reinterpret a date-only value as a timestamp in a different time zone.

## Check layout after translating

Some translated words are longer than the default labels. Check that search controls remain usable, pagination controls do not overlap, and text wraps naturally on narrow screens. Use clear wording rather than overly literal translations.

## Exercises with answers

### 1. Should you translate `_TOTAL_` itself?

**Answer:** No. It is a placeholder token that DataTables replaces with the number. Translate the surrounding words.

### 2. What determines the grouping and punctuation in `Intl.NumberFormat`?

**Answer:** The locale argument and the formatting options.

### 3. Should a localized display string replace a numeric source value?

**Answer:** No. Keep the raw number for sorting and calculations and format it for display.

### 4. Why check a page after changing language labels?

**Answer:** Translated text can be longer and may cause wrapping, overflow, or crowded controls.

## Coding challenge - localize a compact order table

Set a Hindi search label and pagination labels for a table with rows per page.

### Solved challenge

```js
new DataTable('#orders', {
  language: {
    search: 'ऑर्डर खोजें:',
    lengthMenu: 'प्रति पृष्ठ _MENU_ ऑर्डर',
    info: '_TOTAL_ में से _START_ से _END_ ऑर्डर',
    zeroRecords: 'कोई मेल खाता ऑर्डर नहीं मिला',
    paginate: {
      first: 'पहला',
      last: 'अंतिम',
      next: 'अगला',
      previous: 'पिछला'
    }
  }
});
```

The control words are translated and the placeholder tokens are preserved for dynamic counts.

## Key takeaways

- Configure interface language with the `language` option.
- Preserve DataTables placeholder tokens in translated strings.
- Use locale-aware formatters for dates and numbers.
- Test translated layouts at narrow widths and with realistic data.

## References

- [DataTables internationalisation](https://datatables.net/manual/i18n)
