# Prayer wheel in v3 checklist

Coordination record for one outcome: the Prayer Wheel is a toy on a v3 site, and its prayers come from that site's content. It is not a Railspike artifact and approves no implementation. Each item is its own Railspike cycle. Requested by Ilya on 2026-12-31 ("please make epic checklist"). Approver: Ilya; no delegation.

## Resume here

Next: item 3 `prayer_wheel_site_prayers` is built and waits for merge ([record](./prayer_wheel_site_prayers/prayer_wheel_site_prayers_one_shot.md)). Then, on the site: deploy v3 with [PR #814](https://github.com/gulkily/v3/pull/814), turn on "Toys read a thread", update the Prayer Wheel toy, and make sure a thread has `#toy-data-prayer-wheel`. Item 1 is merged and installed; still open under it: 1b (start its thread), 1c (Ilya's iPhone and Firefox check) and 1d. Open beside it: the name of the Toys feature (open question 6), and gulkily/v3 PR #810 (plainer Toys page rows). Also waiting: the yes/no on Railspike's `AGENTS.md` guidance. Last session: 2027-01-01.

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
  - Status: built 2026-12-31 · PR [#1](https://github.com/gulkily/prayerwheel/pull/1) · merged 2026-12-31
- [ ] **1. `prayer_wheel_toy`** (staged; estimate 0.25) — gulkily/prayerwheel is a toy pack. The wheel is on the Toys page, opens full window, spins, counts, works offline. Prayers come from `app/prayers.txt`. [Plans](./prayer_wheel_toy/prayer_wheel_toy_step1_solution_assessment.md)
  - [x] Step 1 drafted, Option A recommended, 2026-12-31
  - [x] Step 1 revised with Ilya's answers (text file stays, paragraph stays, AGPL), 2026-12-31
  - [x] Step 1 approved (Option A), 2026-12-31
  - [x] Step 2 approved, 2026-12-31
  - [x] Step 3 approved (five stages), 2026-12-31
  - [x] Step 4 built (five stages), 2027-01-01 UTC. [Summary](./prayer_wheel_toy/prayer_wheel_toy_step4_implementation_summary.md)
  - Status: built 2027-01-01 · PR [#2](https://github.com/gulkily/prayerwheel/pull/2) · merged 2027-01-01 · installed: yes (1a) · checked by Ilya on iPhone and Firefox: no · accepted: no
  - [x] **1a. Install** (Ilya): `./v3 toys add https://github.com/gulkily/prayerwheel`. Done by 2027-01-01: his screenshot of the Toys page shows the Prayer Wheel row above the Model Train Set. Which site was not said.
  - [ ] **1b. Start its thread** (operator, on the Toys page), tag `#toy-prayer-wheel`
  - [ ] **1c. Check on Ilya's iPhone and in Firefox** (checked here in Chrome, Firefox and WebKit on Linux; that is not Safari on an iPhone)
  - [ ] **1d. `wheel_webkit_drum`** (follow-up, not planned) — in WebKit the drum sometimes draws as a narrow lit band between dark sides. The code before this cycle does the same. Look at it on the iPhone during 1c.
- MVP line: items 0–1.
- [x] **2. `toy_data`** (staged; in gulkily/v3; estimate 0.50) — a toy whose pack has `Data: <toy> | thread` is given the replies of one thread an operator chooses (`#toy-data-<name>`), as `window.toyData`. Flag `FORUM_TOY_DATA_ENABLED`, off by default. Steps 1–3 approved 2027-01-01; [PR #814](https://github.com/gulkily/v3/pull/814) merged 2027-01-01. [Plans](https://github.com/gulkily/v3/tree/main/docs/plans/toy_data)
  - [x] Step 1 written, 2027-01-01 (Option B recommended: a toy reads the replies of one thread the operator chooses); awaiting approval. Estimate now 0.45.
  - Status: not built
- [ ] **3. `prayer_wheel_site_prayers`** (one-shot; estimate 0.15) — the wheel turns the replies of its content thread and uses the text file when there are none. Built 2027-01-01, awaiting merge. [Record](./prayer_wheel_site_prayers/prayer_wheel_site_prayers_one_shot.md)
  - Status: not started

## Done beside the items

- gulkily/v3 one-shot `toy_row_plain` (PR #810, open): plainer rows on the Toys page, no licence line. Ilya, 2027-01-01: "it's ok, i choose which toys for now."

## Decisions so far

- The prayers can be saved to a text file, but ultimately the content should come from the v3 content the wheel is part of. (Ilya, 2026-12-31)
- The paragraph under the wheel that explains a spin stays. (Ilya, 2026-12-31)
- Licence: AGPL. (Ilya, 2026-12-31)
- Railspike replaces fdp in the repo. (Ilya, 2026-12-31)
- Step 1 of item 1 is not submitted yet. (Ilya, 2026-12-31)
- "approved step 1": Option A, the prayerwheel repo is the pack. (Ilya, 2026-12-31)

## Open questions

1. "AGPL means AGPL-3.0-or-later." Assumed: yes. (item 1)
2. "The one-line description on the Toys page is: Turn the wheel. Prayers pass through memory." Assumed: yes. (item 1)
3. ~~"The pack lives in gulkily/prayerwheel itself" (Option A).~~ Chosen with the Step 1 approval, 2026-12-31. (item 1)
4. "On the site, a prayer is a public post with the tag #prayer." No assumption. (item 2)
5. "Add Railspike's guidance to AGENTS.md." Not answered. (item 0)
6. "The Toys feature keeps its name." Ilya doubts it (2026-12-31: the prayer wheel "is not a toy") and is gathering opinions. A rename would be its own v3 cycle. Whether 1a waits for it is Ilya's call. (items 1, 2)

## Later, not planned

- Installing a pack from the browser (v3 cycle `toy_install`), so 1a needs no shell.
- The wheel gives a picture of itself for the write panel. It is CSS, not a canvas, so this is not cheap.
- Prayers added from inside the toy.

*— Claude · 2026-12-31 UTC · Model: claude-fable-5-2*
