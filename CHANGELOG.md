# Changelog

All notable changes to the Anasa plugin for Claude are documented in this file.

## [1.1.0] - 2026-12-22

### Added

- **Notes.** Claude can create a note in your vault, move or rename one, and delete one, through
  the open Anasa app. Each change waits for your approval in Anasa, and a deletion asks every
  time. The new `organize-notes` skill covers them.
- **Tasks.** Claude can list your tasks, and complete, change or delete one once you approve it
  in Anasa. The new `manage-tasks` skill covers them.
- **Taking a note back.** The Anasa connector can remove a note Claude sent while it is still
  waiting in your inbox.

The note and task tools need a version of Anasa newer than 1.3.0. With 1.3.0 or earlier the
plugin works as before, and the skills tell Claude to say that updating Anasa adds them.

### Changed

- The `anasa`, `turn-items-into-tasks`, `capture-to-anasa` and `revise-the-open-note` skills and
  the README describe the larger tool set, and say which changes ask for approval.

## [1.0.0] - 2026-11-24

- The first release: the Anasa connector, a launcher for the `anasa-mcp` server in the desktop
  app, and five skills.
