# Prayer wheel in v3 checklist

Coordination record for one outcome: the Prayer Wheel is a toy on a v3 site, and its prayers come from that site's content. It is not a Railspike artifact and approves no implementation. Each item is its own Railspike cycle. Requested by Ilya on 2026-12-31 ("please make epic checklist"). Approver: Ilya; no delegation.

## Resume here

Next: item 1 `prayer_wheel_toy` (staged), Step 1; drafted and revised, **held back at Ilya's word** ("don't submit step 1 yet"). Waiting on: Ilya says to submit it, then `Approved Step 1`. No branch yet; it starts from `main` at the first approval. Also waiting: PR #1 (Railspike replaces fdp) to merge, and the yes/no on Railspike's `AGENTS.md` guidance. Last session: 2026-12-31.

## Reuse inventory

Read at gulkily/prayerwheel `05c9b5c` and gulkily/v3 `bca482a`. Each item re-checks its own part before planning.

- prayerwheel `public/index.php`: the page; PHP writes the 12 drum faces and the prayers.
- prayerwheel `app/prayers.txt`, `app/prayers.php`: the prayers, one per paragraph, and their reader.
- prayerwheel `public/assets/app.js`, `prayer-cycle-worker.js`, `styles.css`: spin, count, look. About 25 KB with the page.
- prayerwheel `pw`: `./pw start`. The build command joins it.
- v3 `docs/reference/toy_pack.md`: the pack format and what a toy can and can't do.
- v3 `src/ForumRewrite/ToyPack.php`, `ActiveToyPacks.php`, `ToyInstaller.php`: reader, loader, `./v3 toys add`.
- v3 `templates/pages/toy.php`, `public/assets/toys.js`: the one sandboxed frame and the page around it. It already passes two kinds of message between page and toy (kept state, picture); `toy_data` would add a third.
- v3 `tests/fixtures/toy_pack/`, `tests/browser/toys.mjs`: a small pack and the browser checks in three engines.
- v3 `docs/plans/toy_packs/toy_packs_step1_solution_assessment.md`: names `toy_data` as "site data for toys (read-only message channel)".
- gulkily/v3-toy-trains: a real pack to copy from (`pack.txt`, licence lines).

## Items

- [x] **0. Railspike replaces fdp** (direct) — the `fdp` submodule goes, Railspike is a copy at `docs/railspike`.
  - Status: built 2026-12-31 · PR [#1](https://github.com/gulkily/prayerwheel/pull/1) · merged: no
- [ ] **1. `prayer_wheel_toy`** (staged; estimate 0.25) — gulkily/prayerwheel is a toy pack. The wheel is on the Toys page, opens full window, spins, counts, works offline. Prayers come from `app/prayers.txt`. [Plans](./prayer_wheel_toy/prayer_wheel_toy_step1_solution_assessment.md)
  - [x] Step 1 drafted, Option A recommended, 2026-12-31
  - [x] Step 1 revised with Ilya's answers (text file stays, paragraph stays, AGPL), 2026-12-31
  - [ ] Step 1 submitted and approved
  - [ ] Step 2 · Step 3 · Step 4
  - Status: not built
  - [ ] **1a. Install on zenmemes.com** (Ilya, on the server): `./v3 toys add https://github.com/gulkily/prayerwheel`
  - [ ] **1b. Start its thread** (operator, on the Toys page), tag `#toy-prayer-wheel`
  - [ ] **1c. Check on Ilya's iPhone and in Firefox** (the worker inside the toy frame is checked in headless Chrome only)
- MVP line: items 0–1.
- [ ] **2. `toy_data`** (staged; in gulkily/v3; estimate 0.50, a first read) — a toy asks the site for public content and gets a read-only answer. Own feature flag. Its Step 1 decides what a toy may ask for and which posts count as prayers. No plans yet.
  - Status: not started
- [ ] **3. `prayer_wheel_site_prayers`** (one-shot; estimate 0.15) — the wheel asks the site for prayers and uses the text file when there is no answer. Needs item 2 deployed.
  - Status: not started

## Decisions so far

- The prayers can be saved to a text file, but ultimately the content should come from the v3 content the wheel is part of. (Ilya, 2026-12-31)
- The paragraph under the wheel that explains a spin stays. (Ilya, 2026-12-31)
- Licence: AGPL. (Ilya, 2026-12-31)
- Railspike replaces fdp in the repo. (Ilya, 2026-12-31)
- Step 1 of item 1 is not submitted yet. (Ilya, 2026-12-31)

## Open questions

1. "AGPL means AGPL-3.0-or-later." Assumed: yes. (item 1)
2. "The one-line description on the Toys page is: Turn the wheel. Prayers pass through memory." Assumed: yes. (item 1)
3. "The pack lives in gulkily/prayerwheel itself" (Option A), not a new `v3-toy-prayerwheel` repo and not inside the train pack. Recommended, not chosen. (item 1)
4. "On the site, a prayer is a public post with the tag #prayer." No assumption. (item 2)
5. "Add Railspike's guidance to AGENTS.md." Not answered. (item 0)

## Later, not planned

- Installing a pack from the browser (v3 cycle `toy_install`), so 1a needs no shell.
- The wheel gives a picture of itself for the write panel. It is CSS, not a canvas, so this is not cheap.
- Prayers added from inside the toy.

*— Claude · 2026-12-31 UTC · Model: claude-fable-5-2*
