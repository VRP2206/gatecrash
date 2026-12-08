# Devpost submission: copy-paste sheet

Fields in the order the form asks for them. Anything in `<ANGLE BRACKETS>` is filled in after the
app is uploaded and installed on Reddit.

---

## General info

**Project name:** Gatecrash

(One word, as the game shows it everywhere: splash, post titles, share line.)

**Elevator pitch** (175 / 200):

> A daily circuit puzzle: seat the chips so the bulbs light as the test card says, in as few power-ons as you can. Three new boards a day on Reddit, plus a weekly endless climb.

---

## Project story: About the project

Paste everything between the two rules below.

---

## Inspiration

Most daily puzzles are about words or numbers. We wanted one where the payoff is physical: a bulb
coming on. Logic gates are a lovely little puzzle system, but the words "AND gate" and "truth
table" put most people off. So Gatecrash hides the electronics behind plain behaviour. A chip is
called BOTH, EITHER or DIFFER, it has its own picture, and it shows what it does on its own legs.
You never need to know what a logic gate is.

## What it does

Every day a new post appears in the community with **three small circuit boards: Easy, Medium and
Hard**. Each board has switches on the left, empty sockets in the middle and bulbs on the right.
A **test card** lists every setting of the switches and which bulbs should light for it.

1. **Seat the chips.** Drag a chip from the tray onto a socket, or tap the chip and then the socket.
2. **Flip the switches for free.** The board shows the signal on every wire and whether that row's
   bulbs are right. Checking each row by hand is safe, but the clock is running.
3. **Press Power** to test every row at once. Each press costs one of **five charges**. Ticks and
   crosses appear bulb by bulb.
4. **All rows ticked: solved.** Run out of charges and the fuse blows, and you can see a working
   arrangement. Either way you get a **test report**.

The week has a rhythm: Hard boards add spare chips that don't belong, and on Sundays Hard becomes
**Overclock**, with four switches, up to seven sockets and two extra chips (NOT BOTH, NEITHER).

**Endless mode** is a weekly climb in its own cold-light colours, with no clock. Something new
arrives every three to six levels (a third chip, chips feeding chips, FLIP, two bulbs from one
circuit, a third switch…), and the first board of each step says what's new. Five charges per
stage: burn them all and you drop to the start of the stage on fresh boards. It resets every
Monday at 00:00 UTC.

First-time players get a two-chip practice board with three short hints. Logged-out players can
play everything, with progress kept in the browser.

## How it uses Reddit

- **One post a day**, created by the scheduler at 00:00 UTC (with an hourly retry), titled
  `Gatecrash #N — Weekday`. The inline post is a fast splash with the day, date and your streak;
  Play opens the expanded game.
- **Test report** after each board: charges, time, streak, and a histogram of how everyone in the
  community did on that board, with your column marked.
- **Share to the thread**: one tap shows the exact line, a second tap posts it from your account as
  a reply to the pinned results comment, e.g. `Gatecrash #12 Hard ⚡⚡▫▫▫ 0:48`. It never gives
  the answer away, so the comment thread is a daily scoreboard.
- **Streaks and flair**: solve any one board on consecutive days to build a streak, and your user
  flair in the community shows the tier and count (Spark, Tinkerer, Apprentice, Technician,
  Engineer, Wizard).
- **Leaderboards**: today per level (fewest charges, then fastest), longest streaks, and for
  Endless, levels climbed today and highest level this week.
- **Past boards**: every earlier day is playable from the archive without touching streaks.
- **Join button** on the report, never during play. Sharing, joining and playing are always
  separate choices.
- **Erase my data** in How to play deletes everything the game stored and clears its flair.

## How we built it

- **Devvit Web**, with **React 19 + TypeScript + Vite** on the client and **Hono** on the server.
  Redis holds boards, progress, streaks, histograms and leaderboards. The scheduler makes the daily
  post, a moderator menu item makes it on demand, and the install trigger posts day 1 straight away.
- **No game engine.** The board is one SVG, and the animation is the traces themselves: a live
  signal glows along the wire. The inline splash is written without React so it paints
  immediately.
- **Boards are generated, not hand-written.** For each level of day *N* the server seeds a random
  generator from the day, the level and a per-community salt. It builds a small layered circuit,
  fills it with random chips (the reference answer, which defines the test card), adds decoys on
  harder days, then **rejects and retries** unless the board is fair: no bulb or wire stuck on or
  off, every switch and every socket matters, bulbs differ from each other, and a brute-force
  solver confirms there are at most two or three winning arrangements among many legal ones.
- **The server counts, honestly.** The target is public, so there is nothing to hide. Instead,
  every Power press is re-simulated on the server and checked against the tray, and time is taken
  from the server's clock.
- **Wires are routed on a grid** with one vertical lane per signal between columns, so lines never
  overlap. A test checks this across a year of boards.
- The engine (`src/shared`) is pure TypeScript with unit tests, including a property test that
  checks every reject rule over 2,000 consecutive days at every level. A local harness (fake Redis,
  fake Reddit, stubbed client SDK) runs the whole game in a browser, and a Playwright script
  screenshots every screen at 360×640 to check that nothing scrolls during play.

## Challenges we ran into

