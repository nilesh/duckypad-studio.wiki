# E7 Edit keys and profiles

**Release:** 0.2.0-beta.1  
**Branch:** `epic/E7-app`

## User context

**Who:** Nilesh, editing keys and profiles daily.

**Why:** The app replaces the official configurator.

## Steps

1. Open the app; the device drawing shows the current profile.
2. Click a key; edit name, colour, options and script.
3. Switch or manage profiles from the switcher.
4. Save; review the plan and watch progress.
5. Restore an older backup if needed.

## Touchpoints

- Title bar
- Device drawing and OLED preview
- Key editor
- Save sheet
- Backups screen
- Help

## Data flow

```mermaid
flowchart LR
  ui[GPUI views] --> ws[Workspace model] --> model[dp-model]
  ws --> device[dp-device] --> pad[(duckyPad)]
  ws --> sync[dp-sync]
```

## Stories

| Story | Title | Status |
| --- | --- | --- |
| [DPS-080](https://github.com/nilesh/duckypad-studio/issues/50) | App shell: window, Workspace model, background tasks, title bar | Ready |
| [DPS-081](https://github.com/nilesh/duckypad-studio/issues/51) | Device panel and connection status | Ready |
| [DPS-082](https://github.com/nilesh/duckypad-studio/issues/52) | Device drawing with XDA keycaps and OLED preview | Ready |
| [DPS-083](https://github.com/nilesh/duckypad-studio/issues/53) | Key editor: name, colour, options | Ready |
| [DPS-084](https://github.com/nilesh/duckypad-studio/issues/54) | Script editor with highlighting, diagnostics and size counter | Ready |
| [DPS-085](https://github.com/nilesh/duckypad-studio/issues/55) | Profile switcher and menu | Ready |
| [DPS-086](https://github.com/nilesh/duckypad-studio/issues/56) | Profile settings panel | Ready |
| [DPS-087](https://github.com/nilesh/duckypad-studio/issues/57) | Save sheet with plan, progress and recovery | Ready |
| [DPS-088](https://github.com/nilesh/duckypad-studio/issues/58) | Backups screen: list, compare, restore | Ready |
| [DPS-089](https://github.com/nilesh/duckypad-studio/issues/59) | Device settings and keymaps | Ready |
| [DPS-090](https://github.com/nilesh/duckypad-studio/issues/60) | Permissions onboarding | Ready |
| [DPS-091](https://github.com/nilesh/duckypad-studio/issues/61) | Help screen with app topics | Ready |
| [DPS-093](https://github.com/nilesh/duckypad-studio/issues/63) | Key settings grouped by scope, with colour menus | Ready |
| [DPS-094](https://github.com/nilesh/duckypad-studio/issues/64) | Script editor window | Ready |
| [DPS-092](https://github.com/nilesh/duckypad-studio/issues/62) | Undo and revert all edits | Ready |

Issue numbers are added when the issues are created (`planning/publish.sh`).
