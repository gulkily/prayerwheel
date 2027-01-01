> **Feature plan:** [Step 1](./prayer_wheel_toy_step1_solution_assessment.md) · [Step 2](./prayer_wheel_toy_step2_feature_description.md) · [Step 3](./prayer_wheel_toy_step3_development_plan.md) · [Step 4](./prayer_wheel_toy_step4_implementation_summary.md)

Debug mode: disabled

Status: Step 3 written 2026-12-31; approved 2026-12-31 ("approved step 3"). Step 2 approved 2026-12-31, commit `c040369`.

Storage changes: none.

Epic: item 1 of the [prayer wheel in v3 checklist](../prayer_wheel_in_v3_checklist.md)

**Cycle estimate: 0.25**

# Step 3: Development Plan: the prayer wheel as a v3 toy

## Completion Contract

- Normal entry: Toys in a v3 site's navigation, then Prayer Wheel (`/toys/prayer-wheel/`).
- End to end: the wheel fills the window, spins about 5 seconds, counts, rests on a prayer. The same with the connection off once the site has saved the toy.
- Recovery: when a worker cannot start, the count runs in the page and the visitor sees no error.
- External verification: Ilya opens the toy on zenmemes.com on his iPhone and in Firefox (checklist 1c).
- Release: the PR merges, then Ilya runs `./v3 toys add https://github.com/gulkily/prayerwheel` (checklist 1a).

## Key Risks

1. **A worker may not start in v3's toy frame in Safari or Firefox.** Impact: no count. Early validation: Stage 1 checks the frame in every engine this workspace can run. Mitigation: the in-page count is built in Stage 1, before anything depends on it.
2. **The built page goes stale.** Impact: the toy shows old prayers. Early validation: Stage 2 proves `./pw build --check` fails after an edit. Mitigation: README line; every PR runs the check.
3. **The AGPL text may be out of reach here.** Impact: no licence file. Early validation: fetch it first thing in Stage 3. Mitigation: stop and ask Ilya; the pack is valid without a `License:` line, so the other stages do not wait.
4. **Firefox and WebKit may not install here.** Impact: they stay unchecked by the agent. Mitigation: the summary says so at the top; Stage 5 hands the check to Ilya.

## Design decisions the stages share

- The page uses relative addresses everywhere (`assets/app.js`, not `/assets/app.js`). The stand-alone site serves it from its top folder, so one page fits both.
- The built page is `public/toy.html`, beside `public/assets/`. It names the same stylesheet and script as the PHP page, so no code is copied.
- The worker starts from text in both places. One code path; `prayer-cycle-worker.js` goes.

## Stage 1

- Goal: the wheel counts without a separate worker file, with or without a worker.
- Dependencies: none.
- Expected changes: `public/assets/app.js` gets one function that returns the prayers (today it reads the page; checklist item 3 adds the site later). The count loop moves into `app.js` as one function. `app.js` starts a worker from that function's text. If that fails or the worker reports an error before its first progress, the same loop runs in the page in short slices. `public/assets/prayer-cycle-worker.js` is deleted. `public/index.php` uses relative addresses.
- Verification approach: `node --check`. The stand-alone site in headless Chrome: a click gives a rising count and a prayer at rest. The same page inside a frame with `sandbox="allow-scripts"` filled through `srcdoc`, as v3 does. The same with workers switched off, to prove the in-page count. Firefox and WebKit if they install; otherwise reported blocked.
- Risks or open questions:
  - Impact: the in-page count makes the wheel stutter. Early warning: watch the spin with workers off. Mitigation: a slice stops after a few milliseconds.
- Canonical components/API contracts touched: `app.js` (`startPrayerCycle`, `finishCycle`, the `progress` / `complete` / `error` messages, kept as they are); the loop from `prayer-cycle-worker.js`, moved, not rewritten.

## Stage 2

