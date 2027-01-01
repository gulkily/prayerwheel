> **Feature plan:** [Step 1](./prayer_wheel_toy_step1_solution_assessment.md) · [Step 2](./prayer_wheel_toy_step2_feature_description.md) · [Step 3](./prayer_wheel_toy_step3_development_plan.md) · [Step 4](./prayer_wheel_toy_step4_implementation_summary.md)

Debug mode: disabled

Status: Step 4 in progress on `feat/prayer_wheel_toy`. Step 3 approved 2026-12-31, commit `d703920`.

Storage changes: none.

Epic: item 1 of the [prayer wheel in v3 checklist](../prayer_wheel_in_v3_checklist.md)

**Cycle estimate: 0.25**

# Step 4: Implementation Summary: the prayer wheel as a v3 toy

Planning history checked before Stage 1: Step 1 approved in `d12d118`, Step 2 in `c040369`, Step 3 in `d703920`, all on `main`. Step 1 was first committed after its approval request, at Ilya's word ("don't submit step 1 yet"); its draft commit is `fb44cec`.

## Stage 1 - Count without a worker file

- Changes:
  - `public/assets/app.js`: `loadPrayers()` is the one place the wheel gets its prayers. `prayerCycle()` holds the count loop, moved from the worker file. `createWorkerCycle()` starts a worker from the text of `prayerCycle`. `createPageCycle()` runs the same loop in the page in slices of 4 ms and answers like a worker. `startCycle()` tries the worker and uses the page when the worker throws, reports an error, or sends nothing for 500 ms.
  - `public/assets/prayer-cycle-worker.js`: deleted.
  - `public/index.php`: relative addresses for the stylesheet and the script.
  - Storage: none.
- Verification:
  - Passed: `node --check public/assets/app.js`.
  - Passed: the stand-alone site (`./pw start`) in Chrome, Firefox 1509 and WebKit 26.0 through `playwright-core` 1.58.1 at 375 by 550 px. A tap gives a rising count; a second tap keeps it turning; it rests with a prayer and a count. No page errors.
  - Passed: the same page inside `<iframe sandbox="allow-scripts" srcdoc>` with styles and script inlined, as v3 does, in the same three engines. The worker started and sent messages in all three.
  - Passed: the in-page count, in the same frame, with `Worker` made to throw and with `Worker` made silent, in the three engines.
  - Not checked: how smooth the spin looks while the in-page count runs. No one watched it. The count per second in the page is close to the worker's.
  - Pending: Ilya's iPhone and his own Firefox (checklist 1c).
- Notes:
  - A finding that changed the code. The first version started the worker from a `blob:` address. WebKit refused that inside the sandboxed frame (worker made, no messages), and the in-page count took over as planned. The worker now starts from a `data:` address, which works in all three engines in the frame. Key Risk 1 was real; both the fix and the fallback are in.
  - The test script lives outside the repo; it is not part of this change.

*— Claude · 2027-01-01 UTC · Model: claude-fable-5-2*

## Stage 2 - Build the static page

- Changes:
  - `pw`: `./pw build` runs `public/index.php` and writes `public/toy.html`. `./pw build --check` builds to a temporary file, compares bytes, and exits 1 with "public/toy.html is out of date. Run ./pw build." The usage line names all three commands.
  - `public/toy.html`: new, built, committed.
  - `README.md`: a "Build the static page" section, and the spin paragraph now says where the worker comes from.
  - Storage: none.
- Verification:
  - Passed: `./pw build`, then `./pw build --check` exits 0.
  - Passed: one line added to `app/prayers.txt`, `--check` exits 1; rebuild, exits 0; file restored, exits 1; rebuild, exits 0.
  - Passed: `./pw` and `./pw build --x` print the usage line and exit 64.
  - Passed: `./pw start` serves the wheel; `/toy.html` answers 200; the page served at `/` equals `public/toy.html` byte for byte.
  - Not checked: a second PHP version. The build ran on the one PHP in this workspace.
- Notes: the built page has no date or random part, so the byte check is stable on one machine.

*— Claude · 2027-01-01 UTC · Model: claude-fable-5-2*

## Stage 3 - The repo is a toy pack

- Changes:
  - `pack.txt`: schema line, one `Toy:` line (`prayer-wheel`, entry `public/toy.html`, icon `public/icon.png`) and one `License:` line (`AGPL-3.0-or-later`, `LICENSE`).
  - `LICENSE`: the GNU Affero General Public License, version 3.
  - `public/icon.png`: 256 by 256 px, the wheel emblem from the page in gold on the page's green.
  - `public/assets/styles.css`: one media rule for screens up to 41rem wide. In a frame, the page starts 5.2rem lower and the wheel is sized from 3dvh, not 3.4dvh.
  - `public/assets/app.js`: one line sets the class `in-frame` on the page when it runs inside a frame.
  - `README.md`: a toy section and a licence section.
  - Storage: none.
- Verification:
  - Passed: `./v3 toys check` on this repo from gulkily/v3 at `bca482a`: `Status: ok`, one toy, size 35 KB, no other sites listed, exit 0.
  - Passed: the page in a full-window frame in Chrome at 320x550, 360x640, 375x550, 375x667, 390x844, 414x896, 600x900, 655x900, 656x900, 768x1024 and 1280x800. The cap is at or below 114 px from the top wherever it is left of 80 px. The count line ends inside the window at every size.
  - Passed: screenshots with the 80 by 110 px corner marked at 375x550, 375x667 and 600x900: nothing of the wheel inside it. The stand-alone site at 375x550 looks as before.
  - Passed: `./pw build --check`.
  - Not checked: the corner in Firefox and WebKit. Stage 4 covers them through v3.
- Notes:
  - **Change from the plan.** Step 3 named one style rule. The rule alone would also move the wheel on the stand-alone site, which has no buttons in that corner. So the rule applies only in a frame, and `app.js` gained the one line that tells the page it is framed.
  - **Change from the plan.** Moving the wheel down pushed the count off a 550 px tall screen. The wheel is therefore a little smaller in a narrow frame (3dvh), and the count stays on screen.
  - **The licence text did not come from gnu.org.** This workspace cannot reach gnu.org. `LICENSE` is the copy in mastodon/mastodon on GitHub (661 lines, sha256 `57c8ff33…99d6`). Its words equal SPDX's `AGPL-3.0-or-later.txt`, apart from layout. It was not compared byte for byte with gnu.org. It is the 2007 text with `http://fsf.org/`; gnu.org's current copy may differ in link spelling. Ilya can replace the file with his own copy.

*— Claude · 2027-01-01 UTC · Model: claude-fable-5-2*
