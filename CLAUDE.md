# Room 306 Games — working notes

Projector games for Room 306 (Toppenish School District). Plain HTML pages, no build step, hosted
on GitHub Pages from `main`: https://ths-cs.github.io/306games/. README covers what each file is.

## How changes go live

- Commit with a plain message about what changed for the teacher, then push to `main`.
  Pages republishes in ~1 minute; tell the teacher to refresh (Ctrl+Shift+R if it looks old).
- The teacher isn't a developer. Say which game changed and what to look for, in classroom terms.
- Changes to the seating chart itself belong in `ths-cs/switchboard`; student check-in lives in `ths-cs/checkin`.

## How the pieces fit

- `index.html` is the hub. A game opens in `#frame` by URL hash (`#hot-potato` → `games/hot-potato.html`,
  same origin, so the hub can reach into the game's document).
- On each game load the hub: adds an "All games" button before the game's `.brand`; when seats come from
  the shared chart, hides the game's own Import/Edit seats and adds a "Seating chart" button; applies the
  selected class (`applyClass`).
- `syncChart(prefix)` copies the chart into the game's localStorage before it loads:
  `<prefix>-classes` and `<prefix>-class-order`. Prefixes: `sb306` Silent Ball, `hp306` Hot Potato,
  `fc306` Four Corners, `hu306` Heads Up 7 Up. In a game, a layout is an array of `[x, y]`;
  desk number = index + 1.
- Switchboard link: a named Firebase app (`initializeApp(config, 'switchboard')`) signs in anonymously,
  writes `displayRequests/{uid}` `{code, createdAt}` once (guard against repeat writes), and reads
  `classes` after the teacher approves `displays/{uid}`. Fallback is `games/seating-chart.html`
  (localStorage `seatingChart306`).
- The hub names its tab `room306games` so Switchboard's "All games" button reuses it, and opens
  Switchboard in the tab named `switchboard306`.
- Check-in (Hot Potato, Four Corners): Firebase project `room306games`, Realtime Database,
  `players/{uid}` `{name, email, joinedAt}` + picks. Students are matched to desks by email
  (school domain `toppenish.wednet.edu`), falling back to name.

## Behaviors the teacher asked for (keep them)

- Room is drawn from the teacher's side, matching Switchboard: desks 01–10 across the top (01 left),
  Teacher Desk bottom right with desk 30 above it. Geometry shared with Switchboard:
  `DESK_W 130`, `DESK_H 84`, `TEACHER_DESK {x:1207, y:437, w:130, h:229}`.
- Timers (Silent Ball, Hot Potato fuse, Heads Up 7 Up) sit at `TIMER_BOX {x:879, y:691, w:458, h:180}`;
  the Four Corners caller at `CALLER_BOX {x:788, y:691, w:420, h:180}` — the open floor below desks 26–29.
  Four Corners corner tiles: top row above desks 01–10, bottom row level with the caller.
- "Move seats" in every game swaps two students for this game only (doesn't change Switchboard).
- Silent Ball is played on a round clock (default 2:00; click the clock before a round to cycle
  1/2/3/5 min, saved as `sb306-round-ms`). Everyone still in at 0:00 wins; last one in still wins early.
  There is no per-catch hold timer — out players are referees (REF badge, "Referees" list) who count holds
  and point at sounds; the teacher makes the call.
- Silent Ball noise meter: `NOISE_BOX {x:36, y:691, w:360, h:180}` (below desks 11–12). Mic via getUserMedia
  with echo cancellation / noise suppression / auto gain off; level 0–100 ≈ −70…−10 dB. Over the line for
  250 ms while playing freezes the game ("Too loud!") if set. It ignores 1.5 s after any game sound and after
  start/resume. Settings in `sb306-noise` {on, deviceId, line, freeze}. The hub iframe allows `microphone`.
- Silent Ball phone remote (`remote.html`: every desk 5 across on one Pixel 9a screen like Switchboard /mobile, no scrolling): a named Firebase app `'remote'`
  signs in with Google as `TEACHER_EMAIL` on both the computer and the phone (rules allow only that email).
  The computer publishes `remotes/silent-ball/state` (seats, phase, clock as server-time `endAt`) from `render()`
  and runs `remotes/silent-ball/cmd` `{id, a, i}`: out, back, undo, pause, start, end, restart (no confirm on
  the computer; the phone asks). The command waiting at connect time is skipped. Remembered in `sb306-remote`.
  For tests, both pages use `window.__FB_TEST__` (app/auth/db modules) instead of loading Firebase.
- Hot Potato and Four Corners share one question list format: `question | right | wrong | wrong | wrong`
  (Hot Potato uses only the first answer). Each game's Questions window has "Also use this list in …"
  (on by default, `306-q-both`) that saves to both `hp306-qbank` and `fc306-qbank`, plus Clear this list /
  Clear every class, and a link to the 306 Question Generator artifact (https://claude.ai/artifact/RnPB16ys3v7J85aAfCnW6b,
  generates with Claude, so it lives on claude.ai, not GitHub Pages).
- Check-in window (Hot Potato, Four Corners) also offers no-phone seating: "Seat who checked in on Switchboard"
  (asks the hub's `window.room306.checkedIn(classKey)`: today's computer check-ins for the class's period from
  Switchboard's `checkins`, readable by approved displays; each student goes to the desk they checked in at, else
  their chart desk, else a free one; matched by email, then name) and "Use the seating chart instead" (everyone on
  the chart). Both stop phone check-in and switch Four Corners from "pick on devices" to fingers.
- Seating chart edit view fits the whole room in the window with the status box above desks 01–10;
  fullscreen view has the front row 25px below the bar.

## Testing changes

No test suite. Before pushing:
- `node --check` on the extracted `<script>` / `<script type="module">` code of any page you changed.
- Serve the folder (`python3 -m http.server`) and open it with Playwright: load `/#<game-id>`, confirm the
  game frame loads with no page errors, and screenshot the room at a laptop size (1600×900).
  Switchboard and check-in can't be reached locally; the games fall back to their built-in seats.
