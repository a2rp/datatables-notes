# Chapter 042 - Integrate DataTables into a Component-Based Front End

## In this chapter

Frameworks such as React manage user interfaces through components. When using DataTables in React, use the React integration so the framework and table library can coordinate updates.

## Install the React component and table core

For a React project using the default DataTables styling, add both packages:

```sh
npm install datatables.net-react datatables.net-dt
```

In the component module, import the React wrapper, its `Column` component, the DataTables core, and the CSS. Register the core once at module scope:

```jsx
import { useState } from 'react';
import DataTable, { Column } from 'datatables.net-react';
import DtCore from 'datatables.net-dt';
import 'datatables.net-dt/css';

DataTable.use(DtCore);
```

If the project uses another styling framework, use its matching DataTables integration package and stylesheet. Load each extension the same way and enable it with its options.

## Display component state as rows

```jsx
export default function App() {
  const [rows, setRows] = useState([
    { id: 1, name: 'Asha', team: 'Blue', score: 92 },
    { id: 2, name: 'Kabir', team: 'Gold', score: 87 }
  ]);

  const addLearner = () => {
    setRows((current) => [
      ...current,
      { id: 3, name: 'Meera', team: 'Blue', score: 96 }
    ]);
  };

  return (
    <main>
      <h1>Practice scores</h1>
      <button type="button" onClick={addLearner}>Add learner</button>
      <DataTable data={rows} options={{ pageLength: 5 }}>
        <Column title="Name" data="name" />
        <Column title="Team" data="team" />
        <Column title="Score" data="score" />
      </DataTable>
    </main>
  );
}
```

Each `<Column>` describes a heading and the row property to display. The React wrapper receives `rows` and manages updates when the state changes. The new array is created with the previous records plus one new record; React state should not be mutated in place.

## Keep one system responsible for updates

Do not directly edit table body nodes with `document.querySelector` while React also owns that page. Do not repeatedly destroy and recreate the DataTable on every render. Let the wrapper manage data updates, and use its documented API/ref integration when imperative table operations are required.

Keep column definitions stable where the component design requires it. If a value should be formatted, use a column renderer, and return text safely for untrusted values.

## Use Ajax data when that fits the application

The React component can also receive an Ajax configuration, which is useful when a server provides data. In that design, the server still owns authentication, authorization, and validation. Choose either the component's reactive row data or an Ajax source for a given table; do not accidentally feed the same records through both paths.

## Exercises with answers

### 1. Why install `datatables.net-react` and `datatables.net-dt`?

**Answer:** The first package provides the React component integration; the second provides DataTables core with its default styling integration.

### 2. What does `DataTable.use(DtCore)` do?

**Answer:** It registers the DataTables core implementation that the React wrapper should use.

### 3. How does the example add a learner?

**Answer:** It calls `setRows` with a new array containing the previous rows plus the new record.

### 4. Why avoid manually changing `<tbody>` with DOM methods?

**Answer:** React and the DataTables wrapper manage the rendered table. Direct DOM edits can conflict with their state and leave the displayed values inconsistent.

## Coding challenge - create a React course table

Display course title and level from React state and add one more course when a button is clicked.

### Solved challenge

```jsx
function CourseTable() {
  const [courses, setCourses] = useState([
    { id: 1, title: 'HTML Basics', level: 'Beginner' }
  ]);

  function addCourse() {
    setCourses((current) => {
      const nextId = current.reduce((max, course) => Math.max(max, course.id), 0) + 1;
      return [...current, { id: nextId, title: 'CSS Layout', level: 'Beginner' }];
    });
  }

  return (
    <>
      <button type="button" onClick={addCourse}>Add course</button>
      <DataTable data={courses}>
        <Column title="Course" data="title" />
        <Column title="Level" data="level" />
      </DataTable>
    </>
  );
}
```

Use the imports and `DataTable.use(DtCore)` registration shown earlier in the module. The example calculates a new ID from the current rows so repeated clicks do not reuse the same ID during this practice exercise.

## Key takeaways

- Use the framework integration package in component-based projects.
- Register the DataTables core once with the wrapper.
- Define columns as components and provide data through props or Ajax.
- Update React data immutably and do not manually edit framework-owned table DOM.

## References

- [DataTables installation](https://datatables.net/manual/installation), [DataTables API](https://datatables.net/reference/api/)
