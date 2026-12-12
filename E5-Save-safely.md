# E5 Save safely

**Release:** 0.3.0-beta.1  
**Branch:** `epic/E5-dp-sync`

## User context

**Who:** Nilesh, saving changes to the duckyPad.

**Why:** Saves touch the real card; they must be backed up, minimal, recoverable and verified.

## Steps

1. Dump the card (MD5 cache from recent backups).
2. Take a full timestamped backup.
3. Diff the edited card into a file plan.
4. Journal and apply the plan with BUSY backoff.
5. Reset, reconnect by serial, re-dump and verify.
6. If interrupted, resume or restore on next connect.

## Touchpoints

- Save sheet with the plan and progress
- Recovery prompt after an unplug
- Backups screen

## Data flow

```mermaid
flowchart LR
  dev[(Device)] -->|dump| snap[Snapshot]
  snap --> bk[(Backup store)]
  draft[Edited card] --> plan[Diff plan]
  snap --> plan
  plan --> jr[(Journal)] --> apply[Apply] --> dev
  apply --> verify[Reset + re-dump + compare]
```

## Stories

| Story | Title | Status |
| --- | --- | --- |
| [DPS-060](https://github.com/nilesh/duckypad-studio/issues/38) | Dump the card with MD5 skip | Ready |
| [DPS-061](https://github.com/nilesh/duckypad-studio/issues/39) | Fetch the root files the dump skips | Ready |
| [DPS-062](https://github.com/nilesh/duckypad-studio/issues/40) | Timestamped backup store | Ready |
| [DPS-063](https://github.com/nilesh/duckypad-studio/issues/41) | Diff a draft card into a file plan | Ready |
| [DPS-064](https://github.com/nilesh/duckypad-studio/issues/42) | Journal and apply the plan | Ready |
| [DPS-065](https://github.com/nilesh/duckypad-studio/issues/43) | Reset, re-dump and verify | Ready |
| [DPS-066](https://github.com/nilesh/duckypad-studio/issues/44) | Resume or restore after an interrupted save | Ready |

Issue numbers are added when the issues are created (`planning/publish.sh`).
