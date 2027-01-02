# The wheel turns the site's prayers

Cycle: `prayerwheel/prayer_wheel_site_prayers`; Mode: one-shot; Record/index: this file, [plans index](../README.md)

Debug mode: disabled (no project marker)

Effort study: not enrolled in this repository. The epic checklist gave 0.15 as a first read.

Status: built and verified on `feat/prayer-wheel-site-prayers`; PR [#3](https://github.com/gulkily/prayerwheel/pull/3) open; next: the maintainer's word on merge. Planning commit `8454a3f`; completion commit `dba66dd`.

Storage changes: none. The wheel stores nothing. The prayers are replies in a thread on the site.

Epic: [Prayer wheel in v3](../prayer_wheel_in_v3_checklist.md), item 3. Follows [`prayer_wheel_toy`](../prayer_wheel_toy/prayer_wheel_toy_step4_implementation_summary.md) and v3 `toy_data` ([PR #814](https://github.com/gulkily/v3/pull/814), merged 2027-01-01).

## Original request

2026-12-31: "The prayers can be saved to a text file, but ultimately the content should come from the v3 content it's part of."

2027-01-01, after `toy_data` merged and the question "Do you want me to start the `prayer_wheel_site_prayers` one-shot in gulkily/prayerwheel?": "yes please go ahead. i already started its thread."

## Authorization

The message above, 2027-01-01. Scope: this repository. The wheel reads the list a v3 site gives it and uses its text file when there is none. Not in scope: any change in v3, a deploy, turning on the flag, posting on the site.

## Outcome

Work type: application.

- `pack.txt` says the Prayer Wheel reads a thread: `Data: prayer-wheel | thread`.
- On a v3 site that gives a list with one or more replies, the wheel turns those replies. Each reply is one prayer.
- With no list (`null`, `undefined`) or an empty list, the wheel turns the prayers of `app/prayers.txt`, as now. This includes the standalone site.
- A site prayer has no source, so the source line under the prayer is empty.

## Reuse

- `loadPrayers()` in `public/assets/app.js` is already the one place the wheel gets its prayers (made for this in `prayer_wheel_toy`). Only it changes what is turned.
- `writePrayer()` already writes with `textContent`. A reply is never read as HTML.
- The count worker already takes any list of entries.
- v3 gives `window.toyData` before the toy's code runs ([toy pack reference](https://github.com/gulkily/v3/blob/main/docs/reference/toy_pack.md#read-what-people-wrote)). No new message channel.

## Plan

1. `pack.txt`: add the `Data:` line.
2. `app.js`: `loadPrayers()` returns the site's replies as entries when `window.toyData` is a list with one or more texts, else the catalog. The first prayer shown and the reserved space use `loadPrayers()`.
3. `app.js`: a reply can be 2,000 characters. Reserved space stops at half the window's height, so one long prayer does not push the page apart.
4. `app.js`, `styles.css`: no dash and no gap when a prayer has no source.
5. `./pw build`; README: how a site gives the wheel its prayers.

## Risks

- A site reply is text by anyone who can post. It is shown as text only. Moderation is the site's: a retracted or hidden reply leaves the list.
- A long reply makes a tall card. Item 3 of the plan limits the reserved space; the text itself is shown whole.

## Verification planned

- `./pw build --check`; `node --check`.
- `./v3 toys check` on this pack names the thread it reads.
- In a local v3 with the flag on and a tagged thread: the wheel shows a reply after a spin, in Chrome, Firefox and WebKit. With the flag off, and on the standalone site: the text-file prayers.
- v3's `tests/browser/toys.mjs` with this pack loaded.

## Recovery

Revert the completion commit. The wheel then turns its text file again. On a site, turning off "Toys read a thread" does the same with no code change.

*— Claude · 2027-01-02 UTC · Model: claude-fable-5-2*

## What was built (2027-01-02 UTC)

- `pack.txt`: `Data: prayer-wheel | thread`.
- `public/assets/app.js`:
  - `loadPrayers()` returns the site's replies when `window.toyData` has one or more texts, else the catalog of the page. The first prayer shown and the reserved space use it.
  - A prayer with no source writes no source line.
  - Reserved space stops at half the window's height.
  - Each count starts at a different prayer (see Discoveries).
- `public/assets/styles.css`: line breaks of a prayer are kept, long words wrap, an empty source line takes no space.
- `README.md`: "Prayers from the site".
- `public/toy.html`: unchanged. It names the script and the style sheet; v3 puts them in when it publishes the toy.

## Discoveries

- The wheel showed the same prayer after every spin. The count runs in blocks of 20,000, so with 2 or 4 prayers the last one counted was always the same one. With the text file's two prayers nobody saw it as a fault. With prayers from people it is one: most would never be shown. Fix, inside this cycle's outcome: each count starts at a prayer chosen at random. The count itself is unchanged.
- The check script's page errors in the toy frame came from its own blocked-worker setting, not from the wheel. v3's own check filters the same message.

## Verification

- Passed: `node --check public/assets/app.js`; `./pw build --check` ("public/toy.html is current.").
- Passed: `./v3 toys check` on this pack: `Status: ok`, 36 KB, "Reads: the replies of one thread; an operator chooses it with #toy-data-prayer-wheel".
- Passed, local v3 at `ecf6cf0f0` (main with PR #814), Chrome, Firefox and WebKit, at 1280 and 375 px wide:
  - Flag off: `window.toyData` is not set; a spin shows a text-file prayer with its source.
  - Flag on, no thread: the list is empty; a spin shows a text-file prayer.
  - Flag on, a tagged thread with four replies: the first prayer shown and every prayer after six spins is one of the four; six spins show more than one of them; no source line; a reply with `<b>` and `</script><script>` is shown as text and runs nothing; a reply of 1,800 characters does not reserve more than half the window and does not make the page wider than the screen; no page error from the wheel.
- Passed: the standalone site (`./pw start`), Chrome: six spins show both text-file prayers, with the source line.
- Passed: v3 `tests/browser/toys.mjs` with this pack loaded, Chrome: all passed.
- Not checked: zenmemes.com itself (needs v3 deployed with PR #814 and the flag on); a real phone; the wheel offline with a kept list (v3's own check covers the kept list with its fixture toy).

## Limits

- The wheel reads the list when it opens. A reply written while the wheel is open is turned after the next open.
- The paragraph under the wheel still says "a small catalog of prayers". Kept as approved in `prayer_wheel_toy`.

## For the maintainer

After the merge: update the Prayer Wheel toy on the site. The site must run v3 with PR #814 and have "Toys read a thread" on. The content thread is the one with `#toy-data-prayer-wheel` (Toys, "Start its content thread"). The thread with `#toy-prayer-wheel` is the toy's discussion thread; its replies are not prayers.

*— Claude · 2027-01-02 UTC · Model: claude-fable-5-2*
