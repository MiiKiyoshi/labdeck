# Stage 5: tool descriptions, paper library, handwriting

## Why

Three programs the app shows are developed elsewhere and change often: tex-mcp-web, html-mcp-web
and Sunlight. What labdeck knows about each (its process names, where it tells about itself, the
address to open) is compiled into `server/src/reviews.rs`, so an upstream rename means a new
labdeck build. This stage moves that knowledge into one small file per tool.

The user also wants to read papers on the iPad: a library of the PDFs in `~/papers`, questions
answered by the server's Claude Code through Sunlight, and Apple Pencil notes that never change
the PDF.

## Goals

- A tool is described by a TOML file. Three descriptions ship inside the binary; a file of the
  same name in `~/.config/labdeck/tools/` replaces the built-in one, and any other file there
  adds a tool. A file that does not parse is skipped and named in the log by file name only.
- Sunlight built for Linux from its source folder with one script, installed beside its data so
  a new source folder replaces the program and keeps `data/`.
- "논문" screen: the PDFs under the papers folder, newest first, each opening in a reader.
- The reader draws the PDF and lets a Pencil (or mouse, or a finger when asked) write on it.
  Notes are saved in `<name>.notes.json` beside `<name>.pdf`. The PDF is never written.
- A paper can be handed to a running Sunlight, which then opens on that paper inside the app.

## Non-goals

- labdeck does not start, stop, relay or sign in to Sunlight or the review servers.
- No writing of notes into the PDF, no export of an annotated PDF, no text notes, no search.
- No deleting, renaming or moving papers (the file browser has none either).
- No reimplementation of translation, summary or chat: those are Sunlight's.

## Anti-goals

- An upstream change in one tool must not break the list for the others or make a running tool
  disappear: a tool that answers nothing is still a row with its port, and still opens.
- Notes must not be lost silently when two devices have the same paper open.

## Approaches

1. Tool knowledge as data (chosen). Descriptions say which processes are the tool, one request
   that lists its items, an optional request counting open comments per item, the address to open
   and, for a reader, where a PDF is sent. Field names are dotted paths into the tool's JSON.
   Covers the two review servers and Sunlight with one reader in `reviews.rs`. A change of shape
   that paths cannot express still needs a labdeck change.
2. One Rust adapter per tool behind a trait. Any shape can be handled, but every upstream change
   is a rebuild, which is the cost this stage is meant to remove.
3. Executable plug-ins (a script per tool that prints the summary). Most flexible, and the most to
   install, secure and test for three tools.

For questions about a paper: Sunlight, framed like the review servers (chosen, the user asked for
it; its source builds and runs on this server), against writing a second chat in labdeck.

For notes: strokes as JSON beside the PDF (chosen by the user) against annotations inside the PDF.

## Tool descriptions

```toml
name = "html-mcp"                  # also the built-in file's name
title = "html-mcp"                 # shown when the tool tells nothing about itself
kind = "pages"                     # paper | pages | reader, or any word (shown as is)
commands = ["html-mcp", "html-mcp-web"]   # process names (`comm`)
open = "/?artifact={id}"           # address in the frame; {id} is the item's id, escaped

[list]                             # optional: one GET that tells the items
path = "/state"
each = "artifacts"                 # absent: the answer is one item; an object: its keys are ids;
                                   # an array: `id` names the field holding the id
id = "id"
name = "main_file"                 # paths inside one item
layout = "layout"
open_count = "comments.open"
busy = "compiling"
folder = "project_dir"             # path inside the whole answer
config = "config_path"            # optional: the tool's config file; the server is left out when it is gone
keep = 300                         # seconds the items are remembered; 0 asks every time

[count]                            # optional: one GET per item counting open comments
path = "/artifacts/{id}/comments?status=open"
array = "comments"                 # the count is this array's length

[send]                             # optional: the tool takes a PDF (multipart POST)
path = "/api/papers"
field = "file"
id = "id"                          # path of the new item's id in the answer
open = "/#/paper/{id}"
```

