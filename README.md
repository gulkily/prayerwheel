# Prayer Wheel

A traditional-looking browser prayer wheel that cycles repeatable prayers in memory, without recording prayer activity.

## Run locally

PHP CLI is required. From the project root, run:

```sh
./pw start
```

Open the local address reported by the command (by default, <http://127.0.0.1:8080>). Set `PW_PORT` to use a different port.

## Build the static page

`public/toy.html` is the same page as a static file. The toy pack uses it (see `pack.txt`). After any change to `public/index.php` or `app/prayers.txt`, run:

```sh
./pw build
```

`./pw build --check` exits 1 when `public/toy.html` is out of date. Run it before every commit that touches the page or the prayers.

## Prayers

The initial catalog lives in `app/prayers.txt`, with one prayer paragraph per blank-line-separated entry. `app/prayers.php` reads that file and serves it to the browser. It is a temporary, server-provided seed catalog; visitor contributions are deliberately deferred.

## What a spin does

Each spin sends the catalog to a browser Web Worker, started from the page's own script. If no worker starts, the same count runs in the page. The count visits one catalog prayer per iteration, allowing prayers to repeat, for about 5 seconds. Clicking the wheel again while it spins restarts the 5-second timer and keeps the wheel turning. When the time ends, the wheel eases to rest. The page shows no prayer and no count: its only text is one line that says how to spin the wheel. The cycle is volatile: it does not write spin or prayer activity to a database, browser storage, log, or analytics service.

The initial wording is the original project prayer in `PRAYER.md`. Community-submitted prayers, storage, and moderation are intentionally outside this MVP.

If the launcher reports that PHP is unavailable, install PHP CLI and run `./pw start` again. If a cycle is interrupted, use the wheel’s retryable ready state to begin a new in-memory cycle.

## As a toy on a v3 site

This repository is also a [v3](https://github.com/gulkily/v3) toy pack (`pack.txt`). On the server of a v3 site, run:

```sh
./v3 toys add https://github.com/gulkily/prayerwheel
```

The wheel then shows on the site's Toys page and works offline. Inside a site's frame the wheel sits lower on narrow screens, because the site's buttons cover the top left corner.

### Prayers from the site

On a v3 site the wheel can turn what people write there. Each reply in one thread is one prayer.

1. An operator turns on "Toys read a thread" on the Feature Flags page (`FORUM_TOY_DATA_ENABLED`).
2. On the Toys page, an operator uses "Start its content thread" in the Prayer Wheel's row. A reply `#toy-data-prayer-wheel` in a thread that exists does the same.
3. People reply in that thread. The wheel reads the replies when it opens.

The wheel gets text only, with no names. A retracted or hidden reply is no longer turned. With the flag off, no thread, or no replies, the wheel turns the prayers of `app/prayers.txt`.

## Licence

GNU Affero General Public License, version 3 or later. See `LICENSE`.
