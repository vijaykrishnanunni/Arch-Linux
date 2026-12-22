# Vim Cheat Sheet

## Basic Vim Commands

Press `Esc` to enter Normal mode before executing commands.

| Operation                  | Vim command     |
| -------------------------- | --------------- |
| Save                       | `:w` + Enter    |
| Save and exit              | `:wq` + Enter   |
| Exit                       | `:q` + Enter    |
| Exit without saving        | `:q!` + Enter   |
| Undo                       | `u`             |
| Redo                       | `Ctrl + r`      |
| Start typing (Insert mode) | `i`             |
| Return to Normal mode      | `Esc`           |
| Delete entire line         | `dd`            |
| Copy entire line           | `yy`            |
| Paste                      | `p`             |
| Select text                | `v`             |
| Select entire lines        | `V`             |
| Search                     | `/word` + Enter |
| Go to first line           | `gg`            |
| Go to last line            | `G`             |

## Typical Workflow

1. Press `i` to enter Insert mode.
2. Write or edit your code.
3. Press `Esc` to return to Normal mode.
4. Type `:w` and press Enter to save.
5. Press `u` to undo a change.
6. Press `Ctrl + r` to redo a change.
7. Type `:wq` and press Enter to save and exit.