Built in: `tex-mcp` (kind paper, `/paper`, no `each`), `html-mcp` (as above), `sunlight` (kind
reader, commands `sunlight`, no `[list]`, `[send]` as above). Behaviour of the two review servers
stays what stage 4 specified, including the five-minute memory of `/state`.

`GET /api/reviews` keeps its shape and gains `tool` and `title`; an item's `artifact` becomes `id`
and each item gains `path`, the address to open. A server with no items opens at `/`. The frame
route takes `path` (must start with `/`) in place of `artifact`.

## Papers

- Folder: `LABDECK_PAPERS`, else `~/papers`. Walked to depth 4, hidden names skipped, at most
  2000 PDFs, symlinks not followed.
- `GET /api/papers` → `{folder, papers: [{path, name, folder, size, modified, notes}], reader}`
  where `path` is absolute, `folder` is relative to the papers folder, `notes` says whether a
  notes file exists, and `reader` is the port of a running tool with `[send]`, or null.
- The PDF itself is read through the existing `/api/files/content`.
- `GET /api/papers/notes?path=` → the notes file, or `{"version":1,"rev":0,"pages":{}}`.
- `PUT /api/papers/notes?path=` with `{version, rev, pages}`: `rev` must equal the stored one,
  else 409 `stale`; stored with `rev + 1`, written to a temporary file and renamed. Body limit
  16 MiB. Answers `{rev}`.
- A notes file that is there but cannot be read as version 1 notes (cut short, hand-edited, from
  a newer version) reads as empty and is renamed to `<name>.notes.json.bad` before the first save,
  never written over.
- `POST /api/papers/send?path=` → sends the PDF to the reader and answers `{port, path}`,
  streaming the file and one paper at a time (409 `busy` otherwise).
  503 `no_reader` when none runs; at most 300 MiB (Sunlight's own limit).
- Every `path` must be a `.pdf` file inside the papers folder after resolving symlinks.

Notes file: `pages` maps a page number to strokes `{tool: "pen"|"marker", colour, width, points}`;
`points` is a flat `[x0, y0, x1, y1, …]` in fractions of the page width and height, so notes fit
any zoom. `width` is a fraction of the page width.

## Reader

- pdf.js (`pdfjs-dist` legacy build, worker from the same origin) draws each page when it nears
  the screen, fitted to the width, with − and + for 100 to 300 %.
- Tools: 손 (no writing), 펜, 형광펜, 지우개 (removes a whole stroke), 되돌리기. Three colours.
- A pen pointer writes whenever a writing tool is chosen and never scrolls. A mouse writes too.
  A finger scrolls, unless "손가락으로 쓰기" is on.
- A page far from the screen releases its canvas; a canvas is at most 4096 px wide and 12 million
  pixels. A stroke the system cancels leaves no mark; a second pointer does not replace a stroke.
- Saved a second after the last stroke, and when leaving (page hidden or closed, kept alive). "저장됨"/"저장 중"/"저장 실패" is shown.
  On 409 the newer notes are loaded and the user is told their last strokes were not saved.
- "Sunlight로 열기" appears when a reader runs. It asks first, because Sunlight starts translating
  with the user's subscription, then opens the frame at the address the server answered.

## Sunlight on this server

`scripts/sunlight.sh SOURCE_DIR [--prefix DIR] [--port N]` builds the source with cargo (target
directory under the prefix, the source folder is left as it was), copies `sunlight`, `static/`
and `fonts/` to the prefix (default `~/.local/share/labdeck/tools/sunlight`), downloads the Linux
`libpdfium.so` of the version in `macos/pdfium/VERSION` when the prefix has none of that version,
and writes `config.ini` with the port (default 8785) only if there is none. `data/` is never
touched. It prints the command to start it; it starts nothing.

## Constraints

- Tests use a made-up `/proc`, stand-in servers on spare ports, a temporary papers folder, and
  never the user's `~/papers`, `~/.config/labdeck` or live ports.
- Logs carry no paper names, paths or note contents.
- New crates: `toml`. New web package: `pdfjs-dist`.

## Left to the builder

The reader's layout and exact colours, the walk's order within a folder, the multipart boundary.