- Goal: one command writes the static page, and one command proves it is current.
- Dependencies: Stage 1.
- Expected changes: `pw` gains `build` (runs `public/index.php` and writes `public/toy.html`) and `build --check` (builds to a temporary file, compares, exits 1 with one plain line when they differ). `public/toy.html` is committed. `README.md` says when to run the build.
- Verification approach: build, then `--check` exits 0. Edit `app/prayers.txt`, `--check` exits 1; rebuild, exits 0; restore. `./pw start` still serves the wheel, and `/toy.html` shows the same wheel.
- Risks or open questions:
  - Impact: PHP versions print the page differently. Early warning: none expected; the page has no date or random part. Mitigation: the check compares bytes, so a difference shows at once.
- Canonical components/API contracts touched: `pw` (usage text extended), `public/index.php` and `app/prayers.php` (run, not changed).

## Stage 3

- Goal: the repo is a valid toy pack.
- Dependencies: Stage 2.
- Expected changes: `pack.txt` at the top: schema line, `Toy: prayer-wheel | Prayer Wheel | public/toy.html | public/icon.png | Turn the wheel. Prayers pass through memory.`, and `License: Prayer Wheel | AGPL-3.0-or-later | LICENSE`. `LICENSE` holds the AGPL version 3 text from gnu.org. `public/icon.png` is a square picture of the wheel emblem already in the page. `public/assets/styles.css` gets one rule that moves the wheel down on narrow screens. `README.md` names the licence and the toy.
- Verification approach: `./v3 toys check` on the repo, from a clone of gulkily/v3: exit 0, one toy, no other sites, size under 100 KB. Screenshot at 375 by 550 px with the 80 by 110 px corner marked: nothing of the wheel inside it. Screenshot at 1280 by 800: the wheel as before.
- Risks or open questions:
  - Impact: no AGPL text (Key Risk 3). Early warning: the fetch fails. Mitigation: ask Ilya; ship the pack without the `License:` line until the file is in.
  - Impact: v3 refuses a `.html` entry in a subfolder or an icon there. Early warning: `toys check` names the line. Mitigation: move the two files to the top folder.
- Canonical components/API contracts touched: v3's pack format (`docs/reference/toy_pack.md`), used as written; `styles.css` (`.page-shell` spacing).

## Stage 4

- Goal: the wheel works as a toy in a real v3, through the Toys page.
- Dependencies: Stage 3.
- Expected changes: none expected in the repo. Fixes go to the file at fault, and the stage that owns it is named in the summary.
- Verification approach: a local v3 with `FORUM_TOY_PACKS` pointing at this repo. In Chromium, through the page: Toys, Prayer Wheel, tap, count rises, tap again keeps it turning, rest with a prayer, back button. Then with the server stopped after the toy is saved. At 375 by 550 px and at desktop size. Firefox and WebKit through v3's `tests/browser/toys.mjs` tools if they install. Each check is reported as passed, failed or blocked.
- Risks or open questions:
  - Impact: v3's browser tools do not install here. Early warning: the install fails. Mitigation: drive Chrome directly; report the other engines blocked.
- Canonical components/API contracts touched: v3's toy frame and Toys page, used and not changed.

## Stage 5

- Goal: hand over, with Ilya's own check named as the last open item.
- Dependencies: Stage 4.
- Expected changes: Step 4 summary finished. The epic checklist's "Resume here" and item 1 status updated. PR opened from `feat/prayer_wheel_toy` with a checkout snippet and the three steps for Ilya: 1a install, 1b start the thread, 1c open the toy on the iPhone and in Firefox and tap the wheel.
- Verification approach: `./pw build --check` and `git diff --check` on the final branch. The diff holds only files named in Stages 1 to 3 and the plans. 1c is recorded as pending until Ilya answers; a Chrome pass does not close it.
- Risks or open questions:
  - Impact: 1c fails on the iPhone. Early warning: Ilya's report. Mitigation: a follow-up cycle under item 1; the in-page count should already cover a refused worker.
- Canonical components/API contracts touched: none.

Concepts touched: none (this repo keeps no concept pages).

*— Claude · 2026-12-31 UTC · Model: claude-fable-5-2*
