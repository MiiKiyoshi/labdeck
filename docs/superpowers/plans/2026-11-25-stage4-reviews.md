# 4단계 계획: 논문과 슬라이드 검토

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** 돌고 있는 tex-mcp, html-mcp 검토 서버를 목록으로 보고 앱 안에서 연다.

**Architecture:** `server/src/reviews.rs`가 `/proc`에서 듣는 소켓을 찾아 각 서버에 요약을 묻는다. 웹은 `/reviews` 목록과 `/reviews/open` frame 화면을 둔다.

**Tech Stack:** 기존과 같음. 새 의존성 없음(작은 HTTP GET은 tokio TcpStream으로).

**Spec:** `docs/superpowers/specs/2026-11-25-stage4-reviews-design.md`

## Global Constraints

- 시험은 가짜 `/proc`과 시험이 띄운 가짜 검토 서버만 쓴다. 실제 8774, 8775, 8767에 묻지 않는다.
- 검토 서버에 묻는 것은 2초 제한, 본문 4 MiB 제한.
- 로그에 경로와 이름 금지.

## Review Focus

- 검토 서버가 답하지 않거나 JSON이 아닐 때: 포트와 종류만 보여 주고 나머지 목록은 그대로.
- 다른 사용자의 소켓, 듣지 않는 소켓, 이름이 다른 프로세스는 목록에 없다.
- 한 프로세스가 포트를 둘 열었을 때.
- frame 주소가 `localhost`와 `127.0.0.1` 중 지금 쓰는 이름을 따르는지.
- 포트가 전달되지 않았을 때 빈 frame 대신 안내가 나오는지.

### Task 1: 검토 서버 찾기와 요약

**Files:** Create `server/src/reviews.rs`, `server/src/api/reviews.rs`, `server/tests/reviews.rs`. Modify `lib.rs`, `api/mod.rs`, `app.rs`, `guard.rs`(CSP).

- [ ] 시험: `lists_papers_and_pages_with_their_open_comments`, `a_server_that_does_not_answer_is_listed_by_port_alone`, `ignores_other_users_other_programs_and_sockets_that_do_not_listen`, `reviews_need_sign_in`, guard 시험에 `frame-src`
- [ ] 커밋 `List the running review servers`

### Task 2: 검토 화면

**Files:** Create `web/src/reviews/{Reviews.tsx,ReviewFrame.tsx,reviews.css,address.ts,address.test.ts}`, `web/e2e/reviews.spec.ts`. Modify `App.tsx`, `PhoneShell.tsx`, `WideShell.tsx`, `strings.ts`, `e2e/fixtures.ts`.

- [ ] 시험(vitest): `reviewUrl(hostname, port, artifact)`, `shortFolder(path)`. (Playwright): `lists_review_servers_and_opens_one_inside_the_app`, `tells_which_port_to_forward_when_it_cannot_be_reached`
- [ ] 커밋 `Add the review screen`
