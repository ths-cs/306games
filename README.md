# Room 306 Games

Whole-class games for Room 306, played on the projector with the real seating chart.
Live site: **https://ths-cs.github.io/306games/** (GitHub Pages, served straight from `main`).

| File | What it is |
|---|---|
| `index.html` | The hub: game picker, random picker / modes, Switchboard link, and the frame each game opens in (`#silent-ball`, `#hot-potato`, …). |
| `games/silent-ball.html` | Silent Ball |
| `games/hot-potato.html` | Hot Potato (students can join from their phones via check-in) |
| `games/four-corners.html` | Four Corners (students pick a corner from their phones) |
| `games/heads-up-7-up.html` | Heads Up 7 Up |
| `games/seating-chart.html` | Backup seating chart, used only when Switchboard can't be reached |

## Where the seats come from

Seats and rosters come from **Switchboard** (https://room306switchboard.web.app, repo `ths-cs/switchboard`).
The hub opens Switchboard's Firestore as a read-only display: the first time on a computer it shows a
4-letter code, and the teacher approves it in Switchboard. Each time a game opens, the hub copies the
current chart into that game's saved data. If Switchboard can't be reached, the backup seating chart is used.

## Student check-in

Hot Potato and Four Corners use the Realtime Database in Firebase project `room306games`.
Students join at https://ths-cs.github.io/checkin/ (repo `ths-cs/checkin`) with their school Google
account (`@toppenish.wednet.edu`) and are matched to their desk by email.

## Making a change go live

Commit to `main` and push. GitHub Pages republishes in about a minute; refresh the page
(it can take up to 10 minutes for browsers to drop the old copy — Ctrl+Shift+R forces it).
Nothing to run in Cloud Shell for the games.
