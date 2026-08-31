# Omarchy Daily Journal

Click the Omarchy clock to open a calendar, then select any date to create or open its journal note in Obsidian.

## Demo

[![Omarchy Daily Journal demo](preview.webp)](assets/daily-journal-demo.mp4)

Click the preview to watch the full workflow.

## Features

- Keeps the stock Omarchy clock and calendar design.
- Makes every visible calendar day clickable.
- Stores notes as `YYYY/MM/YYYY-MM-DD.md`.
- Uses one Obsidian template for calendar clicks and Daily Notes.
- Never overwrites an existing note.
- Rejects invalid calendar dates.

## Requirements

- Omarchy 4 or newer
- Obsidian
- `jq`

## Install

```bash
omarchy plugin add https://github.com/RovshanMuradov/omarchy-daily-journal.git --yes
omarchy plugin disable omarchy.clock
omarchy plugin enable io.github.rovshanmuradov.daily-journal --section center --after omarchy.indicators
~/.config/omarchy/plugins/io.github.rovshanmuradov.daily-journal/setup
```

Open `~/Documents/Journal` as an Obsidian vault once. After that, click any date in the Omarchy calendar to create or open its note.

## Storage

Journal data is kept outside the plugin and is never part of this repository:

```text
~/Documents/Journal/
├── .obsidian/
├── _templates/
│   └── Daily Journal.md
└── 2026/
    └── 08/
        └── 2026-08-30.md
```

New notes start with:

```yaml
---
date: 2026-08-30
tags:
  - journal
---
```

The bundled template and Daily Notes configuration are copied only when their destination files do not already exist.

## Setup scope

The setup command uses no `sudo`, network access, or background service. It only creates these files when they are missing:

```text
~/Documents/Journal/_templates/Daily Journal.md
~/Documents/Journal/.obsidian/daily-notes.json
```

Existing files are never overwritten.

## Uninstall

```bash
omarchy plugin remove io.github.rovshanmuradov.daily-journal
omarchy plugin enable omarchy.clock --section center --after omarchy.indicators
```

Uninstalling the plugin does not remove `~/Documents/Journal`, its notes, template, or Obsidian settings.

## Attribution

Based on the MIT-licensed `omarchy.clock` plugin from [Omarchy](https://github.com/omacom/omarchy).
