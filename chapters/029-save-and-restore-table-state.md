# Chapter 029 - Save and Restore Table State

## In this chapter

State saving can remember a visitor's table choices, such as the current page, page length, ordering, and search. We will enable it and consider when persistence is appropriate.

## Enable built-in state saving

```js
new DataTable('#inventory', {
  stateSave: true,
  pageLength: 25
});
```

With `stateSave` enabled, DataTables can restore useful table state when the page is revisited. Exact storage behavior depends on the installed version and its configuration. Test it in the intended browser and application context.

State can make a large table more convenient. A user who chooses a category, page size, and sort order may appreciate seeing those choices again.

## State is not application data

Saved table state is a preference, not a source of truth. Do not save records, passwords, access tokens, confidential search terms, or authorization decisions as table state. A user can inspect or clear browser storage, and a saved filter must never grant access to data.

When an account is shared by multiple people, consider whether restoring a previous person's search and page is appropriate. Browser storage may be shared on a kiosk or classroom computer.

## Choose a storage duration

Some configurations use a duration option to control how long saved state is considered valid. Keep saved preferences only as long as they help the user. If custom state persistence is needed, use the state callbacks provided by the installed release and store only harmless preferences.

Example: remove a saved search before saving state when the project has a policy not to persist it:

```js
new DataTable('#directory', {
  stateSave: true,
  stateSaveParams: (_settings, data) => {
    data.search.search = '';
  }
});
```

This example customizes saved state. Confirm callback signatures against the exact installed version before using it in a production application.

## Reset state for troubleshooting

If a table reopens with confusing old filters or page settings, clear its saved state using the table's state API or clear the relevant browser storage entry during development. Avoid clearing all browser storage for a user when only one table's state is the issue.

## Exercises with answers

### 1. What does `stateSave: true` aim to remember?

**Answer:** Table preferences such as paging, ordering, and search, according to the library's state configuration.

### 2. Is saved state a safe place for an access token?

**Answer:** No. Tokens and secrets should not be stored as table preferences.

### 3. Can saved search state authorize access to matching rows?

**Answer:** No. Authorization must be checked by the application server for every protected request.

### 4. A shared kiosk restores another person's search. What should you consider?

**Answer:** Disable persistence, shorten its duration, or scope state to the signed-in user and clear it on logout, depending on the application design.

## Coding challenge - remember a harmless table preference

Enable state saving for a public product catalog and set a page length of 20.

### Solved challenge

```js
new DataTable('#catalog', {
  stateSave: true,
  pageLength: 20
});
```

This is suitable for harmless viewing preferences. Do not rely on saved state to store the product records themselves or to protect any private information.

## Key takeaways

- State saving can restore table interaction preferences.
- Saved state is not persistent application data or an access-control mechanism.
- Never store secrets or sensitive user data as table state.
- Consider shared devices, expiration, and reset behavior.

## References

- [stateSave option](https://datatables.net/reference/option/stateSave), [stateSaveCallback](https://datatables.net/reference/option/stateSaveCallback)
