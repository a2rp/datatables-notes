# Chapter 039 - Improve Keyboard Access and Screen Reader Support

## In this chapter

An accessible table is understandable and usable with more than a mouse. We will give the table context, label custom controls, preserve focus, and test keyboard behavior.

## Give the table a name and structure

Add a caption that explains the table's purpose and semantic headings that identify columns:

```html
<table id="appointments">
  <caption>Upcoming practice appointments</caption>
  <thead>
    <tr>
      <th scope="col">Person</th>
      <th scope="col">Date</th>
      <th scope="col">Time</th>
    </tr>
  </thead>
  <tbody>
    <tr><th scope="row">Asha</th><td>2026-05-03</td><td>10:30</td></tr>
  </tbody>
</table>
```

The caption supplies context, column headings explain values, and the row heading identifies the person for that record.

## Label custom controls

```html
<label for="appointmentSearch">Find an appointment</label>
<input id="appointmentSearch" type="search">
```

A placeholder can show an example but should not be the only label. If the page adds custom filters or bulk actions, give each control a name that explains its purpose.

## Use keyboard-friendly controls

Use native buttons and inputs instead of clickable `<div>` elements. Native controls support keyboard interaction and provide expected focus behavior. Keep a visible focus style:

```css
button:focus-visible,
input:focus-visible,
select:focus-visible {
  outline: 3px solid #155eef;
  outline-offset: 2px;
}
```

Do not remove outlines without adding an equally visible replacement. After a search or refresh, avoid unexpectedly moving focus. If an action removes the focused row, move focus to a sensible nearby control and announce the outcome.

## Announce changing feedback

A small status region can announce results without forcing users to move focus:

```html
<p id="tableStatus" role="status" aria-live="polite"></p>
```

Update its text when a bulk action succeeds or an Ajax load fails. Keep messages brief, such as “3 tasks marked complete.” Avoid announcing every cell during a redraw.

## Do not rely on color or icon alone

Write `Complete`, not only a green badge. Give icon-only buttons an accessible name, and ensure contrast is sufficient for text and controls. A status label should remain understandable in grayscale and when colors are difficult to distinguish.

## Test with a keyboard and assistive technology

1. Use Tab and Shift+Tab to reach search, filters, buttons, and pagination.
2. Confirm focus is visible and follows a sensible order.
3. Use the keyboard to activate each control.
4. Verify table headers and row relationships are announced meaningfully.
5. Test zoom and narrow layouts; ensure controls are not clipped.
6. If possible, verify with a screen reader and different browsers.

Accessibility is not proven by one automated scan. Real people and actual interaction patterns can reveal issues that static checks miss.

## Exercises with answers

### 1. What is the purpose of a table caption?

**Answer:** It gives the table a concise description so people can understand its subject before exploring cells.

### 2. Is placeholder text a full replacement for a label?

**Answer:** No. A proper label remains available after the input has a value and communicates the control's name clearly.

### 3. Why should a focus outline remain visible?

**Answer:** Keyboard users need to know which control will receive the next action.

### 4. Should every table redraw announce every row to a screen reader?

**Answer:** No. Announce concise, meaningful status changes rather than overwhelming users with repeated content.

## Coding challenge - add an accessible search message

Create a labeled search input and a polite live status paragraph for a member table.

### Solved challenge

```html
<label for="memberSearch">Search members</label>
<input id="memberSearch" type="search">
<p id="memberStatus" role="status" aria-live="polite"></p>
```

```js
const memberTable = new DataTable('#members');
const memberSearch = document.querySelector('#memberSearch');
const memberStatus = document.querySelector('#memberStatus');

memberSearch.addEventListener('input', () => {
  memberTable.search(memberSearch.value).draw();
  const count = memberTable.rows({ search: 'applied' }).count();
  memberStatus.textContent = `${count} matching members`;
});
```

The input has a label, the status announces a concise result count, and the filter uses DataTables' API. For large or server-side datasets, report the server's filtered count instead of assuming all matching rows are loaded in the browser.

## Key takeaways

- Use captions, semantic headers, and labeled form controls.
- Keep keyboard focus visible and actions operable without a mouse.
- Announce concise state changes and do not rely on color alone.
- Test with keyboard, screen readers, zoom, and narrow screens.

## References

- [DataTables accessibility manual](https://datatables.net/manual/accessibility), [W3C WAI Tables Tutorial](https://www.w3.org/WAI/tutorials/tables/)
