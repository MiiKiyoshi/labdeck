# 4단계 설계: 논문과 슬라이드 검토

## 왜 필요한가

논문은 tex-mcp-web, 슬라이드와 보고서는 html-mcp-web으로 검토한다. 둘 다 프로젝트마다 자기 포트에서 따로 돈다. 지금은 어떤 프로젝트가 어느 포트에서 도는지 기억했다가 주소를 직접 쳐야 하고, 댓글이 남아 있는지는 열어 봐야 안다.

## 목표

- "검토" 화면에서 지금 돌고 있는 검토 서버를 본다: 종류(논문, 슬라이드/보고서), 이름, 폴더, 열린 댓글 수, 포트.
- 하나를 누르면 labdeck 안에서 그 검토 화면이 열린다. 새 탭으로도 열 수 있다.
- 그 포트가 이 기기에서 전달돼 있지 않으면, 어느 포트를 전달해야 하는지 알려 준다.

## 하지 않는 것

- 검토 서버를 labdeck이 띄우거나 끄지 않는다. Claude Code 세션이나 터미널에서 한다.
- 두 도구의 코드를 고치지 않는다. 댓글을 labdeck이 직접 읽거나 쓰지 않는다(수만 읽는다).
- 8770 하나로 중계하지 않는다(아래 접근 2).

## 접근

1. 고른 방식: 찾아서 목록으로 보여 주고, 같은 기기 주소의 그 포트(`http://localhost:<포트>/`)를 앱 안 frame으로 연다. 두 도구는 자기 주소로 온 요청만 받고(`Host`와 `Origin` 확인) 최상위 경로(`/static`, `/ws`, `/comments`)를 쓰므로, 원래 주소 그대로 열어야 고치지 않고 동작한다. 두 도구 모두 frame 안에 넣는 것을 막지 않는다. 포트 전달은 사용자가 지금처럼 직접 한다.
2. labdeck이 `/app/<포트>/…`로 중계: 포트 전달이 하나로 줄지만, 최상위 경로를 쓰는 두 도구의 페이지와 스크립트를 고쳐 써야 하고 WebSocket과 Origin 확인까지 흉내 내야 한다. 도구가 바뀔 때마다 깨진다.
3. `p8774.localhost:8770` 같은 하위 이름으로 중계: 경로 문제는 없지만 iOS Safari가 `*.localhost`를 여는지 확인되지 않았고, 로그인 쿠키가 하위 이름에 가지 않아 별도 인증이 필요하다.

## 찾는 방법

- `<proc>/net/tcp`에서 내 uid가 `127.0.0.1`에 열어 둔 듣는 소켓(상태 `0A`)의 포트와 inode를 읽는다.
- 내 프로세스 중 이름이 `tex-mcp`, `tex-mcp-web`, `tex-web`(논문) 또는 `html-mcp`, `html-mcp-web`(슬라이드·보고서)인 것의 `<proc>/<pid>/fd/*` 링크(`socket:[inode]`)와 맞춘다.
- 찾은 포트마다 2초 제한으로 묻는다. tex-mcp는 `GET /paper`(`main_file`, `watch_dir`, `compiling`, `comments.open`), html-mcp는 `GET /state`(`project_dir`, `artifacts.<alias>.{main_file, layout}`)를 포트마다 5분에 한 번만 읽는다. `/state`를 읽으면 그 서버가 변경을 따라잡고 레이아웃 검사를 시작할 수 있기 때문이다. 열린 댓글 수는 읽기만 하는 `GET /artifacts/<alias>/comments?status=open`의 개수로 센다. 답이 없거나 모양이 다르면 포트와 종류만 보여 준다.

## API

`GET /api/reviews` (로그인 필요)

```
[{ "kind": "paper" | "pages", "port": n, "folder": 경로 | null,
   "items": [{ "name": 파일 이름, "artifact": alias | null, "layout": "slides" | "report" | null, "open": n, "busy": bool }] }]
```

논문은 항목이 하나다. 포트 순으로 정렬한다.

## 화면

- 주 메뉴에 "검토", 주소 `/reviews`. 행: 종류, 이름, 폴더(끝 두 단계), 열린 댓글 수, 포트. 촘촘한 행과 고정폭 숫자.
- 행을 누르면 `/reviews/open?port=&artifact=&name=`. 이 화면은 그 포트가 `/api/reviews` 목록에 있을 때만 frame을 열고, 없으면 "이 포트에는 돌고 있는 검토 서버가 없습니다."를 보여 준다. 위에 뒤로, 이름, "새 탭에서 열기"가 있고 아래는 frame이다. frame 주소는 `http://<지금 주소의 호스트 이름>:<포트>/` (슬라이드는 `?artifact=<alias>`).
- 열기 전에 그 주소에 닿는지 한 번 확인한다. 안 닿으면 frame 대신 "이 기기에서 포트 N을 전달해야 합니다"와 `ssh -L N:localhost:N` 예시를 보여 주고, "다시 확인"을 둔다.
- 화면이 보이는 동안 10초마다 목록을 새로 받는다.

## 안전

- CSP에 `frame-src`와 `connect-src`로 `http://localhost:*`, `http://127.0.0.1:*`를 더한다. 앱이 이 기기의 loopback 포트(전달된 것)에 닿을 수 있게 된다.
- 다른 사용자의 소켓과 프로세스는 보지 않는다. 로그에 경로와 이름을 남기지 않는다.
- `page_token`을 켠 tex-mcp는 `/paper`가 답하지 않으므로 포트만 보이고, frame 안에서는 그 도구의 링크로 먼저 열어야 한다.

## 구현자에게 맡기는 것

행의 배치, 문구, frame 위 막대의 모양.
