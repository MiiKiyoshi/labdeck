# Stage 6: one forwarded port

## Why

The tools labdeck shows (tex-mcp-web, html-mcp-web, Sunlight) each listen on a port of their
own, so a device had to forward one port per tool, and the tools have no sign-in. The app is
meant to be one thing to open.

## What was decided

- The tools use absolute addresses (`/static/…`, `/api/…`) and WebSockets on `location.host`,
  so they cannot live under a path of labdeck without rewriting their pages, which would break
  with every upstream change. Each tool gets a host name instead:
  `p<port>.labdeck.localhost:<labdeck port>`, relayed by labdeck to `127.0.0.1:<port>`.
- The app is opened as `labdeck.localhost:<port>`. A browser sends cookies into a frame only when
  frame and page are the same site; `labdeck.localhost` and its subdomains are one site, while
  `localhost` and `p<port>.localhost` are two (found by trying it: the first version used
  `p<port>.localhost` and the frame stayed signed out).
- The relay has its own cookie (`labdeck_relay`, host-only, HttpOnly, SameSite=Lax), given for a
  one-time ticket (60 s, bound to the port) that only a signed-in device can request. Each relayed
  request checks that the device is still signed in and that a listed tool still listens on the
  port (looked up at most every 5 s).
- The tool sees `Host: localhost:<port>` and, when the browser sent one, `Origin:
  http://localhost:<port>`; cookies named `labdeck_*` are not passed on. A request whose Origin
  is not the relay name itself is refused. Answers are passed back unchanged, WebSockets joined
  byte for byte.
- The tools are one site with each other and with the app, so one tool's page is treated as a
  possible attacker of the rest:
  - A request with `Sec-Fetch-Site` other than `same-origin` or `none` is refused unless it is a
    GET navigation (the app opening the frame, a link). Browsers send no Origin on plain GETs.
  - A `Set-Cookie` from a tool is dropped when it has a `Domain` attribute or a name starting
    with `labdeck_`. Both cookie readers try every cookie of their name, so a planted one of the
    same name cannot lock the user out.
  - `to` on `/__labdeck/enter` must start with one `/` and hold no control character or
    backslash; otherwise the tool's `/` is opened.
  - A port with a leading zero is not a relay name, so a tool has one origin.
- A relay pass ends with the device's sign-in. Looking at other devices' passes does not count
  as use of those devices; a device has one pass per tool. A joined WebSocket is closed when its
  device signs out (checked on every sign-out and once a minute).
- A tool that does not begin its answer within 120 s gets 502.
- Opened as `localhost` or `127.0.0.1`, the app works as before: tools at their own ports, with
  the hint naming the port to forward and a link to the `labdeck.localhost` address.

## Not done

- labdeck does not bind the tools to itself: their ports still answer anyone on the server.
- No redirect from `localhost` to `labdeck.localhost`: a browser that cannot resolve the name
  would be locked out.
- Hop-by-hop headers are passed as they are, and a tool's redirect to `localhost:<port>` is not
  rewritten to the relay name.
- For up to 5 s after a tool exits, its port is still relayed to whatever listens there.
