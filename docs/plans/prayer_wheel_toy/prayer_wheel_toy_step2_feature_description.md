> **Feature plan:** [Step 1](./prayer_wheel_toy_step1_solution_assessment.md) · [Step 2](./prayer_wheel_toy_step2_feature_description.md) · [Step 3](./prayer_wheel_toy_step3_development_plan.md) · [Step 4](./prayer_wheel_toy_step4_implementation_summary.md)

Debug mode: disabled

Status: Step 2 written 2026-12-31; approved 2026-12-31 ("approved step 2"). Step 1 approved 2026-12-31 (Option A), commit `d12d118`.

Storage changes: none.

Epic: item 1 of the [prayer wheel in v3 checklist](../prayer_wheel_in_v3_checklist.md)

**Cycle estimate: 0.25**

# Step 2: Feature Description: the prayer wheel as a v3 toy

## Problem

The Prayer Wheel runs only as its own PHP site. A v3 site such as zenmemes.com cannot list it on its Toys page, because a toy is a static page in a pack.

## User stories

- As a visitor to a v3 site, I want to open the Prayer Wheel from the Toys page and spin it, so that I can use it where I already am.
- As a visitor with no connection, I want the wheel to open and spin, so that it is there on a plane.
- As the operator, I want one command to put the wheel on my site, so that I change nothing in v3.
- As the maintainer, I want one copy of the wheel, so that a fix reaches the stand-alone site and the toy.

## Core requirements

1. gulkily/prayerwheel is a valid toy pack. `./v3 toys check` on it exits 0 and names one toy, `prayer-wheel`, with its AGPL licence line.
2. In the toy, the wheel does what it does today: a spin of about 5 seconds, a click to extend it, the count, a prayer at rest, the explaining paragraph.
3. The prayers stay in `app/prayers.txt`. `./pw build` writes the static page from it, and `./pw build --check` fails when the page is out of date.
4. `./pw start` still serves the stand-alone site.
5. The toy keeps nothing and contacts no other site. The site's back and write buttons (top left, 80 by 110 px) stay clear at 375 by 550 px.

## Delivery scope

Work type: application change, in gulkily/prayerwheel only. No change in gulkily/v3.

Not in scope: prayers from the site (checklist items 2 and 3), a picture of the wheel for the write panel, any change to how the wheel looks or spins.

## Completion boundary

- Normal entry: Toys in the site's navigation, then Prayer Wheel.
- End to end: the wheel fills the window, spins, counts, rests on a prayer. The same with the connection off, after the site has saved the toy.
- Recovery: if the count cannot run in a worker, it runs in the page, and the visitor sees no error. If a later version of the pack has a mistake, v3 keeps the working one.
- Release: the PR merges. Then Ilya runs `./v3 toys add https://github.com/gulkily/prayerwheel` on the server (checklist 1a).

## Known user and environment

Ilya, on zenmemes.com (DreamHost), with an iPhone in Safari and Firefox as his main browser.

- What may not match: a worker started inside v3's toy frame is checked in headless Chrome only.
- His next action: open `/toys/prayer-wheel/` on the iPhone and in Firefox and tap the wheel.
- Success: the wheel turns and the count rises, then stops with a prayer.
- Evidence: his word or a screenshot, recorded in Step 4 and in checklist 1c. A pass in Chrome does not count for this.

## Risks

1. **A worker may not start in the toy frame in Safari or Firefox.** Impact: no count. Earliest validation: the first stage runs the wheel in v3's frame in the engines v3's browser check uses. Mitigation: the in-page count, built in the same stage, not later.
2. **The built page goes stale.** Impact: the toy shows old prayers or old code after an edit. Validation: `./pw build --check` in the stage that adds the build. Mitigation: the README says to run it; every PR here runs it.
3. **The AGPL text has to come from gnu.org**, and this workspace may not reach it. Impact: no licence file. Validation: fetch it at the start of Step 4. Mitigation: Ilya adds the file, or the `License:` line waits for a follow-up.
4. **v3's browser check tools may not install here.** Impact: Firefox and WebKit stay unchecked by me. Mitigation: say so plainly; 1c covers it.

## Shared component inventory

- `public/index.php`: stays the one source of the page markup. The build runs it; no second copy of the markup is written by hand.
- `app/prayers.php` and `app/prayers.txt`: reused as they are.
- `public/assets/app.js`: extended. It takes its prayers through one place (for checklist item 3) and starts the worker from text. No second script.
- `public/assets/prayer-cycle-worker.js`: its loop is reused for the worker text and for the in-page count. The separate file goes if nothing else needs it.
- `public/assets/styles.css`: one rule added for narrow screens.
- `pw`: gains `build` and `build --check` beside `start`.
- New, because nothing like them exists here: `pack.txt`, a square icon drawn from the wheel emblem in the page, the licence file, the built static page.
- From v3, used and not changed: the pack format (`docs/reference/toy_pack.md`), `./v3 toys check`, the small pack in `tests/fixtures/toy_pack/`, the browser check `tests/browser/toys.mjs`.

## User flow

1. The visitor opens Toys and chooses Prayer Wheel.
2. The wheel fills the window.
3. The visitor taps the wheel. It turns and the count rises.
4. A tap while it turns keeps it going.
5. After about 5 seconds it comes to rest and shows a prayer and the count.
6. The back button returns to Toys.

## Success criteria

- `./v3 toys check` on the repo exits 0, lists no other sites, and shows a size under 100 KB.
- In a local v3 with the pack, `/toys/prayer-wheel/` runs flow steps 1 to 6 in Chromium, and with the server stopped after the toy is saved.
- At 375 by 550 px nothing of the wheel is inside the top left 80 by 110 px.
- `./pw build --check` passes after a build and fails after an edit to `app/prayers.txt`.
- `./pw start` serves the wheel as before.
- Ilya confirms 1c on his iPhone and in Firefox.

Concepts touched: none (this repo keeps no concept pages).

*— Claude · 2026-12-31 UTC · Model: claude-fable-5-2*
