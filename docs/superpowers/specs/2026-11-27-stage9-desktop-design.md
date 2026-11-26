# Stage 9: a desktop of its own, tmux keys, motion

## Why

labdeck is opened on an iPad or a phone to work on a server. The user wants it to feel like
being connected to a Mac: the tools (terminal, conversations, files, papers, tex-mcp, html-mcp,
Sunlight) are applications on one desktop, tmux answers to its own keys as in a native terminal,
and what moves on screen tells where it came from. The rule behind every choice is continuity
of experience.

## Design rules

1. Everything returns to where it came from. What is opened grows out of the item that was
   touched and goes back into it; going back restores the scroll position and the selection.
2. The state is the server's, a device is a window onto it. The pane last looked at, the page of
   a paper and the windows that are open are kept per account, so another device continues there.
3. Keyboard and finger do the same things. What has a shortcut has a button, and the button
   shows the shortcut.
4. A tool keeps its own shape. tmux's layout is tmux's, its keys are the user's own bindings,
   and "Mac 그대로" uses the system's fonts and colours.
5. Motion explains, and only that: 200 to 350 ms, spring curves, interruptible, off when the
   device asks for reduced motion. Terminal text and ink never animate.

## Part A: tmux keys (this stage's first deliverable)

- The prefix keys are read from tmux (`prefix`, `prefix2`). Pressing one on the terminal arms
  labdeck instead of reaching the pane; a small "tmux" mark shows it. The next key is looked up
  in tmux's `prefix` table (the user's bindings, read when the key is pressed) and Escape disarms.
- A "tmux" button in the key row arms the same way, for keyboards without Ctrl.
- What the binding does decides what happens:

  | Bound command | labdeck |
  |---|---|
  | `display-panes` | a number on every tile for three seconds; a digit or a tap picks the pane |
  | `detach-client`, `choose-tree`, `choose-window`, `choose-session` | the session list |
  | `confirm-before … command` | a dialog, then the command |
  | `command-prompt`, `copy-mode`, `display-menu`, `display-popup`, `clock-mode`, `choose-buffer`, `choose-client`, `customize-mode`, `list-keys`, `show-messages`, `suspend-client`, `lock-*` | a notice that labdeck has no such screen, naming the command |
  | anything else | run as tmux would, on the pane the keys go to |

- Running: the pane is made the current one (`select-window`, `select-pane`) and the bound
  command is given to a control client attached to its session for that moment, so the command
  has the client and target it expects. tmux options are never changed.
- A binding made with `-r` keeps labdeck armed for 600 ms after it ran, so arrows repeat.
- After a command the tiles follow tmux's own active pane.
- Non-goals here: copy mode, the command prompt, menus. Dragging the line between two tiles to
  resize is the next step after the keys.

API:

- `GET /api/tmux/prefix` → `{keys: ["C-b", …]}`
- `POST /api/panes/{pane}/prefix` `{key, confirmed?}` →
  `{did: "ran" | "panes" | "leave" | "confirm" | "unsupported" | "unbound", command, repeat}`
- `POST /api/panes/{pane}/select` → 204

## Part B: the desktop

On a wide screen (iPad, desktop browser):

- A menu bar on top: the name of the application in front and its menus (the actions its screen
  has today), and on the right what is true everywhere: sessions waiting for an answer, jobs
  that ended, AI usage, the clock, the server's name.
- A Dock at the bottom with labdeck's applications and the tools described in `tools/*.toml`;
  a dot under the ones that have a window. A tool that is not running is started from here
  where its description says how.
- Windows: every application opens in a window with a title bar (close, minimise, full screen)
  that can be moved, resized, put side by side by dragging to an edge, and brought to front.
  Several windows of one application are allowed (two terminals, two papers).
- All windows at once (as Mission Control does) and a search over sessions, files, papers, tools
  and commands (as Spotlight does), each with a key and a gesture.
- The windows that are open, their places and what each shows are kept on the server per account.

On a phone there is one window at a time, full screen, with the Dock as the home screen: the
same applications and state, without overlapping windows.

It is drawn with labdeck's own icons and artwork. Apple's logo, icons and wallpapers are not
used; the menu bar, Dock and window idiom is.

Today's routes stay valid: a link to a session, a file or a paper opens the desktop with that
window in front.

## Part C: motion

One module holds the durations and curves. Transitions: a window opening from and closing into
its Dock icon or list row, tiles sliding when tmux splits or closes a pane, the pane numbers,
sheets and the search field, all-windows view. Built on the View Transitions API where the
browser has it and on plain CSS transitions otherwise; nothing depends on a library.

## Order

A (tmux keys), then C's module together with B's window frame, then the rest of B.

## Constraints

- As before: tests use a private tmux socket and never the user's server or options; nothing
  typed, no command line and no path is logged.
- A prefix command comes from tmux's own key table, never from the browser's request.
