# 3단계 계획: 서버 상태와 작업

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** 서버 화면에서 CPU·메모리·디스크·GPU와 내 작업을 보고, 작업이 끝나면 앱 안에서 알림을 받는다.

**Architecture:** `server/src/machine/`가 `/proc`과 `nvidia-smi`를 읽어 표본을 만든다. `api/machine.rs`가 2초 캐시를 두고 내보낸다. 웹은 `/machine` 화면이 5초마다 받아 그리고, `notices/`가 지켜보는 작업의 생사를 10초마다 묻는다.

**Tech Stack:** 기존과 같음(axum, tokio, libc / React, vitest, Playwright). 새 의존성 없음.

**Spec:** `docs/superpowers/specs/2026-11-25-stage3-machine-design.md`

## Global Constraints

- 로그에 명령줄, 사용자 이름, 경로 금지.
- 시험은 `config.proc_dir`의 가짜 `/proc`과 가짜 `nvidia-smi` 스크립트만 쓴다.
- 파일 읽기와 `nvidia-smi` 실행은 `spawn_blocking` 안에서. `nvidia-smi`는 5초 제한.
- 목록·숫자 화면: 촘촘한 행, 고정폭 숫자.

## Review Focus

- `nvidia-smi`가 멈추거나 이상한 줄(`[N/A]`, `[Not Supported]`)을 낼 때: 그 값만 비우고 나머지는 답한다.
- 읽는 도중 프로세스가 사라질 때: 그 프로세스만 건너뛴다.
- 명령 이름에 공백과 괄호가 있는 `stat` 줄.
- pid가 재사용됐을 때 `alive`가 거짓을 답하는지.
- 화면이 가려져 있을 때 요청이 멈추는지, 다시 보이면 곧바로 받는지.

### Task 1: 표본 만들기 (CPU, 메모리, 디스크, GPU)

**Files:** Create `server/src/machine/{mod.rs,system.rs,gpu.rs}`, `server/src/api/machine.rs`, `server/tests/machine.rs`. Modify `config.rs`(`nvidia_smi: Option<PathBuf>`, `disks: Vec<PathBuf>`), `main.rs`, `app.rs`, `lib.rs`, `tests/common/mod.rs`.

**Interfaces:** Produces `machine::Sampler::new()`, `Sampler::sample(&self, config, clock, panes: &[PaneRef]) -> Sample`(blocking), `AppState.machine: Arc<Sampler>`; `GET /api/machine`.

- [ ] 시험: `cpu_busy_is_the_share_of_non_idle_time_between_two_samples`, `memory_and_load_come_from_proc`, `disks_report_each_file_system_once`, `gpus_come_from_nvidia_smi_and_odd_values_are_left_empty`, `a_missing_or_stuck_nvidia_smi_leaves_gpus_out`, `machine_needs_sign_in`
- [ ] 실패 확인 → 구현 → 통과 → 커밋 `Add the machine sample: CPU, memory, disks and GPUs`

### Task 2: 프로세스, 사용자 합계, 작업

**Files:** Create `server/src/machine/processes.rs`. Modify `machine/mod.rs`, `api/machine.rs`, `tests/machine.rs`.

**Interfaces:** Consumes tmux 목록의 pane(`pid`, 세션 이름, window id, pane id). Produces `users`, `jobs` 필드와 `POST /api/machine/alive`.

- [ ] 시험: `users_are_totalled_and_mine_is_always_listed`, `a_command_in_a_pane_is_a_job_with_its_pane`, `background_groups_and_heavy_groups_outside_panes_are_jobs`, `other_users_command_lines_are_not_read`, `a_stat_line_with_spaces_and_parentheses_is_parsed`, `alive_tells_a_reused_pid_from_the_job`
- [ ] 실패 확인 → 구현 → 통과 → 커밋 `Add per-user totals and jobs to the machine sample`

### Task 3: 서버 화면

**Files:** Create `web/src/machine/{Machine.tsx,machine.css,format.ts,format.test.ts}`. Modify `App.tsx`, `PhoneShell.tsx`, `WideShell.tsx`, `strings.ts`, `api.ts`(타입), `e2e/fixtures.ts`(가짜 proc·nvidia-smi 도우미), Create `e2e/machine.spec.ts`.

- [ ] 시험(vitest): 바이트·코어·경과 시간 표기. (Playwright): `shows_cpu_memory_disks_and_gpus`, `lists_my_jobs_and_opens_the_pane`, `stops_asking_while_hidden`, `keeps_the_last_values_when_the_server_fails`
- [ ] 커밋 `Add the machine screen`

### Task 4: 끝나면 알림

**Files:** Create `web/src/notices/{bus.ts,jobs.ts,jobs.test.ts}`. Modify `Notices.tsx`, `Machine.tsx`, `strings.ts`, `e2e/machine.spec.ts`.

**Interfaces:** `bus.ts`: `raise(notice: {title, text, to})`, `onNotice(fn) -> off`. `jobs.ts`: `watched()`, `watch(job)`, `unwatch(job)`, `ended(list, alive)`.

- [ ] 시험(vitest): `ended`가 죽은 것만 돌려주고 목록에서 뺀다. (Playwright): `a_watched_job_that_ends_raises_a_notice`
- [ ] 커밋 `Tell when a watched job ends`
