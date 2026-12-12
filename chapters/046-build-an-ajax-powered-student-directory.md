# Chapter 046 - Build an Ajax-Powered Student Directory

## Project goal

Build a directory that loads fictional learner records from an application endpoint. The table will map JSON properties, filter by cohort, and report loading or request errors.

## Step 1 - Define the page

```html
<main>
  <h1>Practice learner directory</h1>
  <label for="cohortFilter">Cohort</label>
  <select id="cohortFilter">
    <option value="">All cohorts</option>
    <option value="Blue">Blue</option>
    <option value="Gold">Gold</option>
  </select>
  <p id="directoryStatus" role="status" aria-live="polite"></p>
  <table id="learners">
    <caption>Fictional practice learners</caption>
    <thead>
      <tr><th scope="col">Name</th><th scope="col">Cohort</th><th scope="col">Joined</th></tr>
    </thead>
  </table>
</main>
```

## Step 2 - Agree on the JSON contract

The practice endpoint returns an object with a `data` array:

```json
{
  "data": [
    { "id": 21, "name": "Asha Sen", "cohort": "Blue", "joined": "2026-01-12" },
    { "id": 22, "name": "Kabir Das", "cohort": "Gold", "joined": "2026-02-08" }
  ]
}
```

The response shape is part of the interface between browser and server. If the endpoint uses a different array property, update `dataSrc` to match it.

## Step 3 - Load the records

```js
const status = document.querySelector('#directoryStatus');

const learners = new DataTable('#learners', {
  processing: true,
  ajax: {
    url: '/api/learners',
    dataSrc: 'data'
  },
  pageLength: 10,
  order: [[0, 'asc']],
  columns: [
    { data: 'name', render: DataTable.render.text() },
    { data: 'cohort', render: DataTable.render.text() },
    { data: 'joined' }
  ],
  language: {
    loadingRecords: 'Loading learners…',
    emptyTable: 'No learners are available.',
    zeroRecords: 'No learners match the selected filters.'
  }
});

learners.on('xhr', (_event, _settings, json) => {
  if (json) {
    status.textContent = `${json.data.length} learner records loaded`;
  }
});

learners.on('dt-error', () => {
  status.textContent = 'The directory could not be loaded. Try again later.';
});
```

`columns.data` maps each JSON property to a column. `DataTable.render.text()` treats names and cohort labels as text. In a real application, check the installed version's event behavior and use a tested error-handling path for its Ajax integration.

## Step 4 - Add a cohort filter

```js
const cohortFilter = document.querySelector('#cohortFilter');

cohortFilter.addEventListener('change', () => {
  learners.column(1).search(cohortFilter.value).draw();
});
```

Column `1` is Cohort. This example loads the dataset to the browser and filters it there. For a large directory, use server-side processing and send the selected cohort to the endpoint.

## Step 5 - Test the project

- Confirm the request succeeds and returns a `data` array.
- Search for `Asha`; expect one learner.
- Choose Blue; expect Asha Sen.
- Change the response to an empty array; expect the empty-table message.
- Use a test endpoint that returns an error; expect an error state.
- Check that the server returns only records the current user may view.

## Exercises with answers

### 1. What is the row array property in the sample response?

**Answer:** `data`, so the table uses `dataSrc: 'data'`.

### 2. Which column index is Cohort?

**Answer:** `1`.

### 3. Does Ajax loading mean server-side processing is enabled?

**Answer:** No. This project loads the returned data and filters it in the browser.

### 4. Why should the directory endpoint check authorization?

**Answer:** The server must return only records that the current user may view; client-side filters cannot protect data already sent to the browser.

## Coding challenge - add a year filter

Add a filter for the `joined` year. Assume each date is formatted as `YYYY-MM-DD` and is in column index 2.

### Solved challenge

```html
<label for="joinYear">Joined year</label>
<select id="joinYear">
  <option value="">Any year</option>
  <option value="2026">2026</option>
  <option value="2025">2025</option>
</select>
```

```js
const joinYear = document.querySelector('#joinYear');

joinYear.addEventListener('change', () => {
  const year = joinYear.value;
  learners.column(2).search(year).draw();
});
```

The year string appears in the ISO date, so the column filter finds dates containing it. For production filtering, use an exact or date-range rule appropriate to the API and validate the value on the server.

## Project review

The directory now has a defined JSON contract, mapped columns, a cohort control, and feedback for loading and empty results. A production directory must additionally define privacy, authorization, server-side filtering, and operational error handling.

## References

- [DataTables Ajax data](https://datatables.net/manual/ajax), [ajax.dataSrc option](https://datatables.net/reference/option/ajax.dataSrc)
