# Stage 8: Sunlight inside the papers screen, with handwriting

## Why

The user wants the "논문" tab to be Sunlight with handwriting added. Until now Sunlight had to be
started by hand in a tmux window, a paper had to be sent to it each time, and nothing could be
written on its pages.

## Goals

- labdeck starts Sunlight when the papers screen opens and none is running.
- A paper that was handed to Sunlight is remembered, and from then on opens there directly.
- The handwriting of labdeck's reader is drawn over Sunlight's pages, with the same palette, and
  saved to the same notes file beside the PDF. What is written in one shows in the other.
- Sunlight's source is not changed. What labdeck needs to know about its page is data in the
  tool description, so an upstream change is an edit of a TOML file.

## Non-goals

- No stopping of Sunlight from the app, no updating it, no settings of its own.
- Handwriting only when the tool is reached through the relay (`labdeck.localhost`). At the
  tool's own port its page is its own.

## Approaches

1. A script added to the tool's page by the relay (chosen). The relay already passes every
   request of the tool; it adds one `<script>` to HTML answers of a tool whose description has
   `[ink]`, and answers `/__labdeck/…` itself: the script, its settings and the notes. The script
   is the reader's own handwriting module, built as a second entry of the web app.
2. A transparent layer of labdeck over the frame. The frame's scroll position and page boxes
   cannot be read from outside, so the ink could not follow the pages.
3. Changing Sunlight. Every new Sunlight version would need the change again.

## Tool description

```toml
[send]
check = "/api/papers/{id}"     # optional: GET that tells whether the tool still has the item

[start]                        # optional: how labdeck starts the tool
command = "~/.local/share/labdeck/tools/sunlight/sunlight"
env = { SUNLIGHT_NO_BROWSER = "1" }

[ink]                          # optional: where handwriting goes on the tool's page
pages = "#pages .page"         # one element per page, positioned, as large as the page
number = "page"                # data attribute with the page's index
first = 0                      # the index of page one
kind = "kind"                  # optional data attribute telling variants of a page apart
plain = "original"             # the variant that is the PDF itself
paper = "^#/paper/(\\w+)"      # over location.hash: which item is shown
```

## Server

- `GET /api/papers` gains `can_start` (a reader tool with `[start]` whose command exists, and no
  reader running) and, per paper, `reader_id` when it was handed to the reader.
- `POST /api/papers/reader/start` starts the tool in a session of its own, with no terminal and
  no output kept. 404 `no_reader` when there is nothing to start; a running reader is left alone.
- `POST /api/papers/send` first asks `check` for a remembered paper and, when the tool still has
  it, answers without sending. A paper that is sent is remembered (`sent` table: tool, id, path).
- Under a relay name of a tool with `[ink]`:
  - `GET /__labdeck/ink.js` and `/__labdeck/assets/*` are files of the web app.
  - `GET /__labdeck/ink.json` is the `[ink]` table.
  - `GET|PUT /__labdeck/notes?paper=<id>` are the notes of that item, in the shape and with the
    revision rule of `/api/papers/notes`. A remembered item's notes are the file beside its PDF;
    any other item's are `notes/<tool>-<id>.notes.json` in labdeck's state folder. `id` is
    letters, digits, `-` and `_`, at most 64.
  - An HTML answer to a GET gets `<script type="module" src="/__labdeck/ink.js"></script>` before
    `</head>`. Answers over 4 MiB or compressed ones pass unchanged; the tool is asked not to
    compress.

## Page keys

A page of the PDF itself is keyed by its number (`"3"`), as in the reader. Another variant of a
page (Sunlight's translated page) is keyed `t3`: it is a different sheet of paper.

## Web

- The papers screen starts the reader when it can and asks again each second, for at most 20, until it runs.
- A row of a remembered paper carries "Sunlight" and opens there when the reader runs; otherwise,
  and for every other paper, it opens labdeck's reader. The reader's "Sunlight로 열기" asks only
  the first time.
- The script: one notebook per shown item, a layer per page element as it appears (pages are
  rebuilt on zoom), the palette floating at the bottom of the tool's page.

## Constraints

Tests start a made-up command, never the real Sunlight, and use stand-in servers. Logs carry no
paper ids or paths.
