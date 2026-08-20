# tmux keybindings reference

Prefix key: `Ctrl+b` (tmux default, never remapped in `tmux.conf`).
Source config: `~/.config/tmux/tmux.conf` (+ plugins in `~/.config/tmux/plugins/`).

## No-prefix (root table)

These fire immediately, without pressing the prefix first.

| Key | Action |
|---|---|
| `Alt+H` | Previous window |
| `Alt+L` | Next window |
| `Ctrl+x` | Kill session (asks `y/n` confirm) |
| `Ctrl+Tab` / `Ctrl+Shift+Tab` | Passed through to the app (e.g. terminal tab switching in a nested app) |
| Mouse click / drag / wheel | Standard mouse support (`mouse on`) - select pane, resize border, scroll |

## Sessions

| Key | Action |
|---|---|
| `prefix o` | Open **tmux-sessionx** fuzzy session switcher/manager (create, rename, kill, preview sessions) |
| `prefix d` | Detach client |
| `prefix $` | Rename session |
| `prefix D` | Choose client |
| `prefix (` / `)` | Switch to previous/next client |
| `prefix L` | Switch to last client |
| `prefix s` | Session/window tree chooser |

## Windows (tabs)

| Key | Action |
|---|---|
| `prefix c` | New window, **in current pane's working directory** |
| `prefix r` | Rename window (prompts `Rename window:`) |
| `prefix ,` | Rename window (tmux default prompt) |
| `prefix &` | Kill window (confirm) |
| `prefix n` / `p` | Next / previous window |
| `Alt+n` / `Alt+p` (as `prefix M-n` / `M-p`) | Next/previous window including ones with activity alerts |
| `prefix 0`-`9` | Jump to window by index (windows are 1-indexed, see below) |
| `prefix b` | Last (previously used) window - added by **tmux-sensible** |
| `Ctrl+p` / `Ctrl+n` (with prefix) | Previous/next window - **tmux-sensible** |
| `prefix w` | Window tree chooser |
| `prefix .` | Move window to another index |
| `prefix f` | Find window by name |
| `prefix M-o` | Rotate windows |

## Panes

| Key | Action |
|---|---|
| `prefix "` | Split pane **vertically** (top/bottom), in current directory |
| `prefix %` | Split pane **horizontally** (left/right), in current directory |
| `prefix \` | Split pane horizontally (left/right), in current directory - extra binding, same as `%` |
| `prefix /` | Split pane vertically (top/bottom), in current directory - extra binding, same as `"` |
| `prefix h` | Move to pane on the **left** (vim-style) |
| `prefix j` | Move to pane **below** (vim-style) |
| `prefix k` | Move to pane **above**, then **auto-zoom** it (vim-style + zoom) |
| `prefix l` | Move to pane on the **right** (vim-style) |
| `Ctrl+Arrow` (with prefix, repeatable) | Move focus by direction (tmux default arrow-key pane nav) |
| `Shift+Arrow` (with prefix, repeatable) | Scroll pane content up/down/left/right |
| `Alt+Arrow` (with prefix, repeatable) | Resize pane by 5 cells in that direction |
| `prefix z` | Toggle zoom on current pane |
| `prefix x` | Kill pane **without** confirmation prompt |
| `prefix !` | Break pane out into its own window |
| `prefix {` / `}` | Swap pane with previous/next |
| `prefix ;` | Move to last active pane |
| `prefix m` | Mark pane |
| `prefix M` | Clear pane marking (unmark all) |
| `prefix Space` | Cycle through pane layouts |
| `prefix Alt+1..7` | Jump directly to a specific layout (even-h, even-v, main-h, main-v, tiled, etc.) |
| `prefix E` | Spread current layout evenly |

## Copy mode (vi-style)

`set-window-option -g mode-keys vi` is set, so copy mode uses vim-like motions.

| Key | Action |
|---|---|
| `prefix [` | Enter copy mode |
| `prefix PageUp` | Enter copy mode and scroll up a page immediately |
| `prefix ]` | Paste most recent buffer |
| **Inside copy mode** | |
| `h` `j` `k` `l` | Move left/down/up/right |
| `w` `b` `e` | Move forward/back/end of word |
| `0` / `$` | Start / end of line |
| `g` / `G` | Top / bottom of scrollback |
| `H` / `M` / `L` | Top / middle / bottom of visible screen |
| `Ctrl+u` / `Ctrl+d` | Half-page up / down |
| `Ctrl+b` / `Ctrl+f` | Full page up / down |
| `v` | Begin selection (character-wise) |
| `V` | Begin selection (line-wise) |
| `Ctrl+v` | Toggle rectangle (block) selection |
| `y` | Copy selection to system clipboard (via **tmux-yank**, uses `xsel`) and exit copy mode |
| `Y` | Copy pane's current working directory path - **tmux-yank** |
| `Enter` | Copy selection and exit copy mode |
| `/` / `?` | Search forward / backward |
| `n` / `N` | Repeat search forward / backward (same/reverse direction) |
| `q` / `Escape` | Quit copy mode |

### tmux-yank extras (outside copy mode)

| Key | Action |
|---|---|
| `prefix y` | Copy the current command line's text |
| `prefix Y` | Copy current pane's working directory |

## Plugin management (TPM)

| Key | Action |
|---|---|
| `prefix I` | Install new plugins listed in `tmux.conf` |
| `prefix U` | Update installed plugins |
| `prefix Alt+u` | Remove/clean plugins no longer in `tmux.conf` |

## Misc

| Key | Action |
|---|---|
| `prefix R` | Reload `tmux.conf` and show a confirmation message (custom - added specifically for this config) |
| `prefix :` | Command prompt |
| `prefix ?` | List all keybindings |
| `prefix ~` | Show messages log |
| `prefix t` | Show clock |
| `prefix C` | Enter customize-mode (tmux's built-in settings UI) |
| `prefix C-z` | Suspend client |
| `prefix i` | Display pane/window info |
| `prefix q` | Briefly display pane numbers |
| `prefix #` | List paste buffers |
| `prefix =` | Choose a paste buffer to paste |
| `prefix -` | Delete most recent paste buffer |

## Notable customizations vs. tmux stock defaults

- **Windows/panes start at index 1**, not 0 (`base-index`, `pane-base-index`).
- **`prefix h/j/k/l`** added on top of tmux's default arrow-key pane navigation, vim-style. `k` additionally auto-zooms the pane it lands on.
- **`prefix c`, `"`, `%`, `\`, `/`** all preserve the current pane's working directory (`-c "#{pane_current_path}"`), unlike vanilla tmux which opens new panes/windows in the original launch directory.
- **`prefix x`** kills the pane immediately, skipping tmux's default `kill-pane 1? (y/n)` confirmation.
- **`prefix r`** is repurposed for a custom "Rename window:" prompt (in addition to the default `,` binding, which still works).
- **Mouse mode is on** (`mouse on`) - click to select/resize panes, click status bar to switch windows, scroll wheel scrolls pane history.
- **Status bar pinned to the top** of the terminal (`status-position top`), not the bottom.
- **Activity monitoring is on** (`monitor-activity on`) - background windows with activity are flagged.
- **`Ctrl+x`** (no prefix needed) kills the whole session with a confirm prompt - a fast "nuke this session" shortcut.
- **`Ctrl+Tab` / `Ctrl+Shift+Tab`** are passed straight through to whatever app is running in the pane (e.g. a terminal multiplexer or editor inside tmux that wants those keys itself).
- Theme is **monokai-pro** (`@monokai-pro-filter 'pro'`), status line styled by that plugin.
