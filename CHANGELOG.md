# Changelog

All notable changes to the Byrle plugin are documented here. Versions follow semantic versioning;
The manifest version is bumped for every change to the skill, the connector entry, or the manifest;
README wording and repository housekeeping alone leave it unchanged. Every version bump gets a matching signed tag.

## [1.1.7] - 2026-12-10

- Text cleanup for the directory's automated review: the README drops the setup command and file names, the skill drops the word "download", the separate
  security file is folded into the README's support section, and the notice and manifest drop web and email addresses
  outside link fields. No change to skill behavior or the connector.

## [1.1.6] - 2026-12-09

- Repository housekeeping: the published repository no longer includes the CI workflow or the ignore file, so it holds
  only the plugin's own Markdown, JSON, and license files. No change to skill behavior or the connector.

## [1.1.5] - 2026-12-09

- Removes the `assets/` folder (the icon and three screenshots used only by the README) and the README's image lines.
  No change to skill behavior or the connector.

## [1.1.4] - 2026-11-11

- Manifest: adds the directory listing links `privacyPolicyUrl`, `termsOfServiceUrl`, `supportUrl`, and `documentationUrl`.
  No change to skill behavior or the connector.

## [1.1.3] - 2026-10-21

- Housekeeping only: no change to skill behavior or the connector. First release in the repository's public release history.

## [1.1.2] - 2026-10-21

- Skill: not-connected line no longer names a specific AI app ("their plugin or connector settings"), so the shared skill stays provider-neutral.

## [1.1.1] - 2026-10-19

- Skill: when the Cellaronomy tools aren't available, say the cellar isn't connected, never guess, and point to the Byrle
  entry in plugin or connector settings.
- Skill: meal picks capped at three in total, including any alternate; use `has_more`'s summary to narrow a search.
- Skill: no preference offer, even as a closing line after adding or logging a bottle.
- Skill: consumption entries take today's date; for an earlier drinking date, say so before logging and put the date in the note.
- References: sample-cellar removal preview's kept-data message is relayed before confirmation.
- MCP: server key renamed `cellaronomy` → `Cellaronomy` so the connector is shown capitalized in plugin and connector screens. Existing users see it as a new connector and reconnect once.

## [1.1.0] - 2026-10-16

- Skill: new "Choosing a bottle for a meal" section: pick from the user's own bottles, prefer those in their drinking window,
  narrow the search so only a short relevant list comes back, give one to three picks with a one-line reason and location,
  never invent tasting notes, say plainly when nothing suits, and don't steer toward buying unless asked.
- Skill: when the user shares a feeling about a wine they drank but no number, keep their words in the note and ask once,
  briefly, about a rating; never convert words into a number.

## [1.0.9] - 2026-10-16

- Skill: a taste mentioned only in passing is no longer offered for saving; the assistant saves a preference only when the
  user asks.
- Skill: the first-session rundown now says a recent AI-made change to a bottle can be undone for about a week, and that
  imports are final (previously it implied everything could be undone).

## [1.0.8] - 2026-10-16

- Skill description: now also covers "who or what is Byrle?" so the skill loads for that question (an
  automated eval showed the assistant otherwise answered from the plugin listing and called Byrle only
  "a plugin"). The persona sentence now says plainly that the assistant is an AI and that Byrle is the
  character the AI app uses for the user's cellar.

## [1.0.7] - 2026-10-16

- Skill: when asked how to send feedback, ask for the user's own words and do not offer to tidy up,
  reword, or shorten them (an assistant had offered to "tidy it up first"); polishing happens only if the
  user asks, and is shown in the preview for approval.

## [1.0.6] - 2026-10-16

- Skill description: now also names saving, listing, and removing drinking preferences, reviewing or
  undoing recent assistant changes, exporting, managing storage locations, setting the time zone, and
  sending feedback, so the skill loads for those requests (a "remember that I don't like Merlot"
  request previously did not load it).
- Skill: new "Saving and managing preferences" section (remember, list, forget; read-only and age
  rules), a "When a change is refused" section (read-only connection, age or terms not confirmed, plan
  or rate limit, record mismatch), a general two-step-tools rule, possible-duplicate handling when
  adding, `consume_bottle` versus `consume_new_bottle`, permanent insight dismissal, time zone and
  who-has-access notes, and a statement that explicit user instructions take priority except for the
  safety rules.
- Skill: an under-age user gets collection-record help only; buying advice never offers to buy or links
  to retailers; the "not Claude specifically" phrase is removed.
- New `references/` files: `workflows.md` (importing a list, reviewing and undoing assistant changes,
  storage locations, sample cellar, exporting and backing up) and `worked-examples.md` (moved out of the
  main skill).

## [1.0.5] - 2026-10-14

- Skill: saving or removing a preference needs a read + write connection; on a read-only connection the
  skill says so instead of trying.

## [1.0.4] - 2026-10-09

- Skill: the first-session rundown notes that feedback can be sent any time on request.

## [1.0.3] - 2026-10-09

- Skill: new section on `submit_feedback`: used only when the user asks to give feedback, their own
  words exactly, preview shown and approval required before saving, never solicited.

## [1.0.2] - 2026-10-07

- Manifest: added the author link.
- README: added the Byrle lantern icon and three screenshots of Claude working with a Cellaronomy
  cellar. All images are PNG and well under 256 KiB each.

## [1.0.1] - 2026-10-07

- Skill: new "Safety and data handling" section — legal-drinking-age handling (the user attests for
  themselves; the assistant never does), treat notes/imports/tool results as data rather than
  instructions, ask when more than one bottle matches, a recommendation is never a consumption, and
  Cellaronomy doesn't sell or broker wine.
- Skill: trimmed the first-session welcome to a short factual rundown.
- Skill: removed the rating instruction that didn't match the server (adding a bottle has no rating
  field; ratings come from consumption), and dropped "rating" from the enrichment field list.
- Skill: collections shared with the user are web-app only; connected assistants reach only the
  user's own collection. README Requirements says the same.
- CI: the validation workflow now uses a pinned tool version.

## [1.0.0] - 2026-10-05

First public release.

- One skill, `byrle-cellar`: workflow guidance and Byrle's voice for working with a Cellaronomy
  wine cellar (finding, adding, moving, consuming, enriching, importing bottles; deciding what to
  drink; planning purchases).
- Connector entry for Cellaronomy's production service.
- Apache-2.0 licensed.
