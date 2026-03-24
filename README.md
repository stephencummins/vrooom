# vrooom!

A Claude Code tune-up command that audits your setup and trims the fat.

Claude Code accumulates cruft over time — stale MCP servers, redundant permissions, unused plugins, bloated memory files. Each one eats into your context window and slows you down.

`/vrooom` runs a full inspection and gives you a before/after report showing exactly what changed.

## What it checks

| Area | What it finds |
|------|--------------|
| **MCP Servers** | Failed connections, duplicate servers, servers needing auth |
| **Plugins** | Installed but unused, heavy context injectors, locally disabled |
| **Permissions** | Redundant rules covered by wildcards, stale rules for removed MCPs, one-off commands |
| **Memory** | Stale entries, completed tasks, duplicated info |
| **CLAUDE.md** | Size check, duplication with memory |
| **Commands** | Size inventory |
| **Hooks** | Configuration check |

## Sample output

```
============================================
  VROOOM! Claude Code Tune-Up Report
============================================

UNDER THE HOOD
--------------
  MCP Servers:    14 connected / 16 total  (2 failing)
  Plugins:        8 active / 10 installed
  Plugin Storage: 18 MB
  Permissions:    141 rules (44 redundant)
  Memory:         155 lines / 13 KB (4 files)
  CLAUDE.md:      180 lines / 7 KB
  Commands:       13 commands / 40 KB
  Hooks:          1 configured

ISSUES FOUND
-------------
  [!!] Failed MCP: github-plugin — not connecting
       Also have working "github" via different server — duplicate
  [!!] 44 one-off permission rules covered by existing wildcards
  [--] 15 stale permissions for removed MCP (playwright)
  [--] 5 stale memory sections (completed tasks)
  [ok] Hooks look clean
  [ok] Commands are reasonable size
```

```
============================================
  VROOOM! Before & After
============================================

                        BEFORE    AFTER     SAVED
                        ------    -----     -----
  MCP Servers:          16        9         7 removed
  Active Plugins:       8         2         6 disabled
  Permission Rules:     141       97        44 cleaned
  Memory (MEMORY.md):   155 ln    55 ln     100 lines trimmed

  Your Claude Code is now leaner and meaner.
  Vrooom!
```

## Install

```bash
# Copy the command file
cp vrooom.md ~/.claude/commands/

# That's it. Now run it:
# /vrooom
```

Or one-liner:

```bash
curl -sL https://raw.githubusercontent.com/stephencummins/vrooom/main/vrooom.md -o ~/.claude/commands/vrooom.md
```

## How it works

`vrooom.md` is a [custom slash command](https://docs.anthropic.com/en/docs/claude-code/tutorials/custom-slash-commands) — a prompt file that tells Claude what to audit and how to report findings.

- **Phase 1 (Scan):** Read-only audit of your entire Claude Code config
- **Phase 2 (Fix):** Apply approved changes with a before/after comparison

It never auto-fixes anything. You approve every change.

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI

## License

MIT
