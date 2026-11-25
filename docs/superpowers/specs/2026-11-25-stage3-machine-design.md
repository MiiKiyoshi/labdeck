# 3단계 설계: 서버 상태와 작업

## 왜 필요한가

실험을 돌리기 전에 "지금 GPU가 비었나, 누가 쓰고 있나, 디스크가 남았나"를 확인하고, 돌린 뒤에는 "내 작업이 아직 도는가, 끝났는가"를 확인한다. 지금은 터미널에서 `nvidia-smi`, `htop`, `df`를 각각 쳐야 한다. 이 서버는 여러 사람이 함께 쓰고 작업 스케줄러가 없다(Slurm 등 없음, 128코어, GPU 2장).

## 목표

- "서버" 화면 하나에서 CPU, 메모리, 디스크, GPU 사용량과 사용자별 사용량을 본다.
- 내 작업(내가 띄운 프로세스 묶음)을 보고, 그 작업이 도는 pane으로 바로 간다.
- 작업 하나를 골라 "끝나면 알림"을 켜면, 앱이 열려 있는 동안 끝났을 때 알림이 뜬다.

## 하지 않는 것

- 작업을 앱에서 끝내거나 신호를 보내지 않는다. 그 pane의 터미널에서 한다.
- 기록을 쌓지 않는다. 그래프 없이 지금 값만 보여 준다.
- 다른 사용자의 명령줄은 보여 주지 않는다. 사용자별 합계만 보여 준다.
- 앱이 닫혀 있을 때의 알림은 없다(푸시는 기기 확인 뒤).
- 화면을 보는 사람이 없으면 서버는 아무것도 재지 않는다.

## 접근

1. 고른 방식: 앱이 화면이 보이는 동안 5초마다 `GET /api/machine`을 부르고, 서버는 부를 때 `/proc`과 `nvidia-smi`를 읽는다. 2초 안의 재요청은 앞 결과를 돌려준다. 상태가 없어 단순하고, 보는 사람이 없으면 비용이 0이다.
2. `/ws/events`에 얹어 밀어 주기: 화면 전환 없이 항상 최신이지만 보지 않는 동안에도 계속 재야 하고 기존 소켓 형식을 건드린다.
3. `nvidia-smi dmon` 같은 상주 프로세스: 더 촘촘하지만 프로세스 관리가 늘고, 5초 간격이면 충분하다.

## 값의 출처

| 값 | 출처 |
|---|---|
| CPU 사용률 | `<proc>/stat` 첫 줄의 두 표본 차이. 앞 표본이 없거나 30초보다 오래됐으면 0.5초 간격으로 두 번 잰다 |
| 코어 수, 부하 | `<proc>/stat`의 `cpuN` 줄 수, `<proc>/loadavg` |
| 메모리 | `<proc>/meminfo`의 `MemTotal`, `MemAvailable` |
| 디스크 | `statvfs`. 대상은 홈, 그리고 있으면 `/scratch`, `/tmp` (같은 파일 시스템은 한 번만) |
| GPU | `nvidia-smi --query-gpu=index,uuid,name,utilization.gpu,memory.used,memory.total,temperature.gpu --format=csv,noheader,nounits` 와 `--query-compute-apps=gpu_uuid,pid,used_memory`. 5초 안에 안 끝나면 GPU 없이 답한다. `nvidia-smi`가 없으면 GPU 칸이 없다 |
| 프로세스 | `<proc>/<pid>/stat`(부모, 그룹, 세션, tty 전경 그룹, 시간, 시작, RSS), `status`의 `Uid`, 내 것만 `cmdline` |
| 사용자 이름 | `getpwuid`. 없으면 숫자 |

`nvidia-smi` 경로는 시작할 때 `LABDECK_NVIDIA_SMI`, 없으면 `PATH`에서 찾는다.

## 작업의 정의

내 프로세스를 프로세스 그룹으로 묶는다. 한 그룹이 작업 하나다.

- pane의 작업: 그룹의 세션이 어떤 tmux pane 프로세스의 세션과 같고, 그 pane 프로세스 자신의 그룹이 아닌 것. pane 프로세스의 tty 전경 그룹이면 "전경"이다.
- pane 밖의 작업: 어떤 pane에도 속하지 않는 그룹 중 CPU 0.05코어 이상, 또는 GPU 메모리 사용, 또는 RSS 1 GiB 이상인 것. labdeck 자신과 tmux 서버는 뺀다.

작업마다: 대표 pid(그룹 리더, 없으면 가장 작은 pid), 대표의 시작 시각, 명령줄(200자까지), CPU(코어 단위 합), 메모리(RSS 합), GPU 메모리 합, 프로세스 수, pane(세션 이름, window id, pane id) 또는 없음, 전경 여부. 정렬은 GPU 메모리, CPU 순.

## API

`GET /api/machine` (로그인 필요)

```
{ "at": 초, "cpu": {"cores": n, "busy": 0..1, "load": [a,b,c]},
  "memory": {"total": 바이트, "available": 바이트},
  "disks": [{"path", "total", "available"}],
  "gpus": [{"index", "name", "busy": 0..1, "memory_used", "memory_total", "temperature", "users": [{"name", "mine", "memory"}]}],
  "users": [{"name", "mine", "cpu": 코어, "memory": 바이트, "gpu_memory": 바이트}],   // CPU+GPU 큰 순 8명, 나는 항상 포함
  "jobs": [{"pid", "started", "command", "cpu", "memory", "gpu_memory", "processes", "foreground", "pane": {"session","window","pane"} | null}] }
```

`POST /api/machine/alive` 본문 `{"jobs":[{"pid","started"}]}` (최대 50) → `{"alive":[true,false,…]}`. pid가 있고 시작 시각이 같으면 살아 있는 것이다.

## 화면

- 주 메뉴에 "서버". 주소 `/machine`.
- 위에서부터: CPU(막대, 사용률, 부하/코어), 메모리, 디스크들, GPU들(막대 둘: 사용률과 메모리, 온도, 쓰는 사람), 사용자 표, 내 작업 목록.
- 숫자는 고정폭, 행은 촘촘하게(목록·숫자 화면 규칙). 막대는 80% 이상이면 경고색.
- 작업 행: 명령, CPU·메모리·GPU, 시작 뒤 지난 시간, pane 이름. 행을 누르면 그 pane으로 간다. 행마다 "끝나면 알림" 토글.
- 화면이 보이는 동안만 5초마다 새로 받는다. 실패하면 마지막 값을 흐리게 두고 사유를 보여 준다.

## 끝나면 알림

켠 작업은 기기에 저장한다(`jobs.watch`: pid, 시작 시각, 명령, pane). 저장된 것이 있으면 앱 어디에 있든 10초마다 `alive`를 묻고, 끝난 것은 목록에서 빼면서 알림을 띄운다("끝남 · 명령"). 알림을 누르면 그 pane으로, pane이 없으면 서버 화면으로 간다. 기존 "답을 기다림" 알림과 같은 자리, 같은 모양을 쓴다.

## 안전

- 로그에 명령줄, 사용자 이름, 경로를 남기지 않는다.
- 다른 사용자의 명령줄은 읽지 않는다.
- 시험은 실제 `/proc`과 실제 `nvidia-smi`를 쓰지 않는다(가짜 폴더와 가짜 스크립트).

## 구현자에게 맡기는 것

화면 배치의 세부, 막대의 모양, 오류 문구.
