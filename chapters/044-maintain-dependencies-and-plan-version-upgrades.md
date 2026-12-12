# Chapter 044 - Maintain Dependencies and Plan Version Upgrades

## In this chapter

DataTables core, styling integrations, and extensions are separate dependencies. Maintaining them as a compatible set makes upgrades safer and troubleshooting easier.

## Record dependencies consistently

In a package-managed project, commit the package manifest and lock file. They record which packages the project uses and help other developers install a reproducible dependency set.

Use your package manager to add the required packages and inspect the installed set:

```sh
npm install datatables.net-dt datatables.net-responsive-dt
npm ls datatables.net-dt datatables.net-responsive-dt
```

The package manager records version ranges in the manifest and exact resolved versions in the lock file. Verify that the selected core and extensions are compatible with each other and with the project. Keep the lock file updated through the package manager rather than editing resolved entries by hand.

## Upgrade in a safe sequence

1. Note the installed core, styling, and extension versions.
2. Review the change notes for versions between the current and target releases.
3. Upgrade in a branch or isolated practice environment.
4. Update compatible core and extension packages together.
5. Rebuild the project and check for warnings or missing modules.
6. Run the table test matrix from the previous chapter.
7. Test a staging build with realistic content and data sizes.
8. Deploy with a rollback plan.

For a major version upgrade, read the migration notes carefully and expect some API or asset changes. Test all custom renderers, extension buttons, localization, and server-side endpoints.

## Avoid duplicate asset versions

Do not load core through a package import and also add a second copy through a script tag. Duplicate versions can cause initialization failures and extension mismatches. Keep one dependency path and verify the browser's loaded assets when behavior is unexpected.

## Keep an upgrade checklist

- Package manifest and lock file are committed.
- Core and extension versions are compatible.
- No duplicate core or extension assets are loaded.
- Search, ordering, paging, filters, export, and responsive behavior work.
- Console and network show no new errors.
- Accessibility and performance checks still pass.
- A rollback can restore the previous known-good build.

## Exercises with answers

### 1. Why commit a lock file?

**Answer:** It records resolved package versions so installations can reproduce a known dependency set.

### 2. Why should core and extensions be checked together?

**Answer:** Extensions depend on DataTables interfaces and styling packages; incompatible versions may fail or behave differently.

### 3. Why is loading two copies of the core risky?

**Answer:** They can create separate instances or conflicting APIs, causing warnings and unpredictable behavior.

### 4. What should be tested after a major upgrade?

**Answer:** Initialization, columns, renderers, search, ordering, paging, extensions, Ajax contracts, localization, accessibility, and performance.

## Coding challenge - write an upgrade checklist

Plan a safe upgrade for a table using core, Responsive, and Buttons.

### Solved challenge

```text
1. Record current core, Responsive, and Buttons versions.
2. Read the migration notes for the target major version.
3. Upgrade core and both extensions to compatible releases in a branch.
4. Rebuild and confirm only one copy of each asset loads.
5. Test search, ordering, export, mobile layout, Ajax errors, and permissions.
6. Deploy to staging and review the rendered table.
7. Keep the previous package lock and build available for rollback.
```

The plan upgrades related components together and checks features that depend on each one.

## Key takeaways

- Manage the core, styling integration, and extensions as a compatible set.
- Commit the manifest and lock file.
- Upgrade in a branch, test behavior, and deploy with rollback available.
- Avoid duplicate copies of DataTables assets.

## References

- [DataTables upgrade guide](https://datatables.net/upgrade/), [DataTables download builder](https://datatables.net/download/)
