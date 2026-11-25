# Stage 7: what the first day of use asked for

Feedback of 2026-11-25 after opening the app as `labdeck.localhost` on the iPad. The guiding
idea the user gave: continuity of experience (Apple's design practice), one app that wraps the
tools, finished to the standard of a shipped app. Work it top to bottom; tick an item when its
commit is in.

## Order

1. [x] Relay without cookies. In Safari the tool frame stays white and "새 탭에서 열기" answers
   401, while Chromium works: the frame's cookie is not kept. The pass moves into the host name,
   `p<port>-<token>.labdeck.localhost`, stable per device and tool so the tool's localStorage
   survives.
2. [x] The review list shows a server the user's hub (`~/.local/share/web-hub/hub.py`) leaves
   out. Find the hub's rule and follow it.
3. [x] Terminal: Hangul. Switching 한/영 fails and jamo arrive split. Own input field: hold
   while composing, send the whole field on the first `input` without `isComposing` or on
   `compositionend`, then clear. (Technique seen in tmux-mobile; that project has no licence,
   so the code is written here, not copied.)
4. [x] Terminal: when the tmux window is split, show the window as tmux lays it out.
5. [x] Full-screen mode: hide the app's navigation.
6. [x] Server screen disks: only `/`, `/home` and `~/workspace`.
7. [x] Papers: browse `~/papers` as folders (like the file screen), with search by name.
8. [ ] Papers: the reader shows only the first page of a PDF.
9. [ ] Papers: handwriting as smooth as a native notes app (pressure, coalesced and predicted
   pointer events, a low-latency canvas; perfect-freehand, MIT, for the stroke outline).
10. [ ] Papers = Sunlight with handwriting. labdeck starts Sunlight itself. A paper Sunlight
    already has (same SHA-256) opens in Sunlight with the same strokes drawn over its pages by a
    script the relay adds to Sunlight's page (`#pages .page[data-page][data-kind]`). A new paper
    opens in labdeck's reader at once, with one button to hand it to Sunlight (which starts
    translating with the subscription, so it is asked once). Notes stay beside the PDF.
11. [ ] Themes: add a warm theme. A second design, "raw", that looks like the Mac tools the user
    works in (iTerm, plain system UI).
12. [ ] A pass over every screen for stability and polish.

## Left for the user

- `scripts/install.sh` is run by the user; nothing here reaches the live port 8770 until then.
- Retiring tmux-mobile (8765) and the hub (8780).
