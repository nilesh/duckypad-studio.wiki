# E4 Scripts to bytecode

**Release:** 0.2.0-beta.1  
**Branch:** `epic/E4-dp-script`

## User context

**Who:** Nilesh, writing duckyScript in the app.

**Why:** The firmware runs bytecode compiled on the Mac; it must match the official compiler byte for byte.

## Steps

1. Type a script; errors appear with line numbers.
2. Save; each changed key is compiled.
3. Bytecode is checked against the 2020 size and variable limits.

## Touchpoints

- Diagnostics in the editor
- Size counter
- Lints for fast typing and secrets

## Data flow

```mermaid
flowchart LR
  src[key.txt] --> pre[Preprocessor] --> rw[Line rewriter] --> parse[Parser, Python precedence]
  parse --> scope[Scoping] --> opt[Optimiser] --> gen[Codegen] --> dsb[key.dsb]
  ref[(Reference Python compiler)] -.differential tests.-> dsb
```

## Stories

| Story | Title | Status |
| --- | --- | --- |
| [DPS-040](https://github.com/nilesh/duckypad-studio/issues/27) | Generate the opcode table from dsvm_common.py and check it in CI | Ready |
| [DPS-041](https://github.com/nilesh/duckypad-studio/issues/28) | Preprocessor | Ready |
| [DPS-042](https://github.com/nilesh/duckypad-studio/issues/29) | Line rewriter and statement parser | Ready |
| [DPS-043](https://github.com/nilesh/duckypad-studio/issues/30) | Expression parser with Python precedence | Ready |
| [DPS-044](https://github.com/nilesh/duckypad-studio/issues/31) | Scoping: globals, locals, reserved variables | Ready |
| [DPS-045](https://github.com/nilesh/duckypad-studio/issues/32) | Optimiser: constant folding and dead-function removal | Ready |
| [DPS-046](https://github.com/nilesh/duckypad-studio/issues/33) | Code generator | Ready |
| [DPS-047](https://github.com/nilesh/duckypad-studio/issues/34) | Diagnostics with line and column | Ready |
| [DPS-048](https://github.com/nilesh/duckypad-studio/issues/35) | Bundle a pinned standard library | Ready |
| [DPS-049](https://github.com/nilesh/duckypad-studio/issues/36) | Differential test harness with generated expressions | Ready |
| [DPS-050](https://github.com/nilesh/duckypad-studio/issues/37) | Lints: typing too fast, secrets in STRING lines | Ready |

Issue numbers are added when the issues are created (`planning/publish.sh`).
