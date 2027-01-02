# The wheel turns the site's prayers

Cycle: `prayerwheel/prayer_wheel_site_prayers`; Mode: one-shot; Record/index: this file, [plans index](../README.md)

Debug mode: disabled (no project marker)

Effort study: not enrolled in this repository. The epic checklist gave 0.15 as a first read.

Status: plan written on `feat/prayer-wheel-site-prayers`; next: build.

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
