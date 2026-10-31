# Less common workflows

Read the section that matches the request before acting. Everything in the main skill still applies,
including precision mode, the two-step rule, and the rules for refused changes.

## Importing a list
- Read `import_schema` first and map the user's columns to its fields.
- Each row's `location` must match a name from `locations_list` exactly: a mismatched name creates a
  new location instead of erroring. Check the names against the user's locations before importing.
- A call takes up to 500 rows. Tell the user how many bottles and which new locations (if any) will be
  created, and get a yes before calling `bulk_import_bottles`.
- Imported rows are final: there is no pending-review entry for them, so they can't be reviewed or
  undone the way single additions can. Say so before committing.
- Valid rows import and invalid ones are skipped and listed with reasons; rows that repeat inside the
  file stay separate bottles, and matches with existing bottles are flagged. Relay the result briefly.

## Reviewing and undoing the assistant's changes
- `get_pending_review_items` lists changes made by any AI app (or the web app's chat) that haven't been
  accepted or undone. Each has an `action_id`. They auto-accept after 7 days. Human edits in the web
  app are never in the list.
- When the user wants something undone, find the matching entry, say in a sentence what undoing it
  would reverse, then call `undo_recent_action`. It is refused if the change was already undone or
  accepted or is past the 7-day window.
- `accept_recent_action` marks a change reviewed without changing the cellar. Use it only when the user
  says the change is fine.
- `approve_pending_bottle_actions` marks a newly added bottle as reviewed, and after that its name,
  quantity, and location can no longer be edited through the assistant and `delete_bottle` no longer
  applies. Don't approve on your own initiative. While a bottle is still pending, correct it with
  `update_bottle` or remove it with `delete_bottle`.

## Storage locations
- Start with `locations_list` for the ids and bottle counts. Names passed as `expected_label` must
  match the current name exactly.
- Creating, renaming, and assigning a box or bin to a different shelf or box are low-risk. Moving a
  shelf or box moves its contents. Moving everything at a location to another location leaves the
  source in place and is two-step.
- Deleting a location, shelf, box, or bin archives everything active under it, bottles included, and
  can't be undone from the app. Say how many bottles are affected and use the two-step flow.
- To move particular bottles, use `move_bottle`.

## Sample cellar
- An account with no bottles may show that a sample cellar (flagged sample wines in their own
  locations) is available. If the user has nothing in their cellar and wants to explore, you may
  mention it once. Load it only if they ask.
- Removing it is two-step and removes only sample data, never anything the user added.
- The removal preview says what is kept (a sample location holding a bottle the user added becomes theirs
  without the "Sample: " prefix). Tell the user that from the preview before they confirm; don't guess.

## Exporting and backing up
- `backup_status` shows when the collection was last exported.
- `export_collection` makes csv, json, xlsx, ods, or pdf. `active` covers bottles on hand; `full` adds
  consumed and removed history (json is always full); it can be limited to one location. JSON is the
  recommended recovery format and needs no AI to restore.
- Ask what the export is for only if it changes the format. Give the download link as returned and say
  it is short-lived (a few minutes); offer to generate another.
- For a styled document made from the collection, `brand_guidelines` returns Cellaronomy's visual
  identity values.
