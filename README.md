# Omarchy Daily Journal

An Omarchy clock plugin that opens an Obsidian journal note when a calendar day is clicked.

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
omarchy plugin add https://github.com/RovshanMuradov/omarchy-daily-journal.git --enable
~/.config/omarchy/plugins/rovshan.daily-journal/setup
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

## Uninstall

```bash
omarchy plugin remove rovshan.daily-journal
```

Uninstalling the plugin does not remove `~/Documents/Journal`.

## Attribution

Based on the MIT-licensed `omarchy.clock` plugin from [Omarchy](https://github.com/omacom/omarchy).
