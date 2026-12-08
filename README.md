# Mass Planner Hymn Library

## Use the Hymn Library

1. Open `mass-planner.html` in Chrome and select the **Hymn Library** tab.
2. Use **Add Hymn** to add a custom hymn. A number, lyrics, and notes are optional; choose a category and enter a title.
3. Use the search box for title, lyrics, notes, category, or number. Use **Filter by hymn number** to narrow by a number, and choose a sort order.
4. Select **Edit** or **Delete** on a row to manage it. Deleting asks for confirmation. Mass activities that already use a hymn keep their saved title and number.
5. Use **Export Hymn Library JSON** for a library-only backup. Import accepts a JSON object with a `hymns` array (the exported format); a custom in-app confirmation appears before replacing the library.

The **Mass Planner** tab retains the programme, activity editor, printing, and its separate plan JSON import/export. A library import never changes the Mass Plan.

## Storage

The Mass Plan is stored in `localStorage` under `massPlannerData_v1`. The Hymn Library is stored independently under `massPlannerCatalogue_v1`. Both persist in the browser profile on that computer. Export backups regularly if you need to move data or protect it from browser storage clearing.

The built-in CH catalogue contains all numbers CH 1–508. Existing records below CH 145, including their duplicate-number records, are retained; the complete number range is available. Catalogue entries are marked **Official CH catalogue** and user-created entries are marked **Custom hymn**.

## Mass activity notes

Each Mass activity has separate **Add Hymn** and **Add Note** buttons. Notes have an optional title and required content, with edit, delete, and reorder controls. Notes are saved as typed note entries alongside typed hymn entries; existing hymn-only plans are migrated on load. Mass Plan JSON export/import includes notes, while the Hymn Library remains separate.