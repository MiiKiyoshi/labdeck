# Stage 5 Implementation Plan: tool descriptions, paper library, handwriting

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Describe tex-mcp-web, html-mcp-web and Sunlight in TOML files, list the PDFs in `~/papers`, and let a Pencil write on them with notes kept beside the PDF.

**Architecture:** `server/src/tools.rs` loads descriptions (built in, then the user's folder); `reviews.rs` becomes one reader driven by a description. `server/src/papers.rs` walks the folder and reads and writes notes; `api/papers.rs` serves them and sends a PDF to a reader tool. The web gets a library screen and a pdf.js reader with an SVG layer per page.

**Tech Stack:** Rust (axum, tokio, serde, toml), React, TypeScript, pdfjs-dist 4.10.38 (legacy build), vitest, Playwright.

**Spec:** `docs/superpowers/specs/2026-11-25-stage5-papers-design.md`

## Global Constraints

- Tests never touch `~/papers`, `~/.config/labdeck` or live ports; they use temp folders, the made-up `/proc` and stand-in servers.
- Logs carry no paper names, paths or note contents; a bad tool file is named by file name only.
- The PDF is never written.
- Every `path` given to the papers API is a `.pdf` inside the papers folder after resolving symlinks.
- Commit messages: English imperative with the session trailer.

## Review Focus

- A tool file with a path that does not exist in the answer, or of the wrong JSON type: the row stays, with what is known.
- A user tool file that fails to parse: the built-in tools still load.
- `path` escaping the papers folder through `..` or a symlink: 404, nothing read or written.
- Two devices saving notes: the second gets 409 and does not overwrite.
- A reader tool that answers the upload with an error or no id: 502, no crash.

---

### Task 1: Tool descriptions

**Files:** create `server/src/tools.rs`, `server/tools/{tex-mcp,html-mcp,sunlight}.toml`, `server/tests/tools.rs`; modify `server/src/{lib,config,app,main,reviews}.rs`, `server/src/api/reviews.rs`, `server/tests/{reviews.rs,common/mod.rs}`, `server/Cargo.toml`.

**Interfaces (produces):**
- `Config.tools_dir: PathBuf`, `Config.papers_dir: PathBuf`; `config::default_tools_dir()`, `config::default_papers_dir()` (`LABDECK_PAPERS`, else `~/papers`).
- `tools::Tool { name, title, kind, commands, open, list: Option<List>, count: Option<Count>, send: Option<Send> }`, `tools::load(dir: &Path) -> Vec<Tool>`, `tools::fill(template: &str, id: &str) -> String`, `tools::at<'a>(value: &'a Value, path: &str) -> &'a Value`.
- `AppState.tools: Arc<Vec<Tool>>`.
- `reviews::find(config, tools) -> Vec<(usize, u16)>` (tool index, port); `reviews::list(config, tools, projects, now)`; `Review { tool, title, kind: String, port, folder, open: String, items }`, `Item { name, id: Option<String>, layout, open_count, busy, open: String }`; `pub async fn reviews::post(port, path, content_type, body) -> Option<Value>`.

Steps: tests first in `server/tests/tools.rs` (built-ins load; a user file overrides one and adds one; a broken file is skipped; `fill` escapes; `at` on a missing path is null) and in `server/tests/reviews.rs` (existing tests adjusted to the new field names; a user tool with a root array and `id`; a tool without `[list]` is one row with its title). Run red, implement, run green, commit.

### Task 2: Review screen on the new fields

**Files:** modify `web/src/reviews/{Reviews.tsx,ReviewFrame.tsx,address.ts,address.test.ts}`, `web/src/strings.ts`, `web/e2e/{reviews.spec.ts,fixtures.ts}`.

`reviewUrl(hostname, port, path)`; the frame route reads `path` and refuses one not starting with `/`; kind `reader` is labelled "리더"; an unknown kind shows the tool title. e2e: a Sunlight stand-in is listed as "Sunlight" and opens.

### Task 3: Papers API

**Files:** create `server/src/papers.rs`, `server/src/api/papers.rs`, `server/tests/papers.rs`; modify `server/src/{lib.rs,app.rs}`, `server/src/api/mod.rs`.

**Interfaces (produces):** `GET /api/papers`, `GET|PUT /api/papers/notes?path=`, `POST /api/papers/send?path=` exactly as the spec's Papers section.

Tests: sign-in needed; listing (nested, hidden skipped, non-PDF skipped, `notes` flag, newest first); notes default, save, `rev` advance, 409 on a stale `rev`, file beside the PDF and PDF bytes unchanged; path outside the folder and a symlink out are 404; send without a reader is 503; send to a stand-in reader delivers the bytes and answers `{port, open}`; a reader error is 502.

### Task 4: Library screen and reader

**Files:** create `web/src/papers/{Papers.tsx,Reader.tsx,ink.ts,ink.test.ts,papers.css}`; modify `web/src/{App.tsx,strings.ts}`, `web/src/shell/{WideShell.tsx,PhoneShell.tsx}`, `web/package.json`, `web/e2e/fixtures.ts`; create `web/e2e/papers.spec.ts`.

**Interfaces:** `ink.ts`: `Stroke { tool: "pen" | "marker"; colour: string; width: number; points: number[] }`, `Notes { version: 1; rev: number; pages: Record<string, Stroke[]> }`, `pathOf(points, width, height): string`, `hit(stroke, x, y, reach): boolean`, `writes(pointerType, tool, fingerWrites): boolean`.

e2e (a one-page PDF written by the fixture): the library lists it; the reader shows a page canvas; a mouse stroke with 펜 adds a path and is saved to `<name>.notes.json` while the PDF bytes stay the same; reload shows the stroke; 지우개 removes it; 되돌리기; a finger does not write unless asked; "Sunlight로 열기" with a stand-in reader opens the frame.

### Task 5: Sunlight script and README

**Files:** create `scripts/sunlight.sh`; modify `README.md`.

Verified by running it into a scratch prefix and starting the result on a spare port.
