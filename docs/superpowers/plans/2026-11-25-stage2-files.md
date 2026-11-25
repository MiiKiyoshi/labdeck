# labdeck 2단계 구현 계획: 파일, 첨부, 슬래시 추천, 알림

> **For agentic workers:** REQUIRED SUB-SKILL: superpowers:executing-plans. 각 작업은 시험을 먼저 쓰고 실패를 본 뒤 구현한다.

**Goal:** 폰에서 서버 파일을 보고 올리고, 대화에 파일을 붙이고, `/` 추천과 앱 안 알림을 쓴다.

**Architecture:** 서버는 `api/files.rs`(목록, 내용, 올리기, 첨부)와 `claude/commands.rs`(명령 찾기)를 더한다. 내용은 원본 바이트와 HTTP Range로 준다. 웹은 `files/` 폴더에 탐색과 보기 화면을, `session/`에 첨부와 추천을, `Notices`에 알림을 둔다.

**Tech Stack:** 1단계와 같다. 서버에 `futures-util`(본문 스트림)만 더한다.

**Spec:** `docs/superpowers/specs/2026-11-25-stage2-files-design.md`

## Global Constraints

- 127.0.0.1에만 바인드, 모든 새 경로는 로그인 필요.
- 파일 내용과 경로, 첨부 이름은 로그에 쓰지 않는다.
- 시험은 임시 폴더와 전용 tmux 소켓만 쓴다. 실제 `~/.claude`를 읽지 않는다.
- 화면 글은 `strings.ts`에 둔다. `confirm()`을 쓰지 않는다.

## Review Focus

- 이름에 줄 바꿈, 따옴표, 한글, 빈칸이 든 파일(머리말 `Content-Disposition` 깨짐).
- 읽는 도중 커지거나 줄어드는 로그 파일의 범위 응답.
- 올리기가 중간에 끊겼을 때 남는 임시 파일.
- 읽을 권한이 없는 폴더와 사라진 폴더(403/404와 화면 안내).
- 100 MB 가까운 첨부와 느린 연결에서 보내기 버튼 상태.

### Task 1: 파일 목록과 내용
**Files:** `server/src/api/files.rs`, `server/tests/files.rs`
- 시험: `list_sorts_dirs_first_and_marks_hidden`, `list_defaults_to_home_and_reports_parent`, `list_truncates_at_5000`, `list_of_missing_or_forbidden_folder_is_404_or_403`, `content_serves_ranges`(a-b, a-, -n, 416), `content_types_are_safe`(html은 text/plain, png은 image/png, 알 수 없는 것은 attachment, nosniff와 sandbox), `content_name_with_quotes_and_korean_downloads`, `files_need_login`.
- 구현 뒤 `cargo test -p labdeck --test files`. 커밋 `Add file listing and ranged file content`.

### Task 2: 올리기와 첨부
**Files:** `server/src/api/files.rs`, `server/src/main.rs`(시작할 때 청소), `server/tests/files.rs`
- 시험: `put_writes_a_new_file`, `put_refuses_to_overwrite_without_the_flag`, `put_into_a_missing_folder_is_404`, `put_rejects_bad_names`, `put_leaves_no_temp_file_when_the_body_breaks`, `put_over_the_limit_is_413`(시험에서는 한도를 낮춘다), `attach_stores_under_state_dir_with_a_clean_name`, `old_attachments_are_removed`.
- 커밋 `Add uploads and chat attachments`.

### Task 3: 파일 화면
**Files:** `web/src/files/{Files.tsx,FileView.tsx,files.css,format.ts,format.test.ts}`, `web/src/App.tsx`, 두 shell, `web/e2e/files.spec.ts`
- 시험(vitest): `format.test.ts`의 크기 표기와 경로 조각. (Playwright): `browses_into_folders_and_back`, `hidden_files_toggle`, `text_file_shows_its_end_and_loads_earlier`, `image_and_markdown_render`, `unknown_type_offers_download`, `upload_adds_the_file_and_asks_before_overwriting`, `session_menu_opens_the_pane_folder`.
- 커밋 `Add the file browser and viewer`.

### Task 4: 대화 첨부
**Files:** `web/src/session/Composer.tsx`, `web/e2e/conversation.spec.ts`
- 시험: `attaching_a_file_adds_its_path_to_the_message`.
- 커밋 `Attach files from the message box`.

### Task 5: 슬래시 추천
**Files:** `server/src/claude/commands.rs`, `server/src/api/panes.rs`, `server/tests/conversation_api.rs`, `web/src/session/{Composer.tsx,slash.ts,slash.test.ts}`, `web/e2e/conversation.spec.ts`
- 시험(서버): `commands_lists_project_user_and_plugin_entries`. (vitest): `slash.test.ts`의 토큰 찾기와 순위. (Playwright): `slash_suggests_and_inserts`.
- 커밋 `Suggest commands and skills after a slash`.

### Task 6: 앱 안 알림
**Files:** `web/src/notices/{Notices.tsx,waiting.ts,waiting.test.ts}`, `web/src/App.tsx`, `web/e2e/sessions.spec.ts`
- 시험(vitest): `waiting.test.ts`의 "새로 기다리기 시작한 pane" 계산. (Playwright): `a_pane_that_starts_waiting_raises_a_notice_that_opens_it`, `title_counts_waiting_panes`.
- 커밋 `Show a notice when a pane starts waiting`.
