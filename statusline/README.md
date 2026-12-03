# Statusline

A two-row statusline command for Claude Code.

```
⁖ Opus 5 ❯ ⛁ my-project ⎇  feat/add-login-page
C 34% ▦1M · W 09%▿02 ↺6d 05:16 · S 08%▿10 ↺04:06
```

This is the default look, drawn with characters every monospace font has.
`CLAUDE_CODE_STATUS_BAR_NERD_FONT` swaps the effort, disk, worktree and pace
glyphs for Nerd Font icons.

- Row 1: effort, model, xistack version (inside an xistack workspace only),
  disk usage icon, folder and git branch, marked as a worktree when it is one.
- Row 2: context usage and window size; the weekly and 5-hour rate limits, each
  with its pace (usage minus elapsed time) and reset countdown.

Every part is colored by severity, and the pace glyphs carry direction and
severity on their own, so the row still reads without color. When the terminal
is too narrow, the least useful parts are dropped first. The script's comments
explain each threshold.

## Requirements

- `bash` (3.2 or newer), `jq` and `git`.
- A Claude subscription for the rate-limit groups. Without one they are left
  out.

## Install

```json
{
  "statusLine": {
    "type": "command",
    "command": "bash /path/to/claude-kit/statusline/statusline-command.sh",
    "refreshInterval": 5
  }
}
```

`refreshInterval` keeps the reset countdowns current between events.

## Switches

Set these in your shell profile, or in the `env` block of
`~/.claude/settings.json` to reach the desktop app too. Switches take `yes`/`1`
or `no`/`0`; unset means off.

| Variable | Effect |
| --- | --- |
| `CLAUDE_CODE_STATUS_BAR_NERD_FONT` | Nerd Font icons for effort, disk, worktree and pace. Off: glyphs every monospace font has |
| `CLAUDE_CODE_STATUS_BAR_CHINESE` | [Chinese mode](#chinese-mode) for the branch and worktree markers, the Session Heating icon and the row-2 labels |
| `CLAUDE_CODE_STATUS_BAR_MODEL_ABBR` | Shorten the model family to its initial: `Opus 5.5` becomes `O5.5` |
| `CLAUDE_CODE_SESSION_HEATING_SHOW_IN_STATUSLINE` | Show [Session Heating](../mods/session-heating)'s state after the model |
| `CLAUDE_CODE_SESSION_HEATING_NERD_FONT` | Nerd Font icons for that state (also needs `CLAUDE_CODE_STATUS_BAR_NERD_FONT`) |

## Disk usage icon

The icon before the folder shows how full the system disk is. Usage is
`(size − available) / size` from `df -Pk /`, rounded down.

On macOS every APFS volume of the boot disk (Data, `/nix`, VM and the rest)
shares one container, and `df` reports that container's size and free space for
each of them. So the number covers everything that fills the disk: Docker,
Colima, Homebrew, Nix, caches. Purgeable space is not counted as free, so the
reading is a few points higher than Finder's or iStat Menus'. That is on
purpose: macOS frees purgeable space only under pressure.

| Usage | Unicode | Nerd Font | Color |
| --- | --- | --- | --- |
| below `WARN` | `⛁` | `md-harddisk` | green (256-color 71) |
| `WARN` to below `CRIT` | `⛁` | `md-harddisk` | orange (256-color 208) |
| `CRIT` to below `FULL` | `⛁` | `md-harddisk` | red (256-color 167) |
| `FULL` and above | `⛃` | `md-harddisk_remove` | red (256-color 167) |

Each threshold is the percentage where its band starts. Set them like the
switches above; a value that is not a whole number falls back to the default.

| Variable | Default |
| --- | --- |
| `CLAUDE_CODE_STATUS_BAR_DISK_WARN` | `80` |
| `CLAUDE_CODE_STATUS_BAR_DISK_CRIT` | `90` |
| `CLAUDE_CODE_STATUS_BAR_DISK_FULL` | `98` |

The icon goes with the folder: on a narrow terminal both are dropped together.

## Branch and worktree marker

The marker before the branch name shows whether the session runs in a linked
git worktree:

| Checkout | Unicode | Nerd Font | Chinese mode | Color |
| --- | --- | --- | --- | --- |
| Main checkout | `⎇` | `⎇` | `⽀` | grey (256-color 242) |
| Linked worktree | `⑂` | `md-tree_outline` | `木` | green (256-color 71) |

The name after it is always the branch. A linked worktree is found by its
`.git` file, which points into `.git/worktrees/`; a submodule's `.git` file
points into `.git/modules/` and keeps the main-checkout marker.

## Chinese mode

`CLAUDE_CODE_STATUS_BAR_CHINESE` swaps these for Chinese characters:

| Part | Default | Chinese mode |
| --- | --- | --- |
| Branch marker | `⎇` | `⽀` (branch) |
| Worktree marker | `⑂` / `md-tree_outline` | `木` (tree) |
| Session Heating: hot, cold, off | `♨` `❆` `◌` | `烫` `凉` `关` |
| Row 2 labels: context, weekly, 5-hour | `C` `W` `S` | `文` `周` `期` |

```
∶ O5.5 烫 ❯ ⛁ my-project 木 feat/add-login-page
文 34% ▦1M · 周 09%▿02 ↺6d 05:16 · 期 08%▿10 ↺04:06
```

Where Chinese mode has a character, it wins over both Nerd Font switches. The
effort, disk and pace icons have none and keep following
`CLAUDE_CODE_STATUS_BAR_NERD_FONT`. The characters are two columns wide, and the
width counts include that. Most monospace fonts have no CJK glyphs, so the
terminal draws them from a fallback font.

## Session Heating icon

With `CLAUDE_CODE_SESSION_HEATING_SHOW_IN_STATUSLINE` on, the script reads
`~/.claude/session-heating/<session-id>.json`, which the Session Heating mod
writes, and shows its state after the model:

| State | Unicode | Nerd Font | Color |
| --- | --- | --- | --- |
| Hot: the cache is warm, heating or not | `♨` | `md-radiator` | red (256-color 167) |
| Cold: heating stopped and the cache lapsed | `❆` | `md-snowflake` | sky (256-color 45) |
| Off: turned off for the session | `◌` | `md-radiator_off` | grey (256-color 242) |

Without the mod, no state file exists and no icon is shown.

## xistack version

Inside an [xistack](https://github.com/frameleap/xistack) workspace, row 1
shows the xistack version in use between the model and the folder:

```
⁖ Opus 5 ❯ Ξ 0.8.2 ❯ ⛁ my-workspace ⎇  main
```

There is no switch. xistack's hooks write the version the session runs from to
`~/.claude/xistack/sessions/<session-id>` on session start and on every
prompt: one line, `<version> <epoch seconds>`, or `dev <epoch seconds>` when
xistack is loaded through `--plugin-dir`. The script reads that file, so it
shows the version loaded in this session, not the one installed last. Sessions
without xistack have no file and show nothing.

`/reload-plugins` runs no hook, so after an update and a reload the file still
names the old version until the next prompt. For that case the script compares
the file with `~/.claude/plugins/installed_plugins.json`. When they differ and
the transcript has a `/reload-plugins` after the file was written, the
installed version is shown, because a reload loads the installed copy.

On a narrow terminal the segment is dropped before the folder.
