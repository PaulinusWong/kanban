# Kanban VS Code Extension Blueprint

## Overview

This document captures the blueprint for a VS Code extension that acts like a kanban board backed by markdown files and a configuration file.

## Goal

Build a VS Code extension that:
- renders a kanban board from a configuration file
- creates and manages cards as markdown files
- creates and manages columns
- supports dragging cards between columns
- supports dragging columns to reorder them
- supports archiving cards
- shows archived cards grouped by year and month

## Proposed configuration shape

The extension will use a file such as `kanban.js` with the following structure. This file must live in the root of the opened workspace so the board can read and persist its configuration:

```js
{
  flags: [
    { name: "high", color: "#ff6b6b" },
    { name: "medium", color: "#ffd166" },
    { name: "low", color: "#8ecae6" }
  ],
  columns: [
    {
      name: "Todo",
      cards: [
        {
          id: "card-20260627123045123",
          name: "Write spec",
          flag: "high",
          path: ".kanban/todo/card-20260627123045123.md"
        }
      ]
    }
  ],
  archivedList: [
    {
      name: "2026",
      path: ".kanban/archives/2026.js"
    }
  ]
}
```

Example of `.kanban/archives/2026.js`:

```js
{
  archived: [
    {
      name: "Old task",
      flag: "low",
      path: ".kanban/archive/2026/06/card-20260627123045123.md"
    }
  ]
}
```

## Core concepts

### 1. Columns
- Each column is defined in `columns`.
- Each column has:
  - `name`
  - `cards`

### 2. Cards
Each card should contain:
- `id` (format: `card-{yymmddhhmmssttt}`)
- `name`
- `flag`
- `path`

The markdown file name should follow the card id exactly.

### 3. Flags
The config may include a `flags` array to define optional background colors for card flags.
Each flag entry should contain:
- `name`
- `color`

If a flag is not defined in `flags`, the UI should use a default gray color.

Each card markdown file should also include frontmatter with the same card data stored in the JSON config, excluding `path`.
Example frontmatter:

```md
---
id: card-20260627123045123
name: Write spec
flag: high
---
```

### 4. Archived cards
Archived cards are not stored directly in the main config anymore.
Instead, the main config keeps an `archivedList` array that points to yearly archive files.
Each yearly archive file contains an `archived` array of card records.

Each archive entry in `archivedList` has:
- `name` (the year, such as `2026`)
- `path` (for example, `.kanban/archives/2026.js`)

Each archived card entry should contain:
- `name`
- `flag`
- `path`

They do not need an `id`, `createdAt`, or `archivedAt` field.

## File system behavior

### Active cards
Active cards should be stored in a folder structure like:
- `.kanban/{column-name}/`

Example:
- `.kanban/todo/card-20260627123045123.md`

### Archived cards
Archived cards should be moved to a folder structure based on the archive date:
- `.kanban/archive/{year}/{month}/`

Example:
- `.kanban/archive/2026/06/card-20260627123045123.md`

The archive metadata for a given year should be stored in a file such as:
- `.kanban/archives/2026.js`

## UI behavior

### Board view
The board should show:
- all columns from the config
- each card inside its column
- drag-and-drop support between columns
- drag-and-drop support to reorder columns
- a button to create a new column
- clicking a column title should allow editing the column name through the VS Code quick input prompt

### Card actions
- Click card: open the linked markdown file
- Right-click card: show a context menu
- Edit action: allow editing of the card title and flag through the VS Code quick input prompt
- Archive action: move the card to archive and update the config

### Archive UI
- Show an archive button in the board toolbar
- Clicking the archive button opens an archive view
- The archive view shows a list of years from `archivedList`
- Clicking a year opens the archived cards list for that year
- Each archived card entry should be clickable and open its markdown file

## Functional requirements

### 1. Load board config
- Read `kanban.js` from the workspace.
- Parse the config and render the board.

### 2. Create column
- Add a new column entry to the `columns` array.
- When the user clicks the add column button, open the VS Code quick input prompt to ask for a column name.
- Add the new column at the end of the column list.
- Save the config.

When the board first starts, it should provide five default columns: `Backlog`, `Ready`, `In Progress`, `Reviewing`, and `Completed`.

### 3. Create card
- Create a new card entry in the selected column.
- Create a markdown file in the appropriate folder.
- Save the config.

### 4. Open card
- Open the markdown file associated with the card.

### 5. Move card
- Drag a card to another column.
- Update the card’s location in config.
- Move the markdown file to the new column folder.
- Update the file path in config.

### 6. Reorder columns
- Drag a column to a new position.
- Update the `columns` array order in the config.

### 7. Remove column
- If a column is empty, show a remove button in the column header.
- Clicking the remove button deletes the column from the config.
- Save the config.

### 8. Archive card
- Remove the card from active board state.
- Move the markdown file to the archive folder using the archive date.
- Append the card record to the correct yearly archive file.
- Update `archivedList` in the main config if the year file does not exist yet.
- Save the config.

### 9. Archive list
- Provide a command or button to show archived cards.
- Load the yearly archive files from `.kanban/archives/`.
- Group archived cards by year and month for display.

## Recommended extension architecture

### Extension entry points
- activate the extension
- register commands for board actions
- open a webview for the kanban UI

### Suggested modules
- `extension.ts` - activation and command registration
- `kanbanService.ts` - load/save config and manage file operations
- `webview.ts` - render the board UI
- `types.ts` - shared TypeScript interfaces

## Suggested TypeScript types

```ts
interface KanbanCard {
  id: string;
  name: string;
  flag: string;
  path: string;
}

interface FlagConfig {
  name: string;
  color: string;
}

interface KanbanColumn {
  name: string;
  cards: KanbanCard[];
}

interface ArchivedCard {
  name: string;
  flag: string;
  path: string;
}

interface ArchivedListEntry {
  name: string;
  path: string;
}

interface KanbanConfig {
  flags?: FlagConfig[];
  columns: KanbanColumn[];
  archivedList: ArchivedListEntry[];
}

interface YearlyArchiveFile {
  archived: ArchivedCard[];
}
```

## Implementation order

1. Create the extension scaffold
2. Define the config schema and file format
3. Load and save `kanban.js`
4. Render columns and cards in a webview
5. Implement create/open actions
6. Implement drag-and-drop between columns
7. Implement column creation and column reordering
8. Implement empty-column removal
9. Implement archive action
10. Implement archive list grouped by year/month

