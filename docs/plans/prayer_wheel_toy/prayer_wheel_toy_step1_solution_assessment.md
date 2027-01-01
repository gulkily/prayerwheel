> **Feature plan:** [Step 1](./prayer_wheel_toy_step1_solution_assessment.md) · [Step 2](./prayer_wheel_toy_step2_feature_description.md) · [Step 3](./prayer_wheel_toy_step3_development_plan.md) · [Step 4](./prayer_wheel_toy_step4_implementation_summary.md)

Debug mode: disabled

Cycle: `prayerwheel/prayer_wheel_toy` · Mode: staged

Status: Step 1 written 2026-12-31; revised 2026-12-31; approved 2026-12-31 ("approved step 1"); Option A, with the assumed answers to open questions 1 and 2

**Cycle estimate: 0.25** (Option A)

Epic: item 1 of the [prayer wheel in v3 checklist](../prayer_wheel_in_v3_checklist.md)

# Step 1: Solution Assessment: the prayer wheel as a v3 toy

## Original Query

Ilya, 2026-12-31:

> please find my prayer wheel repo and make a plan to integrate it into v3/zenmemes as a toy

## Understood Intent

The Prayer Wheel ([gulkily/prayerwheel](https://github.com/gulkily/prayerwheel)) shows on the Toys page of a v3 site such as zenmemes.com, opens full window, and works offline. In the end its prayers come from the content of the site it is part of.

## Decisions so far (Ilya, 2026-12-31)

- Prayers: "The prayers can be saved to a text file, but ultimately the content should come from the v3 content it's part of."
- The paragraph under the wheel that explains a spin: "yes, keep it".
- Licence: "you can use agpl".
- Railspike replaces `fdp` in the repo ([PR #1](https://github.com/gulkily/prayerwheel/pull/1)).

## Problem

The wheel is a small PHP page, and a v3 toy is a static page in a pack; and a toy cannot read site content yet.

## What was found

The wheel is about 25 KB: a PHP page, `app/prayers.txt`, one script, one worker file, one stylesheet. No outside files, no libraries, no storage.

v3 toy packs are live (`docs/reference/toy_pack.md` in v3; the train set is the first). A pack is a Git repo with a `pack.txt` and a static `.html` page, installed with `./v3 toys add <address>`.

| # | Now | A toy needs | Fix |
| --- | --- | --- | --- |
| 1 | The page is PHP and reads `app/prayers.txt` | A static `.html` entry file | `./pw build` writes the static page from the PHP page and the text file |
| 2 | Addresses start with `/assets/…` | Relative addresses | Change three addresses |
| 3 | The worker is a separate file the script asks for | Every file named in the HTML or CSS | Start the worker from text inside the script |
| 4 | On a 375 px phone the gold cap reaches about 14 px into the top left corner | Top left 80 by 110 px clear | More space above the wheel on narrow screens |
| 5 | No `pack.txt`, icon or licence file | All three | Add them; AGPL |
| 6 | Prayers come from the text file only | Prayers from the site (the end goal) | v3 has no way to give a toy site content yet. See "Prayers from the site" |

Checked: a frame sandboxed like v3's can start a worker from text in headless Chrome. Not checked: Firefox and iPhone Safari. If either refuses, the count runs in the page in short slices.

## Prayers from the site

This is three pieces of work, in this order:

1. **This cycle.** The wheel becomes a toy. Prayers come from `app/prayers.txt`. The script takes its prayers through one place, so a second source can be added without rework.
2. **v3 cycle `toy_data`** (named in the toy packs plan on 2026-12-25, not started). The site gives a toy read-only public content when the toy asks. It gets its own feature flag. Its own Step 1 decides which posts count as prayers.
3. **A small cycle here.** The wheel asks the site for prayers. With no answer (the stand-alone site, an old v3, a site with no prayers) it uses the text file.

## The same in every option

- Slug `prayer-wheel`, address `/toys/prayer-wheel/`, name "Prayer Wheel".
- `app/prayers.txt` stays. The PHP page stays for `./pw start`. `./pw build --check` fails when the static page is older than its sources.
- The explaining paragraph stays.
- Not used: "go on from where the reader left" (the wheel keeps nothing) and "give a picture of itself" (the wheel is CSS, not a canvas).
- v3 changes in this cycle: none. Feature flag: none new; the Toys flag covers it.
- Install once on the server: `./v3 toys add <address>`. Its thread: tag `#toy-prayer-wheel`.

## Option A: the prayerwheel repo becomes the pack

**Estimate: 0.25**

Storage changes: none.

Add `pack.txt`, an icon, the licence and the built static page to gulkily/prayerwheel. One repo holds the stand-alone site and the toy.

- Pros: one copy of the wheel; a fix reaches both places. The plans and history are already here.
- Cons: the built page is a second file to keep in step, guarded by the check. The repo is not named `v3-toy-…`.

## Option B: a new repo, gulkily/v3-toy-prayerwheel

**Estimate: 0.30**

Storage changes: none.

Copy the wheel into a new pack repo, as for the trains. gulkily/prayerwheel stays as it is.

- Pros: the original is untouched; naming matches the train set.
- Cons: two copies drift apart. You create the repo first.

## Option C: a second toy inside gulkily/v3-toy-trains

**Estimate: 0.20**

Storage changes: none.

Add a `prayer-wheel/` folder and a second `Toy:` line to the train pack.

- Pros: nothing to install.
- Cons: two unrelated things share one repo and one Update. A site gets both or neither.

## Recommendation

**Option A**, as piece 1 of the three above. It is a whole slice: after one command on the server the wheel is on the Toys page, spins, counts and works offline. The three pieces together are above 1.0, so the [epic checklist](../prayer_wheel_in_v3_checklist.md) tracks them (made 2026-12-31 at Ilya's request).

## Open questions

Each has the answer assumed if you say nothing.

1. "AGPL means AGPL-3.0-or-later." Assumed: yes.
2. "The one-line description on the Toys page is: Turn the wheel. Prayers pass through memory." Assumed: yes.
3. "On the site, a prayer is a public post with the tag #prayer." No assumption; this is for `toy_data` Step 1, not this cycle.

Concepts touched: none (this repo keeps no concept pages).

*— Claude · 2026-12-31 UTC · Model: claude-fable-5-2*

*— Revised by Claude · 2026-12-31 UTC · Model: claude-fable-5-2*
