---
name: monthlet
description: Work with the notes in a local monthlet vault through the monthlet MCP server. Use when the user asks to find, read, create, edit, tag, move or organize monthlet notes or spreadsheets, or mentions their monthlet vault. Explains which tool to use for each step, how to edit a note without losing charts and other elements, and what to do when a tool is turned off.
---

# Working with monthlet notes

monthlet is a note app that keeps its notes as files in a folder on the user's computer (the vault). The monthlet MCP server, which runs inside the app, lets you search, read and, if the user allows it, change those notes.

## Use the tools, not the files

A monthlet note is an `.html` file. It holds the visible body and a JSON copy of the note's blocks (charts, tables, embeds, calculations) that must stay in step with the body. If you write the file directly, the two can disagree and the note can break or lose elements.

- Do not create, edit, move or delete files in the vault with file tools or shell commands. Use the MCP tools below, even if you can see the vault folder.
- Paths in tool arguments are relative to the vault root, as returned by `list_notes` and `search_notes`.

## Before you start

The server answers only while the monthlet app is open and its MCP server is on. If a call fails with a message that monthlet is not running or the MCP server is off, ask the user to open monthlet and turn on **Settings > Connectors > Publish to external agents**. Then try again.

## Find

- `search_notes`: find notes by what they are about. Results come back ranked by relevance. If `truncated` is true there are more hits, so raise `limit` or narrow the query.
- `grep_notes`: find every place an exact string (or a regular expression) appears, with line numbers. Before you tell the user that some text does not exist, check that `skipped` is 0.
- `list_notes`: get an overview of the vault, or of one folder. Each item has a `kind`: use `read_note` for notes and `read_sheet_range` for spreadsheets.
- `list_folders`, `get_backlinks`, `list_attachments`: the folder tree, the notes that link to a note, and the files attached to notes.

## Read

- `read_note` returns the body as Markdown, with frontmatter at the top.
- Charts, embeds, calculation blocks and other elements that Markdown cannot express appear as placeholder code fences (`monthlet-block`) with an id. Use `read_chart_data` for the numbers in a chart.
- For a long note, read a range of lines with `offset` and `limit`. A line number from `grep_notes` can go straight into `offset`. A range read does not return a `version`, so you cannot change the note from it; read the whole note before you edit.
- Spreadsheets are not notes: read them with `read_sheet_range`.

## Change

Writing is off by default. See "When a tool is turned off" below.

1. Read the whole note with `read_note` and keep the `version` it returns.
2. Choose the tool:
   - `edit_note` for a part of the body. `old_string` must match the body exactly, whitespace and line breaks included. If it appears more than once, add surrounding text, or set `replace_all` to true.
   - `update_note` to rewrite the whole body. Pass the full new body, not only the changed part.
   - `create_note` for a new note, `update_tags` to add or remove tags, and `apply_sheet_edits` for spreadsheet cells.
3. Pass the `version` you kept. If the note changed after you read it, the call is rejected: read it again, apply your change to the new text, and retry. Do not retry with the old `version`. Each successful `edit_note` or `update_note` returns a new `version` for your next change.
4. Leave the `monthlet-block` placeholder lines exactly as they are. Deleting a placeholder line deletes that element from the note.
5. `[[Note name]]` becomes an internal link. Names that cannot be found come back in `unresolvedWikilinks`, and names that match several notes come back in `ambiguousWikilinks`; write `[[folder/Note name]]` to pick one, or tell the user.

The app keeps the previous version of a note in its change history, so the user can undo your change there.

## When a tool is turned off

Reading is on as soon as the user publishes the vault. Three more switches, all off by default, sit in the same settings section (**Settings > Connectors > Publish to external agents**):

| Switch | Tools |
| --- | --- |
| Allow writing | `create_note`, `update_note`, `edit_note`, `update_tags`, `create_folder`, `create_sheet`, `apply_sheet_edits`, `add_attachment` |
| Allow moving and renaming | `move_note`, `move_folder`, `rename_note`, `rename_folder` |
| Allow deleting | `delete_note`, `delete_folder`, `merge_notes` |

Moving, renaming and deleting also need **Allow writing** to be on.

If the tool you need is missing, or a call says its switch is off, tell the user which switch to turn on and wait. Do not work around it, for example by writing the file directly, or by creating a copy of a note when you cannot rename or move it.

Deleted notes and folders go to the system trash. Even when deleting is allowed, confirm with the user before you delete or merge notes.