- **Making logic gates friendly.** The puzzle is built on AND, OR and XOR, but those words never
  appear on screen. Finding plain names, a picture per chip in its own colour and a demonstration
  on the chip's legs took several rounds.
- **Deduction vs. guessing.** If the only feedback costs a charge, the game turns into guessing.
  Letting players flip the switches for free and watch every wire made it a reasoning puzzle, and
  the charges now reward confidence rather than luck.
- **Fair boards every day, forever.** Random circuits are often trivial, ambiguous or have a dead
  socket. The reject rules plus a solver took the most iteration of anything in the project.
- **Readable wiring.** Early boards had wires crossing on top of each other. A routing pass with
  one lane per signal fixed it.
- **A dull start to Endless.** The first ten levels felt the same, because two switches only
  allow sixteen different bulbs. The climb is now a table of steps, each adding exactly one idea.
- **Fitting a phone.** Every screen has to fit 360×640 without scrolling, including a Sunday board
  with 16 test rows.

## Accomplishments that we're proud of

- An Easy board is meant to be solvable by someone who has never heard of a logic gate: the
  practice board teaches the whole game in three hints.
- Infinite, fair daily content from a generator and solver, with no hand-made levels to run out of.
- It looks like itself, not like a stock component kit: a cream page with an olive circuit board,
  ink-black chips and peach live traces, Caprasimo headings, and a paper test report with a Pass
  stamp. Endless mode is the same style after dark, on a terracotta board.
- Accessible by default: text contrast of at least 4.5:1, nothing shown by colour alone,
  keyboard-operable controls, and reduced motion respected.

## What we learned

- On Reddit, the comment thread is the multiplayer. A spoiler-free share line and a histogram do
  more for "playing together" than any live feature.
- Daily games live or die on the first thirty seconds, so the practice board and the plain chip
  names got more attention than any feature on the report screen.
- Generating content is easy; proving it's good is the real work.

## What's next for Gatecrash

- **Workshop:** players build boards in an editor, the solver checks them, and the most-upvoted
  valid board becomes Saturday's Community Board, credited to its author.
- A live "N people solving now" counter, and optional (muted by default) sound.
- Calibrating difficulty from real solve rates.

---

## Built with

Paste one at a time (25 max):

`devvit` `devvit-web` `reddit` `typescript` `react` `vite` `hono` `redis` `node.js` `svg` `css`
`vitest` `playwright` `eslint`

## "Try it out" links

1. `<DEMO POST URL>`: the Gatecrash post in r/VRP_Playground (or the pinned "Start here" post)
2. https://developers.reddit.com/apps/gatecrash-daily
3. https://github.com/VRP2206/gatecrash

## Project media

**Image gallery** (3:2, 1800×1200, all under 5 MB), in this order, from `docs/gallery/`:

1. `01-gatecrash.png`: splash, solved board, test report
2. `02-how-to-play.png`: dragging, a failed test, a medium board
3. `03-three-boards.png`: level picker, Sunday Overclock, past boards
4. `04-reddit.png`: share confirmation, shared, leaderboard
5. `05-endless.png`: the weekly climb

**Video demo link:** `<YOUTUBE OR VIMEO URL>`. The rules say it must be **public** (not unlisted) and
under 60 s. A finished 54 s cut is in `video/gatecrash-demo.mp4` (not in git). It was recorded from
the real client in the local test build with sample players, and says so on its end card. The
original shot list, if you would rather record on a phone:

| Time | Shot |
|---|---|
| 0–5 s | Subreddit feed, today's Gatecrash post with the inline splash. Tap Play. |
| 5–25 s | Easy board: drag two chips in, flip a switch, press Power, see a cross; fix one chip, Power, all ticks. |
| 25–35 s | Test report: PASS stamp, histogram with your column, streak. Tap Share, Post as me. |
| 35–45 s | The comment thread with your result line under the pinned comment; your streak flair. |
| 45–55 s | Level picker, a Sunday Overclock board, then the Endless hub. |
| 55–60 s | End card: "Gatecrash: a new circuit every day." |

Record on a phone in the Reddit app (or the browser at phone size) so judges see it where it runs.

---

## Additional info (judges only)

**Sponsor / Special Prizes:** tick **Feedback Awards** if you fill in the developer survey
(`docs/devvit-feedback.md` has the notes ready). Tick Devvit Helper Award only if you actually
helped people in r/Devvit or the Discord.

**Reddit username:** u/vedant22VRP

**developers.reddit.com app page:** https://developers.reddit.com/apps/gatecrash-daily

**Link to test post:** `https://www.reddit.com/r/VRP_Playground/comments/...` (copy it from the
post's Share button). The subreddit must be public, or have
https://developers.reddit.com/apps/devvit-dev-bot installed.

**Nominate a most helpful user:** leave blank unless someone really helped.

**Is this submission a ported game?** No

**If this app is a port, link your original game:** N/A

**Testing note for judges** (optional: put it at the end of the story or in the README):

> Open the pinned "Start here" post in r/VRP_Playground, or today's Gatecrash post. Tap Play; the
> practice board explains itself in three hints. Easy takes about a minute. Past boards (from the
> level picker) let you try any earlier day. Moderators get a subreddit menu item, "Gatecrash: post
> today's board".
