# OptiSheets Offline

Turn a task CSV into a status report and an action board without sending it anywhere. This branch is the standalone Offline edition, separate from OptiSheets AI on the repository's default branch.

[Open the app](https://offline.optisheets.pages.dev/) or download `index.html` and open it in your browser. Try the built-in sample, or import a UTF-8 CSV with `Task`, `Status`, and optional `Minutes` headers. Use `To do`, `In progress`, or `Done` for status. The limit is 1 MB and 1,000 tasks.

Check a task to mark it Done. Export the updated board to CSV, or use your browser's Print dialog to save the report as a PDF. Export before closing or reloading the tab: the app does not save your tasks. Formula-like CSV cells are prefixed to keep them as text in spreadsheets; the prefix may be visible if you reimport the export.

No login, AI, uploads, or sync. It reads structured task CSVs, not free-form notes.

## License

Apache License 2.0. See [LICENSE](LICENSE).
