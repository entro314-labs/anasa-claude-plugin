---
name: organize-notes
description: Create, move, rename or delete notes in someone's Anasa vault. Use when they ask to make a new note in their vault or in a particular folder, to file something from the conversation as a note, to move a note to another folder, to rename a note, or to delete a note.
---

# Creating, moving and deleting notes

`create_note`, `move_note` and `delete_note` belong to the `anasa-vault` server and run in the
open Anasa app. They came after Anasa 1.3.0: if they are not in your tool list, the person's
Anasa is 1.3.0 or earlier. Say that updating Anasa adds them; until then, a new note can go to
the inbox with `capture-to-anasa`, and moving, renaming and deleting are done in Anasa.

They need Anasa running with **Enable MCP server** and **Let agents use the open app** switched
on (Settings → AI Features → MCP server). When they are not, the tool answers "Anasa is not
open, or its live bridge is off"; tell the person where the switches are and stop.

To change the text inside a note, see `revise-the-open-note`.

## Every change waits for the person

Each call opens an approval prompt in the Anasa window and returns once the person answers.
Tell them to look at Anasa. With no answer in about two minutes the call comes back as an
error, the prompt is withdrawn, and nothing changed.

- Declined: accept it. Do not send the same change again; ask what they would like instead.
- The person can choose to allow further creations or moves for the rest of that Anasa session.
  That is theirs to offer; do not ask for it.
- Send calls one after another, never in parallel.

## Create a note

`create_note` takes:

- `title` (required): the note's title. The file is named after it.
- `content` (optional): the note's Markdown body.
- `folder` (optional): a folder relative to the vault, such as `Projects/Alpha`. Left out, the
  note goes at the top of the vault.
- `tags` (optional): tags, written into the note's properties.

It returns the new note's `id`, `title` and `path`. Tell the person the path it returned.

- Use a folder the person named, or one their existing notes are in. To learn where things
  live, search with `search_notes` and look at the `path` of what comes back. A folder that
  does not exist yet is made with the note, so check the spelling of an existing one, and do
  not invent a folder structure for them.
- Use tags the person named or already uses (`list_tags`). Do not make up a tagging scheme.
- Write the note to stand on its own: someone opening it next month has not read this chat.
  Plain Markdown, with no commentary addressed to the person.
- The call is refused when a note already exists at that place. Choose another title with the
  person, or change the existing note with `edit_note`. Do not retry with a made-up suffix.
- A call that returned an `id` made the note. Never send it again to be sure.

When the conversation is in chat, or Anasa is closed, this tool is not there; `capture-to-anasa`
sends the note to the inbox instead.

## Move or rename a note

`move_note` takes:

- `note_id`: the note's `id`, from `search_notes`, `read_note` or `get_open_note`.
- `new_path`: where the file goes, relative to the vault and ending in the file name, such as
  `Archive/Trip plan.md`.

The note's title follows its file name, so a new file name in the same folder is a rename, and
one call can move and rename together.

- Find the note first and take its `id` and current `path` from the result. Keep the file
  name, and its `.md`, unless a rename is what they asked for.
- The call is refused when a file already exists at the new path. Say so and ask.
- Other notes link to a note by its title. Whether those links are updated after a rename
  depends on the person's own setting in Anasa, so say that a rename can leave links to the old
  name behind. `find_backlinks` shows which notes link to it.
- Say where the note is now, using the path the call returned.

## Delete a note

`delete_note` takes `note_id`.

- Delete only a note the person asked you to delete. A request to tidy, merge or archive is not
  a request to delete; moving a note to an archive folder is `move_note`.
- Name the note by its title and path before you send the call, unless they just pointed at it.
  When two notes share a title, say which one by its path.
- The person is asked about every deletion. There is no way to allow deletions in advance, so
  several deletions are several prompts; say so before you start.
- A deleted note goes to Recently Deleted in Anasa, and the person can restore it there. You
  cannot restore it from here, so say where it went.
- Before deleting a note others link to, `find_backlinks` tells you what will be left pointing
  at nothing. Mention it.

## What is out of reach

- A note the person has hidden from AI reads as "not found" to all three tools. Say you could
  not find it, and do not try another route.
- Only the vault open in Anasa. A path outside it is refused.
- Folders cannot be created, renamed or deleted on their own, and several notes cannot be
  changed in one call.

## Afterwards

Say in a line or two what was created, moved or deleted, with the paths. If some calls were
approved and others declined or timed out, say which. Do not claim a change that was not
approved.
