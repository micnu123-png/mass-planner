# Catholic Mass Planner

## Mass Plans

Open `mass-planner.html` in Chrome. The Mass Plans home screen has **Create New** and **Open**.

- **Create New** makes a blank plan with a required title and optional date, then opens it automatically.
- **Open** lists plans saved in the current browser and reads public JSON plan files from the configured GitHub repository. Search by title or date.
- Changes to the open plan are autosaved in this browser. The last open plan is restored after refresh. Returning home keeps the plan saved.
- Repository plans are read-only in this app. Opening one creates a local copy; edits do not update GitHub.

### Configure public GitHub reading

Edit the `MASS_PLAN_REPOSITORY` object near the beginning of the script in `mass-planner.html`:

```js
const MASS_PLAN_REPOSITORY = {
  owner: "YOUR_GITHUB_OWNER",
  repository: "YOUR_REPOSITORY",
  folder: "mass-plans",
  branch: "main"
};
```

Set `owner` to the GitHub account or organization, `repository` to the repository name, `folder` to the directory holding individual `.json` plans, and `branch` to the branch containing that directory. The repository must be public for unauthenticated reading. Each JSON file should contain a Mass Plan object with `title`, optional `date` and `notes`, and `sections`; each section contains `items`, and activity items may contain `hymns` and `notes` arrays.

This static offline app has no secure GitHub write service. Creating a new plan and editing any plan save locally only. It does not upload, import/export, or delete repository files, and it does not contain a GitHub token. Configure the public repository and folder to enable online reading; no repository settings can enable secure writes from this page alone.

## Hymn Library

Select **Hymn Library** to search, filter, sort, add, edit, or delete hymns. The built-in CH 1–508 records are marked as official catalogue entries; custom hymns are identified separately. Lyrics and notes are optional. A custom confirmation modal appears before deleting a hymn or replacing the library from JSON.

Use **Export Hymn Library JSON** and **Import Hymn Library JSON** for a separate library backup. Library import validates the JSON and never changes Mass Plans. Existing Mass activity hymn selections retain their saved title and number if a library entry is later edited or deleted.

## Mass activity items

Activities can have any combination of hymns and standalone notes. Notes have optional titles and required content, and can be edited, deleted, and reordered independently. Existing hymn-only plans are normalized when loaded.

## Local storage and offline use

- Hymn Library: `localStorage` key `massPlannerCatalogue_v1`.
- Mass Plan collection: `localStorage` key `massPlannerSavedPlans_v1`.
- Currently open plan pointer: `localStorage` key `massPlannerActivePlanId_v1`.
- A compatibility copy of the active plan remains at `massPlannerData_v1`.

All locally saved plans, the Hymn Library, notes, and assigned hymns remain available offline in the same browser profile. **Open** can browse local plans offline. Public GitHub listing and retrieval require an internet connection. Clearing browser site data removes local copies, so keep separate Hymn Library JSON backups when needed.
